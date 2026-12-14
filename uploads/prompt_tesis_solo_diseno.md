# Prompt para Claude Code · Quitar la validación: la tesis es solo de diseño

## Contexto y decisión de la tutora

Trabajas sobre la tesis en LaTeX (estilo IEEE) **ITI-TFG-B26-0021**, de Ramón Alejandro Manzaba Castro (Universidad Tecnológica Indoamérica). La tutora es María Cristina Jiménez Hernández, MSc.

**Decisión de la tutora (14-12-2026):** la tesis **no tiene fase de validación**. Su producto es **únicamente el diseño de la metodología**, que se propone a las instituciones de educación superior (y a quien quiera adoptarla) para que la apliquen. Por eso hay que eliminar del documento **toda** la validación por expertos:

- el panel y el método Delphi como técnica de validación de la tesis;
- la V de Aiken, el coeficiente de competencia K, las rondas y el consenso;
- los indicadores de validación IV06–IV09;
- los resultados de la validación.

La tesis pasa a ser **propositiva y de diseño**. Conserva el mismo esquema de capítulos, el mismo enfoque comparado y el mismo producto. Solo cambia que el trabajo termina cuando la metodología y sus herramientas están diseñadas y documentadas.

---

## Reglas que no se negocian

1. **EL TÍTULO NO SE MODIFICA:** "Metodología para el diagnóstico y gestión de riesgos en el tratamiento de datos personales académicos conforme a la LOPDP".
2. **El objetivo general no se modifica.** Ya dice "Diseñar una metodología…" y no menciona la validación.
3. **Se mantiene el esquema.** Los capítulos I a V quedan con los mismos títulos. El enfoque de derecho comparado funcional, los seis marcos (Ecuador como referente, más UE, EE. UU., Brasil, Colombia y Chile), las 13 dimensiones D1–D13, las reglas de clasificación (convergente, divergente, brecha, buena práctica adoptable), la metodología de seis fases (P, 0, 1, 2, 3, 4), la plantilla y la guía de aplicación se quedan igual.
4. **El capítulo II no se toca**, salvo alguna mención suelta a "validación de la tesis" u "OE4", si aparece.
5. **No inventes datos, cifras ni resultados.** Los resultados pendientes del análisis comparado siguen con "—", como ahora.
6. **No se nombra ninguna universidad** en resultados ni ejemplos.
7. **Estilo:** español formal, tercera persona, citas IEEE, y ninguna cita a una fuente que no esté en la bibliografía.
8. **Respaldo:** antes de editar, copia todo el proyecto a una carpeta `_respaldo_antes_sin_validacion/`.

---

## DISTINCIÓN CLAVE: qué Delphi se va y cuál se queda

Hay **dos usos distintos** del método Delphi en la tesis. No los confundas.

| Uso | Dónde está | Qué hacer |
|---|---|---|
| **A. Delphi para VALIDAR la tesis**: panel externo que califica la metodología, V de Aiken, coeficiente K, rondas de validación | Secc. 3.5.3, 3.8, 4.3; Tabla 18 (IV06–IV09); Tablas 40–44; Ecuaciones 1 y 2; Anexos H e I; resumen, alcance, conclusiones | **ELIMINAR por completo** |
| **B. Delphi como HERRAMIENTA de la metodología**: los expertos *de la propia universidad* estiman la probabilidad de los riesgos cuando no hay datos históricos, calibrados con el puntaje de Brier, como admite la guía v2 de la SPDP | Secc. 4.2.3 (estimación por expertos calibrados, Ecuaciones 3 y 4); hojas "Delphi" y "Brier" de la plantilla; Anexo K.9 (formulario de estimación Delphi) y K.10 (calibración) | **CONSERVAR.** Es parte del diseño y lo usa la institución que adopte la metodología, no el autor |

En los textos del uso B, cambia toda frase que hable de "validar la metodología" por la función real: **estimar y calibrar las probabilidades dentro de la institución**. Ejemplo: "estimadas mediante un panel Delphi y validadas con el puntaje de Brier" pasa a "estimadas por expertos de la institución mediante el método Delphi y calibradas con el puntaje de Brier".

---

## Nuevos objetivos específicos (se mantienen cuatro)

