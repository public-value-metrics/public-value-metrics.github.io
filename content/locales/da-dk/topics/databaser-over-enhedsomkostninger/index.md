# Databaser over enhedsomkostninger

En database over enhedsomkostninger er et bibliotek af forhåndsundersøgte, evidensbaserede økonomiske
stedfortrædere (proxies) for sociale resultater – værdien af at gå fra ledighed til beskæftigelse, af
mindre ensomhed, af et stabilt lejemål – som lader en praktiker værdisætte et resultat i penge uden at
bestille skræddersyet værdisætningsforskning hver gang. De findes, så en lille velgørende organisation, der
skriver en ansøgning om midler, kan anvende den samme stringens som et velpolstret konsulenthus ved at
genbruge en stedfortræder, som andre allerede har udledt og offentliggjort.

## Hvorfor det er vigtigt

HACT's UK Social Value Bank, udviklet sammen med økonomen Daniel Fujiwara med metoder til
trivselsværdisætning, og Global Value Exchange, en åben, crowdsourcet database over økonomiske
stedfortrædere, er de to mest udbredte i den britiske frivillige og offentlige sektor. Begge findes, fordi
det underliggende værdisætningsarbejde – [trivselsværdisætning](../trivselsværdisætning/) og
[værdisætning ud fra udtrykte præferencer](../værdisætning-ud-fra-udtrykte-præferencer/) – er dyrt, metodisk krævende og
langsomt at gennemføre fra bunden for hvert projekt. Et fælles, offentliggjort bibliotek af stedfortrædere
gør det, der ville være en forskningsøvelse på flere måneder, til et opslag, og det er netop derfor, de har
betydning både for beregninger af [socialt afkast af investeringer](../socialt-afkast-af-investeringer/) og for
evaluering af tilbud efter [loven om social værdi](../loven-om-social-værdi/): uden dem ville stringent
værdisætning kun være økonomisk overkommelig for organisationer, der er store nok til at bestille deres
egne undersøgelser.

## Matematikken

En database over enhedsomkostninger beregner ikke selv noget; den leverer ét input til en beregning, der
foretages andetsteds:

```
Værdi af økonomisk stedfortræder = markedspris, ELLER skyggepris, ELLER trivselsværdisætning,
                                   ELLER værdi fra udtrykte præferencer
                                   for en defineret enhed af ændring i resultatet
                                   (fx "pr. person, der går fra ledighed til beskæftigelse, pr. år")

Anvendt værdi = antal opnåede resultater × stedfortræderværdi pr. enhed
```

Se [skyggepriser](../skyggepriser/) for, hvordan en stedfortræder konstrueres, når der ikke findes nogen
markedspris, og [socialt afkast af investeringer](../socialt-afkast-af-investeringer/) for, hvordan den anvendte
værdi derefter indgår i et forholdstal efter justering for dødvægt og tilskrivning.

## Regneeksempel

**Velgørende organisation (SROI for en besøgsvennetjeneste)**: en post i en database over
enhedsomkostninger for "mindre ensomhed" giver en illustrativ stedfortræder på £1.100 pr. person pr. år.
Anvendt på 80 modtagere: 80 × £1.100 = £88.000 i bruttoværdi. Hvis den samme database også har en
stedfortræder for "bedre mental trivsel", der bygger på et overlappende spørgsmål i en trivselsundersøgelse,
ville det at stable begge stedfortrædere for de samme 80 mennesker tælle en del af den samme underliggende
ændring dobbelt – databasen leverer tallet, men at undgå overlappet er analytikerens ansvar.

**Kommune (SROI for en jobklub)**: en post i en database over enhedsomkostninger for "at gå fra ledighed til
varig beskæftigelse" anvendes på 45 deltagere med en illustrativ stedfortræder på £8.500 pr. person pr. år:
45 × £8.500 = £382.500 i bruttoværdi, før justeringerne for dødvægt og tilskrivning, der er vist i
[socialt afkast af investeringer](../socialt-afkast-af-investeringer/).

## Sammenhængen med softwareudvikling

Teams, der bygger rapporteringsværktøjer til velgørende organisationer eller bestillere, har gavn af et
internt "resultatkatalog" – en tabel, der knytter hvert resultat, som et produkt eller en tjeneste
rimeligt kan påstå, til en navngiven stedfortræder, dens kildedatabase, dens udgivelsesdato og en
versionsidentifikator – så forskellige teams i en organisation ikke hver især vælger lidt forskellige
værdier for det samme resultat. At pakke Global Value Exchanges åbne data ind bag en opslagstjeneste, hvor
kilde og dato altid vises sammen med tallet, holder stedfortræderen reviderbar i stedet for et magisk tal
begravet i et regneark. Se [socialt afkast af investeringer](../socialt-afkast-af-investeringer/) og
[loven om social værdi](../loven-om-social-værdi/) for de to vigtigste steder, hvor disse stedfortrædere bruges.

## Faldgruber

- **At behandle stedfortrædere som præcise.** De fleste offentliggjorte stedfortrædere er modellerede
  gennemsnit fra undersøgelser med trivselsværdisætning med brede konfidensintervaller; at citere én på
  pundet overdriver den præcision, som den underliggende forskning kan bære.
- **Dobbelttælling af overlappende stedfortrædere.** At kombinere stedfortrædere (fx "mindre ensomhed" og
  "bedre mental trivsel"), der er udledt af overlappende begreber i undersøgelser, værdisætter den samme
  underliggende ændring to gange.
- **At bruge en stedfortræder uden for sin kontekst uden justering.** En stedfortræder kalibreret på én
  national befolkning og ét år, anvendt andetsteds uden justering for inflation eller kontekst, angiver i
  stilhed en forkert værdi.
- **Ikke at tjekke oprindelsen.** Global Value Exchange er åben og crowdsourcet, så kvaliteten af posterne
  varierer med bidragyderen; tjek den underliggende kilde, før et tal citeres i en ansøgning om midler eller
  et tilbud.

## Kilder

- HACT, "UK Social Value Bank." <https://hact.org.uk/tools-and-services/uk-social-value-bank/>
- Global Value Exchange. <https://www.globalvaluexchange.org/>
- Fujiwara D., "The Social Impact of Housing Providers" (HACT, 2013) – det metodiske grundlag for
  UK Social Value Bank.
- Social Value UK, "A Guide to Social Return on Investment," afsnittet om økonomiske stedfortrædere.
