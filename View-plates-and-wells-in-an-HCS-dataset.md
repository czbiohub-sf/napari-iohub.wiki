View plates and wells in an high content screening (HCS) OME-Zarr dataset with the main widget.

## Launch

### From CLI

```sh
napari --with napari-iohub
```

### From GUI

After the napari viewer is open, click 'Plugins' -> 'napari iohub' -> 'NGFF HCS plate visualization'.

## Load one FOV from each well of a plate

A rectangular subset of the plate can be selected with the sliders. Note that loading an entire plate can be very slow.

https://github.com/czbiohub-sf/napari-iohub/assets/67518483/2cbb4e6d-3016-462c-95ca-11fc79aaf087

## Load all FOVs from one well

A well can be viewed as a stitched (slower) or a stacked (faster) image of all the FOVs in it.

### Stitched view

https://github.com/czbiohub-sf/napari-iohub/assets/67518483/c9b52298-6840-4506-896f-af4a2e990dcf

### Stacked view

https://github.com/czbiohub-sf/napari-iohub/assets/67518483/64ef6fbb-314e-4df3-841a-fc196420ae03

