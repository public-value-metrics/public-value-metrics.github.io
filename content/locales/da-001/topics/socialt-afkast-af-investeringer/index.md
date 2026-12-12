# Socialt afkast af investeringer (SROI)

Socialt afkast af investeringer er en ramme for at måle, værdisætte og redegøre for et bredt begreb om
værdi – socialt, miljømæssigt og økonomisk – og udtrykke det som et forholdstal over for de investerede
ressourcer, fx "£1,44 i social værdi for hvert investeret £1". Den blev designet til at udvide
regnskabslogikken til resultater, som markeder ikke prissætter, uden at miste regnskabets disciplin: hvert
tal i en SROI skal kunne spores tilbage til et resultat defineret af interessenterne, et evidensgrundlag og
en eksplicit justering for, hvad der ville være sket alligevel.

## Hvorfor det er vigtigt

SROI vedligeholdes af Social Value UK og Social Value International, efterfølgerne til SROI Network, hvis "A
Guide to Social Return on Investment" (2012) stadig er referencemetoden. Rammen hviler på syv principper –
inddrag interessenterne, forstå hvad der ændrer sig, værdisæt det, der betyder noget, medtag kun det
væsentlige, overdriv ikke, vær gennemsigtig, og verificér resultatet – og det er princip fem, "overdriv
ikke", som de fleste SROI-rapporter i praksis fejler på. Et forholdstal, der er fremkommet ved at springe
justeringerne for dødvægt og tilskrivning over, er ikke en SROI; det er et markedsføringstal i SROI'ens tøj.
Softwareudviklere, der bygger rapporteringsværktøjer til velgørende organisationer, socialøkonomiske
virksomheder eller bestillere, skal kende forskellen, fordi værktøjet enten vil håndhæve disciplinen eller
gøre det let at springe den over.

## Matematikken

SROI bygger på en [forandringsteori](../forandringsteori/) til at identificere, hvilke resultater der er
omfattet, og udtrykker dem med den samme ansvarskæde som en [logikmodel](../logikmodel/):

```
SROI-forholdstal = Nutidsværdi af resultater / Værdi af input

Proces:
 1. Fastlæg omfanget, og identificér de interessenter, hvis resultater skal måles
 2. Kortlæg resultaterne (en forandringsteori, underbygget sammen med interessenterne, ikke antaget)
 3. Dokumentér resultaterne, og giv dem en værdi med økonomiske stedfortrædere (proxies)
 4. Fastlæg effekten: bruttoværdi − dødvægt − tilskrivning − fortrængning, anvend derefter aftagning
 5. Beregn SROI: nettonutidsværdi af effekten ÷ værdien af input
 6. Rapportér, brug og forankr – forholdstallet er et kommunikationsredskab, ikke endemålet
```

Dødvægt, tilskrivning og fortrængning behandles i [additionalitet og dødvægt](../additionalitet-og-dødvægt/)
og [fortrængning og tilskrivning](../fortrængning-og-tilskrivning/); alle tre findes for at isolere den
reelle [kontrafaktiske](../kontrafaktisk-analyse/) effekt fra bruttoresultatet.

## Regneeksempel

**Kommunalt beskæftigelsesprogram**: årlig inputomkostning £250.000. Tres deltagere kommer i varig
beskæftigelse; en økonomisk stedfortræder for det resultat (løft i trivsel, mindre afhængighed af ydelser og
skatteindtægter tilsammen) er £8.500 pr. person det første år – se
[databaser over enhedsomkostninger](../databaser-over-enhedsomkostninger/) for, hvor sådanne stedfortrædere kommer fra.

- Resultatets bruttoværdi: 60 × £8.500 = £510.000
- Minus dødvægt (40 % ville sandsynligvis have fundet arbejde uden programmet): £510.000 × 0,60 = £306.000
- Minus tilskrivning (30 % af den resterende ændring skyldes andre myndigheders støtte): £306.000 × 0,70 = £214.200
- Resultat i år 2 med 30 % aftagning: £214.200 × 0,70 = £149.940, tilbagediskonteret med 3,5 %/år (se
  [samfundsmæssig diskonteringsrate](../samfundsmæssig-diskonteringsrate/)): £149.940 ÷ 1,035 = £144.870
- Samlet nutidsværdi af effekten: £214.200 + £144.870 = £359.070
- **SROI-forholdstal: £359.070 ÷ £250.000 = 1,44**, rapporteret som "£1,44 i social værdi for hvert investeret £1"

**Velgørende organisation**: en besøgsvennetjeneste til £60.000 mindsker ensomheden for 80 ældre, værdisat
med en stedfortræder på £1.100/person/år. Bruttoværdi £88.000; efter 35 % dødvægt og 15 % tilskrivning er
nettoeffekten £88.000 × 0,65 × 0,85 = £48.620, et SROI-forholdstal på 0,81 – under break-even, hvilket er et
legitimt og nyttigt fund, ikke en fiasko, der skal ties ihjel.

## Sammenhængen med softwareudvikling

En SROI-beregner, der lader brugeren indtaste antal resultater og stedfortræderværdier, men ikke har noget
obligatorisk felt for dødvægt, tilskrivning eller en tilknyttet forandringsteori, vil som standard give
oppustede forholdstal, fordi det at udelade justeringer er den letteste vej. Byg disciplinen ind i skemaet:
hver resultatrække bør henvise til en interessentgruppe, en dokumenteret mængde, en økonomisk stedfortræder
med kilde og ikke-valgfrie felter for dødvægt/tilskrivning. Se [resultater versus output](../resultater-versus-output/)
for den skelnen, som SROI's kortlægning af resultater bygger på, og [logikmodel](../logikmodel/) for den
kæde, værktøjet bør spejle i sin datamodel.

## Faldgruber

- **At springe dødvægt og tilskrivning over.** Overskriftens forholdstal uden disse justeringer er et
  bruttotal, ikke et tal for nettoeffekt, og Social Value UK's principper kræver udtrykkeligt begge.
- **At sammenligne forholdstal på tværs af organisationer.** Et SROI-forholdstal afhænger af valg af omfang og
  stedfortrædere, der træffes fra sag til sag; at behandle et forholdstal på 4:1 fra én rapport som "bedre"
  end 2:1 fra en anden overser, at antagelserne ikke er standardiserede som et regnskabsmæssigt nøgletal.
- **Dobbelttælling af overlappende stedfortrædere.** At stable en stedfortræder for "mindre ensomhed" oven på
  en for "bedre mental trivsel" for de samme modtagere kan værdisætte én underliggende ændring to gange.
- **At springe inddragelsen af interessenter over.** Princip ét kræver, at resultaterne defineres sammen med
  de mennesker, der oplever dem, og ikke antages af den analytiker, der bygger modellen.

## Kilder

- Social Value UK / Social Value International. <https://socialvalueuk.org/>
- The SROI Network, "A Guide to Social Return on Investment" (2012).
- Social Value International, "The Principles of Social Value." <https://www.socialvalueint.org/principles>
