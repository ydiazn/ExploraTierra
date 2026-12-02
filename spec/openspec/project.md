# Project Context: ExploraTierra

## Product
ExploraTierra es una PWA educativa, en español, para estudiantes de séptimo grado en Cuba. Integra Geografía Física e Historia Universal mediante exploración, mapas, misiones, retos, simulaciones y colecciones.

## Users
- Estudiante de aproximadamente 12–13 años, con acceso desigual a teléfono, almacenamiento, electricidad y conectividad.
- Profesor que necesita asignar actividades, observar comprensión y usar la herramienta en clase.
- Autor/editor curricular que prepara y valida paquetes de contenido.

## Context constraints
- La experiencia principal debe funcionar sin conexión después de la instalación y la primera carga/precarga de contenido.
- No exigir correo, cuenta en la nube ni datos personales sensibles para jugar.
- Diseñar para teléfonos Android modestos, pantallas pequeñas y conexiones intermitentes.
- Interfaz y contenidos en español claro, apropiados para séptimo grado y contexto cubano.
- La PWA complementa libros y cuadernos; no los reemplaza ni altera el programa oficial.
- Mantener una separación explícita entre contenido curricular verificado y contenido ilustrativo/prototipo.

## Technical direction
- Google AI Studio Build mode: aplicación web; React + TypeScript en cliente.
- PWA con manifest, service worker y estrategia offline-first.
- IndexedDB como persistencia local estructurada; Cache Storage para shell y recursos.
- Catálogo de contenido versionado en JSON; importación/exportación local para distribución offline.
- Backend remoto opcional y diferido; la app debe ser útil sin él.
- No depender de Google Maps, tiles remotos, fuentes externas ni APIs de IA en tiempo de ejecución.

## Product principles
1. Juego con propósito: cada mecánica refuerza un objetivo de aprendizaje.
2. Rigor y trazabilidad curricular.
3. Offline-first de verdad, no un modo degradado.
4. Privacidad por defecto y mínima recolección de datos.
5. Accesibilidad, legibilidad y controles táctiles.
6. Progreso motivador sin castigos, presión social ni rankings obligatorios.
