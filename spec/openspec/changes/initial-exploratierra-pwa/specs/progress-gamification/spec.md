# Progress and Gamification

## ADDED Requirements

### Requirement: Progreso significativo
La aplicación MUST recompensar la finalización y el dominio de objetivos con XP, insignias y elementos coleccionables, sin usar recompensas aleatorias pagadas.

#### Scenario: Completar misión
- GIVEN una misión completada según sus criterios
- WHEN el motor confirma el resultado
- THEN concede una recompensa definida por contenido y actualiza el progreso local

### Requirement: Reintentos seguros
La aplicación MUST permitir repetir actividades y recuperar conceptos sin perder insignias ya ganadas.

#### Scenario: Repetir para aprender
- GIVEN una misión completada
- WHEN el estudiante la repite para mejorar
- THEN se conserva la primera finalización y se registra el nuevo intento por separado

### Requirement: Competencia opcional
La aplicación MUST evitar rankings públicos por defecto, rachas punitivas y comparaciones que expongan datos personales.

#### Scenario: Uso individual
- GIVEN que no existe un grupo configurado
- WHEN el estudiante consulta progreso
- THEN solo ve sus propios resultados
