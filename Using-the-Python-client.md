#MeteorPi Python Client

Part of the MeteorPi project is a Python client which can be used to access data in a MeteorPi node (camera or central server) directly from your own Python code. This client accesses the same APIs (Application Programmer Interface) as used by the web interface, so anything you can do through the web UI can be done from your own code.

##Installation

We recommend the use of a virtual environment to avoid problems with random existing library versions. To set one up, use it, and install the MeteorPi client you can run the following:

````
> virtualenv my_env
> source my_env/bin/activate
> pip install meteorpi_client
````

##Configuration

To use the client you need to have a MeteorPi server running somewhere. This could be a local camera or a central server - both have the same API interface. For a camera, you can get the URL of the API by adding `/api/` to the URL of the home page. For example, if your camera's web interface is accessible at `https://192.168.0.17/`, the API URL will be `https://192.168.0.17/api/`. Note that you need the complete URL, including the `https` bit!

Once you have this information, you should be able to run Python and test out the communication, shown below on my test server (my API server is running at `http://localhost:12345`, this is the default if you're working with the server code and simply run the server package)

````python
(test-env)tom@Ogre ~ $ python
Python 2.7.6 (default, Mar 22 2014, 22:59:56) 
[GCC 4.8.2] on linux2
Type "help", "copyright", "credits" or "license" for more information.
>>> import meteorpi_client as client
>>> c = client.MeteorClient(base_url='http://localhost:12345')
>>> c.list_cameras()
['aabbccddeeff', '001122334455']
````

The results above show that I've successfully connected to the API, and asked it to show me the IDs of available cameras. It's returned some suspiciously fake looking data, but that's fine as I'm running against my own test data set. In your case you'll probably see a single camera ID (if you're connecting to your local camera) or many more (if you're connecting to the central server).

From here you can work with the search and retrieval operations, of which more when I have a chance to finish this document...
