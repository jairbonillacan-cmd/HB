# Ingeniería de software en la era de la IA para un fundador solo con agentes

**Fecha:** 9 de diciembre de 2026 · **Idioma:** español · **Relacionado:** `reportes/2026-12-09-fundamentos-v2.md`

Este reporte reúne lo que dicen las fuentes públicas sobre construir software con agentes de código y lo aterriza en Hubly: un SaaS para agencias de 2 a 10 personas, con Zernio como núcleo de publicación, hecho por un fundador solo que usa Claude Code, Codex, Gemini y T3 Code. **No toma decisiones.** Las decisiones abiertas traen opciones y criterios. La "forma de trabajo v0" de la sección 5 es una **propuesta para tu revisión**, no algo adoptado.

### Cómo leer las marcas

| Marca | Significado |
|---|---|
| **[H]** | Hecho comprobable en la fuente primaria citada, revisada el 9 de diciembre de 2026 |
| **[C]** | Consenso: varias fuentes reconocidas e independientes coinciden |
| **[O]** | Opinión: de la fuente citada o mía cuando digo "[O, mía]" |
| **[3]** | Viene de un **resumen de terceros** (blog, transcripción, nota de conferencia), no de la persona |
| **[P]** | Fuente de un proveedor con interés comercial |
| **⚠️** | Las fuentes no coinciden o el dato no se pudo confirmar |
| **🕰️** | Material de 2025 o anterior que ya está parcialmente obsoleto |

Las fuentes van numeradas como [E1], [E2]… en la sección 8.

---

## 1. Resumen ejecutivo

1. **La verificación es el cuello de botella, no la generación de código.** Lo dicen casi todas las fuentes serias de 2025–2026: Anthropic ("dale a Claude algo que pueda ejecutar y que pase o falle") [H, E10], Simon Willison ("sin pruebas, tu agente puede decir que algo funciona sin haberlo probado") [H, E20], OpenAI (repo con linters y pruebas estructurales) [H, E13], Mitchell Hashimoto ("si le das al agente una forma de verificar su trabajo, casi siempre corrige sus propios errores") [H, E30] y Satya Nadella en Pragmatic Engineer ("generar código se volvió barato, pero verificar sigue siendo difícil") [H, E41].

2. **"Corrections as code" sí tiene respaldo amplio, aunque con otros nombres.** La idea de Lauren Tan (cada corrección al agente se vuelve una regla de lint, un tipo, una prueba o un cambio de API, no otra línea en AGENTS.md) coincide con:
   - el principio `encode-lessons-in-structure` de su propio pstack [H, E1];
   - la "ingeniería del arnés" (*harness engineering*) de Hashimoto [H, E30] y de OpenAI [H, E13];
   - la guía de Claude Code: "si sigues agregando énfasis a una línea de CLAUDE.md, esa línea debería ser un hook" [H, E10].

   **Matiz:** Hashimoto todavía usa AGENTS.md para errores simples [H, E30]. La regla no es "nunca texto"; es "si se repite, conviértelo en un chequeo".

3. **El contexto en el repo debe ser un mapa corto.** OpenAI usa un AGENTS.md de unas 100 líneas como índice, más una carpeta `docs/` [H, E13]. Claude Code recomienda menos de 200 líneas en CLAUDE.md y no describir la arquitectura, porque el agente lee el repo por sí mismo [H, E10]. Codex corta AGENTS.md a 32 KiB por defecto [H, E14]. NewHubly tenía mucho texto de proceso; las fuentes recomiendan lo contrario.

4. **Primero confianza, luego paralelismo.** Lauren Tan dice que la confianza en los agentes viene de guardrails "codificados en tu código, tu análisis estático y tus herramientas" [H, transcripción de E4]. La frase exacta "trust first, then parallel" aparece en títulos de terceros, no en sus palabras ⚠️ [3, E5, E6]. Para un fundador solo: no corras 5 agentes en paralelo hasta que la CI atrape sola los errores comunes.

5. **Los números de productividad son ruidosos.** El estudio de METR de 2025 encontró que desarrolladores expertos tardaban **19% más** con IA y creían ir más rápido 🕰️ [H, E42]. Su actualización de febrero de 2026 dice que los nuevos datos son una "señal poco confiable" y que probablemente ahora sí aceleran, pero sin poder medir cuánto [H, E43]. Las cifras de Lauren Tan (11,000 PRs al mes del equipo, 0.5% revertidos) vienen de resúmenes de su charla, no de un estudio [3, E3, E6]. Úsalas como inspiración, no como meta.

6. **El stack "amigable para agentes" tiene evidencia moderada, no fuerte.** TypeScript pasó a ser el lenguaje n.º 1 en GitHub en agosto de 2025, y GitHub lo atribuye en parte a que los tipos le dan estructura a los agentes [H, E50]. Un artículo de 2025 muestra que restringir la generación con tipos reduce los errores de compilación a menos de la mitad [H, E52]. Lo demás (monolito modular, esquemas como contrato) es consenso de práctica, no estudios controlados [C].

7. **La seguridad con agentes tiene un riesgo estructural sin solución completa.** Es la "tríada letal" de Willison: datos privados + contenido no confiable + capacidad de comunicarse hacia fuera. Él dice que 95% de detección es "una calificación reprobatoria" [H, E21]. OWASP mantiene la inyección de prompts en el n.º 1 de su lista de 2026 y subió la "agencia excesiva" al n.º 3 [C, E60]. En la cadena de suministro hay dos riesgos concretos: paquetes alucinados (19.7% de las recomendaciones en un estudio de 2025 🕰️; 4.6–6.1% en modelos de 2026, sin revisión de pares ⚠️) [E61] y los gusanos de npm tipo Shai-Hulud (al menos siete oleadas entre 2025 y 2026) [P, E63].

8. **La IA dentro de Hubly es barata si se diseña bien.** Generar textos para una agencia promedio cuesta **de menos de $1 USD (Haiku) a unos $15 USD (Opus sin caché) al mes** [O, mía, cálculo en 3.8]. Lo caro no son los tokens, sino evaluar la calidad (evals) y no filtrar datos entre marcas. Las APIs de pago de Anthropic, OpenAI y Google no entrenan con tus datos por defecto. El nivel gratuito de Gemini sí los usa [H, E71–E73].

9. **El riesgo n.º 1 para ti es repetir NewHubly con otra herramienta** [O, mía]: más agentes, más documentos y más revisiones no producen más calidad. Las fuentes coinciden en lo contrario: empezar simple, agregar complejidad solo cuando mejora un resultado medible [H, E11], y lotes pequeños [H, E54].

---

## 2. Principios destilados (15)

Cada principio tiene su fuente y cómo aplicarlo a Hubly. Son principios, no decisiones: cómo implementarlos queda en la sección 4.

