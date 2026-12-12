# Flowmålinger i offentlig levering

Flowmålinger – Littles lov, grænser for igangværende arbejde (work-in-progress, WIP) og flowtilknytningsgrad – beskriver, hvor hurtigt arbejde bevæger sig gennem et system med begrænset kapacitet. En sprinttavle er et sådant system; en kø af ansøgninger om ydelser, et register over byggeansøgninger eller en sagspukkel af visumsager er præcis den samme matematik i en anden uniform.

## Hvorfor det er vigtigt

Offentlige sagsmængder er køsystemer, og køsystemer adlyder kølovene, uanset om nogen måler dem eller ej. Lovbestemte sagsbehandlingsfrister gør det eksplicit: under den britiske planlov (Town and Country Planning) har de fleste mindre byggeansøgninger en lovbestemt frist for afgørelse på 8 uger og større ansøgninger 13 uger – en forpligtelse om gennemløbstid, der er skrevet direkte ind i loven. Home Offices sagspukkel af asylsager, som gentagne gange er blevet gennemgået af National Audit Office og Underhusets udvalg for indre anliggender (Home Affairs Select Committee), er et veldokumenteret eksempel på et offentligt system, hvor igangværende arbejde i en længere periode voksede hurtigere end gennemløbet og drev gennemløbstiderne langt ud over enhver lovbestemt frist eller forventning til tjenesten. Flowmålinger giver udviklere og ledere af sagsbehandling et fælles, kvantitativt sprog for netop denne fejltype i stedet for at lade den forblive et kvalitativt "pukkelproblem".

## Matematikken

```
Littles lov:  WIP = Gennemløb × Gennemløbstid
          →   Gennemløbstid = WIP / Gennemløb

Flowtilknytningsgrad = aktiv (berørings)tid / samlet gennemløbstid   (Vacanti)

Effekten af en WIP-grænse: ved fast gennemløb halverer en halvering af WIP
omtrent den gennemsnitlige gennemløbstid (Littles lov omskrevet) – den løftestang,
der findes uden at ansætte flere.
```

Se [DORA-målinger for offentlig værdi](../dora-målinger-for-offentlig-værdi/) for den tilsvarende matematik anvendt på pipelines til udrulning af software i stedet for sagsbehandling.

## Regneeksempel

**Kommunal planafdeling**: 400 åbne ansøgninger på et hvilket som helst tidspunkt (WIP), og teamet afgør 50 ansøgninger om ugen (gennemløb).

```
Gennemløbstid = WIP / Gennemløb = 400 / 50 = 8 uger
```

Det rammer præcis den lovbestemte frist på 8 uger for mindre ansøgninger – uden nogen buffer, så enhver variation i de indkomne sager eller i høringsparternes svartid skubber afgørelserne ud over den lovbestemte frist.

**Flowtilknytningsgrad**: af disse 8 uger (56 kalenderdage) har en ansøgning typisk omkring 6 timers egentlig sagsbehandlingstid.

```
Flowtilknytningsgrad = 6 timer / (56 dage × 8 arbejdstimer/dag)
                     = 6 / 448 ≈ 1,3 %
```

Vacantis benchmark for softwareteams sætter den typiske flowtilknytningsgrad til 15–20 %; offentlig sagsbehandling med flere lovpligtige overdragelser til høringsparter og perioder med offentlig høring ligger ofte en størrelsesorden lavere. De 98,7 % "ventetid" er der, hvor de otte uger faktisk går – ikke i sagsbehandlernes kapacitet.

**Indgreb med WIP-grænse**: at sætte et loft over åbne ansøgninger pr. sagsbehandler på 15 i stedet for ubegrænset 25 (med uændret gennemløb) flytter WIP fra 400 til omkring 240 i et team på 16 personer:

```
Ny gennemløbstid = 240 / 50 = 4,8 uger
```

Næsten en halvering af gennemløbstiden ved en ændring af praksis, ikke en forøgelse af bemandingen – den samme løftestang, som leveranceteams i DORA-stil trækker i, når de sætter loft over WIP i sprinten.

## Sammenhængen med softwareudvikling

Flowmålinger er det fælles sprog mellem et leveranceteams kanbantavle og det sagsbehandlingsgulv, det bygger software til: en sagsbehandlers kø og en kø af pull requests styres begge af Littles lov, og begge sprænger deres mål for gennemløbstid på samme måde – for meget WIP i forhold til gennemløbet. Det har direkte betydning for [omkostningen ved forsinkelse i offentlige programmer](../omkostningen-ved-forsinkelse-i-offentlige-programmer/): gennemløbstid × CoD er de pund, der står i køen på ethvert tidspunkt, og det har betydning for [servicestandarder og transaktionsmålinger](../servicestandarder-og-transaktionsmålinger/), hvor et offentliggjort mål for behandlingstid er en forpligtelse om gennemløbstid, som kun flowmålinger kan diagnosticere, når den ikke overholdes. Software til sagsbehandling bør vise WIP og gennemløbstid som førsteklasses driftsmål og ikke begrave dem i et sagsbehandlingssystem, som ingen forespørger.

## Faldgruber

- **At indføre WIP-grænser uden at løse den reelle flaskehals**: hvis begrænsningen er en ekstern lovpligtig høringsparts svartid, flytter et loft over sagsbehandlernes WIP blot køen opstrøms i stedet for at forkorte den.
- **At behandle flowtilknytningsgraden som et mål, der kan manipuleres**: at skynde sig gennem de 1,3 % aktiv tid flytter næsten ikke gennemløbstiden; løftestangen ligger næsten altid i ventetilstandene, hvilket som regel betyder procesredesign, ikke hurtigere sagsbehandlere.
- **At overse variation**: Littles lov beskriver gennemsnit; en sagsmængde med stor variation i efterspørgslen har brug for reservekapacitet, ikke kun en strammere WIP-grænse, ellers vil lovbestemte frister stadig blive overskredet i den ustabile hale, selv om gennemsnittet forbedres.
- **At måle WIP inkonsekvent**: en sag, der står som "åben" i det autoritative system, men i virkeligheden er gået i stå i ventetid på en tredjepart, er stadig WIP; at udelade den får tallene til at se pænere ud uden at ændre virkeligheden for borgerne.

## Kilder

- Vacanti D, *Actionable Agile Metrics for Predictability: An Introduction*, Actionable Agile Press, 2015.
- Reinertsen DG, *The Principles of Product Development Flow*, Celeritas Publishing, 2009.
- Ministry of Housing, Communities and Local Government, planning application statutory timescales. <https://www.gov.uk/guidance/making-an-application>
- National Audit Office, reports on Home Office asylum casework and accommodation. <https://www.nao.org.uk/>
