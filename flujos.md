# Flujos del Sistema eduLLM

## 1. Flujo de Autenticación

```
Browser                    Gateway (:8085)           Auth MS (:8081)           PostgreSQL
  │                            │                         │                       │
  │  POST /api/auth/login      │                         │                       │
  │  {username, password}      │                         │                       │
  ├───────────────────────────►│                         │                       │
  │                            │  POST /api/auth/login   │                       │
  │                            ├────────────────────────►│                       │
  │                            │                         │  SELECT fn_login()    │
  │                            │                         ├──────────────────────►│
  │                            │                         │◄──────────────────────┤
  │                            │                         │  {id, hash, rol, ...} │
  │                            │                         │                       │
  │                            │                         │  BCrypt.verify()      │
  │                            │                         │  JWT.generate()       │
  │                            │                         │                       │
  │                            │◄────────────────────────┤                       │
  │                            │  {token, rol, redirect} │                       │
  │                            │                         │                       │
  │  Set-Cookie: jwtToken      │                         │                       │
  │◄───────────────────────────┤                         │                       │
  │                            │                         │                       │
  │  Redirect /login-success   │                         │                       │
  ├───────────────────────────►│                         │                       │
  │                            │  Valida JWT + rol       │                       │
  │                            │  Redirect según rol:    │                       │
  │                            │    ADMIN → localhost:8001                       │
  │                            │    PROFESOR → localhost:8002                    │
  │                            │    ESTUDIANTE → localhost:8003                  │
```

---

## 2. Flujo de Creación de Usuario (Admin)

```
Admin Frontend             Admin Backend              Auth MS              PostgreSQL
  │                            │                         │                     │
  │ POST /api/admin/professors │                         │                     │
  │ {nombres, email, ...}      │                         │                     │
  ├───────────────────────────►│                         │                     │
  │                            │ Sanitiza + Valida       │                     │
  │                            │ Genera username/password│                     │
  │                            │ BCrypt.hash(password)   │                     │
  │                            │                         │                     │
  │                            │ Prisma.$transaction()   │                     │
  │                            │ ├─ INSERT tbl_m_usuario │                     │
  │                            │ ├─ INSERT tbl_m_profesor│                     │
  │                            │────────────────────────►│                     │
  │                            │                         │                     │
  │                            │ POST /recreate-credentials                     │
  │                            │ {username}              │                     │
  │                            ├────────────────────────►│                     │
  │                            │                         │ Genera password     │
  │                            │                         │ Envía email SMTP    │
  │                            │                         │                     │
  │◄───────────────────────────┤                         │                     │
  │ {id, username, mensaje}    │                         │                     │
```

---

## 3. Flujo de Juego en Vivo (Completo)

### 3.1 Creación de Sala (Profesor)

```
Profesor Frontend          Gateway (:8085)          Profesor Back (:8082)       PostgreSQL
  │                            │                         │                       │
  │ 1. Navega a /cuestionarios  │                         │                       │
  │ 2. Selecciona quiz          │                         │                       │
  │ 3. Click "Iniciar"          │                         │                       │
  │                            │                         │                       │
  │ POST /api/profesor/partidas│                         │                       │
  │ {prueba_id}                │                         │                       │
  ├───────────────────────────►│  Reenvía con headers    │                       │
  │                            ├────────────────────────►│                       │
  │                            │                         │ CreateGameUseCase     │
  │                            │                         │ ├─ Genera código 6chr │
  │                            │                         │ ├─ INSERT partida     │
  │                            │                         │──────────────────────►│
  │                            │                         │◄──────────────────────┤
  │                            │                         │ ├─ Crea GameRoom      │
  │                            │                         │ ├─ INSERT SQLite      │
  │                            │                         │                       │
  │◄───────────────────────────┼─────────────────────────┤                       │
  │ {id_partida, codigo_acceso}│                         │                       │
  │                            │                         │                       │
  │ 4. Navega /sala-espera/{codigo}                      │                       │
  │ 5. Socket.IO connect(role=manager)                   │                       │
```

### 3.2 Unión del Estudiante

