---
title: Míľniky a práca
parent: Návrh blockchainu
nav_order: 7
---

# Míľniky, úlohy a otvorené otázky

Každý míľnik končí na devnete a „hotovo“ znamená test, ktorý to dokáže. Testy
`e2e/test_m1.py` až `test_m3.py` budú v pouw-deploy vedľa `e2e/test_devnet.py`
a pobežia cez `./e2e/run.sh <compose projekt>`.

```mermaid
flowchart LR
    D["Dnes: PoW ako Bitcoin,<br/>5 uzlov, blok ~10 s"] --> M1["M1 mock dokazovateľ<br/>tikety, 2 mock modely,<br/>2 biznis služby"]
    M1 --> M2["M2 reálny model ≤ 1B<br/>skutočné dokazovače,<br/>uzly na rôznych strojoch"]
    M2 --> M3["M3 komprimované dôkazy<br/>≤ ~1 MB, ľahký uzol<br/>overí dôkaz sám"]
```

## M1 Mock dokazovateľ end to end

Po `echo yes | scripts/devnet-reset.sh` prejde `pytest e2e/test_m1.py`:

1. Každý blok po genesis nesie model, kľúč firmy a tiket pod cieľom a všetky
   uzly sa zhodnú na tipe.
2. Zákazníci dostali odpovede a dôkazy a každý dôkaz prešiel `verify` zákazníka.
3. Uzol dostal len výhry; počet prijatých výhier sa rovná počtu odovzdaných
   výhier biznis služieb.
4. Ako výhry sú odmietnuté, každá s kódom dôvodu: podvrhnutý tiket, tiket na
   starom rodičovi, výhra modelu, ktorý ešte nie je aktívny, job zlého modelu,
   výhra pod kľúčom, ktorý uzol nedrží. Blok podpísaný iným kľúčom než kľúčom
   tiketu sa odmieta vo vlastnom teste uzla (N2).
5. Model pridaný záznamom registra sa aktivuje o 2 bloky a reorg cez záznam ho
   zahodí (reorg: jeden uzol odpojiť a pripojiť v testovej kópii, alebo test N4).
6. Za 200 blokov bez pridania sleduje podiel blokov každého modelu prácu jeho
   firiem (rýchlosť tiketov × `cost(m)`) v tolerancii TS-21; pri rovnakých
   rýchlostiach a `cost(m)` je to 0,5 ± 0,035 (d).
7. Explorer ukazuje model a tiket každého bloku a stránka podielov oba modely.

Pre predstavu: toy chain s mock dôkazmi prešiel odmietnutia aj pridanie a tri
mock modely s rovnakými frakciami vzali 0,341, 0,327 a 0,333 blokov (m).

## M2 Reálny model najviac 1B

Jedna biznis služba volá skutočný program dokazovateľa, potom druhý model na
druhom dokazovateli. Dôkazy idú z tela bloku vedľa neho. `test_m2.py`:

1. Uzly na **rôznych strojoch** prijímajú skutočné bloky modelu.
2. Päť prípadov manipulácie (zmenený kľúč, starý rodič, tiket nad cieľom,
   prevrátený bajt dôkazu, zlý koreň váh) je na skutočnom bloku odmietnutých.
3. Čas dokazovania, `verify` zákazníka, `verify` uzla a prenosu bloku sa
   zaznamenajú pre každý blok.

Najprv treba Q5, Q7, Q9, Q11. Kandidáti: SmolLM2-360M na stwo (64 tokenov
promptu) a GPT-2 124M na DeepProve (6 tokenov; zkml časť DeepProve má licenciu
len na hodnotenie, Q9). Jedno dokazovanie 360M zaberie v špičke ~20 GB (m),
dokazovací kľúč DeepProve má 9,2 GB (m).

## M3 Komprimované dôkazy

Víťazný dôkaz sa pred vstupom do bloku zmenší. `test_m3.py`: každý víťazný
dôkaz na devnete má najviac ~1 MB a ľahký uzol ho overí sám.

| Čo | Veľkosť | Stav |
| --- | --- | --- |
| 360M, dôkaz na každú vrstvu (stwo) | 157,7 MB | m |
| 360M, spoločný dôkaz všetkých 32 vrstiev | 36,0 MB (4,39× menší) | m |
| spoločný blok 2 vrstiev na reťazci | 12,78 MB, overenie 1,35 až 1,43 s | m |
| GPT-2 124M (DeepProve) | 7,02 MB | m |
| obal SP1 → Groth16 len na uloženie | 356 B, ~0,39 USD za blok na RTX 3090 | d, g, nespustené |
| cieľ | ~1 MB | – |

