Welcome to the Vertical Photo Placer Plugin user guide!

![ADJ_Principle](https://github.com/verticalphotoplacer/VerticalPhotoPlacerPlugin/blob/master/icon/app_smaller.png?raw=true) The Vertical Photo Placer Plugin (VPP) is a free open source plugin for QGIS that performs quick placement of vertical drone photos on map.

The objective of VPP is to provide a tool for quickly geo-referencing and visualization of vertical drone photos on map. Geo-reference is done by generating a world file for each photo according to ESRI specification, see https://en.wikipedia.org/wiki/World_file for detailed information.

This plugin should be used in cases when quick information visualization is needed such as disaster response. If geo-referencing accuracy is top priority, more advanced tools should be considered.

## Quick Start
VPP has a simple user interface. 

## Improving visualization of vertical drone photos


### Home point position
![Homepoint_Principle](https://github.com/verticalphotoplacer/VerticalPhotoPlacerPlugin/blob/master/docs/homepoint_principle.png?raw=true)

### Adjacent photo matching
To be updated.
![ADJ_Principle](https://github.com/verticalphotoplacer/VerticalPhotoPlacerPlugin/blob/master/docs/adj_principle.png?raw=true)

### Simple correction
![SimpleCorr_Principle](https://github.com/verticalphotoplacer/VerticalPhotoPlacerPlugin/blob/master/docs/simplecorr_principle.png?raw=true)

This feature tries to estimate photo's ground altitude from GPS altitude. The ground altitude is considered part of GPS altitude. The remaining part is terrain elevation. Therefore, to use Simple correction, a digital elevation data file (DEM) is required. DEM file could be SRTM or any applicable datasets. 

Because Simple correction uses GPS altitude which may often be less stable than Barometer altitude, this feature should be used in case where the photos do not have Barometer altitude. 