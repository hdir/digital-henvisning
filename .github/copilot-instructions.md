# Copilot-instruksjoner for digital-henvisning

## Formål

Repoet brukes til å utrede **digital henvisning** i helse- og omsorgssektoren. Det betyr å beskrive problem, mål, aktører, roller, kapabiliteter, informasjonsflyt og mulige tiltak, og å modellere dette med ArchiMate 3.2.

Artefaktene her er arbeidsdokumenter og er ikke normative. Kildegrunnlaget ligger i et annet repo (se under) og skal ikke dupliseres hit.

## Repoer og stier

Repoene må ligge i **samme overordnede mappe** (lokalt `C:\Git`). Alle stier i dette repoet er relative til roten av `digital-henvisning`.

```text
<felles mappe>/
├── digital-henvisning/     ← dette repoet (artefakter)
├── Digital-Forstelinje/    ← bakgrunnskilder, skills og metamodell  (https://github.com/hdir/Digital-Forstelinje)
└── architecture-by-ai/     ← agentbeskrivelser (virksomhetsarkitekt, utredningsinstruksen)  (https://github.com/hdir/architecture-by-ai)
```

Åpne `digital-henvisning.code-workspace` for å få bakgrunnen og skillene inn som egne rotmapper i VS Code. Da blir de søkbare og tilgjengelige som kontekst, og `input/`- og `images/`-mapper er ekskludert fra søk.

| Ressurs | Sti | Bruk |
|---|---|---|
| Kildeoversikt for digital henvisning | `docs/kilder.md` | **Start her.** Kuratert utvalg med relevans og avsnittshenvisninger. |
| Bakgrunnskilder | `../Digital-Forstelinje/background/` | Primærkilder konvertert til Markdown, med YAML-metadata. |
| ArchiMate 3.2-metamodell | `../Digital-Forstelinje/.llm/data/archimate32.json` | Gyldige elementtyper og relasjoner. |
| Metadataskjema for kildene | `../Digital-Forstelinje/.llm/data/metadata-schema.prov.md` | Forklarer feltene i YAML-hodet i kildedokumentene. |
| Fargereferanse for diagrammer | `../Digital-Forstelinje/docs/why/arkitektur-motivasjon.drawio` | Lagfarger brukt av `archimate-modellering`. |
| Eksisterende arkitekturarbeid | `../Digital-Forstelinje/docs/` | Tidligere modeller for Digital førstelinje (gjenbruk av elementer og navn). |

Hvis en sti utenfor dette repoet ikke finnes: stopp og si fra at repoet må klones ved siden av `digital-henvisning`. Ikke gjett innholdet.

## Lokale kommandoer

På Windows skal Copilot bruke `py` i stedet for `python` til lokale Python-kommandoer, for eksempel `py -m mkdocs build`.

## Regler for bruk av bakgrunnskildene

1. **Les `docs/kilder.md` først**, og gå deretter til de konkrete dokumentene og avsnittene som er relevante for oppgaven.
2. **Les bare Markdown-versjonene** (`*/markdown/*.md` og tilsvarende). Ikke les `input/`-katalogene (originale PDF-, DOCX- og HTML-filer) eller `images/`-katalogene, med mindre en figur må verifiseres.
3. **Store dokumenter skal ikke leses i sin helhet.** Flere er over 1 MB (for eksempel NOU 2026: 12 og Akson Bilag G2). Søk etter relevante ord (`henvis`, `henvisning`, `henvisningsrett`, `rekvisisjon`, `epikrise`, `basismelding`, `sykehusvalg`, `behandlingssted`) og les bare de aktuelle avsnittene.
4. **Vekt kildene etter metadata.** De fleste dokumentene har et YAML-hode med `id`, `creator`, `document_type`, `normative_level`, `status` og `access_level`. Normativt nivå i fallende rekkefølge er `legal_or_regulatory`, `formal_decision`, `mandatory_standard`, `recommended_standard`, `guideline`, `advisory`, `descriptive` og `none`. Dokumenter med `status: historical` brukes som bakgrunn, ikke som gjeldende føring.
5. **Oppgi kilde for alle faktapåstander.** Bruk dokument-ID når den finnes, ellers kortnavn, sammen med avsnittsoverskrift. Eksempel: `[ANNET-030 Helsenorge veikart, «Digital henvisning»]`. Merk tydelig om noe er **eksplisitt i kilden**, **utledet fra kilden** eller **foreslått i analysen**. Oppdrag fra tildelingsbrev og oppdragsdokumenter oppgis alltid med oppdrags-ID og/eller oppdragsnavn, for eksempel «TB2026-83 Ventetidsarbeid, deloppdrag 5 Mitt sykehusvalg» eller «ID: 2026-01 Digital samhandling» (NHN).
6. **Bakgrunnen er skrivebeskyttet.** Ikke opprett eller endre filer i `../Digital-Forstelinje/` eller `../architecture-by-ai/` fra dette repoet. Alle nye artefakter lagres her.
7. **Kopier ikke store tekstmengder.** Oppsummer og henvis i stedet, og hold sitater korte.
8. **Følg tilgangsnivået.** Ikke les `../Digital-Forstelinje/private/` uten at brukeren ber om det eksplisitt. Ikke gjengi innhold fra dokumenter med `access_level: restricted` eller `secret` i filer som committes.
9. **Bruk ikke absolutte stier** (`C:\...`) i filer som committes. Bruk relative stier som over.
10. **Sporbarhet:** Når et artefakt bygger på bakgrunnskildene, oppgi commit-hash for `Digital-Forstelinje`, slik det står i toppen av `docs/kilder.md`. Hent hashen med `git -C ../Digital-Forstelinje rev-parse --short HEAD`.