Tiket zostáva na vnútornom STARK dôkaze, takže Groth16 obal neporušuje DEC-2.

## Zmena po repozitároch

| Repozitár | Zmena |
| --- | --- |
| pouw-node | bloky len z výhier, overené programom overovateľa, hlavička v2, register modelov, cieľ pre každý model |
| pouw-workload | biznis služba; scenáre prevodov zostávajú ako záťaž mincami |
| pouw-indexer | nové polia hlavičky a lotérie, nové druhy udalostí, views podielu modelov a výhier firiem |
| pouw-dashboard | Hasura views, stránky blokov, modelov a firiem; obrazovka ťažby sa zmení na lotériu |
| pouw-deploy | biznis služby v compose, dokazovače v obrazoch, chain spec v2, lotériový dashboard, test každého míľnika |
| pouw-docs | kontrakty C1 až C6 (Q14, predvolené: `contracts/`) |
| dokazovače (Oleksandr) | mock pre M1, skutočné pre M2, kompresia pre M3 |

## Úlohy M1

Vlastníci sú návrh plánu, rozdelenie je D5. Príkazy bežia z koreňa repozitára.

### pouw-node (Ilia Poliak)

| Úloha | Výstup | Hotovo, keď | Závisí od |
| --- | --- | --- | --- |
| **N1** hlavička v2 a polia bloku | hlavička v2 v `pouw-types` (bez `nonce`, s `ticket` a `proof_hash`, `BLOCK_VERSION = 2`), blok s jobom, dôkazom a Ed25519 podpisom, `hash::block_id` nad v2 | `cargo test --all-features -p pouw-types`: assert `SIZE == 224`, borsh round-trip hlavičky a bloku voči TV-5 | DT-2, DT-3, TS-1 až TS-5, TS-19 |
| **N2** pravidlo lotérie v `pouw-consensus` | `q`, tiket a test výhry v tele `pow::check`, cieľ modelu v tele `difficulty::next_target`, práca podľa AL-9 v `work::block_work` | `cargo test --all-features -p pouw-consensus`: TV-1 až TV-3 bajt po bajte ako toy chain; odmietnutia podvrhnutého tiketu, starého rodiča, zlého modelu, neaktívneho modelu, cudzieho podpisovateľa | N1, S2, TS-6, TS-7, TS-9 |
| **N3** volanie overovateľa | worker spúšťa `<bin> verify` ako podproces pod limitmi | `cargo test --all-features -p pouw-node`: režimy `hang`, `exit137`, `garbage` odmietnu blok | S1, TS-12 |
| **N4** register modelov | stav registra, záznam ako podpísaná transakcia namiesto `RegisterCircuit`, aktivácia +2, reorg ho zahodí | test pridania (+1 odmietnuté, +2 prijaté), test reorgu, TV-9 | N1, TS-5, TS-6, TS-8, TS-17, SQ3 |
| **N5** API biznis → uzol (A) | `GET /v1/lottery`, `POST /v1/wins`, `GET /v1/models`, blok zo šablóny `miner.rs` podpísaný kľúčom firmy | `POST` výhry na node-2 → 202 a blok je v `GET /v1/blocks/head` ostatných uzlov; každý prípad bodu 4 M1 → 422 s kódom | N2, N3, C1, TS-9, TS-10, TS-16 |
| **N6** ľahký uzol na v2 | sync a kontrola hlavičiek v2, úložisko hlavičiek v2 | `GET /v1/light/head` == `GET /v1/blocks/head` node-1, `./e2e/run.sh` prejde | N1, N2, Q3 |
| **N7** udalosti a JSON | nové druhy C5, nové polia bloku | záznam behu devnetu dá fixtures pre testy indexera | N5, TS-14 |

### pouw-workload (Nikita Lovkin)

