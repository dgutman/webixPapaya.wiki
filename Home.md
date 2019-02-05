Welcome to the webixPapaya wiki!



Some internal commands we have begun uncovering.

## Get the currently selected overlay index  <br/>
`papayaContainers[0].viewer.getCurrentScreenVolIndex()`

## Set the currently selected overlay  <br/>
`papayaContainers[0].viewer.setCurrentScreenVol(3)`


## Changing the MIN value for the current screen volume  <br/>
<p>* Set minimum value for layerN  <br/>
`papayaContainers[0].viewer.screenVolumes[layerN].screenMin =0.995;`  <br/>
<p>* Update 255x(max/min) ratio for colorspace mapping  <br/>
`papayaContainers[0].viewer.screenVolumes[layerN].updateScreenRange()`  <br/>
<p>* Update viewer  <br/>
`papayaContainers[0].viewer.drawViewer(true, false);`  <br/>
<p>* Update selection  <br/>
`papayaContainers[0].viewer.setCurrentScreenVol(layerN)`  <br/>

