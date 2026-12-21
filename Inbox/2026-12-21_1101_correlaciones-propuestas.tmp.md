# Correlaciones propuestas — 2026-12-21 11:01 UTC

Generado por `Jarvis, busca correlaciones` (mejora-011, rutina cloud semanal). Sin cambios en
`Conocimiento/` desde la corrida anterior (2026-12-14): mismos 100 conceptos `estado: activo`,
mismos 2 conceptos + 2 correlaciones en `estado: borrador`, mismas 29 correlaciones existentes.

Mención cruzada literal agotada de nuevo — 0 hits exactos sobre los 100 conceptos activos,
excluyendo los 311 pares ya existentes, propuestos o evaluados (29 correlaciones en
`Correlaciones/` + pares extraídos de los 14 `Inbox/*_correlaciones-propuestas.tmp.md`
pendientes, 2026-08-25 a 2026-12-14, + pares mencionados en `JARVIS_LOG.md`). Candidatos
seleccionados por ≥3 tags compartidos (81 pares en el pool, sin ninguno repetido de corridas
anteriores), priorizando pares donde ninguno de los dos conceptos aparece todavía en una
correlación existente (cobertura 0) y diversificando por concepto (máximo 3 apariciones cada
uno). 20 candidatos evaluados con autocrítica adversarial de 2 preguntas, **8 sobrevivientes**,
12 descartados. Detalle de descartes al final del archivo.

Ninguna de estas correlaciones se escribe directo en `Correlaciones/`. Luigui debe revisarlas
con `Jarvis, revisa propuestas pendientes` y aprobarlas explícitamente antes de que entren al vault.

---

## 1. El criterio que diseño UX/UI con IA exige como nuevo cuello de botella puede ejercerse sin presencia — y entonces solo acelera la firma, no la calidad

**Par:** `presencia-como-condicion-del-valor` × `diseno-uxui-y-ia`

**Señales:** 3 tags compartidos (`criterio`, `diseño`, `ia`) — familias distintas (`epistemologia-practica` / `transicion-ia`), sin conexión previa en `relacionado` ni mención cruzada en los cuerpos.

**Justificación de la tensión real (1 línea):** `diseno-uxui-y-ia` desplaza el cuello de botella de producción a juicio ("¿cuál de las 20 variantes es correcta?"); `presencia-como-condicion-del-valor` muestra que ese juicio puede ejercerse sin haber habitado el problema — el mismo gesto de Dalí firmando lienzos en blanco, solo que ahora aplicado a elegir, no a producir.

```yaml
---
titulo: "El criterio que diseño UX/UI con IA exige como nuevo cuello de botella puede ejercerse sin presencia — y entonces solo acelera la firma, no la calidad"
tipo: correlacion
conceptos: [presencia-como-condicion-del-valor, diseno-uxui-y-ia]
fecha: 2026-12-21
tags: [diseño, ia, criterio, tension]
estado: borrador
---
```

# El criterio que diseño UX/UI con IA exige como nuevo cuello de botella puede ejercerse sin presencia — y entonces solo acelera la firma, no la calidad

## La tensión

`diseno-uxui-y-ia` sostiene que el trabajo de diseño se desplaza de producción a juicio: evaluar veinte variantes generadas en segundos exige criterio humano para decidir cuál es correcta. `presencia-como-condicion-del-valor` muestra que el criterio ejercido sin presencia — sin haber habitado realmente el problema — no es distinto de Dalí firmando lienzos en blanco: el ojo puede "evaluar" rápido sin haber estado ahí. El desplazamiento de producción a juicio no resuelve el riesgo de slop; lo desplaza un paso más adelante, a la fase de selección.

## El insight no obvio

`diseno-uxui-y-ia` asume implícitamente que el criterio es una capacidad binaria — la tienes o no — que simplemente se aplica más seguido cuando hay más outputs que evaluar. `presencia-como-condicion-del-valor` revela que el criterio tiene una condición de producción: requiere tiempo habitado, no solo capacidad de distinguir. Un diseñador puede tener excelente criterio formado y aun así ejercerlo sin presencia cuando el volumen de variantes a evaluar crece más rápido que el tiempo disponible para habitarlas — eligiendo rápido entre veinte opciones con el mismo apuro con que Dalí firmó 300,000 lienzos. El cuello de botella no se resuelve moviéndolo de "generar" a "evaluar"; se resuelve solo si el tiempo de evaluación incluye tiempo de presencia, no solo tiempo de decisión.

