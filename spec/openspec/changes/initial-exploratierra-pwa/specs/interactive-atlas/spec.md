# Interactive Atlas

## ADDED Requirements

### Requirement: Atlas por capas
El atlas MUST distinguir mapas físicos, políticos e históricos y permitir seleccionar una capa o mapa sin depender de servicios cartográficos remotos.

#### Scenario: Abrir mapa histórico
- GIVEN el estudiante selecciona «Oriente Antiguo»
- WHEN se abre el mapa
- THEN se muestra una representación identificada como mapa histórico y sus puntos/zonas interactivos

### Requirement: Retos de localización
El atlas MUST soportar retos donde el estudiante selecciona una región, punto o etiqueta en el mapa, con feedback visual y textual.

#### Scenario: Localización correcta
- GIVEN un reto que solicita localizar el Nilo en un mapa validado
- WHEN el estudiante selecciona la geometría correcta
- THEN el sistema confirma el acierto y explica la relevancia del elemento según contenido aprobado

### Requirement: Integridad cartográfica
La aplicación MUST etiquetar como «esquema ilustrativo» todo mapa que no tenga geometría y topónimos verificados. No MUST presentar coordenadas inventadas como cartografía precisa.

#### Scenario: Mapa esquemático
- GIVEN que el contenido usa una ilustración no georreferenciada
- WHEN se muestra al estudiante
- THEN se indica que es un esquema de orientación y no un mapa a escala
