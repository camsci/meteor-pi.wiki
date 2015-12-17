# Handling images from our cameras

The processing of the video to look for meteors is quite complicated as there are a lot of distracting phenomena and artifacts which appear very similar to meteors, planes and satellites. These include:

- Dave's bathroom light. This not only appears as a bright splodge, but also reflects off neighbouring houses and trees.
- Car headlights. These reflect off buildings and trees, and move.
- Thermal noise. There's a lot of fuzz in some of the images.
- Line artifacts. Sometimes the video digitiser misses a line, and replaces it with a bright grey streak.

The video from the camera is read into a rolling buffer, around 30 seconds long.

Once every 30 seconds, the thermal noise of the video stream is estimated. This is done by studying every 499th pixel from top to bottom of the image, in the first 16 frames in the rolling buffer. The standard deviation of each pixel's value in those frames is estimated. These standard deviations are then averaged.

It takes groups of 3-4 frames (set by `TRIGGER_FRAMEGROUP`), and stacks them together to reduce the noise. It then compares the stack with one taken a few iterations previously (set by `STACK_COMPARISON_INTERVAL`). A search is made for pixels which satify the following criteria:

- The pixel have brightened by more than 3.5 standard deviations between the two stacks.
- The pixel must be part of a reasonably compact bright splodge. It must be more than 3.5 standard deviations brighter than 6/8 of the pixels in a square grid at a separation of 16 pixels to each side of it.

A map is made of such pixels, and each pixel keeps a counter of how many times it has met the criteria above. A search is made for groups of more than 10 connected pixels which all satisfy the above, but pixels are excluded from the counting if they have previously triggered more than twice as often as the average pixel. This excludes trees, houses, etc, which don't move but change brightness lots.

Groups are also excluded if they span fewer than three lines of the image, so that line artifacts are ignored.

Once a group of 10 or more connected pixels is found, its centroid is calculated, and it is registered as a bright object detection.

A registry is kept of the bright objects which are currently being tracked. If this new detection is within 100 pixels of an object currently being tracked, it is assumed to be the same object, and is added to a catalogue of sightings of that object.

Otherwise, the detection is taken to be of a new object.

Objects remain in the registry until either (a) they have been there for 30 seconds (we won't be able to make a video of the object unless we dump it now, as the rolling buffer's about to overwrite itself), or (b) it's not been sighted for 2 seconds.

When an object is purged from the registry, it is discarded if it was only seen once. Otherwise, a video is generated and other metadata stored.

## Time lapse photography

In addition to meteor hunting, the cameras also record time lapse exposures. Presently these are taken once every 30 seconds, for 29 seconds.

This is set up so that there is almost always a time lapse exposure in progress -- thus if users want to make star trial diagrams by stacking the images together they'll get continuous lines marking the path of each star, without gaps between the exposures.

These time lapse exposures of semantic type `meteorpi:timelapse/lensCorr` are made simply by averaging video frames over the duration of the exposure. Barrel correction is applied to the image.

Time lapse exposures of type `meteorpi:timelapse/bgrdSub/lensCorr` are made by subtracting an estimate of the sky background from each pixel, and then applying a gain of 5x to the image. The sky background is estimated to be the modal (i.e. most common) brightness of each pixel over the preceding 20 minutes. The statistical metric is used because it kills hot pixels, but is insensitive to the fact that some pixels have had stars pass through them for a couple of minutes. It does kill Polaris, though.