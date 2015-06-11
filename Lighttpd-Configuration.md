#Lighttpd Configuration

It's slow, but running a Lighttpd server with SSL, fastCGI and Flask works.

First install lighttpd on the pi and enable the appropriate modules:
````
# apt-get install lighttpd
# lighttpd-enable-mod (you need ssl and fastcgi here, run it twice)
# /etc/init.d/lighttpd stop
# /etc/init.d/lighttpd start
````
Create a virtual env to install the python code, if you haven't used `/home/pi/v_env` you need to alter the hash-bang path in the FastCGI wrapper, which can be found at [src/cameraWebsite/meteorpi-api.fcgi](https://github.com/camsci/meteor-pi/blob/master/src/cameraWebsite/meteorpi-api.fcgi).

Source your virtual env, and check out this project in the home directory (assuming you're running as the default 'pi').

You'll also need to install the appropriate FCGI server with PIP, in this case install flup with `pip install flup`. Install all the meteorpi python modules in a similar way, by entering their respective directories and running `python setup.py install`.

Set up the database as described [here](https://github.com/camsci/meteor-pi/wiki/Camera-database-configuration).

Add the following to `/etc/lighttpd/lighttpd.conf`

````
$HTTP["scheme"] == "http" {
    # capture vhost name with regex conditiona -> %0 in redirect pattern
    # must be the most inner block to the redirect rule
    $HTTP["host"] =~ ".*" {
        url.redirect = (".*" => "https://%0$0")
    }
}

fastcgi.server = ("/api" =>
    ((
        "socket" => "/tmp/meteorpi-api.fcgi.sock",
        "bin-path" => "/home/pi/meteor-pi/src/cameraWebsite/meteorpi-api.fcgi",
        "check-local" => "disable",
        "max-procs" => 4
    ))
)

alias.url = (
    "/" => "/home/pi/meteor-pi/src/cameraWebsite/src/"
)
````

Set up a default self-signed certificate:

````
# cd /etc/lighttpd/
# openssl req -new -x509 -keyout lighttpd.pem -out lighttpd.pem -days 365 -nodes
# chmod 400 lighttpd.pem
````

Modify `src/cameraWebsite/src/app/meteorpi-client.js` to use `/api/` as the urlPrefix for the API client, as the default configuration is to run on the same host and a different port.

Obtain bower, and use it to fetch the website dependencies:

````
> sudo apt-get install npm
> sudo npm install -g bower
> cd ~/meteor-pi/src/cameraWebsite
> bower update
````

This should now be ready and able to serve your camera control website out, forcing a redirect to HTTPS and making all the data available. It's possible you'll have to fiddle around with paths and URL prefixes but this all appears to work here.

Optionally you can build the optimised form of the website, this will result in fewer HTTP requests which is probably helpful considering how relatively feeble the Pi is as a multi-user web host. To do this you need to obtain gulp and run it - this will take a while (probably about ten to twenty minutes), or you could do the whole thing on a more powerful machine and copy the results across. In either case, a `dist` folder is produced by gulp and you need to ensure the directive in the lighttpd conf points to this folder for your static content. To run gulp you'll need...

````
> sudo npm install -g gulp
> cd ~/meteor-pi/src/cameraWebsite
> gulp
````