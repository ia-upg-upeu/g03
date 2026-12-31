# g03 – Generador de ejercicios personalizados de la estructura repetitiva PARA en Pseudocodigo

| | |
|---|---|
| **Grupo** | g03 |
| **Integrantes** | Edwar Abril Saire Peralta (Edwar-2026) |
| **Cliente** | Docentes y estudiantes de primer año de ingeniería en cursos introductorios de programación y algoritmos (como Principios de Algoritmos / Fundamentos de Programación), donde PSeInt se utiliza para construir lógica algorítmica en pseudocódigo antes de pasar a un lenguaje formal. |
| **Modalidad** | texto |
| **Estado** | CP1 ☑ · CP2 ☑ · Artículo ☑ · CP3 ☑ · CP4 ☑ · Final ☐ |

## 1. Problema y cliente (CP1)

**Cliente y perfil de usuario:** Docentes y estudiantes de primer año de ingeniería en cursos introductorios de programación y algoritmos (como Principios de Algoritmos / Fundamentos de Programación), donde se utiliza algoritmos en pseudocódigo en español para construir la lógica de programación antes de pasar a un lenguaje formal. Dentro del sílabo, la Estructura repetitiva PARA exige integrar bases previas (variables, secuencialidad y condicionales) con contadores, límites de iteración y acumuladores.

**Necesidad:** A partir de la observación directa del proceso actual en primer año de ingeniería, los estudiantes reciben guías estáticas e iguales para todos pese a tener ritmos distintos de aprendizaje, conocimientos previos heterogéneos, intereses variados y tiempos de resolución diferentes. Los enunciados dificultan la comprensión inicial, y elaborar variantes graduadas en básico, intermedio y avanzado con contextos cercanos y soluciones verificadas en sintaxis estricta de PSeInt consume un tiempo difícil de sostener en clase. Esta situación ocurre a lo largo de todos los temas del curso de Principios de Algoritmos —evidenciada en el uso actual de guías de práctica de laboratorio con listados únicos de ejercicios en PSeInt para toda la sección—, pero en este proyecto piloto se acota inicialmente a la estructura repetitiva PARA.

**Objetivo del proyecto:** Generar, mediante un modelo de lenguaje ajustado con QLoRA, ejercicios personalizados de la estructura repetitiva PARA en Pseudocodigo para estudiantes de primer año de ingeniería, como alternativa a las guías estáticas iguales para todos. El proyecto se centra en la generación de los ejercicios, no en la evaluación de las respuestas de los estudiantes.

**Entrada, flujo de uso y salida:**
- **Entrada:** Todo estudiante inicia por defecto en el nivel básico de la Estructura repetitiva PARA (con progresión o selección posterior hacia intermedio y avanzado), acompañado de un perfil inicial capturado una sola vez en base a los siguientes puntos:
  - Pasatiempo o actividad en tiempo libre (por ejemplo: escuchar música, jugar videojuegos, ver series/películas, dibujar, cocinar, leer o salir con amigos).
  - ¿Cuál es tu materia favorita? (Matemáticas, Física, Química, Biología, Historia, Lenguaje, Arte, Economía, Informática, etc.).
  - Edad: Sirve para calibrar el tono y el tipo de situación cotidiana (más juvenil o más adulta/práctica) sin cambiar la dificultad algorítmica del nivel (básico, intermedio, avanzado).
