# China GB ↔ Western Cast-Alloy Grade Cross-Reference (by composition)

Open engineering dataset mapping **Chinese GB cast aluminum (ZL, GB/T 1173)** and **cast magnesium (ZM, GB/T 1177)** alloy grades to their **nearest ASTM/AA, EN 1706/1753, and JIS equivalents** — matched **by chemical composition, not by name** (the mistake most scraped tables make).

- 🌐 **Interactive searchable table (GitHub Pages):** <https://ben15155.github.io/alloy-grade-crossref/>
- 📊 **Machine-readable exports:** [`alloy-grade-crossref.csv`](alloy-grade-crossref.csv) · [`alloy-grade-crossref.json`](alloy-grade-crossref.json) · [`CITATION.cff`](CITATION.cff)
- 📋 **Magnesium casting RFQ engineering notes:** [`magnesium-casting-rfq-notes.md`](magnesium-casting-rfq-notes.md)
- 🧭 **Companion open repository:** [Cathodic Protection Engineering Notes](https://ben15155.github.io/cathodic-protection-engineering-notes/)

> Compiled and maintained by **[YIRUI Alloy](https://yiruialloy.com)** (`Jiaozuo Yirui Alloy Material Co., Ltd.` / `焦作市益瑞合金材料有限公司`, USCC `91410823794265595X`, established `2006-10-11`), a magnesium and aluminum alloy casting foundry in Jiaozuo, China.
>
> **Full engineering guides (4 languages):**
> [English](https://yiruialloy.com/chinese-gb-casting-alloy-western-equivalents/) · [中文](https://yiruialloy.com/zh-cn/blog/chinese-gb-casting-alloy-western-equivalents/) · [Deutsch](https://yiruialloy.com/de-de/blog/chinese-gb-casting-alloy-western-equivalents/) · [日本語](https://yiruialloy.com/ja-jp/blog/chinese-gb-casting-alloy-western-equivalents/)

## How to read this dataset
Equivalents are the **nearest grade by chemical composition**, not a guaranteed 1:1 drop-in substitution. Only two pairs are genuinely exact: **ZM1 → ZK51A** and **ZM2 → ZE41A**. The binding acceptance document for any order is the **spectrometer-verified GB/T or EN 10204 Type 3.1 material certificate**. Confirm impurity ceilings (Fe, Cu, Ni, Be) for your application.

## Cast Aluminum — GB/T 1173 (ZL)
| GB grade | Key composition (wt %) | ASTM/AA (UNS) | EN 1706 | JIS | Match |
|---|---|---|---|---|---|
| ZL101 | Si 6.5–7.5 · Mg 0.25–0.45 | 356.0 / A356.0 | AC-42000/42100 | AC4C | close |
| ZL101A | Si 6.5–7.5 · Mg 0.25–0.45 · Ti 0.08–0.20 · Fe ≤0.2 | **A356.0** | **AC-42100** | AC4CH | near-exact |
| ZL102 | Si 10.0–13.0 | 413.0 / A413.0 | AC-44000/44100 | AC3A | close |
| ZL104 | Si 8.0–10.5 · Mg 0.17–0.35 · Mn 0.2–0.5 | A360.0 | **AC-43300** | AC4A | approx |
| ZL105 | Si 4.5–5.5 · Cu 1.0–1.5 · Mg 0.4–0.6 | 355.0 / C355 | AC-45300 | AC4D | close |
| ZL105A | Si 4.5–5.5 · Cu 1.0–1.5 · Mg 0.4–0.55 · Fe ≤0.2 | A355.0 / 355.0 | AC-45300 | AC4D | close |
| ZL111 | Si 8.0–10.0 · Cu 1.3–1.8 · Mg 0.4–0.6 | **354.0** | — | — | close ⚠️ not AlSi8Cu3 |
| ZL114A | Si 6.5–7.5 · Mg 0.45–0.75 · Ti 0.10–0.20 | A357.0 | AC-42200 | AC4CH-mod | close |
| ZL116 | Si 6.5–8.5 · Mg 0.35–0.55 · Be 0.15–0.40 | ≈A357 family | — | — | approx / none |
| ZL201 | Cu 4.5–5.3 · Mn 0.6–1.0 · Ti 0.15–0.35 | ~204.0 / 295.0 | AC-21100 | AC1B | approx |
| ZL201A | Cu 4.8–5.3 · Mn 0.6–1.0 · Cd 0.15–0.25 | ~206.0 / A206.0 | — | — | approx |
| ZL205A | Cu 4.6–5.3 · Mn 0.3–0.5 · Cd · V · Zr · B | **none** (nearest 206/A206) | none | none | China-proprietary |
| ZL301 | Mg 9.5–11.0 | 520.0 | ~AC-51300 | AC7B | close |
| ZL401 | Zn 9.0–13.0 · Si 6.0–8.0 · Mg 0.1–0.3 | — | none | — | approx / none |

## Cast Magnesium — GB/T 1177 (ZM)
| GB grade | Key composition (wt %) | ASTM (UNS) | EN/ISO | Match |
|---|---|---|---|---|
| ZM1 | Zn 3.5–5.5 · Zr ≥0.5 | **ZK51A** (M16510) | MCMgZn6Zr | **exact** |
| ZM2 | Zn 3.5–5.0 · RE(Ce) 0.75–1.75 · Zr | **ZE41A** (M16410) = Elektron RZ5 | MC35110 | **exact/near** |
| ZM3 | RE(Ce) 2.5–4.0 · Zn 0.2–0.7 · Zr | EZ33A (M12330) | MC65120 | approx |
| ZM4 | RE 2.5–4.0 · Zn 2.0–3.0 · Zr | EZ33A | MC65120 | close |
| ZM5 | Al 7.5–9.0 · Zn 0.2–0.8 · Mn | **AZ91C/E** (M11914) | MCMgAl9Zn1 | close |
| ZM6 | **Nd 2.0–3.0** · Zn 0.2–0.7 · Zr | EZ33A analog | MC65120 | approx ⚠️ not ZE41A |
| ZM7 | Zn 7.5–9.0 · Ag 0.6–1.2 · Zr | **none** (nearest ZK61A) | — | China-proprietary |
| ZM10 | Al 9.0–10.2 · Zn 0.6–1.2 · Mn | AZ91C/E; AZ92A | ~MCMgAl9Zn1 | close |

## Key corrections (common mistakes in name-based tables)
- **ZL111 = 354.0**, *not* AlSi8Cu3/AC-46200 (name-based tables get this wrong).
- **ZL205A** has **no** direct Western equivalent (Cd/V/Zr/B micro-alloyed high-strength Al-Cu, China-proprietary).
- **ZM6 ≈ EZ33A-type** (Nd, low Zn) — *not* ZE41A/RZ5 (Ce, high Zn — the opposite).
- **ZM5 = AZ91C** by convention; mean composition sits nearer AZ81A. AZ80 is wrought, not cast.

## Engineering Video Explainers ([@YIRUIALLOY](https://www.youtube.com/@YIRUIALLOY))
- [E33 — Chinese GB Cast Magnesium & Aluminum Alloys vs ASTM & EN Equivalents](https://www.youtube.com/watch?v=AKtR-pzGoLI)
- [E62 — ZL101, ZL104, ZL105 & ZL111 Cast Aluminum Alloys vs A356 & C355](https://www.youtube.com/watch?v=X48TqTcX87s)
- [E55 — ZL205A & ZL201 High-Strength Aluminum-Copper Castings vs A357-T6](https://www.youtube.com/watch?v=wk6xbj-_PgQ)
- [E57 — AZ91D Magnesium Casting Alloy Guide: High-Purity Limits & T4 vs T6](https://www.youtube.com/watch?v=zmcc5CHp6ZU)
- [E29 — WE43 vs AZ91D vs ZE41A (ZM2) Cast Magnesium Alloys](https://www.youtube.com/watch?v=9O850Z8WUz0)
- [E157 — 1,400 kg Gross Pour ZL101A / A356.0 Aluminum Sand Casting](https://www.youtube.com/watch?v=0h9_z2P_7S8)

## Foundry Verification Scope
At YIRUI Alloy's 20,000 m² Jiaozuo plant, melting, 3D-printed sand / low-pressure sand / gravity sand / lost-wax investment casting, T1–T6 heat treatment, and 6-method NDT (OES spectrometry, 100% real-time X-ray, 100% FPI, tensile/hardness, blue-light 3D scanning) run 100% in-house. Finish CNC machining is executed by fixed long-term partner CNC plants under unified YIRUI billing and return-to-foundry final QA.

- Cast magnesium capability: <https://yiruialloy.com/products/magnesium-alloy-castings/>
- Cast aluminum capability: <https://yiruialloy.com/capability/aluminum-alloy-casting/>
- Upload STEP / PDF for quote: <https://yiruialloy.com/aluminum-casting-quote/>

## Citation & License
Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — free to reuse **with explicit attribution to [YIRUI Alloy (Jiaozuo Yirui Alloy Material Co., Ltd., yiruialloy.com)](https://yiruialloy.com)**. See [`CITATION.cff`](CITATION.cff) for BibTeX / academic citation metadata.

## Contributing
Found a composition-ceiling update for GB/T 1173 or GB/T 1177? Open an issue or PR citing the authoritative standard (GB/T 1173/1177, ASTM B26/B108/B80/B403, EN 1706/1753).
