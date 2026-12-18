# Ready, Set, Wed! · Bridal Showdown

Juego de preguntas estilo game show para la despedida. La pantalla grande (TV o laptop) muestra el juego y los celulares de la novia y de las damas sirven para responder.

## Cómo publicarlo (GitHub Pages)

1. Sube `index.html` a la raíz de un repositorio **público**.
2. En el repositorio: **Settings → Pages → Deploy from a branch**, rama `main`, carpeta `/(root)`. Guarda.
3. Espera 1–2 minutos y abre el link que aparece (`https://usuario.github.io/repositorio/`).

## Cómo jugar

1. Abre el link en la computadora conectada a la TV y presiona **⛶** para pantalla completa.
2. Toca la pantalla de inicio para entrar al lobby.
3. La novia escanea el QR rosa y las damas el QR verde. Espera a que ambos digan **✔ Conectada**.
4. **Comenzar show** → reglas → **¡A jugar!**

Se necesita internet en la computadora y en los celulares (no tienen que estar en la misma red).

## Controles de la pantalla

| Tecla | Acción |
|---|---|
| Enter / Espacio | Siguiente paso |
| 0 / 1 / 2 | Dar puntos en la revelación |
| + | Agregar 15 segundos |
| P | Pausa |
| M | Silenciar |

Si un celular falla, el botón **✍️ Manual** permite escribir la respuesta desde la computadora.

## Cambiar nombres, tiempos o preguntas

Todo está al inicio del `<script>` en `index.html`:

- `CONFIG`: nombres, títulos y segundos por fase.
- `Q`: lista de preguntas. `a` es la respuesta de José y `alts` son otras formas de escribirla que cuentan como idénticas.

El juego guarda el avance en el navegador: si recargas la página, continúa donde iba. Para empezar de cero (por ejemplo, después de una prueba) usa el botón **↺** de la barra de abajo.
