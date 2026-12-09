# Mercado y adquisición: cuántas agencias hay, cómo trabajan y cómo llegar a ellas

**Fecha:** 9 de diciembre de 2026 · **Idioma:** español · **Relacionado:** `2026-12-09-fundamentos-v2.md` (sección 7, validación) y `2026-12-09-competencia-ampliada.md`

Este reporte junta los datos públicos que ayudan a dimensionar el segmento D1 (agencias de 2 a 10 personas en México y LatAm) y a pensar la adquisición de los primeros clientes. **No decide** canal, precio ni mercado inicial.

**Marcas:** **[H]** fuente oficial o primaria · **[P]** investigación de un proveedor con interés comercial · **[3]** medio o fuente secundaria · **[O]** opinión o cálculo mío · **⚠️** en conflicto o sin confirmar · **🕰️** dato viejo.

---

## 1. Resumen ejecutivo

1. **El mercado de usuarios es enorme y móvil.** México tiene 100.2 millones de usuarios de internet (83.1% de la población de 6 años o más). 97.2% se conecta con un celular inteligente y 35.9% con una computadora. Las redes sociales son el segundo uso más común (90.4%), después de comunicarse (93%) [H, M1].

2. **El número de agencias formales es pequeño y no es fácil de medir.** El DENUE 2026 registra **6,204 establecimientos** en la clase SCIAN 5418 (publicidad y actividades relacionadas). En 2025 eran 6,075 y en el Censo Económico 2019, 7,699 [H, M2–M4]. Ojo con esto:
   - La clase incluye agencias de medios, publicidad exterior y otras que no manejan redes.
   - **Deja fuera** a freelancers y agencias informales, que pueden ser la mayoría del segmento D1 ⚠️ [O].
   - No encontré cifras comparables para otros países de LatAm.

3. **La inversión en redes sociales en México se concentra en Meta.** Según IAB México, Facebook (34%) e Instagram (22%) suman 56% de la inversión en publicidad en redes; TikTok tiene 15% y podría llegar a 18% [3, M6] ⚠️ (citado por un medio, no leí el estudio original). El estudio *Valor Total Media* (6.ª edición) dice que 58% de la inversión publicitaria total ya es digital [3, M5].

4. **La agencia típica es pequeña y maneja pocas marcas.** Datos de Vista Social: mediana de 9 perfiles, 3 marcas, 2 personas; 44% de las agencias maneja 5 marcas o más [P, M8]. Agorapulse (2021): ~20% de las agencias son de una persona y ~50% tienen 10 o menos 🕰️ [P, M9]. **Son datos globales, no de México.**

5. **Lo que más duele es demostrar valor, no publicar.** El ROI es el problema n.º 1 (45%) para las agencias en la encuesta de Agorapulse 🕰️ [P, M9]. Solo 37% de los marketers dice que es fácil ligar redes con resultados de negocio [P, M10].

6. **Los pagos en LatAm tienen fricción propia.**
   - Métodos locales: Pix en Brasil, PSE y Nequi en Colombia, OXXO y SPEI en México.
   - Rechazos de tarjeta y churn involuntario.
   - Las fuentes son proveedores de pagos (EBANX, dLocal), con interés comercial [P, M11, M12].
   - Según EBANX, el SaaS en LatAm creció 22.5% en 2024 [P, M11].

7. **Los programas de afiliados ya son estándar en el sector.** Metricool paga 25% (tope de $100 USD por usuario) o 50% (tope de $300 USD), según el nivel del afiliado [H, M13]. Las condiciones para subir de nivel no coinciden entre páginas de Metricool ⚠️.

---

## 2. Tamaño del mercado

### 2.1 Usuarios y dispositivos (ENDUTIH 2024) [H, M1]

| Indicador | Valor |
|---|---|
| Usuarios de internet | 100.2 millones (83.1%) |
| Se conectan con celular inteligente | 97.2% |
| Se conectan con computadora | 35.9% |
| Usan internet para comunicarse | 93% |
| Usan internet para redes sociales | 90.4% |

**Implicación [O]:** el cliente de la agencia (dueño de un negocio) probablemente revisa y aprueba desde el celular. El portal de aprobación tiene que funcionar bien en pantallas chicas (ver `2026-12-09-ux-y-sistema-de-diseno.md`).

### 2.2 Agencias en México (INEGI) [H, M2–M4]

| Fuente | Unidades SCIAN 5418 | Notas |
|---|---|---|
| Censo Económico 2019 | 7,699 | Definición del censo; no es comparable 1:1 con el DENUE |
| DENUE 2025 | 6,075 | — |
| DENUE 2026 | **6,204** | CDMX 919, Estado de México 628, Puebla 432 |

**Por qué este número no es el mercado [O]:**
- SCIAN 5418 incluye agencias de medios, publicidad exterior, correo directo, distribución de material publicitario y otras.
- El DENUE registra establecimientos con domicilio. Freelancers y agencias que trabajan desde casa sin registro quedan fuera.
- Una agencia con varias sucursales cuenta como varias unidades.

