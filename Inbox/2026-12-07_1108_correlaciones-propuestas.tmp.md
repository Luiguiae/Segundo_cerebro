# Correlaciones propuestas — 2026-12-07 11:08 UTC

Generado por `Jarvis, busca correlaciones` (mejora-011, rutina cloud semanal). Candidatos
seleccionados por tags compartidos (mención cruzada literal agotada — 0 hits exactos desde
2026-10-26, reconfirmado de nuevo en esta corrida sobre los 100 conceptos activos). 20
candidatos evaluados con autocrítica adversarial de 2 preguntas, **9 sobrevivientes**, 11
descartados. Detalle de descartes al final del archivo.

Ninguna de estas correlaciones se escribe directo en `Correlaciones/`. Luigui debe revisarlas
con `Jarvis, revisa propuestas pendientes` y aprobarlas explícitamente antes de que entren al vault.

---

## 1. El arnés exige que codifiques la regla — el moat del gusto vive exactamente en lo que todavía no es regla

**Par:** `arnes-del-agente` × `el-moat-del-gusto`

**Señales:** 3 tags compartidos (`criterio`, `diseño`, `ia`) — familias distintas (`agencia-ia` / `transicion-ia`), sin conexión previa en `relacionado` ni mención cruzada en los cuerpos.

**Justificación de la tensión real (1 línea):** `arnes-del-agente` exige que todo lo que antes era juicio implícito se externalice como regla explícita e interpretable por una máquina; `el-moat-del-gusto` sostiene que lo único que todavía diferencia al diseñador no es el criterio articulable sino la agencia para defender lo que no cabe en un patrón — justo lo que un arnés, por diseño, no puede codificar.

```yaml
---
titulo: "El arnés exige que codifiques la regla — el moat del gusto vive exactamente en lo que todavía no es regla"
tipo: correlacion
conceptos: [arnes-del-agente, el-moat-del-gusto]
fecha: 2026-12-07
tags: [criterio, diseño, ia, agentes, tension]
estado: borrador
---
```

# El arnés exige que codifiques la regla — el moat del gusto vive exactamente en lo que todavía no es regla

## La tensión

`arnes-del-agente` plantea que cuando el producto es un agente, el trabajo de diseño central deja de ser la pantalla y se vuelve el arnés: el sistema de reglas, permisos y guardrails que responde explícitamente qué puede hacer el agente, qué nunca puede hacer, y cuándo debe confirmar. La externalización es el punto — "cuando no puedes comunicar una restricción con un botón deshabilitado, tienes que articularla como regla". `el-moat-del-gusto` argumenta lo contrario sobre dónde vive el valor humano irreducible: no es el gusto como percepción ni como criterio articulable — eso ya lo iguala la IA, que aprende de los mismos referentes que el diseñador — sino la agencia, "la voluntad de defender trabajo que incomoda, que no optimiza para el aplauso inmediato, que apuesta por reconfigurar cultura en lugar de confirmarla".

## El insight no obvio

Leídos por separado, ambos hablan de "criterio en la era de la IA" y parecen compatibles — casi la misma idea con vocabulario distinto. Juntos exponen una contradicción de mecanismo, no de vocabulario: el arnés solo puede proteger lo que es capaz de formular como regla verificable (qué puede hacer, cuándo confirma, qué nunca ejecuta). El moat del gusto depende estructuralmente de que el criterio que lo sostiene *no* se agote en reglas — la agencia que Felix Lee y Julie Zhuo describen es precisamente la capacidad de romper el patrón dominante, no de seguir una regla mejor calibrada. Un diseñador que pasa su tiempo de criterio a especificar el arnés del agente está, por definición, convirtiendo juicio en regla — exactamente el movimiento que, según el moat del gusto, vacía el único activo que todavía lo diferencia. El arnés no es un espacio neutral donde el gusto se aplica: es un mecanismo que consume el mismo material (criterio no formalizado) que el moat del gusto necesita para seguir existiendo.

## El límite

Ninguno de los dos conceptos es falso dentro de su alcance — compiten por el mismo recurso, no se contradicen en abstracto. El arnés es indispensable en productos donde el agente opera con consecuencias reales (acciones irreversibles, datos sensibles): ahí, la regla explícita no es opcional. El moat del gusto aplica con más fuerza en decisiones de dirección y posicionamiento, no en la capa operativa de permisos. La tensión es más aguda específicamente para el rol híbrido — el diseñador-constructor que diseña el arnés de su propio producto: cada hora que pasa articulando reglas es una hora que no pasa ejerciendo (o entrenando) la agencia que, según el segundo concepto, es lo único que no se puede delegar.

---

## 2. La fábrica oscura concentra el juicio en la spec — pero nadie está practicando el juicio que esa spec necesitará mañana

**Par:** `autoautomatizacion-del-disenador` × `fabrica-oscura-de-software`

**Señales:** 3 tags compartidos (`automatizacion`, `criterio`, `ia`) — familias distintas (`epistemologia-practica` / `agencia-ia`), sin conexión previa en `relacionado` ni mención cruzada en los cuerpos.

**Justificación de la tensión real (1 línea):** `fabrica-oscura-de-software` afirma que la fábrica oscura "no elimina el juicio humano — lo concentra" en la spec; `autoautomatizacion-del-disenador` documenta que delegar también el pensamiento (no solo la ejecución) es precisamente el mecanismo que impide que ese juicio siga desarrollándose — lo que deja sin respuesta de dónde sale el criterio para escribir la próxima spec cuando la actual ya no alcance.

```yaml
---
titulo: "La fábrica oscura concentra el juicio en la spec — pero nadie está practicando el juicio que esa spec necesitará mañana"
tipo: correlacion
conceptos: [autoautomatizacion-del-disenador, fabrica-oscura-de-software]
fecha: 2026-12-07
tags: [ia, automatizacion, criterio, agentes, tension]
estado: borrador
---
```

