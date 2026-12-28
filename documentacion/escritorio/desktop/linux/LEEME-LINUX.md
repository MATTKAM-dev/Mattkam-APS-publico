> Documento original adaptado para exposición pública. Describe el proyecto privado; las referencias al código, archivos o despliegue no implican que estén incluidos aquí. Se omiten bloques técnicos, capturas y datos de contacto.

# MATTKAM APS en Arch Linux / Hyprland

Paquete x86_64 con Electron incluido. No requiere Node ni suscripción a ChatGPT.

1. Descarga `MATTKAM-APS-Linux-1.4.4-x64.tar.gz` desde Releases del repositorio privado; inicia sesión en GitHub.
2. Extrae el archivo y abre una terminal dentro de la carpeta extraída.
3. Ejecuta `sh instalar.sh` con tu usuario normal. Instala en `~/.local/opt/mattkam-aps/1.4.4` y crea una entrada en el menú.
4. Abre **MATTKAM APS Salud** desde tu lanzador de Hyprland. También puedes ejecutar `./mattkam-aps` dentro de la carpeta extraída.

La aplicación usa Wayland cuando está disponible. Para probar XWayland, ejecuta `./mattkam-aps --ozone-platform=x11`.

En Arch necesitas las bibliotecas de escritorio de Electron. Si al abrir se informa que faltan bibliotecas, ejecuta `ldd electron | grep 'not found'`. Las dependencias usuales son `gtk3 nss alsa-lib libxss libxtst libdrm mesa`. El selector de archivos funciona con el portal disponible o GTK; Hyprland suele usar `xdg-desktop-portal-hyprland` junto con `xdg-desktop-portal-gtk`.

## Traer todo lo de Windows

En Windows abre tu aplicación actual, pulsa **Guardar ahora** en las fichas pendientes y luego **Descargar respaldo completo**. Lleva ese ZIP a Linux en una unidad propia. En Linux abre **Restaurar respaldo**, elige el ZIP, revisa el resumen y confirma. Se conservan fichas, personas, digitadores, estado, papelera, historial y PDFs. Comprueba las cantidades y abre una ficha con PDF antes de seguir trabajando.

Si tu edición Windows es la 1.0.0, abre primero la 1.4.4: utiliza el mismo perfil Windows y permite exportar el ZIP completo. Un JSON anterior contiene datos de fichas, pero no los documentos.

Los datos Linux quedan en `${XDG_CONFIG_HOME:-~/.config}/MATTKAM APS Salud Escritorio/datos`, fuera de la carpeta instalada. Actualizar la aplicación no reemplaza ese perfil. Windows y Linux tienen copias independientes, sin sincronización. Restaurar es aditivo: omite fichas con el mismo ID que ya existan; no combina versiones editadas en ambos sistemas.

No subas tus respaldos a GitHub. El repositorio contiene únicamente el programa y pruebas ficticias.

Proyecto dirigido y auditado por su responsable, desarrollado con apoyo de inteligencia artificial.
