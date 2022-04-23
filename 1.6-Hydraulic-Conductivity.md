The MODFLOW package used to incorporate the hydraulic conductivity (K) into the model is ModflowLpf. This package creates a flopy layer property flow object from the K. K is the measure of how easily water can pass through the rock in the aquifer. The data consists of vertical and horizontal K where the entire face of the discretized cube is represented by a specific K. This leads to uncertainties because even within the faces of the discretized cubes, there will be variations in K. There is also uncertainty in the way that we represent K in the top layers of the model. Tile drains are sources of high drainage to help negate standing water in agricultural and general fields. There is uncertainty as to where and how much K the tile drains have in the model. There are general assumptions being made about how tile drains should be represented in the model that creates uncertainty. The source of the data is from Meyer et al., 2013.

![image](https://user-images.githubusercontent.com/97977450/162376854-3b92133e-4e03-4b14-a6ba-0089db86fef0.png)

![image](https://user-images.githubusercontent.com/97977450/162376868-59841d74-34f8-4262-8709-178a86eb4f9f.png)

![image](https://user-images.githubusercontent.com/97977450/162376875-ee5f07fb-b81b-41c4-971f-d51299ea47dc.png)
