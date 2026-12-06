# Pre requisites

Code **requires** ArcGIS pro's arcpy module which can only be used with an active ESRI license. Additionally a /data folder must be created with downloaded land surface temperature (LST) data. 

Zenodo Data repo: https://zenodo.org/records/24906393 
DOI: 10.5281/zenodo.24906393

# Running analysis

Running the following files will average multi temporal LST data into 3 decade averages. This will then be used to calculate a Getis Ord Gi* statistic for 3 decade averages and generate analysis graphs for interpretation. 

The following python files can be run in order.

> Note: This requires downloading LST geoTIFF data from google earth engine or USGS Earth Explorer for the city of Vancouver. Collection of 30 LST datasets can be multiple GB in size.
> Data is also available at: [repo](https://1sfu-my.sharepoint.com/:f:/g/personal/ges7_sfu_ca/IgCXOtiVmFXXTLx7a0ryC6zZAehdlmoKAISjgQNFTlKCtNM?e=WCuSuD)  and must be placed in a /data folder within root directory. 

1. Run calculations
2. analysis pre process in helper scripts to compute all data needed 
3. run analysis figures.


## License

[![License: GPL v3](https://shields.io)](https://gnu.org)

This project is licensed under the **GNU General Public License v3.0** (GPLv3).

