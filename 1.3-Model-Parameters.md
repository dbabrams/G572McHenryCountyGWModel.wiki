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
## Overview
McHenry County is well known for its many rivers and lakes, which are often minimally disturbed by anthropogenic activity in the western portion of the county. The surface water features in McHenry County were mapped in Meyer et al (2013) and shown in the figure below. The most prominent rivers are the Fox and Kishwaukee. While not used as a municipal supply of water in the county, they are in hydrologic communication with groundwater and thus important to this study. 

![](https://github.com/dbabrams/G572McHenryCountyGWModel/blob/main/photos/rivers_Meyer.PNG)

## Modeled Boundary Conditions
The groundwater flow model includes a variety of boundary conditions, including rivers and drain cells. The following figure maps the different types of boundary conditions: 

![](https://github.com/dbabrams/G572McHenryCountyGWModel/blob/main/photos/BC_data.png)

In the groundwater flow model, all streams that were third-order or greater were included as a river boundary condition. Larger lakes were also included as river boundary conditions. In MODFLOW, a river boundary condition can either add or remove water from the aquifer. Rivers that remove water from the aquifer are known as gaining streams and commonly have substantial flow delivered via groundwater even during the driest periods of the year. In contrast, rivers that add water to the aquifer are known as losing streams and can go dry in the summer, particularly in cases where nearby pumping induces greater amounts of flow from a stream. 

Unlike river cells, drain cells can only remove water from an aquifer. They are used to represent a variety of features that should not lose water to an aquifer, including low order streams which do not have sufficient quantities of water to substantially recharge an aquifer. It is also common modeling practice to apply drain cells at or near land surface in areas where low permeable material is at land surface; if this is not conducted in a model, heads tend to mound above land surface unrealistically. A third application of drain cells is often to set heads in urban areas with substantial drainage networks; however, these networks are frequently leaky and the ISWS is currently hypothesizing that these could indeed be areas of (accidental) anthropogenic recharge- hence drain cells would not be appropriate.

## References
Meyer, Scott C.; Roadcap, George C.; Lin, Yu-Feng; Abrams, Daniel B. (2013). Groundwater Simulation Modeling and Potentiometric Surface Mapping, McHenry County, Illinois. CR2013-06. Illinois State Water Survey, Champaign IL
# Hydraulic Conductivity in the model
The MODFLOW package used to incorporate the hydraulic conductivity (K) into the model is ModflowLpf. This package creates a flopy layer property flow object from the K. The data consists of vertical and horizontal K where the entire face of the discretized cube is represented by a specific K. This leads to uncertainties because even within the faces of the discretized cubes, there will be variations in K. There is also uncertainty in the way that we represent K in the top layers of the model (Figure 4). Tile drains are sources of high drainage to help negate standing water in agricultural and general fields. There is uncertainty as to where and how much K the tile drains have in the model. There are general assumptions being made about how tile drains should be represented in the model that creates uncertainty.
![image](https://user-images.githubusercontent.com/97977450/162376854-3b92133e-4e03-4b14-a6ba-0089db86fef0.png)

**Figure 4. Discretized hydraulic conductivity of the surface layer of McHenry county.**
# Pumping & Wells
A time series was created for pumping in McHenry County (Figure 1).The model only use the current stress period 60. 
The entire series is presented as Figure 1. The current stress period is 2020-2025 which is stress period 60 since 
the beginning of record in 1863.

**FIGURE 1**

![](https://github.com/dbabrams/G572McHenryCountyGWModel/blob/0554779dd3b62a744dbdbdeeb81e7ac28eec376e/photos/Fig1wells.png?raw=true)


The plot represents total pumping stress of all wells in the county. The absolute value of pumping stress is presented but in 
subsequent applications the pumping flux is considered negative (loss from aquifer).

A  Map of current pumping wells in McHenry County (Figure 2) was created in ArcGIS (Geographic Information System Software, see Figure 2).
The map is representative of the current stress period, 2020-2025. These data were extracted in excel and configured into an Excel CSV 
file to match the file input requirements of wells input for Modflow in Flopy. While this approach sacrifices some aesthetics in Python use, 
it does result in a simple portable data input process.

**FIGURE 2**

![](https://raw.githubusercontent.com/dbabrams/G572McHenryCountyGWModel/0554779dd3b62a744dbdbdeeb81e7ac28eec376e/photos/Fig2wells.png)