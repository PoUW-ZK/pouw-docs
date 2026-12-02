---
title: Rozhrania
parent: Návrh blockchainu
nav_order: 5
---

# Rozhrania (kontrakty)

Každý kontrakt ide do pouw-docs ako pull request **pred** kódom, ktorý od neho
závisí (D1). Všetky polia sú **návrh**. Kde je zatiaľ len zástupný symbol
v ostrých zátvorkách (napríklad `<64 hex>`), hodnota sa nevymýšľa.

| Kontrakt | Medzi | Stav |
| --- | --- | --- |
| C1 | biznis služba → uzol firmy | návrh (variant A, Q12) |
| C2 | volajúci → program dokazovateľa | postavené v toy chaine, návrh pre tím |
| C3 | zákazník → biznis služba | návrh |
| C4 | hlavička, blok, chain spec | pozri [Dátové štruktúry](data.md) |
| C5 | udalosti uzla (a biznis služby) | obálka ako dnes, nové druhy návrh |
| C6 | web API a explorer | návrh |

## C1 Biznis služba → uzol (variant A) {#c1}

Biznis služba pošle výhru na uzol **svojej** firmy, ktorý drží tajný kľúč
firmy, výhru znova skontroluje (AL-7), postaví blok, podpíše ho a rozošle.
Prefix `/v1` ako dnešné REST cesty, port 8000.

| Endpoint | Metóda | Použitie |
| --- | --- | --- |
| `/v1/lottery` | GET | tip, výška, čas a cieľ každého aktívneho modelu |
| `/v1/wins` | POST | odovzdanie jednej výhry |
| `/v1/models` | GET | register: modely a aktivačné výšky |

### C1.1 GET /v1/lottery {#c1-1}

```json
{
  "tip": "<id bloku, textový tvar TS-10>",
  "height": 0,
  "timestamp": 0,
  "<zoznam aktívnych modelov, meno a tvar TS-10>": [
    {
      "model_id": "mock-a",
      "weights_root": "<64 hex>",
      "target": "<64 hex, target_m pre potomka tipu>",
      "system_id": "<TS-10>",
      "live_from": 0
    }
  ]
}
```

`height`, `timestamp` a `live_from` sú u64. Uvedené sú len aktívne modely.
Ciele závisia len od tipu, takže platia, kým sa tip nepohne (d). Chyby: CV-9.

### C1.2 POST /v1/wins {#c1-2}

```json
{
  "model_id": "mock-a",
  "weights_root": "<64 hex>",
  "prompt": [1, 2, 3],
  "output": [6],
  "parent": "<id bloku, na ktorom bol job vytiahnutý>",
  "key": "<kľúč firmy, textový tvar TS-10>",
  "seed": "<64 hex, ako ho vypísal dokazovateľ>",
  "ticket": "<64 hex, nárokovaný>",
  "proof": {"proof.bin": "<base64 súboru>"}
}
```

- `proof` mapuje každý súbor z výstupného adresára dokazovateľa na jeho base64.
  Pre mock je to jediný súbor `proof.bin` (32 B). Prenos v M2 je Q5.
