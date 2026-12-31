# Revize identity filamentu

Vygenerováno `scripts/filament-normalize.mjs`. Nabídka bez značky, materiálu, barvy, hmotnosti nebo ověřeného průměru zůstává na vlastní dlaždici. Barva, kterou feed a název nepotvrdí, je prázdná a na dlaždici je `neuvedeno`.
Klíč je značka, materiál, barva, hmotnost, průměr a balení. Produktová řada se přidá, jen když je v tabulce. Mezi obchody spojuje stejné EAN (značka, materiál a hmotnost po aliasu sedí) nebo `product-map.json`. V jednom obchodě stejný klíč sdílí dlaždici.

## Souhrn

| | počet |
| --- | ---: |
| nabídky | 3364 |
| dlaždice dřív (materiál + barva + hmotnost) | 719 |
| dlaždice teď | 2359 |
| nabídky spojené podle EAN | 91 |
| z toho mezi obchody | 77 |
| skupiny EAN mezi obchody spojené / nespojené | 37 / 11 |
| skupiny EAN spojené | 44 |
| skupiny EAN viděné a nespojené | 11 |
| nabídky na společné dlaždici v jednom obchodě | 1278 |
| nabídky spojené podle mapy | 0 |
| skupiny mapy spojené | 0 |
| nabídky v revizi | 1269 |
| značky před aliasem / po aliasu | 43 / 41 |
| materiály před aliasem / po aliasu | 52 / 52 |
| barvy před aliasem / po aliasu | 71 / 71 |

## Důvody revize

| důvod | nabídek |
| --- | ---: |
| missing-diameter | 956 |
| missing-color | 351 |
| missing-material | 67 |
| ean-conflict | 22 |
| ean-material-conflict | 20 |
| form-param-disagrees | 8 |
| ean-brand-conflict | 2 |
| ean-weight-conflict | 2 |

## EAN přes víc obchodů

`ean:5903707918553` — Professional Lab · PETG · zelená · 1 kg · 1,75 mm · cívka (EAN 5903707918553)
- 3dfil `3dfil:2361` — PROF. LAB | PETG | Zelená | 1.75mm | 1kg
- filamenty-brno `filamenty-brno:FG-P31-E1` — Filament Professional Lab PETG 1,75 mm 1 kg, Zelená FG-P31-E1
- materialpro3d `materialpro3d:PETG175PL1GN` — PETG filament 1,75 mm zelený Professional Lab 1 kg

`ean:5903707918607` — Professional Lab · PETG · stříbrná · 1 kg · 1,75 mm · cívka (EAN 5903707918607)
- 3dfil `3dfil:3167` — PROF. LAB | PETG | Stříbrná | 1.75mm | 1kg
- filamenty-brno `filamenty-brno:FG-P36-E1` — Filament Professional Lab PETG 1,75 mm 1 kg, Stříbrná FG-P36-E1
- materialpro3d `materialpro3d:PETG175PL1SR` — PETG filament 1,75 mm stříbrný Professional Lab 1 kg

`ean:5903707923663` — Professional Lab · PETG · olivově zelená / zelená · 1 kg · 1,75 mm · cívka (EAN 5903707923663)
- 3dfil `3dfil:3513` — PROF. LAB | PETG | Olivově zelená | 1.75mm | 1kg
- filamenty-brno `filamenty-brno:FG-P195-E1` — Filament Professional Lab PETG 1,75 mm 1 kg, Olivově zelená FG-P195-E1
- materialpro3d `materialpro3d:PETG175PL1OGN` — PETG filament 1,75 mm olivově zelený Professional Lab 1 kg

## Příklad rozdělené dlaždice

Původní klíč `pla||1000`: 143 nabídek, 20 značek.
- `offer:3dfil:447` — 3DPower · PLA · neuvedeno · 1 kg · cívka (3dfil, 3DPOWER | PLA | Tyrkysová | 1.75mm | 1kg)
- `offer:materialpro3d:PLA175AP1HYT` — Aurapol · PLA · neuvedeno · 1 kg · 1,75 mm · cívka (materialpro3d, PLA filament medový semitransparentní 1,75 mm Aurapol 1 kg)
- `offer:3dfil:1003` — Bambu Lab · PLA · neuvedeno · 1 kg · refill (3dfil, BAMBU LAB | PLA BASIC | Blue Grey | 1.75mm | 1kg | Refill)

