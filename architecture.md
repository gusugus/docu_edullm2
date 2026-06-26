# Arquitectura General — eduLLM

## Visión General

eduLLM es una plataforma educativa gamificada que permite a profesores crear cuestionarios, gestionar partidas en vivo con estudiantes, y ofrecer un tutor virtual basado en IA (RAG + LLM) para reforzar aprendizajes.

La plataforma sigue una **arquitectura de microservicios** con un **API Gateway** como punto único de entrada, separación de frontends/backends por rol, y un sistema de autenticación centralizado basado en JWT.

---

## Stack Tecnológico

| Componente | Tecnología |
|------------|------------|
| **Gateway** | Java 17 + Spring Cloud Gateway 2024.0.3 |
| **Autenticación** | Java 17 + Spring Boot 3.4.4 + Spring Security |
| **Admin (Backend)** | Node.js + Express 4 + Prisma 5 + PostgreSQL |
| **Admin (Frontend)** | React 18 + Vite 5 + MUI 5 + TailwindCSS |
| **Profesor (Backend)** | Node.js + Express + Prisma 5 + Socket.IO + SQLite |
| **Profesor (Frontend)** | React 18 + Vite + MUI 5 + TailwindCSS + Zustand |
| **Estudiante (Backend)** | Node.js + Express + Prisma 5 + PostgreSQL |
| **Estudiante (Frontend)** | React 19 + Vite + MUI 9 + Zustand + Socket.IO |
| **Prompting / Tutor** | Python 3.11 + Flask 3 + Flask-SocketIO 5.3 |
| **RAG** | Python 3.11 + FastAPI + Qdrant + FastEmbed |
| **LLM** | llama.cpp (local) o API externa (OpenRouter) |
| **Base de Datos** | PostgreSQL 16 (esquema `comun`) |
| **Base Vectorial** | Qdrant (colección `rag_biologia`, 384-dim) |
| **Observabilidad** | OpenTelemetry + Grafana Alloy + Prometheus |
| **E2E Testing** | Playwright |

---

## Diagrama de Arquitectura

```
Diagrama PlantUML: docs/diagrama.puml
Renderizar con: plantuml docs/diagrama.puml
```

### Conexiones por Servicio

| Servicio | Gateway | PostgreSQL | Conexiones directas (sin Gateway) |
|----------|---------|------------|-----------------------------------|
| **Auth MS** | ✅ Recibe requests login/JWT | ✅ `fn_login()`, usuarios | — |
| **Admin Back** | ✅ Recibe requests CRUD | ✅ CRUD usuarios, materias, grados | — |
| **Profesor Back** | ✅ Recibe requests REST + WS juego | ✅ Pruebas, partidas, respuestas | ↔ Estudiante Back (juego), → Prompting MS (cuestionarios IA) |
| **Estudiante Back** | ✅ Recibe requests (pre-join) | ✅ Consulta partidas, matrículas | ↔ Profesor Back (juego), → Prompting MS (tutor virtual) |
| **Prompting MS** | ✅ Sirve /tutor, /quiz, gen quizzes | ✅ Guarda retroalimentación | → Profesor Back (persiste quizzes), → Estudiante Back (tutor), → RAG API (contexto), → LLM |
| **RAG API** | — | — | → Qdrant (búsqueda vectorial). Solo lo llama Prompting MS |

### Flujo de Conexiones

```
FRONTENDS → GATEWAY → BACKENDS (todo el tráfico de navegadores pasa por el Gateway):

Admin Frontend      → Gateway → Admin Backend       (CRUD)
Profesor Frontend   → Gateway → Profesor Back       (juego: REST + Socket.IO)
Profesor Frontend   → Gateway → Prompting MS        (generación quizzes IA: /quiz, /api/generate-quiz)
Estudiante Frontend → Gateway → Profesor Back       (juego: Socket.IO /game/socket.io)
Estudiante Frontend → Gateway → Estudiante Back     (pre-join: /api/estudiante/game/pre-join)
Estudiante Frontend → Gateway → Prompting MS        (tutor virtual: /tutor, /socket.io)

BACKEND-TO-BACKEND (directo, sin pasar por Gateway):

Profesor Back   ↔ Estudiante Back   (juego en vivo - Socket.IO)
Profesor Back   → Prompting MS      (persiste quizzes generados por IA)
Estudiante Back → Prompting MS      (tutor virtual - datos del estudiante)
Prompting MS    → RAG API           (consulta contexto educativo)
Prompting MS    → LLM               (genera respuestas del tutor y quizzes)
RAG API         → Qdrant            (búsqueda vectorial semántica)
```

