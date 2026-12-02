---
title: Dátové štruktúry
parent: Návrh blockchainu
nav_order: 3
---

# Dátové štruktúry a konvencie

## Konvencie

**CV-1 Hash** (rozhodnuté). SHA-256 všade. `sha256(a, b, c)` znamená SHA-256 nad
prostým zreťazením častí, bez oddeľovača a bez dĺžky. Doménový reťazec sú
jeho ASCII bajty bez ukončovacieho znaku.

**CV-2 Doménové reťazce**

| Reťazec | Použitie | Stav |
| --- | --- | --- |
| `pouw-zk/tx-sig/v1` | prefix bajtov, ktoré pokrýva podpis transakcie | rozhodnuté |
| `pouw-zk/header/v1` | prefix id bloku pre hlavičku v1 | rozhodnuté pre v1 |
| `pouw-zk/genesis-alloc/v1` | list genesis alokácie | rozhodnuté |
| bajty `0x00`, `0x01`, `0x02` | Merkle list, vnútorný uzol, viazaný koreň s počtom listov | rozhodnuté |
| `pouw-zk/eta/v1`, `pouw-zk/mask/v1` | cesta `ProofRequest` | otvorené, Q1 |
| `pouw-poc/q` | výzva `q` (AL-1) | návrh, Q13 |
| `pouw-poc/ticket` | tiket (AL-2) | návrh, Q13 |
| `mock/seed`, `mock/proof` | mock dokazovateľ (C2.6) | návrh, S1 |
| doplniť (TS-1) | id bloku hlavičky v2 | doplniť |
| doplniť (TS-4) | podpis bloku | doplniť |

**CV-3 Poradie bajtov**

- Hlavička (v1 aj v2): celé čísla **little-endian**, hashe a kľúče ako surové
  bajty, cieľ ako 256-bitové číslo bez znamienka **big-endian**.
- Tiket a cieľ sa porovnávajú ako 256-bitové big-endian čísla (= lexikografické
  poradie 32 bajtov).
- Hashe toy chainu: celé čísla big-endian (u64 výška), zoznam tokenov ako každé
  u32 big-endian za sebou.
- Do `q` a tiketu vstupujú len 32-bajtové hodnoty, poradie bajtov celých čísel
  tam nevzniká (d).

**CV-4 Binárne kódovanie** (rozhodnuté). Bloky a transakcie sú borsh. Borsh
kódovanie hlavičky je presne jej pevné surové rozloženie. Vektor a reťazec
v borsh majú pred položkami alebo UTF-8 bajtmi dĺžku u32 little-endian.

**CV-5 Textové tvary v JSON**

- Dnešný uzol: id bloku `blk:<64 hex>`, transakcia `tx:<64 hex>`, adresa
  `addr:<64 hex>`, obvod `circ:<64 hex>`, hash dôkazu `proof:<64 hex>`. Cieľ
  a ostatné 32-bajtové hashe: 64 malých hex znakov bez prefixu. Bajtové reťazce:
  base64.
- Program dokazovateľa (C2): `q`, `key`, `seed`, `weights_root` ako 64 hex znakov
  bez prefixu.
- Nové kontrakty C1, C3, C5, C6: textový tvar id blokov a kľúčov firiem je
  **TS-10**. Kandidát: tvary dnešného uzla.

**CV-6 Hex.** Zapisovatelia píšu malé písmená, čitatelia toy chainu prijímajú
obe. 64 hex znakov = 32 bajtov.

**CV-7 Jednotky.** Časové pečiatky u64 Unix sekundy, výšky u64 (genesis = 0).
Trvania v milisekundách v udalostiach (`prove_ms`), v sekundách (float) v poli
`seconds` dokazovateľa. Sumy u64 v najmenšej jednotke mince. kB a MB sú $$10^3$$
a $$10^6$$ B, KiB, MiB, GiB sú $$2^{10}$$, $$2^{20}$$, $$2^{30}$$ B. Frakcie sú
reálne čísla v $$(0, 1)$$ so súčtom 1 cez dôkazové systémy; ich kódovanie
v uzle je TS-6.

**CV-8 Kľúče a podpisy.** Ed25519. Podpis transakcie pokrýva
`"pouw-zk/tx-sig/v1" || borsh(body)`. Kľúč firmy má 32 bajtov; návrh (Q8): je to
verejný Ed25519 kľúč firmy, rovnaký ako `miner` v hlavičke.

**CV-9 Telo chyby každého HTTP endpointu** (rozhodnuté):

