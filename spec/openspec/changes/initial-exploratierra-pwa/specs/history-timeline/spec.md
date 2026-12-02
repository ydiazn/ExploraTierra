# History Timeline

## ADDED Requirements

### Requirement: Navegación cronológica
La aplicación MUST ofrecer una línea temporal navegable que organice los contenidos visibles del programa desde la sociedad comunitaria hasta la crisis del feudalismo y la génesis del capitalismo.

#### Scenario: Explorar período
- GIVEN que el estudiante abre la línea temporal
- WHEN selecciona Antigüedad
- THEN puede acceder a los temas aprobados asociados a Egipto, Mesopotamia, India, China, Grecia y Roma

### Requirement: Contexto simultáneo
Cuando existan datos aprobados, la aplicación MUST permitir comparar desarrollos contemporáneos en distintas regiones sin sugerir que todas las sociedades siguen una misma trayectoria.

#### Scenario: Comparar regiones
- GIVEN que hay dos o más civilizaciones con rangos temporales revisados
- WHEN el estudiante activa «¿Qué ocurría en otros lugares?»
- THEN ve una comparación regional con advertencias sobre aproximaciones cronológicas

### Requirement: Cronología trazable
Todo rango temporal MUST incluir fuente y estado de revisión; las fechas aproximadas deben mostrarse como aproximadas.

#### Scenario: Dato sin validar
- GIVEN un evento sin fecha revisada
- WHEN se muestra en el catálogo editorial
- THEN permanece en borrador y no se publica como contenido definitivo