---

## Componentes del Sistema

### 1. Gateway (Spring Cloud Gateway)
- **Rol:** Punto único de entrada, autenticación JWT, enrutamiento, RBAC
- **JWT Filter:** Extrae token de cookie `jwtToken` o header `Authorization`
- **Propagación de identidad:** Inyecta headers `X-User-Id`, `X-User-Role`, `X-Username`
- **Rutas públicas:** `/login`, `/api/auth/login`, `/forgot-password`, `/reset-password`
- **Manejo directo:** `/login-success`, `/api/auth/verify`, `/api/auth/logout`
- **WebSocket:** Soporta Socket.IO en `/socket.io/**` y `/game/socket.io/**`

### 2. Autenticación (auth-ms — Java Spring Boot)
- **Login:** `fn_login()` PostgreSQL → JWT con HMAC-SHA256 (24h exp)
- **Rate limiting:** 10 req/min/IP en login, forgot-password, reset-password
- **Recuperación:** UUID token (10min exp) + email SMTP
- **Vistas:** Thymeleaf para login, forgot-password, reset-password
- **Puerto:** 8081

### 3. Administrador (Node.js + React)
- **Backend:** CRUD completo de usuarios (profesores, estudiantes, materias, grados, asignaciones)
- **Frontend:** Panel con DataTable, formularios con validación, dashboard
- **Roles:** Solo `ROLE_ADMINISTRADOR`
- **Creación de usuarios:** Transacción Prisma + envío de credenciales vía auth-ms
- **Sanitización:** Multicapa (middleware global + específica + frontend)
- **Puertos:** Backend 8002, Frontend 8001

### 4. Profesor (Node.js + React + Socket.IO)
- **Backend:** Gestión de cuestionarios, partidas en vivo (Socket.IO), dashboard, materias
- **Frontend:** Dashboard, editor de quizzes, sala de espera, juego en vivo
- **Juego en tiempo real:** Arquitectura propia con `GameRoom`, `GameRegistry`, SQLite local
- **Puntaje:** `TimeBasedScoring` — puntos decrecen con el tiempo de respuesta
- **Socket.IO juego:** Path `/game/socket.io`, roles `manager` (profesor) y `player` (estudiante)
- **Conexión a Prompting MS:** El frontend accede al generador de quizzes IA vía Gateway (`/quiz`, `/api/generate-quiz` → Prompting MS). El Prompting MS persiste los quizzes generados llamando al backend del profesor (`POST /api/profesor/cuestionarios`)
- **Puertos:** Backend 8082, Frontend 8002

### 5. Estudiante (Node.js + React)
- **Backend:** Endpoint único `GET /pre-join` — valida código de sala y matrícula
- **Frontend:** Máquina de estados del juego (8 estados), Socket.IO, efectos de sonido
- **Socket.IO juego:** Se conecta al servidor Socket.IO del Profesor (`/game/socket.io`, role=player) vía Gateway
- **Socket.IO tutor:** Se conecta al Prompting MS (`/socket.io`) vía Gateway para el chat con el tutor virtual IA
- **Estados del juego:** SHOW_ROOM → SHOW_START → SHOW_QUESTION → SELECT_ANSWER → POST_ANSWER → SHOW_LEADERBOARD → FINISHED
- **Tutor virtual:** Botón al finalizar → redirige a `http://localhost:8085/tutor?idPartidaEstudiante=X` (Gateway → Prompting MS). El tutor recibe las preguntas fallidas del estudiante como contexto de refuerzo personalizado
- **Puertos:** Backend 8003, Frontend 8003

### 6. RAG (Python FastAPI + Qdrant)
- **Propósito:** Recuperación semántica de contenido educativo (Biología). NO genera texto.
- **Modelo embeddings:** `BAAI/bge-small-en-v1.5` (384-dim, coseno)
- **Colección Qdrant:** `rag_biologia` con ~142 secciones educativas
- **Endpoints:** `/query`, `/query-by-subtema`, `/temas`, `/health`
- **Consumido por:** Prompting MS (contexto para tutor virtual y generación de quizzes)
- **Puerto:** 8000 (interna), mapeado a 8002 en host