- **Flujo de uso:**
  - El estudiante registra su perfil inicial en la interfaz e inicia obligatoriamente en el nivel básico. No se solicita la experiencia previa en programación: todos inician en el nivel básico y el nivel se ajusta con los resultados que el sistema registra en cada conjunto de ejercicios.
  - El Agente Generador construye los prompts estructurados combinando las reglas pedagógicas del nivel actual con el perfil del alumno, y el modelo ajustado con QLoRA genera un conjunto de 3 ejercicios contextualizados con su respectiva solución de referencia en Pseudocodigo en español.
  - El estudiante resuelve los 3 ejercicios escribiendo su respuesta en la interfaz. Después de enviar cada respuesta, la interfaz le muestra la solución de referencia guardada en la base de datos, rotulada como "solución de referencia: no es la única posible", para que la compare con la suya y marque si considera que resolvió correctamente el ejercicio. El sistema no evalúa automáticamente si la respuesta es correcta: en el flujo principal esa decisión la toma el estudiante. Como plan B el docente revisa la respuesta del estudiante junto con la solución de referencia y registra el veredicto (correcto o incorrecto) en una pantalla propia; el resto del flujo no cambia, porque la regla de progresión solo necesita saber cuántos ejercicios se resolvieron.
  - **Regla de progresión:** una herramienta del Agente Generador cuenta cuántos de los 3 ejercicios fueron marcados como correctos (por el estudiante o, en el plan B, por el docente). Si son 3 de 3, el agente pasa al siguiente nivel (básico → intermedio → avanzado) y genera 3 nuevos ejercicios; si son 2 o menos, se mantiene en el mismo nivel y genera 3 ejercicios de refuerzo con distintos enunciados. Para evitar que los ejercicios se repitan, el agente consulta en la base de datos los enunciados ya entregados al estudiante, los incluye en la instrucción al modelo con la indicación de no repetirlos y descarta cualquier enunciado generado que coincida con uno ya guardado. Si el estudiante resuelve correctamente los 3 ejercicios del nivel avanzado, el sistema da por finalizado el tema PARA y muestra un mensaje de cierre; el paso al siguiente tema (MIENTRAS) y, luego, REPETIR corresponde a la versión completa del proyecto de investigación y no forma parte de este prototipo.
- **Salida:** Tres enunciados de ejercicios contextualizados y calibrados al nivel actual (básico, intermedio o avanzado). El sistema genera también la solución de referencia de cada ejercicio en sintaxis estricta de Pseudocodigo en español, que se guarda oculta en la base de datos y se muestra al estudiante solo después de que envía su respuesta, como material de comparación; mostrarla antes invalidaría el ejercicio. Además, se registran en la base de datos la respuesta del estudiante y su veredicto.

**Validación de la salida del modelo y ejercicio de reserva:**
Un modelo de lenguaje ajustado con QLoRA no garantiza que cada respuesta cumpla la forma esperada: el adaptador aumenta la probabilidad de que el modelo escriba en la sintaxis de PSeInt, pero no la asegura, por lo que pueden aparecer estructuras incompletas (por ejemplo, un Para sin su FinPara), palabras de otros lenguajes o respuestas sin la solución separada del enunciado. Por ello, el Agente Generador incorpora un validador sintáctico, un programa con reglas fijas y sin inteligencia artificial. Un ejercicio se considera válido cuando el enunciado existe y está separado de la solución, y la solución en Psudocodigo cumple todas las reglas del validador, sin excepción. Si no las cumple, el agente solicita al modelo una nueva generación, hasta dos veces. Si tras la generación inicial y las dos regeneraciones el ejercicio sigue siendo inválido, el agente lo descarta, registra el fallo en la base de datos junto con las reglas incumplidas y, para que el estudiante no se quede sin ejercicio, entrega uno de reserva del mismo nivel, tomado del conjunto de ejemplos elaborados y verificados manualmente. La base de datos marca ese ejercicio como no generado por el modelo, de modo que no se mezcle con las métricas. Esta validación comprueba únicamente la forma de la solución, no su lógica: una solución bien escrita podría no resolver correctamente el enunciado, lo cual se declara como limitación del prototipo. El porcentaje de salidas con sintaxis válida se utiliza, además, como métrica para comparar el modelo ajustado frente a la línea base.

**Tabla de reglas del validador:**

