# Khet Sathi

**Khet Sathi** means "field friend" in Nepali. It is a phone website that helps small farmers choose what to grow, and
when, in each part of their field, from free NASA satellite and weather records. It starts in Nepal and can be set up
for a field anywhere.

**Live site: https://nasa-khet-sathi-site.vercel.app** (best on a phone; Nepali first, tap **EN** for English)

<p>
  <img src="docs/images/home.webp" width="230" alt="Home screen: Know your land. Plan your season.">
  <img src="docs/images/parts.webp" width="230" alt="The farm in 9 parts, drawn on a drone photo">
  <img src="docs/images/next-3-months.webp" width="230" alt="Next 3 months: the suggestion is to keep growing wheat">
</p>

Made for NASA Space Apps 2026, challenge "Field Shift: Adapting Farms with NASA Data".

## Where it stands (15 November 2026)

- The app shows one field: **Kharipati**, a real farm in Bhaktapur, Nepal. Its outline and 9 parts come from an open
  drone map (OpenAerialMap, 5 May 2026).
- Its crops, dates and water source are placeholders until its farmer answers. **No farmer has checked any number yet.**
- Harvest is a percentage of what the field could grow, never tonnes. Every plan is marked for local review: the farmer
  knows their land best.
- Hindi, Bengali, Spanish, French and Swahili are computer drafts, and the app marks them so.
- How we know each number: [HOW_WE_KNOW.md](HOW_WE_KNOW.md), or in the app "For judges: how we know" at the bottom of
  Home. Every check with its result, also those that failed: [records/checks.txt](records/checks.txt).

## Our promise (हाम्रो वाचा)

Nepali first; the Nepali awaits a native speaker's review.

- **हरेक किसानका लागि सधैं निःशुल्क।** Free for every farmer, always.
- **कुनै विज्ञापन छैन, कुनै खाता छैन।** No ads and no accounts.
- **खेतको जानकारी र फोटो फोनमै रहन्छन्।** The field's data and photos stay on the phone: the site never sends them
  anywhere.
- **खुला कोड र खुला डाटा।** Open code and open data, so anyone can check our work or bring it to their own valley.

## What it does

1. It reads more than 20 years of free satellite and weather data for one field.
2. It runs a small model of the field (a "twin") that follows the water in the soil and the crops, day by day, from 2001
   to 2025, with the methods of FAO papers 56 and 33.
3. It tries many crop plans in the twin and scores each one on harvest, water, ground cover and soil.
4. It keeps three plans to show: what the farmer grows now, and two others. Each says why it was chosen, what the
   evidence is, what we don't know, and what to check locally.
5. It writes small JSON files. The website reads only these files.

| Folder | What is in it |
| --- | --- |
| `site/` | The website, exactly as it is served |
| `pipeline/` | Downloads, the twin, the plans, the export to JSON |
| `config/` | The fields, the countries, and every rule and threshold with its source (`rules.yaml`) |
| `scripts/` | One script per step, and the checks |
| `robot/` | The soil probe: firmware, USB bridge, bench test |
| `records/` | Our checks and the credits |

## The NASA data it uses

