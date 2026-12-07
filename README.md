# US County Atlas: raw source data

These are the original official downloads behind [US County Atlas](https://github.com/Nooguri13/us-county-atlas), a project by **Sai Rithwik Nooguri**. The archives are split into parts of 90 MB or less to stay under GitHub's 100 MB file limit.

| Archive | Contents |
|---|---|
| `raw-places.tar.gz` | Census ACS 2019–2023 5-year tables and the gazetteer for every US place (city-level indicators) |
| `raw-timeseries.tar` | BEA CAINC/CAEMP (1969+), BLS LAUS (1990+), NHTSA FARS (1975–2023), Census population estimates (1970+) |
| `raw-updates-2025.tar.gz` | Newer releases: Census population estimates through 2025, BLS LAUS 2025, NHTSA FARS 2024, BEA CAINC4/CAINC30/CAEMP25N, and Census ZIP Code Tabulation Area gazetteer and relationship files |
| `raw-other.tar.gz` | County Health Rankings, BLS QCEW, FEMA National Risk Index, Census cartographic boundaries and Jacksonville JaxGIS Property Use aggregates |

## Restore

```bash
cat raw-places.tar.gz.part* > raw-places.tar.gz
cat raw-timeseries.tar.part* > raw-timeseries.tar
cat raw-other.tar.gz.part* > raw-other.tar.gz
cat raw-updates-2025.tar.gz.part* > raw-updates-2025.tar.gz
sha256sum -c SHA256SUMS
tar -xzf raw-places.tar.gz && tar -xf raw-timeseries.tar && tar -xzf raw-other.tar.gz && tar -xzf raw-updates-2025.tar.gz   # creates raw/
```

Place the resulting `raw/` folder in the root of the `us-county-atlas` repo, then run the scripts in `scripts/`.

The parcel-level Jacksonville cache (`raw/jax/points.json`) is deliberately left out. Run `python3 scripts/build_jax_hex.py` to rebuild it from the City's official parcel service.