## El límite

No aplica igual en los tres momentos que `diseno-uxui-y-ia` describe: research/síntesis y generación tienen menor riesgo porque ahí el criterio opera sobre patrones, no sobre decisiones firmadas. El riesgo se concentra en el momento de selección final, donde la decisión se vuelve irreversible — se publica, se construye. En contextos donde las variantes evaluadas son de bajo riesgo o completamente reversibles, la presencia importa menos.

---

## 2. La misma sensibilidad que detecta lo ilegible antes que nadie es la que menos argumentos tiene para defenderlo cuando alguien pregunta por qué

**Par:** `lo-ilegible-como-senal` × `el-moat-del-gusto`

**Señales:** 3 tags compartidos (`criterio`, `diseño`, `ia`) — familias distintas (`epistemologia-practica` / `transicion-ia`), sin conexión previa en `relacionado` ni mención cruzada en los cuerpos.

**Justificación de la tensión real (1 línea):** `lo-ilegible-como-senal` premia detectar energía en ideas que todavía no se pueden articular; `el-moat-del-gusto` ubica el moat humano en la agencia de defender trabajo incómodo ante quien exige razones — exactamente la capacidad que detectar temprano no te da.

```yaml
---
titulo: "La misma sensibilidad que detecta lo ilegible antes que nadie es la que menos argumentos tiene para defenderlo cuando alguien pregunta por qué"
tipo: correlacion
conceptos: [lo-ilegible-como-senal, el-moat-del-gusto]
fecha: 2026-12-21
tags: [diseño, criterio, tension, hipotesis]
estado: borrador
---
```

# La misma sensibilidad que detecta lo ilegible antes que nadie es la que menos argumentos tiene para defenderlo cuando alguien pregunta por qué

## La tensión

`lo-ilegible-como-senal` valora detectar energía en ideas que todavía no se pueden articular — "hay algo aquí que no podemos explicar, pero vale la pena seguirlo". `el-moat-del-gusto` ubica el moat humano no en percibir sino en la agencia de defender trabajo incómodo, que no optimiza para el aplauso inmediato. La tensión: cuanto más temprano detectas algo —más ilegible es—, menos argumento articulable tienes para defenderlo cuando te lo cuestionan, exactamente el momento en que el moat del gusto exige sostener una posición.

## El insight no obvio

Las dos habilidades no son secuenciales y compatibles sin fricción — son parcialmente opuestas en su demanda cognitiva. Detectar lo ilegible requiere tolerar la ambigüedad sin resolverla prematuramente; defenderlo requiere poder decir por qué vale la pena pelear por algo frente a un cliente o stakeholder que pide razones. La persona mejor calibrada para sentir señal temprana —la que menos necesita que algo ya esté articulado para reconocerlo— es estructuralmente la que tiene menos piso retórico cuando debe justificar esa misma señal ante alguien que exige legibilidad para aprobarla. El riesgo: organizaciones que premian la articulación clara filtran exactamente las ideas que valía la pena detectar temprano, porque quien las detectó todavía no puede defenderlas con el lenguaje que la organización exige.

## El límite

No toda idea ilegible merece defenderse — `lo-ilegible-como-senal` ya distingue energía genuina de confusión vacía. La tensión aplica solo después de pasar ese primer filtro: una vez que alguien decidió que algo vale la pena seguir, el problema de cómo defenderlo sin poder articularlo completamente es el que estas dos piezas iluminan juntas. En contextos donde hay tiempo para que la idea madure antes de necesitar defensa pública, la tensión se diluye.

---

## 3. El moat del gusto no se erosiona porque la IA alcanzó al diseñador — se vuelve irrelevante en dos de las tres caras del producto agéntico porque ahí nadie puede apreciarlo

**Par:** `el-moat-del-gusto` × `las-tres-caras-del-producto-agentico`

**Señales:** 3 tags compartidos (`diseño`, `estrategia`, `ia`) — familias distintas (`transicion-ia` / `agencia-ia`), sin conexión previa en `relacionado` ni mención cruzada en los cuerpos.

**Justificación de la tensión real (1 línea):** `el-moat-del-gusto` ubica lo irreduciblemente humano en la agencia de incomodar culturalmente; en la Cara 2 y la Cara 3 de `las-tres-caras-del-producto-agentico` quien recibe el producto es una máquina sin capacidad de sentirse incómoda — el moat no se supera, pierde receptor.

