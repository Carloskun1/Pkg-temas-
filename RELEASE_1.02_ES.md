# PS4 Theme Studio Mobile 1.02 (versionCode 18)

Correcciones sobre 1.01 (revisión de código):

- **Música AT9 a 72, 96, 120 y 144 kbps.** `validateAt9File` solo aceptaba 144 kbps, por lo que la conversión o importación a otros bitrates fallaba y el explorador ocultaba esos archivos. Ahora acepta los mismos cuatro perfiles que el validador nativo (comprobado con el codificador real en host).
- **Mensajes de error reales.** `toast()` sustituía todo error por un texto genérico. Ahora muestra el motivo (sin el prefijo `ERROR|` ni rutas largas de almacenamiento, máx. 220 caracteres).
- **`texture/preview.png` siempre actualizado.** Se regenera desde el fondo de inicio actual en cada compilación del PKG; antes quedaba la copia del primer fondo.
- **Generar PKG ya no bloquea la interfaz.** Se ejecuta en un hilo con diálogo de progreso y captura cualquier `Throwable`.
- **Renombrar tema con `$` en el nombre** ya actualiza correctamente `<title>` de `theme.xml`.

Sin cambios en los motores nativos (KVAG, VAGp, ATRAC9, PKG), el perfil de firma debug/fPKG ni el formato de proyecto.
