# Componentes del Sistema eduLLM

## 1. Gateway (`Gateway/`)

### Propósito
API Gateway basado en Spring Cloud Gateway que actúa como único punto de entrada. Maneja autenticación JWT, enrutamiento a microservicios, control de acceso basado en roles (RBAC), y propagación de identidad.

### Tecnología
- Java 17, Spring Boot 3.4.4, Spring Cloud 2024.0.3
- JJWT 0.12.6, Micrometer Tracing, OpenTelemetry

### Arquitectura Interna
```
Request HTTP/WS
    │
    ▼
JwtAuthenticationFilter (Order = -100)
    │
    ├── Paths especiales → responde directamente (login-success, verify, logout)
    ├── Rutas públicas → chain.filter (login, forgot-password, /inicio, /css/**)
    └── Rutas protegidas → valida JWT → verifica RBAC → inyecta headers X-* → enruta
                                │
                                ▼
                        Microservicio destino
```

### Tabla de Enrutamiento

| Ruta | Destino | Roles |
|------|---------|-------|
| `/api/auth/**`, `/login`, `/` | `auth-ms:8080` | Público |
| `/api/rag/**` | `rag-api:8000` | PROFESOR, ESTUDIANTE |
| `/api/admin/**`, `/uploads/profiles/**` | `admin-back-ms:8002` | ADMINISTRADOR |
| `/tutor/**`, `/socket.io/**`, `/quiz`, `/api/quiz/**`, `/api/generate-quiz` | `prompting-ms:8000` | Autenticado |
| `/api/profesor/**`, `/game/socket.io/**` | `ms-profesor:8082` | PROFESOR |
| `/api/estudiante/**` | `ms-estudiante:8003` | ESTUDIANTE |

### Headers de Propagación
- `X-User-Id` — ID del usuario en BD
- `X-User-Role` — Rol (ROLE_ADMINISTRADOR, ROLE_PROFESOR, ROLE_ESTUDIANTE)
- `X-Username` — Email/nombre de usuario

---

## 2. Autenticación (`autenticacionWeb/`)

### Propósito
Microservicio de autenticación centralizada con login JWT, recuperación de contraseña y recreación de credenciales.

### Endpoints REST

| Método | Ruta | Descripción |
|--------|------|-------------|
| POST | `/api/auth/login` | Login — retorna JWT + cookie HttpOnly |
| GET | `/api/auth/verify` | Verifica sesión activa |
| POST | `/api/auth/forgot-password` | Solicita token de recuperación (UUID, 10 min) |
| POST | `/api/auth/reset-password` | Restablece contraseña |
| GET | `/api/auth/verify-reset-token` | Verifica validez del token |
| POST | `/api/auth/recreate-credentials` | Genera nuevas credenciales (admin) |

### Flujo de Login
```
1. POST /api/auth/login { username, password }
2. AuthenticationManager.authenticate()
3. CustomUserDetailsService.loadUserByUsername()
4. UsuarioRepository.fn_login() → PostgreSQL
5. BCrypt valida password
6. JwtUtil.generateToken(username, idUsuario, rol)
7. Crea cookie HttpOnly "jwtToken"
8. Retorna { token, idUsuario, rol, redirectUrl }
```

### Configuración JWT
- **Algoritmo:** HMAC-SHA256 (HS256)
- **Expiracion:** 24 horas
- **Claims:** `sub` (username), `idUsuario`, `rol`, `iat`, `exp`
- **Clave secreta:** Compartida con Gateway y Admin

---

## 3. Administrador (`administrador/`)

### Propósito
Panel de administración para gestionar profesores, estudiantes, materias, grados y asignaciones.

### Backend (`ADMIN/BACK/`)

**Arquitectura por capas:**
```
Routes → Controllers → Services → Repositories (Prisma) → PostgreSQL
                                   → Mappers (DTOs)
```

**Entidades gestionadas:**
- Profesores (CRUD + creación de usuario + envío de credenciales)
- Estudiantes (CRUD + creación de usuario + envío de credenciales)
- Materias (CRUD + validación de duplicados)
- Grados (CRUD con ID auto-generado)
- Asignaciones profesor-materia (con validaciones)
- Asignaciones estudiante-materia (batch)
- Dashboard (estadísticas del sistema)

