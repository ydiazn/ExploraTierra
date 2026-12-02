# PWA, offline y distribución

## Primer uso
La primera instalación/carga necesita conectividad o un paquete preinstalado por un medio local. La documentación debe decirlo claramente; no prometer instalación inicial sin ninguna transferencia de archivos.

## Funcionamiento offline
- Shell y rutas principales disponibles tras primera carga.
- Misiones y recursos disponibles localmente.
- Progreso guardado en IndexedDB.
- Estado de conexión visible y no intrusivo.
- No llamadas a red para evaluar actividades.

## Paquetes de contenido
Un paquete por unidad puede contener `manifest.json`, datos JSON, imágenes optimizadas, mapas SVG y versión de schema. El usuario debe poder ver tamaño y espacio disponible antes de instalarlo.

## Intercambio
Exportar/importar archivos locales. En Android el selector de archivos/compartir depende del navegador y sistema; no prometer Bluetooth directo desde la PWA. Documentar canales posibles y probarlos en los dispositivos reales disponibles.

## Actualizaciones
- Actualizar app shell sin borrar progreso.
- Versionar datos y migraciones.
- Mostrar aviso cuando hay actualización lista.
- Permitir aplazar actualización hasta terminar una misión.
- Mantener una versión funcional si falla la actualización.