| # | Principio | Fuente | Cómo aplicarlo a Hubly |
|---|---|---|---|
| P1 | **Cada corrección repetida se vuelve un chequeo, no texto.** Lint, tipo, prueba, hook o cambio de API | Tan: `encode-lessons-in-structure` [H, E1]; Hashimoto [H, E30]; Claude Code: "esa línea debería ser un hook" [H, E10]; OpenAI: los mensajes de lint inyectan la solución al contexto del agente [H, E13] | La segunda vez que el agente se salte el filtro por agencia, se escribe una regla que falle la CI, en lugar de un párrafo en AGENTS.md |
| P2 | **El agente debe poder verificar su trabajo contra el artefacto real**, no contra "compila" | Tan: `prove-it-works` [H, E1]; Claude Code: pedir evidencia, "'All tests pass' on its own tells you very little" [H, E10]; Willison [H, E20] | Un comando local que publique una pieza de prueba en Zernio (modo prueba o una cuenta propia) y confirme el estado. Ese comando es la "palanca" del núcleo |
| P3 | **Construye la palanca:** una herramienta que haga o pruebe el trabajo, en vez de hacerlo a mano | Tan: `build-the-lever` [H, E1]; Hashimoto: scripts para que el agente vea capturas o filtre pruebas [H, E30] | Scripts para sembrar datos de agencias, simular webhooks de Zernio y tomar capturas del portal de aprobación |
| P4 | **El contexto es un recurso finito.** Mapa corto + documentos que se cargan cuando hacen falta | Anthropic, ingeniería de contexto [H, E12]; OpenAI: AGENTS.md de ~100 líneas [H, E13]; Claude Code: < 200 líneas [H, E10] | Un AGENTS.md de menos de 100 líneas que apunte a `docs/`. Nada de agentes con nombre ni descripciones largas de proceso |
| P5 | **Primero confianza, luego paralelismo** | Tan, transcripción de Light Cone [H, E4]; título en terceros [3, E5] | Un solo agente a la vez hasta que la CI atrape los errores típicos. Paralelizar después, en tareas independientes y con worktrees |
| P6 | **Empieza simple; agrega complejidad solo si mejora un resultado medible** | Anthropic, "Building effective agents" [H, E11] 🕰️ (la página avisa que las herramientas cambiaron, pero el principio sigue) | Ni sub-agentes, ni revisión doble, ni orquestación hasta medir que algo falla sin ellos |
| P7 | **Lotes pequeños y commits frecuentes con reversión fácil** | DORA AI Capabilities Model [C, E54]; Osmani: commit después de cada tarea pequeña [H, E23] | PRs de una sola idea; cada PR se puede revertir solo |
| P8 | **Planear antes de ejecutar, en proporción a la tarea** | Huyen: separar planeación de ejecución [H, E31]; Reed, Osmani [H, E22, E23]; **pero** Tan: "no creo en planear; la mejor especificación es el código" [H, E1] ⚠️ | Plan escrito para cambios de esquema, tenancy o Zernio; sin plan para cambios pequeños |
| P9 | **Separa cambios de estructura de cambios de comportamiento** | Kent Beck, *Tidy First* aplicado a agentes [3, E24] | Refactors en PRs propios, sin cambios de comportamiento mezclados |
| P10 | **Vigila señales de desvío:** funciones no pedidas, pruebas deshabilitadas o borradas, ciclos | Beck [3, E24] | Que la CI falle si baja el número de pruebas o aparece un `.skip` sin justificar (ejemplo de P1) |
| P11 | **Sigues siendo responsable de todo el código** | Willison, "vibe engineering" [H, E20]; Ghostty: "el humano debe entender todo el código" [H, E32] | Revisas tú los cambios de riesgo (auth, tenancy, pagos, migraciones, Zernio), aunque los escriba un agente |
| P12 | **Recolecta la basura del "slop" de forma continua** | OpenAI: tareas recurrentes que buscan desviaciones y abren PRs de limpieza, antes de eso perdían 20% de la semana [H, E13]; pstack: `/unslop` [H, E1] | Una pasada programada (semanal, por ejemplo) que busque código muerto, duplicados y comentarios obsoletos |
| P13 | **Evita la tríada letal** en cualquier agente que lea contenido de terceros | Willison [H, E21]; OWASP LLM 2026 [C, E60] | Un agente que lea textos de clientes (comentarios, briefs) no debe tener a la vez acceso a datos privados de otras marcas ni poder enviar cosas hacia fuera |
| P14 | **Evals con análisis de errores primero**, juicios binarios y datos reales | Hamel Husain: revisar a mano 20–50 salidas; anotar al menos 30 de 100 trazas [H, E70] | Antes de lanzar textos con IA: 100 ejemplos reales por voz de marca, anotados a mano como "sirve / no sirve" |
| P15 | **Mide calidad con pocas métricas:** tasa de reversión y retrabajo, no PRs ni líneas | DORA: tasa de retrabajo por despliegue [H, E55]; Tan: "pstack te ayuda a escribir menos código" [H, E1]; Tan nunca trató los PRs por mes como meta [3, E5] | Contar PRs revertidos y hotfixes por semana. Nunca usar "PRs por día" como objetivo |

---

## 3. Investigación por tema

### 3.1 Lauren Tan (@poteto)

**Quién es, según fuentes primarias:**
- Su perfil de GitHub: "Software Engineer @xai-org & @react compiler core team" [H, E2].
- El README de pstack dice que ha trabajado en Meta, Netflix y Cursor [H, E1].
- AI Engineer la presenta como parte de Grok Bot en "SpaceX Super Intelligence" ⚠️ [3, E3]. Los nombres de la empresa varían entre fuentes (xAI, SpaceXAI, SpaceXSI).

**Qué es material suyo y qué es de terceros**

| Idea | Fuente primaria (suya) | Solo en terceros | Notas |
|---|---|---|---|
| **pstack** | README en `cursor/plugins/pstack`, licencia MIT [H, E1] | — | "pstack is my answer… the same skills i use every day to ship high quality code"; "the goal is not to maximize loc… pstack helps you write less, but higher quality code" |
| **Build the Lever** | Principio `build-the-lever`: "Build the tool that does it or proves it (codemod, script, generator, or a skill your subagents follow) instead of working by hand" [H, E1] | — | La frase exacta "Build the Lever" con mayúsculas no aparece; el nombre del principio sí |
| **Corrections as Code** | Principio `encode-lessons-in-structure`: "Encode the rule as a lint, metadata flag, runtime check, or script instead of more text"; skill `/correct`: "fixes each at the highest level that works" [H, E1] | La política de equipo "cada corrección se vuelve un chequeo determinista o cambia la API o la arquitectura" está en resúmenes de la charla [3, E6, E7] | La etiqueta "Corrections as Code" es de terceros y del ADR 0016 de NewHubly; la idea sí es suya |
| **Poda de AGENTS.md con ablación ciega** | Publicación en X (no la pude abrir) | MindPattern: clasificar cada línea en "repite el código / se puede hacer cumplir mecánicamente / juicio irreducible"; convertir lo segundo en CI y borrar el texto; comparar versiones con réplicas aisladas y un juez ciego [3, E8] | ⚠️ Solo un resumen de terceros |
| **Trust first, then parallel** | Transcripción del episodio de YC: la confianza viene de guardrails "encoded into your code base and your static analysis and your tooling"; "I essentially have my agents merged their own pull requests" [H, E4, transcripción automática con errores] | La frase exacta es título de un video y de un blog [3, E5] | — |
| **Charla AI Engineer, "All Code Is Slop (Except Mine)"** | Página oficial de la charla en ai.engineer (resumen escrito por la conferencia) [3, E3] | Paul Kuo y Hexis: 11 de noviembre de 2026, AI Engineer Code Summit, San Francisco [3, E6, E7] | Video de unos 17.5 min |
| **Cifras** | El README de pstack no da cifras. El artículo de X "The Complete Guide to pstack Pt. 1" no se pudo leer (402) | AI Engineer: ella ~3,000 PRs en un mes; el equipo **~11,000** (10,926 en octubre); ~227 contribuyentes; reversión **~0.5%** [3, E3, E7]. Redreamality: 2,500 en el título de un post de septiembre y ~2,000 en otra charla [3, E5] | ⚠️ Son meses distintos y charlas distintas. Ninguna cifra viene de un estudio. Hexis dice que los PRs revisados pasaron de ~3 al día en 2024 a ~300 [3, E7] |
| **Entrevista YC Light Cone** | Post de YC: "Grok Bot Teammates in 7 Weeks with Lauren Tan and Roman Ugarte"; del primer commit al lanzamiento en siete semanas [H, E4] | Resúmenes sobre el ruido de agentes revisores sin contexto [3, E9] | Fecha absoluta no visible |
| **Capas de confianza** | — | Redreamality: código → análisis estático → reglas, Bugbot y skills → guías y revisión humana → skills de verificación; métodos formales al extremo [3, E5] | ⚠️ Orden según un tercero |
| **Contra la planeación** | "i don't believe in planning. the best spec is code." [H, E1] | — | Contrasta con Reed, Osmani y Spec Kit (ver P8) |

