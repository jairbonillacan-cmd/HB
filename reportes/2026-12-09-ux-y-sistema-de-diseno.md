# UX y sistema de diseño: accesibilidad, componentes y cómo evitar rediseños

**Fecha:** 9 de diciembre de 2026 · **Idioma:** español · **Relacionado:** `2026-12-09-fundamentos-v2.md` (error de NewHubly: rediseños constantes) y `2026-12-09-ingenieria-era-ia.md` (stacks amigables para agentes)

NewHubly se rediseñó varias veces. Este reporte junta lo que hay que saber **antes** de elegir componentes y estilo, para que el diseño se decida una vez:
- las normas de accesibilidad que aplican a un calendario y a un portal de aprobación;
- las librerías de componentes vigentes en 2026;
- los patrones de UX de la competencia.

**No elige** librería ni estilo.

**Marcas:** **[H]** documentación oficial revisada el 9 de diciembre de 2026 · **[C]** consenso de la industria · **[O]** opinión mía · **⚠️** sin confirmar · **🕰️** obsoleto.

---

## 1. Resumen ejecutivo

1. **WCAG 2.2 es la norma vigente** (recomendación W3C desde el 5 de octubre de 2023) [H, U1]. Varios criterios nuevos afectan justo a Hubly:
   - **2.5.7 Dragging Movements (AA):** el calendario con arrastrar y soltar necesita una alternativa sin arrastrar, por ejemplo un menú "mover a…".
   - **2.5.8 Target Size (AA):** botones de al menos 24×24 px CSS. Importa en el portal de aprobación desde el celular.
   - **3.3.8 Accessible Authentication (AA):** login sin pruebas cognitivas. Permitir pegar contraseñas y usar gestores; un enlace mágico cumple.
   - **2.4.11 Focus Not Obscured (AA):** barras fijas y modales no deben tapar el foco.
   - **3.3.7 Redundant Entry (A):** no pedir dos veces el mismo dato en un flujo.

2. **Las librerías de componentes "sin estilo" ganaron.** Las opciones vivas son:
   - Base UI (de los creadores de Radix, Floating UI y MUI) [H, U4];
   - React Aria de Adobe [H, U5];
   - Radix Primitives, ahora mantenida por WorkOS [H, U6].

   Encima de ellas, **shadcn/ui** reparte código para copiar y pegar en tu proyecto; no es una dependencia [H, U3]. Las librerías con estilo propio (HeroUI, Mantine) siguen activas [H, U7, U8].

3. **El formato de design tokens ya es estable:** la especificación 2025.10 del W3C Design Tokens Community Group salió el 28 de octubre de 2025 [H, U2]. En junio de 2026 los co-chairs anunciaron que se retiraban ⚠️ (no está claro el futuro del grupo).

4. **Para un fundador solo con agentes de IA, la librería importa menos que la regla.** Lo que evita rediseños es [O]:
   - decidir los tokens (color, tipografía, espaciado, radios) **una vez** y en un solo archivo;
   - no permitir estilos fuera de los tokens;
   - definir las pantallas clave en baja fidelidad antes de escribir código.

   Ver `2026-12-09-ingenieria-era-ia.md` (P8, "una fuente de verdad").

5. **NewHubly usó HeroUI v3.** HeroUI tiene un roadmap de v3 y una guía de migración [H, U7]. Seguir con HeroUI reduce el aprendizaje; cambiar abre la puerta a otro rediseño. Es una decisión abierta (D-UX1).

---

## 2. WCAG 2.2: lo nuevo y lo que aplica a Hubly [H, U1]

