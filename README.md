# Cognite Data Fusion Unit Catalog

This repository stores a comprehensive unit catalog for Cognite Data Fusion (CDF) with a focus on standardization, comprehensiveness, and consistency. The catalog is maintained in two primary JSON files located in `versions/v1/`:

1. `units.json`: Contains a list of units with their metadata.
2. `unitSystems.json`: Contains various unit systems and their quantities.

## Structure

### units.json

Each item in the `units.json` has the following structure:

```json
{
    "externalId": "string",
    "name": "string",
    "longName": "string",
    "symbol": "string",
    "aliasNames": ["string", ...],
    "quantity": "string",
    "conversion": {
        "multiplier": "float",
        "offset": "float"
    },
    "source": "string",
    "sourceReference": "URL"
}
```

- `externalId`: The external identifier for the unit. Its structure follows the pattern `{quantity}:{unit}` (e.g., `temperature:deg_c`), where both quantity and unit are lowercase with whitespaces replaced by underscores (`_`). When using QUDT units (preferred when available), the unit portion should match the QUDT name with the same formatting rules. Note that hyphens (`-`) in the unit portion are currently preserved.
- `name`: The primary name of the unit (e.g., `DEG_C`).
- `longName`: A descriptive name for the unit (e.g., `degree Celsius`).
- `symbol`: The symbol for the unit (e.g., `°C`).
- `aliasNames`: An array of possible **aliases** for the unit.
- `quantity`: Specifies the physical quantity the unit measures (e.g., `Temperature`).
- `conversion`: An object containing **multiplier** and **offset** values for converting between units. Store at most **17 significant digits** following the IEEE 754 double-precision round-trip limit.
- `source`: The primary source of the unit (e.g., `qudt.org`).
- `sourceReference`: A URL reference to the unit definition on an external source, if available. For QUDT units, this must follow the format `https://qudt.org/vocab/unit/{UNIT_NAME}` where UNIT_NAME matches the `name` field.

### unitSystems.json

Each item in the `unitSystems.json` has the following structure:

```json
{
    "name": "string",
    "quantities": [
        {
            "name": "string",
            "unitExternalId": "string"
        },
        ...
    ]
}
```
- `name`: The name of the unit system (e.g., `default`, `SI`).
- `quantities`: An array containing the physical quantities and their associated units in the system.

## Validations and Tests

To ensure the integrity of the catalog, the following tests are conducted:

1. **Syntax Check**: Every unit item in `units.json` must have the specified keys.
2. **Unique IDs**: All unit `externalIds` in `units.json` must be unique.
3. **Reference Validation**: There should be no references to non-existent unit `externalIds` in `unitSystems.json`.
4. **Default Quantities**: All quantities must be present in the `unitSystems.json` for the default quantity.
5. **Consistent References**: All quantity references in `unitSystems.json` must exist in `units.json`.
6. **Unique Quantity-Alias Pairs**: All pairs of (`alias` and `quantity`) must be unique across all units, for all aliases in `aliasNames`.
7. **Unique Unit Aliases**: Each unit's `aliasNames` array must contain only unique values, with no duplicate entries allowed.
8. **ExternalId Format**: All unit `externalIds` must follow the pattern `{quantity}:{unit}`, where both `quantity` and `unit` are in **snake_case**.
9. **Standard Conditions**: Aliases and symbols referring to volumes at standard conditions (e.g. `Sm³`, `scf`, `STB`) may only be used by units of standard-condition quantities (`Standard Volume`, `Standard Volume Flow Rate`, `Mass Per Standard Volume`, `Energy Per Standard Volume`, `Standard Volume per time per pressure`, `Gas Liquid Ratio`, `Liquid Gas Ratio`).
10. **Source References**: Units with source `Energistics` must reference `https://www.energistics.org/energistics-unit-of-measure-standard`, and custom or derived units must have a `null` `sourceReference`.

### Running Tests

```bash
mvn test                    # Run all tests
mvn verify                  # Run tests and code style checks (ktlint)
mvn clean verify            # Full clean build with all validations
```

### Duplicate and Equivalent Units

The test suite includes duplicate detection (`DuplicatedUnitsTest`) that identifies units with identical conversion factors within the same quantity. The system distinguishes between:

