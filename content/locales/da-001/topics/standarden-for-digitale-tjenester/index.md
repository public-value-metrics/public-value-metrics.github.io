# Standarden for digitale tjenester

GOV.UK Service Standard er den port, som enhver digital tjeneste i centraladministrationen skal igennem, før den kan sættes i drift: 14 offentliggjorte punkter, vurderet af et uafhængigt panel ved afslutningen af hver leverancefase. Den er den mekanisme, der forvandler "byg gode offentlige tjenester" fra et slogan til en beslutning om bestået/ikke bestået med et dokumentationsspor – og den direkte efterkommer af kravet om "digitalt som udgangspunkt" i Government Digital Strategy fra 2012.

## Hvorfor det er vigtigt

Før Service Standard fandtes, blev fejlslagne offentlige it-projekter sjældent synlige før lanceringen og kunne sjældent føres tilbage til en beslutning, som nogen kunne pege på. Government Digital Strategy fra 2012 forpligtede ministerierne til at redesigne de 25 borgerrettede transaktionstjenester med størst volumen til "digitalt som udgangspunkt" og bakkede forpligtelsen op med en kontrolmekanisme: tjenester kunne ikke sættes i drift på GOV.UK uden at bestå en tjenestevurdering efter det, der dengang var en standard med 26 punkter (samlet til 18 i 2019 og i dag den gældende standard med 14 punkter fordelt på tre grupper – forstå brugernes behov, lever en god tjeneste og brug den rette teknologi). En tjenestevurdering er en reel begivenhed: et panel af bedømmere fra GDS eller ministeriet gennemgår dokumentation, udspørger teamet og afgiver en vurdering af bestået, ikke bestået eller "ikke opfyldt" for hvert punkt, som offentliggøres på tjenestens vurderingsside. Dumper man en vurdering, kan tjenesten ikke gå fra privat beta til offentlig beta eller fra beta til drift – det er en reel port, ikke en gennemgang.

## Matematikken

Service Standard er en ramme, ikke en formel, men den fungerer som en beslutningsstruktur med faseporte:

```
Opdagelse  → Alfavurdering        → Betavurdering         → Driftsvurdering
             (ikke obligatorisk    (obligatorisk før       (obligatorisk før
              for alle tjenester,   lancering af offentlig  "beta"-mærket fjernes
              men anbefalet)        beta)                   og den gamle kanal lukkes)

Hver vurdering: dokumentation + interview med teamet → panelets vurdering pr. punkt
  Opfyldt / Delvis opfyldt / Ikke opfyldt
Samlet udfald: Bestået / Bestået med betingelser / Ikke bestået (ny vurdering påkrævet)

Omkostning ved ikke bestået ≈ omkostning ved næste sprintcyklus til udbedring
                            + forsinkelse af de [besparelser ved kanalskift](../besparelser-ved-kanalskift/),
                              tjenesten blev finansieret til at levere
```

Punkt 10 ("definér, hvordan succes ser ud, og offentliggør præstationsdata") er det, der føder [omkostning pr. transaktion](../omkostning-pr-transaktion/) og [servicestandarder og transaktionsmålinger](../servicestandarder-og-transaktionsmålinger/) – standarden kræver målingen, ikke kun tjenesten.

## Regneeksempel

**Kommunal tjeneste til ansøgning om bolig**: et kommunalt team når frem til sin betavurdering med en tjeneste, der opfylder 11 af 14 punkter, men dumper punkt 5 ("sørg for, at alle kan bruge tjenesten"), fordi der ikke findes nogen assisteret digital vej for ansøgere uden internetadgang, og dumper punkt 9, fordi personoplysninger logges i klartekst i applikationens fejlspor.

```
Direkte omkostning ved at dumpe:
  Tid til ny vurdering: 6–8 ugers ventetid på næste ledige panel
  Udbedringssprint: 2 udviklere × 3 uger × £550/dag ≈ £34.650
  Design af assisteret digital kanal: 1 researcher × 2 uger ≈ £5.000

Omkostning ved forsinkelse: tjenesten skulle efter prognosen flytte 40 % af
18.000 boligforespørgsler om året fra telefonopkald til £8,50 til digitale
transaktioner til £0,20
  = 7.200 × (£8,50 − £0,20) = £59.760/år tabt, forholdsmæssigt for
    forsinkelsen på ca. 2 måneder ≈ £9.960

Samlet omkostning ved den dumpede vurdering ≈ £49.610
```

Pointen med regnestykket er ikke præcisionen – det er, at en dumpet vurdering har en reel, beregnelig pris, og netop derfor har porten tænder.

## Sammenhængen med softwareudvikling

For udviklere læses standarden lige så meget som en tjekliste for arkitektur og levering som et politikdokument: punkt 11 ("vælg de rette værktøjer og den rette teknologi") og punkt 12 ("gør ny kildekode åben") er direkte udviklingsbeslutninger, og punkt 14 ("drift en pålidelig tjeneste") kræver de samme serviceniveaumål (SLO'er) og hændelsesprocesser, som ethvert produktionssystem har brug for. Den er paraplyrammen for denne gruppe af emner – [omkostning pr. transaktion](../omkostning-pr-transaktion/) og [besparelser ved kanalskift](../besparelser-ved-kanalskift/) er det, standarden økonomisk forsøger at beskytte, [digital inklusion](../digital-inklusion/) er det, punkt 5 findes for at garantere, og komponenterne i [staten som platform](../staten-som-platform/) (GOV.UK Notify, Pay, One Login) opfylder i vid udstrækning punkt 13 ("brug og bidrag til åbne standarder, fælles komponenter og mønstre") af sig selv. Se også [udvikle eller købe i den offentlige sektor](../udvikle-eller-købe-i-den-offentlige-sektor/) for, hvordan punktet om "de rette værktøjer" udspiller sig i indkøbsbeslutninger.

## Faldgruber

- **At behandle vurderingen som en compliance-afkrydsning på lanceringsdagen**: teams, der først læser de 14 punkter en uge før deres betavurdering, dumper forudsigeligt; standarden skal forme beslutningerne fra opdagelsesfasen og frem, ikke efterprøve dem bagudrettet.
- **At vurdere prototypen, ikke tjenesten**: en flot demo kan bestå en gennemgang, som den driftsklare udgave af tjenesten – med assisteret digital, inklusion og hændelseshåndtering – ville dumpe; bedømmerne skal lede efter denne kløft, men mindre tjenester, der selv certificerer sig, springer den ofte over.
- **Ingen ny vurdering før opskalering**: en tjeneste, der er vurderet ved 5 % udrulning, forbliver ikke automatisk i overensstemmelse med standarden ved 100 % – belastning, fejlefterspørgsel og brugere i grænsetilfælde ændrer sig alle.
- **At forveksle Service Standard med et designsystem**: komponenter fra GOV.UK Design System opfylder nogle punkter (konsistens, tilgængelighed), men standarden dækker også teamstruktur, agil praksis og dataetik – en tjeneste med et flot udseende kan stadig dumpe på punkt 2, 6 eller 9.

## Kilder

- GOV.UK Service Manual, Service Standard. <https://www.gov.uk/service-manual/service-standard>
- GOV.UK Service Manual, point 14: operate a reliable service. <https://www.gov.uk/service-manual/service-standard/point-14-operate-a-reliable-service>
- Cabinet Office, Government Digital Strategy (2012). <https://www.gov.uk/government/publications/government-digital-strategy>
- GOV.UK Service Manual, service assessments. <https://www.gov.uk/service-manual/service-assessments>
