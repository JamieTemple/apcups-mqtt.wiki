apcups-mqtt is a small python script that implements an MQTT client, capable of publishing status change messages from an APC UPS.

It's been built primarily to make it super-easy for me to integrate UPS data into my OpenHAB implementation, but I guess it could be useful for anyone wanting UPS data via MQTT.

Before we go any further, let's be super-clear **If you don't have an APC UPS, THIS IS NOT FOR YOU** - so you can stop reading right now - seriously - go away - try [this](https://news.ycombinator.com/).

**Step 1**

Still here? Good. So the first thing you'll need to do is plug that UPS into the computer we're going to install things on. ... Go ahead - grab the cable that came with it, stick one end in your UPS, and the other into the computer - be gentle. (These instructions also work fine on little things too - I'm also running this on an old RPi2).

Connected? Good. Next you will need to install the `apcupsd` software on the computer. This is the 'clever' bit that chats to the UPS and provides us with the data we need. If you haven't done this already - go do it now ... (I'll wait...)

If you're looking for me to tell you how to install `apcupsd`, then you're out of luck - I'm no big fan of writing documentation, and [this guy](https://www.cyberciti.biz/faq/debian-ubuntu-centos-rhel-install-apcups/) has done a pretty splendid job already - go talk to him ;)   (TL;DR version - `apt-get install apcupsd` then update `/etc/apcupsd/apcupsd.conf`.)

All done? Good. Now go ahead and run the `apcaccess` command. If everything is as it should be, then that's going to show us a list of parameters that `apcupsd` has grabbed from our UPS - that's the good stuff that this little script needs to do it's thing.


**Step 2**

I'm working on the assumption that you've already cloned this repo somewhere on the computer that we've installed things on. If you haven't done that already, then the next part is going to be tricky - so go do some cloning ;)

**Step 3**

OK - so by this point, we've got a UPS plugged into the computer, `apcupsd` running fine, and you've fetched my little script ... before you can run things however, you're going to need to configure it to talk nicely to your MQTT broker, so let's do that now... spin up your favourite text editor, and open the `apcups-mqtt.ini` file - right now, it should look like this:

```
[mqtt]
broker_address  = 
broker_username = 
broker_password = 
client_name     = 
root_topic      = 
```

Sorry, but this script currently only supports username/password authentication with your MQTT broker for now :(

... you need to fill in these details - don't expect me to help you - you said you knew what you're doing, right?

... OK ... so for the noobs out there ...

```
[mqtt]
broker_address  = <your MQTT broker address>
broker_username = <your MQTT broker user name>
broker_password = <your MQTT broker password>
client_name     = <name this service will expose itself to the MQTT broker as>
root_topic      = <root topic for publishing messages under - e.g. 'myups'>
```
... the top 3 are super-important you get right, the bottom 2 you can pretty much stick anything in and it'll work ... maybe ... no promises ;)

**Step 4**

4. [Running apcups-mqtt](https://github.com/JamieTemple/apcups-mqtt/wiki/Running-apcups-mqtt)
5. [OpenHAB configuration](https://github.com/JamieTemple/apcups-mqtt/wiki/OpenHAB-configuration)
