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

## Evidence rule

The chapter is the only source for the Donald column and for every description. Where Donald
names a people directly the popup says so; where a value is an inference from a named group or a
culture-area generalisation, the description says which; and cells the chapter does not speak to
are left *Unknown* or *Not stated* rather than guessed. The Wikipedia, D-PLACE and Glottolog links
in each popup are for identification only — no claim on the map rests on them.

## Publishing this on GitHub Pages

1. Create a **public** repository and upload these files to its root.
2. **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   branch `main`, folder `/ (root)`. Save.
3. After a minute or two the map is live at `https://USERNAME.github.io/REPO/`.

## Embedding in Google Sites

Google Sites cannot host an HTML file of its own, so publish to GitHub Pages first, then embed
the resulting URL. In the Sites editor: **Insert → Embed → By URL**, paste
`https://USERNAME.github.io/REPO/`, choose **Whole page**, Insert, then drag the box tall.

If you want more control, use **Insert → Embed → Embed code** instead and paste:

```html
<style>html,body{margin:0;padding:0;height:100%}</style>
<iframe src="https://USERNAME.github.io/REPO/"
        title="Slavery & Slave Integration in Indigenous North America"
        style="width:100%;height:100%;min-height:760px;border:0;display:block"
        loading="lazy" allowfullscreen></iframe>
```

Give the embed at least ~760 px of height: the legend panel is full-height, and in a short frame
it crowds out the map. Readers can collapse it with the **–** button at its top right.

## Sources

- Leland Donald, "Slavery in Indigenous North America", in David Eltis & Stanley L. Engerman (eds.),
  *The Cambridge World History of Slavery, Volume 3: AD 1420–AD 1804* (Cambridge University Press, 2011), ch. 9.
- Jorgensen, J. G. (1980). *Western Indians: Comparative Environments, Languages, and Cultures of
  172 Western American Indian Tribes*. San Francisco: W. H. Freeman.
  D-PLACE dataset: <https://d-place.org/contributions/WNAI> (CC BY-NC 4.0).
- Basemaps: Esri World Physical Map (Esri, US NPS); OpenTopoMap (CC-BY-SA) / OpenStreetMap
  contributors; CARTO. Offline basemap: Natural Earth (public domain).
