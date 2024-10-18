This page introduces the widget `Single-cell features`.

## Launch

### From CLI

```sh
napari -w napari-iohub "Single-cell features"
```

### From GUI

In napari GUI's menu bar, click `Plugins` -> `napari iohub` -> `Single-cell features`.

## View tracking

Supply the paths for the images and the tracks by pasting the path or selecting via dialog.

## View features

When loading data, supply the path to the output of VisCy's embedding writer.
After loading, use napari-clusters-plotter's plotter widget to plot UMAP:


