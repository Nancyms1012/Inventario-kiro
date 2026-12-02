# Inventario de proyectos de Nancy (Nancyms1012)

Generado el 29 nov 2026 a partir de los 33 repositorios de GitHub (actualizado el mismo dia con los cambios de cronometro-ciclismo). Las fechas son del último push. Las URLs se probaron con una petición real el mismo día. "(deducido)" significa que la información sale del nombre o de los archivos del repo, no de un README.

## La Copa / ANCM (ligados entre sí)

| Repo | Funcionalidad | URL | Se liga con | Última actualización |
|---|---|---|---|---|
| MTB-Costa_Rica (rama `sitio-web-nuevo`) | Sitio oficial ANCM / La Copa | https://mtbcostarica.org | Sus botones "Inscribirme" y los QR llevan a inscripciones.raceclubhub.com | 27 nov 2026 |
| formulario-inscripciones | Inscripciones a La Copa, panel admin y consolidado VI vs VII | https://inscripciones.raceclubhub.com (admin en `/admin`) | Centro del sistema. Lo usan el sitio ANCM, admin-central, boxes-app y checkin-app. Comparte Supabase con control-evento | 27 nov 2026 |
| control-evento | Cronometraje: cronograma, control, tracking y /vivo | https://control.raceclubhub.com | Lee los corredores inscritos de la BD de formulario-inscripciones | 27 nov 2026 |
| admin-central | Panel con login que da acceso a los módulos | Sin URL propia encontrada | Enlaza a inscripciones (`/admin`), control-evento y los demás módulos. Usa la tabla `usuarios_evento` de Supabase | 31 oct 2026 |
| boxes-app | Parrilla de salida, SPEAKER y DNS para jueces | https://boxes.raceclubhub.com (error 522, no responde) | Consulta inscripciones. Se abre desde admin-central | 26 sep 2026 |
| checkin-app | Check-in con escaneo QR de corredores de La Copa | Sin URL propia encontrada | Consulta inscripciones | 26 sep 2026 |

## Ciclismo (independientes de La Copa)

| Repo | Funcionalidad | URL | Se liga con | Última actualización |
|---|---|---|---|---|
| control-etapas | Control de vueltas por etapas: tiempos, metas volantes, montaña, equipos y puntuación | https://control-etapas.pages.dev | Independiente. Solo localStorage | 29 nov 2026 |
| lista-participantes | Registro público de participantes (cédula, talla), admin con puestos y CSV | https://lista-participantes.pages.dev | Independiente. Workers KV | 23 nov 2026 |
| nombramientos | Dashboard Comisión Disciplinaria AJUCI - Nombramientos | https://nombramientos.pages.dev | Se relaciona con el repo AJUCI | 27 nov 2026 |
| AJUCI (rama `documentos-comision`) | Documentos de la Comisión Disciplinaria (plan, protocolo, reglamento) y script `Codigo.gs` | Sin sitio | Google Apps Script. Alimenta nombramientos | 27 nov 2026 |
| dictar-dorsales | Dictado de dorsales por voz, agrupados por categoría, offline | https://dictar-dorsales.raceclubhub.com (no respondió) | Independiente | 19 sep 2026 |
| comisario | Tareas del comisario principal, con vista de solo lectura para el equipo | Cloudflare Worker `comisario`. URL real no confirmada | Independiente. Workers KV | 9 sep 2026 |
| control-competencia | Control de dos competencias simultáneas, importación CSV, respaldo JSON | https://nancyms1012.github.io/control-competencia/ | Independiente | 25 oct 2026 |
| cronometro-ciclismo | Cronometro para atletismo y ciclismo: modo clasico (Atletismo, XCM) y modo por vueltas (XCC, XCO, XCE) con regla del 80%, DNF/-X lap, premiacion con filtro por sexo y menu flotante. Ver HANDOFF.md del repo | https://nancyms1012.github.io/cronometro-ciclismo/ | Independiente de La Copa. Plan: Supabase en proyecto aparte | 29 nov 2026 |
| reloj-contra-ciclismo | Reloj contra reloj (deducido) | https://nancyms1012.github.io/reloj-contra-ciclismo/ | Independiente | 8 jul 2026 |
| Resultados-ciclismo | Página de resultados con búsqueda por dorsal, nombre o categoría | https://raceclubhub.com (dominio configurado, no responde) | Sitio antiguo de resultados | 14 jul 2026 |
| inscritos | Repo vacio. El subdominio inscritos.raceclubhub.com no existe en el DNS; la lista publica de inscritos vive en https://inscripciones.raceclubhub.com/inscritos (repo formulario-inscripciones) | Sin URL propia | Ver formulario-inscripciones. Candidato a borrar | 11 jul 2026 |
| ciclismo-alfa (privado) | Sitio de la Asociación de Ciclismo Alfa con galería, guía técnica e inscritos | Sin URL pública detectada | Independiente | 19 jun 2026 |

