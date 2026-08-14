# wolfmen

App para control de juegos de hombres lobo (Lobos de Castronegro, versión básica).

## Qué es

Un panel de narrador de una sola página (`index.html`), pensado para usarse desde el celular
durante la partida. No necesita servidor, cuenta ni conexión: todo corre en el navegador y el
estado de la partida se guarda en el propio dispositivo (`localStorage`).

## Funcionalidad

**Pantalla de configuración**
- Elegir cuántos jugadores participan.
- Elegir cuántos personajes de cada tipo hay en la partida (Hombre Lobo, Aldeano, Vidente,
  Bruja, Cazador, Cupido, La Niña, El Ladrón, Guardia, Niño Salvaje), con un contador +/- por rol.
- Aviso en vivo de si los roles asignados coinciden con el número de jugadores, con un atajo
  para rellenar el resto con Aldeanos.

**Pantalla de partida**
- Una tarjeta por personaje, agrupadas en "Lobos" y "Aldea".
- Campo de texto para anotar qué jugador tiene cada rol.
- La Bruja tiene controles propios para marcar si ya usó la poción de vida (🧪) y la de
  muerte (☠️).
- Marcador de vivo/muerto (🟢/🔴) por personaje.
- Selector de Alcalde (👑): solo un personaje puede tener el cargo a la vez.
- Botón para iniciar una partida nueva (con confirmación, ya que borra los datos actuales).

## Uso

Abrir la página publicada por GitHub Pages en Safari/Chrome del celular y usar
"Agregar a pantalla de inicio" para tener un acceso directo como si fuera una app.

## Tecnología

HTML, CSS y JavaScript sin frameworks ni dependencias externas, en un único archivo
(`index.html`), para que funcione offline y sea fácil de alojar en GitHub Pages.
