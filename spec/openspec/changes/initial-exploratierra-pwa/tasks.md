# Tasks

## 1. Descubrimiento y configuración

- [ ] 1.1 Inspeccionar el entorno de Google AI Studio y crear el proyecto React + TypeScript; verificar que arranca y que el árbol de archivos queda documentado.
- [ ] 1.2 Crear tokens de diseño, tipografía, iconografía y layout responsive; verificar en viewport 360 px, 390 px y tablet.
- [ ] 1.3 Configurar TypeScript estricto, lint y pruebas; verificar que `build`, `lint` y `test` pasan.

## 2. Shell y navegación

- [ ] 2.1 Implementar navegación principal y rutas de Inicio, Geografía, Historia, Atlas, Laboratorio, Misiones, Colección y Docente; verificar cada ruta y navegación atrás.
- [ ] 2.2 Implementar onboarding breve, modo invitado y perfil local con alias opcional; verificar que no solicita correo ni datos personales.
- [ ] 2.3 Implementar diseño visual base con recursos propios y estados vacíos; verificar contraste, legibilidad y ausencia de botones inertes.

## 3. Motor de contenido y misión vertical

- [ ] 3.1 Definir schemas TypeScript/Zod para curso, unidad, misión, actividad, fuente y paquete; verificar validación de fixtures válidos e inválidos.
- [ ] 3.2 Implementar motor para selección única, verdadero/falso, emparejamiento, ordenar y completar; verificar puntuación y feedback con pruebas unitarias.
- [ ] 3.3 Construir una misión de demostración «El Nilo y el territorio egipcio» marcada como prototipo pendiente de revisión curricular; verificar flujo completo de inicio a final.
- [ ] 3.4 Implementar guardado de intentos y progreso en IndexedDB; verificar persistencia tras cerrar/recargar la PWA.

## 4. Atlas y tiempo histórico

- [ ] 4.1 Crear visor SVG interactivo con etiquetas, puntos y zonas; verificar interacción táctil, teclado y alternativa textual.
- [ ] 4.2 Añadir mapas demo Oriente Antiguo, Grecia Antigua y Península Itálica claramente marcados como esquemáticos hasta validación; verificar que no se presentan como cartografía a escala.
- [ ] 4.3 Implementar línea temporal para los períodos/capítulos identificados en las fuentes; verificar que fechas no confirmadas no se inventan.
- [ ] 4.4 Implementar retos de localización con evaluación y feedback; verificar aciertos, errores y reintentos.

## 5. Laboratorio y gamificación

- [ ] 5.1 Implementar simulación día/noche con control táctil; verificar que funciona offline y respeta movimiento reducido.
- [ ] 5.2 Implementar simulación ciclo del agua con estados y explicación; verificar que se identifica como modelo didáctico.
- [ ] 5.3 Implementar XP, insignias y colección deterministas; verificar que repetir misiones no duplica recompensas de primera finalización.

## 6. PWA y operación offline

- [ ] 6.1 Configurar manifest, iconos, theme color y service worker; verificar criterios de instalación en Chrome Android.
- [ ] 6.2 Precachear shell y recursos esenciales; verificar abrir, navegar y recargar en modo avión después de la primera carga.
- [ ] 6.3 Implementar gestión de paquetes y cuota; verificar error de almacenamiento sin pérdida de datos existentes.
- [ ] 6.4 Implementar exportación/importación de contenido y progreso con validación; verificar archivo corrupto, versión incompatible y round-trip válido.

## 7. Herramientas docentes

- [ ] 7.1 Implementar modo docente local con PIN opcional y advertencia de seguridad; verificar bloqueo y demora tras intentos fallidos.
- [ ] 7.2 Implementar creación de sesión a partir de misiones existentes; verificar exportación del paquete sin datos privados.
- [ ] 7.3 Implementar resumen local de resultados; verificar que XP no se etiqueta como nota oficial.

## 8. Calidad, accesibilidad y validación curricular

- [ ] 8.1 Auditar WCAG 2.2 AA en flujos principales; verificar teclado, foco, contraste, etiquetas y reduced motion.
- [ ] 8.2 Ejecutar pruebas en Android real de gama baja y al menos un navegador de escritorio; registrar versión, dispositivo y resultados.
- [ ] 8.3 Ejecutar pruebas offline: primera carga, modo avión, reinicio, actualización de service worker y recuperación de almacenamiento; adjuntar evidencias.
- [ ] 8.4 Revisar todos los contenidos publicados contra las fuentes y obtener aprobación docente; verificar que no quedan elementos `draft` en el paquete publicado.
- [ ] 8.5 Medir bundle, rendimiento y peso de paquetes; verificar presupuesto documentado y optimizar recursos pesados.
- [ ] 8.6 Preparar guía de instalación, uso estudiante, modo docente y actualización de contenido; verificar que una persona no técnica puede seguirla.
