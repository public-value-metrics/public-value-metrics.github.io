# Betaling efter resultater og sociale effektobligationer (PbR/SIB'er)

Betaling efter resultater (payment by results, PbR) betaler en leverandør efter verificerede, opnåede
resultater, ikke efter udførte aktiviteter. En social effektobligation (social impact bond, SIB) er en
bestemt finansieringsstruktur inden for PbR, hvor private eller filantropiske investorer finansierer
leverancen på forhånd og kun får pengene tilbage – med et afkast – fra en offentlig bestiller, hvis
uafhængigt målte resultater når de aftalte tærskler. Dermed flyttes leverancerisikoen fra skatteyderne
til investorerne.

## Hvorfor det er vigtigt

Verdens første SIB blev lanceret i fængslet HMP Peterborough i september 2010: Social Finance rejste
£5 mio. fra 17 investorer til at finansiere "One Service", der arbejdede med indsatte med korte domme
(under 12 måneder) for at nedbringe tilbagefaldet, og justitsministeriet (Ministry of Justice) og Big
Lottery Fund indvilligede i kun at betale investorerne tilbage, hvis antallet af nye domme faldt med
mindst 7,5 % i forhold til en matchet national sammenligningsgruppe. Den sidste gruppe i pilotprojektet i
Peterborough viste et fald i nye domme på 9,7 %, et godt stykke over tærsklen, og investorerne fik deres
penge tilbage med et afkast. Mekanismen var vigtig, fordi den løste et konkret problem for bestilleren:
staten ville betale for resultater i stedet for input, men kunne ikke bære den økonomiske risiko ved en
indsats, der måske ikke virkede, så SIB-strukturen flyttede risikoen over på investorer, der var villige
til at påtage sig den. Government Outcomes Lab (GO Lab) ved Blavatnik School of Government i Oxford
vedligeholder i dag det mest komplette offentlige evidensgrundlag om PbR og SIB'ers resultater på
verdensplan, følger langt over 200 effektobligationer globalt og offentliggør forskningen i, hvilke
designtræk der hænger sammen med succes eller fiasko. Den lektie, evidensgrundlaget gang på gang vender
tilbage til, er, at *det valgte resultatmål*, og hvem der bærer risikoen for ikke at nå det, afgør næsten
alt andet om, hvordan en PbR-kontrakt faktisk opfører sig i praksis.

## Matematikken

```
PbR-betaling = grundbetaling (hvis nogen) + Σ (opnået resultat × enhedspris pr. resultat)

Afkast til investorer i en social effektobligation:
  Investorernes udlæg = kapital på forhånd, der finansierer leverancen
  Resultatbetaling    = bestilleren betaler kun, hvis resultatet ≥ tærsklen, skaleret efter
                        hvor langt over tærsklen præstationen lander
  Investorernes afkast = modtagne resultatbetalinger − investorernes udlæg
                         (en forrentning, ofte med loft, der afspejler den påtagne risiko)

Centrale designparametre, der afgør hele kontraktens adfærd:
  Resultatmål           – skal være et resultat, ikke et output (se resultater versus output)
  Sammenligning/kontrafaktisk – som regel en matchet gruppe (se kontrafaktisk analyse)
  Betalingstærskel      – mindste forbedring, før nogen betaling udløses
  Betalingskurve        – lineær, trinvis eller med loft over tærsklen
  Fradrag for tilskrivning/dødvægt – se additionalitet og dødvægt
```

## Regneeksempel

**Peterborough One Service** (illustrative tal hentet fra offentliggjorte evalueringer):

```
Rejst investorkapital:           £5.000.000
Gruppe:                          ~3.000 mandlige indsatte med korte domme fordelt på to grupper
Tærskel:                         ≥7,5 % fald i nye domme mod en matchet national
                                  sammenligningsgruppe, ellers ingen betaling
Resultat for gruppe 1:           8,4 % fald – under den kontraktlige barre for den
                                  gruppe alene efter de oprindelige regler
Samlet/endeligt resultat:        9,7 % fald – over tærsklen
Resultatbetaling:                staten (Ministry of Justice / Big Lottery Fund)
                                  betaler pr. procentpoint over tærsklen og finansierer
                                  investorernes tilbagebetaling plus et afkast
```

