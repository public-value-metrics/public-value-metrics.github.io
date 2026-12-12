# Additionalitet og dødvægt

Additionalitet handler om, hvorvidt en indsats har skabt et resultat, som ellers ikke ville være
indtruffet. Dødvægt er det spejlvendte begreb: den del af et resultat, som ville være opstået alligevel,
også uden programmet, tilskuddet eller støtten. Næsten enhver effektpåstand fra et offentligt program
eller en velgørende organisation overdriver virkningen, indtil dødvægten er trukket fra. Derfor
behandler britisk evalueringsvejledning den som den første og vigtigste korrektion af ethvert
overskriftstal.

## Hvorfor det er vigtigt

"Vi hjalp 500 virksomheder med at vokse" lyder som en bedrift. Men hvis 300 af virksomhederne ville
være vokset alligevel – fordi den lokale økonomi var i bedring, fordi de havde andre finansieringskilder,
eller fordi de allerede var i vækst, før programmet startede – er programmets reelle merbidrag 200, ikke
500. Det britiske finansministeriums (HM Treasury) Magenta Book og den mangeårige "Additionality Guide"
fra HM Treasury og BIS (oprindeligt udviklet til regionaludviklings- og byfornyelsesprogrammer og siden
bredt brugt i britisk offentlig evaluering) gør dødvægt til den første korrektion i standardberegningen
af nettoeffekt: bruttoeffekt minus dødvægt, minus fortrængning, minus lækage, korrigeret for
multiplikatoreffekter, giver den additionelle nettoeffekt. At springe dette trin over er den mest
udbredte måde, hvorpå effektpåstande i den offentlige og sociale sektor bliver pustet op, bevidst eller
ej. Et tilskudsprogram, der kun måler deltagernes bruttoresultater uden en sammenligningsgruppe, kan ikke
skelne sin egen effekt fra det, der ville være sket under alle omstændigheder.

Dødvægt er ikke en fast procentsats. Den afhænger helt af det kontrafaktiske scenarie for den konkrete
målgruppe og indsats (se [kontrafaktisk analyse](../kontrafaktisk-analyse/)). Evalueringer af
regionaludvikling under de tidligere engelske Regional Development Agencies fandt typisk dødvægt på
20–60 % afhængigt af typen af erhvervsstøtte. Derfor angiver troværdige programevalueringer et interval
korrigeret for dødvægt frem for ét antaget tal, og derfor kræver bevillingsgivere som National Lottery
Community Fund og Big Society Capital, at modtagerne eksplicit forholder sig til dødvægt i deres
resultatrapportering i stedet for at opgøre bruttoantallet af deltagere.

## Matematikken

Standardrækkefølgen for korrektion til nettoeffekt, som den er beskrevet i britisk evalueringsvejledning
(Magenta Book; HM Treasury/BIS Additionality Guide; evalueringsvejledning for ESIF og strukturfondene):

```
Bruttoresultat
  − Dødvægt          (det, der ville være sket alligevel)
  − Fortrængning     (aktivitet/gevinst flyttet fra et andet sted, ikke skabt – se
                       fortrængning og tilskrivning)
  − Lækage           (gevinst, der tilfalder nogen uden for målgruppen/-området)
  × Multiplikator    (yderligere indirekte/afledt økonomisk aktivitet, hvor den er positiv)
  = Additionel nettoeffekt
```

Dødvægt som andel:

```
Dødvægtsandel = resultater, der ville være opstået uden indsatsen
                / samlede observerede bruttoresultater

Additionelle nettoresultater = Bruttoresultater × (1 − Dødvægtsandel)
```

## Regneeksempel

**Tilskudsprogram til erhvervsstøtte**: en regional tilskudsordning oplyser, at 500 støttede virksomheder
øgede beskæftigelsen året efter med i gennemsnit 3 job hver – en bruttopåstand om 1.500 job.

En matchet sammenligningsgruppe af lignende virksomheder uden støtte (se
[kontrafaktisk analyse](../kontrafaktisk-analyse/)) viser, at 40 % af de støttede virksomheders
beskæftigelsesvækst ville være sket alligevel, ud fra hvordan den matchede gruppe klarede sig i samme
periode.

```
Dødvægtsandel = 40 %
Additionelle nettojob = 1.500 × (1 − 0,40) = 900 job
```

