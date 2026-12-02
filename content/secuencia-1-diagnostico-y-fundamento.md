# Secuencia 1 — Diagnóstico y fundamento: prototipo multimodal y comunidad

> **Documento de trabajo · versión 0.1 (borrador)**
> Proyecto: *[nombre del proyecto]*
> Secuencia: 1 de [N] — *Diagnóstico y fundamento*
> Artefacto central: prototipo multimodal + comunidad de aprendizaje
> Insumos: matriz de alineamiento del proyecto · apartado *Learning Analytics y protección de datos*

**Nota de trazabilidad.** Este borrador se organiza a partir de los tres insumos solicitados: (a) el diagnóstico y fundamento de la secuencia, (b) los requerimientos derivados de la matriz de alineamiento y (c) el apartado de Learning Analytics y protección de datos. Las celdas marcadas con `[…]` o `«…»` corresponden a datos que deben tomarse literalmente del documento fuente (*proyecto final*); el resto es propuesta de redacción y estructura para revisión.

---

## 0. Ficha de la secuencia

| Elemento | Definición |
|---|---|
| Nombre | Diagnóstico y fundamento |
| Propósito | Establecer la línea base del problema, el marco conceptual y los requerimientos verificables del prototipo multimodal y de la comunidad. |
| Duración | `[n]` semanas / `[n]` sesiones |
| Población | `[perfil del estudiantado: nivel, programa, número, modalidad]` |
| Rol docente | Diseñador de experiencias y facilitador de la comunidad |
| Rol del estudiante | Participante, co-diseñador y fuente primaria de evidencia |
| Evidencia integradora | `[informe de diagnóstico + especificación de requerimientos del prototipo]` |
| Articulación con matriz de alineamiento | Aporta la línea base y los requerimientos que habilitan las secuencias 2–N |
| Articulación con Learning Analytics | Define qué se observará, con qué indicadores y bajo qué garantías de protección de datos |

---

## 1. Resumen ejecutivo

La Secuencia 1 cumple tres funciones dentro del proyecto: **diagnosticar** la situación de partida, **fundamentar** las decisiones de diseño del prototipo multimodal y de la comunidad, y **especificar** los requerimientos que harán verificable el resto de la propuesta.

El diagnóstico identifica las brechas de participación, accesibilidad y retroalimentación que el prototipo debe resolver. El fundamento conecta esas brechas con un marco de multimodalidad, aprendizaje situado y comunidad de práctica, y con los principios de Diseño Universal para el Aprendizaje (DUA). Los requerimientos se derivan de la matriz de alineamiento —resultado de aprendizaje → evidencia → actividad → instrumento → requerimiento técnico— de modo que ningún componente del prototipo quede sin justificación pedagógica ni ningún resultado quede sin evidencia. Finalmente, el apartado de Learning Analytics fija los eventos e indicadores mínimos y la protección de datos establece las condiciones de licitud, minimización, retención y ejercicio de derechos que hacen sostenible la analítica educativa.

**Resultado esperado:** un documento de diagnóstico y fundamento aprobado, con matriz de alineamiento poblada y un catálogo de requerimientos priorizado (`MoSCoW`), listo para alimentar el diseño de la Secuencia 2.

---

## 2. Diagnóstico

### 2.1 Contexto y problema

- **Contexto institucional:** `[programa, modalidad, recursos tecnológicos disponibles, conectividad]`
- **Situación observada:** `[descripción del problema: baja interacción, barreras de acceso, retroalimentación tardía, baja permanencia, etc.]`
- **Brecha central que aborda el proyecto:** `[enunciado en una frase]`
- **Por qué un prototipo multimodal:** el problema no se resuelve con un único canal; requiere combinar texto, audio, imagen/video e interacción social para ampliar las formas de participación.

### 2.2 Preguntas de diagnóstico

1. ¿Qué obstáculos concretos enfrenta el estudiantado para participar y demostrar aprendizaje?
2. ¿Qué canales (leer, escuchar, ver, hablar, producir, colaborar) están subutilizados hoy?
3. ¿Qué prácticas de comunidad existen y cuáles podrían escalarse?
4. ¿Qué datos se producen hoy y cuáles haría falta producir para decidir mejor?
5. ¿Qué condiciones de protección de datos y consentimiento ya están resueltas?