**Kommunal PbR-kontrakt (illustrativ)**: en indsats for familier købes ind til £4.000 pr. henvist familie
(aktivitetsbetaling) plus £6.000 pr. familie uden ny underretning om børn 12 måneder efter
afslutningen (resultatbetaling). 200 familier henvist, 150 sager afsluttet, 96 er fortsat uden ny
underretning efter 12 måneder:

```
Aktivitetsbetaling  = 200 × £4.000 = £800.000
Resultatbetaling    = 96 × £6.000  = £576.000
Samlet kontraktomkostning = £1.376.000 for 96 bekræftede varige resultater
Omkostning pr. bekræftet resultat ≈ £14.333 (se omkostning pr. resultat)
```

## Sammenhængen med softwareudvikling

Betaling efter resultater er et problem med at afstemme incitamenter, før det er et dataproblem, og
datasystemet er det sted, hvor afstemningen enten holder eller brister. Uafhængig, manipulationssikker
verifikation af resultater er hele spillet: bestilleren og leverandøren har modsatrettede incitamenter i
forhold til, hvordan en tvetydig sag kodes, så systemet, der registrerer resultaterne, har brug for et
revisionsspor, en aftale om datadeling med den uafhængige verifikator (ofte et andet organ end
leverandøren, nogle gange et officielt statistikorgan, der matcher mod politi- eller ydelsesregistre) og
uforanderlig versionering af resultatdefinitionen – PbR's pendant til faldgruben "at omdefinere målet" i
[nøgletal i den offentlige sektor](../nøgletal-i-den-offentlige-sektor/). Beregninger af tilskrivning afhænger af
metoder med matchede grupper fra [kontrafaktisk analyse](../kontrafaktisk-analyse/), som kræver
reproducerbar kode, der kan revideres, ikke et enkeltstående regneark. Og selve målet skal være et reelt
resultat, ikke en stedfortrædende aktivitet – se [resultater versus output](../resultater-versus-output/) –
fordi en PbR-kontrakt, der betaler for et output, blot omdøber almindelig finansiering med ekstra
transaktionsomkostninger. Hvor en SIB's sociale afkast modelleres på forhånd, låner vurderingen typisk
direkte fra metoden i [socialt afkast af investeringer](../socialt-afkast-af-investeringer/).

## Faldgruber

- **At betale for et stedfortrædende resultat, der er let at manipulere**: "fremmøde til sessioner" er en
  aktivitet forklædt som et resultat; insistér på et mål, der afspejler den faktiske forandring, man
  ønsker (tilbagefald, beskæftigelse, stabil bolig).
- **Intet troværdigt kontrafaktisk scenarie**: uden en matchet sammenligningsgruppe kan en forbedring
  være regression mod gennemsnittet eller en bredere tendens, ikke programmets effekt – se
  [kontrafaktisk analyse](../kontrafaktisk-analyse/) og
  [additionalitet og dødvægt](../additionalitet-og-dødvægt/).
- **At undervurdere transaktions- og evalueringsomkostninger**: uafhængig verifikation, datasamkøring og
  kontraktadministration i PbR- og SIB-ordninger løber rutinemæssigt op i tocifrede procentdele af
  kontraktværdien – GO Lab's evidensgrundlag dokumenterer det som en tilbagevendende årsag til, at
  ordninger lukkes.
- **Fløde-skumning eller "parkering"**: leverandører, der betales pr. resultat, har et direkte incitament
  til at prioritere de klienter, der med størst sandsynlighed ville klare sig alligevel, og nedprioritere
  de sværeste sager – design betalingstrin eller justering for sagssammensætning for at modvirke det.

## Kilder

- Government Outcomes Lab, University of Oxford, Blavatnik School of Government.
  <https://golab.bsg.ox.ac.uk/>
- Social Finance, "Peterborough Social Impact Bond" evaluation summaries.
  <https://golab.bsg.ox.ac.uk/case-studies/peterborough-social-impact-bond/>
- Ministry of Justice, "Peterborough Social Impact Bond HMP Doncaster: Final Reconviction Results
  for the Peterborough Social Impact Bond."
