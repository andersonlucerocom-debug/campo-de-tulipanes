# Un campo para ti

Campo de tulipanes en 360° al atardecer. Sitio estático: sin instalación ni compilación.

## Verlo en tu computadora
Los módulos JavaScript necesitan un servidor local (no funciona con doble clic):

    python3 -m http.server 8000

Abre http://localhost:8000

## Cambiar el mensaje
Edita el `<h1>` de `index.html`.

## Publicar
1. Crea un repositorio en GitHub.
2. "Add file" → "Upload files": arrastra el contenido de esta carpeta y confirma.
3. Vercel → "Add New Project" → importa el repositorio. Framework: **Other**, sin comando de compilación.
4. "Deploy".

GitHub Pages: Settings → Pages → Deploy from a branch → `main` / `(root)`.

El giroscopio solo funciona con HTTPS (Vercel y Pages ya lo usan).

## Créditos
Three.js (MIT), Cormorant Garamond e Inter (OFL). Licencias incluidas.