Para no romper el esquema de cuatro fases, OE1, OE2 y OE3 quedan igual y **el OE4 se reemplaza por uno de diseño**:

1. **OE1 (igual):** Analizar comparativamente los marcos jurídicos de protección de datos personales de la Unión Europea (RGPD), Estados Unidos (FERPA), Brasil (LGPD), Colombia (Ley 1581 de 2012) y Chile (Ley 21.719 de 2024), identificando sus enfoques de gestión de riesgos y las obligaciones aplicables al tratamiento de datos en instituciones de educación superior.
2. **OE2 (igual):** Identificar las convergencias, divergencias y buenas prácticas entre los marcos analizados y la LOPDP ecuatoriana, determinando los elementos que la metodología de diagnóstico y gestión de riesgos debe incorporar.
3. **OE3 (igual):** Diseñar la metodología de diagnóstico y gestión de riesgos para el tratamiento de datos personales académicos conforme a la LOPDP, integrando las buenas prácticas identificadas en el análisis comparado.
4. **OE4 (nuevo):** Elaborar las herramientas de aplicación de la metodología —plantilla de matriz de riesgos, catálogo de escenarios sectoriales y guía de aplicación— para que las instituciones de educación superior puedan adoptarla.

**Párrafo de secuencia lógica** (después de los objetivos), a reescribir así: los dos primeros objetivos reúnen los insumos (qué exigen y cómo resuelven el problema los marcos con más experiencia, y qué de ello es mínimo, opcional o adoptable sin reforma legal); el tercero construye la metodología conforme a la LOPDP, y el cuarto la convierte en herramientas que una universidad puede aplicar por sí misma.

---

## Cambios por sección

### Páginas preliminares

- **Resumen y Abstract:**
  - Elimina las frases "Se valida mediante un panel Delphi de al menos cinco expertos, con el coeficiente de competencia y la V de Aiken" y "La validación Delphi se completará en febrero de 2027", y sus equivalentes en inglés.
  - Reemplázalas por: el producto es una metodología diseñada y documentada, con plantilla de cálculo, catálogo de escenarios y guía de aplicación, que se propone a las universidades ecuatorianas para su adopción.
  - Revisa las palabras clave: quita "Delphi" si está como palabra clave.
- **Índices (contenido, tablas, figuras, ecuaciones, anexos):** se regeneran solos con LaTeX. Confirma que desaparezcan las Ecuaciones 1 y 2, las Tablas 18 y 40–44 originales y los Anexos H e I.
- **Glosario y siglas:**
  - Elimina "V de Aiken" y "coeficiente de competencia experta".
  - Conserva "Delphi" y "W de Kendall", porque siguen en la herramienta de estimación del Anexo K.9. Reescribe la definición de Delphi para que hable de estimación, no de validación.

### Capítulo I

- **Contextualización o presentación** (busca "validada por un panel de expertos"): quita la validación. La metodología queda "construida a partir del análisis comparado de… y propuesta a las universidades ecuatorianas".
- **Preguntas directrices:** reemplaza la pregunta del OE4 ("¿qué … conformidad normativa atribuyen los expertos a esa metodología? (OE4)") por: *¿Qué herramientas necesita una universidad para aplicar por sí misma la metodología (plantilla, escenarios y guía)? (OE4)*.
- **Formulación o justificación** (busca "alimentada por la experiencia comparada y validada por expertos"): elimina "y validada por expertos".
- **Factibilidad** (busca "consultas en línea a expertos"): elimina esa parte. La factibilidad descansa en fuentes de acceso público y herramientas ofimáticas de uso común.
- **Justificación** (busca "la somete al juicio de expertos y deja su aplicación piloto como trabajo futuro"): cámbialo por "deja su evaluación por expertos y su aplicación piloto como trabajos futuros".
- **1.4 Objetivos:** aplica los objetivos nuevos de arriba.
- **1.5 Alcance:**
  - Componente (4): reemplaza "su validación por un panel Delphi" por "las herramientas de aplicación: plantilla de matriz de riesgos, catálogo de escenarios sectoriales y guía de aplicación (Anexo I)". Usa la letra que corresponda tras renombrar los anexos.
  - Agrega una sexta exclusión expresa: *el proyecto no incluye la validación de la metodología por juicio de expertos ni su evaluación empírica; se entrega como una propuesta de diseño para su adopción por las instituciones*.
  - Primera limitación, reescrita: *la metodología es una propuesta de diseño: no se aplicó en una institución real ni se sometió a evaluación externa; su aplicación piloto y su evaluación quedan como trabajos futuros*.
  - Último párrafo: quita "y con el juicio estructurado de expertos". El trabajo se compromete con lo que puede demostrar con fuentes verificables y con un diseño completamente especificado y trazable.

