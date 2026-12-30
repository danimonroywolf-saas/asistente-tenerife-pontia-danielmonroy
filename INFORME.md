# Informe final Asistente Tenerife de DANIEL MONROY SEGOVIA
## Diseño
He hecho un asistente turístico en un único notebook. Lee la guía, la divide en fragmentos, calcula sus embeddings y los guarda en FAISS. Con cada pregunta busco los 5 fragmentos más parecidos y se los paso al modelo para que responda citándolos. Si la pregunta es sobre el tiempo, el modelo llama a la función get_weather.

## Decisiones técnicas
- Modelo elegido: GPT-4o, que es el que nos propone el enunciado, con temperatura 0,3 y top-p 0,9 para que se ajuste bien a nuestra guía.
- Fragmentación: hecha por lugares y de unos 1500 caracteres, para que cada cita apunte a un sitio concreto.
- Vectorización: FAISS con búsqueda exacta, porque hay muy pocos fragmentos.
- Uso de la memoria: guardo preguntas y respuestas y borro las más antiguas al pasar de 9000 caracteres.
- ¿Como obtenemos la información del Tiempo?: Con la API gratuita de Open-Meteo, solo para Santa Cruz, con los errores controlados y registrados en un log.
- Los extras incluidos: chat web con Gradio y respuestas en tiempo real.

## Mis Resultados
El notebook en sí mide con 10 preguntas si el dato correcto aparece entre los fragmentos recuperados y si las respuestas citan la guía. Las cifras y el gráfico las encuentras en la sección 7. La sección 6 muestra tres consultas de tiempo y dos errores que están controlados.

## Limitaciones que existen
- Las fotos y los enlaces de la guía no se pueden usar.
- La guía es mi opinión personal y puede ser que algunos datos pueden estar desactualizados.
- La previsión llega a 16 días y solo cubre Santa Cruz.
- Diez preguntas admito que no son las suficientes como para sacar conclusiones firmes.
- El hecho que haya una cita no asegura que la respuesta en sí sea fiel a ella.

## Mejoras futuras que podría meter
Ampliar las preguntas de evaluación, combinar la búsqueda por significado y la de palabras clave, y consultar el tiempo por zonas.