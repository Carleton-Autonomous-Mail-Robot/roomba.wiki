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

# driverBluetooth.py
## Description
Reads Bluetooth data from the pi, publishes it to beacons

## Publishes
beacons (String)


# driverInfared.py
## Description
Reads IR data from the sensors, publishes it to wall topic

## Publishes
wall (String)

# driverNetworkInterface.py
## Description
Communicates with the webhost, and publishes received messages to perceptions
## Publishes
perceptions (String)

# navigator.py
## Description
Calls routeSearcher and publishes the data

## Publishes
perceptions (String)

# perceptionTranslatorBattery.py
## Description
Reads data from the create_autonomy package from the topic battery/charge_ratio, and modifies it to be understood by perceptions

## Subscribes
battery/charge_ratio (Float32)

## Publishes
perceptions (String)

# perceptionTranslatorBluetooth.py
## Description
Reads data from the beacons topic and interrupts it against known node data, and modifies it to be understood by perceptions.
This allows you to determine where in the tunnels you are

## Subscribes
beacons (String)

## Publishes
perceptions (String)

# reasonerState.py
## Description
State machine for robot, translate perceptions and inbox data into actions

## Subscribes
perceptions (String)
inbox (String)

## Publishes
actions (String)

# userInterface.py
## Description
CLI interface for robot

## Publishes
inbox (String)


