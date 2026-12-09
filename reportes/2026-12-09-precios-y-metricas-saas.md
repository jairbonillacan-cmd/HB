# Precios y métricas SaaS: prueba gratis, descuento anual, churn y cómo mostrar el precio

**Fecha:** 9 de diciembre de 2026 · **Idioma:** español · **Relacionado:** `2026-12-09-fundamentos-v2.md` (unit economics, D3 unidad de precio, D4 moneda) y `2026-12-09-competencia-ampliada.md`

Fundamentos v2 calculó el costo por marca. Este reporte completa el lado del ingreso:
- qué tipo de prueba convierte mejor;
- cuánto descuento anual se acostumbra;
- qué churn esperar en SaaS para pymes;
- cómo afecta la ley mexicana la forma de mostrar el precio;
- qué métricas medir desde el día uno.

**No fija** precio ni modelo.

**Marcas:** **[H]** fuente oficial o primaria · **[P]** proveedor o blog con interés comercial · **[O]** opinión o cálculo mío · **⚠️** en conflicto o sin confirmar.

---

## 1. Resumen ejecutivo

1. **La prueba con tarjeta convierte más, pero trae menos gente** [P, S1, S2].
   - Prueba con tarjeta (opt-out): ~49–60% pasa a pagar.
   - Prueba sin tarjeta (opt-in): ~18–25%.
   - Freemium: ~3–5% de usuarios activos.

   Las cifras varían mucho entre fuentes ⚠️. Para productos de pymes con crecimiento guiado por el producto, varias fuentes recomiendan la prueba sin tarjeta [P, S2].

2. **El churn de SaaS para pymes con ticket bajo es alto:** ~3–7% de clientes al mes. Para tickets de $480–2,400 USD al año, la mediana es de 6.2% mensual [P, S3] ⚠️.
   - Con 3% al mes, un cliente dura ~33 meses; con 7%, ~14 meses.
   - Con un margen de 80% sobre $1,000 MXN al mes, el valor de vida queda entre ~$11,400 y ~$26,700 MXN por agencia [O, cálculo].

3. **El descuento anual más común es "dos meses gratis" (16.7%)** según Recurly [P, S4]. La competencia de Hubly descuenta entre 10% y 34% (sección 3).
   - Según ChartMogul, 76% de los SaaS con ARPA de $1,000 USD o más ofrecen planes mensuales y anuales [P, S5].
   - Que los planes anuales retienen mucho más sale de blogs de proveedores con cifras que no coinciden ⚠️ [P, S6].

4. **En México, la ley de protección al consumidor exige mostrar el precio total con impuestos y en pesos** (artículos 7 Bis y 34 de la LFPC). Profeco lo aplicó contra la PlayStation Store [H, S7; 3, S8].
   - **No está claro si aplica a una venta B2B** a agencias que compran para su negocio ⚠️ [O]. La LFPC protege sobre todo a quien compra como destinatario final.
   - Henry muestra precios "+ IVA" (fundamentos v2).
   - Hay una iniciativa en el Congreso para exigir el precio total desde el primer contacto en compras digitales. No encontré si ya se aprobó [3, S9].

5. **Las métricas de SaaS para pymes se mueven mucho con la segmentación** (ticket, mensual contra anual) [P, S3]. Las comparaciones contra "el promedio de la industria" engañan. Lo útil es medir lo propio desde el día uno [O].

---

## 2. Tipo de prueba

| Modelo | Conversión a pago | Volumen de registros | Fuente | Notas |
|---|---|---|---|---|
| Prueba con tarjeta (opt-out) | 48.8% (First Page Sage); ~50–60% (otras) | Bajo | [P, S1, S2] | La tarjeta filtra a los curiosos |
| Prueba sin tarjeta (opt-in) | 18.2% (First Page Sage); ~25% (otras) | Alto | [P, S1, S2] | Recomendada para pymes y crecimiento guiado por el producto |
| B2B guiado por el producto (OpenView 2026, vía Arcade) | Mediana 19%; cuartil superior 25% | — | [P, S2] | Cita de segunda mano |
| B2B con ventas | Mediana 12% | — | [P, S2] | — |
| Freemium | 4.7% de usuarios activos; uno de cada cuatro productos convierte menos de 2.5% | Muy alto | [P, S1] | Requiere costo marginal casi nulo |

**Particularidad de Hubly [O]:** cada cuenta conectada cuesta dinero en Zernio (fundamentos v2). Un freemium con redes conectadas tiene costo real. Con proveedores que cobran por publicación (ver `2026-12-09-alternativas-a-zernio.md`), ese costo bajaría.

