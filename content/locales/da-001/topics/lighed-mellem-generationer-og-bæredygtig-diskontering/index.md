# Lighed mellem generationer og bæredygtig diskontering

At tilbagediskontere fremtidige omkostninger og gevinster til nutidsværdi er standardpraksis i offentlige
vurderinger – se den [samfundsmæssige diskonteringsrate](../samfundsmæssig-diskonteringsrate/) – men enhver positiv
diskonteringsrate, der forrentes over årtier eller århundreder, skrumper den fjerne fremtid ned mod nul i
nutidens tal. For beslutninger med konsekvenser et århundrede eller mere ude i fremtiden –
klimaforandringer, atomaffald, tab af biodiversitet, pensionssystemers holdbarhed – bliver den
matematiske kendsgerning til en etisk: almindelig diskontering kan få katastrofal skade på fremtidige
generationer til i nutidsværdi at se knap værd at undgå ud.

## Hvorfor det er vigtigt

Ramsey-ligningen, som Frank Ramsey udledte i 1928, deler diskonteringsraten op i to komponenter: ren
tidspræference (δ, hvor meget vi simpelthen foretrækker nu frem for senere, uafhængigt af velstand) og
velstandsvæksteffekten (η×g, hvor meget vi diskonterer, fordi fremtidige generationer forventes at være
rigere, så et ekstra pund betyder mindre for dem). Den britiske Green Books langsigtede
standarddiskonteringsrate er bygget på denne ligning og følger en *faldende* skala i stedet for en fast
rate – et design med rod i Martin Weitzmans arbejde med "gammadiskontering", som viser, at når den
fremtidige diskonteringsrate i sig selv er usikker, falder den sikkerhedsækvivalente rate, man bør
anvende, matematisk over tid, fordi scenarier med lav rate kommer til at dominere, jo længere ud man ser.
Stern-rapporten om klimaforandringernes økonomi (2006), ledet af Sir Nicholas Stern, førte den etiske
debat videre: Stern argumenterede for, at ren tidspræference skulle sættes tæt på nul (han brugte
δ ≈ 0,1 %, som kun afspejler den lille sandsynlighed for en katastrofe, der udsletter civilisationen,
ikke en reel præference for nutiden frem for fremtiden), hvilket gav en langt lavere effektiv
diskonteringsrate end almindelig Green Book-praksis og dermed et langt større argument i dag for
klimahandling. Kritikere (især William Nordhaus) argumenterede for, at Sterns rate tæt på nul var etisk
forsvarlig, men uforenelig med den faktisk observerede opsparings- og investeringsadfærd. Uenigheden er
ikke en teknisk fodnote – den er den største enkeltstående grund til, at to lige stringente økonomer kan
nå vidt forskellige konklusioner om, hvor meget den nuværende generation bør ofre for fremtiden, og den
er grunden til, at software, der understøtter vurdering af offentlige investeringer med lang horisont,
skal vise sine antagelser om diskontering i stedet for at begrave dem i en standardværdi i et regneark.

## Matematikken

```
Ramsey-ligningen:   r = δ + η × g

  r = samfundsmæssig diskonteringsrate
  δ = ren tidspræference (utålmodighed, uafhængig af velstand)
  η = elasticiteten for marginalnytten af forbrug (aftagende værdi af
      ekstra forbrug, efterhånden som folk bliver rigere)
  g = forventet vækstrate i forbruget pr. indbygger

Green Books faldende langsigtede skala (omtrentlig, aktuelle offentliggjorte bånd):
  År 0–30:    3,5 %
  År 31–75:   3,0 %
  År 76–125:  2,5 %
  År 126–200: 2,0 %
  År 201–300: 1,5 %
  År 301+:    1,0 %

Stern-rapportens parametre: δ ≈ 0,1 %, η = 1, g ≈ 1,3 %  → r ≈ 1,4 %
```

## Regneeksempel

**Værdien i dag af £1 undgået skade om 100 år** under tre diskonteringsregimer:

