# Vurdering efter Green Book (femdelt business case)

Green Book er HM Treasurys obligatoriske vejledning i vurdering og evaluering af den britiske stats
udgiftsforslag. Dens centrale værktøj, den femdelte business case-model (five-case model), tvinger en
business case til at besvare fem separate spørgsmål – er det en god idé, skaber det værdi, kan det
indkøbes, har vi råd til det, og kan det leveres – i stedet for at koge det hele ned til ét tal, som en
minister kan vinke igennem.

## Hvorfor det er vigtigt

Ethvert udgiftsforslag i den britiske centraladministration over ministeriernes delegerede grænser skal
igennem en vurdering efter Green Book, før midlerne frigives, og HM Treasurys Green Book Review 2020
(offentliggjort efter kritik af, at processen var skæv til ugunst for fattigere regioner, se
<https://www.gov.uk/government/publications/green-book-review-2020-findings-and-response>)
skærpede kravet om, at mulighederne skal sammenlignes med en reel "minimumsindsats" som baseline, og at
den strategiske sammenhæng skal påvises, før valuta for pengene overhovedet vurderes. Selve den
femdelte model er ældre end Green Book – den stammer fra Office of Government Commerce som standardstruktur
for business cases – men Green Book-udgaven fra 2022 indlejrer den som den obligatoriske form for
enhver business case, der søger finansministeriets godkendelse:
<https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government>.

Pointen med at dele sagen op i fem er, at et forslag kan falde på hver enkelt dimension uanset de andre.
En strategisk velbegrundet, omkostningseffektiv flytning af en it-platform kan stadig dumpe den
kommercielle del, hvis kun én leverandør kan levere den (hvilket skaber en risiko ved
enkeltleverandørudbud), eller dumpe den ledelsesmæssige del, hvis ministeriet ikke har erfaring med at
levere programmer af den størrelse. En enkelt score for "valuta for pengene" skjuler præcis den slags
fejl.

## Matematikken

Den femdelte model er en struktur, ikke en formel, men hver del har sin egen kvantitative eller
evidensbaserede test:

```
1. Den strategiske del
   Dokumentation for et udgiftsformål, der er knyttet til organisationens strategi.
   Test: er der overhovedet et argument for forandring? ("gør ingenting" er altid en mulighed.)

2. Den økonomiske del
   Vurdering af muligheder op mod en baseline med "minimumsindsats" ved hjælp af
   samfundsøkonomisk cost-benefit-analyse eller omkostningseffektivitetsanalyse.
   Test: hvilken mulighed maksimerer den offentlige nettoværdi?
   Se samfundsøkonomisk cost-benefit-analyse og omkostningseffektivitetsanalyse

3. Den kommercielle del
   Markedsdialog, indkøbsvej, risikofordeling mellem
   køber og leverandør.
   Test: kan den foretrukne mulighed indkøbes på acceptable vilkår?

4. Den finansielle del
   Betalbarhed inden for ministeriets budgetrammer, finansieringskilde,
   behandling i balancen.
   Test: har vi råd til det, i år og hvert år derefter?

5. Den ledelsesmæssige del
   Styring, projektplan, plan for gevinstrealisering, risikoregister.
   Test: kan denne organisation faktisk levere det?
   Se gevinstrealisering
```

Den økonomiske del er der, hvor den kvantitative vurdering ligger: mulighederne sammenlignes på
grundlag af en nettonutidsværdi justeret med den [samfundsmæssige diskonteringsrate](../samfundsmæssig-diskonteringsrate/)
efter metoden for [samfundsøkonomisk cost-benefit-analyse](../samfundsøkonomisk-cost-benefit-analyse/), eller,
hvor gevinsterne ikke ærligt kan omregnes til penge, via
[omkostningseffektivitetsanalyse](../omkostningseffektivitetsanalyse-i-den-offentlige-sektor/) eller
[multikriterieanalyse](../multikriterieanalyse/).

## Regneeksempel

**Kommune**: en kommune, der vurderer et it-system til boligreparationer til £12 mio., gennemgår de fem
dele således. Den strategiske del: uden indgreb vil puklen af reparationer bryde den lovbestemte
standard for ordentlige boliger (decent homes) inden for 18 måneder. Den økonomiske del: tre muligheder
prissat over en vurderingsperiode på 10 år med en diskonteringsrate på 3,5 % (Green Book 2022's
standardrate for samfundsmæssig tidspræference) – "minimumsindsats" (lappe det gamle system, NNV
−£4,1 mio.), "køb" (standardplatform, NNV +£2,3 mio.), "udvikling" (skræddersyet platform, NNV +£0,6 mio.,
når en optimismebias på 40 % for softwareudvikling er lagt på den udiskonterede anlægsomkostning i
overensstemmelse med Green Book bilag A). Køb vinder den økonomiske del. Den kommercielle del: der findes
to levedygtige leverandører, og et konkurrenceudbud er muligt – bestået. Den finansielle del: anlægsmidler
kan fås fra Public Works Loan Board, og driftsomkostningerne passer ind i den mellemfristede økonomiske
plan – bestået. Den ledelsesmæssige del: kommunen har leveret to sammenlignelige systemer inden for de
seneste fem år – bestået. Forslaget gennemføres med "køb".

**Ministerium**: et forslag med en stærk økonomisk del (NNV +£40 mio.), men hvor kun én leverandør har den
relevante akkreditering, dumper den kommercielle dels test for konkurrence og tvinger enten en
dispensation til enkeltleverandørudbud igennem (med sin egen kontrolbyrde) eller en omskrivning af
kravspecifikationen, der åbner markedet – den økonomiske del alene ville aldrig have bragt det frem.

## Sammenhængen med softwareudvikling

Udviklingsteams i den offentlige sektor eller i tilskudsfinansierede organisationer ser som regel kun den
økonomiske del, fordi det er den del, produkt- og udviklingsledelsen bliver bedt om at begrunde ("hvad er
afkastet af denne migrering?"). Men en business case, der skal igennem finansministeriet eller et
tilskudsudvalg, har brug for alle fem, og udviklerne er ofte de bedst placerede til at besvare den
kommercielle del (kan det faktisk indkøbes, eller låser det os fast i én leverandørs proprietære format?)
og den ledelsesmæssige del (har vi leveranceevnen, eller afhænger det af, at tre bestemte personer ikke
siger op?). Betragt en anmodning om "bare tallene til business casen" som en anmodning om en femtedel af
den egentlige beslutning. Se [valuta for pengene](../valuta-for-pengene/) for, hvordan resultatet af den
økonomiske del som regel opsummeres, og [samlede ejeromkostninger](../samlede-ejeromkostninger-for-offentlig-it/)
for den finansielle dels sædvanlige kvantitative kerne.

## Faldgruber

- **At skrive den økonomiske del først og den strategiske del, så den passer.** Green Book Review 2020
  fandt netop denne fejl som drivkraft bag en skævhed i vurderingerne til fordel for steder og
  sektorer, der allerede var veldokumenterede, hvilket cementerede regional ulighed; den strategiske del
  bør fastlægge formålet, før mulighederne sammenlignes.
- **At behandle "minimumsindsats" som "gør ingenting".** Den korrekte baseline er den billigste
  mulighed, der stadig opfylder minimumskravene i lovgivning og sikkerhed, ikke en fantasi om nul i
  udgifter – en sammenligning med bogstaveligt nul puster alle mulighedernes tilsyneladende værdi op.
- **At springe den kommercielle og den ledelsesmæssige del over, fordi den økonomiske del er stærk.**
  Et forslag med høj NNV, der ikke kan indkøbes i konkurrence eller leveres af den organisation, der står
  bag, er ikke et forslag, der kan finansieres; finansministeriets bedømmere afviser rutinemæssigt af
  disse grunde, selv med en overbevisende økonomisk del.
- **At anvende den femdelte model én gang, i starten.** Green Book kræver, at sagen tages op igen ved
  hver efterfølgende godkendelsesport (strategisk skitse, foreløbig business case, fuld business case),
  efterhånden som omkostninger og evidens bliver mere sikre – en sag, der er frosset i skitsefasen, går
  glip af omkostningsstigninger, som en senere port ville have fanget.

## Kilder

- HM Treasury. "The Green Book: appraisal and evaluation in central government." 2022.
  <https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government>
- HM Treasury. "Green Book Review 2020: findings and response." 2020.
  <https://www.gov.uk/government/publications/green-book-review-2020-findings-and-response>
- HM Treasury / Infrastructure and Projects Authority. "Guide to developing the project business
  case." <https://www.gov.uk/government/publications/project-business-case-guide>
