# Naturkapitalregnskab

Naturkapitalregnskab sætter miljøet på lige fod med ethvert andet nationalt eller organisatorisk aktiv:
det måler beholdningen af naturressourcer (skove, jord, vandløb, vådområder, atmosfæren) og strømmen af
ydelser, de frembringer (kulstofbinding, beskyttelse mod oversvømmelse, rekreation, fødevarer), i både
fysiske og monetære termer, så nedslidning af miljøet viser sig i beslutningerne på samme måde, som det
ville, hvis man tærede på finansiel kapital. Storbritannien er en af de regeringer, der er nået længst
med at gøre det systematisk, drevet af 25 Year Environment Plan (2018) og gennemført gennem ONS' UK Natural
Capital accounts og HM Treasurys supplerende vejledning til Green Book.

## Hvorfor det er vigtigt

Konventionelt regnskab – både i virksomheder og i staten – behandler en skov som værdiløs, indtil den
fældes og sælges som tømmer, hvorefter den bliver til BNP. Naturkapitalregnskab findes for at lukke det
hul: Storbritanniens 25 Year Environment Plan forpligtede regeringen til at indarbejde tænkningen om
naturkapital i hele politikken og formulerede udtrykkeligt ambitionen om at være "den første generation,
der efterlader miljøet i bedre stand, end vi fandt det". ONS har siden offentliggjort årlige UK Natural
Capital accounts (<https://www.ons.gov.uk/economy/environmentalaccounts/bulletins/uknaturalcapitalaccounts/latest>),
der skønner over den monetære værdi af økosystemtjenester – fra rekreation i skove over grønne byrums
sundhedsgevinster til kulstoflagring i tørvemoser – ved hjælp af den samme nationalregnskabsramme, som
bruges til produceret kapital, så naturkapital med tiden kan stå i samme balance som veje, bygninger og
udstyr. HM Treasurys vejledning Enabling a Natural Capital Approach (ENCA), der supplerer Green Book
(<https://www.gov.uk/government/publications/enabling-a-natural-capital-approach-enca-guidance>), beskriver,
hvordan bedømmere skal værdisætte miljømæssige omkostninger og gevinster i business cases, så et vejprojekt,
der ødelægger gammel skov, og et projekt mod oversvømmelse, der genopretter vådområder, kan sammenlignes på
konsistente monetære vilkår i stedet for, at det ene har et tal og det andet et afsnit med forbehold.

## Matematikken

```
Værdi af et økosystemaktiv = NNV af strømmen af ydelser, aktivet leverer

Aktivets værdi = Σ (t = 1 til T) [årlig værdi af ydelsesstrømmen_t / (1 + r)^t]

hvor:
  værdi af ydelsesstrømmen_t = mængden af ydelsen i år t × enhedsværdi
                               (fx rekreative besøg × værdi pr. besøg;
                                ton bundet kulstof × kulstofpris)
  r = diskonteringsrate (Green Books samfundsmæssige diskonteringsrate – se
      [samfundsmæssig diskonteringsrate](../samfundsmæssig-diskonteringsrate/))
  T = den tidshorisont, hvor aktivet forventes at levere ydelsen
```

Det er præcis den samme struktur for nettonutidsværdi, som bruges til at værdisætte produceret kapital
eller vurdere enhver offentlig investering efter [vurdering efter Green Book](../vurdering-efter-green-book/) –
naturkapitalregnskabets bidrag er at levere troværdige fysiske mængder og enhedsværdier for ydelser, der
tidligere var prissat til nul.

## Regneeksempel

**Bynær skov, rekreativ værdi**: en skov på 50 hektar får anslået 80.000 rekreative besøg om året, hver
værdisat (via rejseomkostningsmetoden eller udtrykte præferencer – se
[værdisætning ud fra afslørede præferencer](../værdisætning-ud-fra-afslørede-præferencer/) og
[værdisætning ud fra udtrykte præferencer](../værdisætning-ud-fra-udtrykte-præferencer/)) til £3 pr. besøg. Skoven
forventes at blive ved med at levere ydelsen i 50 år, vurderet med en diskonteringsrate på 3,5 %.

```
Årlig rekreativ værdi = 80.000 × £3 = £240.000/år

NNV over 50 år ved 3,5 % ≈ £240.000 × annuitetsfaktor(3,5 %, 50 år)
annuitetsfaktor(3,5 %, 50) ≈ 21,4

Aktivets værdi ≈ £240.000 × 21,4 ≈ £5.136.000
```

**Med kulstoflagring**: den samme skov binder anslået 400 ton CO2 om året, værdisat til statens kulstofpris
uden for kvotesystemet på omkring £75/ton (illustrativt – brug de aktuelle kulstofværdier offentliggjort af
BEIS/DESNZ til en reel vurdering).

```
Årlig kulstofværdi = 400 × £75 = £30.000/år
NNV over 50 år ved 3,5 % ≈ £30.000 × 21,4 ≈ £642.000

Skovens samlede aktivværdi (rekreation + kulstof) ≈ £5.136.000 + £642.000
                                                  ≈ £5.778.000
```

Det er før dæmpning af oversvømmelser, biodiversitet og luftkvalitet, som ENCA-vejledningen også beder
bedømmerne overveje – totalen er bevidst et gulv, ikke et loft.

## Sammenhængen med softwareudvikling

- Systemer til miljø- og aktivforvaltning i kommuner og styrelser (parker, veje, vandområder) kan knytte et
  naturkapitalregister til deres fysiske aktivregister ved hjælp af det samme mønster med ydelsesstrøm
  gange enhedsværdi som i enhver anden [database over enhedsomkostninger](../databaser-over-enhedsomkostninger/), som
  organisationen vedligeholder.
- Fordi naturkapitalens nettonutidsværdi er følsom over for diskonteringsraten (se annuitetsfaktoren i
  regneeksemplet), bør ethvert værktøj, der beregner den, vise raten og horisonten som synlige input i
  stedet for at begrave dem – samme princip om åbenhed, som behandles under
  [lighed mellem generationer og bæredygtig diskontering](../lighed-mellem-generationer-og-bæredygtig-diskontering/).
- Naturkapitalregnskaber er i stigende grad et påkrævet input til miljøafsnittene i en business case efter
  [vurdering efter Green Book](../vurdering-efter-green-book/); et leveranceteam, der bygger værktøjer til
  business cases, bør behandle ONS-regnskaberne og ENCA's enhedsværdier som referencedata, der skal
  integreres, ikke noget, bedømmerne skal beregne på ny fra bunden hver gang.

## Faldgruber

- **At tælle overlappende økosystemtjenester dobbelt** – rekreativ værdi og biodiversitetsværdi for det
  samme område kan bygge på de samme underliggende data om betalingsvilje; ENCA-vejledningen advarer
  udtrykkeligt mod at lægge værdisætninger sammen, der stammer fra overlappende spørgeskemaer.
- **At behandle et naturkapitalaktivs værdi som statisk** – ydelsesstrømmene ændrer sig med klima,
  forvaltning og pres på arealanvendelsen; en skovs værdi for kulstof og dæmpning af oversvømmelser i
  dette årti er ikke en permanent egenskab ved stedet.
- **At bruge nationale gennemsnitlige enhedsværdier til en meget lokal beslutning** – en hektar
  tilgængelig byskov og en hektar afsidesliggende højland har meget forskellig rekreativ værdi;
  ENCA-vejledningen anbefaler lokale eller stedspecifikke værdier, hvor de findes, i stedet for at falde
  tilbage på nationale gennemsnit.

## Kilder

- ONS. "UK natural capital accounts."
  <https://www.ons.gov.uk/economy/environmentalaccounts/bulletins/uknaturalcapitalaccounts/latest>
- HM Government. "A Green Future: Our 25 Year Plan to Improve the Environment." (2018)
- HM Treasury / Defra. "Enabling a Natural Capital Approach (ENCA): guidance."
  <https://www.gov.uk/government/publications/enabling-a-natural-capital-approach-enca-guidance>
