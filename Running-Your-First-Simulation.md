The examples folder contains some template code which can be expanded to fit your project requirement. If there is something new you would like to try, create an [issue](https://github.com/architecture-building-systems/RC_BuildingSimulator/issues) and we will try to create an example to fit your request.

# Hourly Simulation 
`HourSimulation.py`

An hourly simulation is the simplest utilisation of this code. We assume that we know:

* T_air: The outside air temperature
* T_m_prev: The starting building temperature
* internal_gains: Internal heat gains, in Watts
* solar_gains: Solar heat gains after transmitting through the winow [Watts]
* ill: Illuminance after transmitting through the window [Lumens]
* occupancy: Occupancy for the timestep [probabilty of full occupancy]

If the solar gains are not known, then they can be calculated using the `radiation.py` script

### Initialise the Building
The building to be studied is then created using the Building() class

`my_building = Building(args*)`

The arguments here are

	window_area: Area of the Glazed Surface in contact with the outside [m2]
	external_envelope_area: Area of all envelope surfaces, including windows in contact with the outside
	room_depth: Depth of the modeled building [m]
	room_width: Width of the modeled building [m]
	room_height: Height of the modeled building [m]
	lighting_load: Lighting Load [W/m2] 
	lighting_control: Lux threshold at which the lights turn on [Lx]
	U_walls: U value of opaque surfaces  [W/m2K]
	U_windows: U value of glazed surfaces [W/m2K]
	ACH_vent: Air changes per hour through ventilation [Air Changes Per Hour]
	ACH_infl: Air changes per hour through infiltration [Air Changes Per Hour]
	ventilation_efficiency: The efficiency of the heat recovery system for ventilation. Set to 0 if there is no heat recovery []
	thermal_capacitance_per_floor_area: Thermal capacitance of the room per floor area [J/m2K]
	T_set_heating : Thermal heating set point [C]
	T_set_cooling: Thermal cooling set point [C]
	max_cooling_energy_per_floor_area: Maximum cooling load. Set to -np.inf for unresctricted cooling [C]
	max_heating_energy_per_floor_area: Maximum heating load per floor area. Set to no.inf for unrestricted heating [C]
	heatingSupplySystem: The type of heating system. Choices are DirectHeater, ResistiveHeater, HeatPumpHeater. Direct heater 
		has no changes to the heating demand load, a resistive heater takes an efficiency into account, and a HeatPumpHeater
		calculates a COP based on the outdoor and indoor temperature 
	coolingSupplySystem: The type of cooling system. Choices are DirectCooler HeatPumpCooler. DirectCooler
		has no changes to the cooling demand load, a HeatPumpCooler calculates a COP based on the outdoor and indoor temperature 
	heatingEmissionSystem: How the heat is distrubuted to the building
	coolingEmissionSystem: How the cooling energy is distributed to the building

The default settings are
```python
	window_area=4.0,
	external_envelope_area=15.0,
	room_depth=7.0,
	room_width=5.0,
	room_height=3.0,
	lighting_load=11.7,
	lighting_control = 300.0,
	lighting_utilisation_factor=0.45,
	lighting_maintenance_factor=0.9,
	U_walls = 0.2,
	U_windows = 1.1,
	ACH_vent=1.5,
	ACH_infl=0.5,
	ventilation_efficiency=0.6,
	thermal_capacitance_per_floor_area = 165000,
	T_set_heating = 20.0,
	T_set_cooling = 26.0,
	max_cooling_energy_per_floor_area=-np.inf,
	max_heating_energy_per_floor_area=np.inf,
	heatingSupplySystem=supplySystem.OilBoilerMed,
	coolingSupplySystem=supplySystem.HeatPumpAir,
	heatingEmissionSystem=emissionSystem.NewRadiators,
	coolingEmissionSystem=emissionSystem.AirConditioning,
```
### Solve for Energy and Lighting
Once initialised, you may solve the building for thermal energy demand and lighting demand 

```python
#Solve for building energy
my_building.solve_building_energy(internal_gains, solar_gains, T_air, T_m_prev)

#Solve for building lighting
my_building.solve_building_lighting(ill, occupancy)
```
### Extract Results
The results are bound to the Building Object, in this example `my_building`
```python
my_building.heatingDemand, space heating demand of the building
my_building.heatingSysElectricity, heating electricity consumption
my_building.heatingSysFossils, heating fossil fuel consumption 
my_building.coolingDemand, space cooling demand of the building
my_building.coolingSysElectricity, electricity consumption from cooling
my_building.coolingSysFossils, fossil fuel consumption from cooling
my_building.electricityOut, electricty produced from combined heat pump systems
my_building.sysTotalEnergy, total exergy consumed (electricity + fossils) for heating and cooling
my_building.heatingEnergy, total exergy consumed (electricity + fossils) for heating 
my_building.coolingEnergy, total exergy consumed (electricity + fossils) for cooling
my_building.COP, COP of the heating or cooling system

mybuilding.lighting_demand, Lighting Energy Required for the timestep
```

# Radiation Example

In the previous example we assumed that the radiaiton and illuminance trasmitting through the windows were known. This example explains how this value can be calculated

### Import Classes
```python
from radiation import Location
from radiation import Window 
```
### Initialise the Location with an EPW (energy plus weather file)
```python
#Initialise the Location with a weather file
Zurich = Location(epwfile_path=os.path.join(mainPath,'auxillary','Zurich-Kloten_2013.epw'))
```

Weather files can be donwloaded from [the energy plus website](https://energyplus.net/weather)

### Calculate the sun position
```python
HOY = 3993 #Hour of the year #9:00 am 16 June
#Determine the solar azimuth and altitude angle 
Altitude, Azimuth = Zurich.calc_sun_position(latitude_deg=47.480, longitude_deg=8.536, year=2015, HOY = HOY)
```

### Define the windows
```python 
SouthWindow = Window(azimuth_tilt=0, alititude_tilt = 90, glass_solar_transmittance=0.7,
		 glass_light_transmittance=0.8, area = 1) 
EastWindow = Window(azimuth_tilt=90, alititude_tilt = 90, glass_solar_transmittance=0.7,
		 glass_light_transmittance=0.8, area = 1)
WestWindow = Window(azimuth_tilt=180, alititude_tilt = 90, glass_solar_transmittance=0.7,
		 glass_light_transmittance=0.8, area = 1) 
NorthWindow = Window(azimuth_tilt=270, alititude_tilt = 90, glass_solar_transmittance=0.7,
		 glass_light_transmittance=0.8, area = 1)  
RoofAtrium = Window(azimuth_tilt=0, alititude_tilt = 0, glass_solar_transmittance=0.7,
		 glass_light_transmittance=0.8, area = 1) 
```
Here an azimuth tilt of 0 is the south facing position, east is 90

An altitude tilt of 90 is a vertical window, and 0 is a horizontal

### Calculate Solar Gains and illuminance through the window

```python
### Loop through all windows
for selected_window in [SouthWindow, EastWindow, WestWindow, NorthWindow, RoofAtrium]:
	selected_window.calc_solar_gains(sun_altitude = Altitude, sun_azimuth = Azimuth, 
									normal_direct_radiation= Zurich.weather_data['dirnorrad_Whm2'][HOY], 
									horizontal_diffuse_radiation = Zurich.weather_data['difhorrad_Whm2'][HOY])
	selected_window.calc_illuminance(sun_altitude = Altitude, sun_azimuth = Azimuth, 
									normal_direct_illuminance = Zurich.weather_data['dirnorillum_lux'][HOY], 
									horizontal_diffuse_illuminance = Zurich.weather_data['difhorillum_lux'][HOY])
```

### Extract Data

```python
# Solar Gains incident on the window
print SouthWindow.incident_solar # [W]

#Solar gains transmitted to the building
print SouthWindow.solar_gains #[W]

#Illuminance incident on window
print SouthWindow.incident_illuminance #[lumens]

#Illuminance Transmitted through window
print SouthWindow.transmitted_illuminance #[lumens]
``` 

# Run Annual Simulation

This example combines the above examples to run a building simulation for one year

### Import Classes
```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib
from buildingPhysics import Building #Importing Building Class
import supplySystem
import emissionSystem
from radiation import Location
from radiation import Window 
```

### Initialise Location
```python
#Initialise the Location with a weather file
Zurich = Location(epwfile_path='Zurich-Kloten_2013.epw')
```

### Initialise Building study 
```python
Office=Building(window_area=4.0,
				 external_envelope_area=15.0,
				 room_depth=7.0,
				 room_width=5.0,
				 room_height=3.0,
				 lighting_load=11.7,
				 lighting_control = 300.0,
				 lighting_utilisation_factor=0.45,
				 lighting_maintenance_factor=0.9,
				 U_walls = 0.2,
				 U_windows = 1.1,
				 ACH_vent=1.5,
				 ACH_infl=0.5,
				 ventilation_efficiency=0.6,
				 thermal_capacitance_per_floor_area = 165000,
				 T_set_heating = 20.0,
				 T_set_cooling = 26.0,
				 max_cooling_energy_per_floor_area=-np.inf,
				 max_heating_energy_per_floor_area=np.inf,
				 heatingSupplySystem=supplySystem.OilBoilerMed,
				 coolingSupplySystem=supplySystem.HeatPumpAir,
				 heatingEmissionSystem=emissionSystem.NewRadiators,
				 coolingEmissionSystem=emissionSystem.AirConditioning,)
```

### Define Windows
```python
#Define Windows
SouthWindow = Window(azimuth_tilt=0, alititude_tilt = 90, glass_solar_transmittance=0.7,
				 glass_light_transmittance=0.8, area = 4)
```

### Read an occupancy profile and define some constants
```python

#Read Occupancy Profile
occupancyProfile=pd.read_csv(os.path.join(mainPath,'auxillary','schedules_el_OFFICE.csv'))

#Define constants for the building
gain_per_person = 100 #W per person
appliance_gains= 14 #W per sqm
max_occupancy=3.0
#Starting temperature of the builidng
T_m_prev=20
```

### Loop through all 8760 hours of the year and solve
```python
for hour in range(8760):

	#Occupancy for the time step
	occupancy = occupancyProfile.loc[hour,'People'] * max_occupancy
	#Gains from occupancy and appliances
	internal_gains = occupancy*gain_per_person + appliance_gains*Office.floor_area

	#Extract the outdoor temperature in Zurich for that hour
	T_out = Zurich.weather_data['drybulb_C'][hour]

	Altitude, Azimuth = Zurich.calc_sun_position(latitude_deg=47.480, longitude_deg=8.536, year=2015, HOY=hour)

	SouthWindow.calc_solar_gains(sun_altitude = Altitude, sun_azimuth = Azimuth, 
								normal_direct_radiation= Zurich.weather_data['dirnorrad_Whm2'][hour], 
								horizontal_diffuse_radiation = Zurich.weather_data['difhorrad_Whm2'][hour])

	SouthWindow.calc_illuminance(sun_altitude = Altitude, sun_azimuth = Azimuth, 
								normal_direct_illuminance = Zurich.weather_data['dirnorillum_lux'][hour], 
								horizontal_diffuse_illuminance = Zurich.weather_data['difhorillum_lux'][hour])


	Office.solve_building_energy(internal_gains=internal_gains, solar_gains=SouthWindow.solar_gains,T_out=T_out, T_m_prev=T_m_prev)

	Office.solve_building_lighting(illuminance=SouthWindow.transmitted_illuminance, occupancy=occupancy)

	#Set the previous temperature for the next time step
	T_m_prev=Office.T_m_next

```