```json
{"error": {"code": "<snake_case kód>", "message": "<text, najviac 1024 znakov>"}}
```

Pre niektoré kódy nasleduje voliteľný objekt `details`. HTTP stav podľa triedy:
400 zle formované, 404 `not_found`, 410 `cursor_expired`, 422 odmietnuté
pravidlami (kód dôvodu je `code`), 503 `busy`. Nové endpointy C1 a C3 používajú
to isté telo (návrh).

## DT-1 Hlavička v1 (dnes)

168 bajtov, bez zarovnania, celé čísla little-endian.
Id bloku = `sha256("pouw-zk/header/v1", 168 bajtov hlavičky)`.

| Pole | Offset | Bajty | Kódovanie, význam |
| --- | --- | --- | --- |
| `version` | 0 | 4 | u32 LE, `BLOCK_VERSION = 1`, určuje rozloženie |
| `chain_id` | 4 | 4 | u32 LE, musí sa rovnať chain id uzla |
| `system_id` | 8 | 8 | u64 LE, 0 = hash PoW, ostatné rezervované |
| `height` | 16 | 8 | u64 LE, výška rodiča + 1 |
| `parent` | 24 | 32 | surové, id rodiča, v genesis nuly |
| `timestamp` | 56 | 8 | u64 LE, Unix sekundy |
| `miner` | 64 | 32 | surový Ed25519 verejný kľúč, dostáva dotáciu a poplatky |
| `tx_root` | 96 | 32 | `sha256(0x02, u32le(n), merkle_root)`, RFC 6962 strom nad `txs` a potom `proof_txs` |
| `target` | 128 | 32 | 256-bit big-endian, id bloku ho nesmie presiahnuť |
| `nonce` | 160 | 8 | u64 LE, mení ťažiar |

## DT-2 Hlavička v2 {#dt-2}

Stav: **návrh**. Veľkosť 224 B (d). Offsety zachovávajú poradie v1 bez `nonce`,
potvrdiť v N1.

| Pole | Offset (d) | Bajty | Kódovanie | Oproti v1 |
| --- | --- | --- | --- | --- |
| `version` | 0 | 4 | u32 LE | `2` |
| `chain_id` | 4 | 4 | u32 LE | rovnaké |
| `system_id` | 8 | 8 | u64 LE | **index modelu v registri** (TS-5) |
| `height` | 16 | 8 | u64 LE | rovnaké |
| `parent` | 24 | 32 | surové | rovnaké |
| `timestamp` | 56 | 8 | u64 LE | rovnaké |
| `miner` | 64 | 32 | Ed25519 verejný kľúč | odmena **aj kľúč tiketu** (Q8) |
| `tx_root` | 96 | 32 | surové | rovnaké |
| `target` | 128 | 32 | u256 BE | $$\mathit{target}_m(\mathit{parent})$$ modelu bloku (AL-4) |
| `nonce` | – | – | – | **odstránené** |
| `ticket` | 160 | 32 | surové, porovnáva sa ako u256 BE | nové: tiket víťazného dôkazu (AL-2) |
| `proof_hash` | 192 | 32 | surové | nové: hash víťazného dôkazu (TS-2) |

- Ak Q8 dá kľúču tiketu vlastné pole, v2 má 256 B a jeho pozícia je TS.
- Ak Q16 dá podpis bloku do hlavičky, pridá 64 B a vstúpi do id bloku.
- Id bloku v2: `sha256(<doména TS-1>, 224 bajtov hlavičky)` (návrh: stále hash
  len hlavičky).
- Či zostanú hlavičky v1 čitateľné vedľa v2, je TS-19.
- Kompilačný assert v N1: `BlockHeader::SIZE == 224` (256 pri Q8).

**`proof_hash` (TS-2).** V toy chaine je to SHA-256 nad menom a obsahom každého
súboru dôkazu, mená zoradené, bez oddeľovačov a dĺžok. Pre tímový uzol doplniť.

## DT-3 Blok v2

| Časť | Dnes | v2 (návrh) |
| --- | --- | --- |
| `header` | 168 B | 224 B (DT-2) |
| `signature` | – | Ed25519, 64 B, nad hlavičkou, vedľa nej (Q16); podpísané bajty a doména TS-4 |
| `txs` | prevody, `RegisterCircuit` | prevody, záznam modelu (AL-5, N4) |
| `proof_txs` | najviac 1 | Q1, predvolené pre M1: nemeniť |
| `job` | – | `model_id` (string), `weights_root` (32 B), `prompt` (zoznam u32), `output` (zoznam u32) |
| `proof` | v `proof_txs` | v tele v M1; od M2 vedľa bloku, v hlavičke len jeho hash |