**Competencia:** Later ofrece prueba de 14 días sin plan gratis; Buffer y Metricool tienen plan gratis; Upload-Post y bundle.social tienen plan gratis en la API (ver competencia ampliada y alternativas).

---

## 3. Descuento anual en la competencia [H, ver competencia ampliada; O, cálculo]

Fórmula de Recurly: (12 × precio mensual − precio anual) ÷ (12 × precio mensual) [P, S4].

| Herramienta | Mensual | Anual (por mes) | Descuento |
|---|---|---|---|
| bundle.social Pro | $100 | $90 | 10% |
| SocialPilot Business | $32 | $28 | 12.5% |
| Agorapulse Standard | $99 | $79 | 20.2% |
| Loomly Starter | $65 | $49 | 24.6% |
| Kontentino Starter | $83 | $59 | 28.9% |
| Upload-Post Basic | $24 | $16 | 33.3% |
| Hootsuite Standard | $149 | $99 | 33.6% |
| "Dos meses gratis" (el más común según Recurly) | — | — | 16.7% |

**Lectura [O]:** en México el pago anual por adelantado puede ser una barrera para agencias pequeñas. Los pagos a meses sin intereses con tarjeta de crédito son una alternativa que ofrecen Stripe y Mercado Pago (ver fundamentos v2, sección 5.3) ⚠️ (no verifiqué condiciones).

---

## 4. Churn y retención (pymes)

| Métrica | Valor | Fuente | Notas |
|---|---|---|---|
| Churn mensual de clientes, pymes (ticket < $10K USD al año) | 3–7% | Varias [P, S3] | Rango amplio |
| Churn mensual, ticket $480–2,400 USD al año | Mediana 6.2% | Visionary Marketing, estudio de cohortes 2026 [P, S3] | Banda más cercana a Hubly |
| Churn anual de clientes, pymes | 10–14% o 31% o 30–50% ⚠️ | Varias [P, S3] | Las cifras chocan; depende de si el cobro es mensual o anual |
| Retención neta de ingresos (NRR), pymes | ~97% o 100–106% ⚠️ | Varias [P, S3] | — |
| Retención en plan anual contra mensual | 92% contra 68% (Baremetrics) | [P, S6] | Sin metodología pública |

**Valor de vida [O, cálculo]:**

| Churn mensual | Vida media | Valor de vida con $1,000 MXN al mes y 80% de margen |
|---|---|---|
| 3% | ~33 meses | ~$26,700 MXN |
| 5% | 20 meses | ~$16,000 MXN |
| 7% | ~14 meses | ~$11,400 MXN |

**Por qué se van las agencias [O, hipótesis para las entrevistas]:**
- pierden clientes (la agencia se encoge);
- cierran la agencia;
- el precio sube cuando agregan marcas;
- encuentran una herramienta "suficiente" más barata;
- los clientes no usan el portal.

Una parte del churn de Hubly dependerá del churn de las agencias con *sus* clientes, algo que Hubly no controla.

---

## 5. Cómo mostrar el precio en México

| Tema | Lo que dice la fuente | Estado |
|---|---|---|
| Precio total visible | LFPC art. 7 Bis: informar de forma visible el monto total | Vigente [H, S7] |
| Moneda nacional | LFPC art. 34: precios en moneda nacional | Vigente [H, S7] |
| Impuestos incluidos | Profeco exige incluir impuestos, comisiones e intereses (caso PlayStation Store) | Criterio aplicado a consumidores [3, S8] |
| Precio total desde el inicio en compras digitales | Iniciativa en la Cámara de Diputados (2025) | Sin aprobar hasta donde encontré ⚠️ [3, S9] |
| Venta a empresas | La LFPC protege sobre todo a quien compra como destinatario final | Aplicación a SaaS B2B incierta ⚠️ [O] |

**Opciones de presentación [O]:**
- precio con IVA incluido (cumple aunque la venta sea a consumidores);
- precio "+ IVA", como Henry y la práctica común B2B;
- ambos visibles.

Muchas agencias pequeñas son personas físicas o RESICO que deducen IVA, pero algunos freelancers no ⚠️.

---

## 6. Métricas para medir desde el día uno [C, O]

