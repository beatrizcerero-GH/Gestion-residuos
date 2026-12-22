# MORA Packaging — App instalable (PWA)

Pequeña aplicación web instalable que abre la aplicación de **MORA Packaging**
(alojada en Google Apps Script) en su propia ventana y con su propio icono en el
escritorio, sin tener que guardar la URL en los marcadores del navegador.

La app de Apps Script **no se modifica**: esta PWA solo redirige a su URL pública.

## Qué contiene

```
mora-packaging-pwa/
├── index.html      → pantalla de carga que redirige a la app de Apps Script
├── manifest.json   → datos de la app (nombre, icono, color)
├── sw.js           → service worker (permite el botón "Instalar")
├── icons/          → iconos en varios tamaños
└── README.md
```

## Cómo publicarlo en GitHub Pages

1. Crea un repositorio nuevo en GitHub (por ejemplo `mora-packaging-pwa`).
2. Sube **todo el contenido de esta carpeta** a la raíz del repositorio.
3. En el repo: **Settings → Pages**.
4. En *Build and deployment → Source*, elige **Deploy from a branch**.
5. Selecciona la rama `main` y la carpeta `/ (root)`. Guarda.
6. Espera 1–2 minutos. GitHub te dará una URL del tipo:
   `https://TU_USUARIO.github.io/mora-packaging-pwa/`

## Cómo instalar el icono en el escritorio

Abre esa URL de GitHub Pages en **Chrome o Edge** y:

- Verás un icono de **instalar** (una pantalla con una flecha) en la barra de
  direcciones, o en el menú **⋮ → Instalar MORA Packaging / Guardar e instalar**.
- Pulsa **Instalar**. Aparecerá el icono en el escritorio y en el menú de inicio,
  y la app se abrirá en su propia ventana.

> En **iPhone/iPad** (Safari): botón **Compartir → Añadir a pantalla de inicio**.

## Si algún día cambia la URL de la app

Si vuelves a desplegar la web app en Apps Script y la URL `/exec` cambia, edita
**solo** la variable `APP_URL` al principio del `<script>` en `index.html`, vuelve
a subir el archivo y listo.