### 2.3 Instrumentos y fuentes

| Fuente | Instrumento | Qué evidencia aporta | Responsable | Momento |
|---|---|---|---|---|
| Estudiantado | Encuesta de percepción y hábitos | Preferencias de canal, barreras, disponibilidad | Docente | Semana `[1]` |
| Estudiantado | Grupo focal (n=`[6–8]`) | Significados sobre participación y comunidad | Docente | Semana `[2]` |
| Docentes | Entrevista semiestructurada | Prácticas de retroalimentación y evaluación | Docente | Semana `[2]` |
| Evidencia de plataforma | Revisión de interacciones (agregada) | Línea base de participación | Analista | Semana `[2]` |
| Documentos | Revisión del syllabus y matriz de alineamiento | Coherencia interna del diseño | Docente | Semana `[1]` |

> **Regla de oro:** toda evidencia de diagnóstico se recoge de forma agregada o seudonimizada; ninguna cita textual se publica sin consentimiento explícito (ver §5).

### 2.4 Hallazgos esperados y su traducción en requerimientos

| Hallazgo (plantilla) | Implicación de diseño | Requerimiento asociado |
|---|---|---|
| Predominio de un solo canal de participación | Multimodalidad como opción, no como adorno | RF-03, RF-04 |
| Retroalimentación tardía o unidireccional | Ciclos cortos y visibles de feedback | RF-06 |
| Baja sensación de pertenencia | Mecánicas de comunidad y reconocimiento | RF-07, RF-08 |
| Barreras de accesibilidad | DUA y accesibilidad desde el diseño | RNF-02 |
| Datos dispersos o sin gobernanza | Analítica mínima y protegida | RD-01 a RD-05 |

### 2.5 Línea base (indicadores de partida)

| Indicador | Definición operativa | Valor base | Meta de la secuencia |
|---|---|---|---|
| Participación activa | % de estudiantes con ≥1 contribución semanal | `[ ]` | `[ ]` |
| Cobertura de canales | N.º de canales distintos usados por estudiante | `[ ]` | `[ ]` |
| Retroalimentación oportuna | % de entregas con feedback en ≤ `[n]` días | `[ ]` | `[ ]` |
| Accesibilidad percibida | Ítems de encuesta (escala 1–5) | `[ ]` | `[ ]` |
| Pertenencia a la comunidad | Ítem de sentido de comunidad (1–5) | `[ ]` | `[ ]` |

---

## 3. Fundamento

### 3.1 Marco conceptual

1. **Multimodalidad.** El aprendizaje se construye y se expresa por múltiples modos (lingüístico, visual, auditivo, gestual, espacial). El prototipo debe permitir *entrar* y *demostrar* por más de un modo, no solo traducir el mismo contenido a otro formato.
2. **Aprendizaje situado y auténtico.** Las tareas se anclan en problemas reales del contexto; la evaluación recoge desempeño en situación, no solo recuerdo.
3. **Comunidad de práctica (Wenger).** Dominio compartido, práctica conjunta y repertorio común. La comunidad no es un foro accesorio: es una condición del diseño.
4. **Diseño Universal para el Aprendizaje (DUA).** Múltiples medios de representación, de acción y expresión, y de implicación. Se traduce en requerimientos no funcionales verificables.
5. **Evaluación para el aprendizaje y analítica.** La evidencia se usa para decidir y retroalimentar, no solo para calificar.

### 3.2 Principios de diseño derivados

| Principio | Consecuencia concreta en el prototipo |
|---|---|
| Equivalencia de modos | Cada resultado de aprendizaje admite al menos dos formas válidas de demostración |
| Participación de bajo umbral | Contribuir debe costar menos que abstenerse (1 clic, audio de 30 s, reacción) |
| Visibilidad del progreso | El estudiante ve su avance y el de la comunidad |
| Trazabilidad pedagógica | Cada funcionalidad responde a un requerimiento de la matriz |
| Privacidad por diseño | Solo se recoge el dato necesario para un indicador declarado |

### 3.3 Rol de la comunidad