| Métrica | Definición sugerida para Hubly | Por qué |
|---|---|---|
| Activación | Agencia que conecta 1 marca, programa 1 publicación y recibe 1 aprobación de su cliente | Es el "momento de valor"; se definiría con las entrevistas |
| Tiempo hasta el valor | Horas desde el registro hasta la activación | Indica fricción en el onboarding (reglas de cuenta de cada red) |
| Conversión de prueba a pago | % de pruebas que pagan | Comparar contra la sección 2 |
| MRR y ARPA | Ingreso mensual recurrente; ingreso promedio por agencia | Base del modelo |
| Churn de clientes y de ingreso | Mensual | Comparar contra la sección 4 |
| Expansión | Agencias que agregan marcas | Con precio por marca, es la palanca de NRR |
| Tiempo de aprobación | Horas desde "enviado al cliente" hasta "aprobado" | Métrica de producto (mediana de la industria: 42 h) |
| Costo de proveedor por agencia | Zernio (u otro) + IA + correo + WhatsApp | Margen real |

---

## 7. Decisiones abiertas (sin elegir)

- **D-PR1. Tipo de prueba:** sin tarjeta / con tarjeta / freemium limitado (1 marca, sin conectar más de N cuentas) / sin prueba y con garantía de devolución. Reversibilidad: alta.
- **D-PR2. Descuento anual:** ninguno / ~17% (dos meses gratis) / 20–30% / pagos a meses en vez de descuento. Reversibilidad: alta para clientes nuevos.
- **D-PR3. Precio mostrado:** con IVA / + IVA / ambos. Criterio: consulta con contador o abogado (ver fundamentos v2, sección 5).
- **D-PR4. Definición de activación:** la de la sección 6 u otra que salga de las entrevistas.
- **D-PR5. Herramienta de métricas:** la del proveedor de cobro (Stripe y Mercado Pago tienen paneles) / una herramienta dedicada / hoja de cálculo al inicio.

---

## 8. Limitaciones

- Casi todos los benchmarks de conversión y churn son blogs de proveedores que citan los mismos estudios (ChartMogul, OpenView, Recurly) con cifras distintas. No abrí los reportes originales completos.
- Ningún benchmark es de SaaS mexicano o latinoamericano.
- No es asesoría legal ni fiscal; el punto de la LFPC requiere confirmación profesional.

---

## 9. Fuentes

- **[S1]** Userpilot — Free trial conversion rate [P]: https://userpilot.com/blog/free-trial-conversion-rate/ · Freemium: https://userpilot.com/blog/freemium-saas/ · Visionary Marketing — Trial conversion statistics 2026 [P]: https://visionary-marketing.co.uk/blog/saas-free-trial-conversion-statistics-2026
- **[S2]** Arcade — Free Trial Conversion Playbook 2026 [P]: https://www.arcade.software/post/free-trial-conversion-playbook-2026 · Powered by Search [P]: https://www.poweredbysearch.com/learn/b2b-saas-trial-conversion-rate-benchmarks/ · ChartMogul — Conversion Report: https://chartmogul.com/reports/saas-conversion-report/
- **[S3]** Visionary Marketing — SaaS churn benchmarks 2026 [P]: https://visionary-marketing.co.uk/blog/saas-churn-benchmarks-2026 · Prospeo [P]: https://prospeo.io/s/saas-churn-rate-benchmark · CRV: https://crv.com/content/saas-churn-rate
- **[S4]** Recurly — SaaS benchmarks for subscription plans [P]: https://recurly.com/research/saas-benchmarks-for-subscription-plans
- **[S5]** ChartMogul — SaaS Billing Report [P]: https://chartmogul.com/reports/saas-billing-report/
- **[S6]** Baremetrics — Annual vs monthly pricing [P]: https://baremetrics.com/blog/annual-vs-monthly-pricing-better-retention
- **[S7]** Ley Federal de Protección al Consumidor (texto vigente, Cámara de Diputados): https://www.diputados.gob.mx/LeyesBiblio/ref/lfpc.htm
- **[S8]** Vanguardia — Profeco exige a Sony mostrar precios en pesos con impuestos [3]: https://vanguardia.com.mx/tech/game-over-profeco-exige-a-sony-mostrar-precios-de-la-playstation-store-en-pesos-mexicanos-incluyendo-impuestos-BG17004401
- **[S9]** Xataka México — Iniciativa de precio completo en compras digitales [3]: https://www.xataka.com.mx/legislacion-y-derechos/iniciativa-mexico-busca-que-todas-compras-digitales-muestren-precio-completo-antes-pagar-playstation-estaria-problemas · Cuadro comparativo: https://sitl.diputados.gob.mx/LXVI_leg/cuadros_comparativos/2CP1/0027-2CP1-25.pdf
