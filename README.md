# Slavery & Slave Integration in Indigenous North America

An interactive map of slave-holding, slave-raiding and captive integration across
193 indigenous North American societies, showing **two independent readings side by side**:

- **WNAI** — the D-PLACE "Western Indians" ethnographic dataset (Jorgensen 1980), all 172 sampled societies.
- **Donald** — values read from Leland Donald, "Slavery in Indigenous North America",
  *The Cambridge World History of Slavery*, vol. 3, ch. 9, pp. 217–247 — plus 21 peoples
  Donald discusses that fall outside the WNAI sample.

| file | what it is |
|---|---|
| `index.html` | the map (loads Leaflet and terrain basemaps from CDNs) |
| `offline.html` | identical data, with Leaflet and a Natural Earth basemap inlined — **zero network requests** |
| `VALIDATION_LOG.md` | full audit trail of how the map was checked against the chapter and the dataset |

## On the map

- **Find a society** — type a name, a Donald grouping, a language-neighbour group, a culture area
  or one of the dataset's alternate spellings (*Paipai*, *Lemhi*, *Heiltsuk*); pick a hit and the
  map flies to it and opens its card.
- **Two codings per point** — switch the colouring between the WNAI values and the chapter reading.
- **Donald group outlines** — dashed loops around the societies Donald treats as one group.
- **Language-neighbour groups** — optional shading by the WNAI neighbour grouping used by
  Towner et al. (2012); click a group in the legend to zoom to it.
- **Today's borders** — an optional overlay of present-day country and state / province
  boundaries with place names, purely to help locate the historical points.

## Evidence rule

The chapter is the only source for the Donald column and for every description. Where Donald
names a people directly the popup says so; where a value is an inference from a named group or a
culture-area generalisation, the description says which; and cells the chapter does not speak to
are left *Unknown* or *Not stated* rather than guessed. The Wikipedia, D-PLACE and Glottolog links
in each popup are for identification only — no claim on the map rests on them.

## Sources

- Leland Donald, "Slavery in Indigenous North America", in David Eltis & Stanley L. Engerman (eds.),
  *The Cambridge World History of Slavery, Volume 3: AD 1420–AD 1804* (Cambridge University Press, 2011), ch. 9.
- Jorgensen, J. G. (1980). *Western Indians: Comparative Environments, Languages, and Cultures of
  172 Western American Indian Tribes*. San Francisco: W. H. Freeman.
  D-PLACE dataset: <https://d-place.org/contributions/WNAI> (CC BY-NC 4.0).
- Towner, M. C., Grote, M. N., Venti, J., & Borgerhoff Mulder, M. (2012). Cultural macroevolution
  on neighbor graphs: vertical and horizontal transmission among Western North American Indian
  societies. *Human Nature*, 23(3), 283–305. <https://doi.org/10.1007/s12110-012-9142-z> —
  the source of the language-neighbour grouping used for the language shading.
- Basemaps: Esri World Physical Map (Esri, US NPS); OpenTopoMap (CC-BY-SA) / OpenStreetMap
  contributors; Esri World Light Gray Base (Esri, HERE, Garmin, OpenStreetMap contributors). Modern boundary overlay: Esri World Boundaries and Places.
  Offline basemap: Natural Earth (public domain).