**Estimación del mercado [O]** (supuestos explícitos, para validar en entrevistas):

| Escenario | Agencias que manejan redes (2–10 personas) | MRR con 3% de penetración a $1,000 MXN al mes |
|---|---|---|
| Conservador: 30% de SCIAN 5418 | ~1,900 | ~$57,000 MXN |
| Medio: 50% + igual número de informales | ~6,200 | ~$186,000 MXN |
| Amplio: incluye freelancers con 3+ marcas | 15,000+ ⚠️ (sin fuente) | ~$450,000 MXN |

El escenario amplio no tiene una fuente que lo respalde; se incluye solo para mostrar qué tanto cambia el tamaño según la definición.

### 2.3 Inversión publicitaria [3, M5, M6, M7]

| Dato | Valor | Fuente | Nota |
|---|---|---|---|
| Inversión digital sobre el total | 58% | Valor Total Media, 6.ª ed. (IAB México y otros), vía medio [3, M5] | — |
| Facebook en inversión en redes | 34% | IAB México, vía medio [3, M6] | ⚠️ no leí el original |
| Instagram | 22% | Igual | — |
| TikTok | 15% → 18% proyectado | Igual | — |
| Inversión digital 2025 | ~$191,315 millones MXN | El Congresista [3, M7] | ⚠️ una sola fuente secundaria |

---

## 3. Cómo trabajan las agencias (datos de proveedores)

| Dato | Valor | Fuente |
|---|---|---|
| Perfiles por agencia (mediana) | 9 en 4 redes | Vista Social [P, M8] |
| Marcas por agencia (mediana) | 3 | Igual |
| Personas por agencia (mediana) | 2 | Igual |
| Agencias con 5+ marcas | 44% | Igual |
| Anticipación con que se crea una publicación | 3.9 días | Igual |
| Usan aprobaciones | 11% | Igual |
| Mediana hasta la aprobación final | 42 horas | Igual |
| Agencias de una persona | ~20% | Agorapulse 2021 🕰️ [P, M9] |
| Agencias con 10 o menos personas | ~50% | Igual |
| Cobran $1,000–3,000 USD al mes por cliente | >40% | Igual (mercado sobre todo de EE. UU.) |
| Problema n.º 1 | ROI (45%) | Igual |
| Reportan mensualmente | ~70% | Igual |
| Fácil ligar redes a resultados | 37% | HubSpot 2026 [P, M10] |

**Dónde no coinciden:** Planable dice que las aprobaciones son un cuello de botella principal; Ignite Social Media 2025 dice que "conseguir aprobaciones" bajó mucho como problema (ver `2026-12-09-competencia-ampliada.md`, sección 4).

**Lo que falta:** cuánto cobra una agencia mexicana por marca, cuántas herramientas paga y por dónde aprueba hoy su cliente. Ninguna fuente pública lo dice. Las entrevistas (fundamentos v2, sección 7) son la forma de saberlo.

---

## 4. Pagos en LatAm [P, M11, M12]

| País | Métodos locales relevantes | Nota |
|---|---|---|
| México | Tarjeta, OXXO, SPEI | Facturación con CFDI (fundamentos v2, sección 5) |
| Brasil | Pix, boleto | Pix domina pagos instantáneos |
| Colombia | PSE, Nequi | — |
| Otros | Varía | — |

**Lo que dicen los proveedores de pagos (con interés comercial):**
- Las tasas de aprobación de tarjetas internacionales son más bajas que las locales.
- El churn involuntario (tarjetas rechazadas o vencidas) es un problema fuerte en SaaS por suscripción.
- Los pagos a meses y los métodos locales suben la conversión.

**Implicación [O]:** si v1 es solo México (D-MA1), Stripe o Mercado Pago con tarjeta + OXXO/SPEI pueden ser suficientes. Expandirse a Brasil o Colombia cambia el proveedor de pagos y la facturación.

---

## 5. Canales de adquisición posibles (sin elegir)

| Canal | Cómo funciona | Pros | Contras | Evidencia |
|---|---|---|---|---|
| **Venta directa del fundador** | Contactar agencias en LinkedIn, Instagram o eventos | Aprendizaje máximo; encaja con D7 (fundador solo) | No escala; consume tiempo | [C] práctica común en etapa temprana |
| **Comunidades de agencias y freelancers** | Grupos de Facebook, WhatsApp, Discord, comunidades de marketing en México | Acceso directo al segmento | Reglas contra autopromoción | [O] |
| **Contenido en español** | Plantillas, guías de precios para agencias, calculadoras | Se acumula con el tiempo | Lento; mucha competencia | [O] |
| **Afiliados y referidos** | Comisión recurrente a quien trae agencias | Pago por resultado | Necesita producto probado primero | Metricool [H, M13] |
| **Alianzas** | Escuelas de marketing, cursos, contadores de agencias | Confianza prestada | Ciclos largos | [O] |
| **Directorios y marketplaces** | Listados en directorios de herramientas | Barato | Poco volumen en español [O] | — |
| **Anuncios pagados** | Meta y Google | Rápido de probar | Caro para un ticket bajo; requiere embudo | [O] |
| **Producto que se comparte solo** | El enlace de aprobación lleva la marca "Hecho con Hubly" | Cada cliente de la agencia ve el producto | Puede molestar a la agencia; choca con la marca blanca | [O] |

