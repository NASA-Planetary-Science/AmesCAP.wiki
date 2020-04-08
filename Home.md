This is the Ames Analysis Pipeline.

# INSTALLATION:
##  Requirements
* Python 3: You can use Python if it is installed on your computer (`python3 --version`) If you don't have one available, you can download the latest version of the Anaconda distribution  [here](https://www.anaconda.com/distribution/#download-section) and install it **locally** from a terminal with:
```
chmod +x Anaconda3-2020.02-MacOSX-x86_64.sh   
./Anaconda3-2020.02-MacOSX-x86_64.sh
```
Read (ENTER) and accept (yes) the terms. The default installation name in our home directory:
_/Users/username/anaconda3_
* numpy (array operations)
* matplotlib (plotting library)
* netCDF4 Python (handling of netcdf files)
* requests (for downloading data from the MCMC Portal)

The Ames Analysis Pipeline will automatically install required packages in a self-contained virtual environment but if you prefer to permanently install packages like netCDF4 for your own coding projects, it is easy to do: 
If `which pip`  points to _/Users/username/anaconda3/bin/pip_ , use:

`pip install netCDF4`. 

If `which pip` points to somewhere else (e.g. an old python2 pip executable in _/usr/local/bin/pip_), use full path: `/Users/username/anaconda3/bin/pip install netCDF4`
If you have downloaded the Anaconda distribution , it already ships with the _numpy_ and the _matplotlib_ packages so there is no need to install those.
## Creation of a virtual environment:
We will create a virtual environment for the Ames analysis pipeline which shares the same Python core but branches out with its own packages. We will call it  _amesGCM3.7_ to remind ourselves that it shares the same structure that the core python it is derived from (e.g. _amesGCM3.7/bin_ _amesGCM3.7/lib_ will have the same structure as _~/anaconda3/bin_ ,  _~/anaconda3/lib_) From a terminal run:

`python3.7 -m venv --system-site-packages amesGCM3.7`

Now activate the virtual environment with:

`source amesGCM3.7/bin/activate`

Inside the virtual environment, the _python3_ and  _pip_ commands unambiguously point to _amesGCM3.7/bin/python3_ and _amesGCM3.7/bin/pip_ so there is no need use the full paths.
## Installing the pipeline:
From **inside** the virtual environment, run: 

`pip install git+https://github.com/alex-kling/amesgcm.git`

_Note that is is also possible to install the packages from a packaged .zip archive:_ 
_Download an untar the archive anywhere (e.g. in our Downloads directory), run_ 
`cd amesgcm-master` _and then_ `pip install .`

The Ames Analysis pipeline will automatically add command-line  **Mars*****  tools to your prompt.  To make sure the paths are set-up properly, open a new terminal or actualize your.cshrc/bash_profile with:

 `source ~/.bash_profile`

## Temporarily enable/disable, and permanently remove the pipeline
To use the analysis packages run:

`source amesGCM3.7/bin/activate`

You can check that the tools are installed properly with:

`Mars***.py --help` (or `Mars***.py -h` for short)

[DO SOME WORK]

To exit the Ames Analysis pipeline, use `deactivate`

To permanently remove the amesgcm pipeline, run: `pip uninstall amesgcm` **from** the virtual environment.

