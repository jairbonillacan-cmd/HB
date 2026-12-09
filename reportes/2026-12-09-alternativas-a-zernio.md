# Alternativas a Zernio: APIs unificadas de redes y costo de cambiar

**Fecha:** 9 de diciembre de 2026 · **Idioma:** español · **Relacionado:** `2026-12-09-fundamentos-v2.md` (sección 3, riesgo Zernio; D18 workspaces) y `2026-12-09-redes-y-canales.md` (barreras de integraciones propias)

Hubly depende de Zernio para publicar. El riesgo de proveedor (R1 en fundamentos v2) se reduce si se sabe **qué alternativas existen, cuánto costarían y qué tan caro sería cambiar**. Este reporte lo compara. **No elige** proveedor ni estrategia.

**Marcas:** **[H]** página oficial del proveedor revisada el 9 de diciembre de 2026 · **[P]** comparativa escrita por un competidor (sesgo comercial) · **[O]** opinión o cálculo mío · **⚠️** en conflicto o sin confirmar.

---

## 1. Resumen ejecutivo

1. **Hay dos modelos de cobro y cambian todo el margen.**
   - **Por cuenta o perfil:** Zernio, Ayrshare, Upload-Post.
   - **Por volumen de publicaciones con cuentas ilimitadas:** bundle.social, Post for Me.

   Las agencias publican poco por cuenta: la mediana es de 1.5 publicaciones por perfil a la semana (Vista Social, ver competencia). Por eso **el cobro por publicación sale mucho más barato a escala** [O, cálculo en la sección 3].

2. **Con 100 agencias el rango es de ~$400 a ~$2,600 USD al mes** según el proveedor (cálculo en la sección 3). Zernio queda en el extremo caro de ese rango para el patrón de uso de agencias [O]. Esto **no considera** diferencias de funciones (analíticas, bandeja de mensajes, WhatsApp), madurez ni confiabilidad.

3. **Las funciones no son equivalentes.**
   - Zernio incluye analíticas, mensajes, WhatsApp, anuncios y automatizaciones [H, Z6].
   - bundle.social incluye comentarios y 15 redes [H, Z2].
   - Post for Me es sobre todo publicación [H, Z5].
   - No confirmé qué analíticas da cada alternativa ⚠️. Comparar solo precio es engañoso.

4. **El costo real de cambiar es reconectar cuentas.** Con la app OAuth del proveedor, los tokens viven en esa app. Cambiar de proveedor obliga a que **cada cliente de cada agencia vuelva a autorizar** sus redes [O]. Post for Me permite usar credenciales de desarrollador propias [H, Z5]. Fundamentos v2 registró una opción de apps propias en Zernio. Aun con apps propias, no confirmé que los tokens se puedan exportar ⚠️.

5. **Casi todo lo publicado sobre "alternativas" son comparativas de competidores** (Ayrshare, Zernio, Blotato, Upload-Post, bundle.social comparándose entre sí) [P]. Solo usé precios de las páginas oficiales.

---

## 2. Proveedores comparados [H, Z1–Z6]

| Proveedor | Unidad de cobro | Precio de entrada | Qué incluye | Redes | Credenciales OAuth propias | Uptime declarado |
|---|---|---|---|---|---|---|
| **Zernio** | Cuenta conectada, por tramos | 1–2 gratis; $6 (3–10), $3 (11–100), $1 (101+) | Publicaciones ilimitadas; analíticas, mensajes, anuncios, automatizaciones | 15+ (incluye WhatsApp, Telegram, Reddit, Google Business) | Opción de apps propias (fundamentos v2) | "99.7%+"; sin SLA formal |
| **Ayrshare** | Perfil (cliente o marca, hasta 14 redes) | Premium $149 (1 perfil); Launch $299 (10); Business desde $599 (30) | Publicaciones y llamadas ilimitadas | 14 | No mencionado; "custom branding" en Launch | "99.99% historically"; sin SLA formal |
| **Upload-Post** | Perfil | Free (2 perfiles, 10 subidas al mes); Basic $24; Professional $50 (25); Advanced $147 (75); Business $438 (225) | Subidas ilimitadas en planes de pago; marca blanca desde Professional | "22 networks" | No mencionado | No mostrado |
| **bundle.social** | Plana por organización, con cupo de publicaciones | Free (20 publicaciones); Pro $100 (10,000); Business $400 (100,000) | Cuentas ilimitadas; comentarios y subidas con cupo | 15 (incluye Google Business, Snapchat, Discord, Slack) | "Ask about … white-label setup" (Enterprise) | Página de estado; sin SLA |
| **Post for Me** | Volumen de publicaciones | $10 por 1,000 publicaciones exitosas; hasta $1,000 por 200,000 ⚠️ | Cuentas, llaves API y miembros ilimitados | ~9 (TikTok, FB, IG, X, LinkedIn, Pinterest, Bluesky, Threads, YouTube) | **Sí** ("Bring your own social media developer credentials") | No mostrado |
| **Outstand** | Por publicación (según terceros) | $19 por 3,000 publicaciones [P] ⚠️ | Cuentas ilimitadas [P] | ~10 [P] | — | La página de precios dio 404 |

