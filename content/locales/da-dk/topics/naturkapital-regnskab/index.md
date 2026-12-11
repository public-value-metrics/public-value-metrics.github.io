# Naturkapital-regnskab

Naturkapital-regnskab sætter miljøet på samme fodslag som ethvert andet nationalt eller organisatorisk aktiv: det måler lageret af naturressourcer (skove, jorder, floder, vådområder, atmosfæren) og flowet af tjenester, de producerer (kulstofbinding, oversvømmelsesbeskyttelse, rekreation, mad), i både fysiske og monetære termer, sådan at miljømæssig udtømning viser sig i beslutningstagning på den måde, nedkørsel af finansiel kapital ville. Storbritannien er en af de længst-fremskredne regeringer i at gøre dette systematisk, drevet af 25 Year Environment Plan (2018) og implementeret gennem ONS's UK Natural Capital-regnskaber og HM Treasurys Green Book-supplerende-vejledning.

## Hvorfor det betyder noget

Konventionelt regnskab — selskabsmæssigt og statsligt ligeligt — behandler en skov som værdiløs, indtil den er fældet og solgt som timber, hvor det bliver BNP. Naturkapital-regnskab eksisterer for at lukke det gab: Storbritanniens 25 Year Environment Plan forpligtede regeringen til at indbygge naturkapital-tænkning over politik, og angav eksplicit ambitionen at være »den første generation til at efterlade miljøet i en bedre tilstand end vi fandt det.« ONS har siden offentliggjort årlige UK Natural Capital-regnskaber (<https://www.ons.gov.uk/economy/environmentalaccounts/bulletins/uknaturalcapitalaccounts/latest>), der estimerer den monetære værdi af økosystemtjenester — fra skov-rekreation til urban-grøn-areal's sundhedsfordele til tørvemoses kulstoflagring — ved brug af samme National Accounts-ramme brugt for produceret kapital, sådan at naturkapital eventuelt kan sidde i samme balanceregnskab som veje, bygninger, og udstyr. HM Treasurys Enabling a Natural Capital Approach (ENCA)-vejledning, supplerende til Green Book (<https://www.gov.uk/government/publications/enabling-a-natural-capital-approach-enca-guidance>), fastsætter, hvordan vurderere bør værdisætte miljømæssige kostpriser og fordele i business-cases, sådan at et vej-skema, der destruerer ancient skov, eller et oversvømmelses-skema, der genopretter vådområde, kan sammenlignes på konsistente monetære termer snarere end en havende et tal og den anden en paragraf af forbehold.

## Beregningen

```
Økosystemtjeneste-aktivværdi = NPV af flowet af tjenester,
aktivet leverer

Aktivværdi = Σ (t = 1 til T) [årlig tjenesteflow-værdi_t /
            (1 + r)^t]

hvor:
  tjenesteflow-værdi_t = kvantitet af tjeneste i år t ×
                        enhedsværdi (f.eks. rekreative besøg
                        × værdi pr. besøg; tons kulstof
                        bundet × kulstofpris)
  r = diskonteringsrate (Green-Book-social-diskonteringsrate
      — se [social diskonteringsrate](../samfundsmæssig-diskonteringsrate/))
  T = tidshorisont, over hvilken aktivet forventes at levere
      tjenesten
```

Dette er den identiske nutidsværdi-struktur brugt til at værdisætte produceret kapital eller vurdere enhver offentlig investering under [Green Book-vurdering](../green-book-vurdering/) — naturkapital-regnskabs bidrag er at levere troværdige fysiske kvantiteter og enhedsværdier for tjenester, der tidligere var prissat til nul.

## Gennemregnet eksempel

**Urban skov, rekreativ værdi**: en 50-hektar-skov modtager et estimeret 80.000 rekreative besøg pr. år, hver værdisat (via rejse-kostpris- eller stated-preference-metoden — se [afsløret-preference-vurdering](../revealed-preference-vurdering/) og [stated-preference-vurdering](../stated-preference-vurdering/)) til £3 pr. besøg. Skoven forventes at fortsætte med at levere denne tjeneste for 50 år, vurderet ved en 3,5 %-diskonteringsrate.

```
Årlig rekreativ værdi = 80.000 × £3 = £240.000/år

NPV over 50 år ved 3,5% ≈ £240.000 × annuitetsfaktor(3,5%,
50 år)
annuitetsfaktor(3,5%, 50) ≈ 21,4

Aktivværdi ≈ £240.000 × 21,4 ≈ £5.136.000
```

**Tilføjelse af kulstoflagring**: samme skov binder et estimeret 400 tons CO2 pr. år, værdisat til regeringens ikke-handlede kulstofpris på groft £75/ton (illustrativt — brug den aktuelle BEIS/DESNZ-offentliggjorte kulstofværdi for en live-vurdering).

```
Årlig kulstofværdi = 400 × £75 = £30.000/år
NPV over 50 år ved 3,5% ≈ £30.000 × 21,4 ≈ £642.000

Samlet skov-aktivværdi (rekreation + kulstof) ≈ £5.136.000 +
£642.000 ≈ £5.778.000
```

Dette er før tilføjelse af oversvømmelses-dæmpning, biodiversitet, eller luftkvalitets-tjenester, ENCA-vejledningen også ber vurderere overveje — totalen er med vilje et gulv, ikke et loft.

## Forbindelse til softwareudvikling

- Miljøog aktiv-styrings-systemer for lokale myndigheder og organer (parker, hovedveje, vandlegemer) kan knytte et naturkapital-register sammen med deres fysiske aktiv-register, ved brug af samme tjeneste-flow-gange-enhedsværdi-mønster som enhver anden [enhedskostprisdatabase](../enhedskostprisdatabaser/), organisationen vedligeholder.
- Fordi naturkapital-NPV er sensitiv til diskonteringsraten (se det gennemregnede eksempels annuitetsfaktor), bør noget redskab, der beregner det, eksponere raten og horisonten som synlige input, ikke begrave dem — samme transparens-princip dækket under [intergenerationel lighed og bæredygtigheds-diskontering](../intergenerationel-lighed-og-bæredygtighedsdiskontering/).
- Naturkapital-regnskaber er i stigende grad et krævet input til miljømæssige-impact-sektioner af en [Green-Book-vurdering](../green-book-vurdering/)-business-case; et leveringsteam, der bygger business-case-redskaber, bør behandle ONS-regnskaberne og ENCA-enhedsværdier som referencedata at integrere, ikke noget vurderere genberegner fra bunden hver gang.

## Faldgruber

- **Dobbelttælling af overlappende økosystemtjenester.** Rekreativ værdi og biodiversitets-værdi for samme sted kan dele underliggende betalingsvillighed-data; ENCA-vejledning advarer eksplicit mod at summere værdisætninger udledt fra overlappende undersøgelses-instrumenter.
- **At behandle en naturkapital-aktivværdi som statisk.** Tjenesteflows ændrer sig med klima, styring, og land-brug-pres; en skovs kulstof- og oversvømmelses-dæmpnings-værdi dette decennium er ikke en permanent egenskab af stedet.
- **At bruge national-gennemsnit-enhedsværdier for en højt lokal beslutning.** Et hektar tilgængelig urban skov og et hektar fjernt højland har meget forskellige rekreative værdier; ENCA-vejledning anbefaler lokale eller sted-specifikke værdier, hvor tilgængeligt, snarere end at standardisere til nationale gennemsnit.

## Kilder

- ONS. »UK natural capital accounts.«
  <https://www.ons.gov.uk/economy/environmentalaccounts/bulletins/uknaturalcapitalaccounts/latest>
- HM Government. »A Green Future: Our 25 Year Plan to Improve the Environment.« (2018)
- HM Treasury / Defra. »Enabling a Natural Capital Approach (ENCA): guidance.«
  <https://www.gov.uk/government/publications/enabling-a-natural-capital-approach-enca-guidance>
