# Technical Foundation

## Architectural direction
The first implementation target is Android. Keep the domain model independent of Android UI so the notebook, pigment records and palette calculations can be tested on the JVM.

## Core data concepts
- Pigment identity: stable identifier, accepted name, synonyms and source.
- Material record: composition description, origin, preparation context and known variation.
- Colour observation: sample identity, measurement method, illuminant/observer metadata where known, and uncertainty.
- Digital swatch: colour-space identifier and numeric values, explicitly marked as a display approximation.
- Palette: ordered set of pigment/sample references and user notes.
- Source record: bibliographic identity, stable link, access date, rights status and evidence class.

## Data and privacy
User-created palettes and notes should remain local by default. Do not collect artwork, photographs, device identifiers or usage telemetry without a specific, disclosed purpose and a separately reviewed consent design.

## Verification
Test calculations and record validation as pure domain logic. Test rendering and touch interactions on Android emulators, then verify physical display and touch behaviour on real devices. A digital colour swatch is not a laboratory measurement.

## Safety and evidence
Do not publish recipes involving hazardous materials without reliable source support, hazard context and appropriate handling controls. Avoid presenting uncertain historical reconstructions as reproducible modern instructions.
