# Redes sociales y canales: qué se puede hacer por red y cómo avisar al cliente

**Fecha:** 9 de diciembre de 2026 · **Idioma:** español · **Relacionado:** `2026-12-09-fundamentos-v2.md` (riesgo Zernio, límites)

Este reporte responde dos preguntas que afectan el alcance de v1 (D10) y el portal de aprobación (D9):
1. Qué permite cada red a través de Zernio: formatos, analíticas, requisitos de cuenta y topes.
2. Cómo avisarle al cliente de la agencia que tiene algo por aprobar: WhatsApp, correo o ambos, y cuánto cuesta.

**No decide** qué redes ni qué canal entran en v1.

**Marcas:** **[H]** documentación oficial revisada el 9 de diciembre de 2026 · **[3]** fuente de terceros · **[O]** opinión o cálculo mío · **⚠️** en conflicto o sin confirmar.

---

## 1. Resumen ejecutivo

1. **Cada red exige un tipo de cuenta, y eso define el onboarding de la agencia.**
   - Instagram: cuenta Business o Creator; las personales no publican por API.
   - Facebook: una Página, no un perfil.
   - Threads: una cuenta Business o Creator de Instagram con Threads activo.
   - LinkedIn: perfil o página de empresa, a elegir al conectar.

   [H, R1–R9] Hubly tiene que detectar y explicar esto **antes** de que la agencia intente conectar [O].

2. **Las analíticas no son parejas entre redes.**
   - Google Business **ya no da métricas por publicación**, solo por ubicación ("Google retired per-post insights").
   - TikTok tiene analíticas "limitadas".
   - Los perfiles personales de LinkedIn solo reportan publicaciones hechas vía Zernio.
   - Zernio sincroniza métricas aproximadamente cada hora, guarda historial de seguidores hasta un año y entrega hasta 366 días por consulta (90 por defecto).

   [H, R1–R10] Un reporte "igual para todas las redes" no es posible; hay que diseñarlo por red [O].

3. **X cuesta por publicación:** $0.015 USD, o **$0.20 con enlace**, con saldo prepagado [H, R6]. Las demás redes no tienen costo por publicación en Zernio.

4. **WhatsApp es barato para avisos, pero cobra por mensaje desde julio de 2025:**
   - Mensajes de utilidad en México: ~$0.16–0.17 MXN; de marketing: ~$0.62–0.73 MXN. Las dos cifras son de terceros y no coinciden ⚠️ [3, R14, R15].
   - 1,000 mensajes de servicio gratis al mes por número.
   - Desde octubre de 2026 los mensajes de servicio también se cobran después de esos 1,000.
   - Las tarifas en MXN cambian otra vez el 1 de enero de 2027.

   [H, R12] Un aviso por lote de aprobación costaría centavos por agencia al mes [O, cálculo en 3.3].

5. **El correo sigue siendo la opción más simple:** Resend da 3,000 correos al mes gratis (100 al día) y Pro cuesta $20 USD por 50,000 [H, R16]. Postmark cuesta $15 USD por 10,000 [H, R17].

6. **Si algún día dejas Zernio por integraciones propias, cada red pone barreras distintas:**
   - YouTube: 100 subidas al día por proyecto por defecto [H, R11].
   - LinkedIn: su API de páginas de empresa es un producto "vetted" que requiere aprobación y un video de demostración para el nivel estándar [H, R13].
   - Meta: App Review y Business Verification.
   - TikTok: auditoría (fundamentos v2).

---

## 2. Capacidades por red vía Zernio [H, R1–R9]

| Red | Formatos | Requisito de cuenta | Analíticas | Primer comentario | Tope diario (Zernio) | Advertencias |
|---|---|---|---|---|---|---|
| **Instagram** | Feed, carrusel, historia, reel | **Business o Creator** | Sí | No mencionado | 100 por 24 h | Las cuentas personales no publican por API |
| **Facebook** | Feed (texto, imagen, video, multi-imagen, carrusel de enlaces), historia, reel | **Página** | Sí | **Sí** | 250 por página | Los perfiles personales no publican |
| **TikTok** | Video, carrusel de fotos (hasta 35) | Business o desarrollador | **Limitadas** | No mencionado | 15 videos + 15 fotos (app Business) | Con app Business los videos salen públicos; la publicación directa puede fallar "at capacity" |
| **LinkedIn** | Texto, imágenes (hasta 20), 1 video, documento (PDF, PPT, DOC), encuesta, repost | Perfil o página de empresa | Completas en páginas; **limitadas en perfiles** | **Sí** | 50 | Video de 10 min (perfil) o 30 min (página); contenido duplicado da error 422; sin mensajes directos |
| **YouTube** | Video, Shorts (por duración y proporción) | Canal | Sí | No mencionado | 50 | Se sube como privado y YouTube lo publica a la hora programada; canales no verificados limitados a 15 min |
| **X** | Texto, imágenes (hasta 20), video, hilos, citas, encuestas | Cuenta | Sí | Hilos | 50 | **$0.015 por publicación, $0.20 con enlace**; sin saldo responde 402; 280 caracteres sin Premium |
| **Google Business** | Texto, texto + imagen, CTA, evento, oferta | Ubicación | **Solo por ubicación**, no por publicación | No mencionado | 50 | Sin video; las publicaciones se ven ~7 días; maneja reseñas |
| **Threads** | Texto, imagen, video (5 min), carrusel, hilo | Instagram Business o Creator con Threads | Sí (vistas, likes, comentarios, compartidos) | **Sí** | 250 | 500 caracteres |
| **Pinterest** | Pin de imagen o video (uno por pin) | Cuenta con tablero | Sí, por pin y diaria por cuenta | — | 25 | Requiere `boardId`; sin carruseles; 800 caracteres |