**Qué se lleva Hubly de Tan [O, mía]:** las tres ideas útiles para una persona son: (1) cada corrección se vuelve un chequeo, (2) un comando de verificación propio del proyecto (su `/create-verification-skill` genera uno con un "feature map") y (3) no paralelizar antes de confiar. Su volumen depende de un equipo de ~227 personas y seis meses de afinar el entorno [3, E6]; **no aplica a tu escala**. pstack trae 22 playbooks y ~35 skills [H, E1]. Instalarlo completo sería repetir el exceso de proceso de NewHubly. Si lo usas, conviene elegir 2 o 3 skills.

### 3.2 Otras voces de referencia

| Voz | Material clave | Fecha | Idea principal | Estado |
|---|---|---|---|---|
| **Simon Willison** | "Vibe engineering" [E20]; "The lethal trifecta" [E21]; "External sandboxes for coding agents" [E22b] | Oct 2025; jun 2025; nov 2026 | Los agentes premian las buenas prácticas (pruebas, plan, docs, CI, revisión). Desde feb 2026 dice que "agentic engineering" va ganando como término. Correr el código del agente en un sandbox externo con proxy de lista blanca | Vigente |
| **Kent Beck** | "Augmented Coding: Beyond the Vibes" [E24] | 2025 | En el *augmented coding* te importa el código, su complejidad y las pruebas. TDD estricto (rojo → verde → refactor) y *Tidy First*. Señales de desvío: funciones no pedidas, pruebas deshabilitadas o borradas | ⚠️ No pude abrir el original; lo cito de su página de resúmenes y de terceros [3] |
| **Addy Osmani** | "My LLM coding workflow going into 2026" [E23] | 4 ene 2026 | Especificación primero, trozos pequeños, contexto, invertir en pruebas, revisar cada paso, commit tras cada tarea. "The LLM is an assistant, not an autonomously reliable coder" | Vigente |
| **Harper Reed** | "My LLM codegen workflow atm" [E22] | 16 feb 2025 | Idea → spec.md → plan → ejecutar en ciclos; él mismo advierte que "probablemente no funcione en 2 semanas" | 🕰️ La estructura sigue; las herramientas no |
| **Anthropic** | Claude Code best practices [E10]; Building effective agents [E11]; Effective context engineering [E12] | Docs vigentes; dic 2024; sep 2025 | Verificación, CLAUDE.md corto, hooks para lo que debe cumplirse siempre, sub-agentes para paralelismo o revisión independiente ("darle la misma tarea a un sub-agente no mejora la respuesta"), worktrees, `/clear` entre tareas | E11 marcado 🕰️ por la propia página |
| **OpenAI** | "Harness engineering: leveraging Codex in an agent-first world" [E13]; AGENTS.md [E14] | 11 feb 2026 | ~1 millón de líneas sin código escrito a mano; ~1,500 PRs con 3 a 7 ingenieros (3.5 PRs por ingeniero al día); AGENTS.md como índice de ~100 líneas; capas forzadas por linters; "recolección de basura" de slop | Cifras autorreportadas [P]. Ellos mismos: "no sabemos cómo evoluciona la coherencia arquitectónica con los años" |
| **Pragmatic Engineer** | Anthropic [E40]; Ramp [E41b]; Nadella [E41] | nov–dic 2026 | Anthropic: un clasificador de Claude decide qué PRs necesitan revisión humana; reescritura de Python a Rust validada con tráfico sombra. Ramp: el gasto en IA es de cola larga. Nadella: verificar es lo difícil; separar arnés, memoria y modelo para evitar lock-in | Resúmenes de pódcast [3] |
| **Chip Huyen** | "Agents" [E31] | 7 ene 2025 | Con 95% de acierto por paso, 10 pasos dan 60%. Separar plan de ejecución. Evaluar validez, precisión de herramientas y costo por tarea | 🕰️ en ejemplos; vigente en principios |
| **Mitchell Hashimoto** | "My AI Adoption Journey" [E30]; política de IA de Ghostty [E32] | 5 feb 2026 | Seis etapas, hasta "harness engineering" y "always have an agent running". Agentes al final del día. Apagar notificaciones. Ghostty exige declarar el uso de IA y entender todo el código | Vigente |
| **METR** | Estudio 2025 [E42]; actualización 2026 [E43] | jul 2025; feb 2026 | 19% más lentos (2025). En 2026 la medición dejó de ser confiable porque los desarrolladores ya no quieren trabajar sin IA | E42 🕰️ marcado por METR |

**Dónde no coinciden:**
- **¿Planear o no?** Reed, Osmani, Spec Kit y Huyen dicen planear. Tan dice que la mejor especificación es el código. Böckeler (Fowler) encontró que las herramientas de *spec-driven* agregan sobrecarga y que el agente a veces ignora la especificación [H, E15].
- **¿Texto o chequeos?** Tan y OpenAI empujan a convertir texto en chequeos. Hashimoto todavía actualiza AGENTS.md para errores simples.
- **¿Revisión humana?** Anthropic usa un clasificador que decide cuándo revisa un humano [3, E40]. Ghostty exige entender todo [H, E32]. Tan dice que sus agentes fusionan sus propios PRs [H, E4].

### 3.3 Metodologías con agentes: comparativa

