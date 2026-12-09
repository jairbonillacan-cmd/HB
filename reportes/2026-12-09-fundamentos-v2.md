# Fundamentos de Hubly, v2

**Fecha:** 9 de diciembre de 2026 · **Versión anterior:** v1 (8 de diciembre de 2026, no publicada) · **Idioma:** español

Este reporte amplía la v1 en siete temas: decisiones abiertas, unit economics, stacks, legal y fiscal en México, riesgo de Zernio, proceso mínimo y validación. **No toma decisiones.** Cada decisión abierta trae opciones, criterios, pros, contras, costo, qué tan reversible es y qué cambia según la opción. La sección 9 propone solo el **orden** en que conviene decidir.

### Cómo leer las marcas

| Marca | Significado |
|---|---|
| **[H]** | Hecho que se puede comprobar en la fuente citada (precio, cláusula, límite), revisado el 8 o 9 de diciembre de 2026 |
| **[C]** | Consenso de la industria: varias fuentes reconocidas dicen lo mismo |
| **[O]** | Opinión o inferencia mía. Úsala como hipótesis, no como hecho |
| **[P]** | Fuente de un proveedor con interés comercial (blog, página de marketing o competidor). La uso, pero hay que leerla con cuidado |
| **⚠️** | Las fuentes no coinciden o el dato no se pudo confirmar |

Las fuentes van numeradas como [F1], [F2]… en la sección 12.

### Supuestos usados en los cálculos

Todos son **[O]**. Cámbialos y vuelve a hacer las cuentas con las fórmulas de la sección 2.

| Supuesto | Valor usado | Por qué |
|---|---|---|
| Tipo de cambio | 1 USD = 18.5 MXN | Solo para convertir. Hay que actualizarlo con el tipo de cambio del día |
| Cuentas conectadas por marca | 3, 5 u 8 | Lo pide el objetivo. 5 sería una marca típica con IG, FB, TikTok, LinkedIn y Google Business |
| Marcas por agencia | 6 de promedio | Punto medio entre los planes Solo (2) y Estudio (10) de Henry [F20] |
| Usuarios internos por agencia | 4 | Agencias de 2 a 10 personas (D1) |
| Comisión de cobro | 3.6% + $3 MXN de tarjeta, más 0.7% de Stripe Billing, sobre el precio con IVA | Tarifas públicas de Stripe México [F40] |
| Media guardada por agencia | 5 GB en régimen estable | Imágenes y videos cortos. Es el supuesto más incierto |

---

## 1. Resumen ejecutivo

1. **Zernio es el costo que define el negocio; la infraestructura casi no pesa.** Con 1,000 agencias (30,000 cuentas), Zernio cuesta unos **$30,218 USD al mes** [H, F1]. Cualquier stack candidato cuesta entre **$100 y $1,400 USD al mes** en ese escenario [O, sección 4]. La elección de stack debe hacerse por aislamiento, colas, auth y facilidad de mantener, no por precio.

2. **El costo por marca depende mucho del tramo de Zernio en el que caigan las cuentas.** Una marca de 5 cuentas cuesta **$30 USD** si sus cuentas caen en el tramo de $6, **$15** en el de $3 y **$5** en el de $1 [H, F1]. Como los tramos son graduales, el costo promedio baja con el volumen. Con 10 agencias es de unos **$8.6 USD** por marca, y con 1,000 agencias de unos **$5.0 USD** [O, cálculo, sección 2.3].

3. **El precio público de Henry no cubre el precio de lista de Zernio al principio.** Henry cobra **$195 MXN por marca al mes, sin IVA** [H, F20, F21]. Eso son unos $10.5 USD. A precio de lista de Zernio, una marca de 5 cuentas solo deja margen cuando sus cuentas ya caen en el tramo de $1 [O, sección 2.4]. No hay información pública sobre si Henry usa Zernio, otro proveedor, integraciones propias o un contrato especial ⚠️. Copiar el precio de Henry sin volumen te dejaría con margen negativo en los primeros clientes.

4. **Metricool y Planable ponen un techo de precio muy distinto.** Metricool cobra unos **$3.5–4 USD por marca** en sus planes de varias marcas [H, F22]. Planable cobra **$33–49 USD por espacio de trabajo** con usuarios ilimitados [H, F23]. Si Hubly compite por precio, Metricool gana. Hubly tiene que competir por el flujo de agencia: aprobación, reportes, equipo [O]. Ver D2.

5. **El riesgo de Zernio es contractual y operativo, no técnico.** Sus términos permiten suspender "por cualquier razón" y sin aviso [H, F2]. Un pago fallido **pausa todo el workspace, incluidas las lecturas**, después de 0 a 7 días según tu historial [H, F4]. Zernio cambió de nombre (Late) y de modelo de precios en 2026 [H, F7; P, F8]. No documenta cómo exportar tokens: al desconectar una cuenta los borra [H, F4]. Hay alternativas reales (Ayrshare, Outstand, integraciones propias), y cada una tiene costos y riesgos propios (sección 3).

6. **Zernio permite usar tus propias apps de Meta, TikTok, LinkedIn y otras.** Así la pantalla de permisos muestra tu marca y los límites son los de tu app [H, F5]. Reduce el riesgo de marca y algo del riesgo de límites, pero exige pasar App Review y Business Verification en Meta [H, F30] y la auditoría de TikTok [H, F31].

7. **En México, el cobro y la facturación son una sola decisión.** Stripe no emite CFDI [H, F40]. Hace falta un PAC o un servicio como Facturapi, que se integra con Stripe [H, F43]. Mercado Pago tiene API de suscripciones con OXXO y CLABE [H, F42], y comisiones algo más bajas según caché pública ⚠️ [F41].

8. **La figura legal tiene un tope claro.** La SAS no puede pasar de **$7,678,849.94 MXN** de ingresos en 2026 [H, F45, F46]. El RESICO para personas físicas tiene un tope de **$3.5 millones MXN** [C, F48]. Hay reformas en discusión para los dos ⚠️. Todo esto debe confirmarse con un contador.

9. **El proceso mínimo cabe en unas 8 páginas antes de programar**, más una CI de 5 chequeos (sección 6). El estudio DORA 2025 concluye que la IA **amplifica** lo que ya existe: buenas prácticas o desorden [H, F60]. Esto es justo la lección de NewHubly.

10. **El siguiente paso no es técnico: es validar.** La sección 7 trae un guion de entrevistas, métricas y opciones de criterio para pasar a construir. El criterio lo eliges tú.

---

## 2. Unit economics con los precios actuales de Zernio

### 2.1 Precio de Zernio [H, F1, F6]

| Concepto | Valor |
|---|---|
| Modelo | "Usage-based pricing… no plans, no seats." Pago por cuenta conectada, gradual (cada tramo cobra solo las cuentas que caen en él) |
| Cuentas 1–2 | Gratis |
| Cuentas 3–10 | $6 USD por cuenta al mes |
| Cuentas 11–100 | $3 USD por cuenta al mes |
| Cuentas 101+ | $1 USD por cuenta al mes, sin tope. Hay precio empresarial después de 2,000 cuentas |
| Qué es una cuenta | Un perfil conectado en una plataforma: una cuenta de IG, una página de FB, un canal de YouTube. **Las cuentas de anuncios también cuentan** |
| Ejemplos oficiales | 10 cuentas = $48 · 20 = $78 · 100 = $318 · 1,000 = $1,218 USD al mes |
| Descuento anual | No publicado |
| Otros medidores | Automatizaciones (2,000 gratis, luego $2 por cada 1,000); anuncios gestionados (500 gratis, luego $0.01 por anuncio); mensajes (10,000 gratis) |
| Saldo prepagado | Desde el 1 de diciembre de 2026, SMS, llamadas, X, iMessage y otros se pagan con saldo prepagado no reembolsable [H, F6] |
| Moneda | USD, más IVA donde aplique |

**Fórmula del costo mensual de Zernio con *n* cuentas en un workspace:**
- n ≤ 2 → $0
- 3 ≤ n ≤ 10 → 6 × (n − 2)
- 11 ≤ n ≤ 100 → 48 + 3 × (n − 10)
- n > 100 → 318 + (n − 100)

### 2.2 Costo por marca con 3, 5 y 8 cuentas, por tramo [H para precios, O para la conversión]

Es el costo de una marca si **todas** sus cuentas caen en ese tramo. Es el costo marginal: lo que cuesta sumar una marca más.

| Cuentas por marca | Tramo $6 (cuentas 3–10) | Tramo $3 (cuentas 11–100) | Tramo $1 (cuentas 101+) |
|---|---|---|---|
| 3 | $18 USD ≈ $333 MXN | $9 USD ≈ $166 MXN | $3 USD ≈ $56 MXN |
| 5 | $30 USD ≈ $555 MXN | $15 USD ≈ $278 MXN | $5 USD ≈ $92 MXN |
| 8 | $48 USD ≈ $888 MXN | $24 USD ≈ $444 MXN | $8 USD ≈ $148 MXN |

### 2.3 Costo promedio por marca según escala y modelo de workspace (D18) [O, cálculo]

**A. Un solo workspace de Zernio para todo Hubly** (agencia promedio: 6 marcas × 5 cuentas = 30 cuentas)

| Agencias | Cuentas | Zernio al mes | Por marca (USD) | Por marca (MXN) |
|---|---|---|---|---|
| 1 | 30 | $108 | $18.0 | $333 |
| 10 | 300 | $518 | $8.63 | $160 |
| 100 | 3,000 | $3,218 | $5.36 | $99 |
| 1,000 | 30,000 | $30,218 | $5.04 | $93 |

Con 100 o más agencias puede aplicar un precio empresarial, porque pasas de 2,000 cuentas [H, F1]. No es público.

