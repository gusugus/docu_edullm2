# Pruebas Automatizadas eduLLM — Playwright

## Resumen

Se implementó un suite de pruebas E2E con **Playwright** que cubre el flujo completo:
**Profesor crea sala → Estudiante responde quiz → Profesor finaliza partida → Estudiante accede al tutor virtual.**

## Arquitectura del Proyecto de Pruebas

```
/home/gusgus/Documentos/eduLLM/pruebas/
├── config.js                    # Constantes (URLs, credenciales)
├── helpers/
│   ├── login.js                 # Login profesor (form HTML) y estudiante (API + localStorage)
│   ├── teacher.js               # Acciones del profesor: quizzes, sala, juego
│   ├── student.js               # Acciones del estudiante: unirse, responder, tutor
│   └── screenshot.js            # Captura de pantalla con timestamp
├── tests/
│   └── full_flow.spec.js        # Test integrado: 8 fases del flujo completo
├── playwright.config.js         # Config Playwright (Firefox, timeouts, reporter)
├── package.json                 # Dependencias y scripts npm
└── screenshots/                 # Capturas de cada paso (gitignored)
```

## Cómo Ejecutar

```bash
cd /home/gusgus/Documentos/eduLLM/pruebas

# Test completo (profesor + estudiante + tutor)
npm run test:full

# Todos los tests individuales
npm run test:all
```

### Precondiciones

| Servicio | Puerto | Estado |
|----------|--------|--------|
| Gateway (Spring Cloud) | 8085 | ✅ |
| Profesor Frontend (Vite) | 8002 | ✅ |
| Estudiante Frontend (Vite) | 8003 | ✅ |
| Prompting/Flask (Socket.IO) | 8000 | ⚠️ Requiere iniciar manual |
| PostgreSQL | 5432 | ✅ |

### Iniciar Prompting Service

El container Docker `prompting-ms` crashea por un bug de `gevent` + Python 3.11 (greenlet assertion). Workaround: levantar Flask manual en host:

```bash
cd /home/gusgus/Documentos/eduLLM/prompting
DB_HOST=localhost DB_PORT=5432 DB_NAME=edu_llm DB_USER=admin DB_PASSWORD=admin \
RAG_API_URL=http://localhost:8000 RAG_API_TOKEN= RAG_ENABLED=false \
GATEWAY_URL=http://localhost:8085 HOST=0.0.0.0 PORT=8000 DEBUG=false \
python3 app.py
```

## Lectura de Código Realizada

Antes de escribir las pruebas se exploró la arquitectura completa del proyecto usando `codegraph` y lectura directa:

1. **Gateway** (`Gateway/config/application.yml`): rutas, CORS, seguridad por rol, cookie JWT
2. **auth-ms**: flujo de login, cookie `jwtToken` con SameSite=Lax
3. **profesorFront** / **estudianteFront**: React + Vite, endpoints, flujo de juego
4. **prompting-ms** (`prompting/app.py`, `frontend_routes.py`, `tutor-web/index.html`): Flask + Socket.IO, página tutor
5. **Base de datos**: esquema `comun.tbl_t_partida`, `comun.tbl_t_partida_estudiante`
6. **docker-compose** de cada microservicio

## Cambios Realizados Durante la Fase de Pruebas

### 1. Config (`config.js`)
- Se agregó `tutor.gatewayUrl` para tener ambas URLs (directa y por gateway)

### 2. Login de Estudiante (`helpers/login.js`)
- Login vía API (`POST /api/auth/login` + `GET /api/auth/verify`) en vez de formulario HTML
- Inyección de token JWT en `localStorage['estudiante-auth']` porque el login por formulario en auth-ms redirige con timer de 5.5s que no funciona desde el frontend de estudiante por CORS

### 3. Navegación al Tutor (`helpers/student.js`)
- Se obtiene `idPartidaEstudiante` consultando BD PostgreSQL directamente (`psql`), porque los endpoints REST del estudiante no siempre expone este dato
- Cambiado de `http://localhost:8085/tutor` (Gateway → Docker) a `http://localhost:8000/tutor` (Flask directo) porque el container Docker del prompting-ms crashea

### 4. Base de datos
- Se actualizó la contraseña de `estudiante1` a bcrypt de `"123"` para que coincida con las pruebas

### 5. Prompting Service
- Instaladas dependencias faltantes en el host: `flask-cors`, `cachetools`
- Flask levantado en puerto `8000` (no Docker) con `DEBUG=false` para evitar crash de gevent

## Flujo del Test (8 Fases)

| Fase | Acción | Actor |
|------|--------|-------|
| 1 | Login | Profesor (form HTML) + Estudiante (API + localStorage) |
| 2 | Crear sala: navegar a cuestionarios, seleccionar primero, iniciar | Profesor |
| 3 | Unirse a sala: click "Unirse a sala", ingresar código | Estudiante |
| 4 | Iniciar partida: click "Iniciar partida" | Profesor |
| 5 | Preguntar y responder: "Primera pregunta" → estudiante clickea respuesta | Ambos |
| 6 | Finalizar: "Ver leaderboard" → "Terminar juego" | Profesor |
| 7 | Acceder tutor: consultar idPartidaEstudiante, navegar a tutor | Estudiante |
| 8 | Conversar: enviar mensaje, esperar respuesta | Estudiante |

## Problemas Conocidos

1. **prompting-ms Docker**: El container `prompting-ms` crashea con `RuntimeError: greenlet is being finalized` por incompatibilidad entre `gevent.monkey.patch_all()` y Python 3.11. Solución temporal: Flask directo en puerto 8000.
2. **Socket.IO no conecta**: La página del tutor (`tutor-web/index.html`) tiene hardcodeado `PROMPTING_URL = 'http://localhost:8085'` para Socket.IO, mientras que el servidor Flask+Socket.IO corre en `localhost:8000`. Por esto, el envío de mensajes al tutor no recibe respuesta de IA real — solo se ve el mensaje de bienvenida estático.
3. **CORS login estudiante**: El login vía formulario HTML (`/login` de auth-ms) funciona same-origin en puerto 8085, pero el frontend de estudiante está en puerto 8003, causando error CORS. Solución: API directa + inyección localStorage.

## Próximos Pasos

- [ ] Arreglar `PROMPTING_URL` en `tutor-web/index.html` para que apunte a `http://localhost:8000`
- [ ] Reconstruir imagen Docker de prompting con fix de gevent o actualizar a `gevent>=24.11`
- [ ] Agregar ciclo de rondas (varias preguntas) al test
- [ ] Agregar validación de que la respuesta del tutor no sea el mensaje de bienvenida