| Metodología | Qué es | Evidencia | Pros | Contras | Fit para Hubly (1 persona) [O, mía] |
|---|---|---|---|---|---|
| **Spec-driven development** (Spec Kit, Kiro, Tessl) | Especificación antes del código; tres niveles: spec-first, spec-anchored, spec-as-source [H, E15] | Práctica de proveedores [P]; crítica de Böckeler [H, E15] | Fuerza a pensar antes; deja rastro | "Overkill" para tareas pequeñas; "prefiero revisar código que todos estos markdown" [H, E15]; parecido a lo que fue NewHubly | Medio: útil para el núcleo (publicación, tenancy); excesivo para lo demás |
| **Plan → ejecutar → verificar** | Plan corto revisado, ejecución, verificación con evidencia | Anthropic, Osmani, Reed, Huyen [C] | Barato; atrapa errores de diseño temprano | El plan también puede estar mal | Alto |
| **TDD con agentes** | Prueba que falla primero, luego código | Beck [3, E24]; Claude Code (dar un chequeo que pase o falle) [H, E10] | La prueba es el contrato; el agente no puede "decir que ya quedó" | El agente a veces ignora el ciclo (comentario de un lector de Beck) [3]; pruebas de UI más costosas | Alto para lógica (estados de pieza, aprobación, webhooks); medio para UI |
| **Contexto en el repo** (CLAUDE.md, AGENTS.md, skills, `.claude/rules/`) | Instrucciones versionadas | Claude Code [H, E10]; Codex [H, E14]; OpenAI [H, E13] | Lo leen todos los agentes | Crece sin control; cada línea cuesta contexto | Alto si se mantiene corto (P4) |
| **Sub-agentes** | Agentes hijos con contexto aislado | Claude Code: sirven para paralelismo, aislar ruido y revisión independiente; cada uno cuesta tokens [H, E10] | Mantienen limpio el contexto principal | No mejoran la respuesta si repiten la misma tarea [H, E10] | Bajo al inicio |
| **Paralelismo + worktrees** | Varias sesiones en ramas aisladas | Claude Code `claude -w`, `/batch` [H, E10]; Hashimoto [H, E30] | Más throughput | Más revisión; conflictos; solo funciona con CI confiable (P5) | Después de que la CI sea confiable |
| **Revisión hecha por IA** | Un modelo revisa el PR | Anthropic (clasificador) [3, E40]; herramientas (3.4) | Barata; atrapa errores obvios | Ruido si el revisor no tiene contexto [3, E9]; Ramp equilibra profundidad y costo [3, E41b] | Medio: una revisión automática, no dos |
| **Evals** (para la IA del producto) | Conjunto de casos con juicio binario | Husain [H, E70]; Huyen [H, E31] | Única forma de saber si un cambio de prompt mejora | Exige anotar a mano | Alto para la sección 3.8 |
| **Guardrails deterministas** (tipos, lint, pruebas, CI como contrato) | La CI bloquea lo que viola reglas | OpenAI [H, E13]; Tan [H, E1]; Claude Code hooks [H, E10] | No dependen de que el agente "se acuerde" | Hay que escribir y mantener las reglas | Alto: es el núcleo de P1 |
| **Recolección de slop** | Limpieza recurrente automatizada | OpenAI [H, E13]; pstack `/unslop` [H, E1] | Evita que la deuda crezca | Requiere criterios claros de "qué es slop" | Medio: una vez por semana |

### 3.4 Herramientas (diciembre de 2026) y su costo

**Agentes de código** (precios publicados al 9 de diciembre de 2026)

| Herramienta | Plan | Precio | Notas | Fuente |
|---|---|---|---|---|
| Claude Code | Pro | $20 USD/mes ($17 anual) | Incluye Claude Code | [H, E80] |
| | Max | $100 USD/mes | "5x Pro usage"; incluye $100 en créditos de API | [H, E80] |
| | Ultra | $200 USD/mes | "10x Pro usage" semanal; sin límite de 5 horas para cuentas verificadas | [H, E80] |
| Codex (ChatGPT) | Free, Go, Plus, Pro, Business | No pude capturar los precios ⚠️ | Plus: "Expanded Codex usage"; Pro: sesiones más largas | [H, E81] |
| Gemini | Code Assist Standard / Enterprise | Precio no en la página leída | 1,500 / 2,000 solicitudes por usuario al día. **Gemini CLI ya no tiene nivel gratuito**: el acceso gratuito pasó a Antigravity CLI el 18 de junio de 2026 | [H, E82] |
| GitHub Copilot | Pro / Pro+ / Max | $10 / $39 / $100 por mes | Desde Pro incluye agente de código, revisión de código y acceso a agentes de terceros (Claude Code y Codex) | [H, E83] |
| Cursor | — | No se pudo leer (redirigía a otro dominio) ⚠️ | — | — |
| **T3 Code** | — | **Gratis, MIT** | Interfaz que corre los agentes que ya pagas (Claude Code, Codex, OpenCode); "no revende tokens" | [H, E84] |

**Revisión automática, observabilidad, flags y seguridad**

| Categoría | Herramienta | Nivel gratuito | Pago | Fuente |
|---|---|---|---|---|
| Revisión de PR | CodeRabbit | Gratis para repos públicos; prueba de 14 días | $1 por "Carrot": 1 por revisión básica, 3 por avanzada | [H, E85] |
| Revisión de PR | Greptile | 50 créditos al mes, 1 desarrollador | $1 por crédito (1, 3 o 10 por revisión); 500 créditos al mes por 6 meses para startups pre-Serie A | [H, E86] |
| Revisión de PR | Copilot code review | — | Incluido desde Copilot Pro ($10) | [H, E83] |
| Revisión de PR | Claude Code `/code-review` o en CI con `claude -p` | — | Consume de tu plan o API | [H, E10] |
| Errores | Sentry | 1 usuario, 5,000 errores, 5 M spans | Team $29/mes | [H, E87] |
| Analítica, flags, errores, observabilidad de IA | PostHog | 1 M eventos, **1 M solicitudes de feature flags**, 5,000 grabaciones, 100,000 excepciones, 100,000 eventos de observabilidad de IA | Pago por uso sin base | [H, E88] |
| Feature flags | GrowthBook | Cloud gratis hasta 3 usuarios; self-hosted gratis | Pro $40 por asiento | [H, E89] |
| Dependencias | Socket | 1 asiento, 1,000 escaneos al mes | $25 por asiento | [H, E90] |
| Secretos | GitHub secret scanning | **Gratis en repos públicos**; en repos privados personales del plan gratuito **no está cubierto** según la página | — | [H, E91] |
| CI | GitHub Actions | 2,000 min al mes en privados; gratis en públicos | — | [H, fundamentos-v2 F64] |
| Previews | Vercel, Cloudflare | Ver precios en el reporte de fundamentos v2 | — | — |
| MCP | Servidores MCP de Zernio, GitHub, Sentry, base de datos | — | Cada servidor amplía lo que puede hacer el agente; ver 3.7 | [O, mía] |

**Lectura para un fundador solo [O, mía]:**
- **Costo base mínimo:** un plan de agente ($20–200 USD) + T3 Code (gratis) + GitHub Free + PostHog y Sentry gratis. Total: $20–200 USD al mes.
- **Lo que suma costo sin necesidad:** dos herramientas de revisión, varios planes de agentes a la vez, flags pagados antes de tener usuarios.
- **Ya tienes cuatro agentes** (Claude Code, Codex, Gemini y T3 Code como interfaz). El riesgo no es la falta de herramientas, sino la dispersión: cada uno lee un archivo de contexto distinto (D-IA3).

### 3.5 Stacks amigables para agentes: qué dice la evidencia

| Práctica | Evidencia | Fuerza de la evidencia | Qué implica para D12–D19 |
|---|---|---|---|
| **TypeScript estricto** | TypeScript es el lenguaje n.º 1 en GitHub desde agosto de 2025; GitHub lo atribuye en parte a que los tipos le dan estructura a los agentes [H, E50]. Anders Hejlsberg habla del auge de TypeScript en la era de la IA [P, E51]. La generación restringida por tipos reduce los errores de compilación a menos de la mitad [H, E52] | Moderada: datos de uso y un estudio académico; no hay experimento sobre productividad. La cifra de "94% de errores son de tipos" que circula **no la pude confirmar** ⚠️ | Favorece TypeScript estricto en cualquier opción de D15 |
| **Esquemas como contrato** (validación en los bordes, tipos generados de la base) | Consenso de práctica; OpenAI ordena capas Types → Config → Repo → Service → Runtime → UI forzadas por linters [H, E13] | Baja–moderada: casos, no estudios | Encaja con el puerto de publicación hacia Zernio |
| **Monolito modular con fronteras forzadas** | OpenAI usa pruebas estructurales de dependencias [H, E13]; Fowler, "monolith first" [C, fundamentos v1] | Baja–moderada | Coincide con D12 (a); la frontera se fuerza con lint, no con paquetes separados |
| **Frameworks muy conocidos** | Los modelos rinden mejor donde hay más ejemplos públicos [O, consenso informal; sin estudio citado ⚠️] | Baja | Argumento a favor de stacks populares; en contra de runtimes nuevos o poco documentados |
| **Archivos pequeños y límites de tamaño** | OpenAI fuerza límites de tamaño de archivo [H, E13]; el contexto es finito [H, E12] | Baja–moderada | Regla de lint de tamaño máximo por archivo |
| **Pruebas rápidas y locales** | Todas las fuentes de verificación (P2) [C] | Alta como consenso | El stack debe poder correr pruebas en segundos sin servicios remotos |