```
Estudiante Frontend        Gateway (:8085)          Estudiante Back         Profesor Back
  │                            │                         │                       │
  │ 1. Ingresa código en /join │                         │                       │
  │                            │                         │                       │
  │ GET /api/estudiante/game/  │                         │                       │
  │   pre-join?codigoAcceso=XX │                         │                       │
  ├───────────────────────────►│                         │                       │
  │                            ├────────────────────────►│                       │
  │                            │                         │ Valida:               │
  │                            │                         │ ├─ Sala existe?       │
  │                            │                         │ ├─ Estado esperando?  │
  │                            │                         │ ├─ Está matriculado?  │
  │                            │                         │                       │
  │◄───────────────────────────┼─────────────────────────┤                       │
  │ {id_estudiante_materia,    │                         │                       │
  │  nombre, apellido}         │                         │                       │
  │                            │                         │                       │
  │ 2. Navega /game/{codigo}   │                         │                       │
  │ 3. Socket.IO connect       │                         │                       │
  │    (role=player,           │                         │                       │
  │     auth={token})          ├────────────────────────────────────────────────►│
  │                            │                         │                       │
  │ 4. Emit: player:join       │                         │                       │
  │    {codigoAcceso, playerId,│                         │                       │
  │     nickname}              ├────────────────────────────────────────────────►│
  │                            │                         │                       │
  │                            │                         │ JoinGameUseCase       │
  │                            │                         │ ├─ Busca GameRoom     │
  │                            │                         │ ├─ Crea GamePlayer    │
  │                            │                         │ ├─ INSERT SQLite      │
  │                            │                         │                       │
  │ 5. Recibe: game:player_joined (broadcast)            │                       │
  │◄─────────────────────────────────────────────────────┤                       │
```

### 3.3 Desarrollo del Juego

```
Profesor Frontend          Gateway (:8085)           Profesor Back          Estudiante Frontend
  │                            │                         │                       │
  │ 1. Click "Iniciar partida" │                         │                       │
  │ PUT /partidas/{id}/iniciar │                         │                       │
  ├───────────────────────────►├────────────────────────►│                       │
  │                            │                         │ StartGameUseCase      │
  │                            │                         │ ├─ UPDATE estado      │
  │                            │                         │ ├─ Emit: game:started │
  │                            │                         │───────────────────────────────────►
  │                            │                         │  {titulo, preguntas}  │
  │◄───────────────────────────┼─────────────────────────┤                       │
  │                            │                         │                       │
  │ 2. Click "Siguiente"       │                         │                       │
  │ PUT /partidas/{id}/        │                         │                       │
  │   siguiente-pregunta       │                         │                       │
  ├───────────────────────────►├────────────────────────►│                       │
  │                            │                         │ NextQuestionUseCase   │
  │                            │                         │ ├─ Avanza índice      │
  │                            │                         │ ├─ Emit: game:question│
  │                            │                         │───────────────────────────────────►
  │                            │                         │  (sin respuesta)      │
  │                            │                         │ ├─ Emit:              │
  │                            │                         │ │ game:question_manag  │
  │                            │                         │ │ (con respuesta)     │
  │                            │                         │──────────────────────►│
  │                            │                         │                       │
  │                            │                         │ Tras cooldown:        │
  │                            │                         │ Emit: game:open_answers│
  │                            │                         │───────────────────────────────────►
  │                            │                         │                       │
  │ 3. Estudiante responde     │                         │                       │
  │                            │                         │◄──────────────────────┤
  │                            │                         │ player:answer         │
  │                            │                         │ {opcionId}            │
  │                            │                         │                       │
  │                            │                         │ SubmitAnswerUseCase   │
  │                            │                         │ ├─ TimeBasedScoring   │
  │                            │                         │ ├─ Registra en SQLite │
  │                            │                         │                       │
  │ 4. Profesor click          │                         │                       │
  │    "Ver leaderboard"       │                         │                       │
  │ PUT /partidas/{id}/        │                         │                       │
  │   mostrar-resultado        ├────────────────────────►│                       │
  │                            │                         │ ShowLeaderboardUseCase│
  │                            │                         │ ├─ Emit:              │
  │                            │                         │ │ game:leaderboard    │
  │◄───────────────────────────┼─────────────────────────┤──────────────────────►│
  │                            │                         │                       │
  │ 5. Se repite ciclo hasta   │                         │                       │
  │    última pregunta...      │                         │                       │
  │                            │                         │                       │
  │ 6. Click "Terminar juego"  │                         │                       │
  │ PUT /partidas/{id}/finalizar                        │                       │
  ├───────────────────────────►├────────────────────────►│                       │
  │                            │                         │ EndGameUseCase        │
  │                            │                         │ ├─ Persiste en PG     │
  │                            │                         │ ├─ Limpia SQLite      │
  │                            │                         │ ├─ Emit: game:finished │
  │◄───────────────────────────┼─────────────────────────┤──────────────────────►│
  │                            │                         │  {leaderboard,        │
  │                            │                         │   idPartidaEstudiante}│
```

