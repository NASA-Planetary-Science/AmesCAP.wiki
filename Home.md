This is the Ames Analysis Pipeline.

# INSTALLATION

# Requirements
* Python 3: You can use Python if it is installed on your laptop (`python3 --version`) If you don't have one available, you can download the latest version of the Anaconda distribution  [here](https://www.anaconda.com/distribution/#download-section) and install it **locally** from a terminal with:
 
`chmod +x Anaconda3-2020.02-MacOSX-x86_64.sh `   
`./Anaconda3-2020.02-MacOSX-x86_64.sh`
Read (ENTER) and accept (yes) the terms. The default installation name in our home directory:
_/Users/username/anaconda3_
* numpy
* matplotlib
* netCDF4 Python
* requests (for downloading Data from the MCMC Portal)

If you have downloaded the Anaconda distribution , it already ships with the numpy, matplotlib packages.
The Ames Analysis Pipeline will be set-up in a self-contained virtual environment and automatically install required packages but you may want to install netCDF4 
If `which pip`  points to _/Users/username/anaconda3/bin/pip_ , use: `pip install netCDF4`. It pip points to somewhere else (e.g _/usr/local/bin/pip_), use full path: `/Users/username/anaconda3/bin/pip install netCDF4`

