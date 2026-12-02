# Earth Lab

## ADDED Requirements

### Requirement: Simulaciones manipulables
El laboratorio MUST incluir experiencias interactivas que permitan modificar variables y observar resultados visuales, empezando por rotación terrestre/día-noche y ciclo del agua.

#### Scenario: Día y noche
- GIVEN que el estudiante abre la simulación día/noche
- WHEN modifica la rotación mediante un control táctil
- THEN observa el cambio de iluminación y recibe una explicación breve

### Requirement: Explicación científica
Cada simulación MUST distinguir claramente el modelo simplificado de la realidad física y ofrecer una explicación apropiada para séptimo grado.

#### Scenario: Modelo simplificado
- GIVEN una simulación que omite variables físicas
- WHEN se presenta al estudiante
- THEN se informa que es un modelo didáctico simplificado

### Requirement: Operación local
Las simulaciones MUST ejecutarse localmente y no requerir vídeo remoto, WebGL avanzado ni API externa para la funcionalidad básica.

#### Scenario: Dispositivo modesto
- GIVEN un teléfono Android de gama baja
- WHEN ejecuta una simulación básica
- THEN puede interactuar sin bloquear la navegación ni consumir recursos excesivos
