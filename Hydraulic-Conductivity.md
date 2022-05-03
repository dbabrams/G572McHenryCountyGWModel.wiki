## Introduction
Hydraulic conductivity (K) is a property describing how easy it is for a fluid to move through the pore space and fractures of rocks and soils. K is expressed in units of velocity. The variables that control the velocity of fluid through a specific medium is the intrinsic permeability of the material, the degree of saturation, as well as the density and viscosity of the fluid. the potentiometric surface of geologic units reflects the K over an area and can give insight as whether that area has impermeable or permeable strata. Moreover, hydraulic properties often vary over large areas and at varying depths, especially if the specific area has a complex geologic history. 

## McHenry County Hydraulic Conductivity
In terms of McHenry County, K varies throughout the county because of the geologic history of the Quaternary materials and the bedrock. As stated before, the geology of the county consists of deeper bedrock units and more shallow Quaternary materials. Figure 1 shows a cross section of hydrostratigraphic units across McHenry county with interlaying aquifers and aquitards. To note, aquifers are units with high K and are capable of saturation, while aquitards have low K and are unsaturated. The deeper units of the county into the tilted basement consist of pristine aquifers with high K, used for potable water in the county. Wells are often screened through like the Ironton-Gainesville and Ancell Units, which are early Paleozoic in age. The Quaternary units in the shallow section of the county’s stratigraphy also show interlaying of saturated and unsaturated units. Units that are saturated with high K also have high recharge rates because they are unconfined. The unconfined aquifers like the Haeger-Beverly (H-B) and Yorkville-Batestown Units (Y-B) are made of sand and gravels from past glacial deposition. Unconfined aquifers have high recharge because of their high K and transmissivity but are susceptible to contamination. Toxic chemicals, like chloride, can leach downward through the soil into the groundwater.
 
Figures 2 and 3 show north-south vertical cross sections of the geology across the county. The western part of the county in figure 2 shows that Tiskilwa Unit – an aquitard with low K – is prominent at the surface of the county. Low K means that recharge and chemical leaching rates will be lower in these units. On the other hand, the H-B and Y-B Units are prominent throughout the eastern part of the county. The units have high K and recharge rates because they are unconfined near the surface. In particular, the eastern part of the county is where most of the municipalities and population is in McHenry County. Consequently, the high population density situated above the unconfined H-B and Y-B Units. An area with a higher population density leads to an increase road salting and pumping, which then leads to aquifer drawdown and surface contaminant (i.e. chloride) vulnerability. 

As we will see, K plays a critical role in determining the zones of chloride infiltration in the MT3D model. First, the K of the resulting surface geology will dictate where and how quickly chloride can leach into the groundwater. Next, roads and municipalities throughout the counties are areas where there are high concentrations of road salt and chloride contamination. K spatially dictates the rate of chloride leaching across McHenry County.  

## Hydraulic Conductivity in the model
The MODFLOW package used to incorporate the hydraulic conductivity (K) into the model is ModflowLpf. This package creates a flopy layer property flow object from the K. The data consists of vertical and horizontal K where the entire face of the discretized cube is represented by a specific K. This leads to uncertainties because even within the faces of the discretized cubes, there will be variations in K. There is also uncertainty in the way that we represent K in the top layers of the model (Figure 4). Tile drains are sources of high drainage to help negate standing water in agricultural and general fields. There is uncertainty as to where and how much K the tile drains have in the model. There are general assumptions being made about how tile drains should be represented in the model that creates uncertainty.



![image](https://user-images.githubusercontent.com/97977450/165815750-2f00ae4b-3b73-4d15-812d-83aec7c7ab10.png)

**Figure 1. Diagrammatic cross section showing hydrostratigraphic units.**


![image](https://user-images.githubusercontent.com/97977450/165816248-b10f35c7-710e-4d53-b605-56c7f9e81df9.png)

**Figure 2. North-to-south cross section through the west-central McHenry County showing hydrostratigraphic and aquifer units.**


![image](https://user-images.githubusercontent.com/97977450/165816303-2753fe67-acf5-477b-bc15-f495b99073f2.png)

**Figure 3. North-to-south cross section through the east-central McHenry County showing hydrostratigraphic and aquifer units.**


![image](https://user-images.githubusercontent.com/97977450/162376854-3b92133e-4e03-4b14-a6ba-0089db86fef0.png)

**Figure 4. Discretized hydraulic conductivity of the surface layer of McHenry county.**

## References