**Notas:**
- **X:** bundle.social y Zernio pasan el costo de X a sus tarifas (por ejemplo, $0.20 por publicación con enlace) [H, Z2, Z6].
- **Ayrshare:** la tarifa por perfil extra no coincide dentro de su propia página: $8.99 en el ejemplo contra "$7.99 a $1.99" en la tabla ⚠️ [H, Z1].
- **Upload-Post:** la tarifa de $1 por perfil extra viene de una página ligada al proveedor, no de su página de precios ⚠️.

---

## 3. Costo estimado por escala [O, cálculo]

**Supuestos** (los mismos de fundamentos v2 y la mediana de Vista Social):
- 6 marcas por agencia y 4 cuentas por marca: 24 cuentas por agencia.
- 1.5 publicaciones por cuenta a la semana: unas 156 publicaciones al mes por agencia.
- **Un solo workspace u organización** en cada proveedor (ver D18 en fundamentos v2).
- Sin X ni extras.

| Proveedor | 10 agencias (240 cuentas, 60 marcas, ~1,560 publicaciones) | 100 agencias (2,400 cuentas, 600 marcas, ~15,600) | 1,000 agencias (24,000 cuentas, 6,000 marcas, ~156,000) |
|---|---|---|---|
| Zernio | **$458** | **$2,618** | **$24,218** |
| Ayrshare (perfil = marca) | ~$869 (Business: $599 + 30 × $8.99) ⚠️ | Enterprise (más de 300 perfiles): precio a cotizar | Enterprise: precio a cotizar |
| Upload-Post (perfil = marca) | $147 (Advanced, 75 perfiles) | ~$813 ($438 + 375 × $1) ⚠️ | Sin dato |
| bundle.social | $100 (Pro) | $400 (Business) | Enterprise (más de 100,000 publicaciones) |
| Post for Me | ~$20 ⚠️ (tramos intermedios no publicados) | Entre $100 y $1,000 ⚠️ | ≤ $1,000 |

**Costo por agencia al mes con 100 agencias:** Zernio ~$26; Upload-Post ~$8; bundle.social ~$4; Post for Me entre ~$1 y ~$10 ⚠️.

**Lectura [O]:**
- Con el precio de referencia de Henry (~$195 MXN por marca, unos $1,170 MXN al mes por una agencia de 6 marcas), Zernio representa ~40% del ingreso. Las alternativas por publicación lo bajarían a menos de 10%. Las cifras de margen exactas están en fundamentos v2, sección 2.
- **Pero** el cálculo no incluye lo que Zernio trae y las otras no: analíticas sincronizadas, historial de seguidores, mensajes y WhatsApp. Si Hubly necesita esas funciones, tendría que construirlas o pagarlas aparte.

---

## 4. Qué evaluar además del precio

