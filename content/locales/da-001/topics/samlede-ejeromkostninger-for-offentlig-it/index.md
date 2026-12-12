# Samlede ejeromkostninger (TCO) for offentlig it

Samlede ejeromkostninger er et systems fulde livscyklusomkostning – anskaffelse plus hvert eneste års drift – tilbagediskonteret til en fælles dato. I offentlig it er den mest pålidelige fejl i prognoser at sammenligne leverandører eller muligheder alene på anskaffelsesprisen, når drift og vedligeholdelse typisk udgør et sted mellem halvdelen og fire femtedele af den samlede regning over levetiden.

## Hvorfor det er vigtigt

HM Treasurys Green Book kræver, at den økonomiske del af enhver business case efter den femdelte model dækker omkostningerne over hele levetiden, ikke kun anlægsudgifterne – alligevel har National Audit Office gentagne gange fundet ministerier, der godkendte it-investeringer på grundlag af en ufuldstændig eller optimistisk prognose for driftsomkostningerne, blot for at opdage den reelle driftsomkostning, når systemet er i drift, og anlægsbudgettet er lukket. Government Digital Service og Central Digital and Data Office's Technology Code of Practice (<https://www.gov.uk/guidance/the-technology-code-of-practice>) skubber ministerierne mod cloud og standardhosting, delvis fordi det gør den løbende omkostning synlig og sammenlignelig, i stedet for at den begraves i et enkelt anlægstal for indkøbet, der ser forførende lavt ud ved godkendelsen og dyrt forkert ud tre år senere.

## Matematikken

```
TCO = Anskaffelsesomkostning + Σ(t=1..N) Årlig driftsomkostning_t / (1+r)^t
      − restværdi (tilbagediskonteret)

r = HM Treasury Green Books standarddiskonteringsrate, 3,5 %/år
    (faldende skala for horisonter ud over 30 år)

Driftsomkostningens bestanddele: hosting/licenser, support og vedligeholdelse,
sikkerhedsrettelser og compliance, personaletid, planlagt fornyelse/migrering
```

Se [samfundsmæssig diskonteringsrate](../samfundsmæssig-diskonteringsrate/) for, hvorfor diskonteringsfaktoren har betydning over et systems typiske levetid på 5–10 år, og [udvikle eller købe i den offentlige sektor](../udvikle-eller-købe-i-den-offentlige-sektor/) for, hvordan TCO indgår i en beslutning om at udvikle eller købe.

## Regneeksempel

Et ministerium sammenligner to sagsbehandlingssystemer over en horisont på 5 år med Green Books diskonteringsrate på 3,5 %.

```
System A: anlæg £3.500.000, drift £250.000/år
System B: anlæg £1.800.000 (ser billigere ud), drift £650.000/år
          (tungere leverandørsupport og integrationsbyrde)

Naiv sammenligning alene på anlæg: B vinder, £1,8 mio. < £3,5 mio.

Sum af diskonteringsfaktorer, 5 år ved 3,5 %: 0,966+0,934+0,902+0,871+0,842 ≈ 4,515

TCO_A = 3.500.000 + 250.000 × 4,515 = 3.500.000 + 1.128.750 = £4.628.750
TCO_B = 1.800.000 + 650.000 × 4,515 = 1.800.000 + 2.934.750 = £4.734.750
```

TCO vender den naive beslutning: System B er en smule dyrere over fem år, når driftsomkostningen er tilbagediskonteret og lagt sammen, fordi driftens andel af omkostningen over levetiden er 62 % (2.934.750 / 4.734.750) mod System A's 24 % – et konkret eksempel på konstateringen af, at "vedligeholdelsen er størstedelen af regningen", helt skjult af en sammenligning af listepriser.

## Sammenhængen med softwareudvikling

TCO er det tal, der bør disciplinere enhver beslutning om at [udvikle eller købe](../udvikle-eller-købe-i-den-offentlige-sektor/) og enhver sag om afdrag på [teknisk gæld](../teknisk-gæld-som-udhuling-af-offentlig-værdi/), fordi rente på gæld og udskudt vedligeholdelse begge er driftsomkostningslinjer, der hører hjemme i den samme tilbagediskonterede sum, uanset om nogen har fulgt dem. Udviklere, der foreslår en platform eller en leverandør, bør fremlægge hele TCO-tabellen, ikke indkøbsprisen, fordi indkøbsprisen netop er det tal, som Green Books økonomiske del er designet til at forhindre ministerier i at støtte sig til alene. TCO er også den ærlige nævner for vurderinger af [valuta for pengene](../valuta-for-pengene/) – VFM sammenligner gevinst med omkostning, og en undervurderet omkostningslinje puster hvert VFM-forholdstal i business casen op.

## Faldgruber

- **Sammenligning kun af anlæg**: den mest almindelige fejl ved indkøb – at sammenligne leverandørers listepriser uden en tilsvarende prognose for driftsomkostningerne for hver mulighed.
- **At udelade omkostninger til exit og migrering**: udtræk af data ved kontraktens udløb, flytning til ny platform og bøder for leverandørbinding er reelle TCO-linjer, som sjældent optræder i den oprindelige business case.
- **At udelade omkostninger til sikkerhed og compliance**: rytmen for programrettelser, fornyet akkreditering og revisionsomkostninger vokser med systemets alder og kompleksitet – se [værdien af cybersikkerhed i den offentlige sektor](../værdien-af-cybersikkerhed-i-den-offentlige-sektor/) – og udelades rutinemæssigt af driftsprognosen.
- **Ikke-tilbagediskonteret sammenligning af muligheder med forskellige omkostningsprofiler**: at sammenligne en anlægstung mulighed med en driftstung uden diskontering favoriserer systematisk den mulighed, der tilfældigvis skubber flest omkostninger ud i de senere år.

## Kilder

- HM Treasury, *The Green Book: Central Government Guidance on Appraisal and Evaluation*, 2022. <https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government/the-green-book-2020>
- Central Digital and Data Office, Technology Code of Practice. <https://www.gov.uk/guidance/the-technology-code-of-practice>
- National Audit Office, *Digital Transformation in Government*. <https://www.nao.org.uk/>
