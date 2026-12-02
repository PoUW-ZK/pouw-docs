---
title: Obtiažnosť a viac modelov
parent: Návrh blockchainu
nav_order: 2
---

# Obtiažnosť a viac modelov na jednom reťazci

Na reťazci beží viac modelov naraz. Veľký model stojí na dokázanie viac, preto
musí mať ľahší cieľ. Táto stránka opisuje, ako sa z jedného pravidla rýchlosti
(ASERT) odvodí cieľ pre každý model a akú váhu má blok pri výbere vetvy.

## Dve úrovne

```mermaid
flowchart TB
    A["ASERT: spoločný cieľ T(parent)<br/>drží celkové tempo blokov"] --> S1["systém s1 (napr. stwo)<br/>T_s1 = T · F_s1"]
    A --> S2["systém s2 (napr. DeepProve)<br/>T_s2 = T · F_s2"]
    S1 --> M1["model a: T_s1 · cost(a) / cost(ref_s1)"]
    S1 --> M2["model b: T_s1 · cost(b) / cost(ref_s1)"]
    S2 --> M3["model c: T_s2 · cost(c) / cost(ref_s2)"]
```

- **Medzi dôkazovými systémami**: pevná frakcia z genesis (DEC-4). Výklad toho,
  čo „pevná“ znamená, je otvorený (SQ2, nižšie).
- **Vnútri jedného systému**: verejný vzorec ceny `cost(m)`. Žiadny model nemá
  pevný podiel; podiel blokov sleduje prácu, ktorú naň firmy vynaložia.

## ASERT dnes (rozhodnuté, kód uzla)

Dnešné `difficulty::next_target` v `pouw-consensus` je aserti3-2d z Bitcoin Cash
Node, 256-bitové:

$$
T(\mathit{parent}) = T_\text{anchor} \cdot 2^{\left(\mathit{parent.ts} - \mathit{anchor.parent\_ts} - t_\text{block} \cdot (\mathit{parent.height} - \mathit{anchor.height} + 1)\right) / \mathit{half\_life}}
$$

- Kotva (anchor) je blok 1, naplánovaný od času genesis. Kým blok 1 neexistuje,
  výsledok je `initial_target`.
- Exponent má 16 desatinných bitov ($$\mathrm{RADIX} = 2^{16}$$), celú časť
  rieši posun bitov, $$2^\text{zlomok}$$ kubická aproximácia špecifikácie
  (`cubic_two_pow`). Výsledok sa oreže na $$[1, \mathit{pow\_limit}]$$.
- Ak bloky chodia neskoro, exponent rastie a cieľ sa zväčšuje (ľahšie), za
  každých `half_life_secs` oneskorenia sa zdvojnásobí. Ak chodia skoro, klesá.
- Dnes `next_target` odmietne každé `system_id` okrem 0. Telo tejto funkcie sa
  vo v2 nahradí (seam).

Devnet dnes: `target_block_secs = 10`, `half_life_secs = 2880`,
`initial_target` = $$2^{230} - 1$$, `pow_limit` = `00ff…ff`.

## Cieľ pre každý model v toy chaine (ako je postavené)

Toy chain počíta v pohyblivej rádovej čiarke (`poc-net`):

$$
A(\mathit{parent}) = \min\!\left(1,\ \frac{1}{t_\text{block}} \cdot 2^{(\mathit{parent.ts} - t_\text{block} \cdot \mathit{parent.height}) / \mathit{half\_life}}\right)
$$

$$
p_m(\mathit{parent}) = \min(1,\ A(\mathit{parent}) \cdot \mathit{factor}_m), \qquad \mathit{factor}_m = \frac{f_m / r_m}{S}, \quad S = \sum_k f_k
$$

kde $$f_m$$ je frakcia modelu, $$r_m$$ predpokladaná rýchlosť tiketov modelu
v genesis. Cieľ sa zakóduje tak, že prvých 8 bajtov je
$$\lfloor p_m \cdot 2^{64} \rfloor$$ ako u64 big-endian a zvyšných 24 bajtov
`0xff` (pri $$p_m \ge 1$$ všetkých 32 bajtov `0xff`).