| Úloha | Výstup | Hotovo, keď | Závisí od |
| --- | --- | --- | --- |
| **W1** kostra biznis služby | služba na firmu, konfigurácia (súbor kľúča, modely, dokazovače, URL uzla, sloty), metriky MT-1 | `./gradlew test`; `docker compose up business-a business-b`: `/health` 200, každá číta tip svojho uzla | C1, C3, N5 (dovtedy stub C1.6), TS-10, TS-13 |
| **W2** zákaznícka záťaž | polia SC-1, operácia kúpy inferencie s `verify` zákazníka | scenár 120 s, každá odpoveď overená, metriky ju započítajú | W1, S1, TS-15 |
| **W3** fronta a volanie dokazovateľa | fronta (firma, model) so stropom, sloty, volanie podľa C2 | `./gradlew test`, jeden test na riadok FL-1 | W1, S1, TS-12, TS-15 |
| **W4** tikety a odovzdanie | `q` z tipu pri štarte, tiket zo seedu, porovnanie s cieľom, `POST /v1/wins` len pre výhru, zastarané tikety | `./gradlew test` reprodukuje TV-1 až TV-3; bod 3 M1 platí | W3, N5, S2 |
| **W5** udalosti služby (voliteľné, Q4) | `GET /v1/events` v tvare logu uzla | indexer ho sleduje ako ďalší zdroj | C5, Q4 |

### pouw-indexer (Kostiantyn Cherniakov)

| Úloha | Výstup | Hotovo, keď | Závisí od |
| --- | --- | --- | --- |
| **I1** dekodér hlavičky v2 | čítač blokov na v2 views z `pouw-api`, migrácia so stĺpcami v2 (dnes migrácia 0006 drží `pow_nonce`) | `./pre_push_tests.sh` a ingest fixtures behu v2 | N1, N7, TS-3, TS-19 |
| **I2** tabuľky lotérie | pre blok: model, kľúč, tiket, cieľ, hash a veľkosť dôkazu, čas overenia; tabuľka modelov; výhry podľa kľúča | `./pre_push_tests.sh` s reorg fixture, zahodené bloky a záznam označené | I1 |
| **I3** nové udalosti | ingest druhov C5 zo všetkých uzlov | `SELECT count(*) FROM event_gaps` = 0 po 200 blokoch | N7, TS-14 |
| **I4** views | podiel blokov modelu proti práci, výhry firiem | podiely všetkých modelov dajú spolu 1 a sedia s bodom 6 M1 | I2, TS-14 |

### pouw-dashboard (Vladimir Riazantsev, Yaroslav Marochok)

| Úloha | Výstup | Hotovo, keď | Závisí od |
| --- | --- | --- | --- |
| **V1** nové views v Hasura | metadata, allow-list, kópia `05_api_views.sql`, kontrakt `web-api.graphql` | `pytest hasura/tests` prejde v CI na skutočných migráciách | I4, C6 |
| **V2** seed dáta | falošný reťazec `10_seed` s blokmi v2, dva modely, dve firmy | testy obrazoviek explorera bežia nad nimi | C6 |
| **Y1** stránka bloku | model, kľúč firmy, tiket, cieľ, hash a veľkosť dôkazu, čas overenia, bez `nonce` | `npm run lint` a `npm test` vo `web/` nad V2 | V1, V2 |
| **Y2** stránka modelov | podiel blokov proti práci, aktivačná výška, bloky, graf podľa výšky | ukazuje oba mock modely M1 | V1 |
| **Y3** stránka firiem | výhry a odmena podľa kľúča; obrazovka ťažby → lotéria | ukazuje obe firmy M1 | V1 |

### pouw-deploy a koordinácia (Nazar Meredov)

| Úloha | Výstup | Hotovo, keď | Závisí od |
| --- | --- | --- | --- |
| **D1** kontrakty najprv | C1 až C6 ako schválené PR | každý kontrakt má vlastníka a je zlúčený | Q14, S3 |
| **D2** devnet pre M1 | `business-a`, `business-b` v compose, mock v obrazoch, chain spec v2, súbory kľúčov | po `devnet-reset` má hlava reťazca nové polia C6 a tiket pod cieľom | N1 až N5, W1 až W4, S1, TS-8, TS-11, TS-16 |
| **D3** monitoring | scrape biznis služieb, lotériový dashboard | dashboard ukazuje tikety a výhry oboch firiem | MT-1 |
| **D4** test míľnika | `e2e/test_m1.py`, nočný Jenkins | nočný beh zelený | D2 |
| **D5** rozdelenie | rozdelenie úloh a poradie revízií kontraktov | každá úloha má vlastníka v issue | – |

### Dokazovače (Oleksandr Babak)

