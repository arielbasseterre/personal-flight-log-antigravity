# AGENTS.md — Personal Flight Log

## Stack
- **Frontend**: React 19 + TypeScript + Vite 6 + Tailwind CSS 4 + shadcn/ui
- **Backend**: Express 4 + tsx (TypeScript runtime, single `server.ts`)
- **DB**: Supabase (PostgreSQL + Auth + Storage)
- **Pagos**: Mercado Pago SDK (`mercadopago` 3.x)
- **Email**: Brevo API (ex Sendinblue)
- **Scraping**: Playwright 1.64.1 (Chromium headless)
- **Mobile**: PWA instalable (sin build nativo; `@capacitor/core|filesystem|share` se usan desde la web)
- **Hosting**: Render (Docker, Playwright image)
- **PDF**: @react-pdf/renderer + PDF.js

## Estructura raíz
```
server.ts              → Servidor Express (~3326 líneas)
src/App.tsx            → Componente principal (navegación por estado)
src/components/        → 12 screens
api/arms-scraper.ts    → Scraper ARMS (Playwright)
api/sync-anac.ts       → Helper sincronización ANAC
airports.csv           → FUENTE ÚNICA de aeropuertos (64, embebido via ?raw)
supabase/schema.sql    → Schema BD consolidado (V2)
Dockerfile             → mcr.microsoft.com/playwright:v1.64.1-jammy
src/utils/anacMappings.ts  → Mappings ANAC centralizados + getAnacCode()
src/utils/airports.ts      → Cache O(1) lazy-load airports.csv + resolveAirportCode()
```

## Versión activa: solo V2 (desde el 27/10/2026)

| Dato | Valor |
|---|---|
| Versión mantenida | **V2** (`personal-flight-log-antigravity-render.onrender.com`) |
| Repo | `arielbasseterre/personal-flight-log-antigravity` (rama `main`) |
| Roster ARMS | Completo + ICS/WebCal |
| CORS | Restringido |
| Helmet | Sí |

La **V1 (sin roster)** fue **discontinuada el 27/10/2026**: se quedó sin usuarios activos y ya no se actualiza.
Su código queda en `D:\app Antigravity\personal-flight-log sin roster` como archivo histórico:
**no editar ni pushear** (su servicio de Render redeployaría). Ya no hay cambios que replicar entre versiones.

## Aeropuertos (fuente única: airports.csv)
- **`airports.csv` es la ÚNICA fuente** (64 aeropuertos, importado con `?raw`). La tabla Supabase `airports` fue **ELIMINADA** (2026-07-31). Prohibido reintroducir `dbAirports`, `airports_cache` o `supabase.from('airports')`.
- Eliminados: `AIRPORTS.MD` (dump ANAC), `seed_airports.ts`, `src/lib/airports.ts`.
- Columnas: `iata_code,icao_code,anac_code,name,city` → `key_code = anac_code || iata_code`.
- **El Calafate = `ECA`**: CSV `FTE,SAWC,ECA`. `CAL` es OTRO aeropuerto (Campo Arenal) → NUNCA mapear FTE→CAL.
- `ANAC_MAPPINGS` centralizado en **`src/utils/anacMappings.ts`** (single source of truth, exporta `ANAC_MAPPINGS` + `getAnacCode()`). Usado por `server.ts`, `api/sync-anac.ts`, `api/arms-scraper.ts`.
- `ANAC_TO_IATA` (import de roster): `ECA→FTE` (se eliminó `CAL→FTE`).
- **Código canónico guardado = IATA** (`resolveToAnac` en LibroScreen/LibroTcpScreen devuelve `iata_code`; FTE queda FTE). La conversión a código ANAC ocurre SOLO en el sync (`mapAirportCode` en LibroScreen + `ANAC_MAPPINGS` en server).
- **Cache O(1) lazy-load** en **`src/utils/airports.ts`**: carga `airports.csv` una vez al primer uso, construye `Map<string, Airport>` indexado por IATA/ICAO/ANAC/nombre/ciudad (276 keys). Exporta `ensureAirportsLoaded()`, `resolveAirportCode()`, `getAllAirports()`. `server.ts` y `api/sync-anac.ts` usan `resolveAirportCode()` (O(1) vs O(n) anterior). Validación import masivo idéntica.
- **Validación en import masivo**: `BulkImportModal.tsx` y `validateImportLog` (server.ts) normalizan origen/destino → IATA matcheando por IATA/OACI/ANAC/nombre/ciudad (sin acentos). Si no resuelve → error `Origen desconocido: "X"` / `Destino desconocido: "X"` y la fila queda deseleccionada. El server lee `airports.csv` con `fs/promises` (cache en `AIRPORT_MAP` via `ensureAirportsLoaded()`).

