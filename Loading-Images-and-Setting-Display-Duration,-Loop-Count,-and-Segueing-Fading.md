##Loading Images
In order to load a set of images in, an array of image urls in string format must be passed as the parameter into the `setImageList(imgList)` function.

```javascript
var imgList = [
    "images/image1.jpg",
    "images/image2.jpg",
    "images/image3.jpg",
    "images/image4.jpg"
];

ixb.setImageList(imgList);
```

##Display Duration
In order to set the display duration (in seconds), a positive number must be set as the parameter:
```javascript
ixb.setDisplayDuration(4);
```
<img src="https://github.com/Johnbastian/Ixhibition/blob/master/Diagrams/Display.jpeg"/>

##Loop Count
This indicates how many times the gallery should loop, and maps exactly to the animation-iteration-count attribute in CSS3: any legal value for the attribute will be accepted as the parameter, including "infinite".
```javascript
ixb.setLoopCount(1);
//Or
ixb.setLoopCount("infinite");
```

##Fading
It is possible to indicate whether fading in and/or out is desired, which occurs during the full duration of the phaseIn and phaseOut values respectively: 2 parameters are required, the first parameter being for phaseIn and the second being for phaseOut.
```javascript
ixb.setFade(true, true);
```