## Skills

Skillene ligger i `.github/skills/` som tynne pekere. Selve instruksen vedlikeholdes i kilderepoet, slik at det finnes bare én versjon.

| Skill i dette repoet | Kilde | Brukes til |
|---|---|---|
| `archimate-modellering` | `../Digital-Forstelinje/.llm/skills/archimate-modelleringv2/SKILL.md` | ArchiMate-diagrammer i Draw.io og PlantUML, med lagfarger og draw.io-XML. |
| `archimate-maal-analyse` | `../Digital-Forstelinje/.llm/skills/archimate-maal-analyse/SKILL.md` | Målhierarki med effektmål og resultatmål, mappet til Goal, Outcome, Requirement, Deliverable og Course of Action. |
| `archimate-kapabilitets-analyse` | `../Digital-Forstelinje/.llm/skills/archimate-kapabilitets-analyse/SKILL.md` | Kapabiliteter, verdistrømmer og interessenter i økosystemet. |
| `archimate-rolle-analyse` | `../Digital-Forstelinje/.llm/skills/archimate-rolle-analyse/SKILL.md` | Aktører, roller og verdiutveksling. |
| `kapabilitetsoversikt` | `../Digital-Forstelinje/.llm/skills/kapabilitetsoversikt/SKILL.md` | Hierarkisk kapabilitetskart i tre nivåer. |
| `virksomhetsarkitekt` | `../architecture-by-ai/.claude/agents/virksomhetsarkitekt.md` og `../architecture-by-ai/.claude/skills/utredningsinstruksen/SKILL.md` | Helhetlig vurdering på tvers av lag, strukturert etter utredningsinstruksen. |

Kildeskillene inneholder noen utdaterte stier:

- `.claude\skills\…` og `.claude\data\…` i Digital-Forstelinje betyr `../Digital-Forstelinje/.llm/skills/…` og `../Digital-Forstelinje/.llm/data/…`.
- Relative stier i kildeskillene, som `docs/why/…`, gjelder Digital-Forstelinje og må leses som `../Digital-Forstelinje/docs/why/…`.
- Lagringssteder som står i kildeskillene (for eksempel `visualiseringer/`) gjelder ikke her. Bruk strukturen under.

## Artefakter og konvensjoner

- **Språk:** norsk bokmål og klarspråk. Bruk faguttrykk slik de brukes i kildene, og forklar dem første gang.
- **Struktur** (mapper opprettes ved behov):
  - `docs/kilder.md`: kildeoversikt
  - `docs/analyse/`: analyser i Markdown (problem og mål, aktører og roller, kapabiliteter, tiltak)
  - `docs/modeller/`: ArchiMate-modeller (`.drawio`, `.puml`) med tilhørende `.md`-forklaring
- **ArchiMate:** Bruk bare elementtyper og relasjoner som finnes i `archimate32.json`, og lagfargene fra `archimate-modellering`. Gjenbruk navn på aktører, roller og kapabiliteter fra eksisterende modeller i `../Digital-Forstelinje/docs/` når de passer.
- **Utredning:** Strukturer anbefalinger etter utredningsinstruksens seks spørsmål (via `virksomhetsarkitekt`). Ta med nullalternativet og minst to reelle alternativer.
- **Helsefaglige hensyn:** Vurder alltid pasientsikkerhet, personvern (GDPR og Normen), samhandling og interoperabilitet, og klinisk arbeidsflyt.

## Faglig avgrensning: digital henvisning

Det sentrale oppdraget er **Mitt sykehusvalg**: TB2026-83 Ventetidsarbeid, deloppdrag 5, som viser til TB2026-60 Ventetidsarbeid, delleveranse 3. «Digital henvisning» er ett av delelementene i Helsedirektoratets gjennomføringsplan, sammen med blant annet predikerte ventetider, bedre søk, digital ombooking og ny timeavtaleløsning. Oppdrag om henvisningspraksis, henvisningsrett og avslag på henvisninger er relaterte, men ikke direkte relevante (se `docs/kilder.md`, A1 og A2).

Disse temaene går igjen i kildene og bør vurderes i utredningen (se `docs/kilder.md` for kilder):

- Henvisningsflyt mellom nivåer: fastlege eller kommune til spesialisthelsetjeneste, avtalespesialister og private aktører. Dette omfatter kvalitet, variasjon, avslag og «unødvendige» henvisninger.
- Henvisningsrett for flere profesjoner, for eksempel helsesykepleiere til BUP, kiropraktorer og fysioterapeuter.
- Innbyggerens rolle: digital henvisning via Helsenorge, oversikt og status, fritt behandlingsvalg og henvisningen som «billett».
- Nøytral henvisning og «henvisningshotell», for eksempel i tannhelsetjenesten.
- Samhandlingsmønstre: meldingsbasert (basismeldingen henvisning) sammenlignet med dokumentdeling (oppslag i henvisninger via Kjernejournal) og datadeling (HL7 FHIR), og hendelsesbaserte varsler.
- Samhandling før henvisning: felles vurdering, avklaringsteam og råd og veiledning mellom nivåene.
