## Saving
It is possible to save a preset and load it later. To do so, the `saveOption(keyname, callback)` function is used. The function requires 2 parameters: a preset *keyname* as a string, and a *callback* function which accepts a single parameter and must return an object.

<br />The object provided (from the parameter) is a data object containing the following attributes:
```javascript
data = {
    "displayDuration" : 4,  //Provides display duration value
    "phaseInDuration" : 2,  //Provides phaseIn duration value
    "phaseOutDuration" : 1, //Provides phaseOut duration value
    "phaseOverlap" : 0.5    //Provides phaseOverlap duration value
}
```

<br />The return object may contain any of the following keys/attributes with corresponding values:
```javascript
{
    "segueType" : "vertical",       //(see Setting Segue Type)
    "phaseInDuration" : 2,          //(see Setting Phases - phaseIn_duration)
    "phaseInAnimations" : [],       //(see Setting Phases - phaseIn_animation)
    "phaseOutDuration" : 2,         //(see Setting Phases - phaseOut_duration)
    "phaseOutAnimations" : [],      //(see Setting Phases - phaseOut_animation)
    "phaseOverlap" : 1,             //(see Setting Phase Overlap)
    "segueDuration" : "overlap",    //(see Setting Segue Duration)
    "fadeIn" : false,               //(see Setting Fading - fadeIn)
    "fadeOut" : false               //(see Setting Fading - fadeOut)
}
```

<br />A callback function allows presets to perform calculations if desired before returning the object with desired attributes.
```javascript
ixb.saveOption("test-option", function(data){

    var higherVal = Maths.max(data.phaseInDuration, data.phaseOutDuration);
    var pIn = higherVal,
        pOut = higherVal;
    var pOverlap = pIn / 2;

    var settingsX = {
        "segueType" : "vertical",
        "phaseInDuration" : pIn,
        "phaseInAnimations" : [
            {"transform" : "scale(0.7, 0.7)"},
            {"transform" : "scale(0.7, 0.7)"},
            {"transform" : "scale(1, 1)"}
        ],
        "phaseOutDuration" : pOut,
        "phaseOutAnimations" : [
            {"transform" : "scale(1.05, 1.05)"},
            {"transform" : "scale(0.7, 0.7)"},
            {"transform" : "scale(0.7, 0.7)"}
        ],
        "phaseOverlap" : pOverlap,
        "loopCount" : 3,
        "segueDuration" : "overlap",
        "fadeIn" : false,
        "fadeOut" : false
    };

    return settingsX;

});
```


## Loading
If a preset has been saved, then the `loadOption(keyname)` function can be used to load it, given the associate keyname:
```javascript
ixb.loadOption("test-option");
```

#### Defaults
A set of default animation options are provided:

Option | Description
---|---
ixb_1 | Stack (no fade)
ixb_2 | Vertical simple
ixb_3 | Vertical-reverse simple
ixb_4 | Horizontal simple
ixb_5 | Horizontal-reverse simple
ixb_6 | Stack with fade
ixb_7 | Fade, with fade-out drop
ixb_8 | Slide focus, with slight zoom
ixb_9 | Squash to focus
ixb_10 | Fold-in Fold-out