```yaml
---
titulo: "El moat del gusto no se erosiona porque la IA alcanzó al diseñador — se vuelve irrelevante en dos de las tres caras del producto agéntico porque ahí nadie puede apreciarlo"
tipo: correlacion
conceptos: [el-moat-del-gusto, las-tres-caras-del-producto-agentico]
fecha: 2026-12-21
tags: [diseño, ia, estrategia, tension]
estado: borrador
---
```

# El moat del gusto no se erosiona porque la IA alcanzó al diseñador — se vuelve irrelevante en dos de las tres caras del producto agéntico porque ahí nadie puede apreciarlo

## La tensión

`el-moat-del-gusto` sostiene que lo irreduciblemente humano es la agencia — la voluntad de defender trabajo que incomoda, que reconfigura cultura en lugar de confirmarla. `las-tres-caras-del-producto-agentico` describe que en la Cara 2 (agentes externos interactúan con tu producto) y la Cara 3 (agente contra agente), quien recibe el producto no es una persona capaz de sentirse incómoda, interpelada o movida culturalmente — es una máquina evaluando legibilidad estructural o ejecutando una negociación programada.

## El insight no obvio

`el-moat-del-gusto` encuadra la amenaza a la agencia del diseñador como un problema de capacidad: ¿la IA iguala o supera el gusto humano? `las-tres-caras-del-producto-agentico` revela una amenaza distinta y más silenciosa: en dos de tres modos de existencia del producto agéntico, la pregunta "¿vale la pena defender esto aunque incomode?" no tiene receptor que pueda registrar la incomodidad. No es que el agente externo tenga mejor gusto — es que el gusto, como mecanismo de valor, no tiene moneda de cambio en una transacción máquina-máquina. El moat no se derrota compitiendo; se vuelve económicamente irrelevante para una fracción creciente del producto sin que nadie lo haya superado.

## El límite

Aplica mientras el tráfico y las decisiones de valor sigan concentrándose en Cara 2 y Cara 3. En la Cara 1 (tu producto es un agente que actúa ante humanos) el moat del gusto sigue teniendo receptor — el usuario humano que delega la navegación todavía puede apreciar una decisión de diseño incómoda en cómo el agente se comporta. El riesgo real es de mezcla: un producto puede perder gradualmente la proporción de valor que pasa por la cara donde el gusto importa, sin que el equipo lo note porque sigue "ganando" en las métricas de Cara 2/3.

---

## 4. El timebox mejora decisiones solo si hay algo estable que decidir — y el PMF perecedero quita exactamente esa estabilidad cada trimestre

**Par:** `restriccion-de-tiempo-como-ventaja` × `pmf-perecedero`

**Señales:** 3 tags compartidos (`ia`, `producto`, `velocidad`) — familias distintas (`velocidad-output` / `equipos-impacto`), sin conexión previa en `relacionado` ni mención cruzada en los cuerpos.

**Justificación de la tensión real (1 línea):** `restriccion-de-tiempo-como-ventaja` exige "suficiente claridad del problema antes de imponer el timebox"; `pmf-perecedero` describe un régimen donde el problema mismo —qué es valioso— cambia cada trimestre, quitando exactamente la precondición que el timebox necesita para funcionar.

```yaml
---
titulo: "El timebox mejora decisiones solo si hay algo estable que decidir — y el PMF perecedero quita exactamente esa estabilidad cada trimestre"
tipo: correlacion
conceptos: [restriccion-de-tiempo-como-ventaja, pmf-perecedero]
fecha: 2026-12-21
tags: [producto, ia, velocidad, estrategia]
estado: borrador
---
```

# El timebox mejora decisiones solo si hay algo estable que decidir — y el PMF perecedero quita exactamente esa estabilidad cada trimestre

## La tensión

`restriccion-de-tiempo-como-ventaja` sostiene que la restricción de tiempo impuesta deliberadamente mejora las decisiones —fuerza priorización, expone qué se entiende realmente del problema— pero el propio concepto advierte que "funciona solo cuando existe suficiente claridad del problema antes de imponer el timebox". `pmf-perecedero` describe un régimen donde esa claridad previa no se puede dar por sentada: el valor central del producto puede caducar y tener que re-encontrarse cada trimestre porque el baseline de capacidades de IA cambió.

## El insight no obvio

