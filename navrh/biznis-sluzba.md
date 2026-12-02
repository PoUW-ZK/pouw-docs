---
title: Biznis služba
parent: Návrh blockchainu
nav_order: 6
---

# Biznis služba: firma, ktorá predáva inferenciu

Biznis služba je program, ktorý hrá jednu firmu: prijíma joby zákazníkov, volá
program dokazovateľa, ťahá tikety a výhry odovzdáva uzlu firmy. Predvolene
(Q6) je to Java v pouw-workload vedľa generátora záťaže. Celá stránka je
**návrh**.

## Kde beží inferencia

Pri B2B inferenciu a jej dôkaz počíta **firma pre vlastných zákazníkov, mimo
reťazca**. Požiadavky zákazníkov sa nikdy nedostanú na reťazec ani do mempoolu.
Nikdy ich nepočíta iný uzol. Či dokazovateľ beží v procese uzla firmy, alebo
v samostatnej biznis službe vedľa neho, je voľba implementácie (Q2). Plán delí
„uzol firmy“ na dva procesy v dvoch repozitároch s rovnakým tokom dát:

```mermaid
flowchart TB
    Z["zákazníci (pouw-workload)"] -- "1 kúpa: model, prompt" --> BS
    subgraph host["Hostiteľ firmy"]
        BS["biznis služba (pouw-workload)<br/>2 fronta pre model<br/>3 pri štarte jobu: q = H(tip, key)<br/>4 prove (podproces), tiket = H(q, key, seed)<br/>5 tiket < cieľ? nie: koniec"]
        UN["uzol firmy (pouw-node)<br/>9 znova verify, prepočet seedu a tiketu, cieľ<br/>10 blok (prevody + job + dôkaz), podpis kľúčom firmy"]
        BS -- "8 POST /v1/wins (len výhra)" --> UN
    end
    BS -- "6 odpoveď: output, dôkaz, q, key, parent" --> Z
    Z -. "7 zákazník spustí verify" .-> Z
    UN -- "11 gossip bloku" --> OU["ostatné uzly: rovnaké kontroly"]
```

Kroky 6 a 7 nezdržujú krok 8 (Q15, predvolené: výhra sa odovzdá bez čakania
na verdikt zákazníka; zlý dôkaz zastaví overenie uzla).

## AL-6 Jeden job, jeden ťah

```text
keď je voľný slot dokazovateľa, vezmi ďalší job z fronty (firma, model):
    prečítaj GET /v1/lottery z uzla firmy                       (C1.1)
    parent = tip
    q = q(parent, key)                                           (AL-1)
    zapíš job.json, spusti: <bin> prove <job.json> <hex q> <hex key> <out dir>   (C2)
    exit != 0, timeout alebo neparsovateľný riadok:
        chyba zákazníkovi, žiadny tiket, započítaj prove_failed / prove_timeout
pri úspechu (output, seed):
    doruč zákazníkovi output, súbory dôkazu, q, key, parent      (C3)
    model nie je aktívny:        započítaj not_live, koniec
    t = ticket(q, key, seed)                                     (AL-2)
    prečítaj GET /v1/lottery znova
    tip sa od štartu jobu pohol:  započítaj stale, koniec
    wins(t, cieľ modelu):
        POST /v1/wins                                            (C1.2)
        započítaj wins_handed, pri odmietnutí zaloguj kód dôvodu
    inak: započítaj lose
```

- Kontrola tipu robí odmietnutie `stale_parent` na uzle zriedkavým.
- Mock odpovedá v milisekundách. Čas dokazovania v M1 simuluje oneskorenie
  v biznis službe (pole scenára `prove_delay_ms`), mock program zostáva taký,
  ako je otestovaný.
- Tiket sa porovnáva s cieľom modelu prečítaným **čerstvo** v tom okamihu.

## Fronta jobov

- Jedna fronta pre každý pár (firma, model), FIFO, so stropom. Plná fronta
  odpovie HTTP 429.
- Pevný počet slotov dokazovateľa na firmu. Job začne, keď je slot voľný.
- Job si zaznamená príchod, štart, koniec `prove`, koniec `verify` a tip, na
  ktorom bol vytiahnutý (pre metriky).
- Hotový dôkaz sa drží, kým si ho zákazník nevyzdvihne, a pri výhre, kým uzol
  neodpovie. Potom sa zmaže.

## Volanie dokazovateľa

Biznis služba hovorí s dokazovateľom **len cez kontrakt C2**. Pre každý job
zapíše `job.json` vedľa prázdneho adresára dôkazu a spustí
`<bin> prove <job.json> <q hex> <key hex> <out dir>`. Exit 0 a jeden riadok
`{"output": [...], "seed": hex, "bytes": n, "seconds": s}` znamená úspech,
čokoľvek iné je zlyhaný job. Z Javy: podproces s týmto príkazovým riadkom,
číta sa exit kód a jeden JSON riadok. Cieľová platforma: Linux x86-64
kontajner ako obrazy devnetu.

## Variant A: vlastný uzol firmy

