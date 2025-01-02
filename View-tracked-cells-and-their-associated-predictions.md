This page introduces the widget `Single-cell features`.

The demo files can be found [here](https://public.czbiohub.org/comp.micro/viscy/DynaCLR_demo/).

## Installation

This widget requires additional dependencies.

If you already have the plugin installed, add these with:

```sh
pip install "./napari-iohub[clustering]"
```

When installing from scratch, there's also a shortcut that installs napari too:

```sh
pip install ".napari-iohub[all]"
```

### Apple silicon

For macOS running on Apple Silicon (M-series SoC) machines, install `higra` via `conda-forge` ___before___ installing anything else in a clean environment ([upstream issue](https://github.com/higra/Higra/issues/249)):

```sh
conda create -n clustering -c conda-forge python=3.11 higra
conda activate clustering
pip install "./napari-iohub[all]"
```

## Launch

### From CLI

```sh
napari -w napari-iohub "Single-cell features"
```

### From GUI

In napari GUI's menu bar, click `Plugins` -> `napari iohub` -> `Single-cell features`.

## View tracking

Supply the paths for the images and the tracks by pasting the path or selecting via dialog.

https://github.com/user-attachments/assets/743945e6-605f-41b6-87fd-e027908064a0

## View features

When loading data, supply the path to the output of VisCy's embedding writer.
After loading, use napari-clusters-plotter's plotter widget to plot UMAP:

https://github.com/user-attachments/assets/53d50897-eea5-4bb2-9599-ccba7d5a2f15
