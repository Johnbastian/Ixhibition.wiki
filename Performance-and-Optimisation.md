1. For a set of medium sized images, it is recommended to keep the image count well below 200 for a single instance of Ixhibition.
2. To reduce painting overhead and any other CSS rendering, it is recommended that custom animations try to utilise the CSS `transform` attribute as opposed to others like `height`, `width`, `top`, `margin-right`, etc...
<br /> For some insight on this, a [Performance Test](http://www.paulirish.com/2012/why-moving-elements-with-translate-is-better-than-posabs-topleft) was done by Paul Irish.
3. It is best to keep in mind that the CSS3 Animation is heavily dependant on percentage precision, e.g. 10.1234% vs 10.1235%, and similar. Therefore, anything that can reduce the level precision required would increase the animation performance. Refinement of this nature include:
  - Reducing display, phaseIn, and phaseOut durations
  - Reducing the number of keyframe steps/objects in the animation (array) for phaseIn and phaseOut