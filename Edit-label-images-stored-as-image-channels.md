## Data format

The dataset must have one channel that contains labels, where the integer pixel value represents a categorical classification of the pixel. If this channel is not an integer type, it will be casted to `uint16` before viewing and saving, which allows a maximum 65535 instances per FOV.

## Launch

### From CLI

```sh
napari --with napari-iohub "Edit labels"
```

### From GUI

In napari GUI's menu bar, click `Plugins` -> `napari iohub` -> `Edit labels`.

## Load FOV

Click 'Browse dataset' and select the dataset with images and labels to edit. Select FOV in the drop-down menus and click 'Load'. This could take a while if loading large images.

https://github.com/czbiohub-sf/napari-iohub/assets/67518483/531cc929-40cd-413a-85bc-c34d39c3a54c

## Edit

Use napari tools to edit the labels layer.

https://github.com/czbiohub-sf/napari-iohub/assets/67518483/ef9028fd-d53c-4e4c-a621-6883e3d2def5

### Tips

Napari has built-in key bindings for frequent operations in annotation. For example, when a labels layer is selected:

- Numbers select tools in their displayed order in layer controls
  - <kbd>3</kbd> switches to paint bucket
  - <kbd>5</kbd> switches to drag
- <kbd>-</kbd> (minus) and <kbd>=</kbd> (plus) change the current label value
- <kbd>v</kbd> toggles the visibility of the current layer

## Save

For _**each time point**_, click 'Save' to save the work. This will only save the current time point in the current FOV.
- If the save path is the same as input, this will edit in-place. A warning will be issued. The labels will be casted to the same data type of the original array, even if it is not an integer type.
- If the save path is a new zarr store, the unsaved timepoints and FOVs in the source dataset will not appear in the saved annotations.

https://github.com/czbiohub-sf/napari-iohub/assets/67518483/3f7bedbf-ac19-4bda-9a27-cfee6af54acd

## Full workflow example

- Load image and labels
- Adjust display
- Configure output to the same dataset (edit in-place)
- Edit and save for 3 frames

https://github.com/czbiohub-sf/napari-iohub/assets/67518483/c0a7ca07-c0ce-4acf-8851-e4168b20f1c9