### Analíticas en Zernio [H, R10]

- **Métricas por publicación:** impresiones, alcance, likes, comentarios, compartidos, guardados, clics, vistas, tasa de interacción. Si la red no reporta una métrica, aparece como `0`.
- **Frecuencia:** sincroniza en segundo plano más o menos cada hora; las analíticas de publicación tienen caché de una hora.
- **Historial:** seguidores hasta un año; consulta de hasta 366 días (90 por defecto).
- **Límite:** las analíticas tienen su propio límite por segundo (ver fundamentos v2).

**Lectura [O]:** un "0" puede significar "no hubo interacción" o "la red no lo reporta". El reporte de Hubly tiene que distinguirlos para no engañar al cliente de la agencia.

### Implicaciones para el onboarding de la agencia [O]

| Problema | Cuándo aparece | Mitigación posible |
|---|---|---|
| El cliente tiene Instagram personal | Al conectar | Guía para pasar a Business o Creator antes de conectar |
| El cliente no tiene Página de Facebook | Al conectar | Igual |
| Threads no activado | Al conectar | Igual |
| LinkedIn conectado como perfil cuando querían página | Después, al ver analíticas pobres | Preguntar explícitamente al conectar |
| La publicación en X cuesta más con enlace | Al facturar | Mostrar el costo o excluir X de v1 (decisión) |
| Google Business sin métricas por publicación | Al hacer el reporte | Reporte por ubicación |

---

## 3. Avisos y aprobaciones: WhatsApp y correo

### 3.1 WhatsApp Business Platform [H, R12]

| Tema | Detalle |
|---|---|
| Modelo | Por mensaje desde el 1 de julio de 2025; se cobra al entregarse, según categoría y país del destinatario |
| Categorías | Plantillas de **marketing**, **utilidad** y **autenticación**; mensajes de **servicio** (sin plantilla); desde julio de 2026, "Meta Business Agent" |
| Gratis | Los mensajes que inicia el usuario; 1,000 mensajes de servicio al mes por número (sin acumular); mensajes dentro de la ventana de un anuncio Click-to-WhatsApp |
| Utilidad dentro de la ventana de 24 h | ⚠️ No se pudo confirmar en el texto de Meta; Twilio se contradice entre su calculadora y sus preguntas frecuentes |
| Cambios de octubre de 2026 | Los mensajes de servicio se cobran después de los 1,000 gratis; 40 tarifas cambiaron, incluida la de marketing en México |
| Próximo cambio | Nuevas tarifas, incluidas las de MXN, el 1 de enero de 2027 |
| México | Mercado propio; tarifas en la tabla oficial en MXN (no la abrí) |

**Tarifas de México según terceros** ⚠️ (no coinciden):

| Categoría | AiSensy [3, R14] | Invent [3, R15] |
|---|---|---|
| Marketing | ~$0.62 MXN | $0.7298 MXN (desde oct 2026) |
| Utilidad | ~$0.17 MXN | $0.1565 MXN (descuentos por volumen de 5% a 25%) |
| Autenticación | ~$0.17 MXN | $0.1565 MXN |

**Intermediarios:** Twilio cobra **$0.005 USD por mensaje** encima de lo que cobra Meta [H, R18]. Zernio también ofrece WhatsApp (fundamentos v2) con su propio medidor de mensajes ⚠️ (no está claro si incluye la tarifa de Meta).

### 3.2 Correo transaccional

| Proveedor | Gratis | Pago | Fuente |
|---|---|---|---|
| Resend | 3,000 al mes, 100 al día | $20 USD por 50,000; $35 por 100,000 | [H, R16] |
| Postmark | 100 al mes | $15 USD por 10,000 | [H, R17] |

### 3.3 Costo estimado de avisos por agencia [O, cálculo]

Supuestos: 6 marcas, un lote de aprobación por marca por semana (24 al mes), un recordatorio por lote (24 más). Total: 48 avisos al mes por agencia.

| Canal | Costo mensual por agencia | Con 100 agencias |
|---|---|---|
| WhatsApp de utilidad (~$0.16 MXN) | ~$8 MXN | ~$800 MXN (~$43 USD) |
| WhatsApp vía Twilio (+$0.005 USD) | ~$8 MXN + $0.24 USD | ~$1,250 MXN |
| Correo (Resend Pro) | Casi $0 | $20 USD en total (4,800 correos entran en Pro) |

