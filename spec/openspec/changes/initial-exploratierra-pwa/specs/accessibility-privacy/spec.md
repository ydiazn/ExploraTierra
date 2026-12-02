# Accessibility and Privacy

## ADDED Requirements

### Requirement: Accesibilidad
La aplicación MUST ofrecer contraste suficiente, tipografía legible, controles táctiles, foco visible, etiquetas accesibles, alternativa textual a información visual y respeto por `prefers-reduced-motion`.

#### Scenario: Navegación sin animación
- GIVEN que el dispositivo solicita movimiento reducido
- WHEN el estudiante navega
- THEN las animaciones no esenciales se reducen o desactivan

### Requirement: Privacidad por defecto
La aplicación MUST funcionar sin cuenta ni transmisión de datos personales. No MUST incluir publicidad, rastreadores ni analítica de terceros en el MVP.

#### Scenario: Sin conexión y sin cuenta
- GIVEN un usuario invitado
- WHEN usa misiones y guarda progreso
- THEN los datos permanecen en el dispositivo

### Requirement: Protección de modo docente
El PIN docente MUST almacenarse como hash local si se implementa; no debe usarse como sustituto de seguridad de servidor ni permitir acceso remoto.

#### Scenario: PIN incorrecto
- GIVEN un PIN docente configurado
- WHEN se introduce un PIN incorrecto
- THEN el acceso se deniega y se aplica una demora progresiva básica