**Lectura [O, mía]:** la evidencia no elige entre Supabase, Cloudflare o Neon. Lo que sí favorece en cualquier stack: TypeScript estricto, validación en los bordes, fronteras forzadas por lint, pruebas locales rápidas y un framework muy conocido.

### 3.6 Proceso mínimo y cómo medir calidad

| Tema | Lo que dicen las fuentes | Para Hubly [O, mía] |
|---|---|---|
| **Tamaño de PR** | Lotes pequeños: la IA genera bloques grandes difíciles de revisar [C, E54]. OpenAI usa PRs cortos y "minimal blocking merge gates", y dice que sería "irresponsable en un entorno de bajo throughput" [H, E13] ⚠️ | Una idea por PR; si el diff no cabe en una revisión de 10 minutos, se parte |
| **Cuándo revisar a mano** | Anthropic: un clasificador decide [3, E40]. Ghostty: entender todo [H, E32]. Willison: sigues siendo responsable [H, E20] | Siempre: auth, tenancy, pagos, migraciones, integración con Zernio, permisos. El resto: revisión automática + vistazo |
| **Qué automatizar** | Tipos, lint, pruebas, docs frescas y enlaces cruzados [H, E13]; hooks en lugar de énfasis en CLAUDE.md [H, E10] | Todo lo que sea regla; nada que sea juicio |
| **Métricas** | DORA tiene cinco métricas; la "tasa de retrabajo por despliegue" es la proporción de despliegues no planeados que salen de un incidente en producción [H, E55]. Tan reporta ~0.5% de reversión [3] | 3 números semanales: PRs revertidos, hotfixes, y minutos que tardó la CI. Sin metas de volumen |
| **Capacidades DORA para IA** | Postura clara sobre la IA, ecosistema de datos sano, datos internos accesibles a la IA, control de versiones fuerte con reversión, lotes pequeños, foco en el usuario, plataforma interna de calidad [C, E54] ⚠️ (no vi la lista oficial completa en una sola fuente) | La versión de una persona: reglas escritas de uso de IA, un repo limpio, reversión fácil, lotes pequeños |
| **Errores de NewHubly** | Ver sección 6 | — |

### 3.7 Seguridad con agentes

| Riesgo | Qué es | Fuente | Medidas posibles |
|---|---|---|---|
| **Inyección de prompts** | Texto malicioso en datos que el agente lee (issues, páginas, comentarios, respuestas de herramientas) | OWASP LLM 2026, n.º 1 [C, E60]; Willison [H, E21] | Separar lo que lee contenido no confiable de lo que tiene permisos; revisar antes de ejecutar |
| **Tríada letal** | Datos privados + contenido no confiable + comunicación externa | Willison [H, E21] | Nunca las tres juntas en un mismo agente o sesión |
| **Agencia excesiva** | El modelo tiene más permisos de los necesarios | OWASP LLM 2026, n.º 3 [C, E60] | Permisos mínimos; reglas `deny` (por ejemplo `Read(./.env)`); `/sandbox` [H, E10] |
| **Secretos** | Llaves en el repo, en el contexto del agente o en logs | Claude Code deny rules [H, E10]; GitHub secret scanning gratis en repos públicos [H, E91] | `.env` fuera del alcance del agente; llaves de prueba separadas de producción; escaneo de secretos |
| **Paquetes alucinados (*slopsquatting*)** | El modelo inventa un paquete y un atacante lo registra | USENIX 2025: 19.7% de recomendaciones inexistentes, 43% se repiten 🕰️ [H, E61]; réplica 2026: 4.6–6.1% en modelos frontera ⚠️ sin revisión de pares [3, E62] | Revisar cada dependencia nueva a mano; lista de dependencias aprobadas; escáner de dependencias |
| **Cadena de suministro npm** | Gusanos que roban tokens y publican versiones maliciosas | Shai-Hulud, al menos siete oleadas entre sep 2025 y oct 2026 [P, E63]; plan de npm: tokens granulares de 7 días, publicación confiable [H, E64] | Lockfile versionado; instalar sin scripts cuando sea posible; actualizar dependencias en lotes revisados; 2FA |
| **MCP** | Cada servidor MCP agrega herramientas y superficie | OWASP Agentic Top 10 (recomienda leerlo con el de LLM) [C, E60] | Pocos servidores, de fuentes confiables; preferir solo lectura |
| **Sandbox** | Correr el código del agente aislado | Willison, sandboxes externos [H, E22b]; Claude Code `/sandbox` [H, E10] | Ejecutar agentes autónomos en un entorno sin credenciales de producción |
| **Tokens de Zernio y de redes** | Lo más valioso de Hubly | — | El agente nunca debe ver la llave de producción de Zernio; solo una de prueba |

### 3.8 IA dentro de Hubly (producto)

**Precios de modelos de Anthropic** (API, por millón de tokens) [H, E74]

| Modelo | Entrada | Salida | Lectura de caché | Para qué podría servir [O, mía] |
|---|---|---|---|---|
| Claude Haiku 5.5 | $0.10 | $0.50 | $0.01 | Borradores en volumen, clasificar, resumir comentarios |
| Claude Sonnet 5.5 | $2 | $10 | $0.10 | Textos con voz de marca de buena calidad |
| Claude Opus 5.5 | $4 | $20 | $0.20 | Estrategia, revisión de calidad, juez de evals |
| Claude Fable 5.2 | $8 | $40 | $0.20 | Probablemente excesivo para textos de redes |

El procesamiento por lotes (Batch API) da 50% de descuento en entrada y salida, y se acumula con la caché [H, E75]. Escribir en caché cuesta 1.25x (5 minutos) o 2x (1 hora) [H, E75]. OpenAI y Google tienen precios propios que no revisé.

**Costo estimado por agencia al mes** [O, mía, cálculo]

Supuestos: 6 marcas × 30 publicaciones = 180 piezas; 3 generaciones por pieza = 540 llamadas. Cada llamada: 4,000 tokens de entrada (voz de marca + ejemplos, de los cuales 3,500 se reutilizan con caché) y 600 de salida.

| Modelo | Sin caché | Con caché |
|---|---|---|
| Haiku 5.5 | ~$0.38 USD | ~$0.21 USD |
| Sonnet 5.5 | ~$7.60 USD | ~$4.00 USD |
| Opus 5.5 | ~$15.10 USD | ~$7.90 USD |
| Fable 5.2 | ~$30.20 USD | ~$15.50 USD |

Comparado con lo que cuesta Zernio por agencia (unos $30–108 USD al mes, ver fundamentos v2), Sonnet con caché agrega 4–13%. **Lo que hace caro es el uso sin límites:** una agencia que regenera sin parar. Ver D-IA5.

**Voz de marca: enfoques**

| Enfoque | Qué es | Pros | Contras |
|---|---|---|---|
| Prompt con guía de voz + 5–10 ejemplos aprobados por marca | El más simple | Barato con caché; fácil de editar por la agencia | Calidad depende de los ejemplos |
| Recuperación de publicaciones pasadas aprobadas | Se buscan las más parecidas y se pasan como ejemplos | Mejora con el uso | Más infraestructura; hay que aislar por marca |
| Fine-tuning por marca | Entrenar un modelo | — | Ramp dejó de hacer fine-tuning en general [3, E41b]; caro de mantener [O, mía] |