**Números de referencia [O]:**
- A $1,000 MXN al mes por agencia, 100 agencias son ~$100,000 MXN de MRR.
- Si una de cada 10 entrevistas termina en un cliente pagando, se necesitan ~1,000 conversaciones para llegar a 100 clientes, si nada mejora con el tiempo. La venta directa sola no alcanza para esa meta; sirve para validar.

---

## 6. Decisiones abiertas (sin elegir)

**D-MA1. Mercado inicial**

| Opción | Pros | Contras |
|---|---|---|
| a. Solo México | Un idioma, una moneda, CFDI, una ley de datos | Mercado más chico |
| b. México + Colombia y Perú | Mismo idioma; más mercado | Pagos y facturación distintos |
| c. Toda LatAm hispanohablante | Máximo mercado | Complejidad fiscal y de pagos desde el día uno |

**D-MA2. Canal principal de los primeros 10 clientes:** venta directa / comunidades / contenido / alianzas.

**D-MA3. Marca visible en el enlace de aprobación:** sí ("Hecho con Hubly") / no / solo en el plan más barato.

**D-MA4. Programa de afiliados:** desde el lanzamiento / después de 50 clientes / nunca.

---

## 7. Limitaciones

- No hay datos públicos sobre agencias de redes en México con el detalle que necesita el segmento D1.
- Los datos de comportamiento son de proveedores (Vista Social, Agorapulse, HubSpot) con interés comercial y con usuarios mayormente fuera de México.
- Las cifras de IAB México son de medios que citan los estudios; no leí los documentos originales.
- Las estimaciones de tamaño de mercado son mías y están marcadas como tales.

---

## 8. Fuentes

- **[M1]** INEGI — ENDUTIH 2024, comunicado: https://www.inegi.org.mx/contenidos/saladeprensa/boletines/2025/endutih/ENDUTIH_24_RR.pdf · Presentación: https://www.inegi.org.mx/contenidos/programas/endutih/2025/doc/presentacion_endutih2025.pdf
- **[M2]** INEGI — DENUE 2026, comunicado: https://inegi.org.mx/contenidos/saladeprensa/boletines/2026/denue/DENUE2026_11.pdf
- **[M3]** INEGI — DENUE 2025: https://www.inegi.org.mx/contenidos/saladeprensa/boletines/2025/denue/denue2025_05.pdf · Qué es el DENUE: https://www.inegi.org.mx/contenidos/app/denue/doc/que_es_el_denue.pdf
- **[M4]** INEGI — SAIC, Censos Económicos: https://www.inegi.org.mx/app/saic/ · Resultados definitivos CE 2024: https://www.inegi.org.mx/contenidos/saladeprensa/boletines/2025/ce/CE2024_def.pdf
- **[M5]** Marketing4eCommerce — Estudio Valor Total Media [3]: https://marketing4ecommerce.mx/inversion-publicitaria-mexico-estudio-valor-total-media/
- **[M6]** Marketing4eCommerce — Inversión publicitaria en redes en México [3]: https://marketing4ecommerce.mx/inversion-publicitaria-redes-en-mexico/
- **[M7]** El Congresista — Publicidad digital e influencers en México [3]: https://elcongresista.mx/publicidad-digital-influencers-mexico
- **[M8]** Vista Social — How Agencies Run Social Media [P]: https://vistasocial.com/research/how-agencies-run-social-media/
- **[M9]** Agorapulse — State of Social Media Agencies Report (2021) [P] 🕰️: https://www.agorapulse.com/blog/agencies/state-of-social-media-agencies-report/
- **[M10]** HubSpot — Social Media Marketing Report 2026 [P]: https://blog.hubspot.com/marketing/hubspot-blog-social-media-marketing-report
- **[M11]** EBANX — SaaS en LatAm [P]: https://business.ebanx.com/en/press-room/press-releases/latin-americas-saas-sector-is-accelerating-toward-doubling-by-2027-reveals-ebanx · https://business.ebanx.com/en/resources/recurring-payments-for-saas
- **[M12]** dLocal — SaaS [P]: https://www.dlocal.com/our-industries/saas-industry/
- **[M13]** Metricool — Programa de afiliados: https://metricool.com/affiliate-program/ · https://metricool.com/affiliate-course-module-5
