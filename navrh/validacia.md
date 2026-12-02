---
title: Validácia a register
parent: Návrh blockchainu
nav_order: 4
---

# Validácia výhier, blokov a register modelov

Zásada všade: **lacné kontroly najprv, program overovateľa ako posledný.**
Prvá kontrola, ktorá zlyhá, určí odpoveď.

## AL-7 Kontrola výhry, ktorú poslala biznis služba (variant A)

Biznis služba pošle výhru na uzol svojej firmy (`POST /v1/wins`,
[C1.2](rozhrania.md#c1-2)). Uzol ju skontroluje v tomto poradí:

| # | Kontrola | Pri zlyhaní |
| --- | --- | --- |
| 1 | telo sa dá dekódovať | 400 `malformed` |
| 2 | `parent` == tip uzla | `stale_parent` |
| 3 | `model_id` je v registri na tipe | `unknown_model` |
| 4 | model je aktívny pre potomka tipu (AL-5) | `model_not_live` |
| 5 | `weights_root` == koreň v zázname registra | `wrong_weights_root` |
| 6 | uzol drží tajný kľúč ku `key` | `key_not_held` |
| 7 | `ticket(q(parent, key), key, nárokovaný seed)` == nárokovaný tiket | `ticket_mismatch` |
| 8 | `wins(nárokovaný tiket, target_m na tipe)` | `ticket_over_target` |
| 9 | program overovateľa prijme dôkaz (C2.4, limity C2.5) | `invalid_proof` |
| 10 | výstup overovateľa == nárokovaný výstup | kód doplniť (TS-9) |
| 11 | `ticket(q, key, seed overovateľa)` == nárokovaný tiket | `ticket_mismatch` |
| 12 | postaví blok kódom šablóny (dnešný kandidát v `miner.rs`), podpíše kľúčom firmy, gossip | 202 s id bloku |

Každé odmietnutie: HTTP 422 s telom CV-9 (návrh). Kroky 7 a 8 sú lacné a idú
pred drahým overením, krok 11 potom potvrdí, že seed nebol vymyslený.

## AL-8 Kontrola bloku

### Ako to robí toy chain (`poc-chain`: `node_verify`, potom `check_body`)

| # | Kontrola | Hláška |
| --- | --- | --- |
| 1 | `header.parent` == tip | parent is not the tip |
| 2 | `header.height` == výška tipu + 1 | wrong height |
| 3 | `registry[model_id]` == `header.weights_root` a `job.weights_root` == `header.weights_root` | weights root not in registry |
| 4 | `job.model_id` == `header.model_id` a `prompt_hash(job)` == `header.prompt_hash` | job does not match header |
| 5 | hash súborov dôkazu == `header.proof_hash` | proof hash mismatch |
| 6 | `q = q(header.parent, header.key)`, `verify(job, q, key, súbory)` prijme | proof refused: dôvod |
| 7 | výstup overovateľa == `header.output` | output differs from verifier output |
| 8 | `ticket(q, key, seed overovateľa)` == `header.ticket` | ticket differs from the one recomputed |
| 9 | `wins(header.ticket, target)` | ticket over target |

Sieťový simulátor (`poc-net`) pridáva pred tieto kontroly lacné kontroly
v tomto poradí: podpisovateľ bloku == kľúč tiketu (len s prepínačom `SIGP=1`,
predvolene vypnutý), rodič už overený, výška, záznam v registri a model aktívny,
časová pečiatka nie za čas príchodu + budúci limit, časová pečiatka nad
mediánom posledných 11 predkov, tiket prepočítaný z nárokovaného seedu, rodič
v povolenom okne (predvolene 1: len samotný rodič) a tiket v okne ešte
nepoužitý, tiket pod cieľom. Potom overenie dôkazu.

### Návrh pre tímový uzol, na dnešných fázach validácie

```mermaid
flowchart LR
    A[precheck] --> B[hlavička voči rodičovi] --> C[telo bez stavu] --> D["verify-work<br/>(worker, fronta 16 blokov)"] --> E[prechod stavu]
```

| Fáza dnešného uzla | Kontroly v2 (návrh) |
| --- | --- |
| precheck | limit veľkosti, borsh dekódovanie, `version == 2`, podpis bloku kľúčom `header.miner` (Q16, TS-4), `tx_root`, podpisy transakcií, druhy, chain id, limity |
| hlavička voči rodičovi | chain id, výška, rodič, pravidlá časovej pečiatky ako dnes, model `system_id` je aktívny (AL-5), `header.target == target_m(parent)` (AL-4), `wins(header.ticket, header.target)` |
| telo bez stavu | model jobu je model registra pre `system_id`, `job.weights_root` sa rovná záznamu, `proof_hash` sedí s dôkazom (TS-2), limity záznamov a veľkosti |
| verify-work | `q = q(parent, miner)`, program overovateľa pod limitmi (C2.5), výstup == `job.output`, `ticket(q, miner, seed) == header.ticket` |
| prechod stavu | dnešné pravidlá, aplikovanie záznamov registra (AL-5), dotácia + poplatky pre `header.miner` |

Kódy dôvodov udalosti `block_rejected` pre tieto kontroly sú TS-9.

### Spustenie overovateľa (N3)

Uzol spúšťa `<bin> verify` ako **podproces** pod limitom pamäte a časovým
limitom (C2.5). Čokoľvek iné než exit 0 s jedným parsovateľným JSON riadkom
odmietne blok: iný exit kód, signál, timeout, zabitie pre pamäť aj nezmyselný
výstup. Toy chain používa `prlimit --as=32GiB` a 900 s; hodnoty pre devnet sú
TS-12. Dnes uzol drží vo fronte na overenie najviac 16 blokov. Pri overení
uzol uprednostní prijatý blok pred vlastným dokazovaním.

Namerané (m, jeden notebook, CPU): overenie bloku 360M asi 6 až 8 s na uzol
(raz 29,9 s pod tlakom pamäte), bloku GPT-2 2,3 až 2,5 s.

## AL-5 Pridanie modelu do registra

```text
entry = {model_id, weights_root, verifier_hash, system_id, cost inputs}   (DT-5)
blok B vo výške h nesie záznam, P je rodič B:
  model_id už je v registri P               -> odmietni "model already registered"
  system_id nie je systém chain specu       -> odmietni "bad entry"
  vstupy ceny nie sú platné pre cost(m) s   -> odmietni "bad entry"       (TS-6)
register B (a každého bloku nad ním):
  pridaj záznam, live_from = h + 2
  žiadny iný model sa nemení: každý cieľ ide z vlastného cost(m)  (AL-4)
model m je aktívny pre potomka P  <=>  m je v registri P a live_from_m <= P.height + 1
blok modelu, ktorý nie je aktívny        -> odmietni "model not live"
```

Príklad: záznam je v bloku výšky 100, `live_from = 102`. Blok modelu vo výške
101 je odmietnutý, vo výške 102 prijatý.

- **Register je pre každú vetvu zvlášť.** Reorg cez blok B zahodí záznam aj
  bloky toho modelu nad bodom rozvetvenia.
- Nový **dôkazový systém** sa týmto záznamom nepridáva. Jeho frakcia je
  z genesis (DEC-4); ako sa pridá neskôr, je SQ3.
- Toy chain odmieta záznam modelu, ktorý jeho konfigurácia nepozná. Či tímový
  uzol povolí ľubovoľný reťazec `model_id`, je TS-17.
- **M1 (návrh):** záznam je podpísaná transakcia namiesto dnešného
  `RegisterCircuit`. Kto smie pridať model alebo systém, je SQ3. Rozloženie,
  poplatok a pravidlo podpisovateľa sú TS-17.
- Oneskorenie 2 bloky je predvolené v toy chaine. Či je to konštanta protokolu
  alebo pole chain specu, je TS-8.
- V toy chaine záznam nesie frakciu $$f$$ a deklarovaný čas dokazovania $$c$$,
  nový model dostane faktor $$f \cdot c$$ a frakcie ostatných sa vynásobia
  $$(1 - f)$$. V tímovom uzle sa nič nepreškáluje (TV-9 to testuje).

### Ľahký uzol a register (Q3)

Ľahký uzol drží len hlavičky. Ak pridanie modelu žije v telách blokov, ľahký
uzol nevie vypočítať cieľ modelu (d). Možnosti: hlavička nesie hash registra,
alebo ľahký uzol stiahne záznamy registra s dôkazmi zaradenia pod `tx_root`
(ako to už robí pre joby dôkazov). Odpoveď zatiaľ nie je. Kým nie sú
komprimované dôkazy (M3), ľahký uzol víťazný dôkaz sám neoverí a dôveruje
plným uzlom (SQ5).

## Kódy dôvodov odmietnutej výhry (C1.4) {#kody-dovodov}

| Kód | Odmietnuté, lebo (krok AL-7) |
| --- | --- |
| `stale_parent` | rodič výhry nie je tip uzla (2) |
| `unknown_model` | `model_id` nie je v registri (3) |
| `model_not_live` | model je zaregistrovaný, ešte nie aktívny (4) |
| `wrong_weights_root` | `weights_root` sa líši od záznamu (5) |
| `key_not_held` | uzol nedrží tajný kľúč ku `key` (6) |
| `ticket_mismatch` | nárokovaný tiket sa líši od prepočítaného (7, 11) |
| `ticket_over_target` | tiket nevyhráva voči cieľu modelu (8) |
| `invalid_proof` | program overovateľa neprijal (9) |

Kódy v štýle dnešného uzla (`bad_signature`, `bad_nonce`, `invalid_proof`, …).
Doplniť (TS-9): nesúlad výstupu (krok 10), nesúlad podpisovateľa, chyby
záznamu registra a kódy `block_rejected` vo v2.

## Odmietnutia, ktoré musia testy pokryť

Toy chain ich overil na skutočnom bloku každého modelu (m): zmenený kľúč, starý
rodič, tiket nad cieľom, prevrátený bajt dôkazu, zlý koreň váh, model pod
aktivačnou výškou a pozmenený slot spoločného dôkazu. V M1 (bod 4) ich test
posiela ako výhry na uzol a čaká konkrétny kód; blok podpísaný iným kľúčom než
kľúčom tiketu sa testuje vo vlastnom teste uzla (N2), lebo devnet podvrhnutý
blok nevie rozoslať.