**Patrones:**
- Repository Pattern
- DTO Pattern via Mappers
- Transacciones Prisma
- Soft Delete
- Paginación universal
- Sanitización multicapa

### Frontend (`ADMIN/FRONT/`)

**Tecnologías:** React 18 + Vite + MUI 5 + Zustand + React Query + React Hook Form + Zod

**Rutas principales:**
- `/` — Dashboard
- `/professors` — CRUD profesores
- `/students` — CRUD estudiantes
- `/subjects` — CRUD materias
- `/grados` — CRUD grados
- `/assignments` — Asignaciones

**Componentes clave:**
- `DataTable` — Tabla genérica con paginación, búsqueda, CRUD actions
- `FormInput` — Input con máscaras y validaciones (cédula ecuatoriana, email, etc.)
- `ProfileModal` — Modal de perfil con foto y materias asignadas

---

## 4. Profesor (`profesorBack/` + `profesorFront/`)

### Propósito
Plataforma del profesor para crear cuestionarios, gestionar partidas en vivo, ver resultados y dashboards.

### Backend (`profesorBack/`)

**Arquitectura:**
```
Routes → Controllers → Services → Repositories → Prisma → PostgreSQL
                                   → Mappers
Socket.IO → UseCases → GameRoom (memoria) + SQLite (persistencia local)
```

**Módulos:**
- **Cuestionarios:** CRUD con validaciones (1-20 preguntas, >= 2 opciones, 1 solución)
- **Partidas:** Creación (código 6 chars), inicio, avance, finalización, resultados
- **Dashboard:** Estadísticas (estudiantes, quizzes, partidas, gráficas)
- **Materias:** Listado con estudiantes matriculados
- **Juego en tiempo real:** Arquitectura propia con GameRoom, GamePlayer, TimeBasedScoring
- **Generación IA de quizzes:** El frontend tiene un enlace a "Cuestionario IA" que apunta a `http://localhost:8085/quiz` (Gateway → Prompting MS). El Prompting MS genera quizzes vía LLM + RAG y los persiste llamando al backend del profesor (`POST /api/profesor/cuestionarios`)

**Juego en tiempo real:**
- `GameRoom` — Estado de la sala (SHOW_ROOM → FINISHED)
- `GamePlayer` — Estado individual (socketId, nickname, score)
- `GameRegistry` — Singleton con mapa bidireccional código ↔ sala
- `TimeBasedScoring` — `puntos = round(1000 * remainingMs / (questionTimeSeconds * 1000))`
- `SQLite` — Persistencia local del estado activo del juego

**Eventos Socket.IO (path: `/game/socket.io`):**

| Evento | Dirección | Propósito |
|--------|-----------|-----------|
| `manager:create_game` | Prof → Server | Crear partida |
| `manager:start` | Prof → Server | Iniciar juego |
| `manager:next_question` | Prof → Server | Siguiente pregunta |
| `player:join` | Est → Server | Unirse a sala |
| `player:answer` | Est → Server | Enviar respuesta |
| `game:started` | Server → Todos | Juego iniciado |
| `game:question` | Server → Est | Pregunta (sin respuesta correcta) |
| `game:question_manager` | Server → Prof | Pregunta (con respuesta correcta) |
| `game:finished` | Server → Todos | Resultados finales |

### Frontend (`profesorFront/`)

**Tecnologías:** React 18 + Vite + MUI 5 + Zustand + React Query + Socket.IO Client

**Rutas:**
- `/` — Dashboard con estadísticas y materias
- `/cuestionarios` — Lista de quizzes
- `/cuestionarios/nuevo` — Crear quiz
- `/cuestionarios/:id/editar` — Editar quiz
- `/historial` — Historial de partidas
- `/cursos` — Materias asignadas con listas de estudiantes
- `/sala-espera/:codigoAcceso` — Sala de espera (fuera del Layout)
- `/juego/:codigoAcceso` — Juego en vivo (fuera del Layout)

