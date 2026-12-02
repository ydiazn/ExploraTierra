# ExploraTierra — Geografía e Historia, 7.º grado

**Paquete de especificación OpenSpec para construir una PWA educativa offline-first en Google AI Studio Build mode.**

> Una aventura interactiva para descubrir nuestro planeta y la historia de la humanidad.

## Qué contiene

- `openspec/`: proyecto OpenSpec con contexto, propuesta inicial, diseño, requisitos por capacidad y tareas verificables.
- `docs/`: visión de producto, alcance MVP, arquitectura, UX, currículo, datos, calidad y riesgos.
- `prompts/`: prompts secuenciados para Google AI Studio; no pedir toda la aplicación en una única generación.
- `assets/images/`: moodboards visuales generados para orientar la dirección artística; no son pantallas aprobadas ni material curricular.
- `assets/source-references/`: capturas del índice del libro de Historia aportadas por el usuario.
- `assets/icons/`: icono SVG provisional.
- `assets/maps/`: mapa SVG esquemático de ejemplo, expresamente no cartográfico.
- `data/`: estructura inicial del catálogo curricular y una misión de demostración claramente marcada como prototipo.

## Cómo empezar en Google AI Studio

1. Abrir Google AI Studio → Build mode → crear una aplicación web.
2. Importar/subir este ZIP o los archivos del proyecto si la interfaz de Build mode no admite ZIP directamente.
3. Empezar con `prompts/00-master-brief.md` y pedir al agente que lea todos los documentos antes de modificar archivos.
4. Ejecutar las fases en orden: `01-foundation`, `02-core-experience`, `03-learning-content`, `04-offline-and-quality`.
5. No aceptar una implementación que solo tenga pantallas de demostración: exigir los criterios de aceptación de `openspec/changes/initial-exploratierra-pwa/tasks.md`.

Google AI Studio Build mode genera por defecto aplicaciones web con React en el cliente y un entorno Node.js en servidor. Para el MVP se recomienda **React + TypeScript + Vite** en cliente y no introducir backend salvo que una función realmente lo necesite. Mantener la experiencia principal local y desacoplada del servidor.

## Estado de la especificación

Esta es una especificación de producto y un plan de construcción, no una aplicación ya implementada. Las imágenes son referencias de estilo. El contenido curricular se limita a lo visible en las fuentes entregadas; no se han inventado explicaciones históricas detalladas ni objetivos oficiales no verificados.

## Fuentes curriculares proporcionadas

- *Cuaderno de mapas, séptimo grado*, Editorial Pueblo y Educación, Cuba, 2023. ISBN impreso 978-959-13-3810-5; versión digital 978-959-13-4101-3. El índice incluye Oriente Antiguo, Grecia Antigua, Península Itálica, Cuenca del Mediterráneo, Imperio Carolingio, mapas físicos y políticos continentales, El Caribe y el archipiélago cubano.
- *Geografía Física, séptimo grado*, Editorial Pueblo y Educación, Cuba, 2023. ISBN impreso 978-959-13-4069-6; versión digital 978-959-13-4330-7. El índice visible incluye representaciones geográficas, planeta Tierra, litosfera, atmósfera, hidrosfera y biosfera. El texto menciona la sección «Juega y aprende» con geogramas y sopas de palabras.
- Historia Universal, séptimo grado: capturas del índice aportadas en la conversación. Se identifican el capítulo introductorio y los capítulos sobre sociedad comunitaria, sociedades de la Antigüedad, Grecia y Roma, feudalismo europeo, desarrollo desigual de Asia/África/América y crisis del feudalismo/génesis del capitalismo. La identificación bibliográfica completa y las páginas posteriores a la parte visible deben confirmarse con el libro original.

## Regla curricular

Todo dato de historia, cronología, mapa, pregunta o explicación debe tener procedencia editorial/documental registrada, revisión docente y estado (`draft`, `reviewed`, `approved`). Los ejemplos de demostración no deben presentarse como contenido oficial validado.