| Data | What it is used for today |
| --- | --- |
| NASA POWER (daily, model-based) | Temperature, humidity, wind, sunshine for the twin |
| GPM IMERG (daily, 0.1°) | The twin's rain. NASA's rain combines satellites with ground gauges. From 2017 far fewer gauges near our valley fed into it, so the record stepped up; we corrected for it and show both versions |
| HLS (Landsat and Sentinel-2, 30 m) | Greenness: when the field is green or bare, its seasons, a guess at the crops |
| MODIS (250 m) | Compared with HLS only. No number shown uses it: the field is a small part of one MODIS pixel |
| NASADEM (30 m) | The field's height (for evaporation) |
| GRACE / GRACE-FO | Whether stored water in the wider region is falling (not the field's own well) |
| SMAP L4 (soil moisture, model-assisted) | A check on the twin's soil water. SMAP's direct readings (L3) are not good enough over this valley |
| ECOSTRESS | Downloaded, not used in any number yet |
| NEX-GDDP-CMIP6 | Climate change to 2040: 23 climate models, two futures, at the field's 0.25° cell (shared with the valley) |

From outside NASA: ISRIC SoilGrids (how much water the soil holds), ESA WorldCover (cropland), NOAA GHCN-Daily (the
Kathmandu Airport station corrects the temperatures and checks the rain) and, for checking only, CHIRPS rain, GPCC
gauge counts, the normals and bulletins of Nepal's weather office (DHM), and FAOSTAT harvests. Versions and citations:
[records/credits.txt](records/credits.txt).

The checks on rain, monsoon, flood and dry years, groundwater and the 2040 outlook were made for the valley. They apply
to Kharipati because it lies in the same NASA rain and weather cells as the earlier Bhaktapur demo square. The outline,
the greenness, the soil cell, the replay and the plans are the field's own.

## Why there is no backend

People open the site on their own phones while our laptops are off. So everything heavy (the downloads, the twin, the
scoring) runs on a laptop before we publish, and `site/` is plain files: HTML, CSS, JavaScript and JSON. It needs no
server, no login and no key. To look at it on your computer:

```sh
python3 -m http.server 8000 --directory site       # then open http://localhost:8000
```

- **Hosting:** Vercel serves the folder `site/` as it is: no build step, no server functions, no environment variables.
  Every path is relative, so it works at any address; `scripts/check_site.py` checks this.
- **Offline:** after one visit with internet the app opens without it on that phone. `site/sw.js` keeps the copy;
  `scripts/build_offline.py` writes its file list and version, so run it after every change in `site/`.
- **Live probe readings** need the laptop nearby and are never saved for offline use.

## How to run it for a new field

You need Python 3.12 and a free NASA Earthdata login (saved in `~/.netrc`; never in this repository).
For GPM rain, accept the GES DISC data licence on your Earthdata account once.

```sh
python3.12 -m venv .venv
.venv/bin/pip install numpy==2.5.4 pandas==2.3.3 xarray==2026.9.0 pyarrow==26.0.1 PyYAML==6.0.3 \
  jsonschema==4.26.0 requests==2.34.2 matplotlib==3.11.2 pytest==9.2.0 pyet==1.5.0 earthaccess==0.19.0 \
  python-dateutil==2.9.0.post0 h5py==3.16.0 rasterio==1.5.2 scikit-learn==1.9.1 ruptures==1.1.10 \
  pymannkendall==1.4.3 flask==3.1.3 pyserial==3.5
.venv/bin/python -m pytest tests       # tests that need downloaded data are skipped until it is there
```

1. **Describe the field.** Copy `config/fields/demo.yaml` to `config/fields/<id>.yaml`. Set `id`, `name`,
   `lat`, `lon`, the four corners (`polygon`), the download box (`fetch_box`, `bbox`), and the current crops.
   Leave anything you don't know as `null`; the pipeline never guesses it.
2. **Download the data** (each command saves raw files under `data/`, which is never committed):

   ```sh
   .venv/bin/python -m pipeline.fetch.power --field <id>
   .venv/bin/python -m pipeline.fetch.gpm --field <id>
   .venv/bin/python -m pipeline.fetch.nasadem --field <id>
   .venv/bin/python -m pipeline.fetch.grace --field <id>
   .venv/bin/python -m pipeline.fetch.soilgrids_wcs --field <id>   # the soil maps for the whole box
   .venv/bin/python -m pipeline.fetch.appeears submit --field <id>     # MODIS and SMAP, cut by NASA
   .venv/bin/python -m pipeline.fetch.appeears download --field <id>
   .venv/bin/python -m pipeline.fetch.cogwindows --field <id> --set hls_l30 hls_s30
   .venv/bin/python -m pipeline.fetch.ghcn --field <id>                # only if a station is named
   ```

   For a field outside Nepal, `scripts/fetch_field.py --field <id>` runs the downloads it needs in one go; run it again
   after a failure and it goes on where it stopped.

3. **Build everything else** from the downloaded files: the weather, the checks, the plans, the 2040 outlook and the
   website's files.

   ```sh
   .venv/bin/python scripts/run_field.py --field <id>                  # about 20 minutes for the demo
   .venv/bin/python scripts/run_field.py --field <id> --list           # the steps; --from <step> resumes, --only <step> picks
   ```

   It stops at the first step that fails.

Every download writes a "data card" in `data/cards/<id>/` (product, version, units, fill values removed, pixels over
the field), and every export must match `pipeline/export/schema.json`.

## Global, usable everywhere

The twin, the plans and the site are the same everywhere. What depends on the country (rain classes, dry spells, rain
gauges, crop calendar, months, language, area units, fertiliser notes) is in one file per country, each setting with its
source: `config/countries/NP.yaml` for Nepal, `config/countries/default.yaml` where a country has no file yet.

One command makes a site for one field:

```sh
.venv/bin/python scripts/make_site.py --lat -18.834 --lon 47.437 --size-m 60 --name "A field" \
    --country Madagascar --country-code MG --aez 004 --rotation rice,potato --out ../my-site --dry-run
```

It writes the field's settings (anything unknown is left as a TODO, never guessed), downloads the public data, runs
every step, and writes a folder of plain files to host on GitHub Pages, Vercel or Netlify. `--dry-run` only prints the
plan. A new field takes about 3 to 4 hours, nearly all of it downloads.

It was used for a placeholder field in Madagascar (`config/fields/ambohidratrimo.yaml`), which is on the site under
"See every field on a world map". Screens that need Nepal's own records say "Not ready yet" there, and the
`--short-record` option is not ready.

| Works anywhere | Nepal only |
| --- | --- |
| The NASA datasets (their coverage limits are in `rules.yaml` `global_use.coverage`) | The records and checks of Nepal's weather office (DHM) |
| The twin: soil water, crops, harvest as a share of the field's best | Bikram Sambat months |
| The test for a step in NASA's rain record when fewer gauges feed it | The Nepali texts |
| The replay of past years, and a label on every answer (VERIFIED, ESTIMATE, NOT YET VERIFIABLE) | Ropani, Nepal's land unit |

## What isn't done yet

- **The farmer's own answers:** real crops and dates, local rain readings, a measured soil value. After that we plan to
  test the advice with 10 to 20 farmers through a cooperative for one season.
- **The rice pond:** rain-fed rice runs as a free-draining soil bucket, so the water a bunded paddy holds above field
  capacity is not kept.
- **A season outlook:** NASA's GEOS-S2S gives only raw monthly numbers, and the published skill of seasonal forecasts at
  this field (IRI's NMME-based ones) is about zero for December to May. We leave it out until its skill here is shown.
- **Pea and cabbage after rice** are named on the plan screens as "not tested yet": the model has not run them.
- **Fertiliser amounts:** the app says to ask your agriculture office. The government paper we wanted to quote could not
  be opened, and the government replaced the old one-size rice rate in 2022.
- **A learned correction** (`scripts/run_memory.py`) did not beat the plain model on Kharipati for years it had not seen,
  so it is not used.
- **Later:** a whole valley prepared in advance, a printable page for agriculture advisers, a check of each season's
  advice against what really happened, the 2040 outlook rebuilt after the rain correction, a hosted service for new
  fields, and reaching farmers through cooperatives and women's groups, since many farms are run by women.

## Credits

- **Data and methods:** NASA (POWER, GPM, HLS, MODIS, SMAP, NASADEM, ECOSTRESS, GRACE-FO, NEX-GDDP-CMIP6), ISRIC, ESA,
  NOAA NCEI and FAO. Exact products, versions and citations are in [records/credits.txt](records/credits.txt).
- **Design:** the screens follow our UI teammate's design (`design/`).
- **Drone photo of Kharipati** (also in the screenshots above): Rabi Shrestha, OpenAerialMap, CC BY 4.0.
- **Libraries, fonts and images:** listed in [records/credits.txt](records/credits.txt); the Python versions are pinned
  in the install line above.

## Licence

The code is under the MIT licence ([LICENSE](LICENSE)). The data and texts we use keep their own licences
and terms, for example CC BY 4.0 for ESA WorldCover and SoilGrids. Some are for non-commercial use or have no
open licence (the airport station's values, quotes from FAO publications, DHM's tables): they are not covered
by the MIT licence. See [records/credits.txt](records/credits.txt) for each
source and how to cite it.
