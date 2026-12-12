# Trivselsjusterede leveår (WELLBY)

En WELLBY er ét ekstra point i livstilfredshed på den gængse trivselsskala fra 0 til 10 for én person i ét
år. Den er det strukturelle modstykke til QALY i sundhedsøkonomi – én enhed, der lader en sammenligne
indsatser, hvis resultater ellers intet har til fælles – men bygget på subjektiv trivsel frem for kliniske
helbredstilstande og beskrevet i HM Treasurys "Wellbeing guidance for appraisal: supplementary Green Book
guidance" (2021).

## Hvorfor det er vigtigt

Cost-benefit-vurderinger har brug for en fælles enhed til at sammenligne et tilskud til en ungdomsklub med
et trafiksikkerhedsprojekt og en tjeneste for mental sundhed, som ikke deler noget resultatmål. Sundhedsøkonomien
løste dette for kliniske indsatser med QALY: et kvalitetsjusteret leveår, vægtet fra 0 (død) til 1 (fuldt
helbred). HM Treasurys vejledning om trivsel udvider den samme logik til offentlige udgifter uden for
sundhedsområdet og bruger ONS' harmoniserede spørgsmål om livstilfredshed ("Alt i alt, hvor tilfreds er du
med dit liv for tiden?", besvaret 0–10) som resultatstige i stedet for et indeks over helbredstilstande. En
WELLBY på 1 betyder, at én persons livstilfredshed stiger med et helt point i ét år (eller tilsvarende, at ti
personers tilfredshed stiger med 0,1 point hver i et år – WELLBY'er lægges sammen på tværs af en befolkning,
ligesom QALY'er gør). HM Treasurys vejledning fastsætter en illustrativ pengeværdi pr. WELLBY (omkring
£13.000 i 2019/20-priser), udledt ved at afstemme data om subjektiv trivsel med andre tilgange til værdien af
et leveår, hvilket giver dem, der vurderer, en måde at værdisætte resultater i penge – mindre ensomhed,
social sammenhængskraft, adgang til grønne områder – som teknikker til [trivselsværdisætning](../trivselsværdisætning/)
tidligere kun kunne beskrive, ikke sammenligne på lige fod med udgifter til sundhed eller sikkerhed.

## Matematikken

```
WELLBY = Δ livstilfredshed (skala 0–10) × antal år, ændringen varer
         (lagt sammen for alle berørte personer)

Værdisat trivselsgevinst = frembragte WELLBY'er × værdi pr. WELLBY (HMT's referenceværdi)

jf. QALY = Δ nytte af helbredstilstand (skala 0–1) × år levet i den tilstand
```

Tilfredshedsskalaen fra 0 til 10 og QALY'ens nytteskala fra 0 til 1 kan ikke bytte plads uden et
omregningstrin; HM Treasurys vejledning drøfter, hvordan de to afstemmes, så fx en sundhedsindsats vurderet i
QALY'er og en social indsats vurderet i WELLBY'er ikke i stilhed tælles dobbelt eller forbliver
usammenlignelige inden for den samme [vurdering efter Green Book](../vurdering-efter-green-book/).

## Regneeksempel

**Kommunal indsats mod ensomhed**: en besøgsvenneordning betjener 400 isolerede ældre borgere.
Opfølgende undersøgelser viser, at den gennemsnitlige livstilfredshed stiger fra 5,2 til 6,0 (en gevinst på
0,8 point), og effekten skønnes at vare i 2 år, før den aftager.

```
WELLBY'er = 400 personer × 0,8 point × 2 år = 640 WELLBY'er

Værdi i penge = 640 × £13.000 = £8.320.000
```

Over for en årlig programomkostning på £300.000 (£600.000 over 2 år) er forholdet mellem gevinst og
omkostning omkring 8.320.000 / 600.000 ≈ **13,9:1** – et tal, der nu kan stå i den samme vurderingstabel som
et sundhedsprojekts omkostning pr. afværget QALY eller et transportprojekts besparelser i rejsetid.

**Velgørende organisation, mindre skala**: et lokalt kunstprogram når 50 deltagere med en målt gevinst i
tilfredshed på 0,3 point, der varer 1 år.

```
WELLBY'er = 50 × 0,3 × 1 = 15 WELLBY'er
Værdi i penge = 15 × £13.000 = £195.000
```

## Sammenhængen med softwareudvikling

- Enhver borgerrettet tjeneste, der allerede indsamler et spørgsmål om livstilfredshed eller trivsel (det gør
  mange kommunale platforme og platforme for sundhed og omsorg efter ONS' fire standardspørgsmål om trivsel),
  kan beregne WELLBY'er direkte fra eksisterende datapipelines i stedet for at bestille skræddersyet økonomisk
  evaluering for hver ændring af tjenesten.
- WELLBY'er giver udviklingsteams, der bygger til rapportering efter [loven om social værdi](../loven-om-social-værdi/)
  eller [socialt afkast af investeringer](../socialt-afkast-af-investeringer/), en nationalt standardiseret nævner
  godkendt af HM Treasury, så man undgår en spredning af skræddersyede "effektscorer", der ikke kan
  sammenlignes på tværs af kontrakter eller leverandører.
- Fordi WELLBY'er kan lægges sammen på tværs af mennesker og tid, passer de rent ind i den slags opfølgning på
  resultater på befolkningsniveau, der bruges i systemer for
  [resultatbaseret ansvarlighed](../resultatbaseret-ansvarlighed/) – et tjenestedashboard kan rapportere
  akkumulerede WELLBY'er frembragt pr. kvartal, sådan som et sundhedsvæsen rapporterer vundne QALY'er.

## Faldgruber

- **At antage, at selvrapporterede gevinster i tilfredshed fuldt ud kan tilskrives indsatsen** – uden en
  kontrafaktisk situation (sammenligningsgruppe eller før/efter-design med kontrol) kan man ikke adskille
  WELLBY-gevinsten fra generelle tendenser; se [kontrafaktisk analyse](../kontrafaktisk-analyse/).
- **At blande WELLBY'er og QALY'er i én sum uden afstemning** – HM Treasurys vejledning siger udtrykkeligt, at
  de to bruger forskellige skalaer og forskellige underliggende værditeorier; at lægge dem naivt sammen tæller
  overlappende velfærd dobbelt.
- **At bruge referenceværdien i penge ukritisk** – tallet i £ pr. WELLBY er et skøn over et nationalt
  gennemsnit med reelle usikkerhedsbånd; HM Treasurys vejledning anbefaler følsomhedsanalyse frem for at
  behandle det som en fast vekselkurs.

## Kilder

- HM Treasury. "Wellbeing guidance for appraisal: supplementary Green Book guidance." (2021)
  <https://www.gov.uk/government/publications/wellbeing-guidance-for-appraisal-supplementary-green-book-guidance>
- ONS. "Personal well-being user guidance" (de fire standardspørgsmål om trivsel).
  <https://www.ons.gov.uk/peoplepopulationandcommunity/wellbeing>
- HM Treasury. "The Green Book: Central Government Guidance on Appraisal and Evaluation."
