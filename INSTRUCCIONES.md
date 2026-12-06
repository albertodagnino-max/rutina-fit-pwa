# Rutina Fit PWA offline

## Opción recomendada: GitHub Pages

1. Crea un repositorio nuevo en GitHub, por ejemplo `rutina-fit-pwa`.
2. Sube **todo el contenido de esta carpeta**, conservando esta estructura:
   - `index.html`
   - `manifest.webmanifest`
   - `sw.js`
   - `icons/icon-192.png`
   - `icons/icon-512.png`
3. En GitHub abre **Settings → Pages**.
4. En **Source**, elige **Deploy from a branch**; selecciona `main` y `/root`.
5. Guarda y espera a que GitHub entregue una dirección `https://...github.io/...`.

También puedes usar Netlify o cualquier hosting estático con HTTPS. No cambies los nombres de los archivos.

## Instalarla en Android

1. Abre la dirección HTTPS en **Chrome para Android**.
2. Espera a que la app cargue completamente una vez.
3. Abre el menú de tres puntos `⋮`.
4. Toca **Instalar aplicación** o **Agregar a pantalla principal**.
5. Confirma. Rutina Fit aparecerá como una aplicación independiente y podrá abrirse sin Expo Go.
6. Para comprobar el modo offline, abre la app una vez, activa modo avión y vuelve a abrirla.

La instalación PWA requiere HTTPS (GitHub Pages y Netlify lo proporcionan gratis). Abrir `index.html` directamente desde Descargas permite probar la interfaz, pero `file://` no puede instalar el service worker ni garantizar el modo offline completo.

## Datos y respaldo

Las sesiones y medidas se guardan en el almacenamiento local del navegador de ese teléfono. En **Más → Exportar** descarga `rutina-fit-respaldo.json`. Guárdalo en un lugar seguro. En otro teléfono, abre la PWA y usa **Más → Importar**.

Si borras los datos del navegador, desinstalas la PWA o cambias de teléfono sin exportar el respaldo, los datos locales pueden perderse.

## Actualizar la app

Cuando cambies `index.html` o algún archivo, sube la nueva versión al repositorio. Para forzar una actualización, abre Chrome, visita la app, recarga y vuelve a abrirla. Si sigue mostrando la versión anterior, borra los datos del sitio desde Chrome y reinstala.
