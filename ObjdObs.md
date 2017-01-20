# Object Detector Plugin Set

## Object Observer

### Interface

#### Context

 - As needed, for example cascade for Haar-based detectors

#### Configuration

 - NamedRegion - Name string and Rectangle describing rectangle of interest
 - MaxPixels - Maximum Pixels on either image dimension
 - MaxAcross - Maximum expected object subjects within region rectangle
 - MinAcross - Minimum expected object subjects within region rectangle
 - etc...

#### Input
 - Image planes and/or ??? as needed

#### Results

 - Error or:

 - List of raw observations to be passed to ObjdElect Object Detector Election plugin.
### Tasks

 - 
