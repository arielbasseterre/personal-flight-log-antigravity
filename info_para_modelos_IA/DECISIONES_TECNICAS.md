# Decisiones Técnicas — Personal Flight Log

## ¿Por qué redirect checkout y no CardPayment Brick de MP?

**Problema**: La sandbox de MP rechazaba todos los card tokens con `"Card token service not found"` (tanto API v1 como v2).
**Solución**: Redirect checkout vía `PreApprovalPlan.create()` → `init_point`. El usuario completa el pago en el sitio de MP y es redirigido de vuelta.
**Lección**: No intentar usar Brick de MP en sandbox para suscripciones — no funciona. Redirect checkout es más simple y fiable.

## ¿Por qué Brevo y no Resend?

Resend se usó originalmente para las Edge Functions de Supabase, pero:
- Resend usa `onboarding@resend.dev` como sender — solo puede enviar al email registrado hasta verificar dominio
- Las Edge Functions dependían de webhooks de Supabase que se pierden al restaurar la BD
- Brevo permite usar `gringo.soft.ar@gmail.com` como sender directo
- Brevo tiene mejor dashboard de tracking

**Estado actual**: Resend está legacy, no activo. Todo usa Brevo desde `server.ts`.

## ¿Por qué no hay heartbeat automático de Brevo? (18/11/2026)

**Contexto**: Brevo avisó que la cuenta podía suspenderse/eliminarse por falta de uso.

