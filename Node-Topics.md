# bumperReasoner.py
## Description:
Reads bumper data from the perceptions topics, and publishes directional data from that information
### Subscribes
perceptions (String)
### Publishes
actions (String)

# IRDistanceCalc.py
## Description:
Calculates distance of robot from wall, and the angle from the target angle.

### Publishes
perceptions (String)

# actionTranslator.py 
## Description:
Translates data from the actions topic and publishes that data to various create_autonomy topics which control sensors and actuators.

### Subscribes
actions (String)

#driverBluetooth.py
## Description
Reads Bluetooth data from the pi, and compares it against known values of the beacons

## Publishes
perceptions (String)


#driverInfared.py
## Description
Reads IR data from the sensors, publishes it to wall topic

## Publishes
wall (String)

#driverNetworkInterface.py
## Description
Communicates with the webhost, and publishes received messages to perceptions
## Publishes
perceptions (String)

#navigator.py
## Description

## Publishes
perceptions (String)

