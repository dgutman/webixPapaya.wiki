Welcome to the webixPapaya wiki!



Some internal commands we have begun uncovering.

## Get the currently selected overlay index
papayaContainers[0].viewer.getCurrentScreenVolIndex()

## Set the currently selected overlay
papayaContainers[0].viewer.setCurrentScreenVol(3)


## Changing the MIN value for the current screen volume
* set minimum value for layerN
`papayaContainers[0].viewer.screenVolumes[layerN].screenMin =0.995;`
* update 255x(max/min) ratio for colorspace mapping
`papayaContainers[0].viewer.screenVolumes[layerN].updateScreenRange()`
* update viewer \n
<p>`papayaContainers[0].viewer.drawViewer(true, false);`
* update selection
`papayaContainers[0].viewer.setCurrentScreenVol(layerN)`

