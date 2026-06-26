# Documentación del Proyecto eduLLM

## Índice de Documentación

### Arquitectura y Diseño
| Documento | Descripción |
|-----------|-------------|
| `architecture.md` | Arquitectura general del sistema, stack tecnológico, conexiones |
| `diagrama.puml` | Diagrama PlantUML de la arquitectura (renderizar con `plantuml diagrama.puml`) |
| `componentes.md` | Descripción detallada de cada componente del sistema |
| `flujos.md` | Diagramas de flujo completos: autenticación, juego, tutor virtual, generación de quizzes |
| `seguridad.md` | Análisis de seguridad, hallazgos y recomendaciones |

### Por Componente

| Componente | Backend | Frontend | Documentación |
|-----------|---------|----------|---------------|
| **Gateway** | `Gateway/` | — | `Gateway/docs/` |
| **Autenticación** | `autenticacionWeb/` | (Thymeleaf) | `autenticacionWeb/docs/` |
| **Administrador** | `administrador/ADMIN/BACK/` | `administrador/ADMIN/FRONT/` | — |
| **Profesor** | `profesorBack/` | `profesorFront/` | — |
| **Estudiante** | `estudianteBack/` | `estudianteFront/` | — |
| **RAG** | `rag/` | — | `rag/docs/` |
| **Prompting/Tutor** | `prompting/` | (HTML plano) | `prompting/docs/` |

### Infraestructura

| Recurso | Ubicación |
|---------|-----------|
| Docker Compose global | `cicd/docker-compose.yml` |
| Observabilidad (OpenTelemetry) | `openTelemetry/` |
| Bases de datos (SQL dumps) | `dump-*.sql`, `estructura.sql` |
| Pruebas E2E (Playwright) | `pruebas/` |

### Documentación Adicional
- `flujo juego eduLLM.md` — Flujo detallado del juego gamificado
- `CONVENTIONS.md` — Convenciones de código
- `AGENTS.md` / `CLAUDE.md` — Skills de Gortex para asistentes IA

---

## Resumen de Puertos

| Servicio | Puerto Host | Puerto Contenedor |
|----------|-------------|-------------------|
| Gateway | 8085 | 8080 |
| Auth MS | 8081 | 8081 |
| Admin Backend | 8002 | 8002 |
| Admin Frontend | 8001 | 8001 |
| Profesor Backend | 8082 | 8082 |
| Profesor Frontend | 8002 | 8002 |
| Estudiante Backend | 8003 | 8003 |
| Estudiante Frontend | 8003 | 8003 |
| RAG API | 8002 | 8000 |
| Prompting/Tutor | 8000 | 8000 |
| Qdrant (vectores) | 6333 | 6333 |
| PostgreSQL | 5432 | 5432 |

## Comandos Útiles

```bash
# Iniciar todos los servicios
docker compose -f cicd/docker-compose.yml up -d

# Ver logs de un servicio específico
docker compose -f cicd/docker-compose.yml logs -f gateway-web

# Ejecutar pruebas E2E
cd pruebas && npm run test:full

# Iniciar servicio de prompting (workaround sin Docker)
cd prompting && DB_HOST=localhost DB_PORT=5432 DB_NAME=edu_llm \
  DB_USER=admin DB_PASSWORD=admin RAG_API_URL=http://localhost:8000 \
  RAG_API_TOKEN= RAG_ENABLED=false GATEWAY_URL=http://localhost:8085 \
  HOST=0.0.0.0 PORT=8000 DEBUG=false python3 app.py
```
