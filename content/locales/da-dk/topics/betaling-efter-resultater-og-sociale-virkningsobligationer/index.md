# Betaling-efter-resultater og sociale virkningsobligationer (PbR/SIB'er)

Betaling-efter-resultater (PbR) betaler en udbyder baseret på verificerede opnåede resultater, ikke udførte aktiviteter. En social virkningsobligation (SIB) er en specifik PbR-finansieringsstruktur, hvor private eller filantropiske investorer finansierer tjenestelevering på forhånd og tilbagebetales — med en afkast — af en statslig ordregiver kun hvis uafhængigt målte resultater når aftalte tærskler, hvilket flytter leveringsrisikoen fra skatteyderen til investoren.

## Hvorfor det betyder noget

Verdens første SIB lancerede ved HMP Peterborough i september 2010: Social Finance rejste £5 millioner fra 17 investorer for at finansiere »One Service,« der arbejdede med kortdoms-fanger (under 12 måneder) for at skære ned på recidiv, med Justitsministeriet og Big Lottery Fund, der accepterede at tilbagebetale investorer kun, hvis gendomshændelser faldt med mindst 7,5 % mod en matchet national sammenligningskohorte. Den endelige kohorte af Peterborough-pilotenregistrerede en 9,7 %-reduktion i gendomme, komfortabelt over tærsklen, og investorer blev tilbagebetalt med et afkast. Mekanismen betød noget, fordi den løste et specifikt bestillingsproblem: regeringen ønskede at betale for resultater snarere end input, men kunne ikke absorbere den finansielle risiko ved en intervention, der måske ikke fungerede, så SIB-strukturen flyttede den risiko over på investorer villige til at underskrive den. Government Outcomes Lab (GO Lab) ved Oxfords Blavatnik School of Government vedligeholder nu den mest komplette offentlige evidensbase om PbR- og SIB-præstation verdensomspændende, der sporer vel over 200 virkningsobligationer globalt og offentliggør forskningen om, hvilke designtræk korrelerer med succes eller fejl. Lektionen, evidensbasen gentagne gange vender tilbage til, er, at den *valgte resultatmåling*, og hvem der bærer risikoen for at misse den, bestemmer næsten alt andet om, hvordan en PbR-kontrakt faktisk opfører sig i praksis.

## Beregningen

```
PbR-betaling = basisbetaling (hvis nogen) + Σ (opnået resultat
              × enhedspris pr. resultat)

Social virkningsobligation investorafkast:
  Investorudlæg       = forhåndskapital finansierende
                         tjenestelevering
  Resultatbetaling     = ordregiver betaler kun hvis resultat
                         ≥ tærskel, skaleret af hvor langt over
                         tærskel præstationen lander
  Investorafkast       = modtagne resultatbetalinger −
                         investorudlæg (en afkastrate, ofte
                         begrænset, der reflekterer risiko
                         taget)

Nøgledesignparametre, der bestemmer hele kontraktens adfærd:
  Resultatmåling              — skal være et resultat, ikke et
                                output (se resultater-versus-
                                output)
  Sammenligning/kontrafaktual  — normalt en matchet kohorte (se
                                kontrafaktisk analyse)
  Betalingstærskel             — minimumforbedring før nogen
                                betaling udløses
  Betalingskurve               — lineær, trinvis, eller
                                begrænset over tærsklen
  Tilskrivnings-/dødvægts-     — se tilskrivning-og-dødvægt
    rabat
```

## Gennemregnet eksempel

**Peterborough One Service** (illustrative tal trukket fra offentliggjorte evalueringer):

```
Investorkapital rejst:             £5.000.000
Kohorte:                            ~3.000 kortdoms-mandlige
                                    fanger over to kohorter
Tærskel:                            ≥7,5% reduktion i gendoms-
                                    Hændelser vs. matchet
                                    national sammenligningsgrup
                                    pe, eller ingen betaling
Kohorte-1-resultat:                 8,4% reduktion — under den
                                    kontraktlige bar for den
                                    kohorte alene under de
                                    oprindelige regler
Kombineret/endeligt kohorte-resultat: 9,7% reduktion — over
                                    tærskel
Resultatbetaling:                   regering (Justitsministeri
                                    et/Big Lottery Fund)
                                    betaler pr. procentpoint
                                    over tærskel, finansierende
                                    investortilbagebetaling
                                    plus et afkast
```