## Sync ANAC — Edición de vuelos (detalles críticos)
- **Columna `flight_logs.anac_vuelo_id` (BIGINT)**: `vueloTripulanteID` vigente de ANAC por vuelo. Es la clave anti-duplicados.
- **ANAC "Edit" = borrar + crear** (ID nuevo cada vez) y responde solo `true` → tras un Edit hay que **re-resolver el ID** (client post-sync: match fecha+matrícula+ruta contra `GetPagedList`) y persistirlo.
- **Endpoints nuevos**: `POST /api/edit-anac` y `/api/edit-anac-tcp` (usan **`axios.put`** a `VueloTripulante/Edit` — POST da "The requested resource does not support http method 'POST'"; fallback `cadam.anac.gob.ar/Cadam/api/VueloTripulante/Edit`); `POST /api/get-anac-log-detail` (GET `VueloTripulante/Get?id=X`).
- **`GetPagedList` NO expone `horasDia/Noche`, `observaciones`, `autoridadCertificante`** (undefined) → esos campos se comparan con el **detalle `Get?id=`** (concurrencia 5, `mergeAnacDetail`). Solo se pide el detalle para vuelos matcheados que el listado no marcó.
- **`listFlightDiffs`**: horas/aterrizajes solo si ANAC trae valor (epsilon 0.01); fechas 16 chars; matrícula; ruta contra desc (trae el ICAO "SAZS" → `localAirportCodes` IATA/OACI/ANAC); observaciones (ambos no vacíos); clase/potencia (ambos con valor); autoridadCertificante (por `autoridadCertificanteID` del detalle, o rol reconocido — si ANAC devuelve persona, no marca); finalidad por nombre (siglas ≥3). **NUNCA comparar `marcaModelo`** (ANAC lo llena por su cuenta).
- **TCP: NOMBRE CERTIFICANTE = `observaciones`** (`certifier_name` → `observaciones`); ROL (`certifier_role_id`) → `autoridadCertificanteID`.
- **`handleSyncANAC`**: FASE 1 crea (lotes 50) → FASE 2 edita. Modal con "Nuevos (a crear)" + "Modificados (a actualizar)". Mensaje "X nuevos, Y actualizados, Z con error".
- Comparación TCP anti-duplicados: match matrícula tolerante a vacío (igual que pilotos).
- Aviso al editar: "Recuerda volver a sincronizar con ANAC para enviar los cambios realizados en este vuelo."

## Convenciones de código
- **Navegación**: Sin router — estado `screen` en App.tsx + renderizado condicional
- **Estilos**: Tailwind CSS v4 + clases utilitarias `cn()` de `tailwind-merge`
- **API calls**: `fetch` nativo en frontend, `axios` en backend
- **Env vars**: `process.env.VAR` en server.ts, `import.meta.env.VITE_VAR` en frontend
- **Logging**: `console.log("[ETIQUETA] mensaje")` con etiquetas tipo `[TRIAL]`, `[NOTIFY]`, `[REPORT]`, `[MP_CALLBACK]`
- **Emails**: Brevo API via helpers `sendBrevoEmail()` y `notifyNewUser()` en server.ts

## Comandos
```bash
npm run dev              # Servidor + Vite hot-reload
npm run build            # Build producción
npm run lint             # tsc --noEmit
```

## API Keys

Las API keys no están documentadas en texto plano por seguridad.
Están seteadas en:
- **Render Dashboard** → Environment → cada servicio tiene sus variables de entorno
- **Local**: en `.env` (gitignored)

