# Requisitos de las plataformas: lo que TikTok, Meta y la ley obligan a poner en el producto

**Fecha:** 9 de diciembre de 2026 · **Idioma:** español · **Relacionado:** `2026-12-09-redes-y-canales.md`, `2026-12-09-alternativas-a-zernio.md`, `2026-12-09-ux-y-sistema-de-diseno.md`

Algunas reglas de plataforma no son opcionales: definen pantallas y campos del composer. Si no se conocen antes de diseñar, aparecen después como rediseño. Este reporte cubre:
- las reglas de UX de TikTok para apps de terceros;
- las etiquetas de IA y de contenido pagado en Instagram y TikTok;
- la eliminación de datos de Meta;
- la guía de Profeco para publicidad en redes.

**No decide** cómo implementarlas.

**Marcas:** **[H]** documento oficial revisado el 9 de diciembre de 2026 · **[3]** medio o fuente secundaria · **[O]** opinión mía · **⚠️** sin confirmar.

---

## 1. Resumen ejecutivo

1. **TikTok dicta cómo debe verse la pantalla de publicar** en cualquier app que use su API de publicación directa. Las *Content Sharing Guidelines* se actualizaron el 30 de noviembre de 2026 [H, P1]. La pantalla debe:
   - mostrar el apodo de la cuenta;
   - pedir la privacidad **sin valor por defecto**;
   - dejar comentarios, dúo y stitch **apagados por defecto**;
   - incluir el aviso de contenido comercial;
   - mostrar una vista previa;
   - pedir una declaración de consentimiento antes de publicar.

   Zernio expone los campos (`content_preview_confirmed`, `express_consent_given`, `commercialContentType`, etc.), pero **la pantalla es responsabilidad de Hubly** [H, P2; O].

2. **Esto choca con la idea de "programar en lote y aprobar por enlace"** [O]:
   - TikTok pide que el usuario elija manualmente la privacidad y dé su consentimiento en el momento de publicar.
   - ¿Quién da ese consentimiento: la agencia al programar o el cliente al aprobar?
   - ¿Vale el consentimiento si la publicación sale días después?

   No encontré una respuesta oficial ⚠️. Hay que revisarlo con la documentación de TikTok o con Zernio antes de diseñar el flujo de TikTok.

3. **Etiqueta de IA en Instagram:** Zernio tiene el campo `isAiGenerated`. Debe ponerse **al crear** la publicación ("Meta cannot add the label to a published post") [H, P3].
   - Desde diciembre de 2026, Instagram quita de recomendaciones las publicaciones con contenido realista hecho con IA que no estén etiquetadas. A quien reincide se lo quita a nivel perfil [3, P5].
   - Para una agencia, una publicación sin etiqueta puede costarle alcance al cliente [O].

4. **Etiqueta de IA en TikTok:** TikTok exige etiquetar contenido realista generado o muy editado con IA [H, P6].
   - Zernio menciona "AI disclosure" en TikTok, pero **no documenta el nombre del campo** ⚠️ [H, P2].
   - Según terceros, la API de TikTok usa `is_aigc` ⚠️ [3, P7].

5. **Contenido pagado:**
   - Instagram: `isPaidPartnership` (requiere login con Facebook) y `brandedContentSponsors` [H, P3].
   - TikTok: `commercialContentType` ("brand_organic" o "brand_content"); el contenido de marca no puede ser privado [H, P1, P2].
   - En México, la guía de Profeco (2023) pide que la leyenda de publicidad sea visible y no quede escondida entre hashtags. No está claro qué tan obligatoria es [3, P9].

6. **Eliminación de datos de Meta:** una app de Meta debe tener una URL de callback que borre los datos de un usuario cuando lo pida, y responder con un código de confirmación. Si no cumple, Meta puede deshabilitar la app [H, P8].
   - Si Hubly usa la app de Zernio, esta obligación es de Zernio.
   - Si Hubly usa apps propias (D-ZA2, opción e), es de Hubly [O].

---

## 2. TikTok: Content Sharing Guidelines [H, P1]

