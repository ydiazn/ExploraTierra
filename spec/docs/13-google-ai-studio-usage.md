# Uso del paquete en Google AI Studio

## Flujo recomendado
1. Crear app web en Build mode.
2. Adjuntar/importar el paquete y usar el prompt maestro.
3. Pedir inspección y plan; corregir cualquier interpretación incorrecta antes de implementar.
4. Ejecutar una fase por prompt y verificar con preview + pruebas.
5. Exportar el código a GitHub periódicamente para versionado y revisión.

## Nota de compatibilidad
Google AI Studio Build mode evoluciona. La documentación oficial consultada describe creación de aplicaciones web con React en cliente y runtime Node.js en servidor, edición multiarchivo y preview. Los detalles exactos de importación de ZIP, comandos, almacenamiento persistente, service worker y despliegue deben verificarse en la interfaz vigente. Si no admite subir un ZIP completo, extraerlo y adjuntar los documentos clave o importar el proyecto desde GitHub.

## Regla de oro
No pedir «construye todo ExploraTierra» en un solo prompt. Usar fases, exigir lectura de OpenSpec, ejecutar pruebas y mantener el alcance bajo control.