### 7. Prompting / Tutor (Python Flask + Socket.IO)
- **Propósito:** Orquestación del tutor virtual IA + generación de quizzes. Punto medio entre frontends, RAG y LLM.
- **Chat interactivo (Socket.IO):** Estudiantes se conectan vía Gateway (`/socket.io`) para chatear con el tutor IA en streaming. Recibe preguntas fallidas del juego como contexto de refuerzo.
- **Generación de quizzes (REST):** Profesores acceden vía Gateway (`/quiz`, `/api/generate-quiz`) para crear cuestionarios automáticos con IA, usando RAG como fuente de conocimiento.
- **Modos:** Tutor (refuerzo con preguntas fallidas + RAG), General (chat libre + RAG), Quiz (generación GBNF)
- **Backends LLM:** llama.cpp (local) o API externa (OpenRouter)
- **Conexiones:** Consulta RAG para contexto, persiste quizzes en Profesor Back, guarda retroalimentación en PostgreSQL
- **Puerto:** 8000 (interna)

### 8. Base de Datos PostgreSQL
- **Esquema:** `comun`
- **~18 modelos:** usuario, profesor, estudiante, materia, grado, periodo_lectivo, prueba, pregunta, opcion, partida, partida_estudiante, respuesta, retroalimentacion_llm, etc.
- **Función de login:** `comun.fn_login(p_username)` — retorna datos de autenticación
- **Soft delete:** Todas las entidades usan campo `estado` booleano

---

## Puertos y URLs

| Servicio | Puerto Interno | Puerto Host | URL |
|----------|---------------|-------------|-----|
| Gateway | 8080 | 8085 | `http://localhost:8085` |
| Auth MS | 8081 | 8081 | `http://localhost:8081` |
| Admin Backend | 8002 | 8002 | `http://localhost:8085/api/admin` |
| Admin Frontend | 8001 | 8001 | `http://localhost:8001` |
| Profesor Backend | 8082 | 8082 | `http://localhost:8085/api/profesor` |
| Profesor Frontend | 8002 | 8002 | `http://localhost:8002` |
| Estudiante Backend | 8003 | 8003 | `http://localhost:8085/api/estudiante` |
| Estudiante Frontend | 8003 | 8003 | `http://localhost:8003` |
| RAG API | 8000 | 8002 | `http://localhost:8085/api/rag` |
| Prompting/Tutor | 8000 | 8000 | `http://localhost:8085/tutor` |
| Qdrant | 6333 | 6333 | `http://localhost:6333` |
| PostgreSQL | 5432 | 5432 | `jdbc:postgresql://localhost:5432/edu_llm` |

---

## Seguridad

- **Autenticación:** JWT (HMAC-SHA256) en cookie HttpOnly `jwtToken` (24h exp)
- **RBAC:** Roles `ROLE_ADMINISTRADOR`, `ROLE_PROFESOR`, `ROLE_ESTUDIANTE` — validados por Gateway y cada microservicio
- **Rate limiting:** 10 req/min/IP en endpoints de autenticación
- **Sanitización:** Multicapa — middleware global, específica por entidad, frontend
- **Helmet:** Cabeceras de seguridad HTTP
- **CORS:** Configurado en Gateway para orígenes específicos (frontends)
- **Soft delete:** Nunca se eliminan datos físicamente

---

## Observabilidad

- **OpenTelemetry:** Trazas exportadas vía OTLP/gRPC a Grafana Alloy (`alloy:4317`)
- **Prometheus:** Métricas en `/actuator/prometheus` en servicios Java
- **Logging:** Winston (Node.js), Loguru (Python), Logback (Java) — rotación y compresión
- **Red Docker:** `observability-net` externa para todos los servicios

---

## CI/CD

- **Ubicación:** `cicd/` en la raíz del proyecto
- **Docker Compose:** Orquestación centralizada de todos los servicios
- **Checkstyle:** Validación de estilo de código Java (`checkstyle_modern.xml`)
- **GitHub Actions:** Notificaciones Telegram en PRs (Gateway, RAG, Auth MS)