# La fábrica oscura concentra el juicio en la spec — pero nadie está practicando el juicio que esa spec necesitará mañana

## La tensión

`fabrica-oscura-de-software` describe el pipeline donde specs entran y software sale sin que ningún humano escriba ni revise código — y defiende que esto no elimina el juicio humano, lo concentra: "la especificación y los escenarios son los únicos artefactos que no genera el agente... la destilación de comprensión del problema, criterio de calidad, y modelo mental del sistema". `autoautomatizacion-del-disenador` documenta, con el estudio HBS/BCG de 244 consultores, que el grupo que delega no solo la ejecución sino también el pensamiento (los "Autoautomatizadores") es el único de los tres modos estudiados que no desarrolla ninguna habilidad nueva — ni de dominio ni de IA — mientras los "Centauros", que alternan entre delegar y pensar, sí fortalecen su expertise.

## El insight no obvio

Leídos por separado, parecen operar en capas distintas: uno es organizacional (cómo se estructura un pipeline de software), el otro es individual (cómo un profesional pierde habilidad por sobredelegación). Juntos revelan una grieta en la premisa central de la fábrica oscura. El argumento de que "el juicio se concentra en la spec" asume que existe, de manera continua, alguien capaz de escribir specs con criterio calibrado — y ese criterio, según `autoautomatizacion-del-disenador`, no es un activo estático: se construye o se atrofia según cuánto "thinking" sigue ejerciendo la persona, no solo cuánto "doing" delega. Una organización que opera en modo fábrica oscura durante meses o años está, por construcción, reduciendo las oportunidades de que alguien practique el tipo exacto de juicio que escribir una buena spec requiere — exploración, corrección, fricción con el problema real. El riesgo no es que la spec de hoy sea mala: es que la fábrica oscura, al madurar, elimina silenciosamente el mecanismo que generaba specs cada vez mejores, dejando a la organización con criterio congelado en el nivel que tenía cuando empezó a automatizar también el pensamiento — exactamente el patrón de los Autoautomatizadores, pero a escala organizacional y con mayor costo porque el error no se nota turno a turno sino cuando el dominio cambia y la spec ya no alcanza.

## El límite

La fábrica oscura de StrongDM es reciente (desde mediados de 2025) y opera con tres ingenieros que, presumiblemente, acumularon el criterio que hoy aplican en las specs *antes* de automatizar el pensamiento — son Centauros convertidos en escritores de specs, no Autoautomatizadores desde el día uno. La tensión descrita aquí es sobre la trayectoria, no sobre el estado actual: aplica con fuerza creciente a medida que una organización fábrica-oscura contrata o forma a la siguiente generación de autores de spec sin que estos hayan pasado por el ciclo de fricción-error-corrección que construyó el criterio de la generación anterior. `autoautomatizacion-del-disenador` reconoce explícitamente que delegar el thinking es correcto en exploración descartable — la fábrica oscura podría mitigar el riesgo manteniendo deliberadamente zonas de trabajo con fricción activa para quienes van a escribir specs en el futuro, aunque eso contradiga la lógica de eficiencia que la motiva.

---

## 3. Cuando el estándar que quieres definir caduca en tres meses, "claridad antes de velocidad" necesita redefinir qué es la claridad

**Par:** `claridad-antes-de-velocidad` × `pmf-perecedero`

**Señales:** 3 tags compartidos (`estrategia`, `ia`, `velocidad`) — familias distintas (`epistemologia-practica` / `equipos-impacto`), sin conexión previa en `relacionado` ni mención cruzada en los cuerpos.

**Justificación de la tensión real (1 línea):** `claridad-antes-de-velocidad` asume que el estándar de calidad, una vez definido, es lo bastante durable para justificar el tiempo de definirlo antes de moverse rápido; `pmf-perecedero` documenta que en productos AI-native ese estándar (el PMF mismo) se vuelve obsoleto cada trimestre — por lo que la claridad que tardas en construir puede caducar antes de que termines de construirla.

```yaml
---
titulo: "Cuando el estándar que quieres definir caduca en tres meses, \"claridad antes de velocidad\" necesita redefinir qué es la claridad"
tipo: correlacion
conceptos: [claridad-antes-de-velocidad, pmf-perecedero]
fecha: 2026-12-07
tags: [estrategia, velocidad, ia, producto, tension]
estado: borrador
---
```

# Cuando el estándar que quieres definir caduca en tres meses, "claridad antes de velocidad" necesita redefinir qué es la claridad

## La tensión

`claridad-antes-de-velocidad` sostiene que la IA no mejora procesos confusos, los escala — por eso el estándar de calidad debe definirse antes de aplicar velocidad, no después. El spec es "el artefacto de claridad que habilita la velocidad". `pmf-perecedero` documenta el caso Lovable ($200M ARR en menos de un año): el product-market fit, lejos de ser un destino estable que se encuentra una vez y se escala, se redescubre cada tres meses porque el baseline de capacidades de la IA cambia cada trimestre y reconfigura lo que el producto puede prometer. Elena Verna reporta que solo 30-40% de su playbook de crecimiento de 20 años todavía aplica.

## El insight no obvio

