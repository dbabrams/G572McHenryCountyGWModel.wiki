intro to project
# Geology of McHenry County
## Overview
The hydrogeological framework of McHenry County is primarily composed of unconsolidated Quaternary sediments overlying Paleozoic (mostly Ordovician and Silurian) sedimentary rocks. The Quaternary period (the most recent in geological history) is characterized by cycles of glaciations in North America, many of which reached northern Illinois, where McHenry County is located. Due to these glacial periods, the Quaternary sediments are mostly sand, gravel, silt, and clay, of which sand and gravel are typically considered to be permeable. The Troy bedrock valley is located in the northwest part of McHenry County, and is of great hydrologic importance because it contains 500 vertical feet of Quaternary sediment, which is favorable for high subsurface flow.
## Hydrostratigraphy
The Paleozoic rocks (under the Quaternary sediments) consist of intermittent permeable and impermeable layers. Permeable units function as aquifers, allowing fluids to flow through the unit. Impermeable layers are referred to as aquitards, stopping the flow of water. Aquifers in McHenry County are located in units of materials such as sandstone, while aquitards are units consisting of limestone, dolomite, or shale, all materials of low permeability. The most permeable Paleozoic layers in McHenry County are the Mt. Simon, the Ironton-Galesville, and the Ancell units. The Shallow Bedrock Aquifer is important for residential pumping and is located within the near-surface Quaternary materials.
## Hydraulic Conductivity (Andy add stuff here)
Hydraulic conductivity (K) is a property describing how easy it is for a fluid to move through the pore space and fractures of rocks and soils. K is expressed in units of velocity. The variables that control the velocity of fluid through a specific medium is the intrinsic permeability of the material, the degree of saturation, as well as the density and viscosity of the fluid. the potentiometric surface of geologic units reflects the K over an area and can give insight as whether that area has impermeable or permeable strata. Moreover, hydraulic properties often vary over large areas and at varying depths, especially if the specific area has a complex geologic history. 

### McHenry County Hydraulic Conductivity
In terms of McHenry County, K varies throughout the county because of the geologic history of the Quaternary materials and the bedrock. As stated before, the geology of the county consists of deeper bedrock units and more shallow Quaternary materials. Figure 1 shows a cross section of hydrostratigraphic units across McHenry county with interlaying aquifers and aquitards. To note, aquifers are units with high K and are capable of saturation, while aquitards have low K and are unsaturated. The deeper units of the county into the tilted basement consist of pristine aquifers with high K, used for potable water in the county. Wells are often screened through like the Ironton-Gainesville and Ancell Units, which are early Paleozoic in age. The Quaternary units in the shallow section of the county’s stratigraphy also show interlaying of saturated and unsaturated units. Units that are saturated with high K also have high recharge rates because they are unconfined. The unconfined aquifers like the Haeger-Beverly (H-B) and Yorkville-Batestown Units (Y-B) are made of sand and gravels from past glacial deposition. Unconfined aquifers have high recharge because of their high K and transmissivity but are susceptible to contamination. Toxic chemicals, like chloride, can leach downward through the soil into the groundwater.
 
Figures 2 and 3 show north-south vertical cross sections of the geology across the county. The western part of the county in figure 2 shows that Tiskilwa Unit – an aquitard with low K – is prominent at the surface of the county. Low K means that recharge and chemical leaching rates will be lower in these units. On the other hand, the H-B and Y-B Units are prominent throughout the eastern part of the county. The units have high K and recharge rates because they are unconfined near the surface. In particular, the eastern part of the county is where most of the municipalities and population is in McHenry County. Consequently, the high population density situated above the unconfined H-B and Y-B Units. An area with a higher population density leads to an increase road salting and pumping, which then leads to aquifer drawdown and surface contaminant (i.e. chloride) vulnerability. 

As we will see, K plays a critical role in determining the zones of chloride infiltration in the MT3D model. First, the K of the resulting surface geology will dictate where and how quickly chloride can leach into the groundwater. Next, roads and municipalities throughout the counties are areas where there are high concentrations of road salt and chloride contamination. K spatially dictates the rate of chloride leaching across McHenry County.

