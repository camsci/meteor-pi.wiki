# Developing with the web UI

The on-camera python server only provides the REST interface, it does not provide any UI itself. Instead this is contained in the `src/cameraWebsite` directory. In order to test any changes to the web interface it's therefore necessary to run both the REST service and the UI.

## Running the REST service

The service can be found in `src/pythonModules/meteorpi_server`. To run it you can just run the __init__.py within the meteorpi_server package. When run directly this will create a server using the Tornado WSGI runner, running on port 12345 and blocking. Ctrl-C to kill the server if running from the command line, if using PyCharm a right click on the __init__.py and selecting 'Run...' (or Ctrl-Shift-F10) will open a console allowing for restart and other management operations.

This assumes you've installed the `meteorpi_model` and `meteorpi_fdb` modules. To do this (strongly suggesting using virtualenv at this point) you can do:

````
> cd meteorpi/src/pythonModules
> python meteorpi_model/setup.py develop
> python meteorpi_fdb/setup.py develop
> python meteorpi_server/setup.py develop
> python meteorpi_client/setup.py develop
````

If you have an empty database, running any of the unit tests from the meteorpi_client module will leave it populated with dummy data, which can be handy when testing changes to the UI. You can run these tests with:

````
> cd meteorpi_client
> nosetests
````

(note - this seems to be broken from the command line at the moment, looks like a bug in how nose loads modules under certain conditions. The tests do work!)

## Running the web UI

The web UI uses Yeoman to generate the skeleton structure, and thence Bower and Gulp to build:

````
> cd src/cameraWebsite
> bower install
````

Having done this you should be able to run the un-optimised (and therefore readable in a debugger) using `http-server src` (if you don't have this use `npm install -g http-server` to get it)

If this all works you should have the API at localhost:12345 and the UI at localhost:8080. The web client using the JSONP version of the API so can communicate safely with the API across the different ports, although in production this wouldn't be strictly necessary.