La comunidad se concibe en tres capas: **grupo-clase** (coordinación y normas), **equipos** (producción colaborativa) y **red abierta** (audiencia y retroalimentación externa cuando aplique). La Secuencia 1 define las normas de convivencia, los roles rotativos y las rutinas de interacción que las secuencias siguientes escalan.

---

## 4. Requerimientos derivados de la matriz de alineamiento

### 4.1 Matriz de alineamiento (estructura)

| # | Resultado de aprendizaje | Competencia | Evidencia de aprendizaje | Actividad | Instrumento / criterio | Requerimiento del prototipo | Indicador de logro |
|---|---|---|---|---|---|---|---|
| RA1 | `[…]` | `[…]` | `[…]` | `[…]` | `[…]` | RF-`[ ]` | `[…]` |
| RA2 | `[…]` | `[…]` | `[…]` | `[…]` | `[…]` | RF-`[ ]` | `[…]` |
| RA3 | `[…]` | `[…]` | `[…]` | `[…]` | `[…]` | RF-`[ ]` | `[…]` |

**Regla de consistencia:** no se aprueba un requerimiento sin RA asociado; no se declara un RA logrado sin evidencia e instrumento definidos.

### 4.2 Requerimientos funcionales del prototipo multimodal

| ID | Requerimiento | Prioridad | RA vinculado | Criterio de aceptación |
|---|---|---|---|---|
| RF-01 | Registro y perfil mínimo del participante (seudónimo visible) | Must | RA1 | Alta en ≤ 2 min, sin datos sensibles |
| RF-02 | Publicación de consignas en texto, audio e imagen/video | Must | RA1 | Tres formatos equivalentes disponibles por consigna |
| RF-03 | Entrega multimodal (texto, audio, video, imagen) | Must | RA2 | Al menos 3 formatos aceptados y reproducibles |
| RF-04 | Transcripción/captions automáticas con edición manual | Should | RA2 | Cobertura ≥ 95 % de audios publicados |
| RF-05 | Retroalimentación con rúbrica y comentarios por criterio | Must | RA2 | Rúbrica visible antes de la entrega |
| RF-06 | Espacios de comunidad: hilos, equipos, reacciones | Must | RA3 | Contribución en ≤ 2 pasos |
| RF-07 | Reconocimiento de aportes (insignias/badges) | Could | RA3 | Aportes visibles en perfil |
| RF-08 | Tablero personal de progreso | Should | RA1–RA3 | Muestra avance por RA |
| RF-09 | Exportación de evidencias del estudiante | Should | Todos | Exportación en formato abierto |

### 4.3 Requerimientos no funcionales

| ID | Requerimiento | Criterio verificable |
|---|---|---|
| RNF-01 | Accesibilidad WCAG 2.2 AA | Auditoría sin errores críticos; navegación por teclado |
| RNF-02 | Multi-dispositivo y bajo consumo de datos | Carga útil < `[1.5]` MB en vista de consigna; usable en móvil |
| RNF-03 | Disponibilidad | ≥ `[99]` % en periodo académico |
| RNF-04 | Usabilidad | SUS ≥ `[75]` en prueba con `[n]` usuarios |
| RNF-05 | Interoperabilidad | Alineado a LTI 1.3 / xAPI cuando aplique |
| RNF-06 | Idioma y legibilidad | Textos en lectura clara; nivel `[B1/B2]` |
| RNF-07 | Sostenibilidad | Coste operativo y mantenimiento documentados |

### 4.4 Requerimientos de datos

| ID | Requerimiento | Criterio verificable |
|---|---|---|
| RD-01 | Catálogo de datos con finalidad declarada por campo | 100 % de campos con finalidad, base legal y retención |
| RD-02 | Minimización y seudonimización | Sin PII en tableros analíticos |
| RD-03 | Consentimiento informado granular | Revocable; registro de versión y fecha |
| RD-04 | Retención y borrado | Plazos definidos y borrado verificable |
| RD-05 | Control de acceso por rol | Mínimo privilegio; registro de accesos |

### 4.5 Priorización

