---
name: archimate-modellering
description: Bruk ved ArchiMate 3.2-modellering og arkitekturdiagrammer i Draw.io (.drawio) eller PlantUML (.puml), for eksempel aktør-/rollekart, målhierarki, kapabilitetskart eller lagdelte samhandlingsmodeller for digital henvisning. Gir lagfarger, elementtyper, relasjoner og draw.io-XML-konvensjoner.
---

# ArchiMate-modellering (Draw.io og PlantUML)

Denne skillen er en peker. Den faglige instruksen vedlikeholdes i Digital-Forstelinje.

## Gjør dette

1. Les og følg `../Digital-Forstelinje/.llm/skills/archimate-modelleringv2/SKILL.md`. Stien er relativ til roten av dette repoet.
2. Valider elementtyper og relasjoner mot `../Digital-Forstelinje/.llm/data/archimate32.json`.
3. Bruk fargene i `../Digital-Forstelinje/docs/why/arkitektur-motivasjon.drawio` som referanse. Kildeskillen kaller fila `docs/why/arkitektur-motivasjon.drawio`.

## Tilpasninger for dette repoet

- Lagre nye diagrammer i `docs/modeller/` i dette repoet, ikke i `visualiseringer/` slik kildeskillen sier. Legg en kort `.md`-fil ved siden av diagrammet som forklarer innhold og kilder.
- Legg kildehenvisning (dokument-ID og avsnitt fra `docs/kilder.md`) i tooltip på elementer som bygger på bestemte kilder.
- Ikke endre filer i `../Digital-Forstelinje/`.
- Hvis kildefila ikke finnes: stopp og si fra at Digital-Forstelinje må klones ved siden av dette repoet.
