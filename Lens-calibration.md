# Lens calibration

If you use a wide-field lens in your Meteor Pi setup, you will almost certainly
need to calibrate the lens distortions which are present in its images.

Most wide-field lenses produce severely distorted images, especially if they
have adjustable zoom.

Of course, this is not much of a concern for the average CCTV installation, but
it is a severe problem for Meteor Pi. If these distortions are not corrected,
it is difficult for our software to judge how pixel coordinates in each frame
relate to positions in the sky.

In fact, uncalibrated cameras often completely fail to work out which direction
they are pointing in. The astrometry.net software cannot recognise the star
patterns present in the images, because they are too distorted.

### Capturing a calibration image

The first step is to capture a calibration image. The simplest way to do this
is to run your camera for a few days with no lens correction set up. You can do
this by generating a profile for your lens in the file
`/src/sensorProperties/lenses.xml` with the three Barrel distortion settings
all set to zero (which corresponds to no correction).

Once you've got some data from a clear night, you can use the images recorded
on this night to calibrate your lens. Once this is done, you should never need
to repeat the calibration, though if you change the zoom or focus settings on
the camera, these are likely to affect the distortions and mean that
recalibration is needed.

Pick a single calibration image to use. Ideally you should be able to see at
least 30 stars in the picture, spread widely across the field of view.

### Using a calibration image

Copy the file into the directory `meteor-pi/src/lensCalibration`. You then need
to create a JSON data file, where you will manually enter a list of stars which
are in the image. Use the demo file,
`20151218062000_Bury-St-Edmunds_frame_BS1_LC1.json` as a template.

The first two lines are the filename of the image file (which you just placed
in the `lensCalibration` directory, and its database ID. You can get the
database ID from the web interface page you downloaded the image from, which
should be of the form

`https://meteorpi.cambridgesciencecentre.org/image.php?id=20160317_041000_b309ab712316f6f1`

In this case, the database ID is `20160317_041000_b309ab712316f6f1`.

Below this, you need to enter a list of the pixel positions of a list of stars
in the image. To do this, open the image in a program like Photoshop or the
Gimp. Simultaneously, open a planetarium program of your choice (e.g.
Stellarium), and align the planetarium view with the field of view seen by the
camera.

Note the pixel coordinates of each star. You can generally do this by hovering
the mouse pointer over the star, and reading off a display of the pointer's
position in your image-processing program.

Then, hover the mouse pointer over the same star in your planetarium program,
and call up information about that star. Make a note of the star's HIP number
(i.e. its reference number in the Hipparcos catalogue). In Stellarium, this is
displayed in the top left of the screen by default, immediately after the
star's name.

In your JSON file, you should list each star in the form of

`[x-coordinate, y-coordinate, HIP number]`

It's up to you how many stars you include in your list, but 15 should be
considered an absolute minimum. Aim to do 25 or 30 stars. These should be
spread as widely as possible across the image. Include some stars near the
middle, and others around the edge.

Once you get into a rhythm, compiling this data shouldn't take long. It's much
easier with two monitors, or two computers, side-by-side.

### Running the calibration software

Now run the python script `calibrateLens.py` as follows:

```
./calibrateLens.py myDataFile.json
```

After a few moments, you should receive information about the best fit model of
the lens that could be calculated, based on the fact that it placed the listed
stars in the listed positions.

In the list of best fit parameters, you will find three Barrel-distortion
parameters, A, B and C. If you are happy with the fit, you should copy these
into your lens profile in `/src/sensorProperties/lenses.xml`.

Below this, you'll see a list of each of the stars you measured. It will tell
you where you said that star was, versus where the best-fit model predicts that
that star ought to appear. Often the two positions differ by a few pixels. If
the difference is more than this, you may need to worry about whether the fit
is bad. Double check your HIP numbers to ensure you didn't make a mistake with
the input data. Normally it's obvious where the mistake is, because that star
will have a much worse fit than all the others!

