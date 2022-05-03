parameter overview here
# Model Discretization
The groundwater flow model extends over all of McHenry County, with a uniform grid spacing of 625 feet throughout. The model also contains 10 layers, with the upper nine representing glacial material and the 10th layer representing weathered bedrock. The flow model is steady state.
# Layer Elevations
An important consideration in creating a groundwater flow model is the elevation (and therefore the thickness) of each layer. These elevations were included in the model using data from Meyer et al (2013) and the MODFLOW discretization package (DIS). The DIS package accepts a two-dimensional array specifying elevations of the top (surface) layer. A three-dimensional array (or two-dimensional for a single-layer model) is accepted for the elevations of the bottom of each layer. For nine layers, the argument is essentially nine two-dimensional arrays. In the cross-sections below, the eastern dip of the bedrock is clearly visible. In the northern cross-section, the Troy bedrock valley is prominent in the western part of the county. Another important property that greatly affects the model is the thickness and permeability of each layer.
<p align="center">
<img src="https://github.com/dbabrams/G572McHenryCountyGWModel/blob/develop_annie/images/north_we.png" height="500">
</p>
<p align="center">
W-E cross section of northern McHenry County (row 11 of the Groundwater Vistas model). Depicted are the nine hydrostratigraphic layers and their elevations that were considered in our model. Green layers represent areas of low hydraulic conductivity; gray layers have high hydraulic conductivity.
</p>
<p align="center">
<img src="https://github.com/dbabrams/G572McHenryCountyGWModel/blob/develop_annie/images/south_we.png" height="500">
</p>
<p align="center">
W-E cross section of southern McHenry County (row 200 of the Groundwater Vistas model). Depicted are the nine hydrostratigraphic layers and their elevations that were considered in our model. Green layers represent areas of low hydraulic conductivity; gray layers have high hydraulic conductivity.
</p>
<p align="center">
<img src="https://github.com/dbabrams/G572McHenryCountyGWModel/blob/develop_annie/images/east_sn.png" height="500">
</p>
<p align="center">
S-N cross section of eastern McHenry County (column 220 of the Groundwater Vistas model). Depicted are the nine hydrostratigraphic layers and their elevations that were considered in our model. Green layers represent areas of low hydraulic conductivity; gray layers have high hydraulic conductivity.
</p>
<p align="center">
<img src="https://github.com/dbabrams/G572McHenryCountyGWModel/blob/develop_annie/images/west_sn.png" height="500">
</p>
<p align="center">
S-N cross section of western McHenry County (column 65 of the Groundwater Vistas model). Depicted are the nine hydrostratigraphic layers and their elevations that were considered in our model. Green layers represent areas of low hydraulic conductivity; gray layers have high hydraulic conductivity.
</p>
<p align="center">
<img src="https://github.com/dbabrams/G572McHenryCountyGWModel/blob/develop_annie/images/top_el_map.png" height="500">
</p>
<p align="center">
The elevation of the top layer used for our model is shown above, along with locations of major waterways.
</p>
<p align="center">
<img src="https://github.com/dbabrams/G572McHenryCountyGWModel/blob/develop_annie/images/bottom10_el_map.png" height="500">
</p>
<p align="center">
The elevation of the bottom of layer 10 (bedrock elevation) used for our model. The eastern dip of the bedrock stands out, as well as the existence of several bedrock valleys in the western part of the county.
</p>

# Boundary Conditions
# Hydraulic Conductivity
# Pumping Considerations