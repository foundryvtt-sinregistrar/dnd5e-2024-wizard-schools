# Changelog

## [Unreleased]

## [2.14.3] - 2026-12-10

### Changed

- Verified all four schools with Foundry VTT 14.371, D&D5e 6.1.2, and Player’s Handbook 2024 3.0.0.

### Fixed

- Split Enchantment now creates its two-target chat card when D&D5e has not provided message flags.
- Undead Thralls creates its weapon damage effect with a valid Foundry document ID.
- Compendium validation uses a temporary copy and can run while Foundry is open.

## [2.14.2] - 2026-11-27

### Changed

- Verified compatibility with Foundry VTT 14.370 and D&D5e 6.1.1.

### Fixed

- Preserve LevelDB bytes in Windows Git archives and exclude development files from distribution.

## [2.14.1] - 2026-10-27

### Changed

- Verified compatibility with Foundry VTT 14.369 and D&D5e 6.0.6.

## [2.14.0] - 2026-10-03

### Changed

- English is now the canonical compendium language.
- Moved the Spanish compendium translation to `translate-dnd5e-wizard-schools-2024-es` with Babele.
- Preserved all Item, activity, effect, folder, advancement, and UUID identifiers.
- Added cross-module localization coverage validation and a future-language template.
- Declared the official `dnd-players-handbook` (PHB 2024) module as a required dependency.

## [1.14.5] - 2026-10-02

### Changed

- Actualizada la compatibilidad declarada y los metadatos del pack para Foundry VTT 14.368 (mínimo 14.367) y dnd5e 6.0.3.
- Auditados los 24 Items, sus actividades, Active Effects, ItemGrant, UUID y campos `system.source`; se conservan todos los IDs existentes.
- Verificados los once hooks de automatización contra dnd5e 6.0.3, incluido el flujo de Polimorfar desde `dnd5e.spells24`.

## [1.14.4] - 2026-09-20

### Added

- Añadida infraestructura opcional de automatización avanzada sin dependencias externas.
- Automatizados los usos, recargas, concentración, curación, invocaciones y PG máximos compatibles.
- Añadidos estados persistentes para Mirada Hipnótica y Controlar Muertos Vivientes.
- Añadida la Piedra de Transmutador transferible y la gestión de Maestro Transmutador.
- Integrado Cambiar de Forma con Polimorfar 2024 sin consumir espacio de conjuro.
- Añadida asistencia para Encantamiento Instintivo y Modificar Recuerdos.
- Ampliadas las pruebas y la validación de actividades y efectos vinculados.

## [1.14.3] - 2026-09-17

### Added

- Añadidos iconos propios para Conjurador, Encantador, Nigromante y Transmutador.
- Asignado un icono temático diferente a cada rasgo.
- Organizado el compendio en cuatro carpetas, una por subclase.
- Ampliada la validación para comprobar imágenes y carpetas tanto en la fuente como en el pack.

## [1.14.2] - 2026-09-17

### Changed

- Sustituido el compendio de mundo por el pack nativo `dnd5e-2024-wizard-schools.classes24`.
- Actualizados todos los `ItemGrant` para usar UUID del módulo.
- Incluidos los 24 Items en `packs/classes24` con IDs estables.
- Eliminado el instalador y sincronizador de contenido de mundo.
- Añadida una migración confirmada por el GM para retirar el compendio legado y evitar duplicados.
- Añadidos scripts reproducibles de generación y validación del pack.

## [1.14.1] - 2026-08-29

### Added

- Añadidos **Encantador**, **Nigromante** y **Transmutador**.
- El módulo incluye ahora las cuatro escuelas ausentes del PHB 2024: Conjurador, Encantador, Nigromante y Transmutador.
- Todas usan progresión de subclase de Mago 2024: niveles 3, 6, 10 y 14.
- Añadidas actividades de salvación para Mirada Hipnótica, Encantamiento Instintivo, Modificar Recuerdos y Controlar Muertos Vivientes.
- Habituado a la Muerte en Vida automatiza la resistencia al daño necrótico mediante Active Effect.
- Cambiar de Forma y Maestro Transmutador incluyen usos y recuperaciones de descanso.
- Se mantienen IDs estables del Conjurador de la versión 1.14.0.

## [1.14.0] - 2026-08-28

### Added

- Primera versión de prueba para Foundry VTT 14.363 + dnd5e 5.2.x.
- Añadido Conjurador 2024.
- Añadidos cinco rasgos y progresión ItemGrant 3/6/10/14.
- Instalación automática en compendio de mundo con IDs estables.