```
Green Books faste kortsigtede rate (3,5 %, holdt konstant i 100 år):
  NV = 1 / (1,035)^100 ≈ 1 / 31,19 ≈ £0,032   (3,2 pence)

Green Books faldende skala (3,5 % i år 1–30, 3,0 % i år 31–75,
2,5 % i år 76–100):
  faktor(1–30)  = 1,035^30  ≈ 2,807
  faktor(31–75) = 1,03^45   ≈ 3,782
  faktor(76–100)= 1,025^25  ≈ 1,854
  samlet faktor ≈ 2,807 × 3,782 × 1,854 ≈ 19,68
  NV = 1 / 19,68 ≈ £0,051   (5,1 pence)

Ren tidspræference tæt på nul efter Sterns model (r ≈ 1,4 % fast):
  NV = 1 / (1,014)^100 ≈ 1 / 3,997 ≈ £0,250   (25,0 pence)
```

Det samme pund i skade, der undgås et århundrede fra nu, er 3,2 pence, 5,1 pence eller 25 pence værd i
dag, alene afhængigt af hvilken diskonteringskonvention der bruges – et næsten ottedobbelt spænd, der
afgør, om et klimaprojekt med høje omkostninger nu og en gevinst om et århundrede overhovedet kommer
over grænsen for positiv nettonutidsværdi. Det er mekanismen bag emnets centrale advarsel: ved enhver
mærkbart positiv fast rate bliver en tilstrækkeligt fjern fremtidig skade aritmetisk slettet af
vurderingen, uanset hvor alvorlig den reelt er.

## Sammenhængen med softwareudvikling

- Ethvert værktøj til vurdering eller business cases med lang horisont (infrastruktur,
  klimatilpasning, pensionsmodellering) bør implementere Green Books *faldende* skala, ikke én fast
  rate – en fast rate som standard indlejrer i stilhed en langt stærkere skævhed mod fremtiden, end den
  nuværende britiske statslige vejledning foreskriver.
- Diskonteringsrate og horisont bør altid vises som synlige parametre, der kan revideres, i software
  til vurderinger, og beregningens følsomhed over for dem bør vises eksplicit (som i regneeksemplet
  ovenfor) – at begrave raten i en konfigurationsfil indbyder til netop det "skjulte etiske valg", som
  debatten mellem Stern og Nordhaus advarer imod; det hænger sammen med pointen om åbenhed i
  [naturkapitalregnskab](../naturkapitalregnskab/) og ligger generelt til grund for emnet
  [samfundsmæssig diskonteringsrate](../samfundsmæssig-diskonteringsrate/).
- Hvor et programs gevinster udtrykkeligt rækker på tværs af generationer (diger mod oversvømmelse,
  genopretning af naturkapital, langsigtet digital infrastruktur), bør en
  [samfundsøkonomisk cost-benefit-analyse](../samfundsøkonomisk-cost-benefit-analyse/) rapportere resultater under
  mindst to antagelser om diskontering (Green Books standard og et følsomhedsscenarie med lav rate) i
  stedet for ét punktestimat, så beslutningstagerne ser, hvordan valget af diskonteringsrate alene
  flytter svaret.

## Faldgruber

- **At præsentere én diskonteret nettonutidsværdi uden et følsomhedsinterval** – i lyset af hvor meget
  diskonteringsraten alene ændrer svaret for projekter med lang horisont, overdriver en
  nettonutidsværdi med én rate præcisionen væsentligt; rapportér altid et interval, der mindst spænder
  over Green Books standard og et scenarie med lav rate.
- **At anvende den kortsigtede faste rate (3,5 %) på en vurdering over flere århundreder** – Green Books
  egen vejledning foreskriver den faldende skala, netop fordi den faste rate blev vurderet som uegnet ud
  over omkring 30 år; at bruge den alligevel undervurderer de langsigtede omkostninger.
- **At behandle δ (ren tidspræference) som en rent teknisk parameter** – Sterns værdi tæt på nul og
  Green Books højere implicitte værdi kan begge kun forsvares som etiske standpunkter om, hvor meget vægt
  nutiden skylder fremtiden, ikke som empirisk "korrekte" eller "forkerte" tal; software bør gøre
  antagelsen synlig i stedet for at præsentere ét tal som objektivt rigtigt.

## Kilder

- Stern N. "The Economics of Climate Change: The Stern Review." Cambridge University Press, 2006.
- Ramsey FP. "A Mathematical Theory of Saving." The Economic Journal, 1928.
- Weitzman ML. "Gamma Discounting." American Economic Review, 2001.
- HM Treasury. "The Green Book: Central Government Guidance on Appraisal and Evaluation" (Annex 6,
  discount rate schedule).
- Nordhaus WD. "A Review of the Stern Review on the Economics of Climate Change." Journal of
  Economic Literature, 2007.
