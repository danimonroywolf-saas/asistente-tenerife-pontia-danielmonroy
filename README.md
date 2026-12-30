# Asistente turístico Tenerife DANIEL MONROY SEGOVIA
Mi entrega final para la asignatura de Large Language Models. Un asistente que responde preguntas sobre Tenerife usando la guía (es decir, el RAG), mantiene la conversación y consulta el tiempo con un get_weather.

## Tutorial de como ejecutarlo correctamente
Primero: ejecutar el `pip install -r requirements.txt`
Segundo: Revisar el archivo `.env` en esta carpeta y cambiar la clave `OPENAI_API_KEY=` (mi clave de openrouter tiene vigencia hasta el 6 de enero y gasto muy limitado a 1 dolar). 
Final: Abrir el notebook y ejecutar todas las celdas. Encontraras en la última celda como se abre el chat web que he creado.

## Archivos del sistema
- `asistente_tenerife.ipynb`: el notebook para todo el proyecto.
- `INFORME.md`: lo que es el informe final.
- `data/TENERIFE.pdf`: la guía turística que se nos ha dado.
- `requirements.txt`: que dependencias son las que requiere el proyecto.