# Teacher Tools

## ADDED Requirements

### Requirement: Modo docente local
La aplicación MUST ofrecer una sección docente protegida por un PIN local opcional para preparar sesiones, elegir misiones y revisar los resultados disponibles en el dispositivo.

#### Scenario: Preparar clase
- GIVEN que el docente abre el modo docente
- WHEN selecciona una unidad y varias misiones
- THEN puede crear una sesión exportable o un código/paquete local de actividad

### Requirement: Informes comprensibles
Los informes MUST resumir participación, aciertos y objetivos con dificultades, sin etiquetar automáticamente a estudiantes ni convertir XP en nota oficial.

#### Scenario: Revisar resultados
- GIVEN resultados almacenados localmente
- WHEN el docente abre el resumen
- THEN ve indicadores agregados y puede consultar detalle solo si el perfil fue identificado de forma voluntaria

### Requirement: Distribución sin Internet
El modo docente MUST permitir exportar paquetes de actividad para compartir mediante Bluetooth, cable, memoria o mensajería cuando el sistema operativo lo permita.

#### Scenario: Compartir paquete
- GIVEN una sesión creada
- WHEN el docente exporta el paquete
- THEN obtiene un archivo portable con metadatos y contenido necesario, sin datos privados de otros estudiantes
