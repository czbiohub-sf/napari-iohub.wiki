This guide only applies to Bruno, the Biohub's on-site HPC system.

## Make a virtual environment

Virtual environments allows isolation of dependencies across software.

Load the Anaconda module:

```sh
# the 2022.05 version has mamba, a faster version of conda
# substitute `mamba` with `conda` if not using this version
module load anaconda/2022.05
```

Make a new environment in your `/hpc/mydata/first.last` folder. We recommend using this folder because each user has 1 TB of space. The home directories are small (32GB) and meant to hold only configurations. They are not large enough to hold python environments.  

```sh
# this command will ask for user confirmation
mamba create -p /hpc/mydata/<first.last>/envs/ndutils python=3.11
```

Activate the new environment:

```sh
mamba activate /hpc/mydata/<first.last>/envs/ndutils
```

From now on, all of the commands should be executed in this environment.
The name of the current environment should appear in parentheses at the
left-most of the console prompt.

## Install napari-iohub

The napari-iohub package is a plugin for napari, a multi-dimensional image viewer.

### Install napari

Install napari with pip:

```sh
# this installs PyQt5 by default
pip install "napari[all]"
```

And check that napari is installed correctly (a window should pop up):

```sh
napari
```

Refer to [napari's documentation](https://napari.org/stable/tutorials/fundamentals/installation.html) for more installation instructions.

### Install the plugin

Installing the plugin requires cloning (downloading) the repository.
Since this is a private repository, the user will need to verify their GitHub account.
See [GitHub documentation](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository) for instructions. An example cloning command would be:

```sh
# this may prompt for user name and password
git clone https://github.com/czbiohub/napari-iohub.git
```

Then install the downloaded package with `pip`:

```sh
pip install ./napari-iohub
```

Then launch napari with the plugin's main widget:

```sh
napari --with napari-iohub
```

## Install other napari plugins

Napari has a rich plugin ecosystem.
Below are some useful plugins for microscopy data.

`napari-ome-zarr` (no GUI) for opening OME-Zarr datasets via CLI or drag-and-drop:

```sh
pip install napari-ome-zarr
```

`napari-animation` (has GUI) for making movies:

```sh
pip install napari-animation
```