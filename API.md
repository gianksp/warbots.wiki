Overview
===============

Warbots simulator integrates via websocket through AWS IoT SDK. The simulator additionally generates a dynamic link id that will serve to control that session. Creating an [AWSIoTMQTTClient](https://github.com/aws/aws-iot-device-sdk-python) and subscribing it to ***{link_id}-downstream*** topic will allow you to receive incoming messages (Events) from the web simulator session. You send messages (Actions) from your code to the web simulator by publishing messages (Actions) to ***{link_id}-upstream*** topic.

# Actions

These are all the supported commands that can be sent to the web simulator. These "upstream" messages are sent to ***{link_id}-upstream***

## Fire

Toggle type command, default set to false.

```json 
{ 
   "fire": boolean
}
```
## AddForce

Apply the force instantly with a single function call. Depends on the mass of robot so more force must be applied to push or twist higher-mass objects the same amount as lower-mass objects. the unit of the force parameter is applied to the robot as mass*distance/time^2.

```json 
{ 
   "force": {
       "x": float,
       "y": float,
       "z": float
    }
}
```
## AddTorque

Apply the force instantly with a single function call. Depends on the mass of robot so more force must be applied to push or twist higher-mass objects the same amount as lower-mass objects. the unit of the force parameter is applied to the robot as mass*distance/time^2.

```json 
{ 
   "torque": {
       "x": float,
       "y": float,
       "z": float
    }
}
```

# Events

These are all the supported events that can be received from the web simulator. These "downstream" messages are received from ***{link_id}-downstream***

## Vector

Is a 3D Vectorial datatype that represents a position, rotation or velocity in space.

```json 
Vector:
    x: float,
    y: float,
    z: float
```


## Status Event

Received every 0.5 seconds, information about the player's bot.

```json 
{ 
   "eventType":"STATUS",
   "item": {
       "id":int,
       "position": Vector,
       "rotation": Vector,
       "velocity": Vector,
       "angularVelocity": Vector,
       "hp":float,
       "heat":float
    }
}
```

## Radar Scan Event

Received every 0.5 seconds, information about the player's radar sensor field of vision.

```json 
{ 
   "eventType":"SCAN",
   "items": [{
       "id":int,
       "position": Vector,
       "rotation": Vector,
       "velocity": Vector,
       "angularVelocity": Vector,
       "hp":float,
       "heat":float
    }]
}
```