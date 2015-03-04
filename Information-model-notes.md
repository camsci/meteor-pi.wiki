# Information model

## Single event model

Events are captured over multiple frames from the camera and aggregated into a single event to be stored in the database / queried / returned by the API

* Event ID
* Event start and end coordinates, and control points to define a bezier curve in pixel coordinates
* Timestamp
* Intensity (floating point value normalised relative to this particular camera)
* Camera ID
* Within an event we have a set of associated files
  * File type - namespace prefixed type names
    * meteorpi:image - PNG stacked image
    * meteorpi:video - Video file of the observation
    * <other> - allow for other files to appear in the list
  * File ID
  * File URI

## Camera status

Each camera exposes a time-dependent metadata block containing the following:

* Camera ID (ID of the installation, not of this metadata block)
* Valid from <timestamp>
* Valid to <timestamp> or null / omitted to indicate current information
* Software version <free string>
* Latitude / longitude <float>
* Orientation
  * Altitude <float>
  * Azimuth <float>
  * Certainty <float 0-1.0>
* Lens type <lens ID>
* Camera type <camera ID>
* Occlusion regions - list of:
  * List of x,y in pixel coordinates defining perimeter of visible region
* Installation friendly name
* Installation friendly link (i.e. a link to the school website etc)

## Arbitrary image stacks

We also capture images every n minutes to allow for time-lapse videos etc.

* Stack ID
* Camera ID
* Timestamp
* Reference to PNG image by URI
* Stack type 
  * ... define a few of these, namespace prefixed IDs as used above.
