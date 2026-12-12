# Gevinstrealisering

Gevinstrealisering er disciplinen at identificere, fastlægge en baseline for, følge og *dokumentere*, at de gevinster, en business case lovede, faktisk blev indfriet efter idriftsættelsen. I britiske offentlige investeringer er den en del af HM Treasurys Green Book og dens femdelte business case-model (Five Case Model) samt Infrastructure and Projects Authoritys særlige vejledning i gevinststyring. Uden den forbliver "systemet sparede sagsbehandlerne en halv time pr. sag" en ukontrolleret påstand for altid.

## Hvorfor det er vigtigt

Business cases er løfter; gevinstrealisering er revisionen. Green Book kræver, at enhver udgiftssag består fem prøver – strategisk, økonomisk, kommerciel, finansiel og ledelsesmæssig – og den ledelsesmæssige del skal beskrive, hvordan gevinsterne realiseres, *før godkendelse*: ansvarlige navngivet, baselines registreret og måletidspunkter fastlagt. Infrastructure and Projects Authoritys vejledning, *Benefits Management: A Guide to Realizing Benefits for Government Major Projects* (<https://www.gov.uk/government/publications/benefits-management-a-guide-to-realizing-benefits-for-government-major-projects>), findes, fordi IPA's egen rapportering om porteføljen af store statslige projekter (Government Major Projects Portfolio) gang på gang har peget på leverancesikkerhed og gevinstrealisering som tilbagevendende svagheder i store programmer. Et projekt kan afsluttes "til tiden og inden for budgettet" målt på sine leverancemilepæle og alligevel ikke indfri de gevinster, der i første omgang begrundede udgiften – en skelnen, som IPA's vejledning ser som hele formålet med disciplinen.

## Matematikken

```
Realiseringsgrad = realiserede gevinster / forventede gevinster   (pr. gevinst, pr. periode)

Det, der gør den beregnelig:
  baseline registreret FØR idriftsættelse (ellers kan forskellen ikke måles)
  hver gevinst: navngiven ejer, mål, datakilde, måleplan
  prognose korrigeret for optimismebias ved vurderingen (krav i Green Book)
  gevinster klassificeret som kontantfrigørende / kapacitetsfrigørende / kvalitative,
  fulgt og rapporteret hver for sig
```

## Regneeksempel

**Kommune**: en business case for en digital portal til byggeansøgninger lovede pr. år £300.000 i lavere udgifter til tryk og porto (kontant), 4.500 frigjorte medarbejdertimer (kapacitet) og større tilfredshed blandt ansøgerne (kvalitativ). Tolv måneder efter idriftsættelsen:

```
Gevinst           Prognose   Realiseret   Grad   Dokumentation
Kontantbesparelse £300.000   £210.000     70 %   regnskab mod baselineår
Medarbejdertimer  4.500      3.200        71 %   tids- og bevægelsesstikprøve
Tilfredshed       +8 pp      +11 pp       138 %  spørgeskemadata fra ansøgere

Handlinger fra gennemgangen (selve formålet med gevinstrealisering):
manglende kontantbesparelse sporet til to serviceområder, der stadig
behandler papiransøgninger som undtagelse → luk undtagelsesvejen;
næste business cases korrektion for optimismebias hævet fra 10 % til 25 %
på grundlag af denne sags prognosefejl.
```

En realiseringsgrad på 70 % er ikke en fiasko – det er viden, der gør den næste prognose bedre kalibreret. En sag uden måling ville have påstået 100 % for evigt, og økonomiafdelingen ville ikke have haft grundlag for at anfægte det.

## Sammenhængen med softwareudvikling

Udviklingsorganisationer godkender rutinemæssigt investeringer i platforme og værktøjer på grundlag af forventede gevinster og efterprøver dem næsten aldrig bagefter – præcis den sygdom, gevinstrealisering findes for at kurere. Den lette udgave: ethvert forslag over en væsentlighedsgrænse navngiver en gevinstejer, et baselinemål og en fast dato for opfølgning (typisk seks måneder efter idriftsættelse), og realiseringsgraderne fra tidligere forslag bør nedskrive, hvor meget organisationen stoler på et teams eller en leverandørs næste prognose. Det slutter cirklen tilbage til [vurdering efter Green Book](../vurdering-efter-green-book/), som fastlægger den prognose, denne disciplin efterprøver. Det er også samme logik bag det bredt omtalte resultat, at et stort flertal af pilotprojekter med generativ AI ikke viser noget målbart afkast – se [AI-produktivitet i den offentlige sektor](../ai-produktivitet-i-den-offentlige-sektor/) – fordi de pilotprojekter, der *gav* værdi, næsten uden undtagelse var dem, der fra starten havde en navngiven gevinst, der kunne følges. Det forudsætter desuden, at man skelner mellem, hvad der faktisk blev leveret, og hvad der faktisk blev realiseret – se [resultater versus output](../resultater-versus-output/).

## Faldgruber

- **Ingen baseline før idriftsættelse**: den fatale udeladelse, der ikke kan rettes op – uden den kan en realiseringsgrad aldrig beregnes, kun påstås.
- **Forældreløse gevinster**: en gevinst uden navngiven ejer har ingen til at indsamle data, og enhver porteføljegennemgang melder den som "overordnet på sporet" som standard.
- **Gevinster talt dobbelt i en programportefølje**: to projekter, der begge regner den samme frigjorte sagsbehandlerkapacitet som deres gevinst – før ét fælles gevinstregister for hele porteføljen for at fange det.
- **Realiseringsteater**: at måle og fremhæve de lette kvalitative gevinster, mens kontant- og kapacitetslinjerne i stilhed ikke bliver undersøgt.
- **At forveksle levering med realisering**: at et projekt når sine milepæle "til tiden og inden for budgettet", siger intet om, hvorvidt den forventede gevinst nogensinde opstod – IPA's vejledning behandler dem som to separate spørgsmål med to separate dokumentationsspor.

## Kilder

- HM Treasury, Green Book and Five Case Model guidance. <https://www.gov.uk/government/collections/the-green-book-and-accompanying-guidance-and-documents>
- Infrastructure and Projects Authority, *Benefits Management: A Guide to Realizing Benefits for Government Major Projects*. <https://www.gov.uk/government/publications/benefits-management-a-guide-to-realizing-benefits-for-government-major-projects>
- Infrastructure and Projects Authority, Annual Report on the Government Major Projects Portfolio. <https://www.gov.uk/government/collections/infrastructure-and-projects-authority-annual-report>
