# Simulation Environment
The simulation environment in Grasshopper is split into four stages:

## 1. Geometry definition
Currently a GH defined box with window(s)

## 2. Irradiation calculations with ladybug
Hourly irradiaition calculations are by far the most time consuming part of the simulation. There are two possible solutions: 
1. Adapt the monthly model from EN ISO 52016-1 (previosly ISO 13790) and calculate monthly irradiation in ladybug
2. Speed up the hourly solar calculations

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
 * Automatic recognition and implementatoin of updates to the python code.

# Testing
The following aspects need to be tested:
* Correct response to model and simulation parameters
  * _Run python model with grasshopper inputs and assert results equal_
* Correct generation of inputs
  * Occupancy schedules
  * Internal gains
* Usability
* Applicability to different workflows

Strategy:
* Replicate Python unit tests for grasshopper component


## Check against python model
* Building object
  * Default values in grasshopper match those in python
  * Model inputs all work (overwrite default values)

* Hourly Simulation
  * Check correct outputs for model and simulation inputs

* Period Simulation
  * Estimate 

Unit tests will be carried out in a Python environment to compare the results of the python based RC model and the Grasshopper based RC model.