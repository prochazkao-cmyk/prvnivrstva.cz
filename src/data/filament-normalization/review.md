# Revize identity filamentu

Vygenerováno `scripts/filament-normalize.mjs`. Nabídka bez značky, materiálu, barvy, hmotnosti nebo ověřeného průměru zůstává na vlastní dlaždici. Barva, kterou feed a název nepotvrdí, je prázdná a na dlaždici je `neuvedeno`.
Klíč je značka, materiál, barva, hmotnost, průměr a balení. Produktová řada se přidá, jen když je v tabulce. Mezi obchody spojuje stejné EAN (značka, materiál a hmotnost po aliasu sedí) nebo `product-map.json`. V jednom obchodě stejný klíč sdílí dlaždici.

## Souhrn

| | počet |
| --- | ---: |
| nabídky | 3217 |
| dlaždice dřív (materiál + barva + hmotnost) | 715 |
| dlaždice teď | 2151 |
| nabídky spojené podle EAN | 101 |
| z toho mezi obchody | 70 |
| skupiny EAN mezi obchody spojené / nespojené | 31 / 12 |
| skupiny EAN spojené | 46 |
| skupiny EAN viděné a nespojené | 13 |
| nabídky na společné dlaždici v jednom obchodě | 1332 |
| nabídky spojené podle mapy | 0 |
| skupiny mapy spojené | 0 |
| nabídky v revizi | 1064 |
| značky před aliasem / po aliasu | 42 / 40 |
| materiály před aliasem / po aliasu | 51 / 50 |
| barvy před aliasem / po aliasu | 70 / 70 |

## Důvody revize

| důvod | nabídek |
| --- | ---: |
| missing-diameter | 742 |
| missing-color | 334 |
| missing-material | 69 |
| ean-conflict | 26 |
| ean-material-conflict | 24 |
| form-param-disagrees | 9 |
| ean-brand-conflict | 4 |
| ean-weight-conflict | 2 |

## EAN přes víc obchodů

`ean:5903707918508` — Professional Lab · PETG · černá · 1 kg · 1,75 mm · cívka (EAN 5903707918508)
- 3dfil `3dfil:2360` — PROF. LAB | PETG | Černá | 1.75mm | 1kg
- filamenty-brno `filamenty-brno:FG-P26-E1` — Filament Professional Lab PETG 1,75 mm 1 kg, Černá FG-P26-E1
- materialpro3d `materialpro3d:PETG175PL1BK` — PETG filament 1,75 mm černý Professional Lab 1 kg

`ean:5903707918539` — Professional Lab · PETG · modrá · 1 kg · 1,75 mm · cívka (EAN 5903707918539)
- 3dfil `3dfil:3826` — PROF. LAB | PETG | Modrá | 1.75mm | 1kg
- filamenty-brno `filamenty-brno:FG-P29-E1` — Filament Professional Lab PETG 1,75 mm 1 kg, Modrá FG-P29-E1
- materialpro3d `materialpro3d:PETG175PL1BE` — PETG filament 1,75 mm modrý Professional Lab 1 kg

`ean:5903707918553` — Professional Lab · PETG · zelená · 1 kg · 1,75 mm · cívka (EAN 5903707918553)
- 3dfil `3dfil:2361` — PROF. LAB | PETG | Zelená | 1.75mm | 1kg
- filamenty-brno `filamenty-brno:FG-P31-E1` — Filament Professional Lab PETG 1,75 mm 1 kg, Zelená FG-P31-E1
- materialpro3d `materialpro3d:PETG175PL1GN` — PETG filament 1,75 mm zelený Professional Lab 1 kg

## Příklad rozdělené dlaždice

Původní klíč `pla||1000`: 138 nabídek, 17 značek.
- `offer:materialpro3d:PLA175LB1DK` — 3DLabPrint · PLA · neuvedeno · 1 kg · 1,75 mm · cívka (materialpro3d, PolyLight 1.0 LW PLA dark filament 1,75 mm 3DLabPrint 1 kg)
- `offer:3dfil:447` — 3DPower · PLA · neuvedeno · 1 kg · cívka (3dfil, 3DPOWER | PLA | Tyrkysová | 1.75mm | 1kg)
- `offer:materialpro3d:PLA175AP1HSN` — Aurapol · PLA · neuvedeno · 1 kg · 1,75 mm · cívka (materialpro3d, PLA filament tělový skin human color 1,75 mm Aurapol 1 kg)

## EAN, které se nespojilo

