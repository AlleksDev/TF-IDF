# Uso de Inteligencia Artificial

## Herramienta utilizada
- **Claude (Anthropic)** - Asistente de codificacion con capacidades agénticas

## Generado con asistencia de IA

### Pipeline de datos
- Notebook `Lab2_Motor_de_busqueda.ipynb` - apoyo para analizar la logica de busqueda, similitud de coseno y vectorizacion TF-IDF
- Revision de la funcion `preprocesar` para interpretar el comportamiento de las consultas
- Explicacion del comportamiento de `coseno`, `buscar` y `vectorizar_consulta`
- Ayuda para identificar por que ciertas consultas no recuperan documentos relevantes

### Documentacion
- `AI_USAGE.md` - registro del uso de IA en este laboratorio

---

## Realizado por el estudiante

### Decisiones de diseno
- Aseguramiento de la utilización de la misma función preprocesar usada para el corpus
- Eleccion de mantener el enfoque TF-IDF
- Búsqueda y análisis de consultas fallidas

### Analisis
- Interpretacion de las estadisticas y distribucion de terminos del corpus
- Identificacion de ruido y sesgos de vocabulario en los documentos
- Comparacion entre consultas esperadas y resultados obtenidos
- Explicacion de fallas del buscador por sinonimia, falta de contexto y preprocesamiento agresivo

### Documentacion academica
- Redaccion de las respuestas justificadas solicitadas en el notebook