Si como modelo necesitás una key para proponer un cambio, indicá que el usuario debe copiarla desde Render Dashboard o el `.env` local. **Nunca** sugerir hardcodear keys en el código.

## Reglas de seguridad
- NO hardcodear tokens en el código (usar env vars)
- NO commitear `.env`
- Supabase `SUPABASE_SERVICE_ROLE_KEY` bypasea RLS — usarla solo en server.ts
- CORS restringido a orígenes conocidos
- Siempre validar inputs del cliente en server.ts

## Servicios externos y cuentas
| Servicio | Cuenta/Key |
|---|---|
| Supabase | `mexnmpbpqtccaulekupo.supabase.co` |
| Brevo | `(ver BREVO_API_KEY en Render Dashboard)` |
| MP token | `(ver MP_ACCESS_TOKEN en Render Dashboard)` |
| Gemini | `(ver GEMINI_API_KEY en Render Dashboard)` |
| Render V2 | `personal-flight-log-antigravity-render.onrender.com` |
| Admin email | `gringo.soft.ar@gmail.com` |

## TCP Flight Log (Tripulante de Cabina de Pasajeros)
- `src/components/FlightLogTcpPDF.tsx` — PDF 16 col, A4 landscape, 15 reg/pág, paginación con acumulación
- `src/components/LibroTcpScreen.tsx` — Full TCP screen (~2749 líneas): Excel, ANAC sync, historial, reset
- `LibroScreen.tsx` es referencia para lógica de sync ANAC y paginación
- `rowsPerPage = 15`, `getCumulativeTotals(pageIndex)` para totales acumulados
- Excel layout referenciado de `planilla modelo tcp.xlsx` (merged cells, row heights, borders, textRotation 90° solo FINALIDAD/ATERRIZAJES)
- Total rows: `parseFloat(...toFixed(1))` (número, no string)
- Top border row 2: medium edge-to-edge 16 cols
- Post-save → `setActiveTab('historial')`, tab state hardcodeado, sin localStorage
- FOLIO RVA opcional con warning; reset registros suma totales e incrementa folio
- **exportExcel types**: usar `vertical:'middle'` (exceljs NO acepta 'center') y `style: undefined` (no `''`) para lados sin borde (BorderStyle)

