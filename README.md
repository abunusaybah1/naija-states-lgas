# nigeria-states-lgas

A single, self-hosted, dependency-free JSON dataset of Nigeria's 36 states + the Federal Capital Territory, their capitals, geopolitical zones, state codes, and all 774 Local Government Areas.

No API, no rate limits, no uptime risk — just a static file you commit into your own project or host on GitHub Pages / Vercel / Netlify.

## Files

| File | Contents |
|---|---|
| `nigeria-states-lgas.json` | Full dataset: states, capitals, zones, codes, and every LGA per state |
| `nigeria-states-lite.json` | Same metadata, without the `lgas` arrays — smaller payload for simple state dropdowns |

## Structure

```json
{
  "meta": {
    "country": "Nigeria",
    "total_states": 37,
    "total_lgas": 774,
    "total_geopolitical_zones": 6
  },
  "geopolitical_zones": [
    { "name": "North Central", "states": ["Benue", "FCT", "..."] }
  ],
  "states": [
    {
      "name": "Abia",
      "slug": "abia",
      "code": "AB",
      "capital": "Umuahia",
      "geopolitical_zone": "South East",
      "lga_count": 17,
      "lgas": ["Aba North", "Aba South", "..."],
      "is_fct": false
    }
  ]
}
```

## Usage

Just import it — no fetch, no network call, no downtime risk:

```javascript
import nigeriaData from "./nigeria-states-lgas.json";

const states = nigeriaData.states.map(s => s.name);
const lagosLgas = nigeriaData.states.find(s => s.name === "Lagos").lgas;
const northCentralStates = nigeriaData.geopolitical_zones
  .find(z => z.name === "North Central").states;
```

## Notes

- The Federal Capital Territory (Abuja) is administered as a special territory rather than a state, but is included as a top-level entry (`is_fct: true`) since most applications treat it the same way as a state for form/selection purposes. Its 6 Area Councils are listed under `lgas` for structural consistency.
- State and LGA names are sorted alphabetically.
- `code` follows the ISO 3166-2:NG two-letter state code convention.
- LGA source data: [temikeezy/nigeria-geojson-data](https://github.com/temikeezy/nigeria-geojson-data) (MIT licensed). Capitals, zones, and codes added on top of that base data.

## License

MIT — free to use, modify, and redistribute.