| Úloha | Výstup | Hotovo, keď | Závisí od |
| --- | --- | --- | --- |
| **S1** mock dokazovateľ | program C2.6 v tímovom repozitári, v obrazoch | 8 CLI testov prejde v CI | C2 |
| **S2** testovacie vektory | TV-1 až TV-10 | N2 a W4 ich čítajú v testoch | Q13, TS-18 |
| **S3** text kontraktu C2 | kontrakt dokazovateľa v pouw-docs | zlúčené pod D1 | – |
| **S4** revízie | N2, N3, W4 (dotýkajú sa lotérie) | – | – |

### Prvé kroky

| Člen | Prvý krok | Potom |
| --- | --- | --- |
| Ilia | N1, typ hlavičky v2 a borsh round-trip test | N2 nad vektormi S2 |
| Nikita | stub uzla C1.6 | W1 s `/health` a čítaním tipu |
| Kostiantyn | I1 nad ručne vyrobenou fixture | migrácia I2 |
| Vladimir | V2, seed dáta s blokmi v2 | V1 čaká na I4 |
| Yaroslav | Y1 nad seedom V2 | Y2 |
| Nazar | D1 a D5 | D2 s mock dokazovateľom v obrazoch |
| Oleksandr | S1 a S3 | S2 |

## Testovacie vektory

Vyrába ich S2; tu je len, čo musia obsahovať, nikdy hodnota. Formát a miesto TS-18.

| Vektor | Obsah |
| --- | --- |
| TV-1 `q` | `parent`, `key` → `q`; aspoň genesis rodič toy chainu (nuly), nenulový rodič, kľúče firiem node-2 a node-3 |
| TV-2 tiket | `q`, `key`, `seed` → tiket; aspoň jeden pre každý riadok TV-1 a dva seedy pod tým istým `q` a `key` |
| TV-3 test výhry | (tiket, cieľ) → výsledok; tiket rovný cieľu (prehra), o jedna menší (výhra), dva páry líšiace sa len v prvom alebo len v poslednom bajte (odhalia little-endian porovnanie) |
| TV-4 mock | pre pevný job, `q`, `key`: presný riadok `prove`, bajty `proof.bin`, riadok `verify`, exit kód každého režimu, zlého a chýbajúceho `proof.bin` a jobu iného modelu |
| TV-5 hlavička v2 | hodnoty polí, 224 bajtov hex, id bloku; jeden borsh blok v2 s mock dôkazom |
| TV-6 podpis bloku | seed tajného kľúča, bajty hlavičky, podpísané bajty, podpis; jeden prípad s iným kľúčom než `miner` (odmietnuté) |
| TV-7 cieľ modelu | ASERT časť existuje (`crates/pouw-consensus/testdata/aserti3-2d/run01` až `run11`); doplniť prípady (T, F_s, cost(m), cost(ref_s)) → `target_m` vrátane orezania na limit a na 1 |
| TV-8 práca bloku | ciele a ich práca podľa AL-9 vrátane cieľa $$2^{256} - 1$$ (práca 1) a 0 (saturácia) |
| TV-9 pridanie modelu | ciele ostatných modelov pred a po pridaní (nezmenené), aktivačná výška, odmietnutý záznam pre každé pravidlo AL-5 |
| TV-10 výhry | platné telo `POST /v1/wins` pre každý mock model a telo pre každý kód C1.4 |

## Otvorené otázky

### Pre vedúceho (menia špecifikáciu)

| Id | Otázka | Mení |
| --- | --- | --- |
| SQ1 | dĺžka bloku: 10 s devnetu alebo 600 s; overenie bloku 360M trvá 6 až 8 s (m) | DT-6, AL-6, Q11 |
| SQ2 | význam „pevných frakcií“: zmrazený faktor, pevný podiel blokov, alebo pevný podiel práce | AL-4, AL-9, DT-6 |
| SQ3 | kto smie pridať model alebo dôkazový systém: záznam v bloku, alebo vydanie uzla s aktivačnou výškou | AL-5, N4 |
| SQ4 | ako dlho držať víťazné dôkazy: všetky, alebo okno s orezávaním | M2 |
| SQ5 | smú ľahké uzly dôverovať plným uzlom vo víťazný dôkaz, kým nie sú komprimované dôkazy | N6, M3 |
| SQ6 | M2: najprv jeden model, alebo hneď dva na dvoch dokazovačoch | M2 |