| Criterio | Nivel | Qué pide | Dónde aplica en Hubly [O] |
|---|---|---|---|
| 2.4.11 Focus Not Obscured (Minimum) | AA | El elemento con foco no queda totalmente oculto | Barra superior fija, paneles laterales, modales del calendario |
| 2.5.7 Dragging Movements | AA | Toda acción de arrastrar tiene alternativa con un solo puntero | **Calendario con arrastrar y soltar**, reordenar imágenes de un carrusel |
| 2.5.8 Target Size (Minimum) | AA | Objetivos de al menos 24×24 px CSS (con excepciones) | Botones "Aprobar / Pedir cambios" en el celular; íconos del calendario |
| 3.2.6 Consistent Help | A | La ayuda está en el mismo lugar en todas las páginas | Enlace de ayuda o soporte |
| 3.3.7 Redundant Entry | A | No pedir datos ya dados en el mismo proceso | Onboarding y conexión de redes |
| 3.3.8 Accessible Authentication (Minimum) | AA | Sin pruebas cognitivas para entrar (o con alternativa) | Login; enlace de aprobación sin cuenta |
| 4.1.1 Parsing | — | **Eliminado** en 2.2 🕰️ | Ya no hay que cumplirlo |

**Nota legal [O]:** no encontré una obligación legal de WCAG para SaaS privados en México. Es una buena práctica y puede ser requisito de clientes grandes o de otros mercados (por ejemplo, la European Accessibility Act en la UE desde junio de 2025) ⚠️ (no lo verifiqué en esta investigación).

---

## 3. Componentes: opciones vigentes en 2026

| Librería | Tipo | Licencia y quién la mantiene | Accesibilidad | Notas | Fuente |
|---|---|---|---|---|---|
| **shadcn/ui** | Código copiado al proyecto (CLI + registro); estilo con Tailwind | Abierta | Hereda de las primitivas que use | "No es una librería de componentes": el código queda en tu repo. Muy usada por agentes de IA [C] | [H, U3] |
| **Base UI** | Primitivas sin estilo | MIT; de los creadores de Radix, Floating UI y Material UI | Dice cumplir WCAG 2.2 | Equipo de 7 personas | [H, U4] |
| **React Aria** | Hooks y componentes sin estilo | Adobe | Patrones de ARIA APG; 50+ componentes | Ahora en react-aria.adobe.com | [H, U5] |
| **Radix Primitives** | Primitivas sin estilo | MIT; mantenida por WorkOS | Buena | Ritmo de versiones poco claro ⚠️ | [H, U6] |
| **HeroUI** (antes NextUI) | Con estilo (Tailwind) | Abierta; empresa respaldada por YC | Basada en React Aria | v3 con guía de migración; **NewHubly la usó** | [H, U7] |
| **Mantine** | Con estilo | MIT | Buena | v9.9.0; 120+ componentes; incluye calendario y fechas | [H, U8] |
| **React Email** | Componentes de correo sin estilo | Abierta | — | Para correos de aviso; funciona con Resend y Postmark | [H, U9] |

**Lectura [O]:**
- **Sin estilo + shadcn/ui:** control total del look, y el código es tuyo. A cambio, más trabajo de diseño propio, y es fácil que cada pantalla se vea distinta si no hay tokens estrictos.
- **Con estilo (HeroUI, Mantine):** consistencia gratis, pero pelear con la librería cuando quieres algo distinto. Las migraciones mayores (v2 → v3) cuestan.
- Los agentes de IA generan código de shadcn/ui y Tailwind con mucha soltura porque abundan ejemplos públicos [C]. Esto no es un argumento de calidad, solo de fricción.

---

## 4. Patrones de UX de la competencia (observados en páginas públicas)

| Pantalla | Patrón común | Quién | Nota para Hubly [O] |
|---|---|---|---|
| Calendario | Vista mes/semana, arrastrar y soltar, vista previa por red | Todas | Alternativa sin arrastrar (WCAG 2.5.7) |
| Aprobación del cliente | Enlace con vista previa "como se verá" en cada red, botones Aprobar / Pedir cambios, comentarios | Henry, Metricool, Planable | Diseñar primero para celular (97.2% se conecta con celular) |
| Composer | Un texto base con variaciones por red y validaciones (caracteres, formatos) | Todas | Los límites cambian por red (ver `2026-12-09-redes-y-canales.md`) |
| Reportes | Panel por marca, PDF con logo de la agencia | Agorapulse, Metricool, Sendible | Distinguir "0" de "la red no lo reporta" |
| Onboarding | Conectar la primera red en el primer minuto | Todas [O] | Explicar antes los requisitos de cuenta (Business o Creator, Página) |