**B. Un workspace de Zernio por agencia** (cada agencia paga su propio tramo; el precio no baja con la escala de Hubly)

| Marcas por agencia (× 5 cuentas) | Cuentas | Zernio al mes por agencia | Por marca (USD) | Por marca (MXN) |
|---|---|---|---|---|
| 2 | 10 | $48 | $24.0 | $444 |
| 4 | 20 | $78 | $19.5 | $361 |
| 6 | 30 | $108 | $18.0 | $333 |
| 10 | 50 | $168 | $16.8 | $311 |

**Lectura [O]:** con el modelo B el costo por marca nunca baja de unos $17 USD (~$310 MXN). El modelo A baja a ~$5 USD, pero junta el riesgo: un pago fallido o una suspensión afecta a todas las agencias [H, F4]. Este es el corazón de D18.

### 2.4 Margen bruto por marca a distintos precios [O, cálculo]

Fórmula: margen = precio sin IVA − costo de Zernio − comisión de cobro. La comisión se calcula como (precio × 1.16) × 4.3% + $3 MXN. **No incluye** infraestructura (menos de $1 USD por marca a escala, ver sección 4), timbres de CFDI, soporte ni adquisición de clientes. El resultado está en MXN por marca al mes, con el margen en porcentaje entre paréntesis.

**Marca de 5 cuentas**

| Precio por marca (MXN, sin IVA) | Tramo $6 | Tramo $3 | Tramo $1 |
|---|---|---|---|
| $195 (precio de Henry) | −$373 (−191%) | −$95 (−49%) | $90 (46%) |
| $300 | −$273 (−91%) | $5 (2%) | $190 (63%) |
| $450 | −$130 (−29%) | $147 (33%) | $332 (74%) |
| $600 | $12 (2%) | $290 (48%) | $475 (79%) |
| $900 | $297 (33%) | $575 (64%) | $760 (84%) |

**Marca de 3 cuentas**

| Precio | Tramo $6 | Tramo $3 | Tramo $1 |
|---|---|---|---|
| $195 | −$151 (−77%) | $16 (8%) | $127 (65%) |
| $300 | −$51 (−17%) | $116 (39%) | $227 (76%) |
| $450 | $92 (20%) | $258 (57%) | $369 (82%) |
| $600 | $234 (39%) | $401 (67%) | $512 (85%) |
| $900 | $519 (58%) | $686 (76%) | $797 (89%) |

**Marca de 8 cuentas**

| Precio | Tramo $6 | Tramo $3 | Tramo $1 |
|---|---|---|---|
| $195 | −$706 | −$262 | $34 (18%) |
| $300 | −$606 | −$162 | $134 (45%) |
| $450 | −$463 | −$19 (−4%) | $277 (61%) |
| $600 | −$321 | $123 (21%) | $419 (70%) |
| $900 | −$36 (−4%) | $408 (45%) | $704 (78%) |

**Referencia [C]:** el software B2B suele apuntar a un margen bruto de 75–80% o más, según los benchmarks citados en la v1 (Bessemer, KeyBanc, SaaS Capital). Un margen de 30–50% se parece más a un negocio de servicios. Con el modelo A y 100 o más agencias, una marca de 5 cuentas a $450 MXN deja un margen de alrededor de 70%. Con pocos clientes, el margen es negativo salvo a precios mucho más altos.

### 2.5 Comparación con Henry, Metricool y Planable

| Producto | Precio | Unidad | Por marca aprox. | Incluye | Fuente |
|---|---|---|---|---|---|
| **Henry, Solo** | $390 MXN al mes, sin IVA | 2 marcas, 3 personas | $195 MXN (~$10.5 USD) | Publicación en 9 redes, aprobación del cliente por liga, reportes, Meta Ads. Marca extra $195; persona extra $95; otras redes de anuncios $95 por marca | [H, F20, F21] |
| **Henry, Estudio** | $1,950 MXN al mes | 10 marcas, 10 personas | $195 MXN | Lo mismo más soporte prioritario | [H, F20] |
| **Metricool, Starter** | $20 USD al mes por 5 marcas, o $36 por 10 ⚠️ | marcas | ~$3.6–4 USD | Reportes PDF y PPT. **La aprobación de publicaciones solo está en Advanced** | [H, F22] |
| **Metricool, Advanced** | $53 USD al mes por 15 marcas; $85 por 25; $159 por 50 ⚠️ | marcas | ~$3.2–3.5 USD | Aprobación de publicaciones, equipo y clientes, roles, plantillas de reporte. Marca blanca solo en Custom | [H, F22] |
| **Planable, Basic** | $33 USD al mes | espacio de trabajo | ~$33 USD si es 1 marca | Usuarios ilimitados, 4 páginas sociales, 60 publicaciones al mes, aprobación opcional | [H, F23] |
| **Planable, Pro** | $49 USD al mes | espacio de trabajo | ~$49 USD | 10 páginas, 150 publicaciones al mes, aprobación obligatoria, API pública | [H, F23] |

⚠️ La página de Metricool muestra dos juegos de precios (mensual y anual, EUR y USD) y no dice claramente cuál es cuál. Planable también muestra dos juegos de precios para sus complementos [F22, F23].

**Lecturas [O]:**
- **Henry vs. Zernio a precio de lista:** a $195 MXN por marca, solo hay margen positivo en el tramo de $1, o con marcas de 3 cuentas en el tramo de $3. O Henry tiene un costo por cuenta menor, o sus clientes conectan pocas cuentas, o acepta margen bajo para crecer. No se sabe cuál.
- **Metricool** es entre 3 y 5 veces más barato por marca que Henry. Si Hubly se posiciona en precio, choca con Metricool, no con Henry.
- **Planable** cobra por espacio de trabajo con usuarios ilimitados. Es un modelo cercano a "por marca" y prueba que el mercado paga $33–49 USD por marca cuando el flujo de aprobación es el centro.
- El rango de **$450–900 MXN por marca** (~$24–49 USD) es donde Hubly tiene margen sano con pocos clientes, y queda entre Henry y Planable.

### 2.6 Qué hace falta para cerrar los números (pendiente para ti)

1. Pregúntale a las agencias en las entrevistas cuántas cuentas conecta cada marca en promedio (sección 7).
2. Pídele a Zernio una cotización: precio empresarial, descuento por compromiso anual, y si un partner puede tener tramos distintos.
3. Arma una hoja de cálculo con la fórmula de 2.1 y tus supuestos. Este reporte no la crea, para no meter archivos que no pediste.

---

## 3. Riesgo Zernio

### 3.1 Términos, contrato y operación [H salvo que se indique]

| Tema | Lo que dicen | Fuente | Implicación para Hubly [O] |
|---|---|---|---|
| Empresa y ley | ZERNIO SOFTWARE SL, España. Ley española; tribunales de España (el DPA dice Girona) | [F2, F3] | Un litigio sería en España. Poco práctico para un fundador en México |
| Suspensión | "Immediately, without prior notice or liability, for any reason whatsoever" (s. 9). Abuso del API = suspensión inmediata (s. 3) | [F2] | Riesgo de cierre sin aviso. No hay SLA en los términos |
| Suspensión por incumplimiento | "Does not lift on payment" | [F4] | Pagar no reactiva el servicio |
| Pago fallido | Si llevas $50 o más pagados y buen historial: **7 días** de gracia. Con historial parcial: **24 horas**. Sin historial, sin tarjeta o con dirección inválida: **pausa inmediata** | [F4] | Al empezar no tendrás historial, así que cualquier fallo es pausa inmediata |
| Qué se pausa | **Todas** las llamadas, también las lecturas, responden `402 PAYMENT_REQUIRED`. Las publicaciones programadas se retienen; las vencidas hace más de 24 h fallan al reactivar. Se detienen bandeja y analíticas | [F4] | Con el modelo A, todas las agencias se caen a la vez |
| Límite de responsabilidad | No hay cláusula de tope; solo "as is" | [F2] | No hay compensación contractual por caídas |
| Cambios de términos | 30 días de aviso si el cambio es importante (s. 12) | [F2] | Plazo corto para migrar |
| Reventa | Los términos solo hablan de revender **cuentas de anuncios** (s. 5). No hay cláusula general de reventa o marca blanca; la documentación multi-tenant sí describe el caso SaaS | [F2, F4] | ⚠️ Conviene pedir confirmación por escrito de que el uso multi-tenant está permitido |
| DPA | Parte de los términos, se acepta automáticamente. Tú eres responsable, Zernio es encargado (art. 28 RGPD). Aviso de brechas en 72 h. Auditoría permitida | [F3] | Base para tu aviso de privacidad y tu cadena de encargados |
| Transferencias | El DPA dice que no hay transferencias fuera de la UE/EEE "sin consentimiento previo por escrito" y si no, cláusulas contractuales tipo de la UE | [F3] | Tus datos viven sobre todo en Londres y Europa occidental |
| Subprocesadores | 25 listados (Vercel, PlanetScale, Cloudflare, Stripe, Anthropic, Microsoft Azure, Google, Sentry, PostHog y otros). Aviso de 14 días antes de sumar uno | [F9] | Tienes que reflejarlos en tu aviso de privacidad y en tu lista de encargados |
| Ubicación de datos | Base principal en Londres; media en Europa occidental; algunos servicios sin región fija | [F9] | Revisa con abogado la transferencia internacional bajo la LFPDPPP |
| Borrado | La política de privacidad dice **30 días**; el DPA dice **10 días hábiles**, más 30 para respaldos y 90 para logs | [F3, F10] ⚠️ | No coinciden. Pídelo por escrito |
| Certificación | SOC 2 Tipo II, reporte bajo solicitud en su Trust Center | [F3] | Te sirve si un cliente empresa lo pide |
| Versiones del API | El API v1 se mantiene hasta el **7 de marzo de 2027**; las funciones nuevas solo llegan a v2 | [F11] | Si construyes, hazlo sobre v2 |
| Exportar tokens | No documentado. Desconectar una cuenta **borra** sus tokens | [F4] | Migrar fuera de Zernio probablemente exige que cada cliente reconecte sus redes |