- Poradie polí borsh vo v2 a kódovanie súborov dôkazu (mená, obsah) je TS-3.
- Id bloku zostáva hash len hlavičky, podpis vedľa nej doň nevstupuje.

**Limity dnes** (`pouw-types/protocol.rs`):

| Konštanta | Hodnota |
| --- | --- |
| `MAX_PROOF_BYTES` | 4 096 B |
| `MAX_BLOCK_BYTES` | 8 MiB |
| `MAX_PROOFS_PER_BLOCK` | 1 |
| `MAX_TXS_PER_BLOCK` | 1 024 |

Mock dôkaz má 32 B a zmestí sa. Reálne nie: 7,02 MB pre GPT-2 124M na
DeepProve, 157,7 MB pre SmolLM2-360M na stwo (m). Preto M2 presúva dôkazy
vedľa bloku. Úložisko pri jednom bloku za 600 s (52 560 blokov/rok, d):

$$
157{,}7\ \text{MB} \times 52\,560 \approx 8{,}3\ \text{TB/rok}, \qquad 7{,}02\ \text{MB} \times 52\,560 \approx 369\ \text{GB/rok}
$$

Pri 10-sekundovom bloku 60-krát viac. Ako dlho dôkazy držať, je SQ4.

## DT-4 Job

```json
{"model_id": "<string>", "weights_root": "<64 hex>", "prompt": [<u32>, ...]}
```

Súbor `job.json` kontraktu C2 a job v bloku (DT-3, plus `output`). V M1 je
prompt náhodné id tokenov (mock prijme hocijaký). V M2 je dĺžka promptu pevná
pre program dokazovateľa: 64 tokenov pre stwo, 6 pre DeepProve.

Hash promptu v toy chaine: `prompt_hash(job) = sha256(tokeny promptu, každý u32 BE)`.

## DT-5 Záznam v registri modelov

| Pole | Typ | Význam |
| --- | --- | --- |
| `model_id` | string | id modelu; hlavička nesie jeho index (TS-5) |
| `weights_root` | 32 B | hash, ktorý zaväzuje váhy; uzly a zákazníci overujú voči nemu, nikdy s váhami |
| `verifier_hash` | 32 B | SHA-256 bajtov súboru programu overovateľa |
| `system_id` | doplniť | dôkazový systém modelu, jeden z chain specu (DT-6) |
| vstupy ceny | doplniť | vstupy tvaru pre `cost(m)` (AL-4), polia a kódovanie TS-6 |
| `live_from` | výška | stav, nie súčasť záznamu: výška záznamu + 2 (AL-5) |

V toy chaine má záznam namiesto posledných dvoch polí `fraction` (f64)
a `prove_s_claim` (f64, sekundy). `weights_root` je tam SHA-256 súboru
overovateľa, ktorý zapíše setup stwo, a `sha256(k.vk)` pre DeepProve. Korene
a hashe overovateľov mock modelov M1 sú TS-11.

## DT-6 Chain spec

Dnešné polia: `network`, `params` (`chain_id`, `initial_subsidy`,
`halving_interval`, `target_block_secs`, `half_life_secs`, `initial_target`,
`pow_limit`, `max_future_secs`, `fee_per_public_input`, `fee_per_witness_kib`),
`genesis` (`timestamp`, `miner`, `target`, `nonce`), `allocations`,
`min_chain_work`, `expected_genesis_id`.

| Pole | Devnet dnes |
| --- | --- |
| `chain_id` | 1 |
| `target_block_secs` | 10 (SQ1) |
| `half_life_secs` | 2880 |
| `initial_target` | `0000003f` a potom `ff` ($$2^{230} - 1$$) |
| `pow_limit` | `00` a potom `ff` |
| `max_future_secs` | 120 |

**Doplnky pre v2** (návrh, mená a hodnoty TS-8):

- **dôkazové systémy**: jedna frakcia na systém a jeho referenčný model
  (DEC-4, AL-4). M1: jeden mock systém.
- **genesis register**: jeden záznam DT-5 na genesis model. M1: `mock-a`
  a `mock-b` mock systému s rovnakými vstupmi ceny.
- **limit a prvý cieľ** z AL-4 (pozri [Obtiažnosť](obtiaznost.md#limit)).
- **oneskorenie aktivácie** z AL-5 (toy: 2 bloky), ak to bude pole specu.
- `genesis.nonce` odchádza spolu s `nonce` v hlavičke (d).
