# Missions and Learning

## ADDED Requirements

### Requirement: Misiones con objetivo explícito
Cada misión MUST declarar objetivo de aprendizaje, asignatura, unidad, dificultad, duración estimada, instrucciones, actividades, criterios de finalización y procedencia curricular.

#### Scenario: Abrir misión
- GIVEN una misión disponible
- WHEN el estudiante abre su ficha
- THEN ve qué aprenderá, qué debe hacer y cuánto tiempo puede tomar

### Requirement: Tipos de actividad
El motor MUST soportar al menos selección única, verdadero/falso, emparejamiento, ordenar secuencias, completar texto y localizar en mapa; cada actividad debe ofrecer feedback comprensible.

#### Scenario: Respuesta incorrecta
- GIVEN una pregunta con respuesta incorrecta
- WHEN el estudiante la envía
- THEN recibe una explicación o pista pedagógica y puede continuar sin perder todo el progreso

### Requirement: Evaluación formativa
La aplicación MUST registrar intentos, respuestas, aciertos, tiempo aproximado y dominio por objetivo de aprendizaje localmente; no debe confundir puntuación de juego con calificación oficial.

#### Scenario: Reintentar
- GIVEN que el estudiante falla un reto
- WHEN elige volver a intentarlo
- THEN puede practicar de nuevo y consultar la explicación sin penalización acumulativa

### Requirement: Misiones completas sin conectividad
Las misiones descargadas MUST poder completarse y evaluarse sin red.

#### Scenario: Resolver offline
- GIVEN que una misión y sus recursos están disponibles localmente
- WHEN el dispositivo pierde conectividad
- THEN todas sus actividades siguen funcionando
