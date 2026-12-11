# D&D 2024 — Escuelas de magia de mago

**Español** | [English](README.en.md)

<p align="center">
  <img src="docs/foundry/assets/banner-wizard-schools.webp" alt="D&D5e Wizard Schools: cuatro subclases clásicas de mago">
</p>

[![Última versión](https://img.shields.io/github/v/release/foundryvtt-sinregistrar/dnd5e-2024-wizard-schools?label=versi%C3%B3n)](https://github.com/foundryvtt-sinregistrar/dnd5e-2024-wizard-schools/releases/latest)
[![Descargas totales](https://img.shields.io/github/downloads/foundryvtt-sinregistrar/dnd5e-2024-wizard-schools/total?label=descargas%20totales)](https://github.com/foundryvtt-sinregistrar/dnd5e-2024-wizard-schools/releases)

Adapta las subclases de mago Conjurador, Encantador, Nigromante y Transmutador del *Player's Handbook* de 2014 a la progresión de mago de 2024.

## Compatibilidad

Versiones mínimas y versiones verificadas con el módulo **2.14.3**.

| Componente | Versión mínima | Versión verificada |
| --- | --- | --- |
| Foundry VTT | 14.367 | 14.371 |
| dnd5e | 6.0.3 | 6.1.2 |
| Player’s Handbook 2024 | 2.2.0 | 3.0.0 |

El módulo oficial *Player’s Handbook 2024* aporta la clase de mago y los conjuros de 2024.

## Instalación

1. En el navegador de complementos de Foundry, selecciona **Instalar módulo**.
2. Pega esta URL en el campo del manifiesto e instala el módulo.

   ```text
   https://github.com/foundryvtt-sinregistrar/dnd5e-2024-wizard-schools/releases/latest/download/module.json
   ```

## Activación y uso

1. Abre un mundo de dnd5e y activa el módulo y el PHB 2024.
2. Al alcanzar el nivel 3, elige una escuela en el selector de subclase del mago. También puedes añadirla desde el compendio y seguir los pasos de avance de la ficha.

El compendio **D&D 2024 - Escuelas de Mago** contiene 24 documentos en cuatro carpetas.

| Subclase | Nivel 3 | Nivel 6 | Nivel 10 | Nivel 14 |
| --- | --- | --- | --- | --- |
| Conjurador | Experto en Conjuración, Conjuración Menor | Trasposición Benigna | Conjuración Concentrada | Invocaciones Duraderas |
| Encantador | Experto en Encantamiento, Mirada Hipnótica | Encantamiento Instintivo | Duplicar Encantamiento | Modificar Recuerdos |
| Nigromante | Experto en Nigromancia, Cosecha Siniestra | Siervos Muertos Vivientes | Habituado a la Muerte en Vida | Controlar Muertos Vivientes |
| Transmutador | Experto en Transmutación, Alquimia Menor | Piedra de Transmutador | Cambiar de Forma | Maestro Transmutador |

Cuando uses Panacea de Maestro Transmutador, revisa manualmente si quedan maldiciones, enfermedades u otros venenos.

## Traducción al español

Los rasgos del compendio base están en inglés. Para verlos en español, selecciona **Español** como idioma de Foundry, instala Babele y la [traducción de este módulo](https://github.com/foundryvtt-sinregistrar/translate-dnd5e-wizard-schools-2024-es), y activa ambos complementos en el mismo mundo.

## Capturas de pantalla

Las cuatro escuelas incluidas en el módulo.

![Conjurador, Encantador, Nigromante y Transmutador](docs/foundry/assets/four-wizard-schools.webp)

Selector del compendio base en inglés.

![Selector de escuela de mago de nivel 3 en inglés](docs/foundry/assets/screenshots/Wizard-level3-choise-school-en.png)

El mismo selector con la traducción al español y Babele.

![Selector de escuela de mago de nivel 3 en español](docs/foundry/assets/screenshots/Wizard-level3-choise-school-es.png)

## Actualización

Las copias de rasgos y subclases ya importadas en fichas conservan los datos de la versión con la que se importaron. Consulta el compendio actualizado para incorporar los cambios. Los identificadores de documentos, UUID e identificadores de automatización se conservan entre versiones.

Si vienes de la serie `1.14.x`, actualiza a `2.14.0` o posterior e instala el módulo de traducción si usas el compendio en español. Las fórmulas y los enlaces `ItemGrant` se conservan.

[Historial de cambios](CHANGELOG.md)

## Limitaciones

La automatización es opcional. Resuelve manualmente los resultados narrativos y sigue los avisos del módulo cuando Foundry requiera intervención para seleccionar o modificar un objetivo.

## Soporte

- [Incidencias del módulo](https://github.com/foundryvtt-sinregistrar/dnd5e-2024-wizard-schools/issues)

## Desarrollo

- [Contrato de localización e identificadores estables](LOCALIZATION.md)
- [Arquitectura, validación y migración](TECHNICAL.md)

## Licencia y créditos

El código de `foundryvtt-sinregistrar` se distribuye bajo la licencia MIT. El texto de reglas de Dungeons & Dragons y el contenido de terceros se rigen por sus respectivas licencias. [Licencia](LICENSE)
