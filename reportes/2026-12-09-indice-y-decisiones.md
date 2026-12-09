# Índice de la investigación y mapa de decisiones abiertas

**Fecha:** 9 de diciembre de 2026 · **Idioma:** español

Este documento ordena los 11 reportes del 9 de diciembre de 2026:
- qué cubre cada uno;
- todas las decisiones abiertas en un solo lugar, con sus dependencias;
- lo que la investigación de escritorio ya no puede responder.

**No toma ni recomienda decisiones.** Las únicas cerradas son las que tomó el fundador: **D1** (agencias de 2 a 10 personas en México y LatAm) y **D7** (fundador solo).

---

## 1. Reportes

| Reporte | Pregunta que responde | Hallazgo más relevante |
|---|---|---|
| `2026-12-09-fundamentos-v2.md` | ¿Es viable el negocio y qué hay que decidir? | Costo por marca, stacks, legal y fiscal en México, guion de entrevistas, D2–D25 |
| `2026-12-09-ingenieria-era-ia.md` | ¿Cómo construir con agentes de IA sin repetir NewHubly? | 15 principios, costo de la IA por agencia, D-IA1–D-IA9 |
| `2026-12-09-competencia-ampliada.md` | ¿Qué hacen las otras 14 herramientas? | Aprobar sin cuenta es raro (Henry, Metricool); 11% de las agencias usa aprobaciones y tarda 42 h |
| `2026-12-09-redes-y-canales.md` | ¿Qué permite cada red y cómo avisar al cliente? | Requisitos de cuenta por red; Google Business sin métricas por publicación; WhatsApp ~$8 MXN al mes por agencia |
| `2026-12-09-mercado-y-adquisicion.md` | ¿Qué tan grande es el mercado y cómo llegar? | 6,204 establecimientos en SCIAN 5418 (sin contar informales); 97.2% se conecta con el celular |
| `2026-12-09-ux-y-sistema-de-diseno.md` | ¿Cómo diseñar una vez y bien? | WCAG 2.2 (arrastrar y soltar, 24 px); opciones de componentes; reglas contra rediseños |
| `2026-12-09-alternativas-a-zernio.md` | ¿Qué pasa si Zernio falla o encarece? | Los proveedores que cobran por publicación costarían mucho menos a escala; cambiar obliga a reconectar cuentas |
| `2026-12-09-requisitos-de-plataformas.md` | ¿Qué obligan TikTok, Meta y la ley en el producto? | Reglas de UX de TikTok para el composer; etiquetas de IA y de contenido pagado; borrado de datos |
| `2026-12-09-precios-y-metricas-saas.md` | ¿Cómo cobrar y qué medir? | Prueba con o sin tarjeta; descuento anual de 10–34% en la competencia; churn de pymes de 3–7% al mes; LFPC y el IVA |
| `2026-12-09-ia-en-redes.md` | ¿Hace falta IA y cuál? | 88% de quienes trabajan en agencias usa IA a diario; los copies ya son commodity; el resumen del reporte es una hipótesis |
| `2026-12-09-indice-y-decisiones.md` | Este documento | — |

---

## 2. Decisiones abiertas

**Leyenda:** "Bloquea" = otras decisiones que conviene tomar después de esta. "Fuente principal" = la entrevista o la prueba que más la informa. **Nada de esto es una recomendación de orden.** Muestra dependencias lógicas.

### 2.1 Negocio y producto