### Capítulo II

- Sin cambios de fondo.
- La mención de la Sección 2.8 a que la guía de la SPDP admite la opinión de expertos calibrada (Delphi) y el puntaje de Brier **se queda**: es el fundamento del uso B.

### Capítulo III (Metodología)

- **Introducción del capítulo:**
  - Quita "y que el resultado sea validado por expertos" y "de rigor y de validación por el método Delphi".
  - El cierre queda: "…se fijan los criterios de rigor y se cierra con las consideraciones éticas, la trazabilidad, el cronograma y el presupuesto".
- **3.1 Enfoque:** elimina la oración "Los únicos datos numéricos del estudio provienen de la validación por expertos —el coeficiente de competencia y la V de Aiken—…". Termina con: "el estudio no recoge mediciones sobre personas ni instituciones".
- **3.2 Tipo de investigación:**
  - El tipo queda **documental, comparativa y propositiva**, de diseño no experimental.
  - Sobre la ciencia del diseño: la identificación del problema y los requisitos provienen del análisis comparado (OE1 y OE2), el diseño corresponde al OE3 y el desarrollo de las herramientas al OE4.
  - Agrega: *la evaluación del artefacto en un entorno real —por juicio de expertos o mediante una aplicación piloto— excede el alcance de este trabajo y se plantea como trabajo futuro*.
  - Quita "y la evaluación, al juicio de expertos del OE4".
- **3.5 Técnicas e instrumentos:**
  - 3.5.1 (análisis documental) y 3.5.2 (matrices comparativas) quedan igual.
  - **3.5.3 se reemplaza.** Elimina "Técnica 3: método Delphi" y escribe **"Técnica 3: diseño de la metodología y trazabilidad normativa"**:
    - Los elementos mínimos, opcionales y las buenas prácticas adoptables que salen de las matrices se traducen en requisitos funcionales y no funcionales (Sección 4.2.2).
    - Cada requisito se traduce en fases, pasos, roles, productos, escalas y reglas de decisión.
    - El instrumento es una **matriz de trazabilidad**: requisito → artículo de la LOPDP → referente comparado → fase y herramienta de la metodología. Así, cada elemento del diseño se puede rastrear hasta una obligación legal y una solución probada en otro marco.
- **3.6 Procedimiento, Tabla 17:**
  - Las filas 1 a 3 quedan igual.
  - La **fase 4 se reemplaza** por: "4. Herramientas de aplicación | OE4 | Construir la plantilla de matriz de riesgos y la matriz de escenarios sectoriales; ejecutar las pruebas técnicas de sus fórmulas y reglas de decisión; redactar la guía de aplicación | Plantilla (Anexo H), matriz de escenarios y guía de aplicación (Anexo I); Sección 4.3".
- **3.7 Criterios de rigor:**
  - Se mantienen triangulación, auditabilidad y confirmabilidad.
  - **Credibilidad se reemplaza por coherencia del diseño:** cada fase, escala y regla de la metodología remite a un requisito, y cada requisito a un artículo de la LOPDP o de la guía de la SPDP y a su referente comparado (matriz de trazabilidad), de modo que cualquier lector pueda verificar por qué existe cada elemento.