Leídos por separado, parecen compatibles sin fricción: uno dice "define el estándar antes de acelerar", el otro dice "el estándar cambia seguido, así que acelera para redefinirlo". Juntos exponen que la premisa oculta de `claridad-antes-de-velocidad` — que vale la pena invertir tiempo en definir claridad porque esa claridad, una vez lograda, sostiene la velocidad que viene después — deja de sostenerse en el régimen que `pmf-perecedero` describe. Si el "resultado final deseado" (el núcleo de lo que pregunta claridad-antes-de-velocidad) es exactamente lo que se vuelve perecedero cada trimestre, entonces el tiempo dedicado a nailar esa claridad compite directamente con el tiempo que queda para re-encontrarla antes de que caduque. La resolución no es elegir un concepto sobre el otro, sino que `pmf-perecedero` redefine el objeto al que debe aplicarse la claridad: no "qué construir" (que decae) sino "qué tan rápido puede la organización re-encontrar qué construir" — el fundamental, dice el propio concepto, ya no es la capacidad del producto sino la capacidad organizacional de ciclo de PMF. Aplicar `claridad-antes-de-velocidad` de forma literal (detenerse a especificar el valor central con precisión antes de construir) en un contexto de PMF perecedero puede producir exactamente el resultado que el concepto quiere evitar: velocidad aplicada sobre una claridad que ya expiró.

## El límite

La tensión es específica a productos AI-native donde la propuesta central depende de capacidades de IA que evolucionan rápido — ambos conceptos reconocen este límite por separado. En dominios donde el valor central no decae (la mayoría del software no-IA), `claridad-antes-de-velocidad` opera sin esta complicación: el estándar definido hoy sigue siendo válido dentro de un año. La resolución que ambos conceptos sugieren, leídos juntos, es que la claridad en contextos de PMF perecedero no es un artefacto (un documento de spec) sino una capacidad (el ciclo organizacional de redescubrimiento) — lo que cambia qué se mide y qué se construye primero, pero no invalida el principio subyacente de que la velocidad sin algún tipo de claridad produce ruido.

---

## 4. El wiki que Karpathy deja diseñar al LLM es el caso que la ingeniería agéntica advierte que no hay que delegar

**Par:** `conocimiento-autoorganizado-por-llm` × `ingenieria-agentica`

**Señales:** 3 tags compartidos (`agentes`, `ia`, `sistemas`) — familias distintas (`sistemas-conocimiento` / `agencia-ia`), sin conexión previa en `relacionado` ni mención cruzada en los cuerpos (ambos citan a Karpathy como fuente, pero en artículos distintos).

**Justificación de la tensión real (1 línea):** `ingenieria-agentica` —también basada en Karpathy— establece que lo único que el humano debe seguir produciendo es la spec/el diseño de las condiciones en que el agente trabaja, porque "no puedes outsourcear la comprensión"; `conocimiento-autoorganizado-por-llm` describe cómo el propio Karpathy delega al LLM exactamente esa capa de diseño (la ontología, la estructura, el schema) en su patrón de LLM Wiki — el mismo autor proponiendo, en contextos distintos, la regla y la excepción que la viola.

```yaml
---
titulo: "El wiki que Karpathy deja diseñar al LLM es el caso que la ingeniería agéntica advierte que no hay que delegar"
tipo: correlacion
conceptos: [conocimiento-autoorganizado-por-llm, ingenieria-agentica]
fecha: 2026-12-07
tags: [ia, agentes, sistemas, conocimiento, tension]
estado: borrador
---
```

# El wiki que Karpathy deja diseñar al LLM es el caso que la ingeniería agéntica advierte que no hay que delegar

## La tensión

`ingenieria-agentica` formaliza el paradigma donde el ingeniero ya no escribe código ni prompts directos — dirige flotas de agentes, diseña specs y criterios de evaluación, y "mantiene comprensión sin producir implementación". La tensión central del concepto es explícita: "puedes outsourcear tu pensamiento, pero no puedes outsourcear tu comprensión" — lo que debe seguir siendo humano es el diseño del sistema que produce el trabajo, no el trabajo mismo. `conocimiento-autoorganizado-por-llm` describe el patrón LLM Wiki de Andrej Karpathy: el LLM no solo ejecuta consultas, también construye y mantiene la estructura del conocimiento — "el LLM es el bibliotecario autónomo" que decide qué es un concepto, cómo se vincula, y cómo se actualiza, sin que el humano diseñe la ontología de antemano.

## El insight no obvio

Leídos por separado, ambos citan a Karpathy en 2026 sobre el mismo tema general (qué debe seguir haciendo el humano cuando los agentes hacen el resto) y parecen coherentes entre sí — es el mismo pensador aplicando su visión en dos contextos. Juntos revelan que el propio Karpathy, al construir el LLM Wiki, cruza la línea que su marco de ingeniería agéntica traza como no-delegable. El esquema de tres capas del LLM Wiki (`raw/`, `wiki/`, `CLAUDE.md`) tiene un `CLAUDE.md` que funciona como spec — pero lo que el LLM Wiki delega no es la ejecución dentro de esa spec: delega el diseño mismo de qué cuenta como una página válida, cómo se categoriza, qué merece ser un concepto. Eso es exactamente la capa que `ingenieria-agentica` reserva al humano ("el ingeniero diseña las condiciones en que los agentes trabajan... ese diseño requiere comprensión que no puede delegarse"). El propio texto de `conocimiento-autoorganizado-por-llm` nombra la tensión con `arquitectura-de-inteligencia` (Jorge Arango) pero no con el marco de ingeniería agéntica del mismo autor que lo originó — la correlación expone que el LLM Wiki no es solo una apuesta distinta sobre gestión de conocimiento: es, medido con la vara que el propio Karpathy estableció meses después en Sequoia Ascent 2026, un caso de sobre-delegación que la ingeniería agéntica identificaría como riesgo, no como innovación.

## El límite

