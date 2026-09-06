
# Installation

## Install from PyPI

Install PhyloGeoPlot using:

```bash
pip install phylogeoplot
```

PhyloGeoPlot requires **Python 3.10 or later**.

The required Python dependencies are installed automatically by `pip`.

## Main dependencies

PhyloGeoPlot relies on:

- Biopython
- Cartopy
- Rasterio
- Matplotlib
- Pandas
- NumPy
- scikit-image

Additional transitive dependencies may be installed automatically by these packages.

## Verify the installation

```bash
python -c "import phylogeoplot; print('PhyloGeoPlot installation OK')"
```

Verify the main visualization module:

```bash
python -c "from phylogeoplot.visualisation.tree_to_map_raster import PhyloGeoPlotter; print('Visualization module OK')"
```

## Development installation

Clone the GitHub repository:

```bash
git clone https://github.com/tahiri-lab/PhyloGeoPlot.git
cd PhyloGeoPlot
```

Install the package in editable mode with development dependencies:

```bash
pip install -e ".[dev]"
```

Development dependencies currently include:

- pytest
- Jupyter

## Virtual environment

Using a virtual environment is recommended.

### Windows PowerShell

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install phylogeoplot
```

### Linux or macOS

```bash
python -m venv .venv
source .venv/bin/activate
pip install phylogeoplot
```

## Platform considerations

Cartopy and Rasterio depend on geospatial libraries. Current Python distributions generally provide precompiled wheels for supported platforms, so installation through `pip` should normally install the required components automatically.

If installation problems occur, see [Troubleshooting](Troubleshooting).