### 3.2 Límites operativos [H, F12, F13]

| Límite | Valor | Implicación [O] |
|---|---|---|
| Peticiones por minuto, por workspace | 60 (0–2 cuentas, o sin facturación), **600 (3–2,000 cuentas)**, 1,200 (más de 2,000) | Con el modelo A, el límite es compartido entre todas las agencias. Hace falta una cola con control de ritmo |
| Analíticas | 6, 10 o 20 por segundo según el tramo | Los reportes deben guardarse en tu base (caché), no pedirse en vivo |
| Ritmo de publicación | 25 por hora por cuenta (las retiene, no las rechaza) | Suficiente para una agencia |
| Topes diarios por red | IG 100, FB 250, Threads 250, X 50, Pinterest 25, TikTok 15 videos y 15 fotos, resto 50 | Hay que mostrarlo en la parrilla para evitar errores |
| Webhooks | Respuesta 2xx en 5 s; 7 intentos en ~51 h; se deshabilita tras 3 días sin éxito y 20 fallos seguidos; firma HMAC-SHA256; puede haber duplicados (deduplicar por `id`); máximo 50 endpoints | Necesitas idempotencia y un proceso que reconcilie si se pierde un evento |

Meta tiene sus propios límites. Su guía de publicación dice **100** publicaciones por API cada 24 h por cuenta de IG, pero otras páginas de Meta dicen **50** ⚠️ [F32]. Hay un endpoint para consultar el uso real.

### 3.3 Señales históricas

| Señal | Detalle | Tipo |
|---|---|---|
| Cambio de nombre | De Late (getlate.dev) a Zernio a inicios de 2026; el dominio viejo redirige | [P, F14] Sin anuncio oficial encontrado ⚠️ |
| Cambio de modelo de precios | 6 de mayo de 2026: se eliminaron cuatro planes (Free, Build, Accelerate, Unlimited) y los complementos. Los planes mensuales conservaron el precio 3 ciclos; los anuales, hasta renovar | [H, F7] |
| Quejas de clientes | Dos reseñas de 1 estrella en AppSumo (abril y mayo de 2026) por complementos que subieron a $150 al mes y por cancelación de cuenta. Sin respuesta visible del proveedor. Calificación promedio en AppSumo: 3.9 | Reseñas de usuarios, no verificadas ⚠️ [F15] |
| Ritmo de cambios | Cambió el precio en mayo, agregó saldo prepagado en diciembre, el API v1 caduca en marzo de 2027 | [H, F6, F7, F11] |

**Lectura [O]:** el proveedor se mueve rápido y cambia precios con aviso de pocos meses. Para Hubly eso es un riesgo de margen (el precio puede subir) y de trabajo (migrar de versión). Las quejas son de clientes de ofertas de por vida, un caso distinto al tuyo, pero muestran cómo trata los cambios de precio.

### 3.4 Alternativas

| Opción | Modelo y precio | Costo por marca aprox. [O] | Pros | Contras | Fuente |
|---|---|---|---|---|---|
| **Zernio (lista)** | Por cuenta: $6/$3/$1 | $5–30 USD (5 cuentas) | Muchas redes, webhooks, salud de cuentas, MCP, SOC 2, DPA | Riesgos de 3.1; el precio sube con las cuentas por marca | [F1–F13] |
| **Zernio + apps propias** | Igual, pero con tus apps de Meta, TikTok, LinkedIn, etc. | Igual. El costo extra no está documentado ⚠️ | La pantalla de permisos muestra tu marca; los límites son los de tu app; los tokens se refrescan con tus llaves | Exige App Review y Business Verification en Meta, auditoría en TikTok, etc. No está claro si los tokens se pueden exportar ⚠️ | [H, F5] |
| **Ayrshare** | Por "perfil" (un cliente o marca con todas sus redes). Business desde $599 USD al mes con 30 perfiles; perfiles extra de $8.99 a $2.49 según volumen | $20 (30 marcas); $12.28 (100 marcas) | El costo no depende de cuántas redes conecte cada marca; llamadas y publicaciones ilimitadas | Base alta para empezar ($599 al mes); límites del API no publicados en números | [H, F16] |
| **Outstand** | Por publicación: $19 USD al mes con 3,000 publicaciones; $129 con 50,000. Cuentas ilimitadas | ~$0.2 USD por marca con 30 publicaciones al mes | Muy barato; permite apps propias (tu marca en OAuth); "reventa explícitamente permitida" | Proveedor joven; promesas de marketing sin verificar ("99.92% uptime", "nunca verás un 429") ⚠️; algunas redes exigen tu propia app | [P, F17] |
| **Integraciones propias** | Sin costo por cuenta; costo en tiempo | $0 de proveedor | Control total; sin intermediario; sin costo variable | App Review de Meta con Advanced Access y Business Verification [F30]; auditoría de TikTok, sin ella todo se publica en privado [F31]; mantener muchas APIs cambiantes. **NewHubly se quedó atorado justo aquí** | [H, F30, F31] |
| **Mixto** | Proveedor para la mayoría de redes y propia para 1–2 (por ejemplo Meta) | Variable | Reduce la dependencia en la red más importante | Duplica la lógica de publicación | [O] |

### 3.5 Plan de contingencia: opciones (no elijo)

| Medida | Qué protege | Costo | Cuándo [O] |
|---|---|---|---|
| **Puerto de publicación** (una sola interfaz interna, Zernio como un adaptador) | Permite cambiar de proveedor sin reescribir el producto | Bajo si se hace desde el inicio | Antes de escribir la primera integración |
| **Guardar tu propia copia** de piezas, calendario, media y estados | Que una caída de Zernio no borre el trabajo de la agencia | Bajo | Desde la v1 |
| **Media en tu almacenamiento** (pasar URLs a Zernio) | No depender del almacenamiento del proveedor | Bajo | Desde la v1 |
| **Monitorear salud de cuentas y pagos** (`/v1/accounts/health`, alertas de 402) | Detectar a tiempo tokens caducados o una pausa por pago | Bajo | Antes de lanzar |
| **Tarjeta de respaldo y saldo** en Zernio | Evitar la pausa inmediata por pago fallido | $0 | Al abrir la cuenta |
| **Workspace por agencia** (D18 B) | Que un problema de una agencia no tumbe a todas | Más caro por marca (sección 2.3) | Decisión D18 |
| **Registrar tus apps de Meta y TikTok** aunque sigas en Zernio | Tener lista la salida y tu marca en OAuth | Semanas de trámite | Después de validar |
| **Guion de reconexión** (correo y pantalla para que el cliente reconecte) | Migrar de proveedor si no se pueden exportar tokens | Medio | Antes de crecer |
| **Pedir a Zernio por escrito**: uso multi-tenant permitido, exportación de tokens con apps propias, plazo de borrado, precio empresarial | Reducir las incógnitas ⚠️ de 3.1 | $0 | Antes de firmar |

---

## 4. Comparativa de stacks para un fundador solo

### 4.1 Candidatos

| Id | Stack | Base de datos | Auth | Colas y trabajos | Archivos |
|---|---|---|---|---|---|
| **S1** | Supabase + Vercel | Postgres gestionado | Supabase Auth (incluido) | Supabase Queues (pgmq) [F35] o Inngest | Supabase Storage |
| **S2** | Cloudflare completo | D1 (SQLite) o Postgres externo con Hyperdrive | Better Auth (librería MIT) [F38] | Queues y Workflows [F25, F26] | R2 |
| **S3** | Neon + Vercel + servicios | Postgres serverless | Clerk o Better Auth | Inngest o Trigger.dev [F36, F37] | R2 o S3 |
| **S4** | PaaS clásico (Railway, Render, Fly) con Postgres | Postgres | Better Auth o Auth.js | pg-boss o similar | R2 o S3 |

S4 se incluye como opción, pero **no revisé sus precios** en esta versión ⚠️.

### 4.2 Precios base revisados [H]

| Servicio | Precio clave | Fuente |
|---|---|---|
| Supabase Pro | $25 USD al mes; 8 GB de disco; 100,000 MAU; 250 GB de egreso; 100 GB de archivos; incluye $10 de cómputo (Micro). Free se pausa tras 1 semana sin uso | [F24] |
| Cloudflare Workers Paid | $5 USD al mes; 10 M de peticiones; 30 M ms de CPU; Queues 1 M de operaciones | [F25] |
| Cloudflare D1 | Incluido en Workers Paid: 25 mil millones de filas leídas y 50 M escritas al mes; **máximo 10 GB por base**, no ampliable; hasta 1 M de bases | [F27] |
| Cloudflare R2 | $0.015/GB-mes (sube a $0.0185 en 2027); **egreso gratis**; 10 GB gratis | [F28] |
| Cloudflare Workflows | 500,000 pasos al mes incluidos, luego $0.80 por cada 100,000 | [F26] |
| Neon Launch | Sin mínimo; $0.106 por CU-hora; $0.35/GB-mes; escala a cero tras 5 min | [F29] |
| Vercel | Hobby solo para **uso personal no comercial** [F33]; Pro $20 USD por asiento al mes con $20 de crédito | [F33, F34] |
| Clerk | 50,000 usuarios retenidos gratis; Pro $25 al mes; **Organizaciones: 100 gratis, luego $1 por organización al mes** (hasta 1,000) | [F36b] |
| WorkOS AuthKit | 1 M de MAU gratis; SSO $125 por conexión | [F36c] |
| Better Auth | Librería MIT con plugin de organizaciones (roles, invitaciones, equipos) | [F38] |
| Inngest | 50,000 ejecuciones gratis; Pro desde $99 al mes | [F36] |
| Trigger.dev | Gratis con $5 de crédito; Hobby $10; Pro $50; Apache 2.0 | [F37] |