**Política real de Brevo (plan Free)** — [*About the deletion of inactive Free plan accounts*](https://help.brevo.com/hc/en-us/articles/4410311028626):
- Las cuentas **Free** que no se usan durante **4 meses** se **eliminan** (GDPR). No se pueden recuperar.
- Avisos por email a **30, 15, 7 y 1 día** antes.
- **Cualquier login reinicia el período.** También cuenta como actividad cualquier **envío real** (transaccional o automatización).
- Un `GET`/ping HTTP **no cuenta**: tiene que ser un envío real.

**Por qué la cuenta quedó inactiva**: en la V2 Brevo solo se usa en el **registro de un usuario nuevo** (`notifyNewUser`) y en el **reporte de bug**. La app es solo con pago, así que pueden pasar meses sin registros → 0 envíos.

**Decisión**: **no** se implementa un heartbeat automático (se evaluó un workflow de GitHub Actions que mandaba 1 mail real por mes y **el usuario lo descartó**). La mitigación es **entrar al dashboard de Brevo** periódicamente: el login del 18/11/2026 reinició el contador (~vencía 18/03/2027, primer aviso ~18/02/2027).

**Si algún día se quiere automatizar**: un `cron` mensual que haga `POST https://api.brevo.com/v3/smtp/email` con la API key **solo hacia `gringo.soft.ar@gmail.com`**. Nunca a direcciones ajenas: los *hard bounces* (>0,2%) son lo que realmente suspende cuentas.

## ¿Por qué sin React Router (navegación por estado)?

**Motivo**: La app es una **PWA web** (sin build nativo). React Router puede causar problemas con:
- URLs deep-link / rutas relativas vs absolutas
- Service Worker cacheo de rutas
- Recarga en SPA servida por Express (`app.get("*")`)
**Alternativa**: Estado `screen` en App.tsx con renderizado condicional. Más simple, predecible, y compatible con mobile.

## ¿Por qué Playwright y no puppeteer?

Playwright:
- Soporte nativo de Microsoft, actualizaciones frecuentes
- API más limpia y moderna
- `ignoreHTTPSErrors` fácil de configurar
- Buen soporte en Docker (imagen oficial `mcr.microsoft.com/playwright`)
- Timeouts y network idle handling más predecibles

## ¿Por qué un solo `server.ts` monolítico?

**Contexto**: Comenzó como un backend pequeño y creció orgánicamente.
**Razón**: Simplicidad de deploy (un solo archivo, tsx lo corre directo). No requiere build step ni routers modulares.
**Consecuencia**: V2 tiene ~2356 líneas. Si sigue creciendo, convendría dividir en:
- `routes/` (ANAC, MP, ARMS, email, calendario)
- `services/` (Brevo, Playwright, Supabase)
- `helpers/` (ICS, PDF, formatos)

## ¿Por qué el callback de MP parsea la URL con regex?

**Problema**: MP redirige a la URL `...callback?external_reference=UUID?preapproval_id=ID`. El segundo `?` en vez de `&` rompe el parser estándar de URL de Express.
**Solución**: Extraer parámetros con regex directamente de `req.url`:
```typescript
const matchPreapproval = urlStr.match(/[?&](?:preapproval_id|id)=([^&?]+)/);
```
**Lección**: No confiar en que MP respete estándares de URL. Siempre parsear la URL cruda.

## ¿Por qué ignorar errores SSL en Playwright en Render?

**Problema**: En Render, el reloj del servidor puede desviarse (clock drift), causando falsos positivos de certificado SSL vencido.
**Solución**: `ignoreHTTPSErrors: true` en `browser.newContext()`.
**Riesgo**: Bajo — solo afecta al tráfico hacia ANAC y ARMS, no hay datos sensibles en tránsito que no estén ya cifrados.

## ¿Por qué se discontinuó la V1? (27/10/2026)

**Historia**:
1. V1 se creó primero (sin roster).
2. Se añadió roster ARMS + calendario en la V2.
3. Se mantuvieron ambas versiones mientras hubo usuarios en cada una.
4. La V1 se quedó sin usuarios activos.

**Decisión**: se **discontinuó la V1** y la V2 es la única versión mantenida.

**Consecuencia**: desaparece la obligación de replicar cambios de seguridad/estructurales en dos lugares (antes existía la `NOTA: Revision cruzada entre versiones` en `ai_context.md`, hoy obsoleta). Todo cambio va únicamente a este repositorio.

**Deuda que se saldó al discontinuarla**: la V1 seguía en `mcr.microsoft.com/playwright:v1.59.1-jammy` (imagen publicada el **2026-04-01**). Los tags de las imágenes de Playwright son inmutables, así que reconstruirla **no** habría actualizado su Node: se habría quedado con la versión de abril 2026, anterior a los parches de seguridad del 21/10/2026. Se retiró en lugar de actualizarla.

**Nota**: el código de la V1 queda en `D:\app Antigravity\personal-flight-log sin roster` como archivo histórico. No editarlo ni pushear (dispararía un deploy en su servicio de Render).

## ¿Por qué `SUPABASE_SERVICE_ROLE_KEY` y no la anon key en server.ts?

**Motivo**: La service role key bypasea RLS. Como todos los endpoints del server son operaciones admin (crear usuarios, insertar registros), necesitan este permiso. La anon key solo se usa en el frontend con RLS activo.

**Riesgo**: Si alguien obtiene la service role key, tiene acceso total a la BD. Por eso solo está en el servidor y en Render Dashboard, nunca en el frontend ni en el repositorio.

## ¿Por qué el webhook de MP siempre responde 200?

**Comportamiento de MP**: Si un webhook responde con error (4xx/5xx), MP reintenta el envío múltiples veces durante horas, generando logs espurios y posibles race conditions.
**Solución**: Todos los webhooks responden 200 aunque haya error interno. El error se loguea pero no se devuelve a MP.

## ¿Por qué la navegación usa `localStorage` flags en vez de context?

**Ejemplo**: Al hacer clic en la card de suscripción, se setea `localStorage.setItem('scroll_to_subscription', 'true')` antes de navegar a `'perfil'`, y ProfileScreen lo lee y hace scroll.

**Motivo**: El flag sobrevive aunque el componente se monte/desmonte (lo cual pasa seguido con renderizado condicional). Context se perdería si el screen cambia antes de que el target termine de montarse.