Model potom robí $$r_m \, p_m = A \, f_m / S$$ blokov za sekundu a $$A$$ drží
súčet na $$1/t_\text{block}$$ (d). **Toto je len prototyp.** Pevný faktor drží
podiel iba vtedy, kým rýchlosť tiketov zostane taká, ako sa predpokladala,
a pridanie modelu mení faktory ostatných. Tímový uzol ide podľa návrhu nižšie.

## Návrh pre tímový uzol (AL-4)

$$
T_s(\mathit{parent}) = T(\mathit{parent}) \cdot F_s
$$

$$
\mathit{target}_m(\mathit{parent}) = \mathrm{clamp}\!\left(T_s(\mathit{parent}) \cdot \frac{\mathrm{cost}(m)}{\mathrm{cost}(\mathit{ref}_s)},\ 1,\ \mathit{limit}\right)
$$

$$
\mathit{header.target} = \mathit{target}_m(\mathit{parent}) \quad \text{pre model bloku}
$$

| Symbol | Význam |
| --- | --- |
| $$T$$ | výsledok dnešného `next_target` (ASERT) |
| $$s$$ | dôkazový systém modelu $$m$$ (z registra, DT-5) |
| $$F_s$$ | faktor systému $$s$$, pevný od genesis z frakcií systémov (výklad SQ2) |
| $$\mathit{ref}_s$$ | referenčný model systému $$s$$ |
| $$\mathrm{cost}(m)$$ | pevný verejný vzorec tvaru modelu pre dokazovateľa systému $$s$$ |

### Prečo práve takto

Nech jeden tiket modelu $$m$$ stojí prácu úmernú $$\mathrm{cost}(m)$$. Šanca
tiketu je $$p_m = \mathit{target}_m / 2^{256}$$. Šanca na jednotku práce:

$$
\frac{p_m}{\mathrm{cost}(m)} = \frac{T_s}{2^{256} \cdot \mathrm{cost}(\mathit{ref}_s)}
$$

To **nezávisí od modelu**. Žiadny model v systéme sa teda neoplatí viac než iný
(ak `cost(m)` sedí). Podiel blokov modelu $$m$$ v systéme pri rýchlostiach
tiketov $$r_k$$:

$$
\mathrm{share}_m = \frac{r_m \, p_m}{\sum_k r_k \, p_k} = \frac{r_m \, \mathrm{cost}(m)}{\sum_k r_k \, \mathrm{cost}(k)}
$$

čiže presne podiel práce vynaloženej na model (d). Na reťazci sa nič nemeria.
Vzorec, ktorý netrafí skutočnú cenu, urobí jeden model o niečo výhodnejším:
to je nepresnosť ladená vo vzorci, nie bezpečnostná diera.

### Vzorec cost(m) (doplniť, TS-6)

Kandidáti: aktívne parametre × tokeny jobu, alebo počet riadkov trace
dokazovateľa. Kalibračný bod: vlastný stwo dokazovateľ projektu nameral
32,66 a 70,54 CPU s na vrstvu pri tvare 1B a 3B, pomer 2,16 (m, d), oproti
pomeru štvorca šírky $$(3072 / 2048)^2 = 2{,}25$$ (d).

{: .important }
**Konsenzuálny kód nesmie obsahovať čísla s pohyblivou čiarkou.** Celočíselná
podoba `cost(m)`, $$F_s$$ a súčinu $$T \cdot F_s \cdot \mathrm{cost}(m) / \mathrm{cost}(\mathit{ref}_s)$$
(poradie násobenia a delenia, šírka medzivýsledku, zaokrúhlenie) je **TS-6**
a musí byť dohodnutá pred N2. Medzivýsledok sa nezmestí do 256 bitov, dnešný
kód na to už používa `U512`.

### Kotva ASERT vo v2 (doplniť, TS-7)

Dnes kotva berie `header.target` bloku 1. Vo v2 je to cieľ jedného konkrétneho
modelu (d), nie spoločné $$T$$. Treba rozhodnúť, či sa kotva prepočíta späť na
$$T$$, alebo sa spoločný cieľ uloží inde.

