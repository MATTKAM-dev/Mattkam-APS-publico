> Documento original adaptado para exposición pública. Describe el proyecto privado; las referencias al código, archivos o despliegue no implican que estén incluidos aquí. Se omiten bloques técnicos, capturas y datos de contacto.

# MATTKAM APS

Producto instalable para crear, revisar, aprobar y exportar fichas familiares APS mediante digitación manual.

## Estado actual

La primera ejecución ya incluye:

- Panel genérico por organización.
- Creación manual de fichas.
- Ítems 1–110.
- Varias personas por ficha.
- Datos individuales en los bloques 5 y 6.
- Datos generales compartidos en los demás bloques.
- Campos sin diligenciar permitidos y clasificables.
- Guardado, aprobación y exportación como acciones separadas.
- Borradores durables en IndexedDB.
- Sincronización posterior cuando regresa la conexión.
- Manifiesto PWA y servicio de caché para instalación.
- Exportación individual y por lote sobre la plantilla final.
- Organización propia creada al primer acceso.
- Roles de propietario, administrador, digitador y auditor.
- Administración del equipo e invitaciones por correo.
- Separación de fichas y respaldos mediante `organization_id`.
- Permisos comprobados en el servidor para editar, administrar y descargar respaldos.
- Registro de dispositivos con límite inicial de dos por usuario y revocación desde la cuenta.
- Sesiones de aplicación ligadas al dispositivo y terminadas al revocarlo.
- Bitácora reciente de cambios administrativos, fichas y respaldos.
- Control de versión para impedir que dos sesiones sobrescriban silenciosamente una ficha.
- Planes Piloto, Personal, Equipo e Institucional con límites configurables.
- Suscripciones, periodos de prueba, gracia y modo de solo lectura al vencer.
- Consola maestra MATTKAM para consultar clientes y ajustar su plan o estado.
- Preparación de cobro recurrente con Mercado Pago, firma de notificaciones y conciliación.

La versión 0.4 sigue usando el inicio de sesión protegido de Sites para identificar a cada persona. La consola maestra y el modelo comercial ya están construidos, pero el cobro no se habilita hasta configurar de forma segura las credenciales de Mercado Pago y validar su flujo de prueba. La apertura a clientes externos y una identidad pública independiente requieren una decisión explícita sobre acceso y autenticación.

## Documentación

- `BUSINESS_PLAN.md`: modelo de negocio y salida al mercado.
- `PRODUCT_ROADMAP.md`: arquitectura, fases y criterios de calidad.

## Desarrollo

Requiere Node.js 22.13 o superior.

[El bloque técnico se conserva únicamente en el repositorio privado.]

## Variables comerciales

- `MATTKAM_MASTER_EMAILS`: correos autorizados para la consola `/mattkam`.
- `MERCADO_PAGO_ACCESS_TOKEN`: credencial privada del proveedor de pago.
- `MERCADO_PAGO_WEBHOOK_SECRET`: secreto para verificar notificaciones.

Nunca se guardan estas credenciales en el repositorio.

## Protección de la versión anterior

La aplicación entregada anteriormente se conserva en la etiqueta local `legacy-aps-2026-08-29`. El nuevo producto utiliza un proyecto de publicación distinto para no modificar el sitio anterior.

## Seguridad

No usar datos reales de pacientes en un despliegue de desarrollo. Antes de un piloto operativo deben quedar activos MFA para administradores, pruebas de aislamiento multiempresa, política de tratamiento de datos y restauración verificada de copias de seguridad.

## Dirección, auditoría y desarrollo asistido por IA

Este proyecto se desarrolla con apoyo de herramientas de inteligencia artificial para análisis, propuestas técnicas, generación y revisión de código, documentación y preparación de pruebas.

La persona responsable del proyecto dirige el proyecto, define los requisitos y prioridades, toma las decisiones de producto y realiza la revisión y auditoría funcional de los resultados. La asistencia de IA no sustituye su validación ni supone una certificación independiente de seguridad o calidad.

Las funcionalidades y cambios requieren revisión y aceptación del responsable antes de considerarse aprobados para producción.

MATTKAM APS pertenece al ámbito de Atención Primaria en Salud. MATTKAM POS Distribuidora es un proyecto comercial independiente, con su propio alcance, código y datos.

## Estado para publicación

El repositorio sigue en revisión y permanece privado. Consulte la revisión de publicación (referencia del proyecto original) y las advertencias de seguridad (referencia del proyecto original) antes de usar datos reales o cambiar su visibilidad.

## Edición de escritorio independiente

La carpeta escritorio (referencia del proyecto original) contiene la versión local para Windows y Linux x64. Las descargas se generan mediante el flujo **APS Escritorio Windows y Linux** y aparecen en Releases privados. Consulta la guía para Arch/Hyprland (referencia del proyecto original) y los cambios de 1.2.0 (referencia del proyecto original). El respaldo completo privado permite trasladar fichas y PDFs de Windows a Linux.

## Capturas de interfaz

Vistas de referencia del estado de revisión; no implican que la app esté desplegada en producción.

[Captura omitida en esta copia documental.]

