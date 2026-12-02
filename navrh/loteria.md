---
title: Lotéria
parent: Návrh blockchainu
nav_order: 1
---

# Lotéria krok za krokom

Takto lotériu postavil toy chain a takto ju preberá tímový uzol (stav: **návrh**,
okrem miest označených inak). Všetky hashe sú SHA-256 nad prostým zreťazením
častí, bez oddeľovačov a bez dĺžok (CV-1). Doménový reťazec sú jeho ASCII
bajty bez ukončovacieho znaku.

```mermaid
sequenceDiagram
    participant BS as Biznis služba
    participant P as Program dokazovateľa
    participant U as Uzol firmy
    BS->>U: GET /v1/lottery (tip, ciele modelov)
    Note over BS: parent = tip<br/>q = H("pouw-poc/q", parent, key)
    BS->>P: prove job.json q key outdir
    P-->>BS: {"output", "seed", "bytes", "seconds"}
    Note over BS: ticket = H("pouw-poc/ticket", q, key, seed)
    BS->>U: GET /v1/lottery (tip sa medzitým nezmenil?)
    alt ticket < target_m
        BS->>U: POST /v1/wins
        U->>P: verify job.json q key dir
        P-->>U: {"output", "seed"}
        Note over U: prepočíta tiket, porovná s cieľom,<br/>postaví a podpíše blok, gossip
    else prehra
        Note over BS: nič; dôkaz zostáva zákazníkovi
    end
```

## 1. Kľúč firmy

