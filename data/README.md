# Datos

Los datos completos **no** se versionan en GitHub. Los conjuntos completos y las salidas generadas se alojan en Google Drive; aquí se documenta su acceso y estructura.

| Conjunto | Fuente / enlace | Licencia | Tamaño | Uso |
|---|---|---|---|---|
| Corpus PARA en pseudocódigo (español) | https://drive.google.com/drive/folders/1ns5l9xKjCM2XndmIkQ-kPdSpotm3ii3e?usp=drive_link | Apache 2.0 | 60 ejercicios (48 train / 12 test) | entrenamiento (80 %) / prueba (20 %); validación y control antifuga pendientes |
| Salidas línea base `Qwen/Qwen2.5-Coder-7B-Instruct` | https://drive.google.com/drive/folders/1ns5l9xKjCM2XndmIkQ-kPdSpotm3ii3e?usp=drive_link | Apache 2.0 | Evaluación sobre 12 ejercicios de prueba | línea base zero-shot y comparación de métricas |

**Descarga y acceso:**
Los archivos completos y los resultados generados están en la carpeta de Google Drive indicada en la tabla. Descárgalos manualmente desde el enlace o colócalos en tu carpeta local `data/` según los scripts o notebooks que utilices en tu entorno de trabajo.

La carpeta `data/sample/` puede contener pocos ejemplos pequeños (anonimizados) para pruebas y demostración, sin versionar el dataset completo ni archivos pesados en el repositorio.