La cronología importa: el Gist de Karpathy es de abril 2026, su charla en Sequoia Ascent es de 2026 también pero el concepto del vault la fecha en junio — es posible que la visión de ingeniería agéntica sea una corrección posterior a la propia experiencia con el LLM Wiki, no una contradicción sincrónica. Además, `conocimiento-autoorganizado-por-llm` ya documenta el límite del LLM Wiki en sus propios términos: "sin un gate de calidad humano en la ingesta, el wiki puede volverse un compendio de información bien estructurada pero no necesariamente correcta o valiosa" — una admisión parcial del mismo riesgo, aunque sin conectarlo explícitamente con el marco de ingeniería agéntica ni con la frase "no puedes outsourcear tu comprensión". La tensión identificada aquí es más aguda en la versión pura del LLM Wiki (ontología 100% delegada) que en implementaciones híbridas donde el humano revisa y corrige la estructura periódicamente — que es, de hecho, lo que la arquitectura de tres capas (`raw/`, `wiki/`, `lint`) permite hacer, aunque Karpathy no lo enfatice como requisito.

---

## 5. El copiloto que nunca mide cuánto tarda en reaccionar no sabe si sigue siendo copiloto o ya es observador

**Par:** `copiloto-de-producto` × `espectro-autonomia-agente`

**Señales:** 3 tags compartidos (`agentes`, `ia`, `roles`) — familias distintas (`equipos-impacto` / `agencia-ia`), sin conexión previa en `relacionado` ni mención cruzada en los cuerpos.

**Justificación de la tensión real (1 línea):** `copiloto-de-producto` asume que el PM/diseñador ocupa de forma estable la posición de navigator — "mantiene el modelo mental del destino mientras el agente ejecuta"; `espectro-autonomia-agente` documenta que la posición real más común es la del "observador performativo": equipos que creen ocupar una posición de control pero en realidad solo observan métricas sin ventana real de intervención — exactamente la pregunta que `copiloto-de-producto` nunca se hace sobre sí mismo.

```yaml
---
titulo: "El copiloto que nunca mide cuánto tarda en reaccionar no sabe si sigue siendo copiloto o ya es observador"
tipo: correlacion
conceptos: [copiloto-de-producto, espectro-autonomia-agente]
fecha: 2026-12-07
tags: [agentes, ia, roles, control, tension]
estado: borrador
---
```

# El copiloto que nunca mide cuánto tarda en reaccionar no sabe si sigue siendo copiloto o ya es observador

## La tensión

`copiloto-de-producto` propone que en equipos con IA el agente ejecuta (piloto) y el PM o diseñador navega (copiloto): "quien sabe cuándo frenar, cuándo hacer pit stop, y cuándo cambiar de ruta". El concepto cita incluso la investigación en aviación sobre over-reliance como advertencia, pero la trata como un riesgo adicional, no como la pregunta central. `espectro-autonomia-agente` define cinco posiciones posibles (operador, colaborador, consultor, aprobador, observador) y documenta, citando investigación de Anthropic, "la trampa del observador performativo": equipos que reportan tener humanos "en el loop" cuando en realidad están en posición de observador sin capacidad real de intervención — el indicador es si la ventana de veto es menor al tiempo necesario para comprender el output.

## El insight no obvio

Leídos por separado, parecen complementarios sin fricción: uno da una metáfora útil (copiloto) para el rol humano, el otro da una taxonomía más granular de ese mismo rol. Juntos revelan que "copiloto" no es, por sí sola, una posición verificable en el espectro de cinco niveles — es una etiqueta que podría describir honestamente a un colaborador o aprobador, o podría ser el nombre cómodo que un equipo le da a lo que en la práctica es un observador. `copiloto-de-producto` nunca especifica el mecanismo de verificación: no dice cuánto tiempo tiene el PM para revisar antes de que el agente ejecute, ni qué pasa si la velocidad del agente supera la velocidad de comprensión del copiloto — justo el indicador que `espectro-autonomia-agente` propone como prueba objetiva. La metáfora del copiloto, al ser atractiva y aspiracional, puede funcionar exactamente como la "interfaz de aprobador" que Anthropic Research describe: un equipo se siente navegando con autoridad mientras en realidad solo observa el resultado una vez que ya ocurrió, porque la cadencia del agente (medida en PRs por hora, no en reuniones) excede la cadencia a la que un humano puede mantener el modelo mental completo que el copiloto, por definición, debe sostener.

## El límite

`copiloto-de-producto` sí reconoce el riesgo de "over-reliance" de forma explícita, citando el marco de EASA (recomendaciones, no directivas; autoridad final del humano) — no es un concepto ingenuo sobre el tema. La diferencia es de rigor diagnóstico: EASA y la aviación dan un marco binario (autoridad humana retenida o no), mientras `espectro-autonomia-agente` da una prueba operacional específica (la ventana de veto vs. el tiempo de comprensión) que `copiloto-de-producto` podría adoptar directamente para auto-diagnosticar en qué posición real está operando un equipo en un momento dado. La tensión es más aguda en sistemas de alta velocidad de generación (agentes de código, equipos AI-native pequeños) y menos aguda en contextos donde el ritmo de decisión del agente ya está limitado por aprobaciones regulatorias o humanas obligatorias — ahí, "copiloto" y "aprobador" convergen de forma más natural.

---

## 6. El checkpoint confía en que el output se vea mal cuando está mal — la corrupción silenciosa demuestra que no es así

**Par:** `corrupcion-silenciosa-por-delegacion` × `ux-checkpoints`

**Señales:** 3 tags compartidos (`agentes`, `confianza`, `control`) — familias distintas (`velocidad-output` / `agencia-ia`), sin conexión previa en `relacionado` ni mención cruzada en los cuerpos.

**Justificación de la tensión real (1 línea):** `ux-checkpoints` propone la fricción deliberada (pausas de validación) como el mecanismo que mantiene al humano en control; `corrupcion-silenciosa-por-delegacion` documenta, con datos de Microsoft Research, que la degradación por delegación produce "documentos que se ven correctos y no lo son" — exactamente el escenario donde un checkpoint, al depender de que el humano detecte el problema mirando el resultado, falla de forma sistemática.

