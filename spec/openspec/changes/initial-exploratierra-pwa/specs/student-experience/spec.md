# Student Experience

## ADDED Requirements

### Requirement: Inicio orientado a la aventura
La aplicación MUST presentar un inicio móvil que permita entrar claramente a Geografía, Historia, Atlas, Laboratorio, Misiones y Colección.

#### Scenario: Primera visita
- GIVEN que el estudiante abre la aplicación por primera vez
- WHEN termina la introducción breve o la omite
- THEN puede elegir una actividad sin crear una cuenta

### Requirement: Perfil local
La aplicación MUST permitir crear o usar un perfil local con alias opcional y avatar seleccionable, sin solicitar nombre legal, correo ni fecha de nacimiento.

#### Scenario: Uso sin registro
- GIVEN que el estudiante no desea identificarse
- WHEN selecciona «Entrar como invitado»
- THEN la aplicación crea un perfil local anónimo y guarda su progreso en el dispositivo

### Requirement: Navegación táctil
La interfaz MUST funcionar en pantallas móviles desde 360 CSS px de ancho, con controles táctiles de tamaño cómodo y navegación consistente.

#### Scenario: Pantalla pequeña
- GIVEN un teléfono de 360 px de ancho
- WHEN el estudiante navega por cualquier módulo
- THEN no aparece scroll horizontal ni controles esenciales inaccesibles
