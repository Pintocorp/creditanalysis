# Credit Analysis v6 — Correcciones post-auditoría

**Fecha:** 8 de junio de 2026
**Versión anterior:** v5 — **Nueva versión:** v6

Esta versión corrige los 13 hallazgos de la auditoría crítica de v5 (C1-C4, A1-A4, M1-M5).
Todos los cambios fueron validados: sintaxis (`node --check`), estructura HTML, y pruebas
funcionales (event delegation 5/5, store anti-replay 8/8, consentimiento 7/7).

---

## 🔴 CRÍTICOS

### C1 — SDK de Anthropic actualizado
`package.json` fijaba `^0.30.0`, que en semver 0.x NO sube a 0.102. Quedaba clavado en
una versión vieja que podía no reconocer `claude-opus-4-7`.
→ Ahora `^0.102.0` (verificado: instala, `messages.create` existe, la forma de la API
que usamos sigue válida). La llamada real debe probarse antes de lanzar.

### C2 — Estado compartido real (Upstash Redis)
Los `Map()` en memoria NO daban garantía en serverless: contenedores distintos / cold
starts vaciaban el estado. El anti-replay y el rate-limit eran teatro.
→ Nuevo módulo `_store.js` con Upstash Redis (HTTP, sirve en serverless):
  - `consumeSessionOnce()` usa `SET NX` → consumo atómico real, a prueba de concurrencia.
  - `rateLimit()` con ventana fija en Redis.
  - Import dinámico: si no hay credenciales Upstash, cae a memoria con aviso ruidoso
    (sirve para `netlify dev`, NO para producción).
  - En `analyze.js`, si el store está caído al consumir, falla CERRADO (no permite
    reuso ilimitado de un pago).

### C3 — `verify-payment.js` ya no es código muerto
Existía pero el frontend nunca lo llamaba.
→ Ahora se invoca al volver de Stripe (`verifyPaidSession`): confirma el pago en el
servidor y avisa si el intento ya fue consumido, en vez de confiar ciegamente en la URL.

### C4 — El SPA fallback ya no se traga errores de routing de /api
La regla `/* → index.html` convertía un typo en `/api/...` en un 200 con HTML, y el
frontend mostraba "respuesta inválida" a un usuario que ya pagó.
→ Rutas `/api/*` explícitas + un `/api/* → /api-404.json (404)` antes del fallback SPA.

---

## 🟠 ALTOS (todos comparten el patrón "el cliente pagó y perdió el dinero por un fallo menor")

### A1 — Subir el archivo equivocado ya no quema el pago
Antes: si subías un PDF que no era reporte de crédito, se consumía el intento pagado.
→ Ahora el backend libera la sesión (`releaseSession`) y el usuario puede re-subir el
archivo correcto sin pagar de nuevo. No se encola reembolso (no se perdió dinero).

### A2 — Fallo de Claude: reembolso encolado, no solo prometido
Antes: se prometía un reembolso por texto pero nada lo registraba.
→ Ahora un fallo de IA libera la sesión Y encola un registro persistente de reembolso
(`queueRefund`) que sobrevive aunque el usuario nunca escriba a soporte.

### A3 — Ya no se queda atascado tras un error de análisis
`resetUploadUI()` no restauraba `uploadActions` (oculto en `startAnalysis`).
→ Ahora lo restaura; los errores reintentables muestran botón "↻ Intentar de nuevo" y
conservan el archivo subido. Solo el éxito limpia la sesión.

### A4 — El sessionId pagado sobrevive a recargas
Antes vivía solo en una variable JS: recargar / volver atrás / cerrar = pago perdido.
→ Se persiste en `sessionStorage` (`persistSession`/`recoverSession`); se recupera al
cargar y en `startAnalysis`; se limpia solo en éxito o al cerrar sesión.

---

## 🟡 MEDIOS

### M1 — `X-Frame-Options: DENY` documentado
Verificado que NO rompe el pago (Stripe Checkout es redirección, no iframe). Comentado
para que un futuro cambio a checkout embebido no se confunda.

### M2 — Validación de PDF más tolerante
Ventana de cola ampliada (6000 chars, `latin1`) para no rechazar PDFs legítimos con
bytes tras el último `%%EOF` o linealizados.

### M3 — Versión de consentimiento centralizada
Antes hardcodeada (`v5-2026-05-17`) en un solo lugar; editar términos sin actualizarla
corrompía el audit trail.
→ Fuente única `_consent-version.js` (backend) + constante espejo en el frontend, ambas
documentadas para bumpearlas juntas. Mismatch cliente/servidor se loguea (frontend stale).

### M4 — Eliminado `'unsafe-inline'` de `script-src`
→ Todo el JS inline (1500+ líneas) extraído a `app.js`; los 27 handlers `onclick/onchange`
convertidos a event delegation con `data-action`. CSP de `script-src` ahora sin
`unsafe-inline`. (`style-src` lo mantiene: 31 `style=` inline que no ejecutan JS.)

### M5 — Headers de seguridad en las funciones
Bloque `[[headers]]` explícito para `/.netlify/functions/*` con `X-Content-Type-Options`,
`Referrer-Policy`, `X-Frame-Options` (las funciones además los ponen en código).

---

## Archivos nuevos en v6
- `netlify/functions/_store.js` — estado compartido (Redis + fallback memoria)
- `netlify/functions/_consent-version.js` — fuente única de versión de consentimiento
- `public/app.js` — JS extraído del HTML (para CSP sin unsafe-inline)
- `public/api-404.json` — respuesta 404 JSON para rutas /api desconocidas

## Pendiente antes de go-live (no es código)
1. Probar UNA llamada real a Claude con el SDK 0.102 (C1).
2. Crear la base Upstash Redis y poner las credenciales (C2) — sin esto el anti-replay
   sigue siendo solo "en memoria".
3. Conectar `queueRefund` a un proceso real de reembolso (hoy registra en Redis; falta
   el job/persona que procese la cola).
4. Revisión legal de los términos (sin cambios desde v5 salvo versión).