**Evals [H, E70]:**
- Empezar por análisis de errores, no por infraestructura.
- Revisar a mano entre 20 y 50 salidas en cada cambio importante.
- Juicios binarios (sirve / no sirve).
- Si usas un modelo como juez, validarlo contra etiquetas humanas.
- Para Hubly [O, mía]: la señal más barata es qué textos aprueba o edita el cliente de la agencia en el portal de aprobación. Es una etiqueta humana gratuita.

**Privacidad**

| Proveedor | ¿Entrena con datos de la API? | Retención | Fuente |
|---|---|---|---|
| Anthropic | No: "Anthropic may not train models on Customer Content" | No se retiene por defecto, salvo los "Covered Models" (Fable y Mythos), que exigen 30 días; ZDR por solicitud | [H, E71] |
| OpenAI | No, desde el 1 de marzo de 2023 (salvo que lo autorices) | Hasta 30 días para monitoreo de abuso; ZDR con aprobación | [H, E72] |
| Google Gemini | **Nivel gratuito: sí** se usa para mejorar productos y lo pueden leer revisores humanos. Nivel de pago: no | Registros por "un periodo limitado" | [H, E73] |

**Aplicación a Hubly [O, mía]:**
- Los textos y briefs de marcas son datos de los clientes de tus clientes. Con la LFPDPPP (ver fundamentos v2), el proveedor de IA es otro encargado que va en tu aviso de privacidad.
- **Nunca uses un nivel gratuito** de API en producción.
- Para que una marca no "contamine" a otra, cada llamada debe llevar solo el contexto de esa marca.

---

## 4. Decisiones abiertas

Estas se suman a D12–D19 del reporte de fundamentos.

**D-IA1. Agente principal**

| Opción | Pros | Contras | Criterios |
|---|---|---|---|
| a. Un solo agente principal (Claude Code o Codex) | Un archivo de contexto; menos dispersión | Dependes de un proveedor | Cuál te da mejores resultados en tu stack; costo del plan |
| b. Uno principal + otro como segunda opinión | Revisión con otro modelo | Dos planes; dos archivos de contexto | Si la revisión cruzada atrapa errores reales (medirlo) |
| c. Usar todos según la tarea, vía T3 Code | Flexibilidad | Riesgo de dispersión; difícil comparar calidad | Solo si cada uno tiene un rol claro |

**D-IA2. Nivel de especificación**

| Opción | Pros | Contras |
|---|---|---|
| a. Spec-driven formal (Spec Kit o similar) para todo | Rastro completo | Sobrecarga; parecido a NewHubly [H, E15] |
| b. Plan corto solo para cambios de riesgo; código como especificación en lo demás | Proporcional | Requiere criterio para decidir qué es "riesgo" |
| c. Sin planes escritos (postura de Tan) | Velocidad | Depende de guardrails muy maduros que todavía no tienes |

**D-IA3. Archivos de contexto entre agentes**

| Opción | Pros | Contras |
|---|---|---|
| a. Un AGENTS.md como fuente única; CLAUDE.md solo lo importa o lo referencia | Una sola verdad | Verificar que cada agente lo lea (Codex sí, por defecto [H, E14]; para Claude Code y Gemini hay que confirmar cómo se configura ⚠️) |
| b. Un archivo por agente | Cada uno optimizado | Se desincronizan |

**D-IA4. Revisión de PRs**

| Opción | Pros | Contras | Costo |
|---|---|---|---|
| a. Solo tú, con lista corta | Control | Cuello de botella | $0 |
| b. Revisión automática + tú en cambios de riesgo | Escala | Hay que definir "riesgo" | $0–30 USD al mes |
| c. Dos revisores automáticos | Más cobertura | Ruido; costo; **fue un exceso de NewHubly** | Doble |

**D-IA5. Límite de uso de IA por agencia**

| Opción | Pros | Contras |
|---|---|---|
| a. Incluido sin límite visible, con tope interno de seguridad | Simple para el cliente | Riesgo de abuso |
| b. Cuota mensual por plan | Predecible | Fricción |
| c. Créditos de pago extra | Ingreso adicional | Complejo de explicar |

**D-IA6. Modelo para textos de marca:** Haiku / Sonnet / Opus o mixto. Criterio: resultado en evals con tus datos, no el precio por sí solo.

**D-IA7. Pstack u otro paquete de skills**

| Opción | Pros | Contras |
|---|---|---|
| a. Instalar pstack completo | Probado por su autora | 22 playbooks y ~35 skills: riesgo de exceso de proceso |
| b. Adoptar 2–3 skills o principios | Proporcional | Hay que elegir |
| c. Skills propias, solo cuando se repita una tarea | Mínimo | Más lento al inicio |

**D-IA8. Agentes en segundo plano** (al final del día, programados o "siempre corriendo")

| Opción | Pros | Contras |
|---|---|---|
| a. No por ahora | Sin riesgo | Pierdes tiempo muerto |
| b. Solo tareas de lectura (investigación, triage), como Hashimoto | Bajo riesgo | Beneficio moderado |
| c. Tareas que abren PRs (limpieza de slop) | Recolección de basura continua | Más revisión; necesita CI confiable |

**D-IA9. Herramientas de observabilidad y flags**

| Opción | Pros | Contras |
|---|---|---|
| a. PostHog para analítica, flags, errores y observabilidad de IA | Un proveedor; nivel gratuito amplio | Más dependencia de uno |
| b. Sentry + PostHog | Sentry es más fuerte en errores | Dos proveedores |
| c. Nada hasta tener usuarios | $0 | Vuelas a ciegas en el lanzamiento |

---

## 5. Propuesta de "forma de trabajo v0" (para tu revisión)

> Es una propuesta concreta para que la critiques, no algo decidido. Todo lo que dice "opción" depende de las decisiones de la sección 4 y de D12–D19.

### 5.1 Archivos de contexto

| Archivo | Tamaño máximo | Contenido | Lo que **no** lleva |
|---|---|---|---|
| `AGENTS.md` | ~100 líneas | Qué es Hubly en 3 líneas; comandos exactos (instalar, pruebas, typecheck, lint, verificación); reglas que todavía no son chequeos; mapa de `docs/`; zonas de riesgo que exigen revisión humana | Descripción de la arquitectura, agentes con nombre, procesos largos, historia del proyecto |
| `CLAUDE.md` | Unas líneas | Importar o remitir a AGENTS.md (según D-IA3) | Contenido duplicado |
| `docs/` | 1–2 páginas por documento | PRD, glosario, ciclo de vida de la pieza, ADRs, RFC del núcleo | — |
| `.claude/skills/verify/` (u otra carpeta según agente) | 1 skill | Cómo verificar de punta a punta: sembrar datos → crear pieza → aprobar → publicar en Zernio de prueba → confirmar estado | Más skills hasta que una tarea se repita 3 veces |

**Regla de mantenimiento:** cada línea de AGENTS.md se revisa una vez al mes con tres preguntas (inspiradas en el prompt de Tan [3, E8]). ¿Lo dice el código? Se borra. ¿Se puede hacer cumplir con una máquina? Se convierte en chequeo y se borra. ¿Es juicio? Se queda.

### 5.2 Reglas de CI (de menos a más)

