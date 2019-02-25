# Working with Activities

"Activities" is a way to prepare many different tasks (for example for teaching, or doing experiments) and they allow you to easily switch between them.

Activities have several components:
* Python files with prepared analyses
* configuration file
* dataset
* optionally slides (for designing an experiment)

Features:
* automatic loading of predefined layers
* allows different reference raster and scanning parameters for different activities
* allows simple filtering of hands
* adding profiles, simple dashboard
* limiting time for each activity (for experiments)
* support logging and postprocessing (for experiments, needs to be scripted specifically based on the activity)
* slides with automatic progress (for experiments)


## Python files with prepared analyses
The Python files are described in [[Running analyses and developing workflows]].


## Documentation of JSON config file for designing activities
[See documentation.](https://github.com/tangible-landscape/grass-tangible-landscape/blob/master/activities_config_documentation.md)