### Limit a prvý cieľ pre M1 {#limit}

Dnešný devnet spec sa na lotériu nehodí (d):

- `pow_limit = 00ff…` obmedzí šancu tiketu na $$2^{-8} \approx 0{,}0039$$. Pri
  2 tiketoch/s by blok prišiel v najlepšom prípade raz za
  $$1 / (2 \cdot 2^{-8}) = 128$$ s.
- `initial_target` = $$2^{230} - 1$$ je šanca $$2^{-26}$$. ASERT by ju k limitu
  povolil za 18 zdvojnásobení po 2880 s, asi 14 hodín.

Chain spec v2 preto potrebuje limit blízko $$2^{256}$$ a prvý cieľ blízko
$$0{,}05 \cdot 2^{256}$$ (d, návrh; presné hodnoty TS-8). Prvý cieľ už dnes vie
nastaviť `DEVNET_INITIAL_TARGET` v pouw-deploy.

## Frakcie medzi systémami: čo „pevné“ necháva otvorené (SQ2)

Pevný faktor dá systému zamýšľaný podiel blokov len dovtedy, kým jeho
dokazovacia sila zostane taká, ako sa predpokladala v genesis.

| Simulácia | Plná sila | Polovičná sila | Pätinová sila |
| --- | --- | --- | --- |
| časová simulácia, 3 modely ako 3 systémy (m, bez dôkazov) | 0,333 | 0,212 | 0,087 |
| toy chain s mock dôkazmi (m) | 0,351 | 0,197 | – |

Tri výklady, ktoré sa skúšali:

| Výklad | Čo drží | Slabina |
| --- | --- | --- |
| zmrazený pomer obtiažností (doslovné „hard coding“) | faktor | podiel slabého systému klesá spolu s jeho silou |
| pevný podiel blokov, periodická úprava (retarget) | podiel blokov | slabý systém má väčšiu váhu reťazca než práce, útok je asi 3× lacnejší (d) |
| pevný podiel práce | podiel práce | – (zatiaľ nesimulované do hĺbky) |

Ktorý výklad platí, **rozhoduje vedúci** (SQ2). Mení AL-4, AL-9 a DT-6.
Pre M1 to nevadí: M1 má jediný (mock) dôkazový systém.

## Váha bloku a výber vetvy (AL-9) {#vaha-bloku}

| | Práca bloku | Prijatie novej vetvy |
| --- | --- | --- |
| dnes | $$\left\lfloor 2^{256} / (\mathit{target} + 1) \right\rfloor$$ | ostro viac súčtovej práce, pri zhode zostáva tip |
| toy chain | $$1 / p_m$$ | $$\mathit{cum} > \mathit{cum}_\text{tip} \cdot (1 + 10^{-9})$$ |
| tímový uzol (návrh) | $$\left\lfloor 2^{256} / (\mathit{target} + 1) \right\rfloor \cdot \mathrm{cost}(m) / \mathrm{cost}(\mathit{ref}_s)$$ | ako dnes |

Okrajové prípady dnešného `work::block_work` zostávajú: cieľ $$2^{256} - 1$$ dá
prácu 1, cieľ 0 sa saturuje na `U256::MAX`.

Prečo faktor $$\mathrm{cost}(m) / \mathrm{cost}(\mathit{ref}_s)$$: pri
$$\mathit{header.target} = \mathit{target}_m$$ je dnešná práca rovná $$1 / p_m$$
až na zaokrúhlenie (d). Očakávaná práca bloku modelu $$m$$ je
$$\mathrm{cost}(m) / p_m$$ a podľa AL-4 je rovnaká pre všetky modely jedného
systému (d). Vynásobením faktorom teda bloky jedného systému vážia rovnako,
v jednotkách $$\mathrm{cost}(\mathit{ref}_s)$$. Medzi systémami váha sleduje
pravidlo frakcií (SQ2). Celočíselná podoba je TS-6, `fork_choice::better` sa
nemení.
