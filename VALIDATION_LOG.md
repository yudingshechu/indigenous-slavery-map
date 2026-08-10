# Validation & revision log
### Slavery & Slave Integration in Indigenous North America — interactive map

Source of record: **Leland Donald, "Slavery in Indigenous North America", *The Cambridge World
History of Slavery*, vol. 3, ch. 9, pp. 217–247** (the supplied PDF).
Dataset of record: **D-PLACE / Jorgensen 1980 "Western Indians" (WNAI)**, via `df_base.csv`
(<https://d-place.org/contributions/WNAI>).

Evidence rule applied throughout: the chapter is the only source for the Donald column and for
every description. External links are for identification only.

---

## 1. WNAI column — verified, unchanged

Every WNAI-derived value was recomputed from `df_base.csv` and compared to the map:

| check | result |
|---|---|
| 172 society names matched to CSV | 172 / 172, no orphans either way |
| `w_status` vs `slave_holding` × `slaving_adopt_Can_naturalize` | **100% consistent** |
| `w_integ` vs `slaving_adopt_Can_naturalize` | **100% consistent** |
| `w_raid` vs `raiding_slave_raid` | **100% consistent** (NA → "Unknown") |
| coordinates vs `Lat`/`Long` | **0 mismatches** (tolerance 0.02°) |
| `NA` handling (Coos, Galice Creek, Kalispel, Modoc, S. Miwok, Uintah Ute, Wimonuch Ute, Zuni) | correct |

No change was required to the WNAI column, to coordinates, or to marker geometry.

## 2. Descriptions — all 55 rewritten against the chapter

All 55 distinct description blocks (specific / group / culture-area) were rewritten so that each
statement is traceable to the chapter, and so that the *evidential status* of each is explicit.
Substantive corrections, as opposed to enrichment:

- **Northwest Coast strata percentages** were ambiguous ("titleholders, commoners and slaves
  (5–25%)"). Donald gives two separate figures: titleholders *fewer than 25%*, slaves *5% to
  occasionally 25%*. Now stated separately.
- **Chinookan peoples** were presented as "discussed as a group". Donald never names them; the
  block now says so and identifies the reasoning as a network/culture-area inference.
- **Modoc** were given the Klamath's status. Donald names only the Klamath; now flagged and the
  status withheld.
- **Makah** were described as "West-coast Vancouver Island peoples" — they are on the Olympic
  Peninsula. The shared Nootkan block now covers both.
- **Catawba** were called "a Piedmont people", which is not in the chapter; replaced with what
  Donald actually cites Merrell for.
- **Interior Athapaskan** blocks conflated central-BC groups with Donald's stated range (interior
  Alaska, Yukon, northern BC); now distinguished, and his point that interior peoples were the
  *destination* of the coast→interior slave trade (driven, on his best hypothesis, by smallpox
  losses) has been added.
- **Yurok** gained the figures and mechanics Donald supplies: debt slaves under 1% of a typical
  community, children of a debt-slave couple belonging to the owner, runaways unable to find refuge.
- **Iroquois, Huron, Cherokee, Tutchone, Navajo, Cahokia, Piegan** gained Donald's specific
  figures and, where he takes a side (against Starna & Watkins on Iroquois adoption, against
  Perdue on Cherokee captive labour), his position is now stated as his.

## 3. Donald column — 36 cell corrections

Each is a retreat from an over-reading of the chapter, not a new claim.

| society | field | was | now |
|---|---|---|---|
| Acoma | `d_integ` | Unknown (SW adoption pattern) | **Not stated** |
| Agaiduka Shoshone | `d_status` | No Slaves | **Slaves: Unknown** |
| Agaiduka Shoshone | `d_raid` | Yes (traded captives) | **Yes (traded captives; also raided)** |
| Agaiduka Shoshone | `d_integ` | No | **Not stated** |
| Bohogue Shoshone | `d_status` | No Slaves | **Slaves: Unknown** |
| Bohogue Shoshone | `d_raid` | Yes (traded captives) | **Yes (traded captives; also raided)** |
| Bohogue Shoshone | `d_integ` | No | **Not stated** |
| Cochiti | `d_integ` | Unknown (SW adoption pattern) | **Not stated** |
| Hopi | `d_integ` | Unknown (SW adoption pattern) | **Not stated** |
| Hukundika Shoshone | `d_status` | No Slaves | **Slaves: Unknown** |
| Hukundika Shoshone | `d_raid` | Yes (traded captives) | **Yes (traded captives; also raided)** |
| Hukundika Shoshone | `d_integ` | No | **Not stated** |
| Isleta | `d_integ` | Unknown (SW adoption pattern) | **Not stated** |
| Jemez | `d_integ` | Unknown (SW adoption pattern) | **Not stated** |
| Lower Chinook | `mention` | As a group | **Regional umbrella** |
| Lower Chinook | `scope` | group | **umbrella** |
| Modoc | `d_status` | Slaves: Not Integrated | **Slaves: Unknown** |
| Modoc | `d_raid` | Yes | **Not stated** |
| Modoc | `mention` | As a group | **Regional umbrella** |
| Modoc | `scope` | group | **umbrella** |
| Modoc | `people` | Klamath/Modoc | **Modoc (Klamath's neighbours)** |
| Nambe Tewa | `d_integ` | Unknown (SW adoption pattern) | **Not stated** |
| San Ildefonso Tewa | `d_integ` | Unknown (SW adoption pattern) | **Not stated** |
| San Juan Tewa | `d_integ` | Unknown (SW adoption pattern) | **Not stated** |
| Santa Ana Keres | `d_integ` | Unknown (SW adoption pattern) | **Not stated** |
| Santa Clara Tewa | `d_integ` | Unknown (SW adoption pattern) | **Not stated** |
| Santo Domingo Keres | `d_integ` | Unknown (SW adoption pattern) | **Not stated** |
| Sia Keres | `d_integ` | Unknown (SW adoption pattern) | **Not stated** |
| Taos | `d_integ` | Unknown (SW adoption pattern) | **Not stated** |
| Wind River Shoshone | `d_status` | No Slaves | **Slaves: Unknown** |
| Wind River Shoshone | `d_raid` | Yes (traded captives) | **Yes (traded captives; also raided)** |
| Wind River Shoshone | `d_integ` | No | **Not stated** |
| Wishram | `mention` | As a group | **Regional umbrella** |
| Wishram | `scope` | group | **umbrella** |
| Zuni | `d_integ` | Unknown (SW adoption pattern) | **Not stated** |
| Kiowa | `d_integ` | Yes (into top ranks) | **Yes — adopted into 3rd rank** |

The **Kiowa** correction reverses a substantive error: Donald says captives were adopted *by* the
two highest ranks but were themselves placed in the **third**, able to rise only to the second.
The four **Shoshone** entries had asserted "No Slaves", which the chapter nowhere supports — it
describes them only as captive traders and as raid victims. After these changes no society carries
"No Slaves" in the Donald column, which is itself accurate: the chapter never makes that claim of
any people.

## 4. Reference links added

283 links across **108 records** — every record Donald discusses (directly, as a group, as a
regional umbrella, or as a non-WNAI people). The 85 grey "WNAI only" societies get none, as
requested.

- **Wikipedia** — one article per people, hand-matched, then machine-validated: no redlinks, no
  disambiguation pages, canonical (post-redirect) titles used.
- **D-PLACE** — `d-place.org/society/{soc_id}`, the exact dataset record behind the WNAI column.
- **Glottolog** — `glottolog.org/resource/languoid/id/{glottocode}`, from the CSV's own glottocodes.

**All 259 distinct URLs were HTTP-checked: 259 / 259 return 200.**

Also added from the D-PLACE record: each society's **modern preferred name** where it differs from
Jorgensen's 1980 label (87 societies — e.g. Bella Bella Kwakiutl → *Heiltsuk*, Upper Thompson →
*Nlaka'pamux*, Southern Okanagon → *Syilx*, Karok → *Karuk*), plus the D-PLACE language and family.
The old unlabelled `lang` value is now marked on hover as the WNAI language-*neighbour* grouping,
not a genealogical classification — it mislabels Klamath and Modoc as "Sahaptian".

## 5. Build check

Both files: DATA parses as valid JSON (193 records); all `w_status` / `d_status` / `mention`
values remain inside the legend filter vocabularies (no silently hidden markers); 209 SVG
elements render; **0 JavaScript errors**; the offline build issues **0 network requests**.
