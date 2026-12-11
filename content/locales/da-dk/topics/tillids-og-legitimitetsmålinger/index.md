# Tillids- og legitimitetsmålinger

Legitimitet og støtte er et af de tre ben i Mark Moores »strategiske trekant« i *Creating Public Value* (1995) — sammen med offentlig værdi selv og operationel kapacitet — og det er benet, oftest tilbage umålt, fordi i modsætning til et budget eller en outputtælling, legitimitet har intet obvious enkelt tal knyttet til det. Tillids- og legitimitetsmålinger er familien af proxy-målinger regeringer bruger til at udfylde det gab: institutionelle tillidsundersøgelser, tilsynsorgan-tillidsvurderinger, klage- og appel-data, og politiske/lovgivnings-støtte-indikatorer.

## Hvorfor det betyder noget

Moores argument er, at en offentlig leder, der leverer rigtig værdi, men mister politisk og offentlig legitimitet, i sidste ende vil miste det autoriserende miljø nødvendigt for at fortsætte med at levere den — finansiering bliver skåret, mandater bliver smallere, og tjenesten sulter uanset, hvor gode dens resultater er. Legitimitet er derfor ikke en PR-eftertanke boltet på en leveringsscorecard; det er et bærende input til, om missionen kan fortsætte overhovedet, hvilket er hvorfor det sidder som et ligestillet perspektiv i en [offentlig værdi scorecard](../offentlig-værdi-scorecard/) snarere end en fodnote. OECD's »Trust in Government«-undersøgelsesprogram er det ledende tværnationale forsøg på at kvantificere dette: det sporer andelen af borgere over OECD-medlemsstater, der siger de har tillid til deres nationale regering, og dets langsigtede data viser, tillid er højt sensitiv til chok — både 2008-finanskrisen og COVID-19-pandemien producerede skarpe national-niveau-svingninger, ofte fulgt af kun partiel genoprettelse, med OECD's analyse konsekvent findende, at opfattet *kompetence* (leverer regering, hvad den siger, den vil) og opfattet *fairness/integritet* (ses regering handle uden korruption eller favorisering) er de to stærkeste drivere af tillidstallet, distinkt fra tilfredshed med nogen enkelt transaktion. Regeringer forsøger i stigende grad også at operationalisere legitimitet på et mere granulært niveau — Storbritanniens uafhængige regulatorer og inspektorater (National Audit Office, Parliamentary and Health Service Ombudsman, sektorregulatorer som Ofsted og Care Quality Commission) fungerer som institutionaliserede legitimitetskontroller, der omdanner »stoler offentligheden stadig på denne tjeneste« til revisible vurderinger.

## Beregningen

Tillid og legitimitet er et rammeformet emne, hvis brugbare kvantitative proxyer er:

```
Institutioneltillidsindeks (OECD-stil)
  = % af undersøgelsesrespondenter, der svarer "ja" på et
    tillid-til-regering-spørgsmål, sporet over tid, opdelt
    efter demografisk gruppe

Legitimitetsproxy-sæt (intet enkelt tal substituerer for
konstruktet):
  - Oprettholdte klager pr. 1.000 tjenestebrugere
    (ombudsmand eller intern klagedata)
  - Juridisk revision/appel-succesrate mod organets
    beslutninger
  - Uafhængig regulator-/inspektorat-vurdering (f.eks.
    "fremragende" til "utilstrækkelig"-bånd)
  - Lovgivnings-/tilsynsudvalgs-tillidsafstemninger eller
    kritiskrapport-frekvens
  - Informationsfrihed-anmodningsvolumen og offentliggørelses-
    /afvisningsrate, som en proxy for opfattet transparens

Legitimitet bekræftes, beregnes ikke: en forsvarlig
legitimitetsvurdering trianguler flere af ovenstående snarere
end at stole på nogen enkelt proxy.
```

## Gennemregnet eksempel

**National skattemyndighed**: legitimitetstriangulering for en årlig offentlig værdi-rapport.

