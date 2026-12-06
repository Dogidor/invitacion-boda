# invitacion-boda
Invitación digital de Natalia y Andrés · 24-04-2027

Link por invitado: `https://dogidor.github.io/invitacion-boda/?id=ID_DEL_INVITADO`

## Agregar un invitado
En `invitados.json` agrega una línea (id en minúsculas, sin tildes ni espacios):

    "tio-carlos": { "nombre": "Tío Carlos", "cupos": 2 }

Con 1 cupo el mensaje va en singular ("…sin ti… para ti:"); con 2 o más, en plural ("…sin ustedes… hemos reservado:"). Se usa un solo video: `video.mp4`.
Un invitado puede tener su propio mensaje: `"mensaje": ["renglón 1", "renglón 2"]`.

## Ajustar tamaños y espacios
Abre `?id=lala&ajustar=1`, mueve los controles, copia el resultado y pégalo en `CONFIG` de `index.html`.
El nombre, el mensaje, los cupos y el botón (en ese orden) se centran solos en la zona bajo la foto; los nombres largos se achican o pasan a dos renglones.
Los segundos en que aparece cada pieza están en `CONFIG.segundos`.

## Video
Uno solo, `video.mp4`, exportado de Canva en vertical (1125×2436), sin el texto "Esta historia no sería la misma…" (lo pone la página) y con el texto inicial neutro ("Ha llegado el momento de compartir los detalles de"). Diseño de Canva: "Neutro inicio invitación". Se comprime a 1080 px de ancho (~6 MB) para que cargue rápido en el celular.

## Letras
- Mensaje, cupos y botón: Gilda Display (la misma del video).
- Nombres: Pinyon Script.
