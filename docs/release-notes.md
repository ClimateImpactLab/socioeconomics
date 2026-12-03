# Release notes: Climate Compensation panel

This release builds the Climate Compensation socioeconomic panel and its
aggregation cache. It runs natively on macOS arm64. Not in Docker:
`env/Dockerfile` builds from a linux-64 lock, so its image is Linux x86_64 on
any host, and on Linux the geometry cleaning gives different values in 34
impact regions.

## Requirements

- macOS on Apple silicon.
- R 4.2.2 for arm64, from the
  [CRAN installer](https://cran.r-project.org/bin/macosx/big-sur-arm64/base/R-4.2.2-arm64.pkg).
- Xcode Command Line Tools, and Homebrew `abseil`, `openssl@3`, `pkg-config`.
- About 4 GB of free disk and 8 GB of memory.

## Environment

`env/renv-osx-arm64.lock`: 57 packages, R 4.2.2, CRAN.

- sf 1.0-16, CRAN binary, with GDAL 3.5.3 built in. GDAL decides how the
  shapefile's rings are read. GDAL 3.9 to 3.13 (conda-forge) read 13 of the 34
  sensitive regions differently from 3.5.3.
- s2 1.1.9 or later is required: s2 1.1.6 cleans 8 of the 34 regions
  differently. CRAN's binary for R 4.2 is 1.1.6, so s2 1.1.11 (and wk 0.9.5)
  are built from source. Every other package is a CRAN binary.

With current Command Line Tools, R 4.2.2 does not find the C++ standard
headers. The source build needs this Makevars:

```
cat > ~/Makevars.r422 <<'EOF'
SDK = /Library/Developer/CommandLineTools/SDKs/MacOSX.sdk
CXXFLAGS += -isysroot $(SDK) -I$(SDK)/usr/include/c++/v1
CXX11FLAGS += -isysroot $(SDK) -I$(SDK)/usr/include/c++/v1
CXX14FLAGS += -isysroot $(SDK) -I$(SDK)/usr/include/c++/v1
CXX17FLAGS += -isysroot $(SDK) -I$(SDK)/usr/include/c++/v1
EOF
```

From the repository root, with R 4.2.2's `Rscript`:

```
Rscript -e 'install.packages("renv", repos = "https://cloud.r-project.org")'
Rscript -e 'renv::activate()'
R_MAKEVARS_USER=~/Makevars.r422 \
  Rscript -e 'renv::restore(lockfile = "env/renv-osx-arm64.lock", prompt = FALSE)'
```

`renv::activate()` writes `.Rprofile` and `renv/`. Both are in `.gitignore`.
Do not commit them.

## Inputs

From the repository root:

```
Rscript data/get_data.R
```

It works in `../source_data` (the `source_dir` in `data/manifest.yml`),
downloads what it can, checks every file against the manifest's md5, and stops
naming anything missing. Sources, links and DOIs are in `docs/SOURCES.md`.

- `pwt110.xlsx` and the three `Kummu/` files are downloaded by the script.
- The two SSP snapshots come from
  [Box](https://uchicago.app.box.com/folder/370257208440?s=fj67ryjmhfg22lgfx16qc9sska2a84v1)
  and go under `ssp_book_snapshots/`.
- The WPP 2024 workbook comes from the
  [UN downloads page](https://population.un.org/wpp/downloads).
- Also checked, though this config does not read them: the SSP 3.1 workbook
  from IIASA's `ssp2024_amended` at `325b83c`, and
  `ssp_book_snapshots/ssp_snapshot_ssp145.csv` from
  `data/make_ssp145_snapshot.py`. The script stops if either is missing.
- Outside the manifest: the shapefile on the share at
  `/project/cil/gcp/regions/world-combo-201710/`, and the reference panel
  `ir_combined_SSP3_IIASA_v4.csv`, which `docs/SOURCES.md` covers under
  "Reference outputs".

md5 of the files the manifest does not cover, as the verified run read them:

| file | md5 |
|---|---|
| `ir_combined_SSP3_IIASA_v4.csv` | `58c67cb7c2d4a030cabcbc18ec7e1ce0` |
| `agglomerated-world-new.shp` | `d00c8581c7f5b04fec76c218953e99d5` |
| `agglomerated-world-new.shx` | `8fd7216b32b66624259f59e4e644471e` |
| `agglomerated-world-new.dbf` | `c05c553d7115db133bd72b18abe9c1aa` |
| `agglomerated-world-new.fgh` | `5b592d88ce0b9ffde7e702aa959a5488` |

The shapefile's four parts go together: a different `.shx` or `.dbf` changes
how the rings are read.

## Config

`configs/climate-compensation.yml`. Copy it and point `paths.reference` at the
folder holding the reference panel and `paths.ir_shapes` at the `.shp`.
`paths.source` stays `../source_data`, where `get_data.R` put the inputs.

## Run

```
IRPANEL_CONFIG=<config copy> Rscript -e 'library(targets); tar_make(names = c(starts_with("panel_file_"), checks_cross), callr_function = NULL)'
```

This builds the four panels and their checks. The Zarr and NetCDF targets
(`zarr_store`, `output_metadata`, `netcdf_store`, `output_readme`) need Python
and are not part of this release.

## Output

| | path |
|---|---|
| panels | `data/output/ir_combined_{SSP2,SSP3}_{OECD,IIASA}.csv` |
| aggregation cache | `data/cache/ir_pop_ghs.csv`, `ir_gdppc_kummu.csv`, `ir_pop_wtd_density.csv`, `ir_kummu_validation.csv` |
| targets store | `stores/climate-compensation/` |

## Income

Where a country's national GDP is missing, `R/income.R` fills it. Four cases
are worth knowing, since they decide the values in those countries:

- No PWT in a country's early years, SSD 1990 to 2007 and CUW 1990 to 2004:
  those years are left NA. Since 1981 to 2015 is filled with each region's
  1990 to 2015 mean and then smoothed, the gap reaches every year through 2027
  (line 159).
- No PWT for 2023, 61 countries, among them CUB, PRK, ERI, LBY and PNG: the
  2022 to 2023 growth comes from the panel's own scenario (lines 176 to 185).
- No SSP GDP at all, 49 countries, mostly territories: growth from 2024 is the
  global average, taken after the OECD and IIASA cross-fill (lines 198 to
  199).
- Venezuela: the 2025 anchor comes from the panel's own scenario (lines 97 to
  100).

## Verified on

R, package and GDAL versions are from `sessionInfo()` and
`sf::sf_extSoftVersion()` in the session that ran `tar_make`. Time and memory
are from `/usr/bin/time -l`.

| | |
|---|---|
| Date | 2026-12-03 |
| Machine | Apple M1 Pro, 16 GB |
| macOS | 26.2 (25C56) |
| R | 4.2.2 (aarch64-apple-darwin20) |
| sf | 1.0-16 (GDAL 3.5.3, GEOS 3.11.0, PROJ 9.1.0) |
| s2 / wk | 1.1.11 / 0.9.5 |
| exactextractr / terra | 0.10.0 / 1.7-78 |
| data.table / targets | 1.15.4 / 1.7.0 |
| Build tools | Command Line Tools 26.2, Homebrew abseil 20240722.1, openssl@3 3.6.3 |
| Wall time | 48.6 min (`tar_make`, 2,918 s) |
| Peak memory | 8.1 GB footprint, 2.9 GB maximum resident |
| Disk | 3.5 GB (store 1.0, panels 2.4, cache 0.1) |