| ID | Decisión | Reporte | Depende de | Bloquea | Fuente principal |
|---|---|---|---|---|---|
| D2 | Posicionamiento frente a Henry | fundamentos, competencia | Entrevistas | D3, D10, D-IA10 | Entrevistas |
| D3 | Unidad de precio | fundamentos, precios | D2, D-ZA1 | D-PR1, D-PR2 | Entrevistas + cálculo de margen |
| D4 | Moneda y cobro | fundamentos | D-MA1 | D22 | — |
| D5 | Salida al mercado | fundamentos | D2 | D-MA2 | Entrevistas |
| D6 | Figura legal | fundamentos | — | D22 | Contador |
| D8 | Nombre y marca | fundamentos | — | — | IMPI, dominio |
| D9 | Cliente final: ¿usuario o link? | fundamentos, competencia | Entrevistas | D16, D-PL1 | Entrevistas |
| D10 | Alcance de v1 | fundamentos | D2, D9 | D-RC1, D-IA10, D-ZA1 | Entrevistas |
| D-MA1 | Mercado inicial | mercado | — | D4, D20, D22 | — |
| D-MA2 | Canal de los primeros 10 clientes | mercado | D5 | — | — |
| D-MA3 | Marca visible en el enlace de aprobación | mercado | D2 | — | Entrevistas |
| D-MA4 | Programa de afiliados | mercado | — | — | — |
| D-PR1 | Tipo de prueba | precios | D3, D-ZA1 (costo por cuenta) | — | — |
| D-PR2 | Descuento anual | precios | D3 | — | — |
| D-PR3 | Precio con o sin IVA | precios | D6 | — | Contador o abogado |
| D-PR4 | Definición de activación | precios | D10 | — | Entrevistas |
| D-PR5 | Herramienta de métricas | precios | D22 | — | — |

### 2.2 Plataformas y proveedores

| ID | Decisión | Reporte | Depende de | Bloquea | Fuente principal |
|---|---|---|---|---|---|
| D18 | Workspaces de Zernio | fundamentos | D-ZA1 | — | Cálculo |
| D-ZA1 | Proveedor de publicación | alternativas | D10 | D18, D-PR1, D-PL3 | Prueba técnica (D-ZA3) |
| D-ZA2 | Estrategia frente al riesgo de proveedor | alternativas | D-ZA1 | D-PL3 | — |
| D-ZA3 | Prueba técnica antes de decidir | alternativas | — | D-ZA1 | — |
| D-RC1 | Redes en v1 | redes | D10 | D-PL1 | Entrevistas |
| D-RC2 | Canal de aviso al cliente | redes | D9 | D-RC3 | Entrevistas |
| D-RC3 | Proveedor de WhatsApp | redes | D-RC2 | — | — |
| D-RC4 | Reporte por red o unificado | redes | D10 | — | — |
| D-PL1 | Consentimiento de TikTok en publicaciones programadas | requisitos | D9, D-RC1 | — | TikTok o Zernio |
| D-PL2 | Etiqueta de IA por defecto | requisitos | D-IA10 | — | — |
| D-PL3 | Apps propias de plataforma | requisitos | D-ZA2 | — | — |
| D-PL4 | Leyenda de publicidad | requisitos | — | — | — |

### 2.3 Técnica y forma de trabajo

| ID | Decisión | Reporte | Depende de | Bloquea |
|---|---|---|---|---|
| D11 | Método de trabajo | fundamentos | — | D-IA1–D-IA4 |
| D12 | Estilo de arquitectura | fundamentos | — | D13–D17 |
| D13 | Base de datos | fundamentos | D12 | D14 |
| D14 | Modelo de tenancy | fundamentos | D13 | — |
| D15 | Hosting y plataforma | fundamentos | D12 | D17 |
| D16 | Autenticación | fundamentos | D9 | — |
| D17 | Colas y trabajos durables | fundamentos | D15 | — |
| D19 / D-UX1 | Sistema de diseño y base de componentes (**misma decisión en dos reportes**) | fundamentos, UX | — | D-UX4 |
| D-UX2 | Primero celular o primero escritorio | UX | D9 | — |
| D-UX3 | Nivel de accesibilidad | UX | — | — |
| D-UX4 | Quién diseña | UX | D19 | — |
| D20 | Idioma e i18n | fundamentos | D-MA1 | — |
| D21 | Pruebas y CI | fundamentos | D11 | — |
| D22 | Proveedor de cobro y CFDI | fundamentos | D4, D6, D-MA1 | D-PR5 |
| D23 | Nivel de seguridad | fundamentos | — | D24 |
| D24 | Momento de SOC 2 | fundamentos | D23 | — |
| D25 | SLO inicial | fundamentos | D-ZA1 | — |
| D-IA1 | Agente principal | ingeniería | D11 | — |
| D-IA2 | Nivel de especificación | ingeniería | D11 | — |
| D-IA3 | Archivos de contexto entre agentes | ingeniería | D-IA1 | — |
| D-IA4 | Revisión de PRs | ingeniería | D11 | — |
| D-IA5 | Límite de uso de IA por agencia | ingeniería | D-IA10 | — |
| D-IA6 | Modelo para textos de marca | ingeniería | D-IA10 | — |
| D-IA7 | Pstack u otro paquete de skills | ingeniería | D-IA1 | — |
| D-IA8 | Agentes en segundo plano | ingeniería | D-IA1 | — |
| D-IA9 | Observabilidad y flags | ingeniería | D15 | — |
| D-IA10 | IA en v1 | IA en redes | D2, D10 | D-IA5, D-IA6, D-PL2 |
| D-IA11 | Preguntas de IA en las entrevistas | IA en redes | — | — |