### 4.3 Costo estimado a 10, 100 y 1,000 agencias [O, estimación]

Supuestos: 4 usuarios internos por agencia, clientes por link (no cuentan como usuarios), unas 120 publicaciones al mes por agencia, 5 GB de media por agencia y egreso de unas 2 veces la media guardada al mes. Son estimados para comparar órdenes de magnitud, no presupuestos.

| Stack | 10 agencias | 100 agencias | 1,000 agencias | Qué domina el costo |
|---|---|---|---|---|
| **S1** Supabase Pro + Vercel Pro | ~$45 USD | ~$60–90 | ~$450–700 | Egreso de archivos ($0.09/GB después de 250 GB) y cómputo |
| **S2** Cloudflare (D1 + R2 + Queues) | ~$5–10 | ~$15–25 | ~$100–150 | Almacenamiento en R2. El egreso es gratis |
| **S3** Neon + Vercel + Clerk + Inngest + R2 | ~$20–60 | ~$60–150 | ~$1,200–1,400 | **Clerk por organización** (~$900 con 1,000 agencias) e Inngest Pro |
| **S4** PaaS + Postgres | No revisado ⚠️ | No revisado | No revisado | — |
| **Zernio, para comparar** (modelo A) | $518 | $3,218 | $30,218 | Cuentas conectadas |

**Lectura [O]:** en todos los escenarios, la infraestructura cuesta entre 1% y 5% de lo que cuesta Zernio. La diferencia entre stacks es real (S2 es el más barato, S3 el más caro), pero no cambia la viabilidad del negocio. Lo que sí cambia la viabilidad es la decisión D18.

### 4.4 Comparativa cualitativa

| Criterio | S1 Supabase + Vercel | S2 Cloudflare | S3 Neon + Vercel + servicios | S4 PaaS + Postgres |
|---|---|---|---|---|
| **Aislamiento multi-tenant** | RLS nativo de Postgres; la guía de Supabase advierte de indexar las columnas de las políticas y revocar permisos por defecto [H, F35b] | D1 no tiene RLS: el filtro va en la aplicación. Permite una base por agencia (silo) con hasta 1 M de bases [H, F27] | RLS de Postgres; tú lo configuras | RLS de Postgres; tú lo configuras |
| **Auth** | Incluida; multi-organización hay que modelarla | Librería (Better Auth), tus datos en tu base | Clerk trae organizaciones listas, pero cobra por organización | Librería |
| **Colas y trabajos durables** | Queues (pgmq) dentro de Postgres; o servicio aparte | Queues y Workflows nativos | Inngest o Trigger.dev (otro proveedor más) | Librería sobre Postgres |
| **Lock-in** | Medio: Postgres es estándar; Auth y Storage son de Supabase | **Alto**: D1, Workers, Queues y Workflows son de Cloudflare | Bajo en datos (Postgres), alto en auth si usas Clerk | Bajo |
| **Curva de aprendizaje** | Baja si conoces SQL | Media-alta: runtime distinto a Node, límites propios. **NewHubly ya la recorrió** [O] | Media: más piezas que integrar | Media: más operación propia |
| **Límites que importan** | Free se pausa; Pro necesario para producción | 10 GB por base de D1, no ampliable | Muchos proveedores, muchas facturas | Depende del proveedor |
| **Cuántos proveedores** | 2 | 1 | 4–5 | 2–3 |
| **Lección de NewHubly** | Cambiar de stack a mitad de camino fue uno de los errores. Cualquiera de los cuatro sirve si se elige una vez y se congela con un ADR [O] | | | |

⚠️ **Dónde las fuentes no coinciden:** los proveedores publican sus propios benchmarks y comparativas [P]. No hay una fuente neutral que compare estos stacks para SaaS multi-tenant pequeños. La comparación de arriba sale de las páginas oficiales de precios y límites, no de pruebas propias.

---

## 5. Legal y fiscal en México

> Toda esta sección es orientativa. Confírmala con un abogado y un contador antes de decidir. Varias cifras cambian cada año.

### 5.1 Figura legal (D6)

| Opción | Qué es | Tope o costo | Pros | Contras | Reversibilidad | Fuente |
|---|---|---|---|---|---|---|
| **Persona física con actividad empresarial** | Facturas a tu nombre y RFC | Sin tope; ISR progresivo | Rápido, sin constituir sociedad | Responsabilidad ilimitada; no puede recibir inversión en acciones | Alta: puedes constituir después y migrar clientes | [C] |
| **Persona física en RESICO** | Régimen simplificado | ISR de 1% a 2.5% hasta **$3.5 M MXN** al año. Un reporte de noviembre de 2026 habla de subir el tope a $5 M en 2027 ⚠️ | Impuesto bajo al inicio | Responsabilidad ilimitada; hay exclusiones (ingresos por plataformas digitales, según algunas fuentes) que debe revisar un contador ⚠️ | Alta | [C, F48, F49] |
| **SAS** | Sociedad de uno o más accionistas, constituida en línea | Ingresos máximos de **$7,678,849.94 MXN en 2026**; si los rebasas debes transformarte, o los accionistas responden de forma ilimitada. El Senado discute quitar el tope ⚠️ | Barata, rápida, responsabilidad limitada, sirve para fundador solo | Tope de ingresos; menos flexible para inversión | Media: transformar a S.A. o S.A.P.I. es un trámite | [H, F45, F46, F47] |
| **S.A. de C.V. o S.A.P.I. de C.V.** | Sociedad tradicional; la S.A.P.I. es común en startups con inversión | Notario y costo de constitución mayores | Sin tope; preparada para inversión y vesting | Más cara y lenta; requiere al menos dos accionistas | Baja | [C, F25v1] |
| **C-Corp en EE. UU. (Stripe Atlas) con subsidiaria en México** | Holding en Delaware | Costo de Atlas y de mantener dos entidades | Estándar para fondos de EE. UU. | Doble contabilidad; la subsidiaria igual tiene que facturar CFDI | Baja | [F1v1] |

**Criterios:** ¿buscarás inversión en los próximos 18 meses? ¿cuándo esperas pasar de $3.5 M o $7.7 M MXN al año? ¿qué tan importante es limitar tu responsabilidad personal desde ya?

### 5.2 CFDI

| Tema | Lo que hay | Fuente |
|---|---|---|
| Obligación | Cada cobro a un cliente mexicano requiere CFDI 4.0. Las agencias necesitan la factura para deducir | [C, F24v1] |
| Stripe | No emite CFDI; no lo menciona en sus páginas de México | [H, F40] |
| Facturapi | API multi-RFC; ejemplo de suscripción de $299 MXN al mes más timbres; integración "Facturapi para Stripe"; prueba de 14 días | [H, F43] |
| Factura global | Para ventas a público en general sin RFC: receptor "PUBLICO EN GENERAL", RFC XAXX010101000, régimen 616, uso S01. Las reglas de periodicidad no las confirmé en fuente oficial ⚠️ | [C, F50, solo blogs de proveedores de facturación] |
| Clientes extranjeros | RFC genérico XEXX010101000 | [C, F50] |

### 5.3 Cobro en MXN: Stripe vs. Mercado Pago (D22)

| Criterio | Stripe México | Mercado Pago México |
|---|---|---|
| Tarjeta nacional | 3.6% + $3 MXN [H, F40] | 3.49% al instante, 3.19% a 7 días, 2.95% a 30 días, + $4 MXN + IVA ⚠️ (páginas en caché; no pude abrir la tabla vigente) [F41] |
| Tarjeta internacional | +0.5%; +2% si hay conversión | No confirmado |
| OXXO | 4% + $3 MXN | 3.79% (otra versión dice 3.49%) ⚠️ |
| Transferencia | $7 MXN + IVA por transferencia | Incluida en "transferencia y efectivo" ⚠️ |
| Suscripciones | Stripe Billing, 0.7% del volumen | API de suscripciones: semanal, mensual o anual; reintentos; prueba gratis; tarjeta, saldo, CLABE, OXXO, Paycash [H, F42] |
| CFDI | Con un PAC aparte (por ejemplo Facturapi para Stripe) | Con un PAC aparte. No confirmé si emite CFDI de tus ventas ⚠️ |
| Calidad del API y documentación | Referencia en la industria [C] | Más limitada según la experiencia común de desarrolladores [O] |
| LatAm | Cobra en varios países con tarjetas internacionales | Cuenta separada por país [O, no verificado ⚠️] |

**Pros y contras [O]:**
- **Stripe:** mejor herramienta para suscripciones, prorrateos y portal del cliente. Es algo más caro con tarjeta nacional, y la facturación es un servicio aparte.
- **Mercado Pago:** comisión algo menor y muy conocido en México. Su API de suscripciones es más básica, y para crecer en LatAm necesitas una cuenta por país.
- **Reversibilidad:** media. Cambiar de procesador obliga a que los clientes vuelvan a registrar su tarjeta.

### 5.4 LFPDPPP

