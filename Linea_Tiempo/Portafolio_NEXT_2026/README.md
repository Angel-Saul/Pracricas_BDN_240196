# Portafolio NEXT UTXJ 2026

Aplicación local para documentar la participación de Ángel Saúl Barrios Martínez en el 2.º Congreso NEXT UTXJ 2026.

## Abrir

Abre `index.html` en una versión reciente de Chrome, Edge o Firefox. No necesita servidor ni conexión a Internet. El enlace al PDF oficial apunta al archivo original `Congreso NEXT 2026.pdf`, que debe permanecer un nivel arriba de esta carpeta.

El programa inicial contiene 23 actividades documentadas en las tarjetas del PDF: 8 conferencias virtuales del 23 de noviembre, 6 conferencias del 25 de noviembre, 2 partes del taller de Ingeniería de Prompts y LLMs del 26 de noviembre y 7 conferencias del 27 de noviembre. No se añadieron entradas que aparezcan solamente en la plantilla HTML de referencia. Cada actividad incluye un comentario de dos o tres frases, editable sobre el tema indicado por su título; personalízalo para que represente tu experiencia. La reflexión final, las evidencias y otros apuntes personales siguen pendientes.

El participante confirmó 100 % de participación. Los avisos de conectividad/registro del PDF no se convierten en faltas y no se usan para quitar actividades.

## Usar y actualizar

- Usa los filtros por jornada y tipo y despliega las tarjetas para consultar la bitácora.
- En **Editar actividad** puedes corregir los datos y personalizar el comentario breve de aprendizaje.
- Usa **Agregar actividad** para registrar sesiones adicionales. La aplicación evita duplicados por fecha, hora y título.
- Cada tarjeta tiene su galería propia. **Agregar evidencia** guarda imágenes, PDF, apuntes y archivos complementarios en IndexedDB; la galería muestra las vistas previas disponibles.
- La reflexión final y los datos de actividades se guardan en LocalStorage.
- Usa **Exportar** para descargar un respaldo JSON con actividades, bitácora y evidencias codificadas. **Importar** restaura la bitácora y agrega evidencias que no existan en IndexedDB.
- Usa **Imprimir / PDF** y el diálogo de impresión del navegador para guardar una copia imprimible.

## Almacenamiento local

Los archivos y notas se guardan en el navegador y perfil donde se abran. Exporta respaldos antes de cambiar de equipo o limpiar datos de navegación. Si el navegador restringe IndexedDB para archivos `file://`, ejecuta la página desde un servidor estático local de confianza o prueba otro navegador moderno; no se transmite información a servicios externos.

La carpeta `assets/evidencias/` queda preparada para materiales que se organicen manualmente en futuras actualizaciones. La carga desde la interfaz utiliza IndexedDB para permitir guardar archivos sin depender de rutas de carpeta.