- **Duplicate units**: Units that should be removed from the catalog (same conversion, no valid reason for both to exist)
- **Equivalent units**: Legitimately different representations of the same unit (e.g., `w`, `v-a`, and `j-per-sec` for Power)

Known equivalent units are whitelisted in `src/test/kotlin/EquivalentUnits.kt`. The CI pipeline runs duplicate detection on every PR and posts results as a comment.

## Releasing

Maven Central publication, Git tags, and GitHub Releases are automated from `main` when the version in `pom.xml` is bumped. Maintainer steps and retry/backfill instructions are in [RELEASING.md](RELEASING.md).

## Attribution
Some of the units are sourced from QUDT.org, which is licensed under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).
These are marked with the `qudt.org` source.

## Code ownership
Copyright 2023 Cognite AS

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.

This license applies to any code/data file in this repository, unless otherwise noted.

## Contribution

To maintain the consistency and quality of the unit catalog, please ensure any contributions adhere to the established structure and guidelines. Before submitting any additions or modifications:

1. **Verify your changes**: Ensure all tests and code style checks pass. You can run the tests locally for faster feedback, or rely on the automated GitHub CI checks that run on every pull request.

2. **Provide meaningful PR descriptions** that explain:
   - Summary of the changes introduced in the pull request
   - The rationale behind the changes/contributions
   - Which customers/use cases this change addresses

3. **Follow unit source preferences**:
   - Prefer using QUDT units when available (source from https://qudt.org/vocab/unit/)
   - For QUDT units, ensure `sourceReference` follows the format: `https://qudt.org/vocab/unit/{UNIT_NAME}`
   - Other standards or publications may be used when a suitable QUDT entry does not exist
   - Units defined in the [Energistics Unit of Measure Standard](https://www.energistics.org/energistics-unit-of-measure-standard) use `"source": "Energistics"` and `"sourceReference": "https://www.energistics.org/energistics-unit-of-measure-standard"`
   - Units that are not defined directly by a source use `"source": "Custom based on <source> - <url>"` (or `"Derived from ..."` with the derivation) and `"sourceReference": null`

4. **Keep measurement conditions in the quantity, not in the alias**:
   - Volumes at standard conditions (`Sm³`, `scf`, `STB`, ...) belong to the standard-condition quantities, never to `Volume` or `Volume Flow Rate`, so that they are not converted to in-situ volumes. Units within a standard-condition quantity are converted as plain volumes (Energistics Unit of Measure Usage Guide §3.3.3 and §3.3.4)
   - Gauge pressure units (e.g. `barg`, `psig`) convert to absolute pressure by adding one standard atmosphere (Energistics Unit of Measure Usage Guide §3.3.1)

5. **Handle equivalent units appropriately**:
   - If adding a unit with the same conversion factors as an existing unit for the same quantity, determine if it's a legitimate equivalent or a duplicate
   - Legitimate equivalent units (e.g., different scientific notations like "W" vs "V·A") should be added to the whitelist in `src/test/kotlin/EquivalentUnits.kt`
   - True duplicates should be avoided; instead, add the alternative name as an alias to the existing unit

6. **Validate unit structure**:
   - Ensure `externalId` follows the pattern `{quantity}:{unit}` in snake_case
   - Add comprehensive aliases to support various naming conventions users might use
   - Follow the oilfield prefix convention for oilfield units: `M` means thousand and `MM` means million (e.g. `Mscf` = 10³ scf, `MMscf` = 10⁶ scf)
   - No need to add spacing or character variants of an alias: lookups ignore whitespace around `/`, `^`, `(` and `)`, treat `·`, `⋅`, `•`, `∙`, `*` and spaces as multiplication, and treat `µ`/`μ`, `Ω`/`Ω` and `º`/`°` as the same character (e.g. `LB / GAL` matches `LB/GAL`, and `kW h` matches `kW·h`)
   - Verify conversion factors are correct (formula: `baseUnitValue = (unitValue + offset) * multiplier`)

### Release Schedule

To ensure stability and proper validation of changes:
- New versions of the unit catalog are published at most every 2 months, depending on contributions
- Critical bug fixes may be released outside of this schedule as needed
- After a release is published on GitHub, the changes are deployed across CDF clusters within two weeks

Please keep this schedule in mind when planning your contributions.