| Tema | Lo que hay | Fuente |
|---|---|---|
| Ley vigente | Nueva LFPDPPP publicada el 20 de marzo de 2025, vigente desde el día siguiente; reforma del 14 de noviembre de 2025 ⚠️ (verificar texto vigente) | [H, F51, F52] |
| Autoridad | La Secretaría Anticorrupción y Buen Gobierno asumió las funciones del INAI | [H, F52, F53] |
| Aviso de privacidad | Cambió el contenido mínimo; si hay transferencias, el aviso debe incluir una cláusula de aceptación (art. 35); cambió el aviso simplificado | [C, F52, F54] |
| Responsable vs. encargado | Se recomienda actualizar contratos y delimitar roles según las nuevas definiciones | [C, F53] |

**Cómo aplica a Hubly [O]:**
- Hubly es **responsable** de los datos de sus usuarios (el equipo de la agencia).
- Hubly es probablemente **encargado** de los datos que la agencia sube sobre sus clientes, como el nombre y correo de quien aprueba. La agencia es la responsable.
- Zernio, el hosting y los servicios de correo son **encargados de Hubly**. Hay que listarlos.
- Los datos salen de México: Zernio está en Londres y Europa, y los proveedores de EE. UU. también. Un abogado debe revisar si eso es remisión o transferencia bajo la nueva ley ⚠️.

### 5.5 Contratos con Zernio

Ver la sección 3.1. El DPA existe, se acepta solo, te pone como responsable y a Zernio como encargado, y está bajo ley española. Para tu cadena de cumplimiento necesitas tres cosas:
1. Tu propio contrato o términos con cada agencia, como encargado de ella.
2. La lista de subprocesadores de Zernio en tu aviso.
3. Pedir el reporte SOC 2 si un cliente lo requiere.

### 5.6 Clientes en LatAm (D1 incluye LatAm)

| Tema | Lo que hay | Fuente |
|---|---|---|
| IVA a extranjeros | El art. 29, fracción IV, de la LIVA trata como exportación (IVA 0%) el aprovechamiento en el extranjero de servicios de residentes en México. Se considera así, entre otros casos, cuando lo contrata y paga un residente extranjero sin establecimiento en México. El SAT exige demostrar ese aprovechamiento, y es un tema muy litigado | [C, F55, F56] ⚠️ despachos, no texto oficial |
| SaaS en particular | Las fuentes no dicen con claridad si el SaaS califica; hay que consultarlo | ⚠️ |
| Datos personales en otros países | Cada país tiene su ley (Colombia, Brasil con LGPD, etc.). Zernio incluye un anexo para LGPD | [H, F3] |

---

## 6. Proceso mínimo viable para un fundador solo con agentes de IA

### 6.1 Qué dicen las fuentes

| Hallazgo | Fuente |
|---|---|
| La IA es un **amplificador**: hace más fuertes a los equipos con buenas bases y más visibles los problemas de los que no las tienen. El mayor retorno viene de la calidad de la plataforma interna y la claridad del flujo de trabajo | [H, F60, F61] |
| La adopción de IA mejora el *throughput*, pero se asocia a más inestabilidad; solo 3% confía mucho en el código generado ⚠️ (cifras de coberturas secundarias) | [C, F61, F62] |
| Dale al agente una forma de verificar su trabajo (pruebas, build, captura); mantén CLAUDE.md corto; el contexto se llena rápido | [H, F63] |
| Shape Up dice en su apéndice que un equipo muy pequeño no necesita su estructura completa | [H, F31v1] |
| Ramas cortas y integración frecuente (*trunk-based*) se asocian a mejor desempeño | [C, F52v1] |

### 6.2 Documentos antes de escribir código (versión reducida de la v1) [O]

La v1 proponía 18 documentos. Para un fundador solo bastan los siguientes antes de la primera línea de código; el resto puede esperar a antes de lanzar.

| # | Documento | Tamaño | Depende de |
|---|---|---|---|
| 1 | Notas de 10–15 entrevistas y su resumen (sección 7) | Notas + 1 página | — |
| 2 | Lean Canvas con posicionamiento (D2) | 1 hoja | 1 |
| 3 | Hoja de unit economics (sección 2) | 1 hoja de cálculo | 1, 2 |
| 4 | PRD v1 con lista cerrada y **no-objetivos** | 3–5 páginas | 1–3 |
| 5 | Glosario y ciclo de vida de la pieza (borrador → aprobación → programada → publicada → falló) | 1 página | 4 |
| 6 | ADRs fundacionales: stack, base, tenancy, auth, Zernio como adaptador, sistema de diseño congelado | 1 página cada uno | 4, 5 |
| 7 | RFC del núcleo: conectar redes y publicar vía Zernio, con idempotencia y webhooks | 2–4 páginas | 6 |
| 8 | CLAUDE.md o AGENTS.md: comandos, definición de "hecho", qué no hacer | 1 página | 6 |

Antes de lanzar: modelo de amenazas, aviso de privacidad y términos, runbooks (Zernio caído, pago fallido, webhook perdido) y criterios de lanzamiento.

### 6.3 CI mínima: opciones

GitHub Actions da 2,000 minutos al mes gratis en repos privados con la cuenta gratuita, y es gratis en repos públicos [H, F64].

| Nivel | Chequeos | Pros | Contras |
|---|---|---|---|
| **Mínimo** | Tipos, lint, pruebas unitarias, **prueba de aislamiento entre agencias**, revisión de migraciones | Rápido (menos de 5 min); cubre el riesgo principal | No detecta regresiones visuales |
| **Intermedio** | Mínimo + 3 pruebas de punta a punta (crear pieza → aprobar → publicar con Zernio en modo prueba) + escaneo de secretos y dependencias | Protege el flujo que da dinero | Las pruebas de punta a punta son frágiles y lentas |
| **Completo** | Intermedio + regresión visual + accesibilidad + carga | Máxima confianza | Mucho mantenimiento para una persona; **NewHubly cayó en el exceso de proceso** [O] |

### 6.4 Revisiones: opciones

| Opción | Pros | Contras |
|---|---|---|
| Tú revisas cada PR del agente con una lista corta | Control total; aprendes el código | Tú eres el cuello de botella |
| Revisión automática con IA más la tuya solo en cambios de riesgo (auth, tenancy, pagos, migraciones) | Escala; concentra tu atención donde importa | Hay que definir qué es "riesgo" y respetarlo |
| Varios agentes con roles y doble revisión | Más ojos | **Fue uno de los excesos de NewHubly** [O]; mucho costo de coordinación |

### 6.5 Antipatrones que hay que vigilar (lecciones de NewHubly) [O]

| Antipatrón | Señal temprana | Contramedida posible |
|---|---|---|
| Exceso de proceso | Más tiempo en documentos y agentes que en el flujo principal | Tope de páginas por documento; nada de agentes con nombre |
| Rediseños constantes | Cambios visuales sin que un cliente los pida | ADR del sistema de diseño con **congelamiento** hasta el primer cliente que paga |
| Módulos secundarios antes de publicar | Trabajo en reportes, anuncios o chat antes de publicar | Lista cerrada en el PRD; la primera demo debe publicar de verdad |
| Cambio de infraestructura a mitad de camino | "Este otro stack sería mejor" | ADR de stack con criterios de revisión escritos de antemano (por ejemplo, solo si un límite duro bloquea a un cliente) |

---

## 7. Plan de validación

### 7.1 Guion de entrevistas a agencias (basado en *The Mom Test*)

Reglas del método: preguntar por hechos pasados, no por opiniones; no hablar de tu idea hasta el final; buscar compromisos (tiempo, dinero, reputación), no cumplidos [C, F7v1].

**Reclutamiento [O]:** agencias de 2 a 10 personas en México que manejen 3 o más marcas. Busca en tu red, LinkedIn, comunidades de marketing y clientes de Henry o Metricool que hablen en público. Meta: 10–15 entrevistas de 30 minutos.

**Preguntas**
1. Cuéntame cómo fue la última vez que preparaste la parrilla del mes de un cliente. ¿Qué pasos siguieron?
2. ¿Quién aprueba del lado del cliente? ¿Cómo te llegó la última aprobación (WhatsApp, correo, PDF)? ¿Cuánto tardó?
3. ¿Qué salió mal la última vez que una publicación no salió o salió mal?
4. ¿Qué herramientas usan hoy para planear, aprobar, publicar y reportar? ¿Cuánto pagan al mes en total?
5. ¿Probaron Henry, Metricool, Planable u otra? ¿Por qué se quedaron o se fueron?
6. ¿Cuántas marcas manejan y cuántas redes conecta cada una? *(Dato para la sección 2.)*
7. ¿Cómo entregan los reportes mensuales? ¿Cuánto tiempo les toma?
8. ¿Qué parte del proceso le cuesta más horas a tu equipo cada mes?
9. Si mañana desapareciera tu herramienta actual, ¿qué harías?
10. *(Solo al final)* Si existiera X que resuelve lo que me contaste, ¿te sumarías a una prueba piloto? ¿Pagarías por adelantado el primer mes?

### 7.2 Métricas de validación

| Etapa | Métrica | Cómo se mide |
|---|---|---|
| Problema | Proporción de agencias que describen el mismo dolor sin que lo sugieras | Notas de entrevistas |
| Gasto actual | Gasto mensual en herramientas y horas | Pregunta 4 y 8 |
| Compromiso | Agencias que aceptan un piloto o pagan por adelantado | Correo o pago |
| Datos de costo | Cuentas conectadas por marca | Pregunta 6 |
| Después de lanzar | Activación: primera publicación real hecha con Hubly en los primeros 7 días | Evento en el producto |
| Después de lanzar | Uso del link de aprobación por clientes de la agencia | Evento en el producto |
| Después de lanzar | Encuesta de Sean Ellis: % que estaría "muy decepcionado" sin el producto. La referencia es 40%; es una regla práctica, no un umbral validado ⚠️ | [C, F65, F66] |

