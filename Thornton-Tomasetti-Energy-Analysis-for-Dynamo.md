This page outlines resources on Thornton Tomassetti's Energy Analysis plugin for Dynamo

Blog Posts Detailing the plugin:

[Energy Analysis For Dynamo Alpha Announcement](http://core.thorntontomasetti.com/energy-analysis-for-dynamo-announcement-and-alpha-release/)

[Energy Analysis For Dynamo Beta Announcement](http://core.thorntontomasetti.com/energy-analysis-for-dynamo-open-beta-release/)


Videos:

[Model Preparation](https://www.youtube.com/watch?v=txsMMrAb2xk)

[Run Analysis](https://www.youtube.com/watch?v=4zGQ58S1OT0)


Sample Files:

[Example Files Link](https://github.com/tt-acm/EnergyAnalysisForDynamo/tree/master/exampleFiles)


Nodes:

1. Dog
    1. German Shepherd
    2. Belgian Shepherd
        1. Malinois
        2. Groenendael
        3. Tervuren
2. Cat
    1. Siberian
    2. Siamese

1. Energy Settings: Nodes to set-up project’s EnergySettings from Dynamo
    1. Building Type Dropdown
    2. Conceptual Construction Types Dropdown
    3. Condition Types Dropdown
    4. HVAC Systems Type Dropdown
    5. Operating Schedules Dropdown
    6. Space Type Dropdown
    7. Set EnergySettings
    8. Get EnergySettings
2. Prepare Energy Model: Nodes to create the analytical model parametrically out of mass family
    1. Analysis Surface Point: returns center point of analysis surface
    2. Analysis Surface Vector: returns surface vector for analysis surface
    3. Create Energy Model from Mass
    4. Create Energy Model from Mass and Levels
    5. Decompose Zone
    6. Draw Analysis Surface
    7. Draw Analysis Zone
    8. Set Roof Surface Parameters
    9. Set Wall Surface Parameters
    10. Set Zone Parameters
3. Run Analysis: Nodes to set-up and run energy simulation using Green Building Studio
    1. Create Project
    2. Export Mass To gbXML
    3. Export Zones to gbXML
    4. Run Energy Analysis
4. Get Analysis Results: Load the results of the analysis from Green Building Studio
    1. Load Analysis Results
    2. Get Project List
    3. Get Run Ids
    4. Get Carbon Neutral Potential
    5. Get Electric Power Plant Sources
    6. Get Energy Carbon Cost Summary
    7. Get LEED Potential (Place holder: Needs changes in API to be functional)
    8. Get Energy Model Files  (Place holder: Needs changes in API to be functional)