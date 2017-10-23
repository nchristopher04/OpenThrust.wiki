# Creating The File
1. Create an empty text file and name it "settings.cfg" in the working directory of OpenThrust
2. Copy the template provided below
3. Fill in the values as instructed below
# Template
convergeWeighting:  
oxTankVolume:  
throatArea:  
exitArea:  
timeStep:  
OF:  
integrationType:  
flowModel:  
# Filling in the Template
**Note**: Do not leave any whitespace in the file except for line breaks.  
**convergeWeighting**  
**oxTankVolume**  
This is the volume of the oxidizer tank, the value should be in cubic meters.  
**throatArea**  
This the nozzle throat area, the value should be in square meters.  
 **exitArea**  
This is the nozzle exit area, the value should be in square meters.  
**timeStep**  
This is the timeStep value, the value should be in seconds. It is recommended that this value stays below 1 and above 0.001 for both speed and accuracy.  
**OF**  
This is the oxidizer fuel ratio of the rocket. This program makes the assumption that this remains constant. To find this value, divide the mass of the initial oxidizer by the mass of the fuel grain.  
**integrationType**  
A value of 1 will decrement the mass of the oxidizer by the product of the flow rate and the time step, while a value of 2 will use Adams integration to decrement the mass.  
**flowModel**  
A value of 1 will use a relatively basic process to calculate the mass flow rate compared to a value of 2. It is recommended that this value is set to 2.
# Example file
convergeWeighting:0.2  
oxTankVolume:0.0069  
throatArea:0.000382646  
exitArea:0.00181001  
timeStep:0.05  
OF:2.1  
integrationType:2  
flowModel:2  