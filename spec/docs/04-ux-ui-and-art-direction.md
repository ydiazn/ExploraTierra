# UX/UI y dirección artística

## Concepto visual
**Atlas de explorador contemporáneo**: mezcla de cartografía ilustrada, museo interactivo y aventura narrativa. Evitar una estética de videojuego bélico o una interfaz infantil para preescolares.

## Paleta inicial (tokens revisables)
- Azul océano profundo: `#123B52`
- Turquesa cartográfico: `#22A6A1`
- Arena/pergamino: `#F3E7CF`
- Coral de acción: `#E76F51`
- Oro de recompensa: `#E4A93B`
- Verde de progreso: `#4D9B70`
- Texto principal: `#17232B`

## Tipografía
Usar una sans-serif de alta legibilidad para lectura e interfaz; reservar display decorativa para títulos breves. No incrustar texto importante dentro de imágenes.

## Pantallas principales
1. **Splash / onboarding**: marca, propuesta y botón «Comenzar aventura».
2. **Mi aventura**: tarjeta de continuidad, accesos a mundos y reto recomendado.
3. **Mapa de expediciones**: mapa ilustrado con nodos de misiones y estados bloqueado/disponible/completado.
4. **Ficha de misión**: objetivo, duración, asignatura, materiales y botón comenzar.
5. **Actividad**: foco visual único, instrucciones cortas, progreso y feedback.
6. **Atlas**: mapa, leyenda, capas, buscador local y ficha contextual.
7. **Laboratorio**: simulación con controles y explicación.
8. **Línea temporal**: períodos y acontecimientos con escalas temporales aproximadas claramente indicadas.
9. **Colección**: tarjetas de lugares, civilizaciones, fenómenos y logros.
10. **Docente**: preparar sesión, revisar progreso y exportar.

## Microinteracciones
- Transiciones cortas de 150–250 ms; no usar parallax pesado.
- Animación pequeña al acertar, siempre con alternativa visual/sonora no exclusiva.
- Feedback incorrecto respetuoso: «Casi. Observa la pista…»; evitar «¡Fallaste!» como castigo.
- Recompensa basada en dominio/terminación, no en tiempo de pantalla.

## Uso de imágenes
- `assets/images/world-atlas-moodboard.jpg`: referencia de composición del atlas mundial.
- `ui-moodboard-*.jpg`: referencias conceptuales de pantallas y estilo. Son imágenes generadas; contienen texto que puede tener errores. No reutilizar textos ni tratar mapas ilustrados como fuentes geográficas.
- Usar ilustraciones originales optimizadas en WebP/AVIF en producción; generar variantes por tamaño.

## Accesibilidad
- Texto base 16 px o superior cuando sea posible.
- Targets táctiles de 44×44 CSS px como referencia.
- Contraste WCAG AA.
- No codificar estado solo con color.
- Texto alternativo y descripciones para mapas.
- Subtítulos/transcripciones si se añade audio.
- Respetar `prefers-reduced-motion`.