`restriccion-de-tiempo-como-ventaja` fue formulado —y probado con datos de Acar et al. y Cromwell— en contextos donde el problema es estable y lo que varía es el tiempo para resolverlo. `pmf-perecedero` describe el caso inverso: el tiempo puede estar fijo (un trimestre) pero el problema mismo —qué es valioso, qué capacidad vale la pena construir— es el que varía. Aplicar timeboxing sin resolver primero si el problema está en su ventana estable de claridad no produce las mejores decisiones bajo restricción que documenta la investigación citada: produce velocidad confiada aplicada a un blanco que ya se movió. El caso Lovable (re-encontrar PMF cada tres meses) sugiere la resolución: el timebox no se aplica al problema de producto en sí, sino al ciclo completo de re-descubrimiento — se timeboxea la pregunta "¿sigue siendo esto lo que importa?", no solo la ejecución de lo que ya se asumió que importa.

## El límite

La tensión es más aguda en productos AI-native donde el valor depende directamente de capacidades de IA en evolución rápida. En dominios donde el problema de negocio es más estable (back-office, operaciones), `restriccion-de-tiempo-como-ventaja` opera sin esta complicación — el supuesto de claridad previa se sostiene con más frecuencia.

---

## 5. Legibilidad de máquina podría ser el fundamental estable que PMF perecedero busca — pero solo si no se construye para la misma capacidad de IA que caduca cada trimestre

**Par:** `pmf-perecedero` × `legibilidad-de-maquina`

**Señales:** 3 tags compartidos (`estrategia`, `ia`, `producto`) — familias distintas (`equipos-impacto` / `agencia-ia`), sin conexión previa en `relacionado` ni mención cruzada en los cuerpos.

**Justificación de la tensión real (1 línea):** `pmf-perecedero` concluye que el fundamental real es "la capacidad organizacional de re-encontrar el fit"; `legibilidad-de-maquina` ofrece un candidato a fundamental estable (infraestructura de datos y contratos MCP), pero no garantiza que ese estándar de legibilidad no caduque con la misma velocidad que el PMF que pretende estabilizar.

```yaml
---
titulo: "Legibilidad de máquina podría ser el fundamental estable que PMF perecedero busca — pero solo si no se construye para la misma capacidad de IA que caduca cada trimestre"
tipo: correlacion
conceptos: [pmf-perecedero, legibilidad-de-maquina]
fecha: 2026-12-21
tags: [producto, ia, estrategia, infraestructura]
estado: borrador
---
```

# Legibilidad de máquina podría ser el fundamental estable que PMF perecedero busca — pero solo si no se construye para la misma capacidad de IA que caduca cada trimestre

## La tensión

`pmf-perecedero` concluye que, si el PMF caduca, "los fundamentales no son las capacidades del producto sino la capacidad organizacional de re-encontrar el fit". `legibilidad-de-maquina` describe una métrica de competitividad que se mueve independientemente de la capa de IA que un producto expone a usuarios humanos: qué tan legible es tu sistema —datos estructurados, MCPs, reglas explícitas— para agentes externos. Son dos respuestas distintas, y potencialmente incompatibles, a la misma pregunta de qué invertir cuando el valor de cara al usuario humano se vuelve inestable.

## El insight no obvio

`legibilidad-de-maquina` parece, a primera vista, el candidato perfecto a "fundamental" que `pmf-perecedero` busca: una inversión en infraestructura —datos semánticos, contratos MCP claros— que no depende de perseguir el último salto de capacidad del modelo. Pero el propio concepto de legibilidad de máquina no garantiza esa estabilidad: si el estándar de qué hace legible a un sistema para agentes también evoluciona con la capacidad de los agentes que lo consumen —qué pueden parsear, qué protocolos prefieren—, la legibilidad de máquina puede volverse tan perecedera como el PMF que pretendía estabilizar. La pregunta que ninguno de los dos conceptos responde solo: ¿qué parte de "ser legible para agentes" es un fundamental de infraestructura —como un esquema de datos bien diseñado— y qué parte es, otra vez, una carrera contra la capacidad de IA que cambia trimestralmente?

## El límite

La distinción importa más en productos donde la legibilidad depende de protocolos emergentes y poco estandarizados (MCP en 2026) que en dominios con estándares ya maduros (APIs REST documentadas, por ejemplo). Donde el protocolo de legibilidad ya es estable, la apuesta por legibilidad de máquina sí funciona como fundamental en el sentido que `pmf-perecedero` busca.

---

