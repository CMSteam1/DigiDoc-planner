# DigiDoc-Kasper — plán a stav k 1. 12. 2026 ráno

DigiDoc 2.0 — výrobní časy. Chronologický plán pro DS a BL. Vývoj ≈100 h, testy 14 h (BL 10 + DS bugfix 4). Výjimky: svátek 17. 11.; team building 3. 12. půl + 4. 12. volno (**jen BL**; DS pracuje); DS půl dne mimo 9. 12.

**Aktuální stav:** produkční BE i FE výrobních časů je **z větší části hotový** (migrace, důvody, Start/Stop, reporty, opravy, lišta, detail záznamů). DS doplňuje doladění (GetReportCounts, společné paging, FE polish lišty a detailu). Zbývá hlavně **Export XLSX**, záložka **Právě běží**, testy a nasazení. DigiDoc údržba (DS/ŠJ) běží souběžně mimo plán časů.

**Pravidlo:** prototyp ≠ hotová dodávka — ten už nahrazuje produkční kód.

## Hotovo (dodávka / podklad)

| Dráha | Bod | Stav |
| --- | --- | --- |
| VČ / MP / DS | Analýza a UX/UI (KT45) | Hotovo |
| DS / zákazník | Schválení TN (KT46) | Hotovo · návrh schválen |
| DS | TN rev02 návrh | Hotovo jako podklad |
| DS | FE prototyp | Hotovo jako UX náhled · **nahrazen produkčním FE** |
| DS | Migrace datového modelu | Hotovo |
| DS | Správa důvodů (BE) | Hotovo |
| DS | Start/Stop API | Hotovo |
| DS | Report BE + filtry | Hotovo · včetně GetReportCounts |
| DS | Opravy API (záznamy / prostoje) | Hotovo |
| DS | Převzetí / checklist / auto-konec směny | Hotovo (součást měření) |
| DS | FE lišta měření (pila / lis / CNC) | Hotovo · napojení na API · FE polish |
| BL / DS | Reporty FE + filtry + detail | BL: shell/mock · DS dodal živá data a detail · Právě běží bez obsahu |
| BL / DS | UI důvodů | BL: mock modal · DS dodal napojení na API |

## Probíhá

| Dráha | Co | Poznámka |
| --- | --- | --- |
| DS | DigiDoc údržba | Mimo plán časů (dokončené zakázky zůstávají dokončené, checklist…) |
| ŠJ | Výpomoc BE | DigiDoc údržba (mergy) · mimo plán časů |
| DS | Doladění výrobních časů | Paging, GetReportCounts, FE polish lišty/detailu · probíhá |

## Zbývá (plán)

| Úkol | Kde | Poznámka |
| --- | --- | --- |
| Export data (XLSX) · 4 h | KT49 | Endpoint zatím 501 · FE tlačítko vypnuté |
| Právě běží / Live | KT49–50 | Záložka je · obsah ještě ne |
| Export UI | KT50 (po TB BL) | Po Export BE |
| Testování UC / UI · 10 h | KT50 | BL |
| Bugfix · 4 h | KT50 | DS · ne 9. 12. odpoledne |
| Nasazení a předání | KT51 · 14. 12. | Po testech |

## Co se pod úkoly očekává

### Migrace datového modelu
- tabulky pro výrobní časy
- tabulky / vazby pro důvody prostojů
- směny / převzetí (základ modelu)
- EF migrace připravená k nasazení

### Správa důvodů (BE)
- seznam důvodů
- přidání důvodu
- úprava důvodu
- smazání důvodu
- validace (povinné pole, duplicity dle TN)

### Start/Stop API
- spuštění měření
- pauza s důvodem
- pokračování
- ukončení (stop)
- stav právě běžícího měření

### Převzetí, směny, checklist (BE)
- předání práce mezi směnami / osobami
- evidence směny
- checklist při dokončení
- kontroly / validace checklistu dle TN

### Report BE
- agregace výrobních časů
- data pro tabulky reportů
- filtry na BE (období, pracoviště, …)
- podklady pro záložky přehledů
- počty řádků záložek (GetReportCounts)

### Opravy API
- úprava délky času (±)
- změna důvodu
- přidání / smazání záznamu
- oprávnění dle rolí

### Export data
- příprava dat ke stažení
- formát dle TN (Excel/CSV)
- stejné filtry jako u reportů

### FE převzetí / lišta
- lišta měření na tabletu
- start / pauza / stop v UI
- předání směny v UI
- napojení na Start/Stop API (produkčně)

