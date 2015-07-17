Firstly, before instantiating the library in javascript, a `<div>` tag with an ID must be created for the library to use. By default, the library looks for a `<div>` tag with the ID *"ixhibition"*, however another ID value can be used as long as it is passed when the library is instantiated. The `<div>` tag used **must** have an explicit `height` and `width` set, with other attributes being optional, such as `border` and `background-color`.
<br/>Instantiation will populate the assigned div tag, and will append `<style>` tags to the head in which the associated CSS will be injected in, including the animations.

####Default ID
CSS: `#ixhibition{ height: 360px; width: 640px; }`

HTML: `<div id="ixhibition"></div> `

Javascript: `var ixb = Ixhibition();`


####Custom ID
CSS: `#myGallery{ height: 360px; width: 640px; }`

HTML: `<div id="myGallery"></div>`

Javascript: `var ixb = Ixhibition("myGallery");`


##Logic
The following example provides a general overview of the logic used by Ixhibition:
![](https://github.com/Johnbastian/Ixhibition/blob/master/Diagrams/TimeGraph.jpeg)

<br/>
<br/>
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