## 6. La Cara 3 de producto agéntico asume que tu agente negocia "por ti" — representación agente muestra que ningún protocolo actual define qué significa eso

**Par:** `las-tres-caras-del-producto-agentico` × `representacion-agente`

**Señales:** 3 tags compartidos (`agentes`, `diseño`, `ia`) — misma familia (`agencia-ia`), sin conexión previa en `relacionado` ni mención cruzada en los cuerpos.

**Justificación de la tensión real (1 línea):** `las-tres-caras-del-producto-agentico` describe la Cara 3 (agente contra agente) como alcanzable hoy, con gobernanza pendiente; `representacion-agente` muestra que lo que negocia en esa cara no es "tu" representante en ningún sentido verificable — ningún protocolo actual (A2A, AIP) codifica de quién son los valores que el negociador defiende.

```yaml
---
titulo: "La Cara 3 de producto agéntico asume que tu agente negocia \"por ti\" — representación agente muestra que ningún protocolo actual define qué significa eso"
tipo: correlacion
conceptos: [las-tres-caras-del-producto-agentico, representacion-agente]
fecha: 2026-12-21
tags: [agentes, ia, diseño, etica]
estado: borrador
---
```

# La Cara 3 de producto agéntico asume que tu agente negocia "por ti" — representación agente muestra que ningún protocolo actual define qué significa eso

## La tensión

`las-tres-caras-del-producto-agentico` describe la Cara 3 como una decisión de diseño ya ejecutable: "tu producto tiene su propio representante que negocia en tiempo real... propone alternativas, aplica estrategia comercial, prioriza stock" — y plantea como pregunta abierta solo "¿quién define los límites de esa negociación?". `representacion-agente` muestra que esa pregunta no es un detalle de implementación pendiente: es un problema sin artefacto de diseño formalizado en ningún protocolo actual (A2A, AIP, Delegation Grants resuelven identidad técnica; ninguno resuelve identidad de representación).

## El insight no obvio

`las-tres-caras-del-producto-agentico` trata la Cara 3 como alcanzable con la tecnología de hoy — "tu producto tiene su propio representante" se lee como una capacidad ya disponible, solo pendiente de gobernanza. `representacion-agente` revela que lo que negocia en la Cara 3 no es "tu" representante en ningún sentido verificable: el Agent Card de A2A no tiene campo para valores, estilo de negociación ni jerarquía de prioridades ante trade-offs imprevistos. Un agente puede ser criptográficamente "tuyo" —identidad técnica resuelta— mientras negocia con valores promediados que nadie eligió —identidad de representación sin resolver. La Cara 3, tal como la describe `las-tres-caras-del-producto-agentico`, no es una cara ya construible con una pregunta de gobernanza pendiente: es una cara que opera, hoy, sobre una ficción de representación — el negociador actúa "en tu nombre" sin que exista el contrato que define qué es "tu nombre" en una negociación que tú no anticipaste.

## El límite

La brecha es más grave cuanto más irreversibles sean los compromisos que la Cara 3 negocia —precio, inventario, términos contractuales— y menos grave en negociaciones triviales o completamente reversibles, donde un error de representación se corrige sin costo real. Para productos cuya Cara 3 solo negocia parámetros de bajo riesgo, la ausencia del contrato de identidad importa menos en la práctica de lo que el concepto sugiere en abstracto.

---

## 7. El activo complementario que IA sin ecosistema pide construir —legibilidad de máquina— es también el que entrega tu ventaja al intermediario que la consume

**Par:** `ia-sin-ecosistema` × `legibilidad-de-maquina`

**Señales:** 3 tags compartidos (`estrategia`, `ia`, `sistemas`) — familias distintas (`transicion-ia` / `agencia-ia`), sin conexión previa en `relacionado` ni mención cruzada en los cuerpos.

**Justificación de la tensión real (1 línea):** `ia-sin-ecosistema` advierte que el activo complementario necesario para capturar valor puede volverse el vector de "embedding" que te cuesta el margen; `legibilidad-de-maquina` prescribe construir exactamente ese activo —estructura de datos expuesta a agentes— sin notar que es el mismo vector.

```yaml
---
titulo: "El activo complementario que IA sin ecosistema pide construir —legibilidad de máquina— es también el que entrega tu ventaja al intermediario que la consume"
tipo: correlacion
conceptos: [ia-sin-ecosistema, legibilidad-de-maquina]
fecha: 2026-12-21
tags: [ia, estrategia, organizacion, infraestructura]
estado: borrador
---
```

