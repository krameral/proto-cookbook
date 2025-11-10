# ERA5 From Google Cloud

<img src="thumbnails/thumbnail.png" alt="thumbnail" width="300"/>

[![nightly-build](https://github.com/ProjectPythia/cookbook-template/actions/workflows/nightly-build.yaml/badge.svg)](https://github.com/ProjectPythia/cookbook-template/actions/workflows/nightly-build.yaml)
[![Binder](https://binder.projectpythia.org/badge_logo.svg)](https://binder.projectpythia.org/v2/gh/ProjectPythia/cookbook-template/main?labpath=notebooks)
[![DOI](https://zenodo.org/badge/475509405.svg)](https://zenodo.org/badge/latestdoi/475509405)

_See the [Cookbook Contributor's Guide](https://projectpythia.org/cookbook-guide) for step-by-step instructions on how to create your new Cookbook and get it hosted on the [Pythia Cookbook Gallery](https://cookbooks.projectpythia.org)!_

This Project Pythia Cookbook covers synoptic analyses of severe weather events using ERA5 data hosetd on the open access Google Cloud storage. One notebook will plot 500-hPa vorticity on an interactive plot, and the other notebook will plot reanalysis soundings using Kyle Gillett's SounderPy package.

## Motivation

This cookbook is intended to be an example workflow of remotely accessing ERA5 reanalysis from Google Cloud. Examples given are intended to show the user how to access and use the ERA5 data to produce plots for analysis of the synoptic setup of a severe weather event. One can modify the examples to suit their needs. 

## Authors

[Alex Kramer](https://github.com/krameral)

### Contributors

<a href="https://github.com/ProjectPythia/cookbook-template/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=ProjectPythia/cookbook-template" />
</a>

## Structure

This cookbook is broken up into three sections: Overview of ERA5 on Google Cloud, Maps from ERA5, and Soundings from ERA5

### Section 1 ( ERA5 on Google Cloud )

This section includes an overview of ERA5 reanalysis data hosted on Google cloud and how to remotely access and use the data for analysis.

### Section 2 ( Maps from ERA5 )

Example workflow to plot a popoular variable used in the synoptic analysis of severe weather events: 500-hPa vorticity, which is visualized in an interactive map using the `holoviews` and `geoviews` packages with help from `Panel`,and can be stepped through time.

### Section 3 (Soundings from ERA5)

Example workflow of plotting a custom sounding from a chosen point and time using Kyle Gillett's SounderPy package, and comparison of ERA5 soundings to observed soundings.

## Running the Notebooks

You can either run the notebook using [Binder](https://binder.projectpythia.org/) or on your local machine.

### Running on Binder

The simplest way to interact with a Jupyter Notebook is through
[Binder](https://binder.projectpythia.org/), which enables the execution of a
[Jupyter Book](https://jupyterbook.org) in the cloud. The details of how this works are not
important for now. All you need to know is how to launch a Pythia
Cookbooks chapter via Binder. Simply navigate your mouse to
the top right corner of the book chapter you are viewing and click
on the rocket ship icon, (see figure below), and be sure to select
“launch Binder”. After a moment you should be presented with a
notebook that you can interact with. I.e. you’ll be able to execute
and even change the example programs. You’ll see that the code cells
have no output at first, until you execute them by pressing
{kbd}`Shift`\+{kbd}`Enter`. Complete details on how to interact with
a live Jupyter notebook are described in [Getting Started with
Jupyter](https://foundations.projectpythia.org/foundations/getting-started-jupyter).

Note, not all Cookbook chapters are executable. If you do not see
the rocket ship icon, such as on this page, you are not viewing an
executable book chapter.


### Running on Your Own Machine

If you are interested in running this material locally on your computer, you will need to follow this workflow:

(Replace "cookbook-example" with the title of your cookbooks)

1. Clone the `https://github.com/ProjectPythia/cookbook-example` repository:

   ```bash
    git clone https://github.com/ProjectPythia/cookbook-example.git
   ```

1. Move into the `cookbook-example` directory
   ```bash
   cd cookbook-example
   ```
1. Create and activate your conda environment from the `environment.yml` file
   ```bash
   conda env create -f environment.yml
   conda activate cookbook-example
   ```
1. Move into the `notebooks` directory and start up Jupyterlab
   ```bash
   cd notebooks/
   jupyter lab
   ```
