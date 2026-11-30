# Protocolo de actualización de Dulce Panelita Admin (lectura obligatoria para IA)

Este archivo debe leerse antes de modificar el proyecto, sin importar qué asistente de IA se utilice (ChatGPT, Claude, Gemini, Copilot u otro). El objetivo es que toda actualización conserve la aplicación y use una numeración de versión correcta y verificable.

## Procedimiento obligatorio

1. **Inspeccionar el estado real.** Revisar todos los archivos relevantes, `APP_VERSION`, el changelog, las etiquetas de versión visibles, configuración de PWA/caché si existe y el historial de Git disponible. No asumir que una conversación anterior o un nombre de archivo representa la versión publicada.
2. **Establecer la versión base.** Usar la versión vigente encontrada en el código y contrastarla con el historial/changelog y, si el usuario lo facilita, con la versión desplegada. Si hay discrepancias, detenerse y explicarlas antes de elegir una numeración. No inventar números ni saltarse versiones sin justificación.
3. **Elegir el incremento adecuado.** Seguir la convención ya usada por el proyecto. Si no existe una convención más específica:
   - `PATCH` (por ejemplo 6.0.1): correcciones pequeñas sin nuevas capacidades.
   - `MINOR` (por ejemplo 6.1): nuevas funciones compatibles o mejoras funcionales.
   - `MAJOR` (por ejemplo 7.0): cambios importantes, rediseños o cambios incompatibles.
   No convertir automáticamente cada modificación en una versión mayor.
4. **Actualizar todas las referencias.** Cambiar `APP_VERSION`, el título HTML, el indicador visible y cualquier referencia de versión/caché/manifest que realmente exista. No hacer reemplazos globales que alteren entradas históricas.
5. **Registrar el cambio.** Añadir una entrada nueva al principio de `CHANGELOG`, con la fecha real de implementación y notas concretas clasificadas como `Nuevo`, `Mejora` o `Corrección`. Conservar intactas las versiones anteriores. No registrar como implementado algo que no se haya comprobado en el código.
6. **Proteger Firebase y los datos.** No cambiar proyecto, configuración, credenciales, Authentication, reglas de Firestore, nombres de colecciones ni esquemas de documentos salvo petición explícita. Si un cambio necesita migración de datos, explicarla y pedir autorización antes de ejecutarla. Mantener compatibilidad con documentos antiguos cuando sea posible.
7. **Revisar y probar.** Comparar los archivos modificados con la base, revisar errores de sintaxis, referencias y flujos afectados. Probar las funciones que se puedan ejecutar. Nunca afirmar que se probó Firebase real, inicio de sesión o escritura remota si no se hizo realmente. Enumerar pruebas realizadas y verificaciones pendientes.
8. **Entregar de forma segura.** Entregar el proyecto completo, indicar versión anterior y nueva, resumen de cambios y pasos de publicación. Si el usuario tiene un repositorio Git, no sobrescribir ni eliminar su carpeta `.git`; recomendar copia de seguridad y revisión local antes de `commit`/`push`.

## Reglas permanentes

- Cada solicitud de actualización requiere revisar y actualizar la versión y el changelog, aunque el cambio parezca pequeño.
- La versión se determina a partir del proyecto real, no se adivina por el nombre del ZIP ni por memoria de conversaciones.
- Mantener las entradas históricas y no declarar una actualización publicada hasta que el usuario haga el despliegue.
- Si falta el código base, el historial o hay contradicciones, solicitar lo necesario en vez de inventar una versión.
- Este documento y el comentario de protocolo al inicio de `js/app.js` son instrucciones persistentes para cualquier IA que reciba el repositorio. El usuario debe adjuntar/compartir el proyecto y pedirle a la IA que lea este archivo; no todos los asistentes inspeccionan automáticamente los archivos.

## Versión de referencia

La versión actual de este paquete es **6.0**. La próxima IA debe volver a inspeccionar el proyecto y su historial antes de decidir el siguiente número.