**Total:** 57 decisiones abiertas, con D19 y D-UX1 contadas como una sola.

**Superposiciones detectadas:**
- D19 = D-UX1.
- D3 se apoya en D-PR1 y D-PR2.
- D10 incluye D-RC1 y D-IA10.
- D18 pierde sentido si D-ZA1 elige otro proveedor.

---

## 3. Lo que solo las entrevistas pueden responder

Varias decisiones dependen de lo mismo: hablar con agencias reales (guion en fundamentos v2, sección 7). Estas son las preguntas que la investigación de escritorio no pudo cerrar, juntas en un solo lugar:

| Pregunta | Decisiones que informa | Por qué no hay dato público |
|---|---|---|
| ¿Por dónde aprueba hoy su cliente (WhatsApp, correo, llamada)? | D9, D-RC2, D-UX2 | Las encuestas no incluyen WhatsApp |
| ¿Cuánto tarda una aprobación y cuánto les cuesta esa espera? | D2, D-PR4 | La mediana de 42 h es global y solo de quienes usan herramientas |
| ¿Cuánto cobran a sus clientes por marca? | D3 | Solo hay datos de 2021 en EE. UU. |
| ¿Qué herramientas pagan hoy y cuánto? | D2, D3, D-PR1 | Sin datos de México |
| ¿Cómo arman el reporte mensual y cuánto tiempo les toma? | D10, D-IA10, D-RC4 | Sin datos de México |
| ¿Qué redes manejan de verdad? | D-RC1 | Solo hay datos de inversión publicitaria, no de agencias |
| ¿Necesitan CFDI? ¿Prefieren el precio con o sin IVA? | D4, D22, D-PR3 | Depende del régimen de cada agencia |
| ¿Qué IA usan y para qué? | D-IA10 | Las encuestas globales son de proveedores |
| ¿Por qué cambiarían o dejarían una herramienta? | D2, churn | Sin datos de México |

---

## 4. Pendientes de verificación (investigación de escritorio)

| Pendiente | Reporte | Cómo cerrarlo |
|---|---|---|
| Tabla oficial de tarifas de WhatsApp en MXN | redes | Abrir la tabla de Meta |
| Estudios originales de IAB México | mercado | Pedir o descargar los PDF |
| Precios de Vista Social y Sendible | competencia | Revisar con otra sesión o en vivo |
| Analíticas de bundle.social y Post for Me | alternativas | Documentación de la API o prueba técnica |
| Exportación de tokens OAuth entre proveedores | alternativas | Preguntar al soporte de cada proveedor |
| Campo de IA de TikTok en Zernio | requisitos | Preguntar a Zernio |
| Consentimiento de TikTok en publicaciones programadas | requisitos | TikTok for Developers o Zernio |
| Aplicación de la LFPC a ventas B2B | precios | Abogado |
| Funciones de IA de Henry y Metricool | IA en redes | Prueba de los productos (solo uso normal, sin ingeniería inversa) |

---

## 5. Convenciones de todos los reportes

- **[H]** hecho en fuente oficial o primaria · **[C]** consenso de la industria · **[O]** opinión o cálculo · **[P]** proveedor con interés comercial · **[3]** terceros o medios · **⚠️** discrepancia o sin confirmar · **🕰️** dato viejo.
- Las decisiones se presentan como opciones con pros, contras, criterios y reversibilidad, **sin elegir**.
- Solo fuentes públicas; no se usó material de ingeniería inversa.