**Lectura [O]:** el costo no decide el canal. Lo que decide es dónde aprueba de verdad el cliente de la agencia. En México, 97.2% de los usuarios de internet se conectan con un celular inteligente [H, ver `2026-12-09-mercado-y-adquisicion.md`], y la mediana hasta aprobar es de 42 horas (`2026-12-09-competencia-ampliada.md`).

**Costos que no son de dinero:**
- WhatsApp exige plantillas aprobadas por Meta, un número dedicado y verificación del negocio.
- El correo puede caer en spam.

---

## 4. Barreras si se construyen integraciones propias

| Red | Barrera | Fuente |
|---|---|---|
| Meta (IG, FB, Threads) | App Review, Business Verification, Advanced Access | fundamentos v2 [F30] |
| TikTok | Auditoría; sin ella todo se publica en privado | fundamentos v2 [F31] |
| LinkedIn | API de Community Management **"vetted"**: nivel de desarrollo con 500 llamadas por app; nivel estándar exige video de demostración por caso de uso; la API de publicaciones de miembros está **cerrada** a nuevas solicitudes | [H, R13] |
| YouTube | Cuota por defecto: **100 `videos.insert` al día por proyecto** y 10,000 unidades para el resto | [H, R11] |

---

## 5. Decisiones abiertas (sin elegir)

**D-RC1. Redes en v1**

| Opción | Pros | Contras |
|---|---|---|
| a. Solo Meta (IG, FB) | Concentra el 56% de la inversión en redes en México (ver mercado) | Deja fuera TikTok, que crece |
| b. Meta + TikTok + LinkedIn | Cubre la mayoría de los casos de agencias | TikTok con analíticas limitadas |
| c. Todas las que soporta Zernio | Paridad con la competencia | Más casos raros que diseñar y probar (X con costo, Google Business sin métricas) |

**D-RC2. Canal de aviso al cliente**

| Opción | Pros | Contras |
|---|---|---|
| a. Solo correo | Barato y simple | Puede caer en spam; se lee poco en el celular [O] |
| b. Solo WhatsApp | Donde ya está la conversación [O] | Plantillas, número, verificación, costo por mensaje |
| c. Correo + enlace que la agencia comparte por su propio WhatsApp | Sin integración con Meta; la agencia usa su chat actual | Menos automatizado; sin confirmación de entrega |
| d. Ambos integrados | Máxima cobertura | Más trabajo y más costo |

**D-RC3. Proveedor de WhatsApp (si aplica):** Meta Cloud API directo / Twilio (+$0.005 por mensaje) / Zernio.

**D-RC4. Reporte por red o unificado:** unificado con aviso de "la red no lo reporta" / por red / mixto.

---

## 6. Limitaciones

- No abrí la tabla oficial de tarifas de WhatsApp en MXN. Las cifras de México son de terceros y no coinciden.
- Los formatos y topes son los que documenta Zernio, que pueden diferir de lo que permite la API directa de cada red.
- No verifiqué en una cuenta real ningún flujo de conexión.

---

## 7. Fuentes

- **[R1]** Zernio — Instagram: https://docs.zernio.com/platforms/instagram.md
- **[R2]** Zernio — Facebook: https://docs.zernio.com/platforms/facebook.md
- **[R3]** Zernio — TikTok: https://docs.zernio.com/platforms/tiktok.md
- **[R4]** Zernio — LinkedIn: https://docs.zernio.com/platforms/linkedin.md
- **[R5]** Zernio — YouTube: https://docs.zernio.com/platforms/youtube.md
- **[R6]** Zernio — X: https://docs.zernio.com/platforms/twitter.md
- **[R7]** Zernio — Google Business Profile: https://docs.zernio.com/platforms/google-business.md
- **[R8]** Zernio — Threads: https://docs.zernio.com/platforms/threads.md
- **[R9]** Zernio — Pinterest: https://docs.zernio.com/platforms/pinterest.md · Índice: https://docs.zernio.com/platforms.md
- **[R10]** Zernio — Analytics: https://docs.zernio.com/products/analytics.md
- **[R11]** YouTube Data API — Cuotas: https://developers.google.com/youtube/v3/getting-started · https://developers.google.com/youtube/v3/determine_quota_cost
- **[R12]** Meta — Precios de WhatsApp Business Platform: https://developers.facebook.com/docs/whatsapp/pricing · Tarifas: https://business.whatsapp.com/products/platform-pricing#rates
- **[R13]** LinkedIn — Community Management API: https://learn.microsoft.com/en-us/linkedin/marketing/community-management/community-management-overview
- **[R14]** AiSensy — Proveedores de WhatsApp API en México [3]: https://m.aisensy.com/blog/best-whatsapp-api-providers-mexico/
- **[R15]** Invent — Precios de WhatsApp en México [3]: https://www.useinvent.com/whatsapp-pricing/mexico
- **[R16]** Resend — Precios: https://resend.com/pricing
- **[R17]** Postmark — Precios: https://postmarkapp.com/pricing
- **[R18]** Twilio — Precios de WhatsApp: https://www.twilio.com/en-us/whatsapp/pricing