### 7.3 Criterio para pasar a construir: opciones (lo eliges tú)

| Opción | Regla | Pros | Contras |
|---|---|---|---|
| **A. Por dolor** | 8 de 15 agencias describen el mismo dolor principal sin sugerencia | Rápido, barato | No prueba que paguen |
| **B. Por compromiso** | 3 o más agencias aceptan un piloto con fecha | Señal más fuerte | Toma más tiempo |
| **C. Por preventa** | 3 o más agencias pagan el primer mes por adelantado | La señal más fuerte | Difícil sin producto; puede requerir un piloto manual (*concierge*) |
| **D. Mixto con tiempo límite** | Si en 6 semanas no se cumple B, se reformula el segmento o el posicionamiento | Evita validar para siempre | El plazo es arbitrario |

---

## 8. Decisiones abiertas D2–D25

D1 (segmento: agencias de 2 a 10 personas en México y LatAm) y D7 (fundador solo) ya están cerradas. En cada decisión de abajo: **Rev.** = reversibilidad (Alta = barato cambiar después; Baja = caro o casi imposible).

### Negocio

**D2. Posicionamiento frente a Henry** · Criterios: qué atributo puedes demostrar en una demo de 5 minutos; qué usa hoy tu cliente; dónde fallan Henry y Metricool según las entrevistas.

| Opción | Pros | Contras | Costo | Rev. | Qué cambia |
|---|---|---|---|---|---|
| a. Más barato que Henry | Fácil de comunicar | Margen negativo al inicio (2.4); Metricool es aún más barato | Margen | Media | Precio y unit economics |
| b. Mejor flujo diario (parrilla → aprobación → publicación sin errores) | Es donde están las horas de la agencia | Difícil de mostrar en la página de inicio | Diseño y pruebas | Media | Prioridad del PRD y demo |
| c. Un entregable estrella para el cliente de la agencia (portal de aprobación o reporte) | Visible para el cliente final; la agencia lo presume | Hay que ser claramente mejor en eso | Medio | Media | Qué se construye primero |
| d. Nicho dentro del segmento (agencias de restaurantes, inmobiliarias, sucursales) | Menos competencia; mensajes más claros | Mercado más chico | Bajo | Alta | Página de inicio, plantillas |
| e. Decidir después de las entrevistas | Evita adivinar | Retrasa todo lo demás | Tiempo | — | — |

**D3. Unidad de precio** · Criterios: alinearse con el costo por cuenta de Zernio; que la agencia lo entienda; que escale con el valor.

| Opción | Pros | Contras | Costo | Rev. | Qué cambia |
|---|---|---|---|---|---|
| a. Por marca con N cuentas incluidas (y cargo por cuenta extra) | Fácil de entender; así cobran Henry y Planable | Si N es alto, se pierde margen con marcas de 8 cuentas | — | Media: cambiar precios a clientes existentes molesta | Medición de cuentas por marca; facturación |
| b. Plan base + marcas | Ingreso mínimo por cliente; predecible | Más difícil de comunicar | — | Media | Planes y límites en producto |
| c. Por cuenta conectada | Sigue exactamente tu costo | Poco intuitivo para la agencia; parece "caro" | — | Media | Facturación por uso |
| d. Por asiento | Conocido en SaaS | No sigue tu costo: una agencia de 2 personas con 20 marcas te da pérdida | — | Media | Modelo de usuarios |

**D4. Moneda y cobro** · Criterios: clientes mexicanos que necesitan CFDI vs. LatAm; Zernio cobra en USD.

| Opción | Pros | Contras | Rev. | Qué cambia |
|---|---|---|---|---|
| a. MXN | Natural para México; CFDI simple | Riesgo cambiario: tu costo está en USD | Media | Precios en MXN; margen sensible al tipo de cambio |
| b. USD | Sin riesgo cambiario | Fricción con agencias mexicanas | Media | Facturación en USD con CFDI |
| c. Ambas (MXN en México, USD en LatAm) | Cubre los dos | Dos listas de precios | Media | Dos catálogos de precios |

**D5. Salida al mercado**

| Opción | Pros | Contras | Costo | Rev. | Qué cambia |
|---|---|---|---|---|---|
| a. Prueba gratis con autoservicio | Escala; así lo hace Henry | Conectar redes es difícil; el onboarding tiene que ser muy bueno; con Zernio las cuentas de prueba también cuestan | Costo de Zernio de cuentas en prueba | Alta | Onboarding y límites de prueba |
| b. Solo con demo | Aprendes mucho; menos abandono | No escala; tu tiempo | Tu tiempo | Alta | Proceso de ventas |
| c. Híbrido | Equilibrio | Dos caminos que mantener | Medio | Alta | Ambos |

**D6. Figura legal:** ver la sección 5.1.

**D8. Nombre y marca** · Criterios: disponibilidad en el IMPI (clases 9, 35 y 42), dominio, redes sociales.

| Opción | Pros | Contras | Rev. | Qué cambia |
|---|---|---|---|---|
| a. Mantener "Hubly" | Ya existe el dominio | Hay que verificar la marca en el IMPI ⚠️ | Baja después de invertir en la marca | Registro y dominio |
| b. Cambiar | Si hay conflicto, mejor antes | Pierdes lo avanzado | Alta antes de lanzar | Todo lo visual |

### Producto

**D9. ¿El cliente final es usuario o solo un link?**

| Opción | Pros | Contras | Rev. | Qué cambia |
|---|---|---|---|---|
| a. Solo link sin cuenta (como Henry) | Cero fricción | Trazabilidad débil; el link puede reenviarse; hay que expirarlo y firmarlo | Media | Seguridad del link y auditoría |
| b. Cuenta opcional | Flexibilidad | Dos caminos | Media | Identidad |
| c. Cuenta obligatoria | Trazabilidad y permisos | Fricción: los clientes no quieren otra cuenta | Baja: quitar el login después es fácil, ponerlo molesta | Modelo de usuarios y costo de auth (Clerk cobra por usuario) |

**D10. Alcance de v1** · Criterio: lo mínimo por lo que una agencia pagaría según las entrevistas.

| Opción | Pros | Contras | Rev. |
|---|---|---|---|
| a. Núcleo: marcas, conectar redes, parrilla, aprobación por link, publicar, estado de cuentas | Llega rápido a cobrar | Sin reportes ni IA al inicio | Alta |
| b. Núcleo + reportes básicos | Responde a un dolor mensual | Las analíticas de Zernio tienen límites (3.2); más tiempo | Alta |
| c. Núcleo + IA (copys, memoria de marca) | Diferenciador visible | Riesgo de "módulo secundario antes de publicar" (lección de NewHubly) | Alta |

**D11. Método de trabajo**

| Opción | Pros | Contras | Rev. |
|---|---|---|---|
| a. Shape Up ligero (ciclos de 2–6 semanas con apuestas) | Enfoque; frena el alcance | Su propio apéndice dice que no hace falta para equipos muy chicos | Alta |
| b. Kanban personal con límite de trabajo en curso | Mínimo proceso | Fácil perder el rumbo sin metas por ciclo | Alta |
| c. Scrum | Conocido | Ceremonias pensadas para equipos | Alta |

### Ingeniería

**D12. Estilo de arquitectura**

| Opción | Pros | Contras | Rev. | Qué cambia |
|---|---|---|---|---|
| a. Monolito modular, una app | Lo más simple; consenso para empezar ("monolith first") | Requiere disciplina en las fronteras | Media | Estructura de carpetas |
| b. Monorepo con paquetes | Fronteras explícitas | Más herramientas y CI; **NewHubly lo usó** | Media | Herramientas |
| c. Servicios separados | Escala independiente | Excesivo para una persona | Baja | Operación |

**D13. Base de datos**

| Opción | Pros | Contras | Costo | Rev. |
|---|---|---|---|---|
| a. Postgres gestionado (Supabase, Neon u otro) | RLS, transacciones, ecosistema, estándar | Un servidor que dimensionar | $0–25 USD al inicio | Baja: migrar datos y consultas cuesta |
| b. D1 (SQLite distribuido) | Muy barato; base por agencia posible | Sin RLS; 10 GB por base; menos herramientas de reportes | ~$5 USD | Baja |
| c. Otra (MySQL/PlanetScale, etc.) | Escala probada | Sin RLS nativo | Variable | Baja |

**D14. Modelo de tenancy**

| Opción | Pros | Contras | Rev. | Qué cambia |
|---|---|---|---|---|
| a. Pool con RLS en la base | El aislamiento lo hace la base aunque el código falle | Rendimiento si no se indexa; hay que probar las políticas | Baja | Todas las consultas y pruebas |
| b. Pool con filtro obligatorio en la aplicación | Funciona con cualquier base | Un olvido = fuga de datos (es el riesgo n.º 1 de OWASP) | Baja | Capa de acceso a datos |
| c. Esquema por agencia | Aislamiento fuerte | Migraciones multiplicadas | Baja | Migraciones |
| d. Base por agencia (silo) | Aislamiento máximo; D1 lo permite barato | Reportes globales y migraciones más difíciles | Baja | Operación |

**D15. Hosting y plataforma:** ver la sección 4. Criterios: lo que ya conoces, colas incluidas, región, lock-in. Rev.: Baja (la lección de NewHubly es no cambiar a mitad de camino).

**D16. Autenticación**

