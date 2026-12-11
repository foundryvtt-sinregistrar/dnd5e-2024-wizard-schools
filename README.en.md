# D&D 2024 — Wizard Schools

[Español](README.md) | **English**

![Foundry VTT verified](https://img.shields.io/badge/dynamic/json?url=https://raw.githubusercontent.com/foundryvtt-sinregistrar/dnd5e-2024-wizard-schools/main/module.json&query=%24.compatibility.verified&label=Foundry%20VTT%20verified&color=blue&logo=foundryvirtualtabletop&logoColor=white)
![dnd5e verified](https://img.shields.io/badge/dynamic/json?url=https://raw.githubusercontent.com/foundryvtt-sinregistrar/dnd5e-2024-wizard-schools/main/module.json&query=%24.relationships.systems%5B0%5D.compatibility.verified&label=dnd5e%20verified&color=blue&logo=dungeonsanddragons&logoColor=red)
[![Downloads](https://img.shields.io/github/downloads/foundryvtt-sinregistrar/dnd5e-2024-wizard-schools/total?label=Downloads)](https://github.com/foundryvtt-sinregistrar/dnd5e-2024-wizard-schools/releases)

<p align="center">
  <img src="docs/foundry/assets/banner-wizard-schools.webp" alt="D&D5e Wizard Schools: four classic Wizard subclasses">
</p>

> Adds the Conjurer, Enchanter, Necromancer, and Transmuter Wizard subclasses to the 2024 Wizard progression.

## Status

Version **2.14.3** was verified with Foundry VTT **14.371**, D&D5e **6.1.2**, and Player’s Handbook 2024 **3.0.0**.

## Requirements

- Foundry VTT 14.367 or newer.
- The dnd5e system 6.0.3 or newer.
- The official *Dungeons & Dragons Player's Handbook* (PHB 2024) module, version 2.2.0 or newer, which provides the 2024 Wizard class and spell content.

## Installation

Install from Foundry's Add-on Modules browser:

```text
https://github.com/foundryvtt-sinregistrar/dnd5e-2024-wizard-schools/releases/latest/download/module.json
```

Enable the module alongside dnd5e and PHB 2024.

## Activation and use

The native **D&D 2024 - Wizard Schools** compendium contains 24 documents in four folders. Add a subclass and its features to a Wizard from the compendium.

| Subclass | Level 3 | Level 6 | Level 10 | Level 14 |
| --- | --- | --- | --- | --- |
| Conjurer | Conjuration Savant, Minor Conjuration | Benign Transposition | Focused Conjuration | Durable Summons |
| Enchanter | Enchantment Savant, Hypnotic Gaze | Instinctive Charm | Split Enchantment | Alter Memories |
| Necromancer | Necromancy Savant, Grim Harvest | Undead Thralls | Inured to Undeath | Command Undead |
| Transmuter | Transmutation Savant, Minor Alchemy | Transmuter's Stone | Shapechanger | Master Transmuter |

## Updating

From the 1.14.x series, update to 2.14.0 or newer and install a translation module if needed. IDs, UUIDs, formulas, automation identifiers, and ItemGrant links remain stable; imported copies do not synchronize automatically.

## Included content

All four schools include advancements at levels 3, 6, 10, and 14. The base module is English; for Spanish, install `translate-dnd5e-wizard-schools-2024-es` together with Babele.

## Limitations

Foundry does not synchronize actor copies already imported from the compendium.

## Support and contributions

Report issues in the [module repository](https://github.com/foundryvtt-sinregistrar/dnd5e-2024-wizard-schools/issues).

## Development

See [LOCALIZATION.md](LOCALIZATION.md) for the localization contract and coverage validator. Translations must retain every document, activity, effect, and advancement ID.

## Screenshots

The four schools included in the module:

![Conjurer, Enchanter, Necromancer, and Transmuter](docs/foundry/assets/four-wizard-schools.webp)

Choosing a Wizard school when the character reaches level 3, with the base compendium in English:

![Level 3 Wizard school selector in English](https://raw.githubusercontent.com/foundryvtt-sinregistrar/translate-dnd5e-wizard-schools-2024-es/main/docs/foundry/assets/screenshots/Wizard-level3-choise-school-en.png)

With the [Wizard Schools Spanish Translation](https://github.com/foundryvtt-sinregistrar/translate-dnd5e-wizard-schools-2024-es) module and Babele enabled, the same selector is displayed in Spanish:

[![Selector de escuela de mago de nivel 3 en español](https://raw.githubusercontent.com/foundryvtt-sinregistrar/translate-dnd5e-wizard-schools-2024-es/main/docs/foundry/assets/screenshots/Wizard-level3-choise-school-es.png)](https://github.com/foundryvtt-sinregistrar/translate-dnd5e-wizard-schools-2024-es)

## License and credits

See [LICENSE](LICENSE) and [CHANGELOG.md](CHANGELOG.md).
