## EVHZ Usage
EVHZ is a utility written by Ian Kelling for verifying the polling rate of mice. With a few minor changes we can use the same tool for other input devices.

* Project URL: https://gitlab.com/iankelling/evhz

## Verifying the polling rate of any device
```sh
# First go grab a copy of evhz
git clone https://gitlab.com/iankelling/evhz.git

cd evhz

# By default evhz only handles mice-like devices, so we need to make some tweaks
# TODO: Add command line option to evhz for this and provide a pre-modded version
# In short we need to remove the check that event.type is EV_REL or EV_ABS
# This little command should do this for you
sed -i 's/event.type == EV_REL || event.type == EV_ABS/1/g' evhz.c

# Now run evhz. It should show some output any time an event happens, be it mouse movement or any button press
# evhz needs to run as root, so this will ask you for a password when run
./run
```

Now you just need to trigger 2 input events within 1ms of each other

* Start spamming your input
* Jumps work well, as you just need 2 inputs very close together
* If you see a line ending in 'Latest  1000Hz, Average   241Hz' then congratulations! you don't have any polling issues with the input itself. You can move on to testing within Stepmania.
* TODO: Would be nice if people didn't need to spam the input to verify this stuff

