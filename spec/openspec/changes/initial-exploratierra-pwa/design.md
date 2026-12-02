# Design: ExploraTierra PWA

## Context

La PWA se construye en Google AI Studio Build mode, cuyo flujo actual genera aplicaciones web con frontend React y entorno Node.js. La conectividad del público objetivo es irregular; por eso la experiencia de estudiante no puede depender de llamadas de red en tiempo de ejecución.

## Goals / Non-Goals

**Goals**
- MVP instalable, táctil, rápido y útil offline.
- Integrar Historia y Geografía mediante misiones contextualizadas.
- Permitir que contenido y progreso sean portables.
- Mantener contenido curricular trazable y editable como datos.

**Non-Goals del MVP**
- LMS completo, gestión escolar institucional o calificaciones oficiales.
- Chatbot generativo para estudiantes.
- Multijugador en tiempo real o ranking público.
- Mapas globales de alta precisión con tiles remotos.
- Sincronización cloud obligatoria, autenticación institucional o backend Django.
- Cubrir con profundidad todos los capítulos sin revisión de materiales fuente.

## Architecture

### Cliente
- React + TypeScript; Vite si el entorno lo permite.
- Arquitectura por dominios: `app`, `features`, `content`, `persistence`, `pwa`, `shared`.
- Estado de interfaz efímero en React; estado persistente en IndexedDB.
- Catálogo de contenido JSON validado con Zod o validación equivalente.
- CSS variables/tokens y componentes accesibles; evitar librerías visuales pesadas.

### Offline
- Service Worker: precache del app shell, runtime cache para imágenes locales y assets.
- IndexedDB: perfiles locales, progreso, intentos, sesiones, contenido descargado y configuración.
- Cache Storage: recursos estáticos versionados.
- Un indicador visible informa «Sin conexión», «Contenido disponible» y estado de actualización.
- No hacer llamadas de red bloqueantes al iniciar o resolver una misión.

### Datos y sincronización
- Contenido empaquetado como JSON versionado, independiente de componentes UI.
- Importación/exportación de archivos `.etpack` (JSON/ZIP según viabilidad) con manifest, checksum y validación.
- Exportación de progreso separada del paquete curricular.
- Si en el futuro se incorpora servidor, la sincronización será opt-in, idempotente y no requisito de uso.

### Mapas
- MVP: SVG interactivo y/o Canvas 2D con geometrías locales y etiquetas accesibles.
- Los mapas esquemáticos deben estar rotulados como tales.
- Datos cartográficos precisos solo tras revisión de fuente y topónimos.
- No usar Google Maps ni tiles externos.

### Simulaciones
- Canvas/SVG/CSS y lógica determinista; evitar física compleja y dependencias WebGL.
- Simulaciones controlables con sliders/botones y texto explicativo.

## Information Architecture

1. Inicio / Mi aventura
2. Explora el planeta (Geografía)
3. Viajes por la Historia
4. Atlas interactivo
5. Laboratorio de la Tierra
6. Misiones y desafíos
7. Mi colección / Progreso
8. Modo docente
9. Ajustes / gestión de contenido

## UX Direction

- Concepto visual: «atlas de explorador contemporáneo»; cartografía ilustrada, texturas de pergamino usadas con moderación, océanos azul petróleo/turquesa, acentos coral/dorado y paneles oscuros para lectura.
- Evitar infantilizar: estudiantes de 12–13 años; personajes guía carismáticos, no caricatura de preescolar.
- Jerarquía: una acción principal por pantalla; fichas visuales con texto breve y opción «Saber más».
- Motivar con descubrimiento, progresión y colecciones; nunca con penalización por desconectarse.
- Usar las imágenes de `assets/images/` como moodboards de composición, no como assets finales ni fuente de texto.

## Content Model

`Course -> Subject -> Unit -> Topic -> Mission -> Activity -> AssessmentItem`

Entidades transversales: `Place`, `MapLayer`, `HistoricalPeriod`, `Civilization`, `Event`, `Simulation`, `Badge`, `SourceReference`, `ContentPackage`.

Cada registro curricular lleva `sourceRefs[]`, `editorialStatus`, `reviewedBy`, `reviewedAt`, `contentVersion`.

## Performance Budgets

- Shell comprimido objetivo: <= 1.5 MB sin imágenes de unidades.
- Imágenes de misión optimizadas y descargables por paquete; evitar vídeo autoplay.
- Interacción básica usable en Android de gama baja; objetivo de respuesta de interfaz <100 ms en acciones locales simples.
- No más de 2–3 dependencias principales de runtime sin justificar.

## Security / Privacy

- No secretos ni API keys en cliente.
- No datos sensibles de menores; alias opcional.
- Sanitizar archivos importados y validar tamaño, schema y versión.
- PIN local docente es solo barrera casual, no autenticación fuerte.

## Risks / Trade-offs

- [Fuentes incompletas] → limitar contenidos a índices visibles y dejar el resto como pendiente de verificación.
- [Mapas visuales inexactos] → usar esquemas claramente etiquetados hasta incorporar cartografía revisada.
- [Almacenamiento limitado] → paquetes pequeños y borrado explícito de cachés opcionales.
- [PWA en Android] → probar instalación y offline en Chrome Android real; no asumir que preview de AI Studio valida PWA.
- [Alcance grande] → MVP vertical con una misión completa, un mapa y una simulación antes de ampliar.

## Migration / Delivery Plan

1. Fundaciones y shell instalable.
2. Experiencia del estudiante y una misión end-to-end.
3. Atlas y línea temporal con datos de demostración marcados.
4. Laboratorio y minijuegos.
5. Persistencia, exportación/importación y modo docente.
6. Auditoría de contenido, accesibilidad y pruebas offline.

## Open Questions

- Confirmar edición y datos bibliográficos completos del libro de Historia.
- Obtener páginas completas de los capítulos de Historia y las páginas de mapas para validar hechos, fechas, leyendas y topónimos.
- Confirmar si el profesor necesita identificar estudiantes por código local o si el uso anónimo es suficiente.
- Confirmar si se distribuirán paquetes por Bluetooth, memoria USB, WhatsApp u otro canal concreto.