| Opción | Pros | Contras | Costo a 1,000 agencias | Rev. |
|---|---|---|---|---|
| a. De la plataforma (Supabase Auth) | Incluida; integrada con RLS | Organizaciones a tu cargo | Incluido | Baja |
| b. Servicio dedicado (Clerk) | Organizaciones, invitaciones y roles listos | Costo por organización; datos en tercero | ~$925 USD al mes | Baja |
| c. Servicio dedicado (WorkOS) | 1 M de MAU gratis; SSO listo | SSO $125 por conexión; organizaciones a tu cargo | ~$0 sin SSO | Baja |
| d. Librería (Better Auth) | Gratis, MIT, plugin de organizaciones; datos en tu base | Tú mantienes la seguridad y las actualizaciones | $0 | Baja |

**D17. Colas y trabajos durables**

| Opción | Pros | Contras | Rev. |
|---|---|---|---|
| a. Servicio dedicado (Inngest, Trigger.dev) | Reintentos, panel, pasos | Otro proveedor; Inngest Pro $99 USD | Media |
| b. Nativo de la plataforma (Cloudflare Queues y Workflows; Supabase Queues) | Menos proveedores | Ata a la plataforma | Media |
| c. Sobre Postgres (pg-boss, pgmq) | Transaccional con tus datos (outbox fácil) | Tú operas la cola | Media |

**D18. Workspaces de Zernio** (el más importante para el margen)

| Opción | Pros | Contras | Costo por marca (5 cuentas) | Rev. |
|---|---|---|---|---|
| a. Uno para todo Hubly | Tramos más bajos: ~$5–9 USD por marca a escala | Un pago fallido o una suspensión tumba a todos; límite de 600 req/min compartido | $5–18 USD | Media: mover cuentas obliga a reconectar ⚠️ |
| b. Uno por agencia (Hubly paga) | Aislamiento de riesgo y límites | Nunca baja de ~$17 USD por marca | $17–24 USD | Media |
| c. Uno por agencia, la agencia paga a Zernio directamente | Sin costo variable para Hubly | Fricción enorme; la agencia ve a Zernio | $0 para Hubly | Baja |
| d. Mixto (agencias grandes en el suyo) | Flexibilidad | Dos modos que operar | Variable | Media |

**D19. Sistema de diseño**

| Opción | Pros | Contras | Rev. |
|---|---|---|---|
| a. Librería completa | Velocidad; accesibilidad incluida | Se ve genérico | Media |
| b. Primitivos sin estilo y tokens propios | Identidad con accesibilidad | Más trabajo inicial | Media |
| c. Todo propio | Control total | Lento; riesgo de rediseños (lección de NewHubly) | Media |

En cualquiera: **¿regla de congelamiento?** (por ejemplo, sin cambios visuales hasta el primer cliente que paga).

**D20. Idioma:** a. Solo español (barato) · b. i18n desde el inicio (más trabajo; útil si LatAm no hispana o EE. UU. entra en el plan). Rev.: Media.

**D21. Profundidad de pruebas y CI:** ver la sección 6.3. Rev.: Alta.

### Operación y legal

**D22. Proveedor de cobro y CFDI:** ver la sección 5.3. Rev.: Media.

**D23. Nivel de seguridad objetivo**

| Opción | Pros | Contras | Rev. |
|---|---|---|---|
| ASVS L1 | Cubre lo básico | Poco para tokens de redes y datos de clientes | Alta |
| ASVS L2 | Recomendado para apps con datos sensibles | Más trabajo | Alta |

**D24. Momento de SOC 2:** a. no por ahora · b. cuando un cliente empresa lo pida · c. proactivo. Para agencias de 2–10 personas, es raro que lo pidan [O]. Rev.: Alta.

**D25. SLO inicial:** a. Sin SLO público, solo monitoreo interno · b. SLO interno (por ejemplo, 99% de publicaciones a tiempo) · c. SLO en términos. Depende de Zernio, que no ofrece SLA en sus términos [H, F2]. Rev.: Alta para a y b, baja para c.

---

## 9. Recomendación de orden

Esto es **el orden** en que conviene decidir, no qué decidir. Cada paso usa lo que sale del anterior.

| Paso | Qué | Decisiones | Por qué en este orden [O] |
|---|---|---|---|
| 1 | Entrevistas (sección 7) | — | Dan los datos para casi todo lo demás: cuentas por marca, dolor, precio |
| 2 | Posicionamiento y alcance | D2, D10, D9 | Sin esto, el PRD es una lista de deseos |
| 3 | Precio y modelo de Zernio | D3, D4, D18, D5 | Juntas definen si hay margen (sección 2) |
| 4 | Hablar con Zernio | — | Precio empresarial, multi-tenant por escrito, exportación de tokens (3.5) |
| 5 | Figura legal, cobro y CFDI | D6, D22, D8 | Antes de cobrar al primer cliente |
| 6 | Stack (una sola vez, con ADR) | D12–D17, D19 | Después de saber qué se construye; congelar |
| 7 | Proceso y calidad | D11, D20, D21, D23 | Ajustado al stack elegido |
| 8 | Antes de lanzar | D24, D25, aviso de privacidad, runbooks | Cuando ya hay algo que lanzar |

---

## 10. Riesgos

| # | Riesgo | Probabilidad [O] | Impacto | Señal temprana | Mitigación posible |
|---|---|---|---|---|---|
| R1 | Margen negativo al inicio por el precio de Zernio | Alta si se copia el precio de Henry | Alto | Margen por marca < 0 en la hoja | D3, D18, precio en el rango de 2.5 |
| R2 | Suspensión o pausa de Zernio | Baja–media | Muy alto | Correos de facturación, 402 | 3.5: tarjeta de respaldo, monitoreo, puerto de publicación |
| R3 | Zernio sube precios o cambia el modelo | Media (ya pasó en 2026) | Alto | Anuncios en su blog o changelog | Cotización por escrito; alternativas evaluadas |
| R4 | Fuga de datos entre agencias | Media sin pruebas | Muy alto | — | D14 con pruebas de aislamiento en CI |
| R5 | Repetir los errores de NewHubly (proceso, rediseños, módulos, stack) | Media | Alto | Ver 6.5 | Congelamientos con ADR; lista cerrada |
| R6 | Las agencias no pagan más que Henry | Media | Alto | Entrevistas tibias | Criterio de 7.3; ajustar D2 |
| R7 | Metricool o Planable mejoran su flujo de aprobación | Media | Medio | Notas de producto públicas | Diferenciador que no sea solo precio |
| R8 | Incumplimiento fiscal (CFDI, IVA a LatAm) | Media sin contador | Medio | — | Contador antes de cobrar |
| R9 | Incumplimiento de la LFPDPPP | Media | Medio | — | Abogado; aviso con lista de encargados |
| R10 | Riesgo cambiario (cobrar en MXN y pagar en USD) | Media | Medio | El peso se deprecia | Colchón en el precio; D4 |
| R11 | Dependencia de la aprobación de Meta y TikTok si se usan apps propias | Media | Medio | Rechazos de App Review | Empezar el trámite temprano si se elige esa ruta |
| R12 | Límite de 600 req/min compartido (modelo A) | Baja al inicio | Medio | Respuestas 429 | Cola con control de ritmo; caché de analíticas |

---

## 11. Limitaciones de este reporte

- Los precios cambian. Todos se revisaron el 8 o 9 de diciembre de 2026.
- No pude abrir la tabla vigente de comisiones de Mercado Pago (error 403); uso páginas en caché ⚠️.
- Metricool y Planable muestran dos juegos de precios cada uno, sin dejar claro cuál es mensual o anual ⚠️.
- No revisé los precios de Railway, Render ni Fly (S4).
- Los costos de stack son estimados con supuestos propios, no presupuestos.
- Lo legal y fiscal sale en parte de despachos y blogs especializados, no del texto oficial. Confírmalo con abogado y contador.
- No hay información pública sobre el proveedor ni los costos de Henry. Solo uso su sitio y sus términos públicos.
- No usé material de ingeniería inversa.
- Las referencias con sufijo **v1** (por ejemplo [F7v1]) remiten a fuentes ya citadas en la versión anterior; las incluyo abajo.

---

## 12. Fuentes

### Zernio
- **[F1]** Zernio — Precios: https://zernio.com/pricing · versión en texto: https://zernio.com/pricing.md
- **[F2]** Zernio — Términos de servicio (actualizados el 7 de diciembre de 2026): https://zernio.com/terms
- **[F3]** Zernio — DPA (3 de diciembre de 2026): https://zernio.com/dpa
- **[F4]** Zernio — Multi-tenant (pagos, pausa, workspaces, externalId, salud de cuentas, desconexión): https://docs.zernio.com/multi-tenant.md
- **[F5]** Zernio — Apps propias por plataforma: https://docs.zernio.com/multi-tenant/own-apps.md · Dominio de conexión propio: https://docs.zernio.com/guides/custom-domains.md
- **[F6]** Zernio — Saldo prepagado (desde el 1 de diciembre de 2026): https://docs.zernio.com/pricing/balance.md
- **[F7]** Zernio — "We killed our pricing tiers" (6 de mayo de 2026) [P]: https://zernio.com/blog/pay-per-account-pricing
- **[F8]** PostPeer — Zernio pricing change (competidor, lo dice el propio autor) [P]: https://www.postpeer.dev/blog/zernio-pricing-change-2026
- **[F9]** Zernio — Subprocesadores (9 de octubre de 2026): https://zernio.com/subprocessors
- **[F10]** Zernio — Política de privacidad (6 de diciembre de 2026): https://zernio.com/privacy
- **[F11]** Zernio — Changelog y política de versiones: https://docs.zernio.com/changelog · https://docs.zernio.com/llms/changelog.txt
- **[F12]** Zernio — Límites de uso: https://docs.zernio.com/guides/rate-limits.md
- **[F13]** Zernio — Webhooks: https://docs.zernio.com/webhooks.md · Plataformas: https://docs.zernio.com/platforms.md
- **[F14]** EveryDev — Zernio (cambio de nombre) [P]: https://www.everydev.ai/developers/zernio · Blotato — Zernio pricing (competidor) [P]: https://www.blotato.com/blog/zernio-pricing
- **[F15]** AppSumo — reseñas de usuarios de Late/Zernio (no verificadas): https://appsumo.com/products/late/reviews/miss-used-trust-violated-agreements-st-380368/ · https://appsumo.com/products/late/reviews/zerniocom-formerly-late-development-c-382720/