---

## 5. Estudiante (`estudianteBack/` + `estudianteFront/`)

### Propósito
Plataforma del estudiante para unirse a partidas, responder preguntas en vivo, ver resultados y acceder al tutor virtual.

### Backend (`estudianteBack/`)
- **Endpoint único:** `GET /api/estudiante/game/pre-join?codigoAcceso=XXX`
- **Validaciones:** Sala existe, está en estado "esperando", estudiante está matriculado en la materia
- **Arquitectura:** Sólo lectura — las escrituras las hace el backend del Profesor

### Frontend (`estudianteFront/`)

**Máquina de estados del juego:**

```
SHOW_ROOM ──→ SHOW_START ──→ SHOW_QUESTION ──→ SELECT_ANSWER ──→ POST_ANSWER
                                    │                │
                                    ▼                ▼
                              SHOW_LEADERBOARD ←─────┘
                                    │
                                    ▼ (última pregunta)
                              FINISHED ──→ Tutor Virtual
```

**Estados:**
| Estado | Componente | Descripción |
|--------|-----------|-------------|
| `SHOW_ROOM` | `WaitingRoom` | Sala de espera, lista de participantes |
| `SHOW_START` | `GameStart` | Título del quiz, número de preguntas |
| `SHOW_PREPARED` | `Prepared` | "Prepárate..." (estado local) |
| `SHOW_QUESTION` | `Question` | Pregunta visible, opciones deshabilitadas (cooldown) |
| `SELECT_ANSWER` | `Answers` | Opciones habilitadas, timer corriendo |
| `POST_ANSWER` | `PostAnswer` | Feedback inmediato (correcta/incorrecta + puntos) |
| `SHOW_LEADERBOARD` | `Leaderboard` | Tabla de posiciones entre preguntas |
| `FINISHED` | `FinalResults` | Puntaje final, historial, botón tutor virtual |

**Conexiones:**
- **Socket.IO juego:** Se conecta al Profesor Back (`/game/socket.io`, role=player) vía Gateway para el juego en vivo
- **Socket.IO tutor:** Se conecta al Prompting MS (`/socket.io`) vía Gateway para el chat con el tutor virtual IA
- **REST:** Llama a su propio backend solo para `GET /pre-join`; el resto lo maneja el Profesor Back
- **Tutor virtual:** Botón "Habla con tu tutor virtual" en `FinalResults` → redirige a `http://localhost:8085/tutor?idPartidaEstudiante=X` (Gateway → Prompting MS). Allí el estudiante puede conversar con el tutor IA, que recibe sus preguntas fallidas como contexto de refuerzo.

**Efectos de sonido por estado:**
- `show.mp3` — Aparece la pregunta
- `answersMusic.mp3` — Se habilitan respuestas
- `boump.mp3` — Respuesta correcta
- `answersSound.mp3` — Respuesta incorrecta
- `results.mp3` — Leaderboard
- `snearRoll.mp3` + posición — Resultados finales

---

## 6. RAG (`rag/`)

### Propósito
Motor de Retrieval Augmented Generation para contenido educativo. Recupera fragmentos relevantes del corpus de Biología para inyectar como contexto en el prompt del LLM.

### Arquitectura
```
POST /api/rag/query { text, n_results, min_score }
    │
    ▼
EmbeddingService.embed(text) → vector[384]
    │
    ▼
QdrantService.search(vector, limit) → ScoredPoints[]
    │
    ▼
Filtra por min_score → List[ResultItem]
```

### Pipeline de Indexación
```
libro_10_ciencias_naturales.md → parsear_secciones.py → secciones JSON
    → analisis_nlp.py (spaCy: keywords, entidades)
    → clusterizar_topicos.py (BERTopic: clustering semántico)
    → emparejar_curriculum.py (SentenceTransformer: matching vs currículo oficial)
    → corpus/secciones_completas.json (142 secciones)
    → IndexerService → EmbeddingService → Qdrant (rag_biologia)
```

### Endpoints

