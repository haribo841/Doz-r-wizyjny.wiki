# Getting started

[Home](Home) | [Getting started](Getting-Started) | [Project map](Project-Map) | [Sources and reuse](Sources-and-Reuse)

## Prerequisites

Start with Python and the synthetic NumPy/Matplotlib example. Other experiments have independent OpenCV, model and media requirements described in the usage guide.

## First useful path

1. Create an isolated environment.
2. Start with the synthetic Kalman experiment, which does not need a camera or private dataset.
3. Close each plot to continue through the experiments, or use the documented renderer for a non-interactive image.

Run from the cloned repository root unless a command changes directory:

~~~powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install numpy matplotlib scipy
python "Background modeling/KalmanFilter.py"
~~~

[Read the complete source README](https://github.com/haribo841/Doz-r-wizyjny/blob/a295d82f7f053b0b868f48ba797c54112c097f4d/README.md) before changing versions, configuration or input data.

## Before running anything

Many scripts retain local media/model paths. Do not upload personal recordings, unreviewed notebooks or external datasets simply to make an example run. No repository-wide license is established by this wiki.