Každá firma má kľúč, 32-bajtový identifikátor. Návrh (Q8): je to verejný
Ed25519 kľúč firmy, ten istý ako pole `miner` v hlavičke, ktoré dostáva odmenu.
Ak by mal tiket vlastný kľúč, hlavička narastie z 224 na 256 B
(pozri [Dátové štruktúry](data.md#dt-2)).

## 2. Výzva q (AL-1)

$$
q = \mathrm{SHA256}(\texttt{"pouw-poc/q"} \,\|\, \mathit{parent} \,\|\, \mathit{key})
$$

```text
q(parent: 32 B, key: 32 B) -> 32 B
    return sha256("pouw-poc/q", parent, key)
```

- `parent` je id bloku, na ktorom firma stavia: pre biznis službu **tip
  v okamihu, keď job začne**.
- `key` je kľúč firmy.
- `q` sa zapečie do dôkazu. Dôkaz vyrobený pre jedného rodiča preto nemôže
  vyhrať na inom. Dôkaz vyrobený pod starším rodičom uzol odmietne
  (`stale_parent`).
- Genesis id toy chainu je 32 nulových bajtov.
- Doménový reťazec `pouw-poc/q` je z toy chainu; či dostane tímový názov
  (napríklad `pouw-zk/q/v1`), je otázka **Q13** (predvolené: ponechať). Zmena
  reťazca zmení všetky testovacie vektory TV-1 a TV-2.

## 3. Dôkaz jobu s väzbou na q

Firma dokáže job zákazníka tak, že `q` a `key` vstúpia do dôkazu. Zákazník
overuje ten istý dôkaz. `q` mení to, čo sa dokazuje, takže dôkaz pre starší
blok už nemôže vyhrať znova.

{: .note }
V dnešnom stwo dokazovateľovi projektu vstupuje do behu modelu len prvých
8 z 32 bajtov `q`. Tiket hashuje všetkých 32. Oprava existuje v skúšobnej
kópii (m, čítanie kódu). Pred M2 ju treba zlúčiť.

## 4. Seed

Overovateľ odvodí seed zvnútra dôkazu. Vo vlastnom stwo dokazovateľovi projektu
je to finálny digest transkriptu a hodnoty tabuliek v bodoch odvodených z `q`
a `key`. Dokazovateľ seed vypíše pri `prove`, **uzol si ho vždy vypočíta sám**
spustením `verify` a nikdy ho neprevezme z bloku ani z nároku na výhru.

## 5. Tiket (AL-2)

$$
\mathit{ticket} = \mathrm{SHA256}(\texttt{"pouw-poc/ticket"} \,\|\, q \,\|\, \mathit{key} \,\|\, \mathit{seed})
$$

```text
ticket(q: 32 B, key: 32 B, seed: 32 B) -> 32 B
    return sha256("pouw-poc/ticket", q, key, seed)
```

- Ten istý dôkaz dá vždy ten istý tiket. Nový rodič alebo nový kľúč dá nový ťah.
- Je to rámček „H(π) < target“ zo slajdu 23 vedúceho, ale hash sa berie zo
  seedu, **nie z bajtov dôkazu**.

### Prečo seed, a nie bajty dôkazu

Bajty dôkazu sa dajú prerandomizovať: zamiešať na inú, stále platnú podobu
toho istého tvrdenia. Pri Groth16 to trvá asi 1,3 ms (m, 1 280 až 1 286 µs,
ark-groth16 na BN254). Tiket z bajtov by teda bol nový tiket zadarmo. Seed
sa pri prerandomizovaní nezmení, lebo ho overovateľ odvodí z obsahu tvrdenia
a transkriptu. Pre vlastné dôkazy toy chainu takéto meranie zatiaľ nie je.

## 6. Test výhry (AL-3)

$$
\mathrm{wins}(\mathit{ticket}, \mathit{target}) \iff \mathrm{u256_{BE}}(\mathit{ticket}) < \mathrm{u256_{BE}}(\mathit{target})
$$

```text
wins(ticket: 32 B, target: 32 B) -> bool
    return u256_be(ticket) < u256_be(target)    # ostro: rovnosť nevyhráva
```

- Obe čísla sa čítajú ako 256-bitové **big-endian** čísla. To sa rovná
  lexikografickému porovnaniu 32 bajtov.
- Dnešný uzol testuje hash PoW ako `block_id <= target`. Tímový uzol preberá
  **ostré `<`** toy chainu. Vektor TV-3 obsahuje prípad rovnosti.
- Každý model má vlastný cieľ, pozri [Obtiažnosť](obtiaznost.md).

## 7. Blok a kontrola uzlom

Víťaz zverejní blok s hlavičkou, jobom (model, prompt, výstup) a dôkazom.
Uzol blok odmietne, ak neplatí čokoľvek z tohto (podrobne
v [Validácii](validacia.md)):

1. koreň váh je v registri a rovná sa koreňu v jobe,
2. dôkaz prejde overovateľom pod prepočítaným `q`,
3. výstup sa rovná výstupu overovateľa,
4. prepočítaný tiket sa rovná tiketu v hlavičke,
5. tiket je pod cieľom modelu.

Uzly ani zákazníci nikdy nepotrebujú samotné váhy modelu.

## Pravdepodobnosti

Nech $$T_m$$ je cieľ modelu $$m$$. Tiket je výstup SHA-256, teda (prakticky)
rovnomerne náhodné číslo z $$[0, 2^{256})$$. Šanca jedného tiketu na výhru:

$$
p_m = \frac{T_m}{2^{256}}
$$

Ak firmy vyrábajú tikety modelu $$m$$ rýchlosťou $$r_m$$ tiketov za sekundu,
bloky modelu $$m$$ prichádzajú rýchlosťou $$r_m \, p_m$$ a celková rýchlosť je

$$
\lambda = \sum_m r_m \, p_m \quad \text{blokov za sekundu.}
$$

ASERT posúva ciele tak, aby $$\lambda \approx 1 / t_\text{block}$$.

**Príklad pre M1** (g, návrh): dve firmy po 1 jobe/s dajú 2 tikety/s.
Pri bloku každých 10 s:

$$
p = \frac{1/10}{2} = 0{,}05 \quad\Rightarrow\quad T \approx 0{,}05 \cdot 2^{256}
$$

ASERT túto hodnotu nájde sám, ale len ak mu to chain spec dovolí, pozri
[limit a prvý cieľ](obtiaznost.md#limit).

### Zastarané tikety

Tiket je mŕtvy, ak sa tip pohol medzi štartom jobu a koncom dokazovania, lebo
uzol odmietne starého rodiča. Dôkaz aj tak ide zákazníkovi, služba ho počíta
ako `stale` a nič neodovzdá.

Ak bloky prichádzajú ako Poissonov proces s rýchlosťou $$1 / t_\text{block}$$
a dokazovanie trvá $$D$$ sekúnd, tiket prežije s pravdepodobnosťou

$$
P_\text{prežitie} = e^{-D / t_\text{block}}
$$

| Dokazovanie $$D$$ | Blok $$t_\text{block}$$ | Prežitie |
| --- | --- | --- |
| mock, ~0 s | 10 s | ≈ 1 |
| 360M na stwo, 135 až 140 s (m) | 10 s | $$e^{-14} \approx 8 \cdot 10^{-7}$$ (d) |
| 360M na stwo, 140 s | 600 s | $$e^{-0{,}23} \approx 0{,}79$$ (d) |

Pre reálne dôkazy je teda 10-sekundový blok nepoužiteľný. Pred M2 treba
rozhodnúť **SQ1** (dĺžka bloku, 10 s alebo 600 s) alebo **Q11** (okno
povolených rodičov, napríklad posledných $$k$$ blokov, s pravidlom, že ten istý
tiket sa v okne nesmie použiť dvakrát; toy chain to už vie, predvolené okno 1).

## Výber vetvy (AL-9)

Každý blok pridáva prácu podľa šance svojho modelu. Vyhráva vetva s najväčšou
súčtovou prácou, pri zhode zostáva prvý prijatý blok (dnešné
`fork_choice::better` sa nemení). Podrobný vzorec a jeho celočíselná podoba sú
v [Obtiažnosti](obtiaznost.md#vaha-bloku).

## Bezpečnostné poznámky

- **Grinding cez bajty dôkazu** je vylúčený, lebo tiket ide zo seedu (DEC-2).
- **Opätovné použitie starého dôkazu** je vylúčené, lebo `q` viaže rodiča.
- **Kopírovanie cudzej výhry.** `q` viaže len rodiča a kľúč. Bez podpisu by
  ktokoľvek, kto vidí víťazný dôkaz, mohol dať ten istý tiket do bloku
  s inými transakciami. Preto **podpisovateľ bloku musí byť vlastník kľúča
  tiketu** a blok nesie Ed25519 podpis hlavičky (návrh, C4). V toy chaine
  s týmto pravidlom kopírovač nemal na najlepšej vetve 0,0 kópií, bez neho
  19,8 (m).
- **Kde je podpis** (Q16, predvolené: vedľa hlavičky). Vedľa hlavičky ho klient,
  ktorý číta len hlavičky, nevie skontrolovať a niekto by mu mohol ukázať druhú
  hlavičku s tým istým tiketom a iným `tx_root`. Vnútri hlavičky pridá 64 B
  a vstúpi do id bloku.
