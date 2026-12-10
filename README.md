# Wayback Research – before/after imagery downloader

Download **Esri World Imagery Wayback** images for your own area (a KML file) at two dates,
saved as small, aligned 2 km pieces that are easy to open in Python or QGIS.

- You draw your area in Google Earth / My Maps / QGIS and save it as a KML.
- The notebook downloads it **in small chunks that are saved as they finish**, so a crash,
  a closed laptop or a lost connection never loses the whole download. Just run it again.
- `configs/aoi_tracker.csv` records every KML: what is done, what is not, and the results,
  so nobody downloads the same area twice.

## Folders

```
wayback-research/
├─ README.md   .gitignore   .gitattributes   .env.example
├─ env/                     requirements.txt + SETUP.md
├─ configs/
│   ├─ default.yml          zoom, resolution, chunk size, workers, size limit, default dates
│   ├─ aois/                everyone's KML files (committed, small)
│   └─ aoi_tracker.csv      one row per KML: status + results (committed)
├─ notebooks/
│   ├─ 00_start_here.ipynb  what this is, how to make a KML, environment check
│   ├─ 01_download.ipynb    scan KMLs -> plan -> download -> update tracker
│   └─ 02_review.ipynb      look at the results, before/after side by side
└─ data/                    NOT in git: data/<kml_name>/{chunks, pieces, review, manifest.json}
```

## First time

Follow `env/SETUP.md` (about 10 minutes).

## Every time you work

1. `git pull` – get the newest KMLs and tracker.
2. Put your KML in `configs/aois/` (see `00_start_here.ipynb` for how to make one).
3. Open `notebooks/01_download.ipynb`, keep `DRY_RUN = True`, **Run All**, read the plan.
4. If the plan looks right, set `DRY_RUN = False` and **Run All** again.
   If it stops for any reason, just run it again: finished chunks are kept.
5. Open `notebooks/02_review.ipynb` to look at the result.
6. Share your KML and the tracker (never the images):
   ```
   git add configs/
   git commit -m "add <your site> KML and tracker update"
   git push
   ```

## Rules

- **Small areas.** One site per KML, at most 25 km² (about 5 km × 5 km). Bigger KMLs are
  blocked by the notebook; split them into several files.
- **Never commit images.** `data/` is ignored by git. Images stay on your computer
  (the tracker says who has which data, and where).
- **Don't edit `aoi_tracker.csv` in Excel.** Excel changes dates and can break the file.
  Only the notebook writes it. Change dates in the notebook settings cell instead.
- **Be gentle with the server.** Keep `workers` at 4 or less in `configs/default.yml`.
- The imagery belongs to Esri and its providers. Check Esri's terms of use before
  using or sharing it.

## What you get for each KML

```
data/<kml_name>/
├─ pieces/r000_c000_before.tif   2 km × 2 km, 0.5 m/px, UTM, clipped to your KML
├─ pieces/r000_c000_after.tif    same grid as the "before" piece -> pixel-to-pixel aligned
├─ before.vrt  after.vrt         open these in QGIS to see all pieces as one image
├─ pieces.geojson                outline + name of every piece
├─ chunks/                       raw downloaded chunks (can be deleted when you are happy)
├─ review/                       PNGs made by 02_review
└─ manifest.json                 releases, capture dates, zoom, tile counts, who, when
```
