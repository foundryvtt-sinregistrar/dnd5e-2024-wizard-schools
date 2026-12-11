# D&D 2024 — Wizard Schools

[Español](README.md) | **English**

<p align="center">
  <img src="docs/foundry/assets/banner-wizard-schools.webp" alt="D&D5e Wizard Schools: four classic Wizard subclasses">
</p>

[![Latest release](https://img.shields.io/github/v/release/foundryvtt-sinregistrar/dnd5e-2024-wizard-schools?label=release)](https://github.com/foundryvtt-sinregistrar/dnd5e-2024-wizard-schools/releases/latest)
[![Total downloads](https://img.shields.io/github/downloads/foundryvtt-sinregistrar/dnd5e-2024-wizard-schools/total?label=total%20downloads)](https://github.com/foundryvtt-sinregistrar/dnd5e-2024-wizard-schools/releases)

Adapts the Conjurer, Enchanter, Necromancer, and Transmuter Wizard subclasses from the 2014 *Player's Handbook* to the 2024 Wizard progression.

## Compatibility

Minimum versions and versions verified with module release **2.14.3**.

| Component | Minimum version | Verified version |
| --- | --- | --- |
| Foundry VTT | 14.367 | 14.371 |
| dnd5e | 6.0.3 | 6.1.2 |
| Player’s Handbook 2024 | 2.2.0 | 3.0.0 |

The official *Player’s Handbook 2024* module provides the 2024 Wizard class and spells.

## Installation

1. In Foundry’s Add-on Modules browser, select **Install Module**.
2. Paste this URL into the manifest field and install the module.

   ```text
   https://github.com/foundryvtt-sinregistrar/dnd5e-2024-wizard-schools/releases/latest/download/module.json
   ```

## Activation and use

1. Open a dnd5e world and enable this module and PHB 2024.
2. At level 3, choose a school in the Wizard’s subclass picker. You can also add it from the compendium and follow the advancement prompts on the character sheet.

The **D&D 2024 - Escuelas de Mago** compendium contains 24 documents in four folders.

| Subclass | Level 3 | Level 6 | Level 10 | Level 14 |
| --- | --- | --- | --- | --- |
| Conjurer | Conjuration Savant, Minor Conjuration | Benign Transposition | Focused Conjuration | Durable Summons |
| Enchanter | Enchantment Savant, Hypnotic Gaze | Instinctive Charm | Split Enchantment | Alter Memories |
| Necromancer | Necromancy Savant, Grim Harvest | Undead Thralls | Inured to Undeath | Command Undead |
| Transmuter | Transmutation Savant, Minor Alchemy | Transmuter's Stone | Shapechanger | Master Transmuter |

When you use Master Transmuter’s Panacea, check manually for any remaining curses, diseases, or other poisons.

## Spanish translation

The base compendium’s features are in English. To display them in Spanish, select **Spanish** as the Foundry language, install Babele and [this module’s Spanish translation](https://github.com/foundryvtt-sinregistrar/translate-dnd5e-wizard-schools-2024-es), and enable both add-ons in the same world.

## Screenshots

The four schools included in the module.

![Conjurer, Enchanter, Necromancer, and Transmuter](docs/foundry/assets/four-wizard-schools.webp)

Subclass picker with the base English compendium.

![Level 3 Wizard school picker in English](docs/foundry/assets/screenshots/Wizard-level3-choise-school-en.png)

The same picker with the Spanish translation and Babele.

![Level 3 Wizard school picker in Spanish](docs/foundry/assets/screenshots/Wizard-level3-choise-school-es.png)

## Updating

Copies of features and subclasses already imported into character sheets retain their original data. Consult the updated compendium to incorporate changes. Document IDs, UUIDs, and automation identifiers remain stable across versions.

If you are upgrading from the `1.14.x` series, update to `2.14.0` or later and install the translation module if you use the compendium in Spanish. Formulas and `ItemGrant` links are preserved.

[Changelog](CHANGELOG.md)

## Limitations

Automation is optional. Resolve narrative outcomes manually and follow the module’s prompts when Foundry requires intervention to select or modify a target.

## Support

- [Module issues](https://github.com/foundryvtt-sinregistrar/dnd5e-2024-wizard-schools/issues)

## Development

- [Localization contract and stable identifiers](LOCALIZATION.md)
- [Architecture, validation, and migration](TECHNICAL.md)

## License and credits

Code by `foundryvtt-sinregistrar` is distributed under the MIT license. Dungeons & Dragons rules text and third-party content are governed by their respective licenses. [License](LICENSE)
