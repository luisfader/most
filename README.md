# Мост

Книга-игра Роберта Фадера на русском языке (18+). Героиня — ты: Наталья на первом свидании с Робертом в Москве, где каждый мост открывает другую эпоху. 24 эпизода с выбором и 22 финала: 7 трагических, 7 нейтральных, 7 счастливых и 1 свадебный.

## Estructura

- `index.html`: el sitio completo (no necesita compilación). Aviso 18+, portada con el panel de finales, lector con temas y tamaño de letra.
- `cover.enc`: la portada, cifrada igual que los episodios. Se ve en la página de inicio solo después de entrar con la contraseña.
- `game.js`: minijuego «Мост» (estilo dinosaurio de Chrome) al final del episodio 1. Natalia cruza el puente y se encuentra con Robert; las opciones del episodio aparecen al ganar (o al pulsar «Пропустить» tras dos intentos). Se recuerda en `localStorage` (`most:game1`).
- `places.js`: sección «Разделы романа» de la portada → juego «Угадай место»: 12 cartas con lugares de Moscú dibujados en vector (SVG). Empiezan en primer plano; cada error aleja la imagen y al acertar se ve el lugar entero con un dato. Se pasan deslizando en ambas direcciones. Progreso en `localStorage` (`most:places`). Para sumar secciones, agregar entradas a `SECTIONS` en `index.html`.
- `img/`: ilustraciones de los episodios, cifradas (`01.enc`, `03.enc`, `04a.enc`…). En el `.md` del episodio se ponen en un párrafo propio con el nombre del JPG: `![texto alternativo](img/01.jpg)`; el sitio carga el `.enc` correspondiente.
- `book.json`: título, descripción y lista de episodios. Los finales llevan `"ending": "tragic" | "neutral" | "happy" | "wedding"`.
- `episodes/NN.enc`: un archivo por episodio, **cifrado** (ver «Contraseña»). Una vez descifrado es Markdown: Párrafos separados por una línea en blanco, `*cursiva*`, `**negrita**`, `***` para un cambio de escena. Las decisiones van al final en un bloque:

```
::: choices Что ты выберешь?
[Primera opción](02.md)
[Segunda opción](03.md)
```

Los finales descubiertos, el último episodio y la clave se guardan en el navegador (`localStorage`, prefijo `most:`), así que en el mismo dispositivo la contraseña se pide una sola vez.

## Contraseña

Para entrar hay que confirmar la edad (18+) y escribir la contraseña. La contraseña **no** está en el repositorio: episodios, portada e ilustraciones están cifrados con AES-GCM y una clave derivada de la contraseña (PBKDF2-SHA256; la sal, las iteraciones y un texto de control están en `lock` dentro de `book.json`). Sin la contraseña no se pueden leer ni descargando los archivos.

Para editar (hace falta Node 20 o más nuevo):

```
node tools/decrypt.mjs . <contraseña>     # crea episodes/NN.md, img/*.jpg y cover.webp
# editar los .md o agregar imágenes .jpg en img/
node tools/encrypt.mjs . <contraseña>     # vuelve a cifrar y borra los archivos sin cifrar
```

Los `.md`, `.jpg` y `cover.webp` están en `.gitignore`: no subirlos nunca. Para cambiar la contraseña, descifrar con la antigua y cifrar con la nueva. El descifrado en el navegador necesita HTTPS (GitHub Pages lo usa).

## Publicación

GitHub Pages: Settings → Pages → «Deploy from a branch», rama `main`, carpeta `/ (root)`.
