# Offline PWA

## ADDED Requirements

### Requirement: Instalable
La aplicación MUST incluir manifest, iconos, nombre, colores de tema y service worker válido para permitir instalación en navegadores compatibles.

#### Scenario: Instalar
- GIVEN que el navegador cumple los criterios de instalación
- WHEN el usuario selecciona instalar o añadir a pantalla de inicio
- THEN aparece ExploraTierra como aplicación independiente

### Requirement: Shell offline
Tras una primera carga satisfactoria, el shell de la aplicación MUST abrir sin conexión.

#### Scenario: Abrir en modo avión
- GIVEN que el shell ha sido almacenado en caché
- WHEN el estudiante abre la PWA en modo avión
- THEN puede entrar al inicio y consultar contenido previamente almacenado

### Requirement: Almacenamiento local
La aplicación MUST usar almacenamiento local estructurado para progreso y contenido, gestionar cuota/errores y no borrar datos silenciosamente.

#### Scenario: Almacenamiento lleno
- GIVEN que el navegador informa cuota insuficiente
- WHEN la app intenta guardar una descarga
- THEN informa del problema, conserva los datos existentes y ofrece liberar paquetes opcionales

### Requirement: Exportar e importar
La aplicación MUST permitir exportar/importar progreso y paquetes de contenido mediante archivos locales versionados, con validación antes de aplicar cambios.

#### Scenario: Importación inválida
- GIVEN un archivo corrupto o de versión incompatible
- WHEN el usuario intenta importarlo
- THEN se rechaza sin sobrescribir el progreso existente
