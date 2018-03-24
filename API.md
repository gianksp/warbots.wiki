API
===============

Warbots simulator exposes a websocket API. The simulator additionally exposes a dynamically generated link id that will serve to control that session.

# Events

# Actions

## Shoot

Toggle type command, default set to false.

```json 
{ 
   "fire": boolean
}
```
## Translate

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
## Rotate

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