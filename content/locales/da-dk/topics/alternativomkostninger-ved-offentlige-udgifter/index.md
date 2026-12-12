# Alternativomkostninger ved offentlige udgifter

Alternativomkostningen er værdien af det bedste alternativ, der opgives, når en offentlig myndighed
binder penge, medarbejdertid eller politisk kapital til én mulighed i stedet for en anden. I et ministerium
med et fast budget er hvert pund, der bruges på ét program, et pund, der ikke kan bruges på det næstbedste
program – den reelle omkostning ved en beslutning er ikke det, den koster, men det, den fortrænger.

## Hvorfor det er vigtigt

Offentlige budgetter har en fast ramme inden for en budgetperiode, så – i modsætning til en voksende
privat virksomhed – kan et ministerium ikke bare "finde flere penge" til en god idé; at finansiere den
betyder, at noget andet mister sin finansiering. HM Treasurys Green Book behandler det som grundlæggende:
enhver vurdering skal sammenligne en indsats med en baseline med "minimumsindsats" *og* med realistiske
alternative anvendelser af den samme ressource, netop fordi det reelle spørgsmål, som et budgetteam i
finansministeriet stiller, aldrig er "er det godt?", men "er det bedre end det, pengene ellers kunne
købe?". Green Books centrale vurderingsprincip – at offentlige ressourcer skal gå til den indsats, der
har den højeste samfundsmæssige nettoværdi pr. pund – er alternativomkostningen formuleret som politik.

Det er let at sige og svært at anvende, fordi det "næstbedste alternativ" sjældent er synligt i en enkelt
business case. Et tilskudsprogram til ungebeskæftigelse på £2 mio. sammenlignes i business casen med ikke
at gøre noget – men den ærlige sammenligning er den næstbedste indsats for ungebeskæftigelse eller
faktisk den næstbedste anvendelse af £2 mio. hvor som helst i porteføljen, også uden for
beskæftigelsesområdet. Magenta Book (HM Treasury, 2020) advarer udtrykkeligt om, at evalueringer, der
sammenligner "med indsats" og "uden indsats", undervurderer den barre, en indsats skal over, fordi "uden
denne indsats" ikke er det samme som "med slet ingenting" – frigjorte penge finansierer noget andet.

## Matematikken

```
Alternativomkostningen ved at vælge A = værdien af det bedste opgivne alternativ B

Offentlig nettoværdi af A = værdi(A) − værdi(B), ikke værdi(A) − 0
```

Der findes ingen universel formel, fordi det opgivne alternativ afhænger af konteksten, men disciplinen
kan generaliseres: identificér den realistiske næstbedste anvendelse af den samme budgetlinje (ikke et
idealiseret "gør ingenting"), værdisæt den på samme grundlag (i penge, hvor det er muligt, efter
[samfundsøkonomisk cost-benefit-analyse](../samfundsøkonomisk-cost-benefit-analyse/)), og træk fra.

## Regneeksempel

**Ministeriel budgetlinje**: en pulje til digital omstilling på £5 mio. kan finansiere præcis ét af to
forslag i dette finansår.

- *Mulighed A*: en ny sagsbehandlingsplatform med en værdisat gevinst på £7,2 mio. over 5 år
  (effektiviseringsgevinster plus hurtigere sagsafgørelse).
- *Mulighed B*: en tjeneste til identitetsverifikation, der deles af tre ministerier, med en værdisat
  gevinst på £6,4 mio. over 5 år.

En naiv business case for A sammenligner £7,2 mio. i gevinst med £5 mio. i omkostning og rapporterer et
forhold mellem gevinst og omkostning på 1,44:1 – tilsyneladende stærkt. Men fordi A og B konkurrerer om de
samme £5 mio., er alternativomkostningen ved at vælge A den opgivne gevinst fra B på £6,4 mio. Det
*nettomæssige* argument for A frem for det realistiske alternativ er kun £7,2 mio. − £6,4 mio. = £0,8 mio.,
ikke de fulde £7,2 mio. i overskriften. Hvis en tredje mulighed, C, gav £7,5 mio. i gevinst for de samme
£5 mio., ville det at finansiere A frem for C ødelægge £0,3 mio. i offentlig værdi, selv om A's egen
business case ser fuldt begrundet ud isoleret set.

**Medarbejdertid i en kommune**: kommunens datateam på tre personer kan bygge enten et dashboard over
ventelisten til boliger (anslået at spare 400 medarbejdertimer om året, værdisat til £28/time = £11.200/år)
eller et værktøj til visitering af mulig socialsvindel (anslået at forhindre £85.000/år i forkerte
udbetalinger). At bygge dashboardet har en alternativomkostning på £85.000/år i opgivet gevinst, ikke kun
lønomkostningen til datateamet – den reelle omkostning ved den "gratis" interne udvikling er den langt
større gevinst, teamet kunne have skabt et andet sted.

## Sammenhængen med softwareudvikling

Udviklingskapacitet i en offentlig myndighed er i sig selv et begrænset budget – sprintkapacitet, ikke
pund – og den samme disciplin gælder direkte:

- Navngiv altid sammenligningsgrundlaget: en funktions business case bør angive, hvad de samme teamuger
  ellers kunne levere, ikke kun dens eget afkast.
- Behandl "vi har ledig udviklingskapacitet" som starten på en analyse af alternativomkostninger, ikke
  slutningen – ledig kapacitet har stadig en bedste alternativ anvendelse, også selv om den anvendelse er
  afvikling af teknisk gæld (se [teknisk gæld som udhuling af offentlig værdi](../teknisk-gæld-som-udhuling-af-offentlig-værdi/)).
- Forbind det direkte med [valuta for pengene](../valuta-for-pengene/): testen for "sparsommelighed" i
  valuta for pengene er meningsløs uden et ærligt sammenligningsgrundlag for alternativomkostningen, og
  med [omkostningen ved forsinkelse i offentlige programmer](../omkostningen-ved-forsinkelse-i-offentlige-programmer/), som
  prissætter tidsdimensionen af den samme logik om opgivne alternativer.

## Faldgruber

- **At sammenligne med "gør ingenting" i stedet for det næstbedste alternativ.** Green Book kræver en
  baseline med "minimumsindsats", netop fordi den reelle alternativomkostning sjældent er nul; en
  business case, der kun kommer over barren for "gør ingenting", har ikke vist, at den slår det
  realistiske alternativ.
- **At overse konkurrencen om den samme pulje på tværs af ministerier.** Budgetlinjer, der ser
  øremærkede ud inden for ét direktorat, konkurrerer ofte på et højere niveau (en budgetforhandling, et
  anlægsprogram), hvor den reelle alternativomkostning realiseres.
- **At antage, at frigjort medarbejdertid ikke har nogen yderligere værdi.** "Sparet" tid skaber kun
  værdi, hvis den bruges på noget værdifuldt; hvis den alternative anvendelse ikke findes, er
  besparelsen kun på papiret.

## Kilder

- HM Treasury, "The Green Book: Central Government Guidance on Appraisal and Evaluation" (2022).
  <https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government>
- HM Treasury, "The Magenta Book: Central Government Guidance on Evaluation" (2020).
  <https://www.gov.uk/government/publications/the-magenta-book>
- Claxton K, et al. "Methods for the estimation of the NICE cost-effectiveness threshold." Health
  Technology Assessment, 2015;19(14) – den kanoniske empiriske påvisning af alternativomkostningen som en
  bindende begrænsning i et fast offentligt budget. <https://www.journalslibrary.nihr.ac.uk/hta/hta19140/>
