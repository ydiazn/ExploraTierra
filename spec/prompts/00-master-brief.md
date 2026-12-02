# Prompt maestro para Google AI Studio Build mode

Actúa como un equipo senior compuesto por product designer, arquitecto frontend, ingeniero PWA, diseñador de juegos educativos y especialista en calidad.

Construye **ExploraTierra**, una PWA instalable en español para estudiantes de séptimo grado en Cuba que integra Geografía Física e Historia Universal. El producto debe sentirse como una aventura contemporánea de exploración, no como un PDF o libro digitalizado.

## Antes de programar
1. Lee `README.md`, `openspec/project.md`, `openspec/AGENTS.md`, todos los documentos de `docs/` y los artefactos de `openspec/changes/initial-exploratierra-pwa/`.
2. Inspecciona el proyecto y el entorno real de Google AI Studio. No asumas que todas las dependencias o APIs están disponibles.
3. Resume arquitectura, pantallas, riesgos y plan de implementación; identifica conflictos entre los documentos antes de escribir código.
4. No inventes hechos, fechas, coordenadas, nombres históricos ni objetivos oficiales. Usa contenido demo etiquetado y deja los datos pendientes de validación.

## Dirección de producto
La experiencia principal debe ser offline-first, mobile-first, accesible y ligera. Usa React + TypeScript en cliente; IndexedDB para progreso; Service Worker y Cache Storage para offline. Evita backend, login, llamadas Gemini en tiempo de ejecución, mapas remotos y servicios externos en el MVP.

## Diseño
Usa los moodboards en `assets/images/` como inspiración visual solamente. No copies texto incrustado en ellos ni interpretes sus mapas como cartografía precisa. Crea una interfaz pulida: atlas ilustrado, tarjetas de expedición, feedback cálido, jerarquía clara y controles táctiles cómodos para estudiantes de 12–13 años.

## Regla de implementación
No generes toda la app en un único bloque. Trabaja por fases, mantén la app ejecutable y verifica cada fase. Toda acción visible debe funcionar. No sustituyas funcionalidades por botones decorativos ni datos falsos no etiquetados.

## Entregable
Una PWA funcional, con una misión vertical completa, mapas esquemáticos interactivos, línea temporal, dos simulaciones simples, colección y progreso local; además de pruebas y documentación. Sigue OpenSpec y no marques tareas como completadas sin evidencia.