| Prioridad | Criterio | Requerimientos |
|---|---|---|
| Must | Sin esto la secuencia no se puede ejecutar | RF-01, RF-02, RF-03, RF-05, RF-06, RNF-01, RD-01…05 |
| Should | Alto valor, admite solución manual temporal | RF-04, RF-08, RF-09, RNF-02, RNF-04 |
| Could | Mejora la experiencia | RF-07, RNF-05 |
| Won't (esta versión) | Fuera de alcance | `[p. ej., app nativa, analítica predictiva]` |

---

## 5. Learning Analytics y protección de datos

### 5.1 Preguntas de indagación

| # | Pregunta | Decisión que habilita | Indicador |
|---|---|---|---|
| LA-1 | ¿Quiénes participan y por qué canales? | Ajustar consignas y canales | Cobertura de canales |
| LA-2 | ¿Dónde se detiene el estudiantado? | Rediseñar puntos de fricción | Abandono por paso |
| LA-3 | ¿La retroalimentación llega a tiempo? | Reasignar carga docente | Oportunidad de feedback |
| LA-4 | ¿La comunidad se sostiene? | Activar rutinas de moderación | Densidad y reciprocidad de interacción |
| LA-5 | ¿Los resultados se distribuyen sin sesgos? | Revisar accesibilidad y equidad | Brecha por subgrupo agregado |

### 5.2 Modelo de eventos (xAPI mínimo)

| Evento | Verbo | Objeto | Propiedades mínimas | Uso |
|---|---|---|---|---|
| Consigna vista | `experienced` | Consigna `[id]` | formato, canal | LA-1, LA-2 |
| Entrega realizada | `submitted` | Evidencia `[id]` | formato, RA, versión | LA-1, LA-5 |
| Feedback emitido | `commented` | Evidencia `[id]` | criterio, latencia | LA-3 |
| Contribución a comunidad | `shared` | Hilo/equipo `[id]` | tipo, respuesta a | LA-4 |
| Reacción/reconocimiento | `interacted` | Aporte `[id]` | tipo | LA-4 |
| Acceso al tablero | `viewed` | Tablero `[id]` | rol | Uso del tablero |

**Regla:** cada evento debe responder a una pregunta de §5.1; si no, no se instrumenta.

### 5.3 Indicadores y tablero

| Indicador | Fórmula | Corte | Audiencia | Nivel de agregación |
|---|---|---|---|---|
| Participación activa | estudiantes con ≥1 evento `submitted`/`shared` / total | Semanal | Docente | Curso |
| Cobertura de canales | canales distintos por estudiante (media) | Quincenal | Docente | Curso |
| Oportunidad de feedback | mediana de horas entre `submitted` y `commented` | Semanal | Docente/Coord. | Curso |
| Reciprocidad | respuestas recibidas por aporte | Semanal | Docente | Equipo |
| Brecha de logro | diferencia de logro entre subgrupos (agregado) | Fin de secuencia | Coordinación | Subgrupo |

**Ciclo de acción:** observar → interpretar con el grupo → ajustar una decisión concreta → registrar el cambio. Sin este ciclo, el tablero no se justifica.

### 5.4 Protección de datos

| Dimensión | Definición para el proyecto |
|---|---|
| Marco aplicable | `[jurisdicción]`: p. ej., Ley 1581 de 2012 y Decreto 1377 de 2013 (Colombia); RGPD/UE si hay estudiantes en la UE; normativa institucional |
| Base de licitud | Consentimiento informado y, cuando aplique, interés legítimo educativo documentado |
| Principios | Licitud, finalidad, minimización, exactitud, limitación de conservación, integridad y confidencialidad, responsabilidad demostrada |
| Datos sensibles | No se recogen salvo necesidad justificada y consentimiento explícito; categorías excluidas: `[salud, biometría, origen étnico, etc.]` |
| Roles | Responsable: `[institución]`; encargado: `[proveedor/plataforma]`; delegado de protección de datos: `[…]` |
| Retención | Datos identificables: `[1]` año académico; agregados: `[3]` años; luego anonimización |
| Seguridad | Cifrado en tránsito y reposo, MFA para roles administrativos, registro de auditoría, copias de respaldo |
| Derechos | Acceso, rectificación, supresión, oposición, portabilidad; canal `[correo]` y plazo `[15]` días hábiles |
| Evaluación de impacto (EIPD) | Obligatoria si hay perfilado o datos sensibles; versión `[fecha]` |
| Terceros | Contratos de encargo de tratamiento; sin transferencias internacionales sin garantías |
| Transparencia | Aviso de privacidad en lenguaje claro antes del primer registro |
| Menores de edad | `[aplica/no aplica]`; consentimiento de tutores si corresponde |