## Detalles críticos para evitar errores recurrentes
1. **MP callback**: MP concatena `?preapproval_id=X` con `?` en vez de `&` — usar regex sobre `req.url`, no `req.query`
2. **Brevo IP**: Render IP `74.220.48.29` + 7 rangos CIDR de Render deben estar autorizados en Brevo → Security → Authorised IPs. Los CIDR se agregan manualmente (la importación CSV solo acepta IPs individuales). Ver rangos en `ERRORES_CONOCIDOS.md` sección 1.
3. **Playwright**: Usar `ignoreHTTPSErrors: true` en Render por clock drift
4. **Webhooks MP**: Siempre responder 200 aunque haya error (MP reintenta si ve error)
5. **Trial / vencimiento**: la V2 no tiene trial de registro (el `register-with-trial` era exclusivo de la V1 discontinuada). La renovación automática de prueba (+30 días) y su banner se **eliminaron el 16/12/2026**: al vencer la suscripción (trial o pago) la app muestra `SubscriptionExpiredScreen` con el botón para renovar/pagar vía Mercado Pago.
6. **MP PreApprovalPlan**: usar `back_url` (singular, string) en el body, NO `back_urls`. Nunca concatenar `&back_url=` al `init_point` (rompe el checkout).
7. **ANAC sync TCP payload**: tipos numéricos (`horasDia`, `horasNoche`, `autoridadCertificanteID`, `finalidadID`), `origenPersonalizado`/`destinoPersonalizado` = null, incluir `vueloTripulanteID` (se descubre antes del loop vía `VueloTripulante/GetPagedList` con **`tipoTrip=TCP`**) y `vueloTripulanteIDs: null`. Sync en lotes de 50 + reintentos + barra de progreso.
8. **Límite 500 registros/usuario** (aviso amber a 420): aplica en guardado manual (piloto + TCP, cuenta `logs.length` total) e import masivo (cliente + server).
9. **Horas OACI**: tabla ANAC exacta (`minutesToOACI`/`elapsedToOACI`/`rawToOACI`): 0-2→0.0, 3-8→0.1, 9-14→0.2, 15-20→0.3, 21-26→0.4, 27-33→0.5, 34-39→0.6, 40-45→0.7, 46-51→0.8, 52-57→0.9, 58-60→1.0.
10. **Matrícula**: estricto `XX-XXX` (5 letras) — validación en manual + import; normalización `LVKCE`→`LV-KCE`.
11. **Suscripción**: `refreshSub` en App.tsx siempre fetchea sin caché; suscripción vencida → pantalla roja `SubscriptionExpiredScreen` con botón de renovación (Mercado Pago). Sin renovación automática.
12. **Calendario ICS**: incluir `NAME:` (RFC 7986) además de `X-WR-CALNAME` (Google no muestra nombre sin NAME).
13. **server.ts creció mucho**: ~3383 líneas — considerar dividir en módulos si sigue creciendo.
14. **ANAC Edit = PUT**: `VueloTripulante/Edit` NO acepta POST ("does not support http method 'POST'"). Usar `axios.put` en `/api/edit-anac*`.
15. **ANAC Edit borra+crea**: cada edit genera un `vueloTripulanteID` nuevo y responde `true` (sin ID). Tras sync, re-resolver el ID (fecha+matrícula+ruta) y persistirlo, o el vuelo vuelve a aparecer como "Modificados" (loop de re-ediciones).
16. **`GetPagedList` omite horas/observaciones/autoridad**: para detectar cambios en esos campos usar `Get?id=` (detalle). `autoridadCertificante` del listado puede traer nombre de persona → comparar por `autoridadCertificanteID` del detalle.
17. **Falsos positivos de comparación**: no comparar `marcaModelo` (ANAC lo llena); horas/aterrizajes solo si ANAC trae valor; siglas de finalidad cortas ("I") son substrings de todo → comparar por nombre con sigla ≥3.
18. **Render detrás de proxy**: `app.set('trust proxy', true)` es obligatorio (Express) — Render agrega `X-Forwarded-For` y sin esto `express-rate-limit` lanza `ERR_ERL_UNEXPECTED_X_FORWARDED_FOR` (rompía syncs masivos en producción). Agregar manejador global de errores (`app.use((err, req, res, next) => ...)`) para que un error no tumbe el proceso a mitad de un sync largo.
19. **Regla de oro rol↔payload**: `profile.role` = `piloto_fb`/`tcp_fb`. El descubrimiento de `vueloTripulanteID` en `sync-anac-tcp` usa `tipoTrip=TCP` (NO `TM`, que agarraba el ID de piloto y desasociaba los vuelos TCP). Nunca enviar payloads del rol equivocado.
20. **Roster ARMS scraper (`api/arms-scraper.ts`, solo V2)**: setear el rango con la API del jQuery Datepicker (no `input.value` directo → ARMS usa rango por defecto → tabla vacía); tras VIEW, **polling** hasta que el grid tenga >1 fila (AJAX); regex de fecha con día `\d{1,2}` y escanear hasta 6 celdas.
21. **`page.evaluate` y esbuild/tsx (`__name`)**: en los callbacks NO definir **funciones con nombre** internas (`const setDate = ...` → esbuild inyecta `__name` que no existe en el browser → `ReferenceError: __name is not defined`). Usar **arrows inline sin funciones nombradas** (los strings rompen el paso de argumentos). Afecta a `api/arms-scraper.ts` (corre con tsx).
22. **Dockerfile**: `DEBIAN_FRONTEND=noninteractive` + `TZ` ANTES de `apt-get install tzdata` — sin esto, tzdata cuelga el build con un prompt interactivo. Sincronizar reloj con `ntpdate` (ANAC rechaza "ajusta la hora de su sistema" por clock drift).