### 3.4 Resultados Finales

```
Profesor Frontend              Estudiante Frontend
  │                                │
  │ Podio de ganadores             │ Puntaje final: 850
  │  🥇 Juan Pérez    950 pts       │ Posición: #3
  │  🥈 María Gómez   900 pts       │
  │  🥉 Carlos Ruiz   850 pts       │ Historial de respuestas:
  │                                │   P1: ✖ A.10 → B.12
  │ Ranking completo               │   P2: ✔ C.20
  │  1. Juan Pérez   950 pts       │   P3: ✖ D.40 → B.30
  │  2. María Gómez  900 pts       │   ...
  │  3. Carlos Ruiz  850 pts       │
  │                                │ [ Habla con tu tutor virtual ]
  │                                │        │
  │                                │        ▼
  │                                │ Redirige a /tutor?idPartidaEstudiante=X
  │                                │ Conecta Socket.IO al Prompting MS
  │                                │ Envía preguntas fallidas al tutor IA
```

---

## 4. Flujo del Tutor Virtual (RAG + LLM)

```
Estudiante Browser           Gateway (:8085)        Prompting MS (:8000)      RAG API (:8002)
  │                              │                        │                       │
  │ Socket.IO connect            │                        │                       │
  │ /tutor                       │                        │                       │
  ├─────────────────────────────►│                        │                       │
  │                              │  Reenvía a prompting   │                       │
  │                              ├───────────────────────►│                       │
  │                              │                        │                       │
  │ Emit: tutor:ask              │                        │                       │
  │ {message, preguntas,         │                        │                       │
  │  history, materia,           │                        │                       │
  │  idPartidaEstudiante}        │                        │                       │
  ├─────────────────────────────►├───────────────────────►│                       │
  │                              │                        │                       │
  │                              │                        │ ¿Modo tutor?          │
  │                              │                        │  ├─ Sí: RAG por       │
  │                              │                        │  │   pregunta fallida │
  │                              │                        │  ├─ No: RAG por texto │
  │                              │                        │                       │
  │                              │                        │ POST /api/rag/query   │
  │                              │                        ├──────────────────────►│
  │                              │                        │◄──────────────────────┤
  │                              │                        │ List[ResultItem]      │
  │                              │                        │                       │
  │                              │                        │ Construye prompt:     │
  │                              │                        │ ├─ rules tutor        │
  │                              │                        │ ├─ preguntas fallidas │
  │                              │                        │ ├─ contexto RAG       │
  │                              │                        │ ├─ historial          │
  │                              │                        │ └─ mensaje usuario    │
  │                              │                        │                       │
  │                              │                        │ POST /completion      │
  │                              │                        │ ├──► llama.cpp/LLM    │
  │                              │                        │                       │
  │ Recibe: tutor:chunk          │                        │                       │
  │ {content} (streaming)        │                        │                       │
  │◄─────────────────────────────┼────────────────────────┤                       │
  │                              │                        │                       │
  │ Recibe: tutor:completed      │                        │                       │
  │◄─────────────────────────────┼────────────────────────┤                       │
  │                              │                        │                       │
  │                              │                        │ Guarda en PostgreSQL  │
  │                              │                        │ (retroalimentación)   │
```

---

## 5. Flujo de Generación de Quizzes (IA)

```
Profesor Browser            Gateway (:8085)         Prompting MS (:8000)      RAG API / LLM
  │                              │                        │                       │
  │ POST /api/generate-quiz      │                        │                       │
  │ {cantidad, nombre, temas,    │                        │                       │
  │  observaciones, profesor_id, │                        │                       │
  │  materia_id, pedagogia}      │                        │                       │
  ├─────────────────────────────►│                        │                       │
  │                              │  Reenvía               │                       │
  │                              ├───────────────────────►│                       │
  │                              │                        │                       │
  │                              │                        │ GET /api/rag/temas    │
  │                              │                        ├──────────────────────►│
  │                              │                        │◄──────────────────────┤
  │                              │                        │                       │
  │                              │                        │ Construye prompt:     │
  │                              │                        │ ├─ estilo pedagógico  │
  │                              │                        │ ├─ contexto RAG       │
  │                              │                        │ └─ formato esperado   │
  │                              │                        │                       │
  │                              │                        │ POST /completion      │
  │                              │                        │ (gramática GBNF)      │
  │                              │                        ├──────────────────────►│
  │                              │                        │◄──────────────────────┤
  │                              │                        │ Quiz JSON            │
  │                              │                        │                       │
  │                              │                        │ Valida con quiz_grammar│
  │                              │                        │ Transforma opciones   │
  │                              │                        │ (feedback incrustado) │
  │                              │                        │                       │
  │                              │                        │ POST /cuestionarios   │
  │                              │                        │ (a Profesor Back)     │
  │                              │                        ├──────────────────────►│
  │                              │                        │                       │
  │◄─────────────────────────────┼────────────────────────┤                       │
  │ {quiz}                       │                        │                       │
```

