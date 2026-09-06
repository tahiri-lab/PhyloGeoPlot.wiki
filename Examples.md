## Example datasets and walkthroughs

Complete walkthrough notebooks and sample datasets are available in the GitHub repository:

[PhyloCartoPlot GitHub repository](https://github.com/tahiri-lab/PhyloCartoPlot)

The repository currently includes two principal use cases.

### Use case 1 – Malagasy *Coffea*

This example links a phylogenetic tree of Malagasy *Coffea* taxa to specimen occurrence records in Madagascar.

Trait values such as caffeine concentration can be represented using a continuous color scale, and environmental raster layers can be included in the geographic panel.

Example notebooks:

- [PhyloCartoPlot walkthrough](https://github.com/tahiri-lab/PhyloCartoPlot/blob/main/examples/use_case_1/01_phylocartoplot_walkthrough.ipynb)
- [Tree-to-map raster walkthrough](https://github.com/tahiri-lab/PhyloCartoPlot/blob/main/examples/use_case_1/02_tree_to_map_raster_walkthrough.ipynb)

Sample data are available under:

```text
examples/sample_data/use_case_1/
```

### Use case 2 – North Atlantic Cumacea

This example illustrates linked phylogenetic and geographic visualization for Cumacea taxa distributed across North Atlantic regions.

Example notebook:

- [Cumacea tree-to-map walkthrough](https://github.com/tahiri-lab/PhyloCartoPlot/blob/main/examples/use_case_2/03_tree_to_map_walkthrough.ipynb)

![Tree-to-map Cumacea in North Atlantic](https://github.com/tahiri-lab/PhyloCartoPlot/blob/main/images/tree2map_cumacea.png?raw=1)

Sample data are available under:

```text
examples/sample_data/use_case_2/
```

## Running the repository examples

The example datasets and notebooks are maintained in the GitHub repository and are not bundled into the PyPI installation.

To reproduce the examples, clone the repository:

```bash
git clone https://github.com/tahiri-lab/PhyloCartoPlot.git
cd PhyloCartoPlot
```

Install the package in editable mode with the development dependencies:

```bash
pip install -e ".[dev]"
```

The example files can then be accessed under:

```text
examples/
├── sample_data/
│   ├── use_case_1/
│   └── use_case_2/
├── use_case_1/
└── use_case_2/
```

For example:

```bash
python -m phylocartoplot.preprocessing.format_gbif_data \
    examples/sample_data/use_case_1/gbif_coffea_ex3.csv \
    examples/sample_data/use_case_1/node_names.csv
```