**Tiempo de aprobación:** la mediana de 42 horas en agencias (Vista Social, ver competencia) sugiere medir en Hubly el tiempo desde "enviado" hasta "aprobado" como indicador de UX [O].

---

## 5. Cómo evitar rediseños constantes [O, basado en C]

1. **Tokens primero:** un archivo con colores, tipografía, espaciado, radios y sombras, en el formato DTCG 2025.10 o en variables CSS. Nada de valores sueltos en los componentes.
2. **Pantallas clave en baja fidelidad antes de código:** calendario, composer, aprobación del cliente y reporte. Validarlas en las entrevistas (fundamentos v2, sección 7).
3. **Una regla escrita en AGENTS.md:** "Solo usar componentes de `ui/` y tokens; no crear estilos nuevos sin decisión". Los agentes respetan reglas escritas mejor que las implícitas (ingeniería era IA, P8).
4. **Congelar el sistema visual hasta tener clientes pagando.** Los cambios de look se juntan y se hacen en una sola versión.
5. **Revisión de accesibilidad automática** (por ejemplo axe en las pruebas) más una revisión manual con teclado y lector de pantalla en las 4 pantallas clave.

---

## 6. Decisiones abiertas (sin elegir)

**D-UX1. Base de componentes**

| Opción | Pros | Contras | Reversibilidad |
|---|---|---|---|
| a. Seguir con HeroUI v3 | Conocida de NewHubly | Arrastra el estilo de la versión anterior; dependencia externa | Media |
| b. shadcn/ui sobre Base UI o Radix | Código propio; los agentes lo conocen bien | Exige disciplina de tokens | Alta (el código es tuyo) |
| c. React Aria + estilos propios | Accesibilidad de primera | Más trabajo; menos ejemplos | Media |
| d. Mantine | Mucho listo (fechas, calendario) | Estilo propio difícil de cambiar | Baja |

**D-UX2. Primero celular o primero escritorio:** portal de aprobación para celular y panel de la agencia para escritorio / todo responsive por igual.

**D-UX3. Nivel de accesibilidad objetivo:** WCAG 2.2 AA completo / AA en el portal del cliente y "mejor esfuerzo" en el panel / sin objetivo formal.

**D-UX4. Quién diseña:** el fundador con plantillas / un diseñador por proyecto para tokens y 4 pantallas / agentes de IA con reglas.

---

## 7. Limitaciones

- No probé ninguna librería; los datos son de su documentación.
- No verifiqué qué primitivas usa hoy shadcn/ui por defecto ⚠️.
- Los patrones de UX de la competencia salen de páginas públicas de marketing, no del uso de los productos.
- No usé material de ingeniería inversa.

---

## 8. Fuentes

- **[U1]** W3C — WCAG 2.2: https://www.w3.org/TR/WCAG22/ · Novedades de 2.2: https://www.w3.org/WAI/standards-guidelines/wcag/new-in-22/
- **[U2]** Design Tokens Community Group: https://www.designtokens.org/ · https://www.w3.org/community/design-tokens/
- **[U3]** shadcn/ui — Documentación: https://ui.shadcn.com/docs · Repositorio: https://github.com/shadcn-ui/ui
- **[U4]** Base UI: https://base-ui.com/
- **[U5]** React Aria (Adobe): https://react-aria.adobe.com/
- **[U6]** Radix Primitives: https://www.radix-ui.com/primitives · Versiones: https://www.radix-ui.com/primitives/docs/overview/releases · https://github.com/radix-ui/primitives
- **[U7]** HeroUI: https://www.heroui.com/ · Licencia: https://github.com/heroui-inc/heroui/blob/main/LICENSE
- **[U8]** Mantine: https://mantine.dev/
- **[U9]** React Email: https://react.email/