```yaml
---
titulo: "El checkpoint confía en que el output se vea mal cuando está mal — la corrupción silenciosa demuestra que no es así"
tipo: correlacion
conceptos: [corrupcion-silenciosa-por-delegacion, ux-checkpoints]
fecha: 2026-12-07
tags: [agentes, confianza, control, ia, tension]
estado: borrador
---
```

# El checkpoint confía en que el output se vea mal cuando está mal — la corrupción silenciosa demuestra que no es así

## La tensión

`ux-checkpoints` propone que la fricción deliberada —pausas explícitas donde el agente espera validación humana— es la arquitectura que hace confiable el flujo agéntico, cumpliendo tres funciones: control, transparencia y consistencia. El criterio de calidad es que el checkpoint debe sentirse como "una oportunidad para el usuario — para orientar, confirmar, corregir". `corrupcion-silenciosa-por-delegacion` documenta, con el benchmark DELEGATE-52 de Microsoft Research (19 LLMs, 52 dominios, documentos reales), que la degradación por delegación continua es dispersa pero severa, y que "el desempeño tras 2 interacciones no predice el desempeño a 20 interacciones" — las revisiones cortas subestiman la severidad real porque el documento sigue viéndose correcto mientras se corrompe por debajo de la superficie.

## El insight no obvio

Leídos por separado, parecen alineados sin tensión: uno propone el mecanismo de control, el otro documenta el riesgo que ese mecanismo debería mitigar — checkpoints más frecuentes resolverían el problema, en apariencia. Juntos revelan que el mecanismo de checkpoint, tal como `ux-checkpoints` lo diseña, depende de un supuesto que `corrupcion-silenciosa-por-delegacion` refuta directamente con datos: que un humano revisando el output en el momento del checkpoint puede detectar si algo está mal. El hallazgo central del benchmark DELEGATE-52 es justamente que la corrupción no se ve — produce documentos que parecen correctos porque los errores son dispersos y se acumulan sobre un estado base ya corrompido, no sobre el original. Un checkpoint que compara "¿este output se ve bien?" en lugar de "¿este output coincide con el estado real del documento original?" va a aprobar exactamente el tipo de degradación que el benchmark mide. Las tres funciones que `ux-checkpoints` atribuye al checkpoint —control, transparencia, consistencia— asumen que la transparencia expuesta (el razonamiento del agente "en términos humanos") es suficiente para que el humano juzgue correctamente; el mecanismo de corrupción silenciosa opera precisamente por debajo de ese nivel de transparencia, en los detalles acumulados que ningún resumen de razonamiento captura turno a turno.

## El límite

`corrupcion-silenciosa-por-delegacion` mide un escenario de edición en modo relay simulado, sin humano activo en el loop — su propio texto reconoce que "un usuario atento puede detectar errores antes de que se acumulen" en la práctica real. La tensión identificada aquí no invalida el checkpoint como mecanismo, sino que exige una condición adicional que ninguno de los dos conceptos especifica hoy: el checkpoint debe comparar contra el estado original o contra una representación verificable de intención (como los "escenarios" ocultos de la fábrica oscura, no mencionados aquí pero del mismo dominio), no contra el estado del turno anterior — porque comparar contra el turno anterior hereda la corrupción ya acumulada como línea base aceptada. Sin ese rediseño, checkpoints frecuentes pueden dar una falsa sensación de seguridad mayor que no tener checkpoints, precisamente porque generan la apariencia de control activo sobre un proceso que sigue degradándose de forma invisible.

---

## 7. El moat de fricción no solo colapsa — puede convertirse en una negociación agente-contra-agente para defenderlo

**Par:** `costo-marginal-cero-como-disruptor` × `las-tres-caras-del-producto-agentico`

**Señales:** 3 tags compartidos (`agentes`, `estrategia`, `ia`) — familias distintas (`transicion-ia` / `agencia-ia`), sin conexión previa en `relacionado` ni mención cruzada en los cuerpos.

**Justificación de la tensión real (1 línea):** `costo-marginal-cero-como-disruptor` asume que la fricción de proceso simplemente colapsa cuando el agente del usuario puede ejecutar la comparación y el cambio automáticamente; `las-tres-caras-del-producto-agentico` describe una tercera cara —agente contra agente, "propone alternativas, aplica estrategia comercial"— que le da al negocio defensor una palanca activa que el primer concepto no considera: no absorber el colapso, sino negociarlo en tiempo real contra el agente que viene a disolver la fricción.

```yaml
---
titulo: "El moat de fricción no solo colapsa — puede convertirse en una negociación agente-contra-agente para defenderlo"
tipo: correlacion
conceptos: [costo-marginal-cero-como-disruptor, las-tres-caras-del-producto-agentico]
fecha: 2026-12-07
tags: [agentes, estrategia, ia, producto, tension]
estado: borrador
---
```

# El moat de fricción no solo colapsa — puede convertirse en una negociación agente-contra-agente para defenderlo

## La tensión

`costo-marginal-cero-como-disruptor` argumenta que los moats construidos sobre fricción de proceso —el costo y la complejidad de cambiar de proveedor— colapsan cuando un agente puede ejecutar la comparación y el cambio en nombre del usuario, en tiempo real, sin que el usuario tenga que hacer el trabajo difícil. El ejemplo del banco es directo: "cuando un agente puede ejecutar esa comparación y ese movimiento automáticamente... el moat basado en fricción desaparece en horas". `las-tres-caras-del-producto-agentico` describe una tercera cara del producto agéntico donde "tu producto tiene su propio representante que negocia en tiempo real con el agente del usuario: propone alternativas, aplica estrategia comercial, prioriza stock" — la interacción deja de ser humano-sistema y se vuelve máquina-máquina con la lógica de negocio incorporada.

