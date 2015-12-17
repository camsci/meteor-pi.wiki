

## Code

If you think you might want to code something cool with our data you've got two options:

1. You could write some Python code to search the database and do things with the results, we have four Python modules (database, server, model and client), you almost certainly mostly want to look at the client and the model classes it uses - these are defined in the repository at [src/pythonModules](https://github.com/camsci/meteor-pi/tree/master/src/pythonModules) if you want to see the code, or you can read the generated docs at [pythonhosted.org](https://pythonhosted.org/meteorpi_client/index.html). All our modules are uploaded regularly to PyPI, so a simple `pip install meteorpi_client` is enough to get started!
2. You could extend our web interface. The source for this is at [src/cameraWebsite](https://github.com/camsci/meteor-pi/tree/master/src/cameraWebsite), which contains a KnockoutJS based rich client. While we run the website on the same machine as the database and HTTP server this isn't actually required - you could download the web code, make any changes or extensions you fancy, run it locally pointed at the API URL on your camera and everything should work just fine.

There are loads of potential projects, we're working up some as workshops but in the meantime our current list is on the [wiki](https://github.com/camsci/meteor-pi/wiki/Ideas-for-projects) (where there's also other helpful information).







#Lab-in-a-Box, a Pi Based Personal Laboratory
While working on Meteor Pi it’s become obvious to all involved that there’s the potential to re-use some or all of the work for other projects. This document is a proposal for how we could take the work that’s been done to date and use it to produce a base on which other, similar, projects could be built quickly and easily.

##What is Meteor Pi?
If we disregard the problem domain, that of spotting moving objects in the night sky, we can consider the Meteor Pi nodes (where, due to software homogeneity, both Cameras and the Central Server count as nodes) as boxes which perform the following functions:

1. They capture data. In Meteor Pi they use their camera, and GPS module to capture images and video, and location respectively.
2. They perform local processing of data. In Meteor Pi we apply Dominic’s image processing code and event detection to the captured video to extract interesting spatiotemporal regions, and we use astrometry.net and the GPS sensor to derive location and orientation properties which can be used to interpret data from the camera.
3. They store these data, in particular:
	1. Data files are stored in a file-system based storage medium.
	2. Records of interesting events are stored in a relational database.
	3. Both events and files have associated freely extensible metadata, but with sufficient type information (text, numeral, date etc) to allow for search.
	4. The instantaneous state of the camera, location, derived orientation etc.
	5. The relationships between all the above - events can contain files, and both files and events retain a reference to the properties of the system by which they were produced.
4. They allow for search over all the information thus stored in the relational database (this qualifier in effect defines the boundary between what should be stored in a file and what should be stored in the metadata tables in the DB)
5. They expose an external, optionally authenticated, HTTP API providing access to search and retrieval operations over their data. In addition to the raw API they also provide
	1. A web interface
	2. Python bindings to the API to facilitate its use in a more compact and semantically rich fashion.
6. They provide facilities for configurable, secure and selective transfer of data and metadata between cameras or other systems running the same, homogeneous, software stack, which can run either triggered by particular events on the node from which data are exported, or as a background task.

So, we have a system which can autonomously observe, interpret, store, index, mine and disseminate information. Clearly these operations are not unique to the problem of meteor spotting, and a system which provides them should be applicable to other domains.

###Sensors

Examining the list of functionality above, a further observation is possible: The first two functions are particular to a single sensor (defining a sensor as a device which acquires and comprehends information, providing it in a form amenable to storage and further processing). In our case we have a single sensor, as we regard the GPS as an ancillary device which helps define the status of the camera. Internally, and in the API, we have a CameraStatus entity which tracks information about the camera, and in our case this includes its location, orientation (derived from astrometry.net), and more static properties such as the type of imaging sensor and lens in use. The CameraStatus has an external UUID, and is referenced by both the Event and the FileRecord entities - properties such as location and orientation are hard-wired into the data model.

Consider that we might wish to hook up a weather station to our Meteor Pi camera node (a reasonable thing to do, weather has an obvious relation to sky observations). At the moment, because we have a single sensor, and because that sensor is a camera, there isn’t really anywhere to put this information. We could add metadata fields to files with the weather information at the time the image or video was created, but we’re still very much in a world where the file is created by the camera (recall that all FileRecord entities have a link back to a CameraStatus).

As an aside, the definition of sensor does not preclude manual input. Some projects might wish to provide a web or other interface and capture data by asking users to enter it, upload from smartphone cameras etc.

###The Laboratory - an additional abstraction layer

The CameraStatus we use at present is actually one of the most important aspects of the Meteor Pi node as a scientific instrument - it provides a strong link from an artefact (event, image, video etc) to the measuring device by which it was produced. The retention of such provenance is an essential property of good science - when you state your results you need to state the method, including the instruments, used to produce them.

For our hypothetical case of multiple sensors, where we want to consider all sensors as equally important, we could introduce an overall *LabStatus* entity. This would have a one to many relationship to zero or more *InstrumentStatus* entities, each of which would have a few fixed fields (such as the instrument type i.e. **camera**) and which would otherwise express their properties through extensible metadata fields with the same mechanism as currently used for *Event* and *FileRecord*. The *Event* and *FileRecord* would then link to the *LabStatus*, which would have an external UUID as currently used for *CameraStatus*. 

By making two changes, firstly the introduction of this additional abstraction layer, and secondly the use of the existing metadata mechanism to provide information about the instruments in the virtual lab, we would immediately gain both extensibility, and, perhaps as or more importantly, more powerful search options.

In Meteor Pi as it stands we can search for *Event* and *FileRecord* entities where the associated *CameraStatus* has a particular location (specified as minimum and maximum values for longitude and latitude), but this is accomplished by a very specific operation in the database which joins on that particular column of the *CameraStatus* table. If, instead, we use a similar internal mechanism to that used for metadata, we would immediately be able to query for *Event* or *FileRecord* instances based on any property or aggregation of properties of any associated sensor within the virtual laboratory. Returning to our hypothetical case of an additional weather station, we could immediately query for videos produced when the temperature average was above a certain value - crucially we wouldn’t have to write any new code to support this other than that required to implement the weather station data import.

##Objectives

By making the changes outlined above, we would be able to deliver an extensible platform for distributed science projects which was data and domain agnostic, but which would provide most if not all the non-domain-specific parts of such projects. It would handle storage, search, basic UI presentation, replication, user authentication and authorisation, leaving the project team to implement data capture, any local processing (their equivalent of our meteor detection code) and UI customisation.

We already have expertise with the implementation of an imaging device into this system, I could envisage a mid to near term future state where we had other options (weather stations, manual data entry forms, traffic counts etc) which could be used as modules to rapidly build a custom lab in a box system. 