| Regla | Por qué existe | ¿Para que sirve? |
|---|---|---|
| 1 | La salida trae enunciado y solución, ambos con contenido, y están separados | Sin uno de los dos, el ejercicio no sirve |
| 2 | La solución empieza con Algoritmo (o Proceso) y termina con FinAlgoritmo (o FinProceso), una sola vez | Detecta respuestas incompletas o cortadas a la mitad |
| 3 | Hay al menos un Para, y la cantidad de Para coincide con la de FinPara | El tema es la estructura PARA, y un Para sin cierre es un error común |
| 4 | Cada Para tiene la forma Para variable <- inicio Hasta fin ... Hacer | Revisa que el encabezado esté completo |
| 5 | No aparecen Mientras, Repetir ni Hasta Que | Estas estructuras quedan fuera del alcance de este proyecto |
| 6 | Si hay Si, la cantidad de Si coincide con la de FinSi | Se permite en el nivel avanzado, pero debe estar bien cerrado |
| 7 | Las variables usadas se declaran con Definir ... Como | Es parte de la sintaxis estricta que pide tu propuesta |
| 8 | Hay al menos un Escribir | Un ejercicio sin salida visible no sirve para practicar |
| 9 | No aparecen señales de otros lenguajes: print(, input(, for, while, int, def, return, llaves, ==, +=, ++ | Es el error típico de un modelo que mezcla lenguajes |

**Arquitectura prevista de la capa de IA generativa:**
Arquitectura de Agente Único Especializado (Agente Generador) —sin capa RAG— con Streamlit como interfaz, un LLM con adaptador QLoRA como motor generativo y persistencia ligera en base de datos relacional (PostgreSQL) donde se registran las generaciones, soluciones de referencia, respuestas, veredictos e historial. Se fundamenta en la necesidad de personalización por ritmo, interés y tiempo de resolución, las guías de práctica actuales y el ajuste fino eficiente en 4 bits de Dettmers et al. (2023). El agente dispone de cuatro herramientas: (a) armador de instrucciones, que combina el nivel actual, el perfil del estudiante y el historial; (b) validador sintáctico de PSeInt (9 reglas fijas), que revisa cada ejercicio y solución y, si falla, regenera hasta 2 veces antes de activar el ejercicio de reserva y registrar el fallo; (c) registro y consulta en base de datos para almacenar resultados y evitar enunciados repetidos; y (d) regla de progresión por nivel. Límites de acción y control humano: el agente solo genera y registra ejercicios; no evalúa respuestas ni modifica reglas pedagógicas, y el docente puede revisar los ejercicios generados y, en el plan B, registrar los veredictos. Métrica de la capa generativa: porcentaje de tandas de 3 ejercicios válidas con a lo sumo 2 regeneraciones, y latencia por tanda.

**Alcance hasta la presentación final:**
- **Sí se implementará:** Adaptador QLoRA especializado en la Estructura repetitiva PARA en Pseudocodigo para los 3 niveles (básico, intermedio, avanzado), el Agente Generador con validación sintáctica básica y registro en Base de Datos, el prototipo en Streamlit con una interfaz donde el estudiante compara su respuesta con la solución de referencia y decide si resolvió correctamente, y la comparativa frente al modelo base. Plan B, solo si el tiempo lo permite: pantalla para que el docente registre los veredictos.
- **No se implementará:** La evaluación automática de las respuestas de los estudiantes (ni por reglas ni por el modelo de lenguaje), porque el objetivo del proyecto es la generación de ejercicios y no la evaluación. Tampoco la orquestación multiagente completa (Agente Manager/Orquestador SMP y Agente Evaluador de respuestas libres), otros temas del sílabo (condicionales, MIENTRAS, REPETIR, arreglos, matrices o recursividad) ni pruebas longitudinales de un semestre con grupos de alumnos.

**PEAS del agente/aplicación**

| Desempeño | Entorno | Actuadores | Sensores |
|---|---|---|---|
| Porcentaje de un conjunto de 3 ejercicios válidas con a lo sumo 2 regeneraciones, latencia por tanda, porcentaje de ejercicios con sintaxis válida en PSeInt, porcentaje que cumple la estructura esperada y el nivel de dificultad, y similitud secundaria con la solución de referencia | Entorno educativo de cursos introductorios de programación y algoritmos (primer año de ingeniería, Pseudocodigo en español, estructura repetitiva PARA) con interfaz en Streamlit y base de datos relacional (PostgreSQL) | Genera y entrega conjuntos de 3 ejercicios contextualizados y calibrados al nivel (básico, intermedio, avanzado) junto con su solución de referencia en PSeInt, ejecuta validaciones/regeneraciones o ejercicio de reserva, y registra generaciones, respuestas, veredictos e historial en la base de datos | Perfil inicial del estudiante (pasatiempo/actividad en tiempo libre, materia favorita, edad), nivel actual, respuestas ingresadas por el estudiante, veredictos de corrección (del estudiante o, en plan B, del docente) e historial en la base de datos |

## 2. Artículo científico base (CP1 · validado por el profesor)

- **Referencia:** QLoRA: Efficient Finetuning of Quantized LLMs — Tim Dettmers, Artidoro Pagnoni, Ari Holtzman y Luke Zettlemoyer (2023, NeurIPS 2023; arXiv:2305.14314, https://arxiv.org/abs/2305.14314).
- **Idea central:** El método permite hacer ajuste fino de LLMs grandes conservando el rendimiento del ajuste completo de 16 bits, congelando los pesos base cuantizados en 4 bits y entrenando adaptadores de bajo rango.
- **Qué reproducimos o adaptamos:** Se utilizarán y adaptarán: Cuantización NormalFloat4 (NF4), que congela los pesos del modelo base en 4 bits para reducir drásticamente el consumo de VRAM; Doble Cuantización (Double Quantization), que cuantiza las constantes de cuantización para ahorrar memoria adicional; y Adaptadores de Bajo Rango (LoRA), que entrenan matrices adaptadoras ligeras sobre las capas lineales del transformador manteniendo fijos los pesos originales. Este artículo es el mismo que se expondrá en la actividad del 20/12/2026 y se somete a validación en este CP1; permite adaptar un modelo de 7.61B parámetros con bajo consumo de memoria en GPU orientando la salida hacia la estructura y sintaxis de Pseudocodigo para el tema PARA sin reentrenar todo el modelo.

## 3. Datos (CP2)

- **Fuente y licencia:** Corpus propio de 60 ejercicios de programación en pseudocódigo en español centrados en la estructura repetitiva `PARA` (`Para ... Hasta ... Hacer ... FinPara`), bajo licencia Apache 2.0.
- **Tamaño y partición:** 60 ejercicios en total, divididos en 48 de entrenamiento (80 %) y 12 de prueba (20 %). Subconjunto de validación y control formal de fuga de datos aún por definir.
- **Preprocesamiento:** Normalización de enunciados y soluciones de referencia en pseudocódigo en español, separación entre enunciado y solución, verificación de estructura `PARA` y depuración de referencias externas antes de evaluar.
- **Riesgos:** No se incluyen datos personales de estudiantes. Puede existir sesgo temático o de redacción según el reparto de contextos y el nivel de coincidencia literal en métricas automáticas.
- **Acceso y descarga:** Los archivos completos y archivos generados se alojan en Google Drive: https://drive.google.com/drive/folders/1ns5l9xKjCM2XndmIkQ-kPdSpotm3ii3e?usp=drive_link. Las instrucciones detalladas de descarga se indican en `data/README.md`. Al repositorio se suben el `README.md`, `data/README.md`, el código/notebooks y los archivos ligeros de prueba o resultados.

## 4. Línea base (CP2)

- **Modelo preentrenado elegido:** `Qwen/Qwen2.5-Coder-7B-Instruct` sin ajuste fino (sin adaptador QLoRA), ejecutado con `huggingface-hub>=0.25.0,<2.0`, `transformers`, `accelerate` y `bitsandbytes`.
- **Cómo se evaluó sin ajuste:** Evaluación *zero-shot* sobre los 12 ejercicios de prueba, guardando las salidas generadas en el Drive (https://drive.google.com/drive/folders/1ns5l9xKjCM2XndmIkQ-kPdSpotm3ii3e?usp=drive_link) y comparándolas frente a la referencia con métricas continuas en `[0.0, 1.0]` (`qwen_formato`, lógica de generación y `test_logica`).
- **Resultados de la línea base:** El formato estricto (`qwen_formato`) obtiene `0.0` sin ajuste fino. La lógica continua de las salidas generadas se ubica entre `0.5833` y `1.0000`, frente a `0.8333`–`0.9167` en `test_logica` (reflejando el límite de coincidencia literal de reglas/metadatos en la métrica automática y la necesidad de validar lógica con criterio humano).

| Modelo | Formato (`qwen_formato`) | Lógica continua (`[0.0, 1.0]`) | Observaciones |
|---|---|---|---|
| `Qwen/Qwen2.5-Coder-7B-Instruct` (sin QLoRA) | `0.0` | `0.5833` – `1.0000` (ref.: `0.8333` – `0.9167`) | Evaluado en 12 ejercicios de prueba; archivos generados en Drive; requiere QLoRA y validación para cumplir formato y consistencia. |

## 5. Mejora sobre la línea base (CP3)

- **Mejora acordada:** Ajuste fino eficiente mediante un adaptador **QLoRA** (cuantización en 4 bits NF4 con doble cuantización) acoplado al modelo base `Qwen2.5-Coder-7B-Instruct` para la generación de algoritmos en pseudocódigo en español, entrenado sobre 40 ejercicios y validado en 8 (`SEED = 42`, 3 épocas). **Fecha de avance:** 15/12/2026.
- **Descripción y parámetros principales:** Se aplicó aprendizaje supervisado usando la plantilla de chat de Qwen sobre enunciados estructurados por nivel (`B`, `I`, `A`), patrón algorítmico (`PARA`, contadores, acumuladores, condicionales) y parámetros contextuales. El entrenamiento y la evaluación se ejecutaron en Google Colab sobre los 12 ejercicios de prueba (`B04`–`A19`), comparando el dataset original (`Original`), la línea base sin ajustar (`QwenBase`) y el modelo ajustado (`QwenQLoRA`).
- **Repositorio del adaptador entrenado (Google Drive):** Debido a que el paquete del adaptador QLoRA pesa **142 MB** y supera el límite máximo de 100 MB por archivo permitido en GitHub, los pesos completos del adaptador se encuentran alojados para su descarga y revisión en Google Drive:
  - 🔗 [Carpeta del Adaptador QLoRA en Google Drive](https://drive.google.com/drive/folders/1ns5l9xKjCM2XndmIkQ-kPdSpotm3ii3e?usp=drive_link)
- **Artefactos subidos en este repositorio:**
  - Cuaderno de entrenamiento y evaluación: `src/project/3_ModeloFinal.ipynb`
  - Salidas generadas (12 casos de prueba): `src/project/qwen_qlora_generados_12.json`
  - Tabla comparativa en CSV: `src/project/tabla_comparativa_prueba_12.csv`
  - Análisis crítico del artículo base (Dettmers et al., 2023): `docs/Analisis Critico del Articulo Base - QLora.docx`

### Resumen comparativo frente a la línea base

| Modelo / versión | Métrica 1 (Formato) | Métrica 2 (Lógica) | Δ vs. línea base |
|---|---|---|---|
| Línea base (`Qwen2.5-Coder-7B-Instruct`) | 0.0000 | 0.9118 | — |
| Con la mejora (`Qwen + Adaptador QLoRA`) | 0.5833 | 0.8438 | Formato: **+0.5833** / Lógica: **-0.0680** |

### Resultados detallados por ejercicio de prueba (12 casos)

| ID | Nivel | Formato_Original | Logica_Original | Formato_QwenBase | Logica_QwenBase | Formato_QwenQLoRA | Logica_QwenQLoRA |
|---|---|---|---|---|---|---|---|
| B04 | B | 1 | 0.9167 | 0 | 1 | 0 | 0.8334 |
| B09 | B | 1 | 0.9167 | 0 | 0.9167 | 0 | 0.8333 |
| B14 | B | 1 | 0.8333 | 0 | 1 | 0 | 0.9167 |
| B19 | B | 1 | 0.8333 | 0 | 0.5833 | 0 | 0.5833 |
| I04 | I | 1 | 0.9167 | 0 | 1 | 1 | 0.9167 |
| I08 | I | 1 | 0.8333 | 0 | 0.875 | 1 | 0.9167 |
| I14 | I | 1 | 0.9167 | 0 | 0.9167 | 1 | 0.8333 |
| I19 | I | 1 | 0.9167 | 0 | 0.8333 | 1 | 0.75 |
| A04 | A | 1 | 0.9167 | 0 | 0.95 | 1 | 0.9167 |
| A08 | A | 1 | 0.9167 | 0 | 0.95 | 1 | 0.7917 |
| A14 | A | 1 | 0.9167 | 0 | 1 | 1 | 0.9167 |
| A19 | A | 1 | 0.9167 | 0 | 0.9167 | 0 | 0.9167 |
| **PROMEDIO (12)** | **-** | **1** | **0.8959** | **0** | **0.9118** | **0.5833** | **0.8438** |

### Nota:Estado del avance (Qwen + QLoRA)
- El avance de Qwen + QLoRA en esta rama (`cp3`) se mantiene **sin cambios en código ni resultados** respecto a lo subido la semana pasada.
- **Presentación:** domingo 27.

## 6. Aplicación con LLM/VLM: RAG y/o agentes (CP4)
- **Componentes:** Interfaz en Gradio (`app/`), recuperador RAG sobre `reglas_rag.txt`, modelo base `Qwen/Qwen2.5-Coder-7B-Instruct` (7.61B, 4-bit `NF4`) y adaptador QLoRA `adaptador_qwen_qlora` (~142 MB desde Google Drive).
- **Herramientas del agente:** Ninguna; no se usan agentes autónomos ni herramientas externas en `cp4` (flujo acotado a RAG + QLoRA).
- **Fuente de documentos del RAG:** `reglas_rag.txt` (reglas de sintaxis, estructura y restricciones de pseudocódigo en español).
- **Ejemplos de uso:** Generación de ejercicios y soluciones con bucle `PARA`; consultas de nivel básico buscando evitar condicionales o anidamiento.

## 7. Resultados, riesgos y limitaciones (Final)
> Resultados finales, análisis de errores, riesgos éticos y de seguridad (privacidad, alucinaciones, sesgos) y limitaciones.

- **Resultados finales:** Integración funcional en Gradio de `Qwen2.5-Coder-7B-Instruct` (4-bit `NF4`), `adaptador_qwen_qlora` y `reglas_rag.txt`. Sin mejora consistente con RAG y con contradicciones en ejercicios básicos (`PARA`), donde persisten condicionales o anidamiento pese a la prohibición recuperada.
- **Análisis de errores:** Supremacía de los pesos de QLoRA sobre las restricciones en contexto por sesgo estructural del dataset (~66% de ejemplos `PARA` en niveles intermedio y avanzado incluyen condicionales). Reentrenar rebalanceando a 50% básico (sin condicionales ni anidamiento), 25% intermedio y 25% avanzado; en la próxima sesión con GPU, medir lógica/formato y separar fallos de recuperación vs. generación (evaluando validador determinista o reintento controlado).
- **Riesgos éticos y de seguridad:**
  - **Privacidad:** Dataset académico/sintético sin datos personales; no ingresar información sensible si Gradio se expone con `share=True`.
  - **Alucinaciones:** Contradicciones frente a reglas de nivel básico o errores lógicos en pseudocódigo aun con `reglas_rag.txt`.
  - **Sesgos:** Sesgo de distribución (~66% con condicionales) y patrones del preentrenamiento del modelo base.
- **Limitaciones:** Evaluación cuantitativa formal pendiente en el avance final del proyecto; descarga/cuantización del modelo base y acoplamiento del adaptador por sesión; el RAG por sí solo no resuelve conflictos directos frente a los pesos ajustados por QLoRA.

## 8. Cómo ejecutar
```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env        # completar las variables (nunca subir .env)
python -m pytest             # pruebas rápidas
python app/app.py            # interfaz de demostración
```

## 9. Informe final (Final)
- Proyecto en Overleaf (enlace de lectura): <https://www.overleaf.com/read/...>
- PDF: `docs/report/final-report.pdf`

## 10. Créditos y licencias
> Modelos, bibliotecas, código de terceros y datos usados, con su licencia. Indiquen claramente qué desarrolló el grupo.

## 11. Bitácora de entregas
| Entrega | PR | Tag | Fecha |
|---|---|---|---|
| CP1 | #<n> | `cp1` | |
| CP2 | | `cp2` | |
| CP3 | | `cp3` | |
| CP4 | | `cp4` | |
| Final | | `final` | |