# TUTORIAL:
## Download raw Legacy GCM outputs
The data from the Legacy GCM is archived every 1.5 hours (i.e 16 times a day) and packaged in chunks of 10 sols (1 sol = 1 martian days). Files are available for download on the MCMC Data portal at : [https://data.nas.nasa.gov/legacygcm/data_legacygcm.php](https://data.nas.nasa.gov/legacygcm/data_legacygcm.php), and referenced by their solar longitude or "_Ls_", which  is 0° at the vernal equinox (beginning of Northern spring), 90° during the summer solstice, 180° at the autumnal equinox, and 270° during winter solstice. To download a 30-sols chunk starting at the beginning at the the martian year (Ls =0 to Ls=15), navigate to a place you would like to store the data and run :
```
MarsPull.py --help
MarsPull.py --ls 0 15
```
This will download three LegacyGCM_Ls000***.nc raw outputs, each ~280MB each.

We can use the **--inspect** command of MarsPlot.py to peak into the content for one of the RAW outputs:

`MarsPlot.py -i LegacyGCM_Ls000_Ls004.nc`

Note the characteristic structure for the Legacy GCM raw outputs with 10 days chunks ('_time_') , and 16 time of day ('_ntod_'). 

## File format conversion
For analysis purposes, it is useful to reformat the raw output into different formats:

* **fixed**:   static fields (e.g. surface albedo, topography)
* **average**: 5 days averages
* **daily** : continuous time series
* **diurn** : 5 days average for each time of the day 

All these files can be created using the _MarsFiles_ utility, than handles conversions from the Legacy format to this new (FV3) format. To create _fixed_ and _average_ files for each of the 10 days output from the Legacy GCM, run:
```
MarsFiles.py -h
MarsFiles.py LegacyGCM_Ls* -fv3 fixed average
```
And check the new content for one of the file with:
```
MarsPlot.py -i 00000.atmos_average.nc
MarsPlot.py -i 00000.fixed.nc
```
Moving forward with the postprocessing pipeline, it is the user's choice to proceed with individual sets of files (00000, 00010, and 00020 files in our example), or merge those files at one.  
All the utilities from the analysis pipeline (including the plotting routine) accept a **list** of files as input, and keeping separate files can be strategic when memory computer memory is limited (the **daily** files remain 280MB each and there are 67 of those in one Mars year).

Since we are working with 5 days average, which are relatively small, we can use the **--combine** option of _MarsFiles_ to merge them together:

```
MarsFiles.py *atmos_average.nc -c
MarsFiles.py *fixed.nc -c
```
## Variable operations
When provided with no arguments, the variable utility _MarsVars.py_ , has the same functionality as _MarsPlot.py -i_ and displays the content for the file:

`MarsVars.py 00000.atmos_average.nc`

To see what _MarVars_ can do, check the `--help` option
`MarsVars.py -h`

For example, to compute the atmospheric density (rho) from the vertical grid data (pk, bk), surface pressure (ps) and air temperature (temp), run:

`MarsVars.py 00000.atmos_average.nc -add rho`

Check that a new variable was added to the file by running again _MarsVars_ with no argument:

`MarsVars.py 00000.atmos_average.nc`

Similarly, we will perform a column integration for the water vapor (vap_mass) with **-colint**. At the same time, we will  remove the dust (dst_num) and water ice (ice_num) **particles numbers** variables, which we are not planning to use in this analysis (this will free some memory). 

`MarsVars.py 00000.atmos_average.nc -colint vap_mass -rm ice_num dst_num`

Similarly, we observed that a new variable "colint_vap_mass" was added to the file. while "ice_num" and "dst_num" have disappeared.

## Pressure interpolation
The Ames GCM uses a pressure coordinate in the vertical, which means that a same atmospheric layer will be located at different geometric heights (and pressure levels) between the atmospheric columns. Before we do any zonal averaging, it is therefore necessary to interpolate the data in all the columns to a same standard pressure. This operation is done with the _MarsInterp_ utility using **--type pstd** options: 

```
MarsInterp.py -h 
MarsInterp.py  00000.atmos_average.nc -t pstd
```
We observe with `MarsPlot.py -i 00000.atmos_average_pstd.nc` that the pressure level axis "pfull" (formerly 24 layers) has disappeared and was replaced by a standard pressure "pstd". Also, the shape for the 3-dimensional variables are different and reflect the new shape of "pstd"

## Plotting the results with MarsPlot:
While you may use the software of your choice to visualize the results (e.g. Matlab, IDL), a utility is provided to easily create figures and assemble multi-panel plots from an input template.

**Quick Tip:** _MarsPlot_ uses text files with a '_.in_' extension as input files. Select "Python"  as the language (in place of "plain text") then editing the file from text editor (gedit, atom ...) to enable syntax-highlighting of key words. If you are using the **vim** editor, add the following lines to your **~/.vimrc**:_ to recognize "Custom.in' as using Python' syntax. 
```
syntax on
colorscheme default
au BufReadPost *.in  set syntax=python
```
_Close the file and run:_ `source ~/.vimrc`

To generate a template in the current directory use:

`MarsPlot.py -h`

`MarsPlot.py --template`

and open the file _Custom.in_ with a text editor  (you can rename the file to _something.in_ if you want).

The _Custom.in_  template has two demo plots enabled by default after the header: 
`<<<| Plot 2D lon X lat = True |>>>` which is a longitude/latitude contour plot and 
`<<<| Plot 2D lat X press = True |>>>`, which is a latitudinal cross section. These are encompassed in a `HOLD ON [...]HOLD OFF` block, which tells _MarsPlot_ to place the two graphs on a same page. `fixed.zsurf` means to plot for topography 'zsurf' from the '*fixed.nc' file.  Dimensions like `Ls 0-360`  and `Level [Pa]` are irrelevant for the static file so we leave them to `None`. When dimensions are omitted with `None`, _MarsPlot_ makes educated guesses for data selection (e.g, if no layer is requested, use the surface layer etc...) and will tell you exactly how the data is being processed both in the default title for the figures, and in the terminal output. Howver we can set the color range to +/- 8000 meter using `Cmin, Cmax  = -10000,10000`

Similarly for the cross-sections plot, `atmos_average.ucomp` refers to the zonal wind variable 'ucomp' from the '*atmos_average.nc' file. We can leave the `Ls 0-360 = None` to use the default setting for the time dimension (for the time, it is the last time step), but we set `Lon +/-180 = 20` to get the closest latitudinal cross section available to 20°E (the default setting for the longitude dimension is an average across all longitudes, which is not suitable to the unintepolated _atmos_average.nc_ file). 

Feed the edited template back to _MarsPlot_ with: 

`MarsPlot.py Custom.in`

```
[----------]  0 % (2D_lon_lat :fixed.zsurf)
[#####-----] 50 % (2D_lat_press :atmos_average.ucomp, Ls= (MY 1) 13.61, lon=18.0)
[##########]100 % (Done)
```


A file _Diagnostic.pdf_ will be generated in the current directory with the requested plots which can be open with 

`open Diagnostic.pdf` (`evince Diagnostic.pdf` on Linux)

You can try to add a new figure by copy/pasting and editing the  entire `<<<| Plot 2D lat X press = True |>>>` below the `HOLD ON [...]HOLD OFF` block. For example, to compute the  zonally-averaged (`Lon +/-180 = all`)and time-average of the first 10 degree of solar longitude (`Ls 0-360 = 0.,10`) for dust field (dst_mass) from the interpolated file (atmos_average_pstd). Note that we change the color map and adjust the axis with the `Axis Options`:
 
```
<<<<<<<<<<<<<<| Plot 2D lat X press = True |>>>>>>>>>>>>>
Title          = None
Main Variable  = atmos_average_pstd.dst_mass
Cmin, Cmax     = None
Ls 0-360       = 0.,10
Lon +/-180     = all
2nd Variable   = None
Axis Options  : Lat = [None,None] | level[Pa] = [1e3,0.1] | cmap = Wistia
```

By default `MarsPlot.py Custom.in` runs the requested analysis on the **last** set of output files present in the directory (identified by **XXXXX.fixed.nc**) but to run the analysis over a single specific data file or a range of files, use the **--date**  options:

`MarsPlot.py Custom.in -d 0`








By default MarsPlot will handle errors by itself (e.g missing data) and reports them after completion both in  the terminal, and in the pdf. To by-pass this behavior (when debugging), use the   **--debug**. 
Instructions for additional commands are listed at the beginning of \verb+Custom.in+ Note the use of the brackets "\verb+ [ ]+" for variable operations,  "\verb+{ }+" to overwrite the default dimensions, and  the possibility of adding an unlimited amount of simulations to the \verb+<<<<< Simulations >>>>>+ block. Finally, in order to access data in a specific file  use the 
\verb+XXXXX.fileN.var+ syntax, \verb+XXXXX +being the sol number (e.g "03335", optional),  \verb+file + being the file type (e.g "\verb+atmos_average_plevs+"), \verb+N + being the simulation number (e.g "2" if using a different simulation, optional), and \verb+var +the requested variable (e.g "\verb+ucomp+" for the zonal winds).



