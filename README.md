# invitacion-boda
Invitación digital de Natalia y Andrés · 24-04-2027

Link por invitado: `https://dogidor.github.io/invitacion-boda/?id=ID_DEL_INVITADO`

## Agregar un invitado
En `invitados.json` agrega una línea (id en minúsculas, sin tildes ni espacios):

    "tio-carlos": { "nombre": "Tío Carlos", "cupos": 2 }

1 cupo → `video-singular.mp4` · 2 o más → `video-plural.mp4`.

## Ajustar dónde salen el nombre y los cupos
Abre `?id=lala&ajustar=1`, mueve los controles, copia el resultado y pégalo:
- en `CONFIG` de `index.html` → cambia para todos;
- dentro del invitado en `invitados.json` → solo para él (`nombreArriba`, `nombreTamano`, `cuposArriba`, `cuposTamano`).

El segundo en que aparecen se cambia en `CONFIG.segundoAparicion`.

## Videos
Exportados de Canva en vertical (1125×2436), MP4. Si cambian, súbelos con el mismo nombre.
