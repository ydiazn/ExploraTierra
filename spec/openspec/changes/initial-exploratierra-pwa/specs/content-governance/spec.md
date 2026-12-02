# Content Governance

## ADDED Requirements

### Requirement: Procedencia curricular
Cada unidad, misión, hecho, fecha, topónimo y explicación MUST registrar fuente, localizador (página/sección cuando esté disponible), autor/revisor y estado editorial.

#### Scenario: Publicar contenido
- GIVEN un elemento curricular en borrador
- WHEN un editor intenta incluirlo en el paquete de producción
- THEN el sistema lo excluye hasta que alcance el estado aprobado

### Requirement: Versionado de paquetes
Los paquetes MUST incluir identificador, versión, fecha, idioma, dependencias y compatibilidad mínima de esquema.

#### Scenario: Actualizar contenido
- GIVEN una nueva versión del paquete
- WHEN el estudiante la importa
- THEN se actualiza el contenido sin eliminar progreso ni duplicar recompensas

### Requirement: No inventar currículo
El sistema MUST diferenciar los datos presentes en las fuentes entregadas de las ampliaciones editoriales y no afirmar que una actividad forma parte del programa oficial sin verificación.

#### Scenario: Contenido no confirmado
- GIVEN una actividad ilustrativa creada para el prototipo
- WHEN se muestra a un editor
- THEN aparece marcada como ejemplo/prototipo pendiente de validación