| Orden | Chequeo | Por qué |
|---|---|---|
| 1 | TypeScript estricto sin errores | 3.5 |
| 2 | Lint con reglas propias del proyecto | P1 |
| 3 | Pruebas unitarias de la lógica de estados (pieza, aprobación, webhooks) | P2 |
| 4 | **Prueba de aislamiento entre agencias** | El riesgo n.º 1 de Hubly |
| 5 | Prueba estructural de fronteras (por ejemplo, UI no importa la capa de datos; solo el adaptador habla con Zernio) | OpenAI [H, E13] |
| 6 | Escaneo de secretos y de dependencias nuevas | 3.7 |
| 7 | Que no baje el número de pruebas ni aparezcan `.skip` sin justificar | Señal de desvío de Beck [3, E24] |
| 8 | Prueba de punta a punta del flujo central (cuando exista) | P2 |

Tope de tiempo para toda la CI: **menos de 5 minutos** [O, mía]. Si tarda más, el agente y tú dejan de usarla.

### 5.3 Flujo de PR

1. **Tarea pequeña** con resultado verificable, escrita en 2–5 líneas.
2. **Plan corto** solo si toca una zona de riesgo (auth, tenancy, pagos, migraciones, Zernio).
3. **El agente trabaja en una rama** (worktree si hay más de una tarea a la vez).
4. **El agente corre la verificación local** y pega la evidencia en el PR (salida de pruebas, captura).
5. **CI** (5.2).
6. **Revisión** según D-IA4. Si toca una zona de riesgo, revisas tú a mano siempre.
7. **Merge** a `main` y despliegue. Cada PR se puede revertir solo.
8. **Si corregiste algo dos veces**, abres una tarea para volverlo chequeo (P1).

### 5.4 Uso de agentes

| Fase | Agentes en paralelo | Autonomía | Condición para pasar a la siguiente |
|---|---|---|---|
| **0. Confianza** | 1 | Tú apruebas cada PR | La CI atrapa sola los errores que más corriges |
| **1. Paralelo controlado** | 2–3 en worktrees, en tareas independientes | Tú revisas solo zonas de riesgo | Tasa de reversión estable y baja durante unas semanas |
| **2. Segundo plano** | + tareas programadas de lectura o limpieza | Las limpiezas pequeñas pueden fusionarse con CI verde | Lo decides tú (D-IA8) |

### 5.5 Medición semanal (5 minutos)

- PRs fusionados y PRs revertidos (tasa de reversión).
- Hotfixes en producción (aproximación al retrabajo de DORA).
- Correcciones repetidas que todavía no son chequeos.
- Tiempo de CI.

---

## 6. Antipatrones a evitar

| Antipatrón | Visto en | Señal | Alternativa | Fuente |
|---|---|---|---|---|
| **Agentes con nombre y roles teatrales** | NewHubly | Más tiempo coordinando agentes que construyendo | Un agente, tareas pequeñas; sub-agentes solo si mejoran un resultado | P6, [H, E10, E11] |
| **Doble revisión automática** | NewHubly | Comentarios que se contradicen; ruido | Una revisión automática + tú en riesgo | [3, E9] |
| **AGENTS.md enciclopédico** | NewHubly; OpenAI lo probó y lo descartó | Archivo de cientos de líneas; reglas en mayúsculas | Mapa de ~100 líneas + chequeos | [H, E13, E10] |
| **"Corrections as Code" convertido en más documentos** | ADR 0016 de NewHubly [O, mía] | ADRs sobre cómo corregir, en vez de reglas de lint | La corrección **es** el lint o la prueba, no un documento sobre ella | P1 |
| **Rediseños constantes** | NewHubly | Cambios visuales que nadie pidió | Congelar el sistema de diseño con un ADR (D19) | fundamentos v2 |
| **Módulos secundarios antes del núcleo** | NewHubly | Reportes, anuncios o chat antes de publicar | Primera demo que publique de verdad | fundamentos v2 |
| **Cambiar de stack a mitad de camino** | NewHubly | "El otro stack sería mejor" | Criterios de revisión escritos de antemano en el ADR | fundamentos v2 |
| **Paralelizar antes de confiar** | Común | Muchos PRs, muchas reversiones | Fase 0 de 5.4 | P5 |
| **Medir volumen (PRs por día, líneas)** | Común | Celebrar cifras sin ver reversiones | Tasa de reversión y retrabajo | P15 |
| **"All tests pass" sin evidencia** | Común | El agente dice que funciona sin haberlo probado | Pedir salida y captura en el PR | [H, E10, E20] |
| **Pruebas borradas o saltadas por el agente** | Beck | Baja el número de pruebas | Chequeo de CI (5.2, regla 7) | [3, E24] |
| **Spec-driven para todo** | Böckeler | Más markdown que código | Plan solo en riesgo | [H, E15] |
| **Instalar paquetes sugeridos sin revisar** | Estudios de slopsquatting | Dependencias nuevas que nadie conoce | Revisar cada dependencia nueva | [H, E61] |
| **Nivel gratuito de API con datos de clientes** | Términos de Gemini | Llave gratuita en producción | Solo niveles de pago con no-entrenamiento | [H, E73] |
| **Copiar el proceso de un equipo de 200 personas** | Cifras de Grok Bot | "Si ellos hacen 11,000 PRs…" | Ajustar a una persona; tomar principios, no volumen | 3.1 |

---

## 7. Limitaciones

- No pude leer el artículo de X "The Complete Guide to pstack Pt. 1" (error 402) ni las publicaciones de X de Lauren Tan. Lo que viene de ellas está marcado [3].
- No pude abrir el ensayo original de Kent Beck (el dominio no resolvía). Lo cito de su página de resúmenes y de terceros.
- No capturé los precios de ChatGPT ni de Cursor.
- La lista oficial completa de las siete capacidades DORA para IA no apareció en una sola fuente ⚠️.
- La cifra de "94% de errores de compilación son de tipos" no la pude confirmar.
- Los cálculos de costo de IA usan supuestos propios.
- Los números de productividad de proveedores y de charlas son autorreportados.
- No usé material de ingeniería inversa.

---

## 8. Fuentes

### Lauren Tan (@poteto)
- **[E1]** pstack, README (primaria, MIT): https://github.com/cursor/plugins/tree/main/pstack
- **[E2]** Perfil de GitHub (primaria): https://github.com/poteto
- **[E3]** AI Engineer — perfil y charla "All Code Is Slop (Except Mine)" (resumen de la conferencia) [3]: https://ai.engineer/speakers/lauren-tan · https://ai.engineer/talks/O_zcc6Xl12g-all-code-is-slop-except-mine · Video: https://www.youtube.com/watch?v=O_zcc6Xl12g
- **[E4]** Y Combinator — "Grok Bot Teammates in 7 Weeks with Lauren Tan and Roman Ugarte" (post con transcripción automática): https://www.linkedin.com/posts/y-combinator_at-spacex-super-intelligence-lauren-tan-activity-7527402013094084608-uGzl
- **[E5]** Redreamality — "Trust First, Then Parallel" [3]: https://redreamality.com/blog/lauren-tan-poteto-trust-before-parallel/ · Video con ese título: https://www.youtube.com/watch?v=VbXy9H2_jzI
- **[E6]** Paul Kuo — "Turning Agent Mistakes into Checks" [3]: https://paulkuo.tw/en/articles/agent-mistakes-into-checks/
- **[E7]** Hexis — "All Code Is Slop (Except Mine)" [3]: https://hexis.ltd/en/articles/all-code-is-slop
- **[E8]** MindPattern — prompt de poda de AGENTS.md [3]: https://mindpattern.ai/s/2026-12-06-poteto-s-prompt-tells-coding-agents-to-turn-agent-facing-prose-into-lints-types-and-t · Publicación original en X (no leída): https://x.com/poteto/status/2128595523787431957
- **[E9]** Resumen del episodio de Light Cone [3]: https://www.ai.joaoqueiros.com/blog/lauren-tan-roman-ugarte-rise-ai-coworkers-lightcone
- Artículo en X no leído (402): https://x.com/poteto/article/2094457600259842065