**Lokal myndigheds PbR-kontrakt (illustrativ)**: en familieinterventionstjeneste bestilles ved £4.000 pr. familie henvist (aktivitetsbetaling) plus £6.000 pr. familie uden yderligere børnebeskyttelseshenvisning 12 måneder efter afslutning (resultatbetaling). 200 familier henvist, 150 sager afsluttet, 96 forbliver henvisnings-fri ved 12 måneder:

```
Aktivitetsbetaling    = 200 × £4.000 = £800.000
Resultatbetaling       = 96 × £6.000  = £576.000
Samletkontraktkostpris = £1.376.000 for 96 bekræftede varige
                        resultater
Kostpris pr. bekræftet resultat ≈ £14.333 (se kostpris-pr.-
resultat)
```

## Forbindelse til softwareudvikling

Betaling-efter-resultater er et incitamentsjusterings-problem, før det er et dataproblem, og datasystemet er, hvor den justering enten holder eller brydes. Uafhængig, manipulations-synlig resultatverifikation er hele spillet: ordregiveren og udbyderen har modsatte incitamenter om, hvordan en ambivalent sag kodes, så systemet, der registrerer resultater, behøver en revisionsspor, en datadelingsaftale med den uafhængige verifikator (ofte et andet organ end udbyderen, nogle gange et officielt statistikorgan, der matcher mod politi- eller ydelsesregistre), og uforanderlig versionering af resultatdefinitionen — PbR-ækvivalenten af »omdefinering af målingen«-fælden i [KPI'er i den offentlige sektor](../kpier-i-den-offentlige-sektor/). Tilskrivningsberegninger afhænger af [kontrafaktisk analyse](../kontrafaktisk-analyse/)-matchet-kohorte-metoder, der behøver reproducerbar, revisibel kode, ikke et enkeltstående regneark. Og målingen selv skal være et genuint resultat, ikke en proxy-aktivitet — se [resultater versus output](../resultater-versus-output/) — fordi en PbR-kontrakt, der betaler for et output, blot ommærker business-as-usual-finansiering med ekstra transaktionskostpris. Hvor en SIBs sociale afkast modelleres prospektivt, låner den vurdering typisk direkte fra [socialt afkast på investering](../socialt-afkast-på-investering/)-metodologi.

## Faldgruber

- **At betale for en let-manipuleret proxy-resultat.** »Fremmøde ved sessioner« er en aktivitet klædt som et resultat; insister på en måling, der reflekterer den faktiske ændring søgt (recidiv, beskæftigelse, boligstabilitet).
- **Ingen troværdig kontrafaktual.** Uden en matchet sammenligningsgruppe kunne en forbedring være regression mod middelværdien eller en bredere tendens, ikke programmets effekt — se [kontrafaktisk analyse](../kontrafaktisk-analyse/) og [tilskrivning og dødvægt](../additionalitet-og-dødvægt/).
- **At underestimere transaktions- og evalueringskostpriser.** Uafhængig verifikation, datasammenkædning, og kontraktadministration for PbR/SIB-skemaer løber routinemæssigt ind i dobbeltcifrede procentdele af kontraktværdi — GO Labs evidensbase dokumenterer dette som en tilbagevendende driver af skemaafbrydelse.
- **»Cherry-picking« eller »parkering«.** Udbydere betalt pr. resultat har et direkte incitament til at prioritere klienter mest sandsynligt at lykkes alligevel og deprioritere de hårdeste sager — design betalingslag eller sagsblanding-justering for at modvirke det.

## Kilder

- Government Outcomes Lab, University of Oxford, Blavatnik School of Government.
  <https://golab.bsg.ox.ac.uk/>
- Social Finance, »Peterborough Social Impact Bond« evaluation summaries.
  <https://golab.bsg.ox.ac.uk/case-studies/peterborough-social-impact-bond/>
- Ministry of Justice, "Peterborough Social Impact Bond HMP Doncaster: Final Reconviction Results
  for the Peterborough Social Impact Bond."
