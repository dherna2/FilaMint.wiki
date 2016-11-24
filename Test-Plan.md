
# System Test Plan 
## FILAMENT AND HUMIDITY MONITORING DEVICE 


Group 4 
November 20, 2016 
Rev 1.0



### Objective:
This document describes the plan for testing the practicum project “Filamint”.  


Identify existing project information and the software that should be tested.
List the recommended test requirements.
Recommend and describe the testing strategies to be employed.
Identify the required resources and provide an estimate of the test efforts.
List the deliverable elements of the test activities.


The interfaces between the following subsystems will be tested:
* User log in
* Humidity and weight readings


The most critical performance measure to test are: 
* Alert notification for undesired humidity reading


### Test requirements:

Materials or equipment required:
* Silica beads
* New & Dead AA Batteries
* One FilaMint device
* 1kg filament - exact weight and type known
* less than 1kg filament - exact weight and type known
* 1 empty filament spool - exact weight and type known
* 5-gal bucket of water


Function test:
* The system must detect and display humidity within the container 
* The system must alert the user if humidity is too high
* The system must measure and display weight of the filament 
* The system must alert the user if filament weight is too low 
* The system must have interface for user to select filament type their using
* The container must be sealed in order to reduce humidity 
* There must be a container to hold silica beads to reduce humidity


Data integrity test:
* Verify correct data (Weight=g/Humidity=%) is displayed.
* Verify filament type user is using


Performance test: 
* Information on weight/humidity must be displayed within 5 secs when prompted
* The weight measurement accuracy must be within 1 gram at all times 
* The humidity sensor accuracy must be within 5% at all times 
* The container must be able to store at least one spool of 1kg filament


Installation Test:
* Device Turns on
* Displays correct humidity and weight of new spool
* Buttons responds and backlight works


Environmental Test:
* At least 50% of components will be recyclable
* Environment is less than 60% humidity


Use Test:
* Filament spool
* Humidity levels
* Low filament weight warnings


User Error Test:
* Menu options - incorrect button pressed
* Length check when no spool of filament is on roll
* Placing a partly used spool of filament on roll


System Error Test
* Placing more than one spool in device
* Greater than 1kg filament


Stress Test
* Filament quickly pulled from spool
* User constantly checking parameters (Prolong LCD display)
* Dunk box in 5-gal bucket of water to check air-tightness
* 3ft drop test on carpet
* Low battery
* Silica beads change color after saturation


Module Test
* Power (battery)
* Humidity sensor
* Weight Sensor
* Buttons
* LCD display


