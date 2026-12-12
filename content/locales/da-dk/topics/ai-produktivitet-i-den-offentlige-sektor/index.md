# AI-produktivitet i den offentlige sektor

Målinger af, hvad AI-kodeassistenter reelt gør ved udviklernes output – hvor stor en andel af forslagene der accepteres, hastighedsgevinster i kontrollerede studier, gennemløb af pull requests og hvor meget kode der overlever – hviler på et oprigtigt modstridende evidensgrundlag, allerede før de offentlige begrænsninger lægges oven i: dataklassifikation afgør, hvilke dele af en ældre systemportefølje et AI-værktøj overhovedet må røre, indkøbsforløb betyder, at det værktøj, der evalueres, ofte er en modelgeneration bagud i forhold til det nyeste, og krav til sikkerhedsgodkendelse styrer, hvem der må bruge det på hvad.

## Hvorfor det er vigtigt

De to mest citerede kontrollerede studier peger i hver sin retning. Peng m.fl.'s randomiserede forsøg med GitHub Copilot fra 2023 fandt, at udviklere løste en opgave med at bygge en HTTP-server fra bunden 55,8 % hurtigere med Copilot (1 t 11 min mod 2 t 41 min, n=95). METR's randomiserede forsøg fra 2025 fandt, at erfarne open source-udviklere, der arbejdede i *deres egne modne kodebaser*, var 19 % langsommere med AI-værktøjer fra begyndelsen af 2025 – samtidig med at de troede, de var omkring 20 % hurtigere. Begge studier er solide; modsigelsen er selve resultatet. Effekt på nye opgaver overføres ikke til effekt i modne kodebaser, og meget offentligt udviklingsarbejde foregår i modne kodebaser i systemporteføljer, der er ældre og mere særprægede end den typiske kommercielle kodebase. Central Digital and Data Office's Generative AI Framework for HMG (2024, <https://www.gov.uk/government/publications/generative-ai-framework-for-hmg>) opstiller principper for ansvarlig indførelse netop fordi dette evidensgrundlag ikke bare kan overtages fra leverandørernes demonstrationer; ministerierne forventes at vurdere værktøjerne op mod deres egne krav til datahåndtering og sikkerhed før udrulning.

## Matematikken

```
Acceptrate          = accepterede forslag / viste forslag
Fastholdelsesrate   = AI-kode, der overlever til merge / accepteret AI-kode
Hastighedsgevinst   = (t_kontrol − t_AI) / t_kontrol  (KUN fra kontrolleret sammenligning)
Ændring i gennemløb = Δ mergede PR'er/udvikler/uge

Dækningsfaktor i den offentlige sektor:
  andel af kodebasen, der er omfattet = kodelinjer i systemer, hvor klassifikationen
    (OFFICIAL, OFFICIAL-SENSITIVE, SECRET) overhovedet tillader værktøjet

Værdimodel = udviklere × omfattet dækning × sparet tid × belastet sats × udnyttelse
             – hvert led kræver lokal måling, og dækningsfaktoren
             har ingen pendant i den private sektor
```

## Regneeksempel

Et ministerium afprøver en AI-kodeassistent på tværs af 300 udviklere, men kun systemer klassificeret som OFFICIAL må bruge værktøjet – 70 % af porteføljen målt på bemanding, mens de resterende 30 % (systemer med højere klassifikation) er helt udelukket.

```
Omfattede udviklere = 300 × 0,70 = 210

Pilotresultat: selvrapporteret sparet tid 40 min/dag;
               målt besparelse på opgaveniveau 12 min/dag (0,2 t)
               – METR's opfattelseskløft, genskabt i praksis

Værdisæt det MÅLTE tal:
  210 × 0,2 t × 220 dage × £55/t belastet × 0,6 udnyttelse
  = 210 × 44 timer × £55 × 0,6
  = 9.240 timer × £55 × 0,6 ≈ £304.920/år i kapacitet

Omkostning: 210 licenser × £22/måned × 12 ≈ £55.440/år

Nettokapacitetsforhold ≈ 304.920 / 55.440 ≈ 5,5:1
```

Det kan finansieres ved omkring en tredjedel af den selvrapporterede gevinst, og først når loftet fra klassifikationen er lagt på. Havde man købt licenser til alle 300 udviklere på grundlag af det selvrapporterede tal, ville både den omfattede gruppe og den reelle besparelse være overdrevet.

## Sammenhængen med softwareudvikling

De discipliner, der kan overføres direkte: kør **pragmatiske forsøg** på ministeriets egen kodebase og rigtige opgaver, ikke på leverandørens demonstrationsopgaver, fordi METR-resultatet netop handler om modne kodebaser; behandl **acceptraten som en indikator, ikke et resultat** – høj accept med lav fastholdelse er softwareverdenens udgave af overdiagnosticering; par enhver påstand om gennemløb med et **stabilitetstjek**, da DORA's rapport fra 2025 fandt, at AI øger gennemløbet men forringer stabiliteten af ændringer, hvilket er præcis den nettogevinstanalyse, som [DORA-målinger for offentlig værdi](../dora-målinger-for-offentlig-værdi/) er bygget til at foretage; og vær ærlig om, at AI-værktøjer kan øge, ikke mindske, afstanden i ældre systemporteføljer med meget [teknisk gæld](../teknisk-gæld-som-udhuling-af-offentlig-værdi/), fordi træningsdata underrepræsenterer den COBOL, de 4GL-sprog og den skræddersyede mainframekode, der er udbredt i den offentlige sektor. Kvaliteten af forslagene er derfor ofte lavest netop i de systemer, der har mest brug for hjælp. Det hører sammen med det bredere spørgsmål om [værdien af AI i den offentlige sektor](../værdien-af-ai-i-den-offentlige-sektor/) og bør styres af de samme begrænsninger fra [værdien af cybersikkerhed i den offentlige sektor](../værdien-af-cybersikkerhed-i-den-offentlige-sektor/), som afgør, hvor et tredjepartsværktøj overhovedet må se kode eller data.

## Faldgruber

- **At overføre leverandørstudier**: at bruge hastighedsgevinster fra randomiserede forsøg på nye opgaver på integrationsarbejde i ældre systemer er netop den fejl, METR-studiet afslørede.
- **Selvrapportering som måling**: en kløft på 20 procentpoint mellem opfattet og målt effekt er den største kendte bias i denne litteratur, og den puster business cases op, der alene bygger på spørgeskemaer til udviklerne.
- **At overse loftet fra klassifikationen**: licens- og værdimodeller bygget på den samlede bemanding i stedet for den omfattede, klassifikationsgodkendte delmængde overdriver systematisk både omkostningseffektiviteten og den opnåelige dækning.
- **Forsinkelse fra indkøbsforløbet**: indkøb via rammeaftaler kan betyde, at et pilotprojekt evaluerer en modelgeneration, der er 12–18 måneder bagud i forhold til det offentligt tilgængelige, når den fulde udrulning sker, så den oprindelige business cases antagelse om hastighedsgevinst er forældet før idriftsættelsen.

## Kilder

- Peng S, et al., "The Impact of AI on Developer Productivity: Evidence from GitHub Copilot", 2023. <https://arxiv.org/abs/2302.06590>
- METR, "Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity", 2025. <https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/>
- DORA, 2025 State of AI-assisted Software Development report. <https://dora.dev/dora-report-2025/>
- Central Digital and Data Office, Generative AI Framework for HMG, 2024. <https://www.gov.uk/government/publications/generative-ai-framework-for-hmg>
