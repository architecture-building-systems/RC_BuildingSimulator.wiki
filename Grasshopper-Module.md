# Simulation Environment
The simulation environment in Grasshopper is split into four stages:

1. Geometry definition
2. Irradiation calculations with ladybug
3. Simulation
4. Results visualisation and export


## 1. Geometry definition
## 2. Irradiation calculations with ladybug

## 3. Simulation
The simulation component brings together all the inputs and runs the RC model on the hours provided.

### Simulation Parameters

Parameters obtained from weatherfile/ladybug:

1. Outdoor air temperature
2. Solar irradiation

Parameters otherwise defined:

3. Initial mass temperature
4. Internal gains 
5. Occupancy

## 4. Results visualisation and export

# Architecture
For maximum compatibility between the Python version and the RC tool, the classes for Building, Supply and emission systems each have their own component.

## Feature Wishlist
 * Faster Irradiation simulation in Ladybug
 * Clean output component
 * Result visualisation within Rhino

# Testing
The following aspects need to be tested:
* Correct response to model and simulation parameters
* 

Strategy:
* Replicate Python unit tests for grasshopper component
* run python model with grasshopper inputs and assert results equal
* 

## Check against python model
* Building object
  * Default values in grasshopper match those in python
  * Model inputs all work (overwrite default values)

* Hourly Simulation
  * Check correct outputs for model and simulation inputs

* Period Simulation
  * Estimate 

Unit tests will be carried out in a Python environment to compare the results of the python based RC model and the Grasshopper based RC model.