### Anthropic y OpenAI
- **[E10]** Claude Code — Best practices: https://code.claude.com/docs/en/best-practices
- **[E11]** Anthropic — Building effective agents (dic 2024) 🕰️: https://www.anthropic.com/engineering/building-effective-agents
- **[E12]** Anthropic — Effective context engineering for AI agents (sep 2025): https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
- **[E13]** OpenAI — Harness engineering: leveraging Codex in an agent-first world (feb 2026) [P]: https://openai.com/index/harness-engineering/
- **[E14]** Codex — AGENTS.md: https://learn.chatgpt.com/docs/agent-configuration/agents-md (antes https://developers.openai.com/codex/guides/agents-md)

### Metodologías
- **[E15]** Birgitta Böckeler (martinfowler.com) — Understanding Spec-Driven Development: Kiro, spec-kit, and Tessl (oct 2025): https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html
- **[E16]** GitHub Spec Kit [P]: https://github.com/github/spec-kit

### Otras voces
- **[E20]** Simon Willison — Vibe engineering (oct 2025): https://simonwillison.net/2025/Oct/7/vibe-engineering/
- **[E21]** Simon Willison — The lethal trifecta for AI agents (jun 2025): https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/
- **[E22b]** Simon Willison — etiqueta coding-agents (incluye "External sandboxes for coding agents", nov 2026): https://simonwillison.net/tags/coding-agents/
- **[E22]** Harper Reed — My LLM codegen workflow atm (feb 2025) 🕰️: https://harper.blog/2025/02/16/my-llm-codegen-workflow-atm/
- **[E23]** Addy Osmani — My LLM coding workflow going into 2026: https://addyosmani.com/blog/ai-coding-workflow/
- **[E24]** Kent Beck — Augmented Coding: Beyond the Vibes (original no accesible; resumen en su sitio y terceros): https://tidyfirst.substack.com/p/augmented-coding-beyond-the-vibes · https://www.kentbeck.com/summaries/augmented-coding-beyond-the-vibes/ · [3] https://signals.aktagon.com/articles/2025/09/augmented-coding-beyond-the-vibes/
- **[E30]** Mitchell Hashimoto — My AI Adoption Journey (feb 2026): https://mitchellh.com/writing/my-ai-adoption-journey
- **[E31]** Chip Huyen — Agents (ene 2025): https://huyenchip.com/2025/01/07/agents.html
- **[E32]** Ghostty — AI_POLICY.md: https://github.com/ghostty-org/ghostty/blob/main/AI_POLICY.md
- **[E40]** The Pragmatic Engineer — How Anthropic builds software in 2026 (nov 2026) [3]: https://newsletter.pragmaticengineer.com/p/how-anthropic-builds-software-in
- **[E41]** The Pragmatic Engineer — Software engineering after code becomes cheap, con Satya Nadella (nov 2026) [3]: https://newsletter.pragmaticengineer.com/p/software-engineering-after-code-becomes
- **[E41b]** The Pragmatic Engineer — How Ramp builds with AI (dic 2026) [3]: https://newsletter.pragmaticengineer.com/p/how-ramp-builds-with-ai
- **[E42]** METR — Early-2025 AI experienced OS dev study (jul 2025) 🕰️: https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/
- **[E43]** METR — Uplift update (feb 2026): https://metr.org/blog/2026-02-24-uplift-update/

### Stacks y medición
- **[E50]** GitHub Octoverse 2025 — "AI leads TypeScript to #1": https://github.blog/news-insights/octoverse/octoverse-a-new-developer-joins-github-every-second-as-ai-leads-typescript-to-1/
- **[E51]** GitHub — TypeScript's rise in the AI era, con Anders Hejlsberg [P]: https://github.blog/company/typescripts-rise-in-the-ai-era-insights-from-lead-architect-anders-hejlsberg/
- **[E52]** Mündler et al. — Type-Constrained Code Generation with Language Models (2025): https://arxiv.org/abs/2504.09246
- **[E54]** DORA — AI Capabilities Model (2025): https://dora.dev/ai/capabilities-model/report/ · Google Cloud: https://cloud.google.com/blog/products/ai-machine-learning/introducing-doras-inaugural-ai-capabilities-model · 2025 State of AI-assisted Software Development: https://dora.dev/dora-report-2025/
- **[E55]** DORA — Métricas (incluye tasa de retrabajo por despliegue; actualizado ene 2026): https://dora.dev/guides/dora-metrics/

### Seguridad
- **[E60]** OWASP Top 10 for LLM Applications 2026 (análisis CSA): https://cloudsecurityalliance.org/articles/the-owasp-top-10-for-llm-applications-2026-what-changed-and-why-it-matters · Check Point: https://blog.checkpoint.com/ai-security/reading-the-signals-in-the-owasp-llm-top-10-2026/
- **[E61]** Spracklen et al. — We Have a Package for You! (USENIX Security 2025): https://www.usenix.org/conference/usenixsecurity25/presentation/spracklen
- **[E62]** Socket — Slopsquatting targets across frontier LLMs (2026, sin revisión de pares) [P]: https://socket.dev/blog/slopsquatting-targets-across-frontier-llms
- **[E63]** Socket — Shai-Hulud (glosario y oleadas) [P]: https://socket.dev/glossary/shai-hulud
- **[E64]** GitHub — Our plan for a more secure npm supply chain: https://github.blog/security/supply-chain-security/our-plan-for-a-more-secure-npm-supply-chain/

### IA en el producto
- **[E70]** Hamel Husain — Evals FAQ (sep–nov 2026): https://hamel.dev/blog/posts/evals-faq/
- **[E71]** Anthropic — Commercial Terms: https://www.anthropic.com/legal/commercial-terms · Retención de datos de la API: https://platform.claude.com/docs/en/manage-claude/api-and-data-retention
- **[E72]** OpenAI — Your data: https://developers.openai.com/api/docs/guides/your-data
- **[E73]** Google — Términos de la API de Gemini (mar 2026): https://aistudio.google.com/docs/terms
- **[E74]** Anthropic — Precios: https://platform.claude.com/docs/en/about-claude/pricing
- **[E75]** Anthropic — Prompt caching: https://platform.claude.com/docs/en/build-with-claude/prompt-caching

### Herramientas
- **[E80]** Claude — Precios: https://claude.com/pricing
- **[E81]** ChatGPT — Precios: https://chatgpt.com/pricing
- **[E82]** Google — Cuotas de Gemini Code Assist: https://docs.cloud.google.com/gemini/docs/quotas · Gemini CLI: https://github.com/google-gemini/gemini-cli
- **[E83]** GitHub Copilot — Planes: https://github.com/features/copilot/plans
- **[E84]** T3 Code: https://t3.codes · https://github.com/pingdotgg/t3code
- **[E85]** CodeRabbit — Precios: https://www.coderabbit.ai/pricing
- **[E86]** Greptile — Precios: https://www.greptile.com/pricing
- **[E87]** Sentry — Precios: https://sentry.io/pricing/
- **[E88]** PostHog — Precios: https://posthog.com/pricing
- **[E89]** GrowthBook — Precios: https://www.growthbook.io/pricing
- **[E90]** Socket — Precios: https://socket.dev/pricing
- **[E91]** GitHub — Acerca del escaneo de secretos: https://docs.github.com/en/code-security/secret-scanning/introduction/about-secret-scanning