### 5.5 Privacidad por diseño en el prototipo

- **Seudonimización en origen:** el tablero opera con `student_id` opaco; el nombre solo se resuelve en la vista del docente.
- **Agregación mínima:** no se muestran celdas con menos de `[5]` estudiantes.
- **Sin perfilado oculto:** ningún indicador se usa para decisiones de alto impacto sin revisión humana.
- **Derecho a la explicación:** el estudiante puede ver qué datos suyos alimentan cada indicador.
- **Botón de borrado:** solicitud de supresión en un clic, con confirmación y trazabilidad.

---

## 6. Verificación de la secuencia

| Requerimiento | Cómo se verifica | Momento | Evidencia |
|---|---|---|---|
| RA1–RA3 alineados | Revisión por pares de la matriz | Semana `[3]` | Matriz firmada |
| RF-02, RF-03 | Prueba funcional con 3 formatos | Semana `[4]` | Registro de prueba |
| RNF-01 | Auditoría de accesibilidad | Semana `[4]` | Informe axe/WAVE |
| RD-01…RD-05 | Revisión del catálogo de datos | Semana `[3]` | Catálogo aprobado |
| LA-1…LA-5 | Prueba de instrumentación (eventos en tablero) | Semana `[5]` | Captura de tablero |

---

## 7. Entregables

1. Informe de diagnóstico con línea base e instrumentos aplicados.
2. Marco de fundamento (3–5 páginas) con referencias.
3. Matriz de alineamiento poblada y aprobada.
4. Catálogo de requerimientos priorizado (RF, RNF, RD) con criterios de aceptación.
5. Especificación de analítica: preguntas, eventos, indicadores y tablero.
6. Aviso de privacidad, registro de consentimiento y catálogo de datos.

---

## 8. Riesgos y mitigaciones

| Riesgo | Prob. | Impacto | Mitigación |
|---|---|---|---|
| Diagnóstico con baja participación | Media | Alto | Muestreo oportunista + incentivo no académico |
| Requerimientos sin trazabilidad al RA | Media | Alto | Revisión de consistencia obligatoria |
| Exceso de instrumentación | Alta | Medio | Regla «un evento, una pregunta» |
| Datos personales innecesarios | Media | Alto | Catálogo con finalidad y minimización |
| Brecha digital del estudiantado | Media | Alto | Versión ligera y alternativas sin conexión |

---

## 9. Preguntas abiertas

1. ¿Cuál es la jurisdicción y la normativa institucional aplicable?
2. ¿Hay menores de edad en la población?
3. ¿La plataforma actual permite xAPI/LTI o se requiere intermediario?
4. ¿Qué plazos de retención exige la institución?
5. ¿Qué RA de la matriz son evaluables en esta secuencia y cuáles se difieren?

---

## Anexo A · Glosario

- **DUA:** Diseño Universal para el Aprendizaje.
- **xAPI:** estándar de registro de experiencias de aprendizaje.
- **LTI:** interoperabilidad entre plataformas y herramientas.
- **Seudonimización:** sustitución de identificadores directos por claves reversibles solo con control de acceso.
- **EIPD:** evaluación de impacto en protección de datos.

## Conexiones conceptuales

El diagnóstico activa [[Conocimientos previos]] para fundamentar decisiones en [[Aprendizaje situado]] y [[Multimodalidad]]. La comunidad se diseña como [[Comunidad de práctica]], no como foro accesorio. Los requerimientos deben mantener [[Alineamiento constructivo]] y ser accesibles mediante [[Diseño Universal para el Aprendizaje (DUA)]]. El seguimiento se apoya en [[Learning Analytics]] con límites de [[Privacidad por diseño]].

Ver también: [[Mapa de conocimiento — Proyecto pedagógico]] · [[Arquitectura-didactica]] · [[secuencia-calidad-accesibilidad-defensa]] · [[Hackathon educativo y aprendizaje significativo]]