- EAN 5903707920488 — 3dfil, filamenty-brno — ean-conflict, ean-material-conflict — 3dfil:2395 (PROF. LAB | Pla Dual Silk | Černá-zlatá | 1.75mm | 1kg); filamenty-brno:FG-P98-E1 (Filament Professional Lab PLA Silk 1,75 mm 1 kg, Dvoubarevný zlatě-černá FG-P98-E1)
- EAN 5903707920525 — 3dfil, filamenty-brno — ean-conflict, ean-material-conflict — 3dfil:2399 (PROF. LAB | Pla Dual Silk | Černá-fialová | 1.75mm | 1kg); filamenty-brno:FG-P102-E1 (Filament Professional Lab PLA Silk 1,75 mm 1 kg, Dvoubarevný černě-fialová FG-P102-E1)
- EAN 5903707920532 — 3dfil, filamenty-brno — ean-conflict, ean-material-conflict — 3dfil:2398 (PROF. LAB | Pla Dual Silk | Černá-modrá | 1.75mm | 1kg); filamenty-brno:FG-P103-E1 (Filament Professional Lab PLA Silk 1,75 mm 1 kg, Dvoubarevný modro-černá FG-P103-E1)
- EAN 5903707920549 — 3dfil, filamenty-brno — ean-conflict, ean-material-conflict — 3dfil:2686 (PROF. LAB | Pla Tri Color Silk | Modrá-zelená-fialová | 1.75mm | 1kg); filamenty-brno:FG-P104-E1 (Filament Professional Lab PLA Silk 1,75 mm 1 kg, Vícebarevný modro-zeleně-fialová FG-P104-E1)
- EAN 5903707920594 — 3dfil, filamenty-brno — ean-conflict, ean-material-conflict — 3dfil:2866 (PROF. LAB | Pla Silk | Rainbow | 1.75mm | 1kg); filamenty-brno:FG-P109-E1 (Filament Professional Lab PLA Silk 1,75 mm 1 kg, Duhová FG-P109-E1)
- EAN 5903707922192 — 3dfil, filamenty-brno — ean-conflict, ean-material-conflict — 3dfil:4092 (PROF. LAB | PLA-CF | Black | 1.75mm | 1kg); filamenty-brno:FG-P129-E1 (Filament Professional Lab PLA-CF Carbon Fiber 1,75 mm 1 kg, Černá FG-P129-E1)
- EAN 5903707923922 — 3dfil, filamenty-brno — ean-conflict, ean-material-conflict — 3dfil:3653 (PROF. LAB | PETG-CF | Blue | 1.75mm | 1kg); filamenty-brno:FG-P209-E1 (Filament Professional Lab PETG+CF 1,75 mm 1 kg, Modrá FG-P209-E1)
- EAN 5903707923946 — 3dfil, filamenty-brno — ean-conflict, ean-material-conflict — 3dfil:3651 (PROF. LAB | PETG-CF | Grey | 1.75mm | 1kg); filamenty-brno:FG-P211-E1 (Filament Professional Lab PETG+CF 1,75 mm 1 kg, Šedá FG-P211-E1)
- EAN 5903707923953 — 3dfil, filamenty-brno — ean-conflict, ean-material-conflict — 3dfil:3708 (PROF. LAB | PETG-CF | Green | 1.75mm | 1kg); filamenty-brno:FG-P212-E1 (Filament Professional Lab PETG+CF 1,75 mm 1 kg, Zelená FG-P212-E1)
- EAN 5903707923960 — 3dfil, filamenty-brno — ean-conflict, ean-material-conflict — 3dfil:4029 (PROF. LAB | PETG-CF | Purple | 1.75mm | 1kg); filamenty-brno:FG-P213-E1 (Filament Professional Lab PETG+CF 1,75 mm 1 kg, Fialová FG-P213-E1)
- EAN 6932704920299 — 3dfil, filamenty-brno — ean-conflict, ean-material-conflict — 3dfil:3697 (ELEGOO | PETG-CF | Grey | 1.75mm | 1kg); filamenty-brno:50_203_0648 (Filament ELEGOO PETG-CF Carbon fiber 1,75 mm 0,5 kg, Šedá)
- EAN 6933582322250 — 3dfil, filamenty-brno — ean-brand-conflict, ean-conflict, ean-weight-conflict — 3dfil:4413 (SUNLU | PP | Natur | 1.75mm | 0,8kg); filamenty-brno:SUN-PP-PRI (Filament Sunlu PP 1,75 mm 1 kg, Přírodní)
- EAN 8595749100088 — 3dfil — ean-brand-conflict, ean-conflict, ean-material-conflict — 3dfil:4705 (ERYONE | ASA | Bílá | 1.75mm | 1kg); 3dfil:4747 (BAMBU LAB | TPU For AMS | Černá | 1.75mm | 1kg | Spool)

Aliasové návrhy, které se neaplikují, jsou v `alias-candidates.json`.
Celý seznam nabídek v revizi je v `review.csv` a `review.json`.
