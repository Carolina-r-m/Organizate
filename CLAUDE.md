# Hoy Toca

App para organizar el día a día: citas, tareas, hábitos con racha, agua, cuenta atrás y una foto. Pensada para usarse en el iPhone.

## Reglas

- Habla en castellano. Todo lo que se ve en la app va en castellano, incluidos los dibujos y carteles.
- Trabaja solo en este repositorio (Organizate). No toques nymeriah ni ningún otro proyecto.
- Rama de trabajo: `claude/intelligent-newton-p45q52`. No subas nada a `main` sin permiso.
- El diseño debe ser bonito y profesional.
- Si te paso imágenes de referencia, saca los colores de ellas. Los dibujos y personajes tienen que ser originales.

## Cómo está hecha

- `index.html`: toda la app (HTML, CSS y JavaScript), sin dependencias ni compilación.
- `manifest.webmanifest` e `icono.png`: para añadirla a la pantalla de inicio.
- Los datos se guardan en `localStorage` con la clave `hoytoca`. Si cambias su forma, los datos ya guardados tienen que seguir funcionando.

## Temas

- Cada tema es un bloque `[data-tema=...]` de variables CSS y una línea en la lista `TEMAS`.
- El panel los agrupa por posición en esa lista (ciudades, paisajes, estilos y colores): al añadir o quitar uno, revisa los `slice` de `ponerTema`.
- Los dibujos de cabecera se generan en `dibujarPaisaje` (paisajes sencillos) y en `dibujarTokio`, `dibujarParis`, `dibujarSantorini` y `dibujarItalia`.

## Antes de subir cambios

- Abre `index.html` en un navegador a tamaño de iPhone (402 × 874) y comprueba que no hay errores.
- Mira una captura de los temas que hayas tocado.
