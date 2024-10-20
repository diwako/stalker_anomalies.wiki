# Comet

The comet anomaly is a wandering anomaly, it does stay put in one place like many other. It burns, set aflame, and kills anyone which it touches. True to its game counter part it goes in a fixed path loop.

## Setup

This anomaly is an 3den editor based module only. Due to the advanced setup you cannot use it in Zeus alone, except if you use scripting.

It follows a set of markers which have a number appended at the end. Recommended are "Empty" markers for this. It will follow all 3 axis of the marker, that include height.

As example, setting the "Marker" field in the module to `comet_path` means the comet will follow along markers starting with the name `comet_path0` and then to the next increasing number that is `comet_path1`.

That means with this set of markers:

- `comet_path0`
- `comet_path1`
- `comet_path2`
- `comet_path3`
- `comet_path4`
- `comet_path5`
- `comet_path6`

The comet will start at marker `comet_path0` then to `comet_path1`... until it reaches marker `comet_path6`. From there it will go to `comet_path0` to complete the loop and start a new round.

This path gets smoothened using bezier curves. If you see the comet clip through walls or the terrain, you can either adapt the marker positions or uncheck the smoothing, then it will go straight from marker to marker.

**The first marker MUST end with a 0!**

## Scripting

This function can only be run on server.

```
Function: diwako_anomalies_main_fnc_createComet

Parameter:
    _marker - marker ID of path objects, will be used to move said path (default: "")
    _speed - measured in meters per second (default: 6)
    _smoothCurves - interpolates the path corners using bezier curves (default: true)

Returns:
    Anomaly Trigger
```

# Psy Discharge

A ball shaped anomaly suddenly appearing in the sky. The shape grows until it bursts and unleashes "psy energy" which damages anyone standing beneath the sphere.

## Setup

The module in 3den will fire upon mission preview or start, you can prevent this by using trigger logic. I am sure there are tons of tutorials around to delay module activation until then.

This anomaly is included for Zeus, if you have the Zeus Enhanced mod enabled.

## Scripting

This function **MUST** be run on **ALL** machines!

```
Function: diwako_anomalies_main_fnc_createPsyDischarge

Parameter:
    _pos - PositionASLwhere the anomaly should be (default: [0,0,0]])

Returns:
    nothing
```