Det, programmet ærligt kan rapportere, er 900 job, ikke 1.500 – en reduktion på 40 % alene på grund af
dødvægt, før fortrængning eller lækage overhovedet er medregnet.

**Beskæftigelsesprogram i en velgørende organisation**: organisationen får 200 langtidsledige i job for
£600.000 (£3.000 pr. placering, brutto). Nationale arbejdsmarkedsdata viser, at omkring 15 % af en
sammenlignelig gruppe langtidsledige uden nogen indsats finder arbejde i samme periode gennem den
naturlige omsætning på arbejdsmarkedet.

```
Dødvægtsandel = 15 %
Additionelle nettoplaceringer = 200 × (1 − 0,15) = 170
Reel omkostning pr. additionel placering = £600.000 / 170 ≈ £3.529
```

Bruttotallet for omkostning pr. placering (£3.000) undervurderer den reelle omkostning ved
organisationens merbidrag med omkring 15 %.

## Sammenhængen med softwareudvikling

Additionalitet og dødvægt har direkte betydning for alle, der bygger software til effektmåling eller
tilskudsforvaltning i den offentlige eller sociale sektor:

- Systemer til resultatrapportering bør fra starten registrere en sammenlignings- eller baselinegruppe,
  ikke kun deltagernes resultater. Det er langt sværere at eftermontere et kontrafaktisk scenarie, når
  et system er sat i drift uden, end at bygge registreringen ind fra begyndelsen (se
  [kontrafaktisk analyse](../kontrafaktisk-analyse/)).
- Dashboards, der kun viser bruttoantal af deltagere, vil systematisk overdrive effekten over for
  bevillingsgivere og tilsynsorganer. Hvor der findes skøn over dødvægt (fra evalueringslitteraturen
  eller en sammenligningsgruppe), bør softwaren vise tallet fratrukket dødvægt ved siden af bruttotallet,
  ikke i stedet for det.
- Det hænger direkte sammen med [socialt afkast af investeringer](../socialt-afkast-af-investeringer/), hvor
  SROI-forholdet først er troværdigt, når dødvægt (og fortrængning) er trukket fra de påståede
  bruttoresultater. En SROI-beregner, der udelader dette trin, giver oppustede forholdstal, som ikke
  holder til et kritisk eftersyn.

## Faldgruber

- **At rapportere bruttoresultater, som om de alle var additionelle.** Det er den mest udbredte fejl i
  effektmåling i tilskuds- og programrapportering. Spørg altid "ville det være sket alligevel?", før et
  overskriftstal offentliggøres.
- **At antage, at én dødvægtsprocent gælder overalt.** Dødvægt varierer meget mellem sektorer,
  målgrupper og lokale økonomiske forhold. Brug en sammenligningsgruppe eller sektorspecifik evidens i
  stedet for at genbruge et tal fra en evaluering af noget helt andet.
- **At forveksle dødvægt med fortrængning.** Dødvægt handler om de kontrafaktiske resultater for de
  samme deltagere; fortrængning handler om virkninger for andre mennesker eller steder – se
  [fortrængning og tilskrivning](../fortrængning-og-tilskrivning/). Blandes de to sammen, bliver
  korrektionen talt dobbelt eller for lidt.
- **Dødvægt oplyst af deltagerne selv.** At spørge modtagerne "ville det være sket uden vores hjælp?"
  giver systematisk for lave skøn over dødvægt (deltagerne tilskriver gerne programmet æren). En
  uafhængig sammenligningsgruppe er langt mere pålidelig.

## Kilder

- HM Treasury, "The Magenta Book: Central Government Guidance on Evaluation" (2020).
  <https://www.gov.uk/government/publications/the-magenta-book>
- HM Treasury / Department for Business, Innovation and Skills, "Additionality Guide: A Standard
  Approach to Assessing the Additional Impact of Interventions" (3. udgave), oprindeligt udviklet
  sammen med English Partnerships og Housing Corporation.
- Europa-Kommissionen, "Evalsed: The Resource for the Evaluation of Socio-Economic Development" –
  vejledning om dødvægt, fortrængning og lækage i evaluering af strukturfondene.
- National Lottery Community Fund, "Guidance on Outcomes and Impact Reporting." <https://www.tnlcommunityfund.org.uk/>
