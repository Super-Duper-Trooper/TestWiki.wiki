Here is a tutorial for creating a sim config of gas flow between modules of the ISS! We will specifically be implementing 1D Isentropic Fluid Flow between two modules.

### **1D Isentropic Fluid Flow**
In fluid dynamics, an isentropic flow is a fluid flow that is both adiabatic and reversible. That is, no heat is added to the flow, and no energy transformations occur due to friction or dissipative effects. For further reading on Isentropic Fluid Flow, check out [this thingy by liam](https://github.com/SimDynamX/SpaceTeamsPro/blob/main/readmeFiles/IEEE_2024_Aerospace___Asynchronous_Multiphysics.pdf)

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
                                        "Pump_Speed_kg_s":0,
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
                                        "Pump_Speed_kg_s":0,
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
                            "Watt_Per_DeltaKelvin":5 
                        },
                    }
                },
        ]
    }
}
```