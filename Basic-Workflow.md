```python
#Define the Location with an energy plus weather file
Zurich = Location(epwfile_path='Zurich-Kloten_2013.epw')
#Define the building to be studied
Office=Building()
#Define Windows for the building
SouthWindow = Window(azimuth_tilt=0, alititude_tilt = 90, glass_solar_transmittance=0.7,
		glass_light_transmittance=0.8, area = 4)

#Calculate the Sun Position
Altitude, Azimuth = Zurich.calc_sun_position(latitude_deg=47.480, longitude_deg=8.536, year=2015, HOY=hour)
#Calculate the solar gains in the building
SouthWindow.calc_solar_gains(sun_altitude = Altitude, sun_azimuth = Azimuth, 
				normal_direct_radiation= Zurich.weather_data['dirnorrad_Whm2'][hour], 
				horizontal_diffuse_radiation = Zurich.weather_data['difhorrad_Whm2'][hour])
#Calculate the illuminance transmitted through the building 
SouthWindow.calc_illuminance(sun_altitude = Altitude, sun_azimuth = Azimuth, 
				normal_direct_illuminance = Zurich.weather_data['dirnorillum_lux'][hour], 
				horizontal_diffuse_illuminance = Zurich.weather_data['difhorillum_lux'][hour])

# Solve the building for heating and cooling
Office.solve_building_energy(internal_gains=300, solar_gains=SouthWindow.solar_gains,T_out=10, T_m_prev=20)
#Solve the building for lighting 
Office.solve_building_lighting(illuminance=SouthWindow.transmitted_illuminance, occupancy=1)


```