> [!NOTE]
> New users who do not need tracking and cluster visualization are advised to use [`ndutils-env`](https://github.com/czbiohub-sf/compmicro-ndutils-env) instead.

A shared conda environment is maintained on Bruno, the Biohub's onsite HPC system.

## Usage

Load modules:

```sh
ml anaconda comp_micro
```

Activate the environment:

```sh
conda activate napari-iohub
```

And launch napari:

```sh
napari
```

Then select plugins from napari's context menu.

## Installed plugins

- napari-iohub
- napari-ome-zarr
- napari-animation
- napari-clusters-plotter
- ultrack

## Issues

Issues can be reported in the [issue tracker](https://github.com/czbiohub-sf/napari-iohub/issues/new) of this repository.