# Análisis de Seguridad — eduLLM

## Metodología

Revisión de código estática + pruebas automatizadas E2E con Playwright.
Se analizaron: Gateway, `autenticacionWeb` (auth-ms), `prompting-ms`, `profesorFront/Back`,
`estudianteFront/Back`, `administrador`, y la suite de pruebas.

---

## 1. Secretos Hardcodeados — Crítico

### JWT Secret compartido entre 3 repos

| Repositorio | Archivo | Línea |
|-------------|---------|-------|
| `autenticacionWeb` | `src/main/resources/application.yml` | 2 |
| `autenticacionWeb` | `config/application.yml` | 2 |
| `administrador/ADMIN/BACK` | `.env` | 3 |

**Valor:** `404E635266556A586E3272357538782F413F4428472B4B6250645367566B5970`

**Impacto:** Cualquier persona con acceso a uno de estos repos puede firmar JWTs
válidos para todos los microservicios (Gateway, profesorBack, estudianteBack).
No hay rotación ni diferenciación por entorno/ servicio.

### Credenciales SMTP en texto plano

```yaml
# autenticacionWeb/src/main/resources/application.yml:22-23
spring.mail.username: gang.emelec@gmail.com
spring.mail.password: ozuagiyto888ua1111
```

**Impacto:** Cualquiera con acceso al repo puede usar estas credenciales
para enviar correos como `gang.emelec@gmail.com`.

### Credenciales de Base de Datos en texto plano

```yaml
# autenticacionWeb/src/main/resources/application.yml:31-33
spring.datasource.url: jdbc:postgresql://host.docker.internal:5432/edullm
spring.datasource.username: admin
spring.datasource.password: admin
```

**Impacto:** Exposición de acceso a PostgreSQL. Presente en:
- `autenticacionWeb/src/main/resources/application.yml`
- `autenticacionWeb/config/application.yml`
- Varios `docker-compose.yml`
- `pruebas/helpers/student.js` (línea 128: `PGPASSWORD=admin`)

### Recomendación

- Usar **variables de entorno** o un **vault** (HashiCorp Vault, AWS Secrets Manager)
  en lugar de valores fijos en YAML/ .env.
- Rotar el `jwt.secret` inmediatamente y dividirlo por entorno:
  `JWT_SECRET_DEV`, `JWT_SECRET_PROD`.
- Eliminar el `.env` del control de versiones (`administrador/ADMIN/BACK/.env`).
- Las credenciales SMTP y BD deben leerse de env vars, no del application.yml.

---

## 2. Inyección SQL en Suite de Pruebas — Alto

**Archivo:** `pruebas/helpers/student.js:127`
**Proyecto:** Suite de pruebas (no la aplicación)

```javascript
const result = execSync(
  `PGPASSWORD=admin psql -h localhost -U admin -d edu_llm -t -A -c
   "SELECT pe.id_partida_estudiante FROM comun.tbl_t_partida_estudiante pe
    JOIN comun.tbl_t_partida p ON pe.partida_id = p.id_partida
    WHERE p.codigo_acceso = '${roomCode}' AND pe.estado = 't' LIMIT 1;"`,
  ...
);
```

`roomCode` se concatena directamente sin sanitizar.

**Riesgo:** El código de sala proviene de la URL del profesor y se usa directamente
en una shell query. En el contexto de pruebas locales el riesgo es bajo, pero
establece un mal precedente.

**Recomendación:**
- Agregar un endpoint REST en `estudianteBack` que reciba el `codigoAcceso` y
  devuelva el `idPartidaEstudiante` (con autenticación JWT), eliminando la
  necesidad de consultar BD directamente.
- El test debe usar `fetch()` dentro del browser context (como ya intenta en
  `navigateStudentToTutor` línea 64, pero cae al fallback por psql).

---

## 3. Autenticación y Sesiones

### 3.1 JWT en localStorage (Estudiante)

**Frontend estudiante** guarda el token en `localStorage['estudiante-auth']`.
Admin y profesor usan HttpOnly cookies (más seguras).

**Riesgo:** Vulnerable a XSS. Un script inyectado en el frontend estudiante
puede leer el token y suplantar la sesión.

**Recomendación:** Migrar el frontend estudiante a HttpOnly cookies también.
Si no es posible, al menos:
- Usar `httpOnly` + `secure` + `sameSite=strict` en la cookie JWT
- El `verify` endpoint no debe devolver el `token` en el body JSON si no es
  estrictamente necesario

### 3.2 JWT expuesto en `/api/auth/verify`

**Archivo:** `autenticacionWeb/src/main/java/config/SecurityConfig.java:50`
La ruta `/api/auth/verify` es pública y devuelve `{ ..., token }` en JSON.

**Riesgo:** Cualquier JS en el navegador puede llamar a `/api/auth/verify`
(con la cookie) y obtener el JWT en texto plano. No hay `HttpOnly` que proteja
el contenido de la respuesta.

**Recomendación:** Si el frontend no necesita el token (solo verificar
autenticación), devolver solo `{ authenticated, rol }`. Si necesita el token
por el patrón localStorage del estudiante, limitarlo a ese origen.

### 3.3 No hay endpoint de registro

El auth-ms no expone `POST /api/auth/register`. Los usuarios se crean directo
en BD. Esto implica que no hay validación de fortaleza de contraseñas en el
registro.

**Riesgo:** Usuarios con contraseñas débiles como `123` (usada en pruebas).

**Recomendación:** Integrar **Passay** en los endpoints de creación de usuario
(cuando se agregue) y en `reset-password`:

```xml
<dependency>
    <groupId>org.passay</groupId>
    <artifactId>passay</artifactId>
    <version>1.6.4</version>