23. **Nuevos módulos compartidos (Ago-2026)**:
   - **src/utils/anacMappings.ts**: Single source of truth para ANAC_MAPPINGS + getAnacCode(). Usado por server.ts, api/sync-anac.ts, api/arms-scraper.ts. Elimina duplicación de 80+ líneas.
   - **src/utils/airports.ts**: Cache O(1) lazy-load del airports.csv. Carga una vez, construye Map (276 keys por IATA/ICAO/ANAC/nombre/ciudad). Exporta ensureAirportsLoaded(), resolveAirportCode(), getAllAirports(). Reemplaza resolveAirportCodeServer en server.ts y mapAirportCode en api/sync-anac.ts (O(n) a O(1)).
   - **telegram/index.ts — Pool browser cron ARMS**: 1 chromium.launch() + browser.newContext({ storageState }) por usuario (contexts aislados). Ahorro: ~70% RAM, ~50% tiempo cron, ~70% minutos GitHub Actions.
   - **Fix arms_password_enc upsert en server.ts**: Solo actualiza arms_password_enc si hay password nuevo (primera vez o cambio credenciales). Evita borrar la contraseña cifrada al hacer sync usando sesión guardada.
24. **UI/UX fixes (Ago-2026)**:
   - **ArmsRosterScreen header restructure**: Eliminados "Roster ARMS" y "Mi Calendario" del header sticky. Botones (Exportar, Telegram, Sincronizar) centrados horizontalmente (`flex items-center justify-center gap-2 flex-wrap`). Subtítulo "Calendario" (14px, blanco, mt-6) movido debajo de los botones dentro del flex-col.
   - **Header spacing fix (todas las pantallas con Header compartido)**: `pt-16` (64px) en Header + `mt-4` (16px) en `<h1>` título → ~80px separación del borde superior. Afecta: Pilotos, TCP, Libro TCP, Libro Piloto, Roster, Changelog.
   - **Flechas retroceso removidas**: Eliminado `onBack` del Header en Pilotos, TCP, Libro (TCP y Piloto), Roster. Navegación solo vía barra inferior. Componente Header ya maneja caso sin `onBack` (espaciador `w-10` para mantener centrado).
   - **Espaciado contenido**: `pt-4` agregado a contenedores `flex-1 overflow-y-auto` en Pilotos, TCP, Roster, Libro (TCP y Piloto).

25. **Supabase performance issues documentados (Ago-2026)**:
   - `fetchData` en App.tsx: 5 queries secuenciales (auth → logs → fallback logs → profile → fallback email) sin límite ni paralelismo
   - Query `flight_logs` sin LIMIT → trae TODOS los logs del usuario
   - Sin AbortController/timeout → queries pueden colgarse indefinidamente (explica "Sincronizando..." infinito)
   - `supabase!` force unwrap en `handleLogout` (App.tsx:1692) → rompe si client es null
   - Catch silencioso en `refreshSub` (línea 1573) oculta errores reales
   - Fixes recomendados: LIMIT 50, Promise.all para paralelizar, AbortController 15s, optional chaining, logging de errores
26. **Offline pull-to-refresh logout fix (Ago-2026)**:
   - **Problema**: En Android PWA, pull-to-refresh nativo offline causaba reload -> getSession fallaba -> logout + imposibilidad de re-login sin internet.
   - **Fix 1 - CSS**: `overscroll-behavior: none; overscroll-behavior-y: none` en `src/index.css` (html, body, #root) -> deshabilita pull-to-refresh nativo completamente.
   - **Fix 2 - Auth offline-aware**: `getSession` y `onAuthStateChange` en `App.tsx` ahora detectan `!navigator.onLine` y recuperan usuario de `localStorage['cached_user']` en lugar de limpiar sesion.
   - **Fix 3 - User cache**: Nueva funcion `cacheUser()` persiste usuario en `localStorage['cached_user']` en login/logout; handlers recuperan de cache si offline.
   - **Decision**: Pull-to-refresh nativo **deshabilitado intencionalmente** (comportamiento actual). Si se desea restaurar en el futuro, implementar pull-to-refresh personalizado que verifique `navigator.onLine` antes de recargar.