```
OECD-stil tillidsproxy (departement-specifik tillidsunder-
søgelse):
  58% af respondenter siger, de har tillid til myndigheden
  til at "behandle mig fair" (ned fra 64% to år forinden)

Klagedata:
  Oprettholdte klager: 4,2 pr. 1.000 skatteyder-interaktioner
  (op fra 3,1 pr. 1.000)

Ombudsmand-henvisninger:
  Henvisninger til den uafhængige Adjudicator's Office: 1.850
  i året, hvoraf 61% oprettholdt fuldt eller delvist mod
  myndigheden (op fra 48% det foregående år)

Læst over alle tre: tillid falder, oprettholdte klager
stiger, og uafhængige ombudsmand-fund sider i stigende grad
mod myndigheden — tre uafhængige signaler konvergerende på
samme retning, hvilket er, hvad der gør dette til et
troværdigt legitimitetsfund snarere end noise i en enkelt
serie.
```

Et enkelt af disse tal, der bevæger sig, ville være svag evidens; tre uafhængige målinger, der bevæger sig sammen over samme periode, er mønstret, der gør en legitimitetspåstand forsvarlig.

## Forbindelse til softwareudvikling

Legitimitetsmålinger produceres sjældent af et enkelt teams dashboard, hvilket selv er designlektionen: byg rapporteringspipelines, der kan indtage og forene data fra uafhængige eksterne kilder (ombudsmand-sagsbehandlingssystemer, regulator-vurderingsfeeds, undersøgelsesleverandører) snarere end at arkitekte legitimitetsrapportering som en intern-kun-måling, fordi internt-sourcede legitimitetspåstande (»vi vurderer os selv som troværdige«) bærer lille evidensmæssig vægt — samme uafhængighedsproblem bemærket for legitimitetsperspektivet i en [offentlig værdi scorecard](../offentlig-værdi-scorecard/). Klage- og appel-datapipelines fortjener samme datakvalitetsstringens som enhver resultatpipeline, der fødrer [betaling-efter-resultater](../betaling-efter-resultater-og-sociale-virkningsobligationer/)-kontrakter, da et underrapporteret eller dårligt kategoriseret klagedatasæt stille underestimerer et legitimitetsproblem, før det bliver synligt i en tillidsundersøgelse et år senere. Se [borgertilfredshedsmålinger](../borgertilfredshedsmålinger/) for transaktion-niveau-modparten til denne institution-niveau-måling, og [offentlig værdi](../offentlig-værdi/) for Moores fulde strategiske-trekant-ramme, dette ben tilhører.

## Faldgruber

- **At behandle tilfredshed som en proxy for legitimitet.** En borger kan være tilfreds med en enkelt transaktions interface, mens han mistror institutionen samlet (eller vice versa) — se [borgertilfredshedsmålinger](../borgertilfredshedsmålinger/) for, hvorfor de to skal rapporteres separat.
- **At stole på en enkelt selvrapporteret måling.** En internt-kørt tillidsundersøgelse uden uafhængig bekræftelse (ombudsmand-data, regulator-vurderinger) er let at afvise som selv-bedømmelse; triangulér.
- **At ignorere demografisk opdeling.** Samlede nationale tillidstal kan maskere skarpt divergerende legitimitet blandt specifikke grupper (efter alder, etnicitet, indkomst, eller region) — OECD's egne Trust in Government-udgivelser opdeler netop af denne grund.
- **At læse en enkelt chok-drevet dukkert som en permanent tendens.** Tillidstal bevæger sig skarpt omkring kriser (finanskrak, pandemier, højprofil-skandaler) og genopretter delvist; et enkelt post-chok-datapunkt bør ikke ekstrapoleres til et langsigtet fald uden mere data.

## Kilder

- Mark H. Moore, *Creating Public Value: Strategic Management in Government*, Harvard University
  Press, 1995.
- OECD, »Trust in Government.« <https://www.oecd.org/en/topics/trust-in-government.html>
- Parliamentary and Health Service Ombudsman, annual casework statistics.
  <https://www.ombudsman.org.uk/>
