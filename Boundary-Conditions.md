# Overview
McHenry County is well known for its many rivers and lakes, which are often minimally disturbed by anthropogenic activity in the western portion of the county. The surface water features in McHenry County were mapped in Meyer et al (2013) and shown in the figure below. The most prominent rivers are the Fox and Kishwaukee. While not used as a municipal supply of water in the county, they are in hydrologic communication with groundwater and thus important to this study. 

![](https://github.com/dbabrams/G572McHenryCountyGWModel/blob/main/photos/rivers_Meyer.PNG)

## Modeled Boundary Conditions
The groundwater flow model includes a variety of boundary conditions, including rivers and drain cells. The following figure maps the different types of boundary conditions: 

![](https://github.com/dbabrams/G572McHenryCountyGWModel/blob/main/photos/BC_data.png)

In the groundwater flow model, all streams that were third-order or greater were included as a river boundary condition. Larger lakes were also included as river boundary conditions. In MODFLOW, a river boundary condition can either add or remove water from the aquifer. Rivers that remove water from the aquifer are known as gaining streams and commonly have substantial flow delivered via groundwater even during the driest periods of the year. In contrast, rivers that add water to the aquifer are known as losing streams and can go dry in the summer, particularly in cases where nearby pumping induces greater amounts of flow from a stream. 

Unlike river cells, drain cells can only remove water from an aquifer. They are used to represent a variety of features that should not lose water to an aquifer, including low order streams which do not have sufficient quantities of water to substantially recharge an aquifer. It is also common modeling practice to apply drain cells at or near land surface in areas where low permeable material is at land surface; if this is not conducted in a model, heads tend to mound above land surface unrealistically. A third application of drain cells is often to set heads in urban areas with substantial drainage networks; however, these networks are frequently leaky and the ISWS is currently hypothesizing that these could indeed be areas of (accidental) anthropogenic recharge- hence drain cells would not be appropriate.

![](https://github.com/dbabrams/G572McHenryCountyGWModel/blob/main/photos/FloPyModelingProcess.png)

## References
Meyer, Scott C.; Roadcap, George C.; Lin, Yu-Feng; Abrams, Daniel B. (2013). Groundwater Simulation Modeling and Potentiometric Surface Mapping, McHenry County, Illinois. CR2013-06. Illinois State Water Survey, Champaign IL