# El activo complementario que IA sin ecosistema pide construir —legibilidad de máquina— es también el que entrega tu ventaja al intermediario que la consume

## La tensión

`ia-sin-ecosistema` sostiene que el valor de la IA generativa no vive en el modelo sino en los activos complementarios que la rodean, y advierte sobre el riesgo específico del "embedding": "el colaborador de hoy puede ser el competidor de mañana". `legibilidad-de-maquina` prescribe construir exactamente uno de esos activos complementarios —estructurar datos, exponer reglas de negocio, dar contratos MCP claros— para no perder la competencia agéntica. Pero su propia sección de tensiones ya advierte que esa legibilidad no es "un bien incondicionalmente positivo": hay negocios que prefieren mantener precios e inventario ilegibles como protección estratégica.

## El insight no obvio

Leídos juntos, el activo complementario que `ia-sin-ecosistema` identifica como necesario para capturar valor de la IA —en este caso, legibilidad de máquina— es simultáneamente el vector de embedding que `ia-sin-ecosistema` advierte que puede costarte el margen. No es una paradoja abstracta de "co-crear con socios": es concreta y protocolar. Cada dato que estructuras para que un agente externo —de un comparador de precios, un marketplace agéntico— te lea mejor es también el dato que ese intermediario usa para negociar en tu contra o para desintermediarte directamente. La legibilidad que se necesita para convertir pilotos en ventaja es la misma legibilidad que entrega la palanca de poder a quien agrega agentes de compra a escala.

## El límite

El riesgo es proporcional al poder de mercado del intermediario que consume tu legibilidad. Exponer estructura a un agente del propio usuario final —que actúa solo en su interés, sin agregarse con otros vendedores— no reproduce el patrón de embedding; el riesgo se concentra cuando la legibilidad se expone a plataformas que agregan demanda de muchos usuarios y pueden usar esa posición para capturar margen, como ocurrió con buscadores y marketplaces antes de la era agéntica.

---

## 8. Los desarrolladores declaran que no confían en el código de la IA y lo usan igual sin verificar — la mitigación que LLM como motor de plausibilidad exige no está ocurriendo

**Par:** `llm-como-motor-de-plausibilidad` × `paradoja-de-la-confianza-y-adopcion`

**Señales:** 3 tags compartidos (`confianza`, `criterio`, `ia`) — familias distintas (`epistemologia-practica` / `transicion-ia`), sin conexión previa en `relacionado` ni mención cruzada en los cuerpos.

**Justificación de la tensión real (1 línea):** `llm-como-motor-de-plausibilidad` condiciona el uso seguro a verificación experta; `paradoja-de-la-confianza-y-adopcion` muestra que el 96% desconfía pero el 52% hace commit sin verificar — la mitigación prescrita se desacopla de la desconfianza declarada bajo presión económica.

```yaml
---
titulo: "Los desarrolladores declaran que no confían en el código de la IA y lo usan igual sin verificar — la mitigación que LLM como motor de plausibilidad exige no está ocurriendo"
tipo: correlacion
conceptos: [llm-como-motor-de-plausibilidad, paradoja-de-la-confianza-y-adopcion]
fecha: 2026-12-21
tags: [ia, confianza, criterio, codigo]
estado: borrador
---
```

# Los desarrolladores declaran que no confían en el código de la IA y lo usan igual sin verificar — la mitigación que LLM como motor de plausibilidad exige no está ocurriendo

## La tensión

`llm-como-motor-de-plausibilidad` sostiene que el riesgo de las LLM es estructural, no eliminable —solo mitigable—, y su límite explícito es que el output puede tratarse con confianza "en manos de un experto que puede verificar el output", nunca sin supervisión. `paradoja-de-la-confianza-y-adopcion` documenta que esa mitigación prescrita está fallando a escala: el 96% de desarrolladores no confía en la precisión del output, pero el 52% hace commit sin verificar — y solo el 48% siempre verifica antes de integrar el código.

## El insight no obvio

