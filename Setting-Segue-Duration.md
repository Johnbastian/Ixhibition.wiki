The segue duration accepts two values: "full" and "overlap". The segue duration indicates at what point the transition (going from one slide to the next) occurs and how long it lasts.
<br/>If **"full"** (default) is set, then the segue duration is indicated by:
<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;phaseOut + phaseIn - phaseOverlap. 
<br/>The segue duration starts at the beginning of the phaseOut duration of the phasing-out slide and ends at the end of the phaseIn duration of the phasing-in slide. Note: if segue type is "stack", the segue duration is set to "full" regardlessly.
```javascript
ixb.setSegueDuration("full");
```
<img src="https://github.com/Johnbastian/Ixhibition/blob/master/Diagrams/Full.jpeg"/>

<br/>If **"overlap"** is set, then the segue duration is equal to the phaseOverlap value and starts and ends at the same time.
```javascript
ixb.setSegueDuration("overlap");
```
<img src="https://github.com/Johnbastian/Ixhibition/blob/master/Diagrams/Overlap.jpeg"/>