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
```json 
{ 
   "torque": {
       "x": float,
       "y": float,
       "z": float
    }
}
```