</dependency>
```

Reglas sugeridas: mínimo 8 caracteres, al menos 1 mayúscula, 1 minúscula,
1 dígito, 1 especial, no más de 3 repeticiones consecutivas.

---

## 4. CORS

**Archivo:** `autenticacionWeb/src/main/java/config/SecurityConfig.java:87-92, 102-108`

```java
config.setAllowedOrigins(Arrays.asList(
    "http://localhost:8085", "http://localhost:8080",
    "http://localhost:8089", "http://localhost:8001",
    "http://localhost:8002", "http://localhost:8003",
    "http://gateway-ms"
));
config.setAllowCredentials(false);
```

**Problemas:**
- `allowCredentials = false` — las cookies JWT no se envían en requests CORS
  de orígenes listados (porque `withCredentials` requiere `true`).
- 7 orígenes hardcodeados — cualquiera de estos hosts puede hacer requests
  CORS a auth-ms.
- El Gateway también configura CORS por su cuenta, generando headers duplicados
  (el error que motivó el workaround de login por API).

**Recomendación:**
- Unificar la configuración CORS en el Gateway solamente (eliminar del auth-ms).
- En el Gateway, usar `Access-Control-Allow-Origin` dinámico basado en
  `Origin` header, o mantener una lista más restrictiva.
- Habilitar `allowCredentials = true` si se necesita login cross-origin
  con cookies HttpOnly.

---

## 5. `/tutor` sin Autenticación — Alto

**Archivo:** `prompting/src/api/frontend_routes.py:22-32`

```python
@frontend_bp.route("/tutor")
def tutor_web():
    html = TUTOR_WEB.read_text(encoding="utf-8")
    ...
    return html, 200, ...
```

**Problema:** El endpoint `/tutor` en el Flask (puerto 8000) no verifica JWT
ni cookie. Cualquiera puede acceder directamente a `http://localhost:8000/tutor`
sin autenticarse. Solo el Gateway (puerto 8085) exige JWT.

**Riesgo:** Cualquier persona con acceso a la red interna puede usar el tutor
sin estar autenticada. El `idPartidaEstudiante` se pasa por URL, permitiendo
acceder al historial de cualquier estudiante.

**Recomendación:**
- Agregar verificación de JWT en el Flask (`request.jwt_token`).
- No exponer el puerto 8000 directamente (solo a través del Gateway).
- O usar un firewall/ whitelist de IPs para el puerto 8000.

---

## 6. Rate Limiting

**Archivo:** `autenticacionWeb/src/main/java/config/RateLimitingFilter.java`

Ya existe un rate limiter en auth-ms con 10 requests por 60 segundos
en `/api/auth/login`, `/api/auth/forgot-password`, `/api/auth/reset-password`.
Está correcto.

**Recomendación adicional:** Agregar rate limiting también en:
- Gateway (Spring Cloud Gateway `RequestRateLimiter` filter) a nivel
  de todas las rutas de autenticación
- Prometheus/ alertas cuando se alcance el límite

---

## 7. Contraseñas Débiles — Medio

Las credenciales de prueba `profesor1/123` y `estudiante1/123` están bien
para desarrollo, pero revelan que no hay validación de fortaleza al crear
usuarios (los registros son directo en BD).

**Recomendación:** Agregar validación con **Passay** en el backend Java
cuando se implemente el registro de usuarios, y también en el endpoint
`reset-password` de auth-ms.

---

## 8. Headers de Seguridad Faltantes — Bajo

El Gateway y los frontends no envían:

| Header | Propósito | Valor sugerido |
|--------|-----------|----------------|
| `Strict-Transport-Security` | Forzar HTTPS | `max-age=31536000; includeSubDomains` |
| `X-Content-Type-Options` | Evitar MIME sniffing | `nosniff` |
| `X-Frame-Options` | Evitar clickjacking | `DENY` |
| `Content-Security-Policy` | Mitigar XSS | Restringir orígenes de scripts |

**Recomendación:** Configurar estos headers en el Gateway para todas las
respuestas.

---

## 9. Logging de Datos Sensibles — Bajo

**Archivo:** `autenticacionWeb/src/main/resources/application.yml:42-44`
```yaml
logging:
  level:
    services: DEBUG
    controller: DEBUG
```

Con DEBUG habilitado, requests y respuestas completas (incluyendo contraseñas
y tokens) podrían quedar en logs.

**Recomendación:** En producción usar `INFO` o `WARN`. Si se necesita DEBUG,
filtrar campos sensibles (password, token) antes de loguear.

---

## Resumen de Prioridades

| Prioridad | Hallazgo | Acción Inmediata |
|-----------|----------|------------------|
| 🔴 Crítico | JWT secret hardcodeado en 3 repos | Rotar clave, usar env vars |
| 🔴 Crítico | SMTP password en texto plano | Rotar credenciales, mover a env |
| 🔴 Crítico | BD password en texto plano | Mover a env vars o vault |
| 🟠 Alto | SQLi en suite de pruebas | Crear endpoint REST en estudianteBack |
| 🟠 Alto | `/tutor` sin JWT en puerto 8000 | Agregar verificación de JWT |
| 🟠 Alto | CORS duplicado y mal configurado | Unificar en Gateway |
| 🟡 Medio | Sin validación de fortaleza passwords | Integrar Passay en Java |
| 🟡 Medio | JWT expuesto en `/verify` | Limitar response body |
| 🟢 Bajo | Headers de seguridad faltantes | Agregar en Gateway |
| 🟢 Bajo | DEBUG logging en producción | Ajustar niveles |