- **3.8 Validación de la metodología por el método Delphi: ELIMINAR COMPLETA.** Esto incluye el panel, la competencia, la Ecuación 1, el instrumento y las rondas, la Ecuación 2, los criterios de consenso y la Tabla 18.
  - En su lugar, y renumerando, crea **"3.8 Criterios de completitud del diseño"** con una tabla de cinco criterios (los antiguos IV01–IV05, renombrados **CD01–CD05**):

    | ID | Criterio | Fórmula | Meta |
    |---|---|---|---|
    | CD01 | Requisitos funcionales atendidos por el diseño | RF con evidencia de diseño / RF definidos | 100 % |
    | CD02 | Fórmulas de la plantilla sin error | Fórmulas sin error / total | 100 % |
    | CD03 | Casos de prueba de las reglas de decisión superados | Casos correctos / casos definidos | 100 % |
    | CD04 | Escenarios con trazabilidad completa (requisito, control, rol, plazo e indicador) | Escenarios con los cinco campos / escenarios | 100 % |
    | CD05 | Dimensiones comparadas con al menos un elemento trasladado a la metodología | Dimensiones con traslado / 13 | 100 % |

  - Aclara en el texto que **no son una validación**: son condiciones que el autor verifica para declarar que el diseño está completo y que la herramienta calcula lo que el diseño especifica.
  - Elimina IV06–IV09.
- **3.9 Consideraciones éticas:**
  - Quedan cuatro compromisos.
  - Elimina "Protección de los expertos" completo.
  - En "Transparencia de los criterios", quita "y expertos".
  - En "Uso de herramientas de IA", quita "y no se introducen en ellas las respuestas de los expertos".
- **3.10 Trazabilidad, Tabla 19:** la fila OE4 queda: "OE4. Elaborar las herramientas | Desarrollo de herramientas y pruebas técnicas | Plantilla en hoja de cálculo; casos de prueba; matriz de trazabilidad | Plantilla, matriz de escenarios y guía de aplicación; criterios CD01–CD05 | Sección 4.3; Anexos H e I".
- **3.11.1 Cronograma:** se mantienen las fechas extremas (26-11-2026 → 26-02-2027) y se redistribuye así:

  | Fase | Fechas |
  |---|---|
  | 1. Corpus y fichas por marco (OE1) | 26-11-2026 → 18-12-2026 |
  | 2. Matrices comparativas D1–D13 (OE2) | 07-12-2026 → 15-01-2027 |
  | 3. Diseño de la metodología (OE3) | 04-01-2027 → 05-02-2027 |
  | 4. Herramientas de aplicación: plantilla, escenarios y guía (OE4) | 25-01-2027 → 19-02-2027 |
  | Redacción final y revisión con la tutora | 22-02-2027 → 26-02-2027 |

  - Actualiza el párrafo y la **Figura 2**: quita las barras "Selección y calibración del panel" y "Fase 4: rondas Delphi y ajustes", y agrega "Fase 4: herramientas de aplicación".
  - **Tabla 20, puntos de control:**

    | PC | Fecha | Entregable | Criterio para continuar |
    |---|---|---|---|
    | 1 | 18-12-2026 | Corpus normativo y fichas de los seis marcos | Al menos tres tipos de fuente por marco, con URL y fecha |
    | 2 | 15-01-2027 | Matrices D1–D13 y síntesis | Cada celda con su fuente; reglas de clasificación aplicadas |
    | 3 | 05-02-2027 | Metodología diseñada (fases, escalas, reglas, requisitos) | CD01 y CD05 cumplidos |
    | 4 | 19-02-2027 | Plantilla, matriz de escenarios y guía de aplicación | CD02, CD03 y CD04 cumplidos |

- **3.11.2 Presupuesto:** quita "y las consultas al panel Delphi se realizan en línea". El total sigue en USD 80,00.
- **3.12 Justificación técnica:**
  - Reemplaza la tercera decisión ("Validación Delphi con criterios fijados de antemano…") por **"Alcance propositivo"**: la tesis entrega una metodología completamente especificada, trazable a la LOPDP y con herramientas probadas técnicamente, para que las instituciones la adopten. Su evaluación por expertos o su aplicación piloto requiere acceso a instituciones y plazos que exceden este trabajo, y se plantea como continuación.
  - Reescribe el párrafo de la objeción: el trabajo no afirma que la metodología haya reducido el riesgo de ninguna institución. Afirma que sus elementos responden a obligaciones de la LOPDP y a soluciones probadas en otros marcos, y que su herramienta calcula correctamente. Quita "y que expertos con competencia acreditada la juzgan válida".

### Capítulo IV (Resultados)