`llm-como-motor-de-plausibilidad` formula el problema como si la solución —verificación experta— fuera una variable de elección racional: el motor no puede autoverificarse, así que el humano debe hacerlo. La paradoja de confianza muestra que la desconfianza declarada y la verificación real se desacoplan bajo presión económica: los mismos desarrolladores que más desconfían (96%) son los que, en más de la mitad de los casos, se saltan exactamente el paso que el motor de plausibilidad requiere para ser usado con seguridad. No es que no entiendan el riesgo —los datos sugieren que lo entienden mejor que nunca, la confianza cayó precisamente con el uso. Es que entender el riesgo no genera el comportamiento de mitigación; genera fatiga de verificación, porque verificar sistemáticamente un motor que produce fallos "casi correctos" por diseño es, en sí mismo, más costoso que el tiempo que la IA ahorró generando el código.

## El límite

El patrón es más agudo en código de producción crítico, donde `paradoja-de-la-confianza-y-adopcion` documenta la mayor brecha entre desconfianza declarada y verificación real. En contextos de prototipado o exploración, donde el costo de un error es bajo, saltarse la verificación puede ser una decisión racional y no una falla de la mitigación que `llm-como-motor-de-plausibilidad` propone.

---

## Candidatos descartados (12 de 20)

1. **`presencia-como-condicion-del-valor` × `diseno-dos-velocidades`** — descartado por solapamiento: cubre el mismo riesgo (ejercer juicio sin habitar la decisión bajo presión de velocidad) que el sobreviviente #1 (`presencia-como-condicion-del-valor` × `diseno-uxui-y-ia`), con menor precisión sobre dónde se concentra el riesgo.

2. **`presencia-como-condicion-del-valor` × `arnes-del-agente`** — descartado por conexión forzada: el arnés es un sistema de reglas de producto (guardrails), no producción creativa que requiera habitarse; capas no comparables.

3. **`diseno-dos-velocidades` × `restriccion-de-tiempo-como-ventaja`** — descartado por redundancia: `restriccion-de-tiempo-como-ventaja` ya declara en su propio texto "el timebox aplica a ejecución, no a diseño" — la misma distinción de `diseno-dos-velocidades` (modo ejecución / modo visión), sin tensión nueva entre ambos.

4. **`diseno-uxui-y-ia` × `restriccion-de-tiempo-como-ventaja`** — descartado por síntesis obvia: "timebox la fase de evaluación de variantes generadas por IA" es la aplicación directa y esperable de restricción de tiempo al problema que plantea diseño UX/UI con IA, sin hallazgo adicional.

5. **`diseno-uxui-y-ia` × `metricas-post-pantalla`** — descartado por capas distintas y menor especificidad frente al sobreviviente #3 (`el-moat-del-gusto` × `las-tres-caras-del-producto-agentico`), que cubre el mismo territorio (audiencia humana que se reduce) con mayor precisión.

6. **`pmf-perecedero` × `las-tres-caras-del-producto-agentico`** — descartado por especulativo: la hipótesis de que la Cara 2 es más estable que la Cara 1/3 frente al PMF perecedero no está respaldada por ninguno de los dos cuerpos — es una extrapolación sin evidencia en el texto.

7. **`metricas-post-pantalla` × `ingenieria-agentica`** — descartado por complementariedad, no tensión: ambos describen el mismo mecanismo (deuda de medición en sistemas agénticos) desde dos ángulos —agente como usuario, agente como ejecutor— sin contradicción real entre sí.

8. **`metricas-post-pantalla` × `legibilidad-de-maquina`** — descartado por relación causal directa y predecible: baja legibilidad de máquina explica mecánicamente malas métricas post-pantalla; quien leyó legibilidad-de-maquina ya anticipa esta conclusión.

9. **`ia-sin-ecosistema` × `orquestacion-de-agentes`** — descartado por síntesis obvia: ambos afirman la misma tesis ("el valor no vive en la tecnología central sino en quién la coordina/rodea") a escala organizacional y de agentes respectivamente — restatement, no tensión.

10. **`web-bifurcada` × `orquestacion-de-agentes`** — descartado por conexión forzada: `web-bifurcada` trata legibilidad de contenido para un agente visitante; `orquestacion-de-agentes` trata coordinación interna multi-agente empresarial — capas distintas sin tensión articulable en los textos.

11. **`web-bifurcada` × `ingenieria-agentica`** — descartado por ejemplo directo, no tensión: servir markdown a agentes es una instancia de "context engineering", no una tensión con el concepto.

12. **`web-bifurcada` × `arnes-del-agente`** — descartado por direcciones opuestas de agencia sin tensión real: `web-bifurcada` trata exposición pasiva a agentes visitantes; `arnes-del-agente` trata control activo del agente propio — conexión forzada.
