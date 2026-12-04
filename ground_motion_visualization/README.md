# Ground Motion Visualization in GeoLab

A Jupyter notebook that makes a **Ground Motion Visualization (GMV)** with the IRIS DMC
[`gmv`](https://github.com/iris-edu/gmv) toolkit. A GMV is a map animation in which each seismic station is a dot
coloured by its vertical ground motion, so you can watch seismic waves sweep across a real network.

The example is the **M 7.8 Alaska Peninsula (Simeonof) earthquake of 22 July 2020**, recorded by the Alaska
Regional Network (`AK`).

<img src="docs/gmv_frame.png" alt="GMV frame: Alaska stations coloured by ground motion five minutes after the M 7.8 Alaska Peninsula earthquake, with the reference trace for AK.PPLA below the map" width="480">

## Run it in GeoLab (recommended)

The notebook is designed for the EarthScope GeoLab **`geolab-base`** image.

1. Start a GeoLab server. Under **Environment** choose **GeoLab** (this is `geolab-base`). The smallest resource
   allocation is enough.
2. Get this repository: open a terminal and `git clone` it, or use the Git panel in JupyterLab.
3. Open `gmv_ground_motion_example.ipynb` and choose **Run ▸ Run All Cells**.

You don't need to install anything first. The image already has ObsPy, NumPy, SciPy, Matplotlib, FFmpeg and git.
The notebook's setup cell adds the one missing package, **Basemap**, which the toolkit uses for its maps.

> **Note:** Basemap's PyPI release requires older NumPy, Matplotlib, pyproj and pyshp versions (for example
> `matplotlib<3.11`). A plain `pip install basemap` would downgrade those packages in `geolab-base`. The notebook
> therefore installs Basemap with `pip install --no-deps basemap basemap-data`, which keeps the image's versions.
> The install lasts for the current GeoLab session, and the notebook repeats it in a new session.
> **Don't run `pip install -r requirements.txt` in GeoLab.** That file is for a fresh, separate environment.

A run takes a few minutes: about 2 minutes on a laptop, and longer on a small GeoLab allocation. Most of the time
goes to downloading data and rendering the movie. The notebook needs internet access to the EarthScope (IRIS) FDSN
web services.

## Run it elsewhere

Use Python 3.10–3.12 and either environment file.

**conda / mamba**

```bash
conda env create -f environment.yml
conda activate gmv-geolab
jupyter lab gmv_ground_motion_example.ipynb
```

**pip**

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab gmv_ground_motion_example.ipynb
```

`requirements.txt` installs `imageio-ffmpeg`. If there's no system `ffmpeg` on your `PATH`, the notebook uses the
FFmpeg binary from that package.

## What the notebook does

1. **Setup:** points to the bundled toolkit in `gmv/` and installs Basemap if it's missing (see
   [Compatibility fixes](#compatibility-fixes)).
2. **Explore the toolkit's parameters:** the map regions, the magnitude-dependent filter bands and the
   quality-control settings in `gmv_param.py`.
3. **Choose an earthquake:** event time, location, depth and magnitude, with an optional check against the USGS
   catalogue.
4. **Inside the toolkit, step by step:** repeats the toolkit's processing with its own settings: response removal,
   band-pass filtering, normalization, the pre-event noise check and the amplitude-to-colour mapping. It ends with
   four snapshot maps of the wavefront.
5. **Run the toolkit:** runs `gmv_generalized.py` to render the full movie and plays it in the notebook.
6. **Where to go next:** three-component GMVs, more networks, distant earthquakes, other regions and tuning.

## Files

| Path | What it is |
|---|---|
| `gmv_ground_motion_example.ipynb` | The notebook |
| `gmv/` | The IRIS `gmv` toolkit, with compatibility fixes (GPL/LGPL v3, see `gmv/LICENSE`) |
| `environment.yml` | conda environment, for running outside GeoLab |
| `requirements.txt` | pip requirements, for running outside GeoLab |
| `docs/gmv_frame.png` | Preview image for this README |

Running the notebook creates these. They are listed in `.gitignore`:

| Path | What it is |
|---|---|
| `gmv/video/*.mp4` | The GMV movie |
| `gmv/metadata/*.txt` | Run metadata written by the toolkit |
| `gmv_run.log` | Full log of the toolkit run |
| `bin/ffmpeg` | Link to the `imageio-ffmpeg` binary, created only when no system FFmpeg is found |

## Compatibility fixes

The toolkit was last released in 2020, and the upstream `iris-edu/gmv` code fails on today's software and services.
The copy in `gmv/` is upstream commit `089b2b8` with these fixes, each noted in the changed file's `History`:

- **The IRIS `traveltime` web service has been retired.** The script used it to label phase arrivals, and without it
  every run crashed at the last step. `get_travel_times()` in `gmv/src/gmv_generalized.py` now computes the same
  travel times locally with ObsPy TauP, using the same `iasp91` model.
- **`matplotlib.cm.get_cmap` was removed in Matplotlib 3.11**, the version in `geolab-base`. `make_cmap()` now uses
  `plt.get_cmap`, and its error path calls `sys.exit(1)` (it had a `sys, exit(1)` typo).
- **The movie's trace axis was labelled "µcm/s"**, but the values are µm/s. `output_units` in `gmv/src/gmv_param.py`
  now gives velocity as `m/s`.

The toolkit's default reference station for the Alaska map, `AK.MARJ`, didn't exist in 2020, so the notebook sets
`AK.PPLA` explicitly. The default is unchanged because `AK.MARJ` works for recent earthquakes.

## Troubleshooting

- **Data requests fail or time out:** the EarthScope FDSN services may be busy. Re-run the cell.
- **`ModuleNotFoundError: mpl_toolkits.basemap`:** re-run the setup cell. In GeoLab, this happens after the server
  restarts.
- **A NumPy `DeprecationWarning` from Basemap:** it's harmless.
- **Runs with `NETWORKS = "all"` are slow:** the toolkit downloads every open network in the region, which can take
  30 minutes or more. Try out settings on a single network first.

## License

The notebook and the other files in this folder are covered by the repository's [MIT License](../LICENSE), except
`gmv/`. The GMV toolkit in `gmv/` keeps its own license: its source files say GNU LGPL v3, and its `LICENSE` file
contains the GNU GPL v3 text. The changes made here are released under the same terms.

## Credits and citation

The GMV toolkit is by the IRIS DMC Data Products team. The original concept is Chuck Ammon's (Penn State).

If you use GMVs, cite:

> Trabant, C., A. R. Hutko, M. Bahavar, R. Karstens, T. Ahern, and R. Aster (2012), Data Products at the IRIS DMC:
> Stepping Stones for Research and Other Applications, *Seismological Research Letters*, 83(5), 846–854,
> https://doi.org/10.1785/0220120032

Code DOI: [10.17611/dp/gmv.code.1](https://doi.org/10.17611/dp/gmv.code.1)
