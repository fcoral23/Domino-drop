# Domino Quest — PWA

Este repositorio contiene la aplicación web progresiva (PWA) de **Domino Quest**.

## Publicar en GitHub Pages

1. Crea un repositorio en GitHub.
2. Descomprime este ZIP y sube **todo el contenido** de la carpeta `domino_quest_pwa` a la raíz del repositorio (no subas solamente el ZIP).
3. En GitHub abre **Settings → Pages**.
4. En **Build and deployment**, selecciona **Deploy from a branch**.
5. Selecciona la rama `main` y la carpeta `/(root)`, y guarda.
6. Espera a que GitHub Pages publique el sitio. La dirección tendrá esta forma:
   `https://TU-USUARIO.github.io/NOMBRE-DEL-REPOSITORIO/`

## Instalar

- **iPhone/iPad (Safari):** abre la dirección publicada → botón Compartir → **Añadir a pantalla de inicio**.
- **Android (Chrome):** abre la dirección → menú ⋮ → **Instalar aplicación** o **Añadir a pantalla principal**.
- **Computadora (Chrome/Edge):** usa el icono de instalación de la barra de direcciones, si aparece.

## Notas

- La PWA requiere HTTPS; GitHub Pages lo proporciona automáticamente.
- El service worker guarda la aplicación para permitir que vuelva a abrirse sin conexión después de la primera visita correcta. Recursos externos (por ejemplo, Google Fonts) pueden requerir conexión.
- El progreso del juego se guarda en el almacenamiento local del navegador del dispositivo. No se sincroniza automáticamente entre dispositivos.
- Si actualizas archivos y el navegador sigue mostrando una versión anterior, cierra la aplicación y vuelve a abrirla; el service worker usa una caché versionada (`domino-quest-v1`). Para forzar una nueva caché en una actualización futura, cambia ese nombre en `sw.js`.
