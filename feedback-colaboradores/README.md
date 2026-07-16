# Feedback de Equipo

Herramienta de escritorio para que un líder registre feedback rápido e informal con sus colaboradores en el día a día.

## Cómo usarla

No requiere instalación ni servidor: abre `index.html` con doble clic (o "Abrir con" tu navegador favorito). Toda la información se guarda en el almacenamiento local del navegador (`localStorage`), en el mismo equipo donde se abre el archivo.

> Importante: al guardar los datos en `localStorage` del navegador, quedan asociados a ese navegador y a ese archivo. Si necesitas usar la herramienta desde varios equipos o navegadores, exporta el resumen periódicamente (ver más abajo) como respaldo.

## Funciones

- **Menú (▾ arriba a la izquierda):** crear un nuevo colaborador o exportar un resumen.
- **Tarjetas de colaboradores (derecha):** una por cada persona, con nombre y apellido arriba y contadores de feedback positivo/neutral/negativo.
- **Click en una tarjeta:** abre una ventana con toda la información del colaborador cargada.
  - El ícono ✏️ junto al nombre habilita los campos para editarlo; 💾 guarda los cambios.
  - El ícono 🗑️ elimina al colaborador y todo su historial.
  - La sección "Registrar feedback" permite escribir una anotación y guardarla con un click en Positivo, Neutral o Negativo (queda con la fecha del día).
  - La sección "Historial" permite filtrar los registros por rango de fechas y eliminar anotaciones puntuales.
- **Exportar resumen:** desde el menú, elige un rango de fechas y (opcional) un colaborador puntual. Genera un texto en Markdown listo para copiar o descargar, pensado para pegarlo en una IA y pedirle que redacte un informe de devolución.

## Datos

Todo el estado se guarda bajo la clave `equipoFeedbackData_v1` en `localStorage`. Borrar los datos del sitio en el navegador (o los datos de navegación) elimina la información guardada.