| Método | Ruta | Descripción |
|--------|------|-------------|
| POST | `/api/rag/query` | Búsqueda semántica |
| GET | `/api/rag/health` | Health check + conteo Qdrant |
| GET | `/api/rag/temas` | Lista temas y subtemas curriculares |
| POST | `/api/rag/query-by-subtema` | Filtra por conceptos curriculares |

### Configuración
- **Modelo embeddings:** `BAAI/bge-small-en-v1.5` (384-dim, coseno, ONNX)
- **Colección Qdrant:** `rag_biologia`
- **Min score default:** 0.7
- **N results default:** 5

---

## 7. Prompting (`prompting/`)

### Propósito
Orquestación del tutor virtual IA y generación de quizzes. Conecta el RAG (contexto), el LLM (generación) y los frontends (chat y quizzes).

### Arquitectura
```
tutor-web (Socket.IO) ──→ Flask + SocketIO ──→ chat_orchestrator ──→ LLM
       │                                              │
       │                            context_retriever ──→ RAG API (Qdrant)
       │                            prompt_builder ──→ rules/*.md
       │
quizz-web (REST) ──→ quiz/routes ──→ quiz_generator ──→ LLM + GBNF
                                              │
                           quiz_prompt_builder + quiz_grammar
                           context_retriever ──→ RAG API
```

### Conexiones con otros componentes
- **Estudiante Frontend → Gateway → Prompting MS (Socket.IO):** El estudiante se conecta al chat del tutor virtual (`/socket.io`) para enviar mensajes y recibir respuestas en streaming. Las preguntas fallidas del juego se envían como contexto de refuerzo.
- **Profesor Frontend → Gateway → Prompting MS (HTTP):** El profesor accede al generador de quizzes IA (`/quiz`, `/api/generate-quiz`) para crear cuestionarios automáticos basados en temas curriculares.
- **Prompting MS → RAG API (HTTP):** Consulta contexto educativo para enriquecer prompts del tutor y quizzes.
- **Prompting MS → Profesor Back (HTTP):** Persiste los quizzes generados por IA en el backend del profesor (`POST /api/profesor/cuestionarios`).
- **Prompting MS → PostgreSQL:** Guarda registros de retroalimentación del tutor (`tbl_t_retroalimentacion_llm`).

### Modos del Tutor
1. **Modo Tutor:** Refuerzo escolar con preguntas fallidas del estudiante + RAG
2. **Modo General:** Chat libre con contexto RAG
3. **Modo Quiz:** Generación estructurada de quizzes con gramática GBNF

### Backends LLM
- **llama.cpp (default):** `LLAMACPP_URL=http://localhost:8080` — soporta GBNF, streaming
- **Externo (OpenRouter):** `EXTERNAL_FLAG_LLM=true` — compatible OpenAI API

### Endpoints

| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/health` | Health check |
| GET | `/tutor` | Chat del tutor virtual |
| GET | `/quiz`, `/api/quiz` | Generador de quizzes |
| GET | `/api/temas` | Proxy a RAG (temas curriculares) |
| POST | `/api/generate-quiz` | Genera cuestionario vía LLM |

### Eventos Socket.IO (path: `/socket.io`)

| Evento | Dirección | Propósito |
|--------|-----------|-----------|
| `tutor:ask` | Cliente → Server | Enviar mensaje al tutor |
| `tutor:chunk` | Server → Cliente | Fragmento de respuesta (streaming) |
| `tutor:completed` | Server → Cliente | Respuesta completa |
| `tutor:error` | Server → Cliente | Error |

### Variables de Entorno Clave

| Variable | Default | Propósito |
|----------|---------|-----------|
| `LLAMACPP_URL` | `http://localhost:8080` | URL de llama.cpp |
| `EXTERNAL_FLAG_LLM` | `false` | Usar LLM externo |
| `RAG_ENABLED` | `false` | Activar RAG |
| `RAG_API_URL` | - | URL del servicio RAG |
| `RAG_MIN_SCORE` | `0.7` | Umbral de similitud |
| `DATABASE_URL` | - | Conexión PostgreSQL |
| `AUTH_COOKIE_NAME` | `jwtToken` | Nombre de cookie JWT |
