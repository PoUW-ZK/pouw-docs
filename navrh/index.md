---
title: Návrh blockchainu
nav_order: 4
has_children: true
---

# Návrh blockchainu: B2B lotéria pre LLM inferenciu

Táto sekcia opisuje, **ako vyzerá cieľový blockchain** PoUW-ZK: jeho časti,
vzorce, dátové štruktúry, rozhrania a poradie implementácie. Je napísaná pre
vývojára, ktorý podľa nej bude programovať. Vychádza z dvoch materiálov
v priečinku [`ref/`](https://github.com/PoUW-ZK/pouw-docs/tree/main/ref):

- *B2B lottery for LLM inference* (prezentácia pre vedúceho, 2026-11-30),
- *B2B lottery for LLM inference: design, node migration, team work*
  (plán Oleksandra Babaka z 2026-11-26, 34 strán, časť II je špecifikácia).

Identifikátory ako **DEC-1**, **AL-4**, **C2.3**, **TS-6** alebo **Q8** sú tie
isté ako v pláne, aby sa dali dohľadať v PDF (`pdftotext -layout`).

## Stránky sekcie

| Stránka | Obsah |
| --- | --- |
| [Lotéria](loteria.md) | výzva `q`, tiket, test výhry, pravdepodobnosti, zastarané tikety |
| [Obtiažnosť a viac modelov](obtiaznost.md) | ASERT, cieľ pre každý model, `cost(m)`, frakcie, váha bloku |
| [Dátové štruktúry](data.md) | hlavička v1 a v2, blok, job, register modelov, chain spec, konvencie |
| [Validácia a register](validacia.md) | kontrola výhry, kontrola bloku, pridanie modelu, kódy dôvodov |
| [Rozhrania](rozhrania.md) | biznis → uzol, program dokazovateľa, zákazník → biznis, udalosti, API |
| [Biznis služba](biznis-sluzba.md) | jeden job, jeden ťah; fronta, zlyhania, metriky, útočníci |
| [Míľniky a práca](milniky.md) | M1 až M3, úlohy podľa repozitárov, testovacie vektory, otvorené otázky |

## Stav návrhu

Návrh **ešte nie je celý schválený**. Každá časť má jeden z týchto stavov:

| Stav | Význam |
| --- | --- |
| **rozhodnuté** | rozhodol vedúci alebo Oleksandr, alebo kód dnešného uzla, ktorý zostáva |
| **návrh** | položka plánu, tím ani vedúci ju ešte neodsúhlasili |
| **otvorené** | čaká na odpoveď; uvedená je otázka a predvolená odpoveď |
| **doplniť (TS-n)** | hodnotu ani formát zatiaľ nikto neurčil |

{: .warning }
Hodnotu označenú **doplniť** si nikdy nevymýšľaj. Opýtaj sa vlastníka úlohy
alebo nechaj v kóde označený zástupný symbol, na ktorom test zlyhá. Všetky
takéto hodnoty sú v zozname [TS-1 až TS-21](milniky.md#hodnoty-na-doplnenie).

Čísla majú značky ako v pláne: **m** namerané, **d** odvodené výpočtom,
**g** odhad, **v** údaj výrobcu alebo článku. Číslo bez značky je konštanta
z kódu alebo konfigurácie.

## Problém

V Bitcoine ťažiari menia `nonce` v hlavičke, kým SHA-256 hlavičky nie je pod
cieľom (target). Bezpečnosť siete stojí na cene tohto hľadania, no samotné
hashe nemajú mimo reťazca žiadnu hodnotu (podľa Cambridge CCAF asi 190 TWh
elektriny ročne, v). **Proof of Useful Work** chce rovnakú bezpečnosť z práce,
ktorú niekto potrebuje aj tak, v našom prípade z odpovedí jazykových modelov.

## Myšlienka

Firmy, ktoré poskytujú LLM inferenciu, dokazujú každú odpoveď svojim zákazníkom
**overiteľným dôkazom inferencie** (verifiable inference proof): certifikát, že
daný model s danými váhami vytvoril danú odpoveď. Overiť ho dá bez váh modelu.

**Každý taký dôkaz je zároveň jeden tiket do lotérie.**

```mermaid
flowchart LR
    Z[Zákazník] -- prompt --> F["Firma: spustí LLM,<br/>dokáže odpoveď s väzbou na q"]
    F -- "odpoveď + dôkaz π" --> Z
    F --> T["tiket = H(q, kľúč, seed z π)"]
    T --> D{"tiket < cieľ modelu?"}
    D -- "nie (takmer vždy)" --> N[nič ďalšie; dôkaz zostáva zákazníkovi]
    D -- "áno (zriedka)" --> B["blok: hlavička + víťazný dôkaz<br/>všetky uzly ho overia, firma dostane odmenu"]
```

- **Prehratý tiket** nestojí nič navyše: dôkaz zákazník potreboval tak či tak
  a na reťazec sa nikdy nedostane.
- **Vyhratý tiket**: firma dá tento jediný dôkaz do ďalšieho bloku, uzly ho
  overia voči koreňu váh (weights root) a firma dostane odmenu za blok.

### Prečo B2B a nie B2C

| | B2C (práca outsourcovaná sieti) | B2B (práca zostáva vo firme) |
| --- | --- | --- |
| požiadavky | rozosielajú sa všetkým ťažiarom | nikdy sa nerozosielajú |
| výpočet | tú istú požiadavku počíta veľa ťažiarov | každá požiadavka sa počíta raz, pre skutočného zákazníka |
| odpad | práca porazených je zbytočná | zverejní sa len víťazný dôkaz |

Dnešný `ProofRequest` v pouw-node má tvar B2C (požiadavka je transakcia,
dokáže ju ktorýkoľvek ťažiar). Cieľom je B2B.

## Rozhodnutia, na ktorých stojí všetko ostatné

**DEC-1 B2B mimo reťazca** (rozhodnuté, vedúci 2026-10-26).
Firma dokazuje inferenciu pre vlastných zákazníkov a doručuje odpovede
a dôkazy mimo reťazca. Každý hotový dôkaz je jeden tiket. Na uzol a do bloku
sa dostane len víťazný dôkaz aj so svojím jobom. Požiadavky zákazníkov sa
nikdy nedostanú na reťazec ani do mempoolu.

**DEC-2 Žiadne tikety z Groth16** (rozhodnuté, vedúci 2026-10-26).
Groth16 dôkaz sa dá lacno prerandomizovať (asi 1,3 ms, m) na iný platný dôkaz
toho istého tvrdenia. Tiket z jeho bajtov by sa tak dal ťahať znova bez novej
práce (grinding). Groth16 backend dnešného uzla v lotérii nehrá žiadnu úlohu.

**DEC-3 Jeden dôkaz v bloku** (rozhodnuté, 2026-10-30).
Blok nesie presne jeden víťazný dôkaz a jedno pole tiketu. Dnešný uzol to už
vynucuje (`MAX_PROOFS_PER_BLOCK = 1`).

**DEC-4 Frakcie obtiažnosti pevné od začiatku, len medzi dôkazovými systémami**
(rozhodnuté 2026-11-02 a 2026-11-26, výklad otvorený).
Frakcie sa nastavia v genesis a na reťazci sa nevyvažujú. Platia **len medzi
dôkazovými systémami** (napríklad stwo, DeepProve), nikdy medzi modelmi:

> Why should we fraction models? Isn't it easy to compare difficulties?
> Fractions were only allowed for algorithms! (Oleksandr, 2026-11-26)

Modely v rámci jedného systému sa porovnávajú verejným vzorcom ceny
`cost(m)`, pozri [Obtiažnosť](obtiaznost.md).

### Čistí ťažiari

Čistý ťažiar (pure miner) dokazuje bez zákazníka, len pre odmenu. Úplne sa
vylúčiť nedá. Oleksandr pripúšťa podiel asi 3 % (odhad bez podkladu), užitočná
práca je potom asi 97 % (d). Cieľ: podiel čistých ťažiarov držať malý.

## Ako to vyzerá dnes a kam ideme

**Dnes** (pouw-node, `main`): reťazec ako Bitcoin. Ťažiar hľadá `nonce`, kým
SHA-256 168-bajtovej hlavičky nie je nad cieľom, obtiažnosť riadi ASERT, blok
každých asi 10 s. Účty a podpísané prevody, mempool podľa poplatku, odmena
(dotácia + poplatky) ťažiarovi, gossip a sync cez libp2p. Okolo uzla indexer,
PostgreSQL, Hasura, explorer, Grafana. Devnet má **5 ťažiacich uzlov**
a ľahký uzol. Dôkazy v blokoch zatiaľ nie sú.

**Cieľ**: hľadanie `nonce` zmizne. Uzol firmy premení každý hotový dôkaz
zákazníka na tiket a tiket pod cieľom svojho modelu vytvorí blok.

```mermaid
flowchart TB
    subgraph firma["Hostiteľ firmy"]
        BS["biznis služba (pouw-workload)<br/>fronta, dokazovateľ, tiket"]
        P["program dokazovateľa<br/>(samostatný proces)"]
        UN["uzol firmy (pouw-node)<br/>overí výhru, postaví a podpíše blok"]
        BS -- "prove / verify (C2)" --> P
        BS -- "POST /v1/wins (C1)" --> UN
    end
    ZK["zákazníci (generátor záťaže)"] -- "jobs (C3)" --> BS
    UN -- "gossip blokov" --> OU["ostatné plné uzly<br/>rovnaké kontroly, programy overovateľov"]
    OU --> LN["ľahké uzly<br/>hlavičky, cieľ pre každý model"]
    UN -- "bloky, udalosti" --> IX["indexer → PostgreSQL → Hasura → explorer"]
```

| Zostáva | Mení sa | Nové |
| --- | --- | --- |
| účty, podpísané prevody, nonce účtov, poplatky, mempool | hlavička: `nonce` preč, `system_id` = model | tiket, hash dôkazu, podpis bloku |
| odmena = dotácia + poplatky pre `header.miner` | ťaženie: žiadne SHA-256 hľadanie | jeden ťah za jeden dôkaz |
| gossip a sync cez libp2p, úložisko, log udalostí, REST | cieľ: jeden pre každý model | `cost(m)`, frakcia systému |
| ASERT, „najviac práce vyhráva, pri zhode zostáva tip“ | váha bloku podľa modelu | register modelov, aktivácia o 2 bloky |
| `pouw-consensus` zostáva čisté funkcie | dokazovateľ je samostatný program | overenie pod limitmi pamäte a času |

## Pojmy

| Pojem | Význam |
| --- | --- |
| uzol (node) | program, ktorý drží reťazec, kontroluje bloky a komunikuje s ostatnými uzlami |
| hlavička, telo | pevná prvá časť bloku, ktorú číta každý uzol aj ľahký uzol; zvyšok bloku |
| model | jazykový model s pevnými váhami, v M2 najviac 1 miliarda parametrov |
| dôkazový systém | matematika a softvér dokazovateľa (stwo, DeepProve, mock) |
| dôkaz, dokazovateľ, overovateľ | certifikát, že model vytvoril odpoveď; program, ktorý ho vyrobí; program, ktorý ho skontroluje |
| koreň váh (weights root) | hash, ktorý zaväzuje váhy modelu; uzly a zákazníci overujú voči nemu, váhy nepotrebujú |
| kľúč firmy | 32 bajtov, verejný Ed25519 kľúč firmy (návrh, Q8) |
| rodič (parent) | id bloku, na ktorom firma stavia: tip v čase štartu jobu |
| `q` | výzva z rodiča a kľúča firmy, zapečená do dôkazu |
| seed | hodnota, ktorú overovateľ odvodí zvnútra dôkazu; dokazovateľ ju vypíše, uzol ju prepočíta |
| tiket | 256-bitové číslo vypočítané raz z hotového dôkazu |
| cieľ (target) | číslo, pod ktorým musí tiket byť, aby vyhral; menší cieľ = vzácnejšie výhry; každý model má svoj |
| výhra | dôkaz, ktorého tiket je pod cieľom jeho modelu; len výhra ide na uzol |
| re-draw (grinding) | nový tiket bez novej užitočnej práce |
| frakcia | zamýšľaný podiel dôkazového systému, pevný od genesis |
| `cost(m)` | pevný verejný vzorec tvaru modelu pre jeho dokazovateľa |
| ASERT | pravidlo obtiažnosti z Bitcoin Cash, posúva cieľ podľa času od pevného kotvového bloku |
| biznis služba | program, ktorý hrá jednu firmu: prijíma joby, volá dokazovateľa, ťahá tikety |
| program dokazovateľa | jeden spustiteľný súbor pre model s príkazmi `prove` a `verify` (C2) |
| mock dokazovateľ | program dokazovateľa bez kryptografie, odpovedá v milisekundách |
| spoločný dôkaz (joint proof) | jeden dôkaz pre všetky vrstvy modelu namiesto jedného na vrstvu |
| toy chain | Oleksandrov prototyp na jednom stroji (`poc-chain`, `poc-net`), väčšina návrhov pochádza z neho |