## EAN, které se nespojilo

- EAN 5903707918706 — 3dfil, filamenty-brno — ean-conflict, ean-material-conflict — 3dfil:4877 (PROF. LAB | PLA+ | Black | 1.75mm | 1kg); filamenty-brno:FG-P46-E1 (Filament Professional Lab PLA+ 1,75 mm 1 kg, Černá FG-P46-E1)
- EAN 5903707920525 — 3dfil, filamenty-brno — ean-conflict, ean-material-conflict — 3dfil:2399 (PROF. LAB | Pla Dual Silk | Černá-fialová | 1.75mm | 1kg); filamenty-brno:FG-P102-E1 (Filament Professional Lab PLA Silk 1,75 mm 1 kg, Dvoubarevný černě-fialová FG-P102-E1)
- EAN 5903707920594 — 3dfil, filamenty-brno — ean-conflict, ean-material-conflict — 3dfil:2866 (PROF. LAB | Pla Silk | Rainbow | 1.75mm | 1kg); filamenty-brno:FG-P109-E1 (Filament Professional Lab PLA Silk 1,75 mm 1 kg, Duhová FG-P109-E1)
- EAN 5903707922192 — 3dfil, filamenty-brno — ean-conflict, ean-material-conflict — 3dfil:4092 (PROF. LAB | PLA-CF | Black | 1.75mm | 1kg); filamenty-brno:FG-P129-E1 (Filament Professional Lab PLA-CF Carbon Fiber 1,75 mm 1 kg, Černá FG-P129-E1)
- EAN 5903707923168 — 3dfil, filamenty-brno — ean-conflict, ean-material-conflict — 3dfil:4452 (PROF. LAB | PLA | Marble Brick Red | 1.75mm | 1kg); filamenty-brno:FG-P182-E1 (Filament Professional Lab PLA 1,75 mm 1 kg, Cihlová FG-P182-E1)
- EAN 5903707923922 — 3dfil, filamenty-brno — ean-conflict, ean-material-conflict — 3dfil:3653 (PROF. LAB | PETG-CF | Blue | 1.75mm | 1kg); filamenty-brno:FG-P209-E1 (Filament Professional Lab PETG+CF 1,75 mm 1 kg, Modrá FG-P209-E1)
- EAN 5903707923939 — 3dfil, filamenty-brno — ean-conflict, ean-material-conflict — 3dfil:4030 (PROF. LAB | PETG-CF | Red | 1.75mm | 1kg); filamenty-brno:FG-P210-E1 (Filament Professional Lab PETG+CF 1,75 mm 1 kg, Červená FG-P210-E1)
- EAN 5903707923946 — 3dfil, filamenty-brno — ean-conflict, ean-material-conflict — 3dfil:3651 (PROF. LAB | PETG-CF | Grey | 1.75mm | 1kg); filamenty-brno:FG-P211-E1 (Filament Professional Lab PETG+CF 1,75 mm 1 kg, Šedá FG-P211-E1)
- EAN 5903707923953 — 3dfil, filamenty-brno — ean-conflict, ean-material-conflict — 3dfil:3708 (PROF. LAB | PETG-CF | Green | 1.75mm | 1kg); filamenty-brno:FG-P212-E1 (Filament Professional Lab PETG+CF 1,75 mm 1 kg, Zelená FG-P212-E1)
- EAN 6932704920299 — 3dfil, filamenty-brno — ean-conflict, ean-material-conflict — 3dfil:3697 (ELEGOO | PETG-CF | Grey | 1.75mm | 1kg); filamenty-brno:50_203_0648 (Filament ELEGOO PETG-CF Carbon fiber 1,75 mm 0,5 kg, Šedá)
- EAN 6933582322250 — 3dfil, filamenty-brno — ean-brand-conflict, ean-conflict, ean-weight-conflict — 3dfil:4413 (SUNLU | PP | Natur | 1.75mm | 0,8kg); filamenty-brno:SUN-PP-PRI (Filament Sunlu PP 1,75 mm 1 kg, Přírodní)

Aliasové návrhy, které se neaplikují, jsou v `alias-candidates.json`.
Celý seznam nabídek v revizi je v `review.csv` a `review.json`.