### Live napojení
- živý přehled běžící práce
- aktualizace stavu z API
- obrazovka „Právě běží“ napojená na data

### Report shell / filtry / detail / napojení
- stránka Reporty, filtry, tabulky, detail záznamů
- napojení na Report BE a Opravy API

### Export UI
- tlačítko export
- dialog / potvrzení
- stažení souboru z Export data API

### Testování UC / UI
- průchod UC na pile / lisu / CNC
- kontrola obrazovek a hlášek
- zápis chyb pro bugfix

## Plán podle osob

### DS — 64 h (60 vývoj + 4 bugfix)

| Plán | Stav | Kde teď |
| --- | --- | --- |
| FE prototyp | Nahrazen produkčním FE | — |
| Migrace EF · 4 h | **Hotovo** | KT49 |
| CRUD důvodů BE · 6 h | **Hotovo** | KT49 |
| Start/Stop API · 10 h | **Hotovo** | KT49 |
| Převzetí, směny, checklist · 8 h | **Hotovo** | součást měření / checklist |
| Report BE · 8 h | **Hotovo** | KT49 · + GetReportCounts |
| Opravy API · 8 h | **Hotovo** | KT49 |
| FE lišta + reporty + detail | **Hotovo** | napojení + polish |
| FE úkoly z plánu BL | **Hotovo** | DS dodal napojení důvodů, živé filtry/tabulky, RecordsDetail |
| Export data · 4 h | Nezačato (stub 501) | KT49 |
| Právě běží / Live · 2 h | Nezačato (záložka prázdná) | KT49–50 |
| Bugfix · 4 h | Plán | KT50 |

### BL — 48 h (38 vývoj + 10 testy)

Úkoly v plánu u BL; část z nich DS doplnil produkcí.

| Plán | BL | DS dodal | Stav |
| --- | --- | --- | --- |
| Report shell · 8 h | hlavička + záložky | produkční doplnění | Hotovo (shell BL) |
| UI důvodů · 4 h | mock modal | napojení na API | Částečně BL · API DS |
| Filtry a záložky · 6 h | shell filtrů (mock) | živé filtry + tabulky | Částečně BL · live DS |
| Detail shell · 7 h | — | RecordsDetail + opravy | Hotovo · DS dodal |
| Napojení reportů/detailu · 7 h | — | živá data | Hotovo · DS dodal |
| Právě běží · 4 h | záložka v shellu | — | Nezačato (obsah) |
| Export UI · 2 h | — | — | Plán (po Export BE · po TB) |
| Testování UC/UI · 10 h | — | — | Plán KT50 |

## Milníky

| Milník | Závazek | Stav |
| --- | --- | --- |
| KT45 | Analýza a UX/UI | Hotovo |
| KT46 | Schválení TN | Hotovo · návrh schválen |
| KT47–KT49 | Vývoj ≈100 h | **Skok:** jádro BE+FE výrobních časů hotové. Zbývá Export, Právě běží, doladění. |
| KT50 | Testy 10–16 h | Plán 7.–13. 12. |
| KT51 | Nasazení 14. 12. | Plán · jádro je, zbývá export/live/testy |

## Kalendářní výjimky

- 17. 11. svátek · už proběhlo.
- **3. 12. půl + 4. 12. volno · TB jen BL**; DS pracuje.
- 9. 12. DS půl dne mimo.

## Kapacita (po skoku)

| Kdo | Zbývá | Verdikt |
| --- | --- | --- |
| DS | Export + Právě běží + doladění + bugfix | **Uvolněné** oproti propadu BE · jádro hotové |
| BL | Právě běží / Export UI + testy KT50 | OK · TB 3.–4. 12. |

Kritická cesta: **Export + Právě běží → testy KT50 → nasazení 14. 12.**

## Handoffy (zbývá)

1. Export data API → Export UI
2. Live / Právě běží
3. Testy UC/UI → bugfix
4. Nasazení KT51

## Rizika

- Export a Právě běží ještě nejsou — musí stihnout před testy / nasazením.
- DigiDoc údržba bere DS kapacitu souběžně.
- Prototyp už není zdroj pravdy — platí produkční kód.

## Osa

1. 12. ráno · jste tady (2. den KT49). Jádro výrobních časů hotové; DS doladil report counts, paging a FE polish. Zbývá Export XLSX a Právě běží. DS/ŠJ: DigiDoc údržba mimo plán časů.