## El insight no obvio

Leídos por separado, parecen describir el mismo fenómeno desde ángulos compatibles: uno documenta la amenaza, el otro describe una de las formas que puede tomar el producto agéntico. Juntos revelan que `costo-marginal-cero-como-disruptor` describe el colapso del moat como un hecho consumado y pasivo —la fricción "desaparece en horas"— sin considerar que el negocio defensor también tiene acceso a agentes, y que la Cara 3 le ofrece exactamente la palanca para no absorber el colapso sino disputarlo activamente. Si el agente del usuario llega a comparar tasas y ejecutar el cambio, el agente representante del banco (Cara 3) puede, en el mismo instante, contraofertar, señalar fricciones reales u ocultas, o negociar condiciones que el agente del usuario no anticipaba. El moat no se disuelve limpiamente: se transforma de "fricción de proceso estática" en "resultado de una negociación dinámica entre agentes con objetivos opuestos" — un terreno de disputa nuevo que ninguno de los dos conceptos, por separado, nombra. `las-tres-caras` ya advierte que "cuando dos agentes negocian, ¿quién define los límites de esa negociación?" sin conectar esa pregunta con el mecanismo específico de disrupción de moats que `costo-marginal-cero` describe — la correlación muestra que esa pregunta sin respuesta es precisamente donde termina viviendo el valor que el banco está tratando de proteger.

## El límite

`costo-marginal-cero-como-disruptor` ya reconoce que la disrupción no es uniforme — en industrias reguladas, parte de la fricción es obligatoria (KYC, períodos de espera) y no negociable por ningún agente. La defensa vía Cara 3 tampoco es gratuita: requiere que el negocio defensor ya tenga su propio agente representante construido y con autoridad para negociar en tiempo real, lo cual es exactamente la inversión que la mayoría de las organizaciones, según McKinsey (citado en `ia-sin-ecosistema`), todavía no ha hecho. El límite más duro es regulatorio y ético: una negociación agente-contra-agente donde el agente del incumbente usa estrategia comercial para retener a un cliente que un agente neutral identificó como mal servido puede ser exactamente el tipo de manipulación que la regulación de agentes (EU AI Act) busca prevenir — la defensa del moat vía negociación agéntica tiene un techo legal que la fricción de proceso tradicional nunca tuvo que enfrentar.

---

## 8. El +24% de PRs mergeados por el agente de terminal no dice si el cuello de botella se movió o solo se escondió

**Par:** `cuello-de-botella-del-flujo` × `terminal-como-interfaz-optima-para-agentes`

**Señales:** 3 tags compartidos (`agentes`, `criterio`, `ia`) — misma familia (`agencia-ia`), sin conexión previa en `relacionado` ni mención cruzada en los cuerpos.

**Justificación de la tensión real (1 línea):** `terminal-como-interfaz-optima-para-agentes` cita +24% más PRs mergeados y +29.4% de productividad como evidencia del éxito de los agentes de terminal; `cuello-de-botella-del-flujo` ya demostró, con el mismo tipo de métrica en el mismo dominio (GitHub Copilot: +98% de PRs, pero +91% de tiempo de revisión y throughput sin mover), que un aumento de PRs sin datos sobre el paso de revisión es exactamente el patrón de "teatro de capacidad" que el framework advierte no confundir con aceleración real.

```yaml
---
titulo: "El +24% de PRs mergeados por el agente de terminal no dice si el cuello de botella se movió o solo se escondió"
tipo: correlacion
conceptos: [cuello-de-botella-del-flujo, terminal-como-interfaz-optima-para-agentes]
fecha: 2026-12-07
tags: [agentes, ia, criterio, evaluacion, tension]
estado: borrador
---
```

# El +24% de PRs mergeados por el agente de terminal no dice si el cuello de botella se movió o solo se escondió

## La tensión

`terminal-como-interfaz-optima-para-agentes` presenta datos del rollout de Microsoft con Claude Code y GitHub Copilot CLI: "+29.4% de productividad en el primer mes" y "+24% más PRs mergeados que su contrafactual estimado" como evidencia de que el terminal, sin interfaz gráfica, es la apuesta de diseño correcta para agentes. `cuello-de-botella-del-flujo` aplica la Teoría de Restricciones de Goldratt al mismo dominio exacto —desarrollo de software con GitHub Copilot— y documenta que un aumento de 98% en PRs generados, con 55-56% más velocidad de tarea individual, coexistió con +91% en tiempo de revisión de PR y bugs +9%, sin que el throughput real del flujo commit-to-producción se moviera en proporción: "se produjo teatro de capacidad, no aceleración real del sistema".

## El insight no obvio

Leídos por separado, cuentan historias de éxito y de advertencia respectivamente, sobre fuentes y momentos distintos — no hay razón obvia para compararlos directamente. Juntos, el paralelismo es demasiado cercano para ignorar: ambos miden el mismo tipo de evento (PRs generados/mergeados) en el mismo dominio (ingenieros usando agentes de código) como proxy de productividad. `terminal-como-interfaz-optima-para-agentes` reporta "+24% más PRs mergeados" sin reportar qué pasó con el tiempo de revisión de esos PRs — el dato exacto que, según `cuello-de-botella-del-flujo`, es el que determina si la ganancia es real o es teatro de capacidad. El framework del cuello de botella exige una pregunta específica antes de aceptar cualquier métrica de velocidad de tarea como evidencia de mejora de sistema: "¿es esta tarea el paso que hoy limita el flujo completo?" Si el paso limitante en los equipos de Microsoft era, como en el caso de Copilot, la revisión humana posterior —y no hay dato en el estudio citado que lo descarte— entonces el mismo mecanismo que produjo +98% de PRs con +91% de tiempo de revisión en el caso Copilot podría estar operando sin ser medido en el caso de los agentes de terminal. La ausencia del dato no prueba que el problema se repitió; prueba que el estudio citado por `terminal-como-interfaz-optima-para-agentes` no responde la pregunta que `cuello-de-botella-del-flujo` identifica como la única que importa.

