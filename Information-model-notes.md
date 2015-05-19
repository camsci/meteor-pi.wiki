# Information model

# This is currently out of sync with the code, need to update it! #

## Single event model & arbitrary image files

Events are captured over multiple frames from the camera and aggregated into a single event to be stored in the database / queried / returned by the API. In addition to the events we also allow for single image files to be generated from the camera outside the context of any events, these can be used for e.g. time lapse videos.

![Event and stack model diagram](https://raw.githubusercontent.com/camsci/meteor-pi/master/docs/Event_and_stack_info_model_diagram.png)

### Event, EventID & Bezier
* ID - this is the ID of the event itself, and is a compound type formed from the ID of the camera (which is globally unique) and a locally allocated ID (which may not be globally unique but must be locally unique within this camera).
* Coords - Coordinates, in camera space, describing the curve of the meteor trace. This is of the form of a bezier curve where start and end points are specified along with coordinates of the two control points, so in order the points are Start, Mid1, Mid2 and End. See [Bezier curve on wikipedia](http://en.wikipedia.org/wiki/B%C3%A9zier_curve) for more details.
* Time - the start time of this event, expressed as milliseconds since the [epoch](http://en.wikipedia.org/wiki/Unix_time).
* Intensity - a floating point value normalised relative to this particular camera ranging from 0.0 to 1.0
* Files - a list of zero or more **File** entities.

### File, FileId & FileMeta
Represents a single, downloadable, piece of binary or textual data along with associated metadata.
* MIME - the [MimeType](http://en.wikipedia.org/wiki/Internet_media_type) of the associated data, i.e. an image in PNG format would have the value 'image/png'
* NS - the namespace used to interpret the semantic type below, this is an extension point to allow servers to return semantic types we don't yet know about. For types originating from the MeteorPi project itself this MUST return the value **_meteorPi_**
* SType - a semantic type, interpreted within the namespace defined above, and used to describe the purpose of the data (as opposed to the MimeType, which describes the syntax of the data). We initially define a small set of possible values which can be used here but envisage more being added:
  * **_eventVideo_** - the data is a video file of the whole event.
  * **_eventSingleFrameImage_** - the data is a single frame from an event without any further combination.
  * **_stackedImage_** - the data consists of multiple frames stacked together to form a composite image.
* ID - a **FileID**, as with the **EventID** described above this is a composite of a globally unique camera ID and a locally (within the camera) unique ID for the file itself.
* URL - a URL from which the data can be retrieved. **Important** - this is a volatile property, if you need to compare two File objects you MUST use the ID and not this value. This value MAY change depending on where you retrieve the File object from - for example a File on a local camera installation will point to data held locally on the camera's storage, but the same object when transferred to a central repository may redirect through a content hosting system. This URL may be site-local (i.e. 192.168.x.x and friends), it SHOULD always be resolvable from the client which retrieved the File information at the time it does so.
* Meta - a list of zero or more metadata extensible metadata entries pertaining to this File. Each **FileMeta** block consists of a namespace, key within that namespace, and value. Note that the value is always a string, it is the responsibility of the client to correctly interpret this string in cases where a metadata key defines a numeric, date or other typed property.
* Sequence - an integer defining, where applicable, the ordering of this file in a set of such files. This is used to specify e.g. ordering of individual image frames from an event, it can only be used for non-volatile information and its interpretation depends on the context in which it's been retrieved.

### Image
We sometimes want to capture images that do not correspond to meteor events. The camera will do this internally in order to orient itself, and projects may with to build time-lapse or other stacked video and image types. In order to enable this we define a stand-alone **Image** type:

* CameraID - globally unique ID of the camera which produced this image.
* ImageID - locally (per camera) unique ID of the image.
* Time - as with the **Event**, this is the time in milliseconds since the epoch.
* File - a reference to exactly one **File** containing the actual image.

## Camera status

The camera status is a time-variant aggregation of information about the camera, its software, optical properties, location and orientation, and about the site where it is installed. We handle the time-variant nature of the information by specifying validFrom and validTo timestamps, with the current valid block stored with a validTo set to null. This information can, and in some cases must, be used to interpret the properties of events observed by this camera (for example we need the orientation to map from pixel coordinates to actual sky coordinates).

![Camera status model diagram](https://raw.githubusercontent.com/camsci/meteor-pi/master/docs/Camera_status_info_model.png)

* CameraID - globally unique ID for this camera installation (this is not the ID of this metadata block, as we restrict on time we don't allocate unique IDs to these objects).
* ValidFrom - timestamp, expressed in milliseconds since the epoch, from which this data is to be considered valid.
* ValidTo - timestamp, expressed in milliseconds since the epoch, up until which this data is to be considered valid, or null if the data is current.
* Software - integer, we use this to indicate the software version in use on this camera.
* Orientation - an **Orientation**, consisting of floating point values for altitude and azimuth, along with a certainty score (a floating value between 0 and 1.0) to indicate how sure we are about this orientation fix, where 1.0 indicates total lock and 0.0 total uncertainty.
* Location - a **Location** consisting of floating point values for latitude and longitude, and a boolean which will be set to true if the values were derived from GPS, false otherwise.
* Lens - a String name of the lens type in use. We use this information to correct for barrel distortion and similar geometric aberrations. We will provide standard values for all the lenses we have used, but these haven't been defined at this point.
* Camera - a String name of the type of optical sensor in use, as with the lens property we'll maintain a list of names for particular sensors.
* InstURL - a URL which can be provided by the installation, e.g. a school website.
* InstName - a free String which can be used to set the friendly (not necessarily unique) name for this camera, e.g. the name of the school in which it's installed.
* Regions - a list of **Region**, which in turn defined a list of **Point**. Each **Region** is interpreted as a closed polygon in camera coordinates within which the sky is visible. This allows us to restrict observations to only those parts of the camera frame which actually correspond to the sky, preventing erroneous readings from e.g. streetlights or ducks carrying emergency strobes. 

## Language bindings

This document does not define how the above model will manifest in any given language. This will be defined in the documentation of the HTTP REST APIs later in the project (at which point I'll add a link to them here)