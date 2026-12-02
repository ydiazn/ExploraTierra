# Arquitectura técnica

## Stack recomendado para Google AI Studio
- React + TypeScript + Vite (si Vite está disponible en el runtime generado).
- CSS Modules o CSS variables; evitar UI kit pesado en MVP.
- IndexedDB mediante Dexie (o wrapper pequeño equivalente) para persistencia.
- Zod para validar contratos JSON.
- Service Worker con Workbox o estrategia manual pequeña, según compatibilidad del entorno.
- Vitest + Testing Library para pruebas unitarias/componentes; Playwright si el entorno permite E2E.

## Estructura sugerida
```text
src/
  app/                 # router, layout, providers
  features/
    home/
    missions/
    atlas/
    history/
    earth-lab/
    collection/
    teacher/
  domain/              # tipos y reglas de negocio
  content/             # loaders, schemas, paquetes JSON
  persistence/         # IndexedDB repositories
  pwa/                 # registration, update, offline status
  shared/              # UI, hooks, utilities
public/
  manifest.webmanifest
  icons/
  content/              # contenido inicial estático
```

## Límites de dominio
- UI no contiene hechos curriculares hardcodeados.
- Motor de actividades recibe un objeto de actividad y devuelve resultado/feedback.
- Persistencia se accede mediante repositorios, no directamente desde componentes.
- Contenido se valida antes de aparecer en la UI.
- La capa de sincronización futura no puede ser dependencia de la capa de aprendizaje.

## Persistencia mínima
- `profiles`: id local, alias opcional, avatar, createdAt.
- `missions`: missionId, status, bestScore, completedAt, attempts.
- `attempts`: id, profileId, missionId, activityId, answer, isCorrect, elapsedMs, createdAt.
- `rewards`: rewardId, profileId, earnedAt, sourceMissionId.
- `contentPackages`: packageId, version, installedAt, status.
- `settings`: theme, reducedMotion, soundEnabled, downloadPreferences.

## Estrategia de caché
- Precache: shell, CSS, JS, fuentes locales, iconos, home y contenido demo.
- Cache local: imágenes por paquete de unidad.
- IndexedDB: progreso, contenido estructurado y resultados.
- Actualizaciones: notificar disponibilidad; no romper sesión activa; conservar IndexedDB.

## Consideraciones Google AI Studio
Build mode puede generar/editar múltiples archivos y ejecutar una aplicación web full-stack con React cliente y Node.js servidor. Para este producto, mantener servidor apagado/no utilizado en MVP si no es imprescindible. No colocar claves de Gemini en el cliente. No llamar a Gemini para generar preguntas en tiempo real a menores; usar contenido editorial revisado.