## El límite

Los dos estudios no son directamente comparables: Copilot (citado por cuello-de-botella) es generación de código asistida dentro del IDE; Claude Code / Copilot CLI (citado por terminal-como-interfaz) es un agente de terminal con mayor autonomía de ejecución, lo que podría significar un perfil de errores distinto (menos código generado línea por línea, más tareas completas delegadas). Es posible que el estudio de Microsoft sí mida throughput de extremo a extremo y simplemente no esté citado en el resumen que recoge `terminal-como-interfaz-optima-para-agentes` — la ausencia de la métrica en el concepto del vault no es evidencia de su ausencia en la fuente original (arXiv 2607.01418). La tensión aquí es, por tanto, diagnóstica sobre el propio vault, no sobre los estudios: señala que `terminal-como-interfaz-optima-para-agentes` adoptó una métrica de éxito (PRs mergeados) que el propio vault, en otro concepto, ya identificó como insuficiente sin su contraparte de revisión — una inconsistencia interna que vale la pena resolver verificando la fuente original antes de citar "+24% más PRs" como evidencia de productividad real.

---

## 9. Volver a ser "cliente servido" no es volver al agente de viajes — es perder la fricción dialógica que ese agente humano sí tenía

**Par:** `de-usuario-a-cliente-servido` × `soberania-epistemica`

**Señales:** 3 tags compartidos (`agentes`, `diseño`, `ux`) — misma familia (`transicion-ia` / `agencia-ia`, distintas pero ambas del dominio agéntico), sin conexión previa en `relacionado` ni mención cruzada en los cuerpos.

**Justificación de la tensión real (1 línea):** `de-usuario-a-cliente-servido` enmarca el regreso al modelo de "cliente servido" como un regreso histórico neutral — como volver a tener un agente de viajes humano; `soberania-epistemica` demuestra que la fricción cero del asistente de IA no es equivalente a la fricción dialógica del asistente humano, porque el humano resolvía ambigüedad con preguntas de clarificación que activan el Sistema 2, mientras el agente de IA entrega el mapa de razonamiento ya resuelto — la analogía histórica oculta que es un tipo de servicio categóricamente distinto, no una repetición.

```yaml
---
titulo: "Volver a ser \"cliente servido\" no es volver al agente de viajes — es perder la fricción dialógica que ese agente humano sí tenía"
tipo: correlacion
conceptos: [de-usuario-a-cliente-servido, soberania-epistemica]
fecha: 2026-12-07
tags: [ux, diseño, agentes, control, tension]
estado: borrador
---
```

# Volver a ser "cliente servido" no es volver al agente de viajes — es perder la fricción dialógica que ese agente humano sí tenía

## La tensión

`de-usuario-a-cliente-servido` describe la IA como un regreso histórico: antes del digital, un humano asistido por un profesional —el agente de viajes, el ejecutivo bancario— recibía una solución completa; el digital lo convirtió en operador de su propio software; la IA lo regresa al rol de cliente servido, "solo que el asistente ya no es humano". El concepto nombra el riesgo ("la pérdida de agencia sobre lo que se hace en nombre del usuario sin consultarlo") pero lo trata como un matiz dentro de un reencuadre básicamente neutral o positivo. `soberania-epistemica` documenta que las interfaces de fricción cero no solo delegan la tarea: delegan "el mapa de cómo se razona" — producen cierre cognitivo prematuro al entregar el output directamente al Sistema 1 sin activar el Sistema 2, con evidencia medible (27% más problemas de usabilidad omitidos al revisar output de IA vs. trabajo independiente; 48% más problemas resueltos pero 17% menos comprensión conceptual en contextos educativos).

## El insight no obvio

Leídos por separado, ambos usan el mismo campo semántico —servicio, delegación, agencia— y parecen simplemente dos capítulos del mismo libro sobre la transición a agentes. Juntos exponen que la analogía histórica central de `de-usuario-a-cliente-servido` es, según el mecanismo que describe `soberania-epistemica`, imprecisa de un modo que cambia la conclusión. El agente de viajes humano que `de-usuario-a-cliente-servido` usa como precedente histórico no era una interfaz de fricción cero: resolvía ambigüedad "con experiencia, empatía y preguntas de clarificación" — es decir, con el tipo exacto de fricción dialógica que, según `soberania-epistemica`, activa el Sistema 2 del cliente y preserva su soberanía epistémica sobre la decisión. El agente de IA que sustituye a ese agente de viajes no reproduce ese mecanismo por default — lo elimina, salvo que se diseñe deliberadamente para reinstalarlo (lo que `ux-checkpoints`, citado por ambos conceptos del vault, llamaría momentos de clarificación). La narrativa de "estamos volviendo a un modelo pre-digital" es, entonces, tranquilizadora de un modo que oculta el riesgo real: no estamos volviendo al mismo tipo de servicio con un proveedor distinto, estamos adoptando un tipo de servicio nuevo que se parece superficialmente al anterior (alguien más ejecuta por ti) pero carece del componente que hacía seguro al anterior (el diálogo que preservaba tu criterio). `de-usuario-a-cliente-servido` ya intuye esto cuando dice que "un agente que no tiene diseñados esos momentos de clarificación produce resultados rápidos pero potencialmente incorrectos" — pero lo enmarca como un problema de precisión del resultado, no como el problema más profundo de rendición de agencia cognitiva que `soberania-epistemica` describe, donde incluso un resultado *correcto* entregado sin fricción sigue erosionando la capacidad del usuario de razonar sobre decisiones futuras.