### Alternativas a Zernio y plataformas
- **[F16]** Ayrshare — Precios: https://www.ayrshare.com/pricing/
- **[F17]** Outstand — Sitio y precios [P]: https://www.outstand.so
- **[F30]** Meta — Instagram Platform, niveles de acceso, App Review y Business Verification: https://developers.facebook.com/documentation/instagram-platform/overview
- **[F31]** TikTok — Content Posting API, auditoría: https://developers.tiktok.com/doc/content-posting-api-get-started
- **[F32]** Meta — Publicación de contenido y límite de publicaciones: https://developers.facebook.com/docs/instagram-platform/content-publishing/ · https://developers.facebook.com/docs/instagram-platform/instagram-graph-api/reference/ig-user/content_publishing_limit

### Competencia
- **[F20]** Henry — Sitio y precios: https://henry.cm (sección #precios)
- **[F21]** Henry — Términos (precios en MXN sin IVA en México; 1 de diciembre de 2026): https://henry.cm/terminos
- **[F22]** Metricool — Precios: https://metricool.com/pricing/
- **[F23]** Planable — Precios: https://www.planable.io/pricing/

### Stacks
- **[F24]** Supabase — Precios: https://supabase.com/pricing
- **[F25]** Cloudflare Workers — Precios (incluye Queues y Durable Objects): https://developers.cloudflare.com/workers/platform/pricing/
- **[F26]** Cloudflare Workflows — Precios: https://developers.cloudflare.com/workflows/reference/pricing/
- **[F27]** Cloudflare D1 — Precios y límites: https://developers.cloudflare.com/d1/platform/pricing/ · https://developers.cloudflare.com/d1/platform/limits/
- **[F28]** Cloudflare R2 — Precios: https://developers.cloudflare.com/r2/pricing/
- **[F29]** Neon — Precios: https://neon.com/pricing
- **[F33]** Vercel — Plan Hobby (uso personal no comercial): https://vercel.com/docs/plans/hobby · Fair use: https://vercel.com/docs/limits/fair-use-guidelines · Términos: https://vercel.com/terms
- **[F34]** Vercel — Precios: https://vercel.com/pricing
- **[F35]** Supabase Queues: https://supabase.com/docs/guides/queues
- **[F35b]** Supabase — Row Level Security: https://supabase.com/docs/guides/database/postgres/row-level-security
- **[F36]** Inngest — Precios: https://www.inngest.com/pricing
- **[F36b]** Clerk — Precios: https://clerk.com/pricing
- **[F36c]** WorkOS — Precios: https://workos.com/pricing
- **[F37]** Trigger.dev — Precios: https://trigger.dev/pricing
- **[F38]** Better Auth — Plugin de organizaciones: https://www.better-auth.com/docs/plugins/organization · Repositorio (licencia MIT): https://github.com/better-auth/better-auth

### Cobro y facturación en México
- **[F40]** Stripe México — Precios: https://stripe.com/mx/pricing · Pagos: https://stripe.com/mx/payments/pricing · Métodos locales: https://stripe.com/mx/pricing/local-payment-methods
- **[F41]** Mercado Pago — Link de pago y tarifas (versiones en caché ⚠️): https://www.mercadopago.com.mx/herramientas-para-vender/link-de-pago
- **[F42]** Mercado Pago — API de suscripciones: https://www.mercadopago.com.mx/developers/es/docs/subscriptions/landing
- **[F43]** Facturapi — Precios: https://www.facturapi.io/precios

### Legal y fiscal en México
- **[F45]** IDC Online — SAS 2026: actualizan tope de ingresos anuales: https://idconline.mx/comercio-exterior/2026/01/09/sas-2026-actualizan-tope-de-ingresos-anuales
- **[F46]** DOF (SIDOF) — Factor de actualización del tope de la SAS: https://sidof.segob.gob.mx/notas/5777134
- **[F47]** IDC Online — ¿Fin al tope de ingresos en las SAS? (mayo de 2026): https://idconline.mx/corporativo/2026/05/20/fin-al-tope-de-ingresos-en-las-sas-el-senado-alista-reforma-clave
- **[F48]** RESICO, guías secundarias: https://blog.alegra.com/mexico/resico-personas-fisicas/ · https://www.siigo.com/mx/blog/obligaciones-fiscales/resico-personas-fisicas-requisitos-proceso/
- **[F49]** El Contribuyente — RESICO 2027 (tope propuesto, sin confirmar ⚠️): https://www.elcontribuyente.mx/2026/11/resico-2027-nuevos-topes-tasas-salida-y-reingreso-al-regimen/ · Exclusión por plataformas: https://www.contadoresmexico.org.mx/Boletin/impedimento-tributar-ingresos-plataformas-tecnologicas-Resico
- **[F50]** Facturama — Factura global CFDI 4.0 [P]: https://facturama.mx/docs/es/cfdi40/factura-global · RFC genérico para extranjeros: https://siemprealdia.co/mexico/fiscal/rfc-generico-para-extranjeros-en-el-cfdi/
- **[F51]** LFPDPPP, texto vigente (Cámara de Diputados): https://www.diputados.gob.mx/LeyesBiblio/pdf/LFPDPPP.pdf
- **[F52]** EY — Nueva LFPDPPP: https://www.ey.com/es_mx/technical/tax/boletines-fiscales/nueva-ley-federal-proteccion-datos-personal-posesion-particulares · KPMG: https://kpmg.com/mx/es/tendencias/2025/04/flash-nueva-ley-federal-de-proteccion-de-datos-personales-en-posesion-de-los-particulares.html
- **[F53]** Hogan Lovells — Mexico's new federal data protection law: https://www.hoganlovells.com/es/publications/mexicos-new-federal-data-protection-law-what-it-means-for-companies · Littler: https://www.littler.com/es/news-analysis/asap/mexico-tiene-nueva-ley-en-materia-de-proteccion-de-datos-personales
- **[F54]** IDC Online — Ajustes en el aviso de privacidad: https://idconline.mx/corporativo/2025/03/31/ajustes-en-el-aviso-de-privacidad-con-la-ley-de-proteccion-de-datos
- **[F55]** BDO México — IVA en exportación de servicios (2025): https://www.bdomexico.com/getmedia/a376d6d8-d5f3-4e60-842d-13b283638ad7/IVA_Exportacion_Servicios_Carlos_S_P_2025.pdf?ext=.pdf
- **[F56]** ContadorMX — IVA en exportación de servicios: https://contadormx.com/iva-exportacion-de-servicios-mexico-aplica-la-tasa-cero-liva/ · SDV — Art. 29 LIVA: https://sdv.com.mx/compendio/ley-iva/articulo-29/

### Proceso y validación
- **[F60]** DORA — 2025 State of AI-assisted Software Development: https://dora.dev/dora-report-2025/ · PDF: https://services.google.com/fh/files/misc/2025_state_of_ai_assisted_software_development.pdf
- **[F61]** Google Cloud — Announcing the 2025 DORA report: https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report · Google — Inside our 2025 DORA report: https://blog.google/technology/developers/dora-report-2025/
- **[F62]** InfoQ — DORA State of AI in Dev 2025: https://www.infoq.com/news/2025/09/dora-state-of-ai-in-dev-2025
- **[F63]** Anthropic — Claude Code best practices: https://code.claude.com/docs/en/best-practices · https://www.anthropic.com/engineering/claude-code-best-practices
- **[F64]** GitHub — Facturación de GitHub Actions: https://docs.github.com/en/billing/concepts/product-billing/github-actions
- **[F65]** First Round Review — How Superhuman built an engine to find product-market fit: https://review.firstround.com/how-superhuman-built-an-engine-to-find-product-market-fit
- **[F66]** First Round Review — How to measure product-market fit: https://review.firstround.com/how-to-measure-product-market-fit/

### Fuentes de la v1 citadas aquí
- **[F1v1]** Stripe Atlas — Creating your founding documents: https://stripe.com/en-ee/guides/atlas/creating-your-founding-documents
- **[F7v1]** Rob Fitzpatrick — *The Mom Test* (resumen): https://mtlynch.io/book-reports/the-mom-test/
- **[F24v1]** SAT — Factura electrónica: https://www.sat.gob.mx/minisitio/Factura/proveedores_requisitos.htm
- **[F25v1]** Secretaría de Economía — Manual SAS: https://www.gob.mx/cms/uploads/attachment/file/849955/Manual_de_usuario_SAS_Ciudadanos.pdf
- **[F31v1]** Basecamp — Shape Up, apéndice para equipos pequeños: https://basecamp.com/shapeup/4.5-appendix-06
- **[F52v1]** DORA — Trunk-based development: https://dora.dev/capabilities/trunk-based-development/
- Otras fuentes de la v1 (ADR/MADR, C4, OWASP Top 10:2025, ASVS, AWS SaaS Lens, Google SRE, WCAG 2.2): https://adr.github.io/madr · https://c4model.com/ · https://owasp.org/Top10/2025/ · https://owasp.org/www-project-application-security-verification-standard/ · https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/general-design-principles.md · https://sre.google/workbook/implementing-slos/ · https://www.w3.org/TR/WCAG22/ · Martin Fowler, MonolithFirst: https://martinfowler.com/bliki/MonolithFirst.html