Podpisovateľ bloku musí byť vlastník kľúča tiketu, takže uzol podpisuje len
kľúčom vlastnej firmy a nikdy za inú firmu. Biznis služba preto posiela výhry
na **svoj** uzol, ktorý drží tajný kľúč firmy (ako ho uzol dostane, je TS-16;
dnes berie len `POUW_MINER_ADDRESS`). Porovnanie s variantom B je
v [Rozhraniach](rozhrania.md#c1-5).

### Mapovanie na devnet

Plán počítal s devnetom troch uzlov. Devnet má dnes **päť** uzlov, každý
s vlastným testovacím kľúčom:

| Uzol | Kľúč (seed) | Úloha v M1 |
| --- | --- | --- |
| node-1 | 32 × `0x01` | bez firmy, zdroj blokov pre indexer |
| node-2 | 32 × `0x0a` | uzol firmy `business-a` |
| node-3 | 32 × `0x0b` | uzol firmy `business-b` |
| node-4 | 32 × `0x0c` | voľný: tretia firma alebo útočník (návrh tejto stránky, nie plánu) |
| node-5 | 32 × `0x0d` | voľný: tretia firma alebo útočník (návrh tejto stránky, nie plánu) |

Plné uzly bez firmy (node-1, node-4, node-5, kým nedostanú firmu) bloky len
overujú a prijímajú; po odstránení hľadania `nonce` samy bloky nevytvárajú.

## Viac firiem a modelov

- Firma je: kľúč, zoznam modelov, program dokazovateľa pre každý model, počet
  slotov a jej uzol.
- **M1**: dva mock modely `mock-a` a `mock-b` jedného mock dôkazového systému
  s rovnakými vstupmi `cost(m)` v genesis registri. Jeden program pod menami
  `mock-mock-a` a `mock-mock-b`.
- **Test pridania v M1**: tretí mock model sa pridá záznamom registra
  a aktivuje sa o 2 bloky. Biznis služba modelu, ktorý ešte nie je aktívny,
  obslúži zákazníkov, ale tiket neťahá.
- Firmy sa líšia rýchlosťou zákazníkov, modelmi a slotmi, aby stránka firiem
  v exploreri mala čo ukázať.

## SC-1 Polia scenára

| Pole | Predvolené pre M1 |
| --- | --- |
| `companies` | 2: `business-a` s node-2, `business-b` s node-3, každá obsluhuje oba mock modely |
| `customer_rate_per_second` | 1 job/s na firmu (g) |
| `prove_delay_ms` | doplniť (TS-15) |
| `queue_cap` | doplniť (TS-15) |
| `price_per_job` | doplniť (TS-15, Q10) |
| `customer_verify` | zapnuté |

Sloty na firmu: TS-15. Príchody používajú existujúce modely `constant`,
`poisson`, `burst`. Pri rovnakých rýchlostiach a rovnakom `cost(m)` čaká bod 6
M1 podiel 0,5 pre každý model. Smerodajná odchýlka podielu cez 200 blokov:

$$
\sigma = \sqrt{\frac{0{,}5 \cdot 0{,}5}{200}} \approx 0{,}035
$$

## FL-1 Zlyhania, ktoré služba rieši

| Prípad | Služba urobí | Počíta sa ako |
| --- | --- | --- |
| `prove` exit ≠ 0 | chyba zákazníkovi, žiadny tiket, bez opakovania | `prove_failed` |
| timeout `prove` | zabije, chyba zákazníkovi | `prove_timeout` |
| `verify` zákazníka zlyhá | počíta generátor záťaže | `customer_refused` |
| tip sa pohol | doručí, tiket zahodí | `stale` |
| uzol odmietne výhru | zaloguje kód dôvodu | odmietnuté podľa dôvodu |
| uzol nedostupný | obsluhuje zákazníkov, žiadne tikety | `node_unreachable` |
| model nie je aktívny | obsluhuje zákazníkov, žiadny tiket | `not_live` |
| plná fronta | HTTP 429 | `rejected` |

Skutočný stwo dokazovateľ raz zlyhal na jednom páre (q, key) s panikou
(exit 101), neskôr opravené (m). Preto sa zlyhanie neopakuje a netrestá.

## Metriky

Mená sú v [MT-1](rozhrania.md#mt-1). Bod 3 M1 porovnáva
`pouw_business_wins_handed_total` s počtom udalostí `win_received` uzlov.
Grafana dostane lotériový dashboard: tikety, výhry, zastarané, odmietnuté
podľa dôvodu, podiel modelov (D3).

## Útočníci, ktorých stojí za to neskôr simulovať

Každý je variant biznis služby. Prvých päť toy chain už má, posledný je nový:

| Útočník | Čo robí | Čo testuje |
| --- | --- | --- |
| čistý ťažiar | dokazuje bez zákazníkov, len pre tikety | podiel zbytočnej práce (cieľ: malý, ~3 %) |
| flooder | podvrhnuté bloky alebo výhry vo veľkom | odmietnutia a tresty peerov |
| kopírovač | zverejní cudziu výhru pod svojím kľúčom | pravidlo podpisovateľa |
| zadržiavač | výhru drží a zverejní neskôr | výber vetvy |
| predbiehač času | časové pečiatky pred hodinami | pravidlá času |
| zlý doručovateľ | dáva zákazníkom dôkazy, ktoré neprejdú `verify` | zákaznícka strana |

Voľné uzly node-4 a node-5 sa na tieto varianty hodia bez zmeny topológie.
