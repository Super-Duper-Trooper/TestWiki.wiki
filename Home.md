Here is a tutorial for creating a sim config of gas flow between modules of the ISS! We will specifically be implementing 1D Isentropic Fluid Flow between two modules.

### **1D Isentropic Fluid Flow**
In fluid dynamics, an isentropic flow is a fluid flow that is both adiabatic and reversible. That is, no heat is added to the flow, and no energy transformations occur due to friction or dissipative effects. For further reading on Isentropic Fluid Flow, check out [this document](https://github.com/SimDynamX/SpaceTeamsPro/blob/main/readmeFiles/IEEE_2024_Aerospace___Asynchronous_Multiphysics.pdf).

Start with this template:

```ruby
{
    "DataManager": {
        "SimEntity": {
            "Time": {
                "UseCurrentTime": true,
                "Timescale": 1.0
            },
            "J2000Frame": [ "EntityRef", "SSB" ],
            "ISS_Force_LOS": false
        },
        "entities": [
            {
                "#Required": {
                    "Name": "My_Two_Airlocks",
                    "Type": "Assembly",
                    "Systems": []
                },
                "#Assembly": {
                    "IsRoot": true,
                    "Subparts": {
                        "[Node1]": {
                            "Source_Path": "SharedData/SCAssets/AssemblyParts/Cooling_System.json",
                            "Attachment": "Fixed",
                            "Rel_Location": [ "doubleV3", 0.0, 0.0, 0.0 ],
                            "Rel_Rotation": [ "doubleV4", 0.0, 0.0, 0.0, 1.0 ],
                            "Scale": [ "doubleV3", 1.0, 1.0, 1.0 ],
                            "Socket": [ "int32", -1 ],
                            "ParamOverrides": {
                                "Name": "[Node1]",
                                "Resources": {
                                    "EmptyingRatio": 0.01,
                                    "Chemicals": [
                                        "array",
                                        "string",
                                        "[Chemical1]"
                                    ],
                                    "[Chemical1]": {
                                        "HeatCapacity_J_kgK": ,
                                        "Molar_Mass_g_mol": ,
                                        "Fluid_Mass_kg": ,
                                        "Density_kg_m3": ,
                                        "Pump_Speed_kg_s": 0,
                                        "Max_Volume_m3": ,
                                        "Max_Mass_Flow_Rate_kg_s": ,
                                        "Temperature_K":    
                                    }
                                }
                            }
                        },
                        "[Node2]": {
                            "Source_Path": "SharedData/SCAssets/AssemblyParts/Cooling_System.json",
                            "Attachment": "Fixed",
                            "Rel_Location": [ "doubleV3", 0.0, 0.0, 0.0 ],
                            "Rel_Rotation": [ "doubleV4", 0.0, 0.0, 0.0, 1.0 ],
                            "Scale": [ "doubleV3", 1.0, 1.0, 1.0 ],
                            "Socket": [ "int32", -1 ],
                            "ParamOverrides": {
                                "Name": "[Node2]",
                                "Resources": {
                                    "EmptyingRatio": 0.01,
                                    "Chemicals": [
                                        "array",
                                        "string",
                                        "[Chemical1]"
                                    ],
                                    "[Chemical1]": {
                                        "HeatCapacity_J_kgK": ,
                                        "Molar_Mass_g_mol": ,
                                        "Fluid_Mass_kg": ,
                                        "Density_kg_m3": ,
                                        "Pump_Speed_kg_s": 0,
                                        "Max_Volume_m3": ,
                                        "Max_Mass_Flow_Rate_kg_s": ,
                                        "Temperature_K":    
                                    }
                                }
                            }
                        }
                    },
                    "Edges": {
                        "[Node1-Node2]": {
                            "From": [ "EntityRef", "[Node1]" ],
                            "To": [ "EntityRef", "[Node2]" ],
                            "Solver": "GasResourceSystem",
                            "Integrator": "FluidFlowIntegrator",
                            "From_Chemical": "[CO2]",
                            "To_Chemical": "[CO2]",
                            "Gas_Flow_Area_m2": ,
                            "Watt_Per_DeltaKelvin": 5 
                        },
                    }
                },
        ]
    }
}
```

![](https://www.nasa.gov/wp-content/uploads/2023/05/iss-blowout-updated-view-2023-300.png)

### Find and determine values
* Choose: 2 ISS modules to simulate
* Find volume of the modules
* Choose chemical(s) to simulate inside the modules, here we’ll just use “air”
* Research Heat Capacity, molar mass, Density
* For each module, choose temperature(300K), flow rate(1000), (pump speed might need to be 0 by default)
* Use ideal gas law calculator to plug in values and find the fluid mass

### Example Values
* **ISS Module 1**: Node 1
* Volume: 89.7242027 m^3
* Chemicals: Air
* Heat Capacity: 1005 J/KgK
* Molar Mass: 28.96 g/mol
* Density: 1.293 kg/m^3
* Temperature: 300 K
* Flow Rate: 1000 kg/s  
...........................................
* **ISS Module 2**: U.S. Lab
* Volume: 104.77 m^3
* Chemicals: Air
* Heat Capacity: 1005 J/KgK
* Molar Mass: 28.96 g/mol
* Density: 1.293 kg/m^3
* Temperature: 300 K
* Flow Rate: 1000 kg/s

Plug these values into a [ideal gas law calculator](https://www.omnicalculator.com/physics/ideal-gas-law) to find the fluid mass. Make sure to double check that the units match and different pressures for each module. If the pressure is the same between both modules, then there will be no airflow between the modules. Example of the calculator input is below:  
  
![](https://github.com/Super-Duper-Trooper/TestWiki/blob/main/Node1-Calc.png) ![](https://github.com/Super-Duper-Trooper/TestWiki/blob/main/US_LAB-Calc.png)  

### Enter these values into the sim config.  
The Node configurations are contained within “DataManager” > “entities” > “#Assembly” > “Subparts”   
Each item under “Subparts” will be a module  
Take the template and replace “[Node1]” with your first module (two instances: under “Subparts” and “ParamOverrides > “Name”) and “[Chemical1]” with your chosen chemical. Then insert our values into the corresponding lines. Repeat for each module.

Using values from our example, our code under “Subparts” will look like this:
```ruby
                    "Subparts": {
                        "Node 1": {
                            "Source_Path": "SharedData/SCAssets/AssemblyParts/Cooling_System.json",
                            "Attachment": "Fixed",
                            "Rel_Location": [ "doubleV3", 0.0, 0.0, 0.0 ],
                            "Rel_Rotation": [ "doubleV4", 0.0, 0.0, 0.0, 1.0 ],
                            "Scale": [ "doubleV3", 1.0, 1.0, 1.0 ],
                            "Socket": [ "int32", -1 ],
                            "ParamOverrides": {
                                "Name": "Node 1",
                                "Resources": {
                                    "EmptyingRatio": 0.01,
                                    "Chemicals": [
                                        "array",
                                        "string",
                                        "air"
                                    ],
                                    "air": {
                                        "HeatCapacity_J_kgK":1005,
                                        "Molar_Mass_g_mol":28.96,
                                        "Fluid_Mass_kg":105.55,
                                        "Density_kg_m3":1.293,
                                        "Pump_Speed_kg_s":0,
                                        "Max_Volume_m3":28.7242027,
                                        "Max_Mass_Flow_Rate_kg_s":1000,
                                        "Temperature_K":300    
                                    }
                                }
                            }
                        },
                        "US_LAB": {
                            "Source_Path": "SharedData/SCAssets/AssemblyParts/Cooling_System.json",
                            "Attachment": "Fixed",
                            "Rel_Location": [ "doubleV3", 0.0, 0.0, 0.0 ],
                            "Rel_Rotation": [ "doubleV4", 0.0, 0.0, 0.0, 1.0 ],
                            "Scale": [ "doubleV3", 1.0, 1.0, 1.0 ],
                            "Socket": [ "int32", -1 ],
                            "ParamOverrides": {
                                "Name": "US_LAB",
                                "Resources": {
                                    "EmptyingRatio": 0.01,
                                    "Chemicals": [
                                        "array",
                                        "string",
                                        "air"
                                    ],
                                    "air": {
                                        "HeatCapacity_J_kgK":1005,
                                        "Molar_Mass_g_mol":28.96,
                                        "Fluid_Mass_kg":86.28,
                                        "Density_kg_m3":1.293,
                                        "Pump_Speed_kg_s":0,
                                        "Max_Volume_m3":104.77,
                                        "Max_Mass_Flow_Rate_kg_s":1000,
                                        "Temperature_K":300    
                                    }
                                }
                            }
                        }
                    },
```
### Set up the Edges.  
We need to set up an edge for each chemical between each node. In this example, only one edge is required.  
To set it up, we will need: a name for the edge, names of the edge’s nodes, and the area of the edge. For our example, we only need one edge to handle air between Node 1 and US_LAB. Code for the edges are contained right below the Modules, or “DataManager” > “entities” > “#Assembly” > “Edges”.

In the template, replace “[Node1-Node2]” with a name for the edge, “[Node1]” and “[Node2]” with the names of the modules, and the area of the edge. 

Name: air_Node1-US_LAB
Nodes: Node1, US_LAB
Area: 3.698 m^2

Using values from our example, our code under “Edges” will look like this:
```
                    "Edges": {
                        "air_Node1-US_LAB": {
                            "From": [ "EntityRef", "Node1" ],
                            "To": [ "EntityRef", "US_LAB" ],
                            "Solver": "GasResourceSystem",
                            "Integrator": "FluidFlowIntegrator",
                            "From_Chemical": "air",
                            "To_Chemical": "air",
                            "Gas_Flow_Area_m2": 3.698,
                            "Watt_Per_DeltaKelvin": 5
                        },
                    }
```

Our Final Sim Config will look like this:  
```ruby
{
    "DataManager": {
        "SimEntity": {
            "Time": {
                "UseCurrentTime": true,
                "Timescale": 1.0
            },
            "J2000Frame": [ "EntityRef", "SSB" ],
            "ISS_Force_LOS": false
        },
        "entities": [
            {
                "#Required": {
                    "Name": "My_Two_Airlocks",
                    "Type": "Assembly",
                    "Systems": []
                },
                "#Assembly": {
                    "IsRoot": true,
                    "Subparts": {
                        "Node 1": {
                            "Source_Path": "SharedData/SCAssets/AssemblyParts/Cooling_System.json",
                            "Attachment": "Fixed",
                            "Rel_Location": [ "doubleV3", 0.0, 0.0, 0.0 ],
                            "Rel_Rotation": [ "doubleV4", 0.0, 0.0, 0.0, 1.0 ],
                            "Scale": [ "doubleV3", 1.0, 1.0, 1.0 ],
                            "Socket": [ "int32", -1 ],
                            "ParamOverrides": {
                                "Name": "Node 1",
                                "Resources": {
                                    "EmptyingRatio": 0.01,
                                    "Chemicals": [
                                        "array",
                                        "string",
                                        "air"
                                    ],
                                    "air": {
                                        "HeatCapacity_J_kgK":1005,
                                        "Molar_Mass_g_mol":28.96,
                                        "Fluid_Mass_kg":105.55,
                                        "Density_kg_m3":1.293,
                                        "Pump_Speed_kg_s":0,
                                        "Max_Volume_m3":28.7242027,
                                        "Max_Mass_Flow_Rate_kg_s":1000,
                                        "Temperature_K":300    
                                    }
                                }
                            }
                        },
                        "US_LAB": {
                            "Source_Path": "SharedData/SCAssets/AssemblyParts/Cooling_System.json",
                            "Attachment": "Fixed",
                            "Rel_Location": [ "doubleV3", 0.0, 0.0, 0.0 ],
                            "Rel_Rotation": [ "doubleV4", 0.0, 0.0, 0.0, 1.0 ],
                            "Scale": [ "doubleV3", 1.0, 1.0, 1.0 ],
                            "Socket": [ "int32", -1 ],
                            "ParamOverrides": {
                                "Name": "US_LAB",
                                "Resources": {
                                    "EmptyingRatio": 0.01,
                                    "Chemicals": [
                                        "array",
                                        "string",
                                        "air"
                                    ],
                                    "air": {
                                        "HeatCapacity_J_kgK":1005,
                                        "Molar_Mass_g_mol":28.96,
                                        "Fluid_Mass_kg":86.28,
                                        "Density_kg_m3":1.293,
                                        "Pump_Speed_kg_s":0,
                                        "Max_Volume_m3":104.77,
                                        "Max_Mass_Flow_Rate_kg_s":1000,
                                        "Temperature_K":300    
                                    }
                                }
                            }
                        }
                    },
                    "Edges": {
                        "air_Node1-US_LAB": {
                            "From": [ "EntityRef", "Node1" ],
                            "To": [ "EntityRef", "US_LAB" ],
                            "Solver": "GasResourceSystem",
                            "Integrator": "FluidFlowIntegrator",
                            "From_Chemical": "air",
                            "To_Chemical": "air",
                            "Gas_Flow_Area_m2": 3.698,
                            "Watt_Per_DeltaKelvin": 5
                        },
                    }
                },
        ]
    }
}
```