| Criterio | Por qué importa | Cómo verificarlo |
|---|---|---|
| Analíticas por publicación y por cuenta | El reporte mensual es el dolor n.º 1 (ver competencia) | Documentación de la API; probar con una cuenta real |
| Credenciales OAuth propias | Define si cambiar de proveedor obliga a reconectar todo | Documentación; preguntar por exportación de tokens |
| Webhooks y estados de publicación | Necesarios para avisar "publicado / falló" | Documentación |
| Cumplimiento de reglas de TikTok (creator info, consentimiento) | Obligatorio (ver `2026-12-09-requisitos-de-plataformas.md`) | Documentación de los campos de TikTok |
| Etiquetas de IA y contenido pagado | Instagram y TikTok las piden en la publicación (ver requisitos) | Campos `isAiGenerated` y equivalentes |
| Madurez y tamaño de la empresa | Riesgo de que cierre o cambie precios | Antigüedad, clientes públicos, página de estado |
| Historial de cambios de precio | Zernio cambió su modelo el 6 de mayo de 2026 (fundamentos v2) | Changelog, archivos de Internet |
| Datos y privacidad | LFPDPPP; DPA y subprocesadores | Trust center, DPA |

---

## 5. Estrategias frente al riesgo de proveedor

| Estrategia | Qué implica | Pros | Contras |
|---|---|---|---|
| **a. Un proveedor, sin abstracción** | Llamar a Zernio directo desde el código | Lo más rápido para v1 | Cambiar después implica reescribir y reconectar |
| **b. Un proveedor con una capa propia** | Una interfaz interna ("publicar", "métricas", "estado") con un adaptador para Zernio | Cambiar el adaptador sin tocar el resto | Un poco más de trabajo inicial; la abstracción puede filtrarse [O] |
| **c. Dos proveedores** | Uno principal y otro de respaldo o para ciertas redes | Resiliencia | Doble conexión de cuentas; complejidad |
| **d. Integraciones propias para Meta y proveedor para el resto** | App propia de Meta (App Review) | Control de lo más usado (56% de la inversión en redes es Meta) | App Review, Business Verification, mantenimiento (ver redes y canales) |
| **e. Credenciales OAuth propias desde el día uno** | Las apps de Meta, TikTok y demás son de Hubly; el proveedor solo ejecuta | Cuentas "portables" si se pueden exportar tokens ⚠️ | Hay que pasar todas las revisiones de plataforma |

---

## 6. Decisiones abiertas (sin elegir)

- **D-ZA1. Proveedor de publicación para v1:** Zernio / alternativa por publicación (bundle.social, Post for Me) / alternativa por perfil (Upload-Post, Ayrshare). Criterios: funciones necesarias en v1 (D10), costo por agencia, madurez. Reversibilidad: baja si no hay credenciales propias.
- **D-ZA2. Estrategia de riesgo:** opciones a–e de la sección 5. Reversibilidad: media.
- **D-ZA3. Prueba técnica antes de decidir:** conectar 2 o 3 cuentas reales en dos proveedores y comparar analíticas, errores y tiempos / decidir solo con documentación.

---

## 7. Limitaciones

- No probé ninguna API. Todo sale de páginas de precios y documentación.
- La página de precios de Outstand dio 404; sus datos son de terceros.
- Los tramos intermedios de Post for Me no se publican.
- No encontré información sobre exportación de tokens OAuth en ningún proveedor.
- Los supuestos de uso (24 cuentas y 156 publicaciones al mes por agencia) vienen de datos globales de Vista Social, no de agencias mexicanas.

---

## 8. Fuentes

- **[Z1]** Ayrshare — Precios: https://www.ayrshare.com/pricing/ · Business Plan: https://www.ayrshare.com/docs/multiple-users/business-plan-overview
- **[Z2]** bundle.social — Precios: https://bundle.social/pricing
- **[Z3]** Upload-Post — Precios: https://www.upload-post.com/pricing/ · Límites: https://docs.upload-post.com/resources/pricing-and-limits
- **[Z4]** Outstand — página de precios (404 al revisarla): https://www.outstand.so/pricing · Datos de terceros [P]: https://www.blotato.com/blog/ayrshare-alternatives
- **[Z5]** Post for Me — Precios: https://www.postforme.dev/pricing
- **[Z6]** Zernio — Precios: https://zernio.com/pricing
- **Comparativas de competidores [P]** (solo como contexto): https://zernio.com/blog/ayrshare-alternative · https://www.ayrshare.com/compare/bundle-social-api-alternative/ · https://www.upload-post.com/ayrshare-pricing/ · https://buffer.com/resources/social-media-api-multi-platform-posting/