- **Introducción:**
  - La tesis del capítulo queda: una metodología conforme a la LOPDP gana fundamento cuando cada elemento se puede rastrear hasta una obligación de la ley ecuatoriana y hasta una solución probada en otro marco, y cuando se acompaña de herramientas que una universidad puede aplicar por sí misma.
  - Orden: análisis comparado (OE1 y OE2), metodología (OE3) y herramientas de aplicación (OE4).
  - Actualiza el estado: "a la fecha de corte, el análisis comparado está en ejecución".
- **4.1 Resultados del análisis comparado:** sin cambios. Donde dice "permite verificar el indicador IV05 (Tabla 18)", cambia por "CD05 (Sección 3.8)".
- **4.2 Metodología propuesta (OE3):**
  - Intro: quita "y con las observaciones del panel Delphi (Sección 4.3)".
  - En 4.2.1, los productos 3, 4 y 5 (plantilla, matriz de escenarios y guía) se mencionan y remiten a la nueva **Sección 4.3**.
  - En las tablas del diseño, cambia estas celdas:
    - D7 ("Se diseñan y se someten al juicio de expertos") → "Se diseñan a partir de los requisitos y de la matriz de trazabilidad".
    - G1 ("Se diseña y se calibra con el panel Delphi") → "Se diseña a partir de la guía de la SPDP y del análisis comparado".
    - G9 ("Procedimiento documentado y validado por…") → "Procedimiento documentado y trazable a los arts. 43 y 46 de la LOPDP".
  - Busca "la versión inicial que el panel Delphi revisará y calibrará" y cámbiala por "la versión propuesta, que cada institución ajusta a su contexto en la fase P".
  - **La estimación por expertos calibrados (Delphi y Brier, Ecuaciones 3 y 4) SE QUEDA** (uso B). Solo revisa que diga "expertos de la propia institución" y "calibrar", nunca "validar la metodología".
  - Mueve **4.2.6 Pruebas técnicas de la plantilla** a la nueva Sección 4.3.
  - En 4.2.7 (justificación técnica), cambia "validadas con el puntaje de Brier" por "calibradas con el puntaje de Brier". Reescribe el párrafo final de la objeción sin "validada por expertos" ni "que expertos calibrados la juzgan válida" ni "qué parte depende de la evaluación del panel". Cierra con: la propuesta está completamente especificada, su herramienta es correcta y queda disponible para que cualquier universidad la adopte.
- **4.3 Resultados de la validación Delphi (OE4): ELIMINAR COMPLETA**, incluidas las Tablas 40, 41, 42, 43 y 44. Reemplázala por:
  - **4.3 Herramientas de aplicación (OE4)**, con estas subsecciones:
    - 4.3.1 Plantilla de matriz de riesgos: las 15 hojas, listas, fórmulas y formato condicional; remite al Anexo H.
    - 4.3.2 Matriz de escenarios sectoriales: los 15 escenarios; remite a la Sección 4.2.4.
    - 4.3.3 Guía de aplicación: roles, pasos, entradas y productos; remite al Anexo I.
    - 4.3.4 Pruebas técnicas de la plantilla: la antigua 4.2.6 con su Tabla 39. Quita el primer párrafo que distingue pruebas técnicas de "validación metodológica"; deja solo que comprueban que la plantilla calcula lo que el diseño especifica.
    - 4.3.5 Criterios de completitud del diseño: tabla con CD01–CD05 y su estado. Llena solo lo que ya tiene evidencia en la tesis: CD02, porque las 1 150 fórmulas se evaluaron sin errores, y CD03, porque los 6 casos de prueba resultaron correctos. Los criterios que dependen del análisis comparado quedan con "—". **No inventes valores.**
- **4.4 Síntesis de resultados:** quita toda mención a la validación, el panel o las rondas. La síntesis cubre análisis comparado, metodología y herramientas.

### Capítulo V

- **5.1 Conclusiones:**
  - Reemplaza la conclusión del objetivo específico 4 ("Se definieron el panel Delphi…") por una sobre las herramientas: plantilla con 1 150 fórmulas sin errores, 6 de 6 casos de prueba correctos, 15 escenarios sectoriales y guía de aplicación que una universidad puede seguir sin leer el resto de la tesis.
  - Quita "depende de las rondas Delphi programadas en febrero".
