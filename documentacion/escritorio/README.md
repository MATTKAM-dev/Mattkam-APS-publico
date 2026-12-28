> Documento original adaptado para exposición pública. Describe el proyecto privado; las referencias al código, archivos o despliegue no implican que estén incluidos aquí. Se omiten bloques técnicos, capturas y datos de contacto.

# MATTKAM APS Salud independiente

Aplicación de escritorio Windows y Linux x64 que conserva el flujo de la web APS versión 27 y utiliza SQLite local. No necesita ChatGPT, Sites, internet ni claves de API para operar.

## Usar el escritorio

Extraer la carpeta completa del ZIP y abrir `MATTKAM APS Salud.exe`. No mover solamente el ejecutable: necesita los archivos incluidos. El equipo no necesita instalar Node.js.

Los datos se guardan en `%APPDATA%\MATTKAM APS Salud Escritorio\datos`. El menú Archivo permite crear una copia manual completa y abrir los respaldos. La copia automática se ejecuta al abrir/cerrar y cada cinco minutos cuando hay cambios. Para conservar también los PDF, usa **Descargar respaldo completo** o **Archivo → Crear copia de seguridad completa ahora**: generan un ZIP con las fichas y sus PDF. Las copias automáticas JSON conservan los datos de las fichas, pero no los PDF.

Para traer las fichas de la web: descargar su respaldo JSON completo y usar **Restaurar respaldo**. También se pueden restaurar los ZIP completos de esta edición. Se presenta un resumen antes de confirmar; preserva aprobaciones, papelera e historial y omite IDs ya existentes. No hay sincronización automática. También admite Excel .xlsx/.xls con el formato APS existente.

Para trabajar con una ficha en papel, usa **Nueva ficha desde PDF** para crearla desde el tablero o **Adjuntar PDF a esta ficha** dentro de una ficha existente. El panel izquierdo muestra el PDF hoja por hoja. La hoja actual se mantiene al cambiar de bloque o persona; usa los controles del visor para cambiarla. La última hoja elegida se conserva al guardar y al volver a abrir la ficha. Cada PDF admite hasta 50 MB. El respaldo completo admite hasta 250 MB al restaurarlo.

Esta edición de escritorio utiliza el perfil local del sistema; no implementa cuentas individuales por digitador. Los datos y respaldos no están cifrados por la aplicación. La protección del equipo y las copias corresponde al responsable.

## Desarrollo y validación

Con Node.js >=22.15 y las dependencias instaladas:

[El bloque técnico se conserva únicamente en el repositorio privado.]

El runtime Electron se entrega dentro del paquete de usuario. La construcción requiere el runtime por separado, pero el ejecutable resultante no descarga dependencias. `desktop/build.mjs` genera la interfaz estática y adapta las rutas originales para SQLite/identidad local.

La evidencia y límites están en `docs/PROJECT_CONTEXT.md`. Los datos reales del sitio no están incluidos en este código ni en el ejecutable.

Proyecto dirigido y auditado por su responsable, desarrollado con apoyo de inteligencia artificial. Requiere revisión del responsable antes de considerarse aprobado para producción.

## Arch Linux / Hyprland

Descarga el TAR.GZ desde Releases, extráelo y ejecuta `sh instalar.sh`. Consulta la guía Linux (referencia del proyecto original). Antes de cambiar de sistema, descarga el respaldo completo ZIP en Windows y restáuralo en Linux.

El visor ofrece zoom, ajuste al ancho y ampliación. Adjuntar dentro de una ficha conserva sus datos; cargar desde el tablero crea una ficha nueva. Las hojas no se detectan por su contenido: selecciona la que necesites y seguirá visible mientras avanzas en la digitación.

## Descargar Excel

Dentro de cada ficha hay dos opciones: **Descargar Excel actual** incluye lo digitado en ese momento, incluso si hay pendientes o cambios sin guardar, y **Descargar Excel aprobado** exige aprobación y guardado sin conflictos. Descargar el estado actual no cambia datos ni aprueba campos. El archivo comienza por **APS_actual_**.

En la bandeja, **Descargar Excel actual** exporta las fichas seleccionadas o, si no seleccionas ninguna, las de la vista actual. Respeta digitador, búsqueda y activas/archivadas. **Exportar aprobadas** conserva el lote de aprobadas del grupo visible.

## Editar únicamente personas

Pulsa **Editar personas** en la fila de la bandeja o **Solo datos personales** dentro de la ficha. Trabaja los bloques 5 y 6 de cada integrante y pulsa **Guardar ahora**; los datos generales y los de los demás integrantes se conservan. **Ver ficha completa** recupera el flujo habitual. La aprobación corresponde a la ficha completa y está disponible en ese flujo.

El filtro de pendientes mantiene sus campos visibles mientras corriges para conservar el foco de escritura. **Ver todos** sale del filtro. Cambiar de bloque o de persona lo desactiva. En ventanas de poca altura puedes desplazar el panel de digitación completo para acceder a los controles.

La cabecera y la selección de personas son compactas. **Ver resumen** despliega las explicaciones y los totales; **Ocultar resumen** recupera espacio para escribir. Las sugerencias de texto se aceptan con **Tab** y se omiten con **Esc**, sin una ventana emergente que interrumpa la escritura.
