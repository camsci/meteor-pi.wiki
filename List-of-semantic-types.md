The following semantic types are in use.

All semantic types may be suffixed with `/lensCorr` to indicated that barrel correction has been applied, or `/bgrdSub` to indicate the sky background has been subtracted.

In a production environment, all images are `/lensCorr` as there's no use for uncorrected images. In development, there are two versions of every image.

`meteorpi:timelapse` -- Time lapse photograph.

`meteorpi:triggers/event/previousFrame` -- A stacked group of frames taken about half a second before an object triggered the camera.

`meteorpi:triggers/event/triggerFrame` -- The stacked group of frames in which the object was first sighted.

`meteorpi:triggers/event/timeAverage` -- A stack of all the video frames recorded while the object was being tracked.

`meteorpi:triggers/trigger` -- A video of an object that triggered the camera.

`meteorpi:triggers/event/mapDifference` -- A diagnostic map indicating why the camera thought this trigger was interesting. It's the difference between trigger2-trigger1, renormalised so that pixels which clip to 255 have brightened enough to trigger the camera.

`meteorpi:triggers/event/mapExcludedPixels` -- A diagnostic map indicating why the camera thought this trigger was interesting. This is a map of how often each pixel has brightened in the past. Pixels which clip to 255 are those which are being ignored for being hyperactive.

`meteorpi:triggers/event/mapTrigger` -- A diagnostic map indicating why the camera thought this trigger was interesting. This is a map (in grey) of the pixels in MAP 0 which had brightened by more than 3.5 standard deviations. Everything else is zero. Pixels shown in white are those that form groups large enough to be taken as a credible object.

`meteorpi:path` -- A JSON-encoded list of [x,y,amplitude,UTC] frames in which the object was detected.