- **5.2 Limitaciones:** la primera queda: *la metodología es una propuesta de diseño: no se aplicó en una institución real ni se evaluó externamente, por lo que su eficacia en una universidad concreta no se demuestra en este trabajo*.
- **5.3 Recomendaciones:**
  - Dirígelas a las universidades que la adopten: empezar por la fase P y la fase 0, conformar el equipo (delegado, TI, jurídico), usar la plantilla y la guía.
  - Dirígelas también a la SPDP: guías sectoriales para educación.
- **5.4 Trabajos futuros:**
  - La primera línea queda como **evaluación de la metodología**: juicio de expertos (por ejemplo, Delphi con V de Aiken) y aplicación piloto en una o más universidades.
  - Mencionarla aquí es correcto: es continuación, no parte de esta tesis.
  - Quita "que se completará en el periodo previsto".

### Anexos

- **Eliminar el Anexo H** (instrumento de validación Delphi) y el **Anexo I** (perfiles, competencia y consentimiento de los expertos).
- **Renombrar:** el antiguo J (plantilla) pasa a **Anexo H** y el antiguo K (guía de aplicación) pasa a **Anexo I**. Actualiza **todas** las referencias cruzadas (`\ref`, `\label`, textos "Anexo J" y "Anexo K" escritos a mano) en todo el documento.
- **Dentro de la guía de aplicación** (antiguo K, ahora I): **se conservan K.9, formulario de estimación Delphi, y K.10, calibración de los expertos de estimación** (uso B), con su nueva numeración I.9 e I.10. Revisa que su objetivo diga "estimar la probabilidad" o "calibrar", no "validar la metodología".
- En la tabla de hojas de la plantilla, las hojas **"Delphi"** y **"Brier"** se quedan.

### Bibliografía

- Elimina las referencias que queden **sin ninguna cita** tras los cambios. Lo más probable es que sean [117] (coeficiente de competencia experta) y [118] (Aiken).
- [116] (Okoli y Pawlowski, Delphi) y [119] (Kendall) **se quedan solo si siguen citados** en la herramienta de estimación (uso B). Compruébalo; no supongas.
- Deja que BibTeX o biblatex renumere. Si la bibliografía está escrita a mano, renumera en orden de aparición, como exige IEEE.

---

## Verificación obligatoria antes de terminar

1. **Compila el PDF** (`pdflatex` + `bibtex`/`biber` + `pdflatex` ×2, o el flujo que use el proyecto) **sin errores** y sin referencias "??" ni citas indefinidas.
2. **Búsqueda de restos.** Ejecuta una búsqueda (sin distinguir mayúsculas) en todos los `.tex` y `.bib` de: `validaci`, `validar`, `validad`, `Aiken`, `competencia experta`, `panel`, `experto`, `ronda`, `Delphi`, `IV0`, `OE4`, `juicio de expertos`, `Anexo J`, `Anexo K`.
   - **Permitidas solo:** "Delphi", "experto", "ronda" y "panel" dentro de la estimación de probabilidad del uso B (Secc. 4.2.3, hojas Delphi y Brier, anexos I.9 e I.10); "Delphi" en trabajos futuros (5.4) y en 2.8; "validaron" o "validado" en antecedentes del capítulo II (trabajos de otros autores, por ejemplo Maguraushe et al.); "OE4" con el texto nuevo.
   - **Cualquier otra aparición es un error:** corrígela.
3. **Título intacto:** confirma que el título es exactamente el original en la portada, el resumen y el abstract.
4. **Coherencia de los cuatro objetivos:** el OE4 nuevo aparece igual en 1.4, en las preguntas directrices, en la Tabla 17, en la Tabla 19, en el cronograma, en el capítulo IV y en las conclusiones.
5. **Índices:** desaparecen las ecuaciones 1 y 2 de validación, y las ecuaciones de estimación (Brier y ponderación) se renumeran bien.
6. **Informe final** con:
   - lista de secciones modificadas o eliminadas;
   - tablas, ecuaciones y anexos eliminados o renumerados;
   - referencias bibliográficas eliminadas;
   - resultado de la búsqueda de restos (cada aparición permitida, con su justificación);
   - número de páginas antes y después.
