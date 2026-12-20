# Agenda con propósito 🌸

Paquete instalable tipo app, listo para Git y Firebase Hosting.

## Archivos
- `index.html` — la agenda completa
- `manifest.webmanifest` — nombre, colores e ícono para instalarla
- `sw.js` — service worker (caché para abrirla sin conexión)
- `icon-192.png` y `icon-512.png` — distintivo cerezo rosa/dorado

## Subir a Git
```bash
git init
git add index.html manifest.webmanifest sw.js icon-192.png icon-512.png README.md
git commit -m "Agenda con propósito instalable"
git branch -M main
git remote add origin <URL-de-tu-repo>
git push -u origin main
```

## Publicar en Firebase
```bash
firebase init hosting
# Carpeta pública (public directory): .  (esta misma carpeta)
# ¿Página única (single-page app)? No
firebase deploy --only hosting
```
Firebase te dará un enlace tipo `https://tu-proyecto.web.app` — ese es el que se comparte.

## Instalarla en el celular (como app, con su ícono)
- **Android / Chrome:** abre el enlace de Firebase → menú ⋮ → **Instalar app** o **Agregar a pantalla de inicio**.
- **iPhone / Safari:** abre el enlace → **Compartir** → **Agregar a pantalla de inicio**.

Queda con su ícono de cerezo en la pantalla, abre a pantalla completa y puede avisar con notificaciones si se da permiso.

## ¿Por qué en Git "no abre"?
GitHub guarda y muestra el **código**, no la página funcionando. Al abrir el repo se ve el archivo como texto, no como agenda.
Para verla como página hay dos caminos:
1. **Firebase Hosting** (recomendado): `firebase deploy` y se comparte el enlace `.web.app`.
2. **GitHub Pages:** en el repo, Settings → Pages → rama `main`, carpeta raíz. GitHub da un enlace tipo `usuario.github.io/repo`.

Nota: los datos se guardan en cada dispositivo (localStorage). La sincronización entre celular y laptop llega al conectar Firebase Auth (enlace mágico por correo) y Firestore.