---

## 6. Diagrama de Estados del Juego

```
                        ┌─────────────┐
                        │ WAITING_ROOM │
                        └──────┬──────┘
                               │ game:started
                               ▼
                        ┌─────────────┐
                        │ GAME_START  │
                        └──────┬──────┘
                               │
                        ┌──────▼──────┐         ┌─────────────────┐
                        │ SHOW_QUESTION│◄────────│  SHOW_PREPARED  │
                        └──────┬──────┘         └─────────────────┘
                               │ game:open_answers
                               ▼
                        ┌──────────────┐
                        │ SELECT_ANSWER│
                        └──────┬───────┘
                               │ player:answer
                               ▼
                        ┌──────────────┐
                        │ POST_ANSWER  │ (estado local frontend)
                        └──────┬───────┘
                               │ game:leaderboard
                               ▼
                        ┌────────────────┐
                        │ SHOW_LEADERBOARD│────► ¿Última pregunta?
                        └────────────────┘         │
                               │                   │
                               │                   ├─ Sí: FINISHED
                               └─ No: SHOW_PREPARED │
                                                   ▼
                                            ┌──────────┐
                                            │ FINISHED │
                                            └──────────┘
```

---

## 7. Mapa de Rutas del Gateway

```
Cliente
  │
  ▼
Gateway :8085
  │
  ├── /login, /forgot-password, /reset-password ────► Auth MS :8081 (vistas HTML)
  │
  ├── /api/auth/login ───────────────────────────────► Auth MS :8081 (API)
  ├── /api/auth/verify ───► Gateway responde directo
  ├── /api/auth/logout ───► Gateway responde directo
  │
  ├── /api/admin/** ─────────────────────────────────► Admin Back :8002
  ├── /uploads/profiles/** ──────────────────────────► Admin Back :8002
  │
  ├── /api/profesor/** ──────────────────────────────► Profesor Back :8082
  ├── /game/socket.io/** ────────────────────────────► Profesor Back :8082 (socket juego)
  │
  ├── /api/estudiante/** ────────────────────────────► Estudiante Back :8003
  │
  ├── /api/rag/** ───────────────────────────────────► RAG API :8000
  │
  ├── /tutor/** ─────────────────────────────────────► Prompting MS :8000
  ├── /socket.io/** ─────────────────────────────────► Prompting MS :8000 (socket tutor)
  ├── /quiz, /api/quiz/** ───────────────────────────► Prompting MS :8000
  ├── /api/generate-quiz ────────────────────────────► Prompting MS :8000
```

---

## 8. Diagrama de Base de Datos (Relaciones Principales)

```
tbl_m_usuario (1) ────── (1) tbl_m_profesor ────── (*) tbl_t_profesor_materia (*) ────── (1) tbl_m_materia
     │                                                     │
     │                                                     │
     ├───── (1) tbl_m_estudiante ──── (*) tbl_t_estudiante_materia (*) ────── (1) tbl_m_materia
     │
     └───── (1) tbl_m_administrador

tbl_t_profesor_materia (1) ──── (*) tbl_t_prueba (1) ──── (*) tbl_t_pregunta (1) ──── (*) tbl_t_opcion
                                      │
                                      │
                                      └─── (*) tbl_t_partida (1) ──── (*) tbl_t_partida_estudiante
                                                                           │
                                                                           │
                                                                           └─── (*) tbl_t_respuesta

tbl_t_partida_estudiante (1) ──── (*) tbl_t_retroalimentacion_llm

tbl_m_materia (*) ────── (1) tbl_m_grado
tbl_m_materia (*) ────── (1) tbl_m_periodo_lectivo
```