## Figures
<p align = "center">
<img src="https://github.com/dbabrams/G572McHenryCountyGWModel/blob/develop_annie/images/stratigraphy.png" height="500">
</p>
<p align = "center">
Figure 1: W-E cross-section of general stratigraphy of McHenry County from Meyer et al (2013). Layers in blue depict permeable layers, and gray layers show aquitards. Of note is an eastward dip of the bedrock layers, making access to the deeper aquifers difficult for the most populous areas of McHenry County.
</p>
<p align="center">
<img src="https://github.com/dbabrams/G572McHenryCountyGWModel/blob/develop_annie/images/north_we.png" height="500">
</p>
<p align="center">
Figure 2: W-E cross section of northern McHenry County (row 11 of the Groundwater Vistas model) showing elevations of geological layers. Nine layers are depicted with green representing layers of low hydraulic conductivity, and gray representing layers of high conductivity. Cross sections of other regions can be viewed in section 1.3.
</p>
![image](https://user-images.githubusercontent.com/97977450/165815750-2f00ae4b-3b73-4d15-812d-83aec7c7ab10.png)

**Figure 1. Diagrammatic cross section showing hydrostratigraphic units.**


![image](https://user-images.githubusercontent.com/97977450/165816248-b10f35c7-710e-4d53-b605-56c7f9e81df9.png)

**Figure 2. North-to-south cross section through the west-central McHenry County showing hydrostratigraphic and aquifer units.**


![image](https://user-images.githubusercontent.com/97977450/165816303-2753fe67-acf5-477b-bc15-f495b99073f2.png)

**Figure 3. North-to-south cross section through the east-central McHenry County showing hydrostratigraphic and aquifer units.**

# Local Water Supply
## Introduction
McHenry Co. is dependent on groundwater for its water supply. Apparently there is enough groundwater to meet needs in the present and near future. The question is if the cost in resources or dollars is desirable. For example, increasing pumping deeper wells may cause depression cones to converge leading to saline water that requires desalination. (expensive) and may lead to arsenic, barium, and radium concentration in the Joliet area, but probably not in McHenry Co. There is some evidence of slight mineralization in samples from Aurora and Joliet. Increasing pumping of shallower wells may lower groundwater discharge to lakes and rivers. It is believed that the reductions are masked by other hydrological effects, but they could be recovered through analysis of existing data. One goal of modelling is to present and accurate view of the effect of increasing pumping using  different scenarios, such that the most beneficial and desirable use of resource can be chosen in planning the future. In the rendition of the 2022 Spring Semester Class It was assumed that all pumping would occur from the surficial aquifers and exclude all deeper sandstone aquifers; Mt. Simon, St. Peter, and Galesville.  In the 2013 report (discussed here) the assumption was that the distribution of pumping would remain the same and 72% would be from the surficial aquifers and 28% would be from deeper sandstone aquifers, some of which may potentially dewater. The different scenarios were included to allow a range of planning and policy deliberations. LRI and MRI in figures and text refers to least resource and maximum resource intensive (Meyer et al, 2013).

## 2013 Report
The model output (in this reference report) demonstrates that deep aquifer acquisition will result in much greater drawdown in shallower aquifers. This results because the tight capping of the deep sandstone by impermeable confining layers limits replenishing water  to distant infiltration and slow lateral movement. The response is that shallower aquifers will likely be replenished by more rapid transport of water to the aquifer in reduced seepage to rivers and lakes because of  captured streamflow and water transport through leaky aquitards (Myer et al., 2013). This may be expected to reduce the scale of aquatic ecosystems including wetlands, lake depths, and stream flows in the county.  By 2050 the need is expected to increase by 38%-175% (LRI-MRI scenarios are 31.5-67.9 MGPD. ). One is left thinking that pumping water from deeper aquifers could be catastrophic for adjacent counties (dissolved arsenic and mineralization) and that increasing pumping in surficial wells may cause much drawdown in surface streams and lakes. Below are three figures. Figure 1 portrays natural groundwater seepage reduction in McHenry Co. watersheds in 2009 due to all wells. Figures 2 and 3 portrays the same reduction for the LRI and MRI scenarios in 2050. Note that these include 28% of the total from deep aquifers.

Note, all figures from Meyer et al., 2013.

**Figure 1**

![](https://raw.githubusercontent.com/dbabrams/G572McHenryCountyGWModel/ab059c9da8c00ef84d722f96fe3c89cb1d187571/photos/wiki2009natdis.png)

**Figure 2**

![](https://raw.githubusercontent.com/dbabrams/G572McHenryCountyGWModel/ab059c9da8c00ef84d722f96fe3c89cb1d187571/photos/wikilrinatdis.png)

**Figure 3**

![](https://raw.githubusercontent.com/dbabrams/G572McHenryCountyGWModel/ab059c9da8c00ef84d722f96fe3c89cb1d187571/photos/wikimrinatdis.png)

## Conclusion 
McHenry County is in the process of planning their future water supply. The least intensive option appears to present the least risk, but also represents less economic and community growth. Some neighnboring communities and counties are planning on decreasing groundwater withdrawal and increasing Lake Michigan withdrawals. This Wiki documents the development of shallow aquifer groundwater model to assist McHenry County with their water planning needs and policies.

## References
Abrams D. (video 2). Pre-empting a water crisis in northeastern Illinois. a Presentation by Dr. Daniel Abrams, Video Presentation at https://www.youtube.com/watch?v=kwxmYpyRf6k

Meyer S. Abrams D. st al.  (2013). Groundwater Simulation Modeling and Potentiometric Surface Mapping, McHenry County, Illinois. Illinois Water Survey. Contract Report 2013-06


# Water Levels and Monitoring Sites
An extensive study on the monitoring wells and groundwater of McHenry County, Illinois was completed by the USGS and Amy Gahala in 2017. Data from a countywide network of 44 monitoring wells were analyzed using continuous water-level data from 2009-2014. Water levels in the sand and gravel aquifers of McHenry County are sensitive to natural influences like precipitation, seasonal and annual variations, barometric pressure, and pumping. 

Figure 1 shows the potentiometric surface derived from the monitoring wells across McHenry County in 2010. There is a south-east trending high to low water level gradient across the county. The south-east corner of the county consists of municipalities with a higher population density relative to the rest of the county. The wells in this area are influenced by pumping, which negatively affects water levels (Figure 2). Water levels in the aquifer are lower in this area because of the higher amounts of pumping to support agriculture and the population of peoples in the municipalities.

Recharge from precipitation replenishes the groundwater in McHenry County an estimated 2.4 inches per year. Recharge rates in the monitoring wells show that some areas in the eastern half of the county had higher than average recharge rates. Potentially, this is the case because many of these wells in the east are either unconfined or semi-confined (Figure 3). Unconfined aquifers recharge more quickly because of the lack of a confining, impermeable layer. The high recharge areas to the east need to be protected and further monitored because wells there supply water to most of the population in the county.

Overall, the groundwater levels in McHenry county supply water to agriculture, waterbodies, and people. Natural processes like precipitation influence recharge to the aquifer. In the case of a drought – like in 2012 – the recharge rates that replenish the aquifer diminish creating vulnerabilities in the water supply. Extreme weather events will occur continuously as global warming increases. Therefore, it is imperative to keep groundwater levels as high in McHenry County to help keep people safe and agriculture yield consistent to help the local economy. 

# Water Quality
Add paragraphs about water quality


![image](https://user-images.githubusercontent.com/97977450/165818531-aa4c6821-ded0-4fd7-8b44-300fbe9ed7ab.png)
**Figure 1. Potentiometric contour lines across McHenry County and monitoring wells sampled in 2010.**



![image](https://user-images.githubusercontent.com/97977450/165818913-d261229f-b18e-4066-9426-4aab398e6cb8.png)
**Figure 2. Monitoring wells with and without pumping influences in the McHenry County groundwater monitoring network, Illinois.**



![image](https://user-images.githubusercontent.com/97977450/165818976-864c47cd-8a32-4640-ba29-b54e728a3177.png)
**Figure 3. Degree of aquifer confinement as determined from water levels and geology reported in well logs for the McHenry County monitoring network.**



## References
Gahala, A.M., 2017, Hydrogeology and water quality of sand and gravel aquifers in McHenry County, Illinois, 2009–14, and comparison to conditions in 1979: U.S. Geological Survey Scientific Investigations Report 2017–5112, 91 p., https://doi.org/10.3133/sir20175112.

