# SWAT-GL Rev664<img src="file:///E:/02_Models/06_GlacierModule/06_SWAT-GL_Release/250401/images/sgl_logo.png" title="" alt="" width="81">

This repository contains SWAT-GL, a modified version of the hydrological model [SWAT](https://swat.tamu.edu/) (Soil Water Assessment Tool). SWAT-GL extends the traditional SWAT by explicitly considering glacier dynamics. The version for SWAT+, called SWAT+GL, can be accessed [here](https://gitlab.com/lshm1/swatpgl).

SWAT-GL was developed to improve the applicability of SWAT in high-mountaineous & glaciated basins.
Summarized, it consists of:

1. Mass Balance Module
2. Glacier Evolution Module
3. Extended Snow Module

Mass balance calculations are based on a simple temperature-degree approach, similar as the snow routine of SWAT. Glacier evolution stems from the $\Delta$h-Parameterization ([Huss et al. 2010](https://hess.copernicus.org/articles/14/815/2010/)). 
<br/> 
The extended snow module contains a collection of snow melt approaches, that could be used alternatively to the default method of SWAT. Examples refer to rain on snow consideration or the incorporation of a radiation term.
<br/> 
Further insights about the implemention in SWAT can be received from our recently published Technical Note ([Schaffhauser et al. 2024](https://onlinelibrary.wiley.com/doi/10.1111/1752-1688.13199)), as well as our application article available as preprint in HESS ([Schaffhauser et al. 2025](https://hess.copernicus.org/articles/29/3227/2025/#abstract)).

## How to Cite

In case you will use SWAT-GL, please cite as follows:<br/> 

Schaffhauser, Timo, Ye Tuo, Florentin Hofmeister, Gabriele Chiogna, Jingshui Huang, Fabian Merk and Markus Disse. 2024. “ SWAT-GL: A New Glacier Routine For the Hydrological Model SWAT.” JAWRA Journal of the American Water Resources Association 00 (0): 1–12. https://doi.org/10.1111/1752-1688.13199.

And for the application/evaluation we did, please refer to: <br/>

Schaffhauser, T., Hofmeister, F., Chiogna, G., Merk, F., Tuo, Y., Machnitzke, J., Alcamo, L., Huang, J., and Disse, M.: Merits and limits of SWAT-GL: application in contrasting glaciated catchments, Hydrol. Earth Syst. Sci., 29, 3227–3256, [HESS - Merits and limits of SWAT-GL: application in contrasting glaciated catchments](https://doi.org/10.5194/hess-29-3227-2025), 2025.

## Contact

In case you find bugs & errors, have feedback or face any kind of application issues, please contact Timo Schaffhauser via [t.schaffhauser@tum.de](mailto:t.schaffhauser@tum.de).

## Download

https://gitlab.com/lshm1/swat-g 
<br/> Use the release or main branch and navigate to /bin to find the executable of the current release.
<br/>
An example SWAT-GL model can be downloaded from [Zenodo](https://zenodo.org/records/10962425)