### Pre tím a Oleksandra (s predvolenou odpoveďou)

| Id | Otázka | Predvolené | Blokuje |
| --- | --- | --- | --- |
| Q1 | cesta `ProofRequest`, Groth16 stub a buckety: ponechať alebo odstrániť | v M1 nemeniť | N6, rozsah N1 |
| Q2 | biznis služba ako vlastný proces alebo v procese uzla | vlastný proces | W1, N5 |
| Q3 | čo ľahký uzol kontroluje pri registri v telách blokov | zatiaľ nič | N6 |
| Q4 | udalosti biznis služieb pre indexer | nie, len metriky | W5, I3 |
| Q5 | prenos súborov dôkazu v M2 | – | M2 |
| Q6 | jazyk a repozitár biznis služby | Java v pouw-workload | W1 |
| Q7 | stroje pre M2 (~20 GB na jedno dokazovanie) | – | M2 |
| Q8 | kľúč tiketu: `miner` alebo vlastné pole | `miner` | DT-2, N1 |
| Q9 | smie adaptér DeepProve (licencia len na hodnotenie) do tímových repozitárov | – | M2 |
| Q10 | platenie: predplatený zostatok mimo reťazca alebo prevod na reťazci | mimo reťazca | W2, C3 |
| Q11 | zastarané tikety v M2: dlhší blok, okno rodičov, alebo oboje | – | M2 |
| Q12 | odovzdanie variant A alebo B | A | C1, N5 |
| Q13 | doménové reťazce `q` a tiketu | ponechať `pouw-poc/...` | S2, N2, W4 |
| Q14 | kde žijú kontrakty | pouw-docs `contracts/` | D1 |
| Q15 | odovzdať výhru pred `verify` zákazníka, alebo čakať na verdikt | nečakať | W4, C3 |
| Q16 | podpis bloku vedľa hlavičky alebo v nej | vedľa | DT-2, DT-3, N1 |

## Hodnoty na doplnenie {#hodnoty-na-doplnenie}

Všetky blokujú M1 okrem TS-20.

| Id | Čo doplniť | Blokuje |
| --- | --- | --- |
| TS-1 | doménový reťazec id bloku v2 | N1, TV-5 |
| TS-2 | čo hashuje `proof_hash` (toy: meno + obsah súborov, zoradené) | N1, N2, N5 |
| TS-3 | borsh rozloženie bloku v2 | N1, I1 |
| TS-4 | bajty a doména podpisu bloku | N1, N2, N5 |
| TS-5 | číslovanie indexu modelu v `system_id` | N1, N4, I1 |
| TS-6 | vzorec `cost(m)`, celočíselná podoba `cost(m)`, $$F_s$$, súčinu a faktora práce | N2, N4 |
| TS-7 | kotva ASERT vo v2 | N2 |
| TS-8 | polia chain specu v2 a hodnoty devnetu (limit, prvý cieľ, register, oneskorenie) | N4, D2 |
| TS-9 | ďalšie kódy dôvodov (výstup, podpisovateľ, register, `block_rejected`) | N2, N5 |
| TS-10 | textové tvary id a kľúčov v C1, C3, C5, C6, pole odpovede 202, tvar zoznamu modelov | N5, W1, W4 |
| TS-11 | korene váh a hashe overovateľov `mock-a`, `mock-b`, tretieho mock modelu | D2, bod 5 M1 |
| TS-12 | timeout `prove`, limit pamäte a timeout `verify` na devnete | W3, N3 |
| TS-13 | C3: formát id jobu, stavy, typ zákazníka, jednotka ceny, kódovanie súborov | W1, W2 |
| TS-14 | JSON mená a jednotky C5, mená views C6 | N7, I3, I4, V1 |
| TS-15 | `prove_delay_ms`, `queue_cap`, `price_per_job`, sloty na firmu | W2, W3 |
| TS-16 | ako uzol dostane tajný kľúč firmy | N5, D2 |
| TS-17 | transakcia záznamu modelu: rozloženie, poplatok, podpisovateľ, povolené `model_id` | N4 |
| TS-18 | formát a miesto súborov vektorov | S2 |
| TS-19 | či hlavičky v1 zostanú čitateľné vedľa v2 | N1, I1 |
| TS-20 | finálne mená metrík | D3 |
| TS-21 | tolerancia bodu 6 M1 | D4 |
