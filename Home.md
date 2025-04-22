

`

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
                        "[Node_1]": {
                            "Source_Path": "SharedData/SCAssets/AssemblyParts/Cooling_System.json",
                            "Attachment": "Fixed",
                            "Rel_Location": [ "doubleV3", 0.0, 0.0, 0.0 ],
                            "Rel_Rotation": [ "doubleV4", 0.0, 0.0, 0.0, 1.0 ],
                            "Scale": [ "doubleV3", 1.0, 1.0, 1.0 ],
                            "Socket": [ "int32", -1 ],
                            "ParamOverrides": {
                                "Name": "[Node_Name]",
                                "Resources": {
                                    "EmptyingRatio": 0.01,
                                    "Chemicals": [
                                        "array",
                                        "string",
                                        "[Chemical1]",
							"[Chemical2]"
                                    ],
                                    "[Chemical1]": {
                                        "HeatCapacity_J_kgK": ,
                                        "Molar_Mass_g_mol": ,
                                        "Fluid_Mass_kg": ,
                                        "Density_kg_m3": ,
                                        "Pump_Speed_kg_s": ,
                                        "Max_Volume_m3": ,
                                        "Max_Mass_Flow_Rate_kg_s": ,
                                        "Temperature_K":    
                                    },
                                    "[Chemical2]": {
                                        "HeatCapacity_J_kgK": ,
                                        "Molar_Mass_g_mol": ,
                                        "Fluid_Mass_kg": ,
                                        "Density_kg_m3": ,
                                        "Pump_Speed_kg_s": ,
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
                                        "[Chemical1]",
							"[Chemical2]"
                                    ],
                                    "[Chemical1]": {
                                        "HeatCapacity_J_kgK": ,
                                        "Molar_Mass_g_mol": ,
                                        "Fluid_Mass_kg": ,
                                        "Density_kg_m3": ,
                                        "Pump_Speed_kg_s": ,
                                        "Max_Volume_m3": ,
                                        "Max_Mass_Flow_Rate_kg_s": ,
                                        "Temperature_K":    
                                    },
                                    "[Chemical2]": {
                                        "HeatCapacity_J_kgK": ,
                                        "Molar_Mass_g_mol": ,
                                        "Fluid_Mass_kg": ,
                                        "Density_kg_m3": ,
                                        "Pump_Speed_kg_s": ,
                                        "Max_Volume_m3": ,
                                        "Max_Mass_Flow_Rate_kg_s": ,
                                        "Temperature_K":
                                    }

                                }
                            }
                        }
                    },
                    "Edges": {
                        "Node1-Node2": {
                            "From": [ "EntityRef", "Node1" ],
                            "To": [ "EntityRef", "Node2" ],
                            "Solver": "GasResourceSystem",
                            "Integrator": "FluidFlowIntegrator",
                            "From_Chemical": "CO2",
                            "To_Chemical": "CO2",
                            "Gas_Flow_Area_m2": ,
                            "Watt_Per_DeltaKelvin": 
                        },
                    }
                },
                
        ]
    }
}
`