## Triatlón / XTERRA y otros

| Repo | Funcionalidad | URL | Se liga con | Última actualización |
|---|---|---|---|---|
| QR | Check-in XTERRA Costa Rica con QR, WhatsApp y correo | https://checkin.raceclubhub.com (Worker `triatlon-checkin`) | Independiente de La Copa. Workers KV y Resend | 28 ago 2026 |
| Noctis (privado) | App móvil de control de puerta para eventos de música electrónica (Expo / React Native) | Sin URL | Posible backend propio, no verificado | 7 ago 2026 |
| Noctis-Web-App | Versión web de Noctis (React + Vite). README de plantilla | Worker `noctis-web-app`. URL no probada | Probablemente Noctis | 9 ago 2026 |

## Personales, familia y estudio

| Repo | Funcionalidad | URL | Se liga con | Última actualización |
|---|---|---|---|---|
| quincenal-app (QuincenaApp) | Gastos por quincena: deudas, compras, gastos fijos, historial, export CSV/PDF, backup JSON | https://nancyms1012.github.io/quincenal-app/ | Solo localStorage. Pendiente Supabase | 29 nov 2026 |
| lista-compras | Lista del súper, compras a futuro, compras reales, órdenes por internet e histórico | https://lista-compras-1e5.pages.dev | API de tipo de cambio open.er-api.com | 27 nov 2026 |
| cierre-caja | Fondo y facturas de eventos, saldo, impresión/PDF | https://cierre-caja.pages.dev | Solo localStorage | 14 oct 2026 |
| Horas-Extra | Control de horas extra con quincenas y feriados de CR | https://overtime.raceclubhub.com | Supabase propia. Cloudflare Worker (wrangler) | 27 nov 2026 |
| glicemia-app (SugarTrack) | Glicemias e insulina, gráficas, respaldo y PDF para el médico | https://glicemia.raceclubhub.com y https://glicemia-app.pages.dev | Supabase propia | 29 nov 2026 |
| EnglishUp | PWA para aprender inglés con XP y niveles | https://englishup.raceclubhub.com | Supabase propia, Google OAuth, Resend | 27 nov 2026 |
| app-resumen-estudio | Asistente de estudio: resúmenes, flashcards y preguntas con IA | https://study.raceclubhub.com y https://app-resumen-estudio.pages.dev | API de Gemini y Workers KV | 27 nov 2026 |
| calculo-muebles | Cortes de madera/melamina y habitación vista desde arriba | https://calculo-muebles.pages.dev | Complementa a acomodo-cuarto | 11 nov 2026 |
| acomodo-cuarto | Planificador para acomodar los muebles del cuarto a escala | https://nancyms1012.github.io/acomodo-cuarto/planner.html | Complementa a calculo-muebles | 7 nov 2026 |
| step-counter | Contador de pasos con gráficas, PWA (deducido) | https://step-counter.pages.dev (título "React App") | Independiente | 7 ago 2026 |
| Guia-rapida | Guía rápida del radio UV-5R en HTML y PDF (deducido) | https://nancyms1012.github.io/Guia-rapida/ | Independiente | 12 ago 2026 |

## Dependencias compartidas
- **Supabase de La Copa** (`ijqalxopeqyqfzwpfmfj`): formulario-inscripciones, control-evento y admin-central.
- **Supabase propias, separadas:** EnglishUp, SugarTrack y Horas-Extra.
- **Cloudflare Workers KV:** app-resumen-estudio, lista-participantes, comisario y QR.
- **Solo localStorage, sin backend:** el resto de las apps.

## Pendientes de revisar
1. boxes.raceclubhub.com da error 522.
2. raceclubhub.com (dominio raíz) no responde y quedó asignado al repo viejo Resultados-ciclismo.
3. dictar-dorsales.raceclubhub.com y comisario no respondieron.
4. No se encontró URL de admin-central ni de checkin-app.
   (inscritos.raceclubhub.com no existe: usar inscripciones.raceclubhub.com/inscritos)
5. checkin.raceclubhub.com es el check-in de XTERRA (repo QR), no el de La Copa.