| Requisito | Texto oficial (resumen) | Implicación para Hubly [O] |
|---|---|---|
| Apodo del creador | "The upload page must display the creator's nickname" | Mostrar la cuenta de destino en el composer |
| Info actualizada | "Retrieve the latest creator info when rendering the Post to TikTok page" | Llamar al endpoint de creator info cada vez que se abre la pantalla (Zernio: `GET /v1/accounts/{accountId}/tiktok/creator-info`) |
| Privacidad | "Users must manually select … there should be no default value" | Selector vacío; no se puede guardar un valor por defecto por marca ⚠️ |
| Interacciones | "None should be checked by default"; las desactivadas en la app se muestran en gris | Interruptores apagados; en fotos solo "Allow Comment" |
| Contenido comercial | Interruptor apagado por defecto; "Your brand" → "Promotional content"; "Branded content" → "Paid partnership"; botón de publicar deshabilitado si el interruptor está encendido sin opción elegida | Validación en el composer |
| Contenido de marca y privacidad | Solo público o amigos | Validación cruzada |
| Declaración | "By posting, you agree to TikTok's Music Usage Confirmation" (más la Branded Content Policy si aplica) | Texto fijo junto al botón |
| Vista previa y consentimiento | Mostrar vista previa; enviar solo con consentimiento expreso | Paso de confirmación |
| Sin marcas de agua | No agregar logos ni texto promocional al contenido | No poner "Hecho con Hubly" en el video |
| Procesamiento | Avisar que puede tardar minutos; consultar estado o usar webhooks | Estado "procesando" en la UI |
| Clientes sin auditar | Todo sale privado; hasta 5 usuarios en 24 h | Aplica solo con app propia de TikTok |

**Campos en Zernio [H, P2]:**
- `privacy_level`, con valores de `privacyLevels` del creador;
- `allow_comment`, `allow_duet`, `allow_stitch` (marcados como requeridos; "TikTok forbids defaulting these fields");
- `commercialContentType`;
- `content_preview_confirmed` y `express_consent_given` ("a legal requirement from TikTok");
- con conexiones de app Business, los videos solo pueden ser públicos.

---

## 3. Etiquetas de IA

| Plataforma | Regla | Campo vía Zernio | Consecuencia de no etiquetar | Fuente |
|---|---|---|---|---|
| Instagram, Facebook, Threads | Video fotorrealista o audio realista hecho o alterado con IA puede requerir etiqueta; las imágenes se etiquetan si se detectan | `isAiGenerated` (Instagram); se pone al crear | Desde dic 2026 en Instagram: sin recomendaciones a nuevas audiencias; a nivel perfil si reincide | [H, P4; 3, P5; H, P3] |
| Instagram, exenciones | Caricaturas, animación y ediciones menores no requieren etiqueta; una etiqueta bien puesta no baja el alcance (según Instagram) | — | — | [3, P5] |
| Anuncios de Meta | "AI info" en "About this ad"; distinta de la etiqueta de colaboración pagada | — | — | [3, P10] |
| TikTok | Etiquetar contenido realista generado o muy editado con IA; TikTok también etiqueta automáticamente, y esa etiqueta no se puede quitar | No documentado en Zernio ⚠️; `is_aigc` según terceros | Posible eliminación del contenido (normas de la comunidad) | [H, P6; 3, P7] |

**Detección:** Meta usa metadatos C2PA e IPTC además de la declaración del creador, y puede equivocarse en ambos sentidos [3, P5]. Si Hubly genera imágenes con IA (D-IA), el archivo podría traer esos metadatos [O].

---

## 4. Meta: eliminación de datos [H, P8]

- **Mecanismo:** URL HTTPS en el panel de la app ("Data Deletion Request URL") o una URL con instrucciones.
- **Petición:** Meta envía un POST con `signed_request` (firmado con HMAC-SHA256 y el secreto de la app). Trae el `user_id` del usuario en la app.
- **Respuesta:** JSON con `url` (página de estado) y `confirmation_code`. Si se rechaza la eliminación, hay que justificarlo.
- **Plazo:** "promptly", sin fecha fija.
- **Sanción:** quitar el callback o deshabilitar la app.
- La política de privacidad debe explicar cómo se borran los datos.

**Relación con la LFPDPPP [O]:** coincide con el derecho de cancelación (ver fundamentos v2, sección 5). Un solo proceso de borrado puede servir para ambos.

---

## 5. Profeco: publicidad en redes [3, P9]

- **Guía de Publicidad para Influencers**, publicada en el DOF en agosto de 2023. Pide que la leyenda de publicidad sea clara, visible y no quede escondida entre hashtags o enlaces.
- No está claro qué tan obligatoria es. Profeco se apoya en la Ley Federal de Protección al Consumidor.
- Para productos de salud, Cofepris publicó en 2024 una guía propia.
- No encontré cambios en 2026 ⚠️.

**Implicación [O]:** las agencias publican contenido pagado de sus clientes. Hubly podría avisar o sugerir la leyenda cuando se marca "contenido pagado", pero la responsabilidad legal es de la agencia y del anunciante. Esto se tendría que decir en los términos de servicio.

