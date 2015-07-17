Packages that only provide additional animation sets should follow these requirements:

1. In order to avoid conflict, the keynames for the animations provided by the package should start with the package name or abbreviation, followed by an underscore, and finally followed by the preset name, i.e. *{package name}* __ *{preset name}*
<br/> An example would be if the package is called *MyAnimation*, then the keynames would follow these patterns: myanimation_[preset name] or ma_[preset name]
<br /> e.g. myanimation_1 or ma_1

    ```javascript
    //Example of saving a preset:
    ixb.saveOption("ma_1", function(data){

        var settingsX = {
            "segueType" : "vertical",
            "phaseInDuration" : 2,
            "phaseInAnimations" : [
                {"transform" : "scale(0.7, 0.7)"},
                {"transform" : "scale(0.7, 0.7)"},
                {"transform" : "scale(1, 1)"}
            ],
            "phaseOutDuration" : 2,
            "phaseOutAnimations" : [
                {"transform" : "scale(1.05, 1.05)"},
                {"transform" : "scale(0.7, 0.7)"},
                {"transform" : "scale(0.7, 0.7)"}
            ],
            "phaseOverlap" : 1,
            "segueDuration" : "overlap",
        };

        return settingsX;

    });
    ```

2. When using preset options, due to possible additional calculations required within the preset based of the `data` object provided ([see Saving](https://github.com/Johnbastian/Ixhibition/wiki/Saving-and-Loading-Options#saving)), it may be neccessary for the `loadOption(keyname)` function to be executed relatively last; i.e. after setting `setDisplayDuration(displayDuration)`, `setPhaseIn(pIn_duration, pIn_animation)`, `setPhaseOut(pOut_duration, pOut_animation)`, and/or `setPhaseOverlap(poDuration)`. Therefore, if dependant on any of the values provided by the `data` object, then it will be necessary to explain this within the package documentation or preferably provide functions from the package object which take into account and deal with these attributes.