## El límite

No toda interacción de "cliente servido" requiere el mismo nivel de soberanía epistémica — `soberania-epistemica` reconoce explícitamente que hay contextos (emergencia médica, accesibilidad crítica) donde la fricción es "violencia de diseño", y que la soberanía epistémica "no prescribe fricción universal, prescribe agencia sobre cuánta fricción se acepta". La corrección a `de-usuario-a-cliente-servido` no es que el modelo de cliente servido sea malo, sino que la analogía histórica con el agente de viajes humano no puede usarse para dar por sentado que el nuevo modelo hereda las salvaguardas del anterior — esas salvaguardas (el diálogo, la clarificación) tienen que ser diseñadas explícitamente en el agente de IA, no asumidas por parecido superficial con el precedente humano. El límite de escala que `soberania-epistemica` señala —mantener soberanía epistémica sobre cada decisión se vuelve estructuralmente imposible sin jerarquizar cuando los agentes manejan muchas decisiones en paralelo— aplica con fuerza directa al modelo de cliente servido: cuantas más decisiones delegue el "cliente", menos viable es diseñar fricción dialógica en todas ellas, y la pregunta de cuáles decisiones son irrenunciables se vuelve el verdadero trabajo de diseño que la metáfora histórica no resuelve por sí sola.

---

## Candidatos descartados (11 de 20)

1. **`arnes-del-agente` × `lo-ilegible-como-senal`** — descartado por redundancia de territorio: cubre la misma tensión estructural que el sobreviviente #1 (`arnes-del-agente` × `el-moat-del-gusto` — "la codificación explícita destruye el valor de lo todavía-no-codificable"), con menor especificidad: "lo ilegible" es un marco epistémico general sobre ideas tempranas, no sobre agencia/criterio de diseño como diferenciador competitivo.

2. **`arquitectura-de-inteligencia` × `legibilidad-de-maquina`** — descartado por síntesis obvia: la conclusión ("la arquitectura de inteligencia también debe diseñar para audiencias-máquina, no solo humanas") es una extensión natural y predecible una vez leídos ambos conceptos, no una tensión real ni un insight que sorprenda a quien ya conoce los dos.

3. **`arquitectura-de-inteligencia` × `orquestacion-de-agentes`** — descartado por mismo mecanismo a otra escala: `orquestacion-de-agentes` ya se autodescribe como "el arnés escalado" y como la capa donde "el expertise de dominio se codifica a escala" — es la misma idea de arquitectura de inteligencia aplicada a sistemas multi-agente, sin contradicción real entre ambos.

4. **`autoautomatizacion-del-disenador` × `ia-como-filtro-de-entrada`** — descartado por co-ocurrencia sin tensión real: ambos documentan pérdida de formación de criterio por motivos distintos (elección individual de delegar el pensamiento vs. desaparición estructural de posiciones junior) que se suman pero no se contradicen ni producen una síntesis que no sea la adición directa de ambos mecanismos.

5. **`capital-de-contexto` × `el-moat-del-gusto`** — descartado por síntesis ya declarada en la propia prosa: `capital-de-contexto` ya dice explícitamente que "el capital de contexto sin un prompt controller con criterio produce artefactos técnicamente bien formados pero sin juicio de dominio" — la tensión que el-moat-del-gusto aportaría ya está nombrada en el concepto original.

6. **`capital-de-contexto` × `expertise-de-dominio-en-producto`** — descartado por mismo mecanismo en distinta granularidad: ambos describen cómo el criterio/conocimiento tácito se vuelve un activo acumulable y codificable; es la misma tesis (capital-de-contexto a nivel general, expertise-de-dominio a nivel de un dominio específico) sin contradicción.

7. **`comprehension-debt` × `expertise-de-dominio-en-producto`** — descartado por menor especificidad frente al sobreviviente #2: el territorio ("quién mantiene el criterio cuando se delega también la comprensión") ya está cubierto con mayor precisión por `autoautomatizacion-del-disenador` × `fabrica-oscura-de-software`.

8. **`conocimiento-autoorganizado-por-llm` × `ia-sin-ecosistema`** — descartado por síntesis ya declarada: `conocimiento-autoorganizado-por-llm` ya reconoce que "sin un gate de calidad humano en la ingesta, el wiki puede volverse un compendio de información bien estructurada pero no necesariamente correcta o valiosa" — la pieza de gobernanza/complementos que `ia-sin-ecosistema` aportaría ya está nombrada.

9. **`copiloto-de-producto` × `las-tres-caras-del-producto-agentico`** — descartado por co-ocurrencia sin contradicción real: operan en ejes distintos (rol interno del equipo vs. forma externa del producto) sin que uno limite o contradiga al otro; título reducible a "ambos sobre roles en productos agénticos" sin perder la idea central de ninguno.

10. **`costo-marginal-cero-como-disruptor` × `fabrica-oscura-de-software`** — descartado por mismo mecanismo en otro dominio: ambos son variantes de "la IA colapsa fricción de proceso" — uno aplicado a fricción de cliente/usuario, el otro a fricción de producción de software — sin tensión entre sí, solo la misma idea con ejemplos distintos.

11. **`cultura-de-tinkering` × `feedback-que-escala`** — descartado por síntesis ya declarada en la propia prosa: `cultura-de-tinkering` ya nombra explícitamente la "tensión con gobernanza" (las organizaciones que más necesitan experimentación son las más propensas a sobre-gobernar) — `feedback-que-escala` es, en esencia, una instancia concreta de esa misma gobernanza, sin aportar una tensión nueva no declarada.