---

## 6. Impacto en el diseño (para incluir antes de diseñar el composer) [O]

| Pantalla | Elementos obligatorios u obligatorios en la práctica |
|---|---|
| Composer, TikTok | Apodo de la cuenta, selector de privacidad vacío, tres interruptores apagados, sección de contenido comercial, vista previa, declaración, consentimiento |
| Composer, Instagram | Casilla "Contiene imágenes o video generados con IA"; colaboración pagada y patrocinadores; colaboradores |
| Composer, general | Casilla de IA por red, con explicación de cuándo aplica |
| Portal del cliente | Mostrar las etiquetas que llevará la publicación (IA, pagada) para que el cliente las apruebe |
| Estados | "Procesando" (TikTok), "Publicado", "Falló" con el motivo |
| Configuración legal | Política de privacidad con borrado de datos; términos que asignan la responsabilidad del contenido a la agencia |

---

## 7. Decisiones abiertas (sin elegir)

**D-PL1. Consentimiento de TikTok en publicaciones programadas y aprobadas por el cliente**

| Opción | Detalle |
|---|---|
| a | La agencia lo da al programar |
| b | El cliente lo da al aprobar |
| c | Publicar en TikTok solo de forma manual o inmediata |
| d | Dejar TikTok fuera de v1 hasta aclararlo con TikTok o Zernio |

**D-PL2. Etiqueta de IA por defecto:** casilla siempre visible y apagada / encendida automáticamente si el contenido se generó con IA dentro de Hubly / solo informativa.

**D-PL3. Apps propias de plataforma** (y con ellas el callback de borrado, la auditoría de TikTok y el App Review de Meta): no / después de N clientes / desde el inicio. Se relaciona con D-ZA2.

**D-PL4. Leyenda de publicidad:** sugerirla automáticamente al marcar "pagado" / solo un recordatorio / nada.

---

## 8. Limitaciones

- La regla de TikTok de diciembre de 2026 y la de Instagram vienen de un medio, no de Meta directamente ⚠️.
- No confirmé el campo de IA de TikTok ni en Zernio ni en la documentación oficial de TikTok.
- No encontré cómo trata TikTok el consentimiento en publicaciones programadas por terceros.
- No revisé las reglas de LinkedIn, YouTube ni X sobre etiquetas de IA.
- No es asesoría legal.

---

## 9. Fuentes

- **[P1]** TikTok for Developers — Content Sharing Guidelines (act. 30 nov 2026): https://developers.tiktok.com/doc/content-sharing-guidelines
- **[P2]** Zernio — TikTok: https://docs.zernio.com/platforms/tiktok.md · Publicaciones: https://docs.zernio.com/platforms/tiktok/posts.md
- **[P3]** Zernio — Instagram: https://docs.zernio.com/platforms/instagram.md · Campos: https://docs.zernio.com/platforms/instagram/fields.md
- **[P4]** Meta — Cómo identificar contenido de IA: https://www.meta.com/help/artificial-intelligence/1783222608822690/
- **[P5]** TechCrunch — Instagram y contenido de IA sin etiqueta (2 dic 2026) [3]: https://techcrunch.com/2026/12/02/instagram-cracks-down-on-undisclosed-realistic-ai-generated-content/ · Digital Trends [3]: https://www.digitaltrends.com/social-media/instagram-unlabeled-ai-posts-recommendations/
- **[P6]** TikTok — Contenido generado con IA: https://support.tiktok.com/en/using-tiktok/creating-videos/ai-generated-content
- **[P7]** Etiqueta de IA de TikTok y campo `is_aigc` [3]: https://adaptlypost.com/blog/tiktok-ai-generated-label
- **[P8]** Meta for Developers — Data Deletion Request Callback: https://developers.facebook.com/docs/development/create-an-app/app-dashboard/data-deletion-callback · Políticas: https://developers.facebook.com/devpolicy
- **[P9]** Profeco — Guía de publicidad para influencers, vía Expansión [3]: https://expansion.mx/mercadotecnia/2023/08/22/profeco-publica-dof-guia-de-publicidad-para-influencers · ECIJA [3]: https://www.ecija.com/actualidad-insights/influencers-mexican-consumer-protection-agency-establishes-advertising-guidelines/ · Cofepris (2024) [3]: https://expansion.mx/mercadotecnia/2024/09/05/nueva-guia-de-influencers-pero-ahora-de-la-cofepris
- **[P10]** Etiquetas de IA en anuncios de Meta [3]: https://www.affiversemedia.com/meta-ai-labels-facebook-instagram-ads/