- `seed` a `ticket` sú **nároky**, uzol ich prepočíta (AL-7).
- 202: výhra prijatá a blok postavený, telo nesie id bloku (meno poľa TS-10).
- 400 `malformed`, 422 s kódom z [C1.4](validacia.md#kody-dovodov),
  503 `busy`, všetko s telom CV-9.

### C1.3 GET /v1/models {#c1-3}

Každý záznam registra (DT-5) s aktivačnou výškou, aktívny aj ešte neaktívny.
Tvar JSON je TS-10.

### C1.5 Variant B: šablóna bloku a podpísaný blok (otvorené, Q12) {#c1-5}

Firma si drží kľúč sama a hlavičku stavia sama, ako Bitcoin pooly cez
`getblocktemplate` a `submitblock`:

- `GET /v1/block-template?model_id=` vráti rodiča, výšku, dolnú hranicu času,
  cieľ, transakcie a `tx_root`,
- `POST /v1/blocks` prijme podpísaný borsh blok, s rovnakými kódmi dôvodov.

| | A: vlastný uzol | B: šablóna a submit |
| --- | --- | --- |
| zmena uzla | `POST /v1/wins` | šablóna, submit |
| kód biznis služby | len tiket | hlavička, blok, podpis (Java musí kódovať bajt po bajte ako Rust) |
| tajný kľúč | v uzle firmy | v biznis službe |
| firma prevádzkuje | plný uzol (pri 157,7 MB / 600 s až 8,3 TB/rok, d) | žiadny uzol |
| dôvera v uzly | žiadna | uzol môže blok zadržať (dá sa poslať na viac uzlov) |
| postavené | v toy chaine | nie |

**Odporúčanie pre M1: variant A.** Toy chain ho postavil a otestoval a Java
služba nepotrebuje kódovať hlavičku. Telo výhry nesie všetko, čo by potreboval
podpísaný blok, takže B sa dá doplniť neskôr ako dva endpointy bez zmeny logiky
tiketu. B sa oplatí, keď firma nemá prevádzkovať plný uzol, čo veľkosti blokov
v M2 robia pravdepodobným.

### C1.6 Stub uzla pre W1

Kým nie je hotové N5, malý server v testovom kóde pouw-workload odpovedá na
`GET /v1/lottery` a `POST /v1/wins` pevným JSON v tvaroch C1.1 a C1.2.
Vlastník: Nikita Lovkin. Ukážkový JSON doplní do textu C1 Oleksandr Babak.

## C2 Program dokazovateľa {#c2}

Jeden spustiteľný súbor na model s príkazmi `prove` a `verify`. Ten istý
kontrakt v toy chaine poháňal mock, stwo (SmolLM2-360M) aj DeepProve (GPT-2 124M).

### C2.1 Príkazový riadok

```text
<bin> prove  <job.json> <q hex> <key hex> <out dir>
<bin> verify <job.json> <q hex> <key hex> <dir>
```

- `job.json` je DT-4 na ľubovoľnej ceste (toy ho píše ako `<dir>.job.json`
  vedľa adresára dôkazu).
- `q` a `key` sú po 64 hex znakov.
- Volajúci vytvorí `<out dir>` pred `prove`; `prove` doň zapíše súbory dôkazu,
  `verify` ich číta z `<dir>`.
- Presne 5 argumentov. Mock skončí s exit 2 pri inom počte alebo neznámom príkaze.

### C2.2 prove: výstup

```json
{"output": [6], "seed": "<64 hex>", "bytes": 32, "seconds": 0.0}
```

Jeden JSON riadok na štandardný výstup, potom exit 0. `output` je odpoveď
modelu ako id tokenov, `seed` hodnota pre AL-2, `bytes` veľkosť dôkazu,
`seconds` čas dokazovania. Parsuje sa len prvý riadok.

### C2.3 Exit kódy

| Exit | `prove` | `verify` |
| --- | --- | --- |
| 0 | dôkaz zapísaný, riadok vypísaný | prijaté, riadok vypísaný |
| 1 | zlyhanie | odmietnuté |
| 2 | zlyhanie | zle formovaný dôkaz |
| iný, signál, timeout, zabitie pre pamäť | zlyhanie | odmietnuté |
| 0 s neparsovateľným prvým riadkom | zlyhanie | odmietnuté |

### C2.4 verify: výstup

```json
{"output": [6], "seed": "<64 hex>"}
```

Jeden JSON riadok, exit 0 pri prijatí. Volajúci porovná `output` s výstupom
jobu a prepočíta tiket zo `seed` (AL-7, AL-8).

### C2.5 Limity, ktoré nastavuje volajúci

- `verify` beží ako `prlimit --as=<bajty> -- <bin> verify ...` a po timeoute
  sa zabije. Toy demo: 32 GiB a 900 s. Devnet: TS-12.
- Volajúci prečíta najviac 1 MiB štandardného výstupu a štandardný chybový
  výstup zahodí.
- `prove` v toy chaine timeout nemá, biznis služba ho zabije po timeoute
  (FL-1, hodnota TS-12).
- Pre predstavu (m): jedno dokazovanie 360M zaberie v špičke asi 20 GB pamäte.

### C2.6 Mock dokazovateľ

```text
seed      = sha256("mock/seed", model_id ako UTF-8, tokeny promptu po u32 BE, q, key)
proof.bin = sha256("mock/proof", seed)          32 bajtov, jediný súbor dôkazu
output    = [súčet tokenov promptu ako u32]

prove:  zapíš proof.bin, vypíš {"output":[..],"seed":"<hex>","bytes":32,"seconds":0.0}, exit 0
verify: <dir>/mode obsahuje "hang"     -> nikdy neskončí
                            "exit137"  -> exit 137
                            "garbage"  -> vypíše "not json", exit 0
        proof.bin chýba alebo nemá 32 B              -> exit 2
        proof.bin != sha256("mock/proof", seed)      -> exit 1
        inak vypíš {"output":[..],"seed":"<hex>"}, exit 0
filter modelu: program, ktorého meno začína "mock-", obsluhuje len model
               s id za prefixom a pri jobe iného modelu skončí s exit 2
```

- Deterministický: ten istý job pod tým istým `q` a `key` dá ten istý dôkaz
  aj tiket.
- M1 používa jeden program pod dvoma menami `mock-mock-a` a `mock-mock-b` pre
  modely `mock-a` a `mock-b`.
- Režimy `hang`, `exit137`, `garbage` zlyhajú len pri `verify`. Zlyhanie `prove`
  v testoch spôsobí job iného modelu (exit 2), timeout `prove` stub, ktorý spí
  (C2.7).
- Súčet tokenov musí zostať pod $$2^{32}$$, lebo výstup je u32 (d).

### C2.7 Stub dokazovateľa pre W3

Shell skript podľa C2: jeden variant, ktorého `prove` skončí s exit 2, druhý,
ktorý spí dlhšie než timeout `prove` biznis služby. Vlastník: Nikita Lovkin.

## C3 Zákazník → biznis služba {#c3}

| Endpoint | Metóda | Použitie |
| --- | --- | --- |
| `/v1/jobs` | POST | kúpa jednej inferencie |
| `/v1/jobs/{id}` | GET | stav, odpoveď a dôkaz |
| `/v1/models` | GET | obsluhované modely, cena za job |

```text
POST /v1/jobs
{"customer": "<id zákazníka, typ TS-13>", "model_id": "mock-a", "prompt": [1, 2, 3]}
```

Odpoveď: id jobu (formát TS-13). 429: fronta tohto páru (firma, model) je plná.

`GET /v1/jobs/{id}` po dokončení vráti okrem poľa stavu (meno a hodnoty TS-13):
`output`, súbory dôkazu, `q`, `key`, `parent`, `model_id`, `weights_root`.
S nimi zákazník spustí `verify` programu dokazovateľa sám. Kódovanie súborov
dôkazu v JSON je TS-13.

**Platenie** (Q10, predvolené): predplatený zostatok zákazníka mimo reťazca,
ktorý vedie biznis služba, s cenou za job. Zaťaženie reťazca mincami zostáva na
existujúcich scenároch prevodov. Pri B2B žiadne doručenie zákazníkovi nezávisí
od reťazca a zostatok mimo reťazca to zachová.

## C5 Udalosti {#c5}

Obálka ako dnes: `seq`, `time`, `node_id`, `kind`, `data`. `GET /v1/events`
robí long-poll s `after`, `limit` (predvolene 100, najviac 1000) a `wait_ms`
(najviac 30 000). Odpoveď `{"events": [...], "next": <seq>}`. Kurzor starší
než uchovaný log dostane 410 `cursor_expired`.

| Druh | Polia (JSON mená TS-14) | Poznámka |
| --- | --- | --- |
| `win_received` | model, key, parent, ticket | nové |
| `win_rejected` | model, key, reason | nové |
| `block_accepted` | dnes id, height, miner, tx_count, proof_count; pribudne model, key, ticket, verify ms | zmenené |
| `model_registered` | model, height, live from | nové |
| `model_live` | model, height | nové |
| `lottery_result` | dnes: „won“, keď je blok s dôkazom požiadavky v reťazci uzla | Q1 |

Prehraté tikety sa na reťazec nikdy nedostanú, uzol vidí len výhry. Udalosti
biznis služby (len ak Q4 povie áno, predvolené: nie, len metriky) v tvare logu
uzla na `GET /v1/events` biznis služby:

| Druh | Polia |
| --- | --- |
| `job_done` | company, model, prove ms, customer ok |
| `ticket_drawn` | company, model, parent, result |

## C6 Web API a explorer {#c6}

| View | Nové polia (mená TS-14) |
| --- | --- |
| `blocks` | model, key, ticket, target, proof bytes, verify ms; **nonce z view zmizne** |
| `models` | model, system, cost, blocks, share, live from |
| `companies` | key, wins, reward |
| `lottery` | tickets, wins, stale pre každú firmu (len ak Q4 povie áno) |

Mená podľa existujúcej schémy `api` v pouw-indexer. Views `miner_shares`
a `useful_work` menia význam, lebo hľadanie `nonce` už neexistuje.

## MT-1 Metriky biznis služby {#mt-1}

Prometheus, štítky `company` a `model`, mená sú návrh (finálne TS-20):

```text
pouw_business_requests_total
pouw_business_answers_total
pouw_business_customer_refused_total
pouw_business_queue_depth
pouw_business_prove_seconds                     histogram
pouw_business_customer_verify_seconds           histogram
pouw_business_tickets_total{result="lose|win|stale"}
pouw_business_wins_handed_total
pouw_business_wins_refused_total{reason}
pouw_business_wins_on_chain_total
```

Dve metriky zákazníka počíta zákaznícka strana generátora záťaže.
