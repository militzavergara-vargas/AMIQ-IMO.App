# AMIQ-BISC

Versión 4 del prototipo web de terapia guiada. Incluye SAOS, rehabilitación vestibular y frenectomía. La vista profesional permite configurar pautas y exportar el seguimiento declarado en CSV.

## Probar la aplicación

Desde esta carpeta ejecuta `python3 -m http.server 8000 --bind 127.0.0.1` y abre http://127.0.0.1:8000 en el navegador. No requiere instalación de dependencias ni compilación.

## Privacidad y uso

Utiliza perfiles ficticios. El navegador guarda los registros localmente. La selección de perfil no autentica a un profesional y no hay sincronización clínica. El código no incluye los registros locales del navegador. Los ejercicios requieren revisión clínica antes del uso asistencial.

## Archivos

- index.html contiene la página inicial.
- app.js gestiona las pautas, los contadores y el historial local.
- style.css contiene el diseño adaptable.
- assets incluye ilustraciones y capturas originales completas de las pautas que se muestran parcialmente en la interfaz.

## GitHub

Para mantener el código privado, crea un repositorio privado vacío y sube el contenido descomprimido de esta carpeta, incluida la carpeta assets. No hace falta activar GitHub Pages. La web actual se gestiona de forma independiente.
