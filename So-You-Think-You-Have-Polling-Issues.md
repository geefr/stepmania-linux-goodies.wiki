# Windows Users
This repository isn't for you. To a certain extent you actually have less problems but they may be harder to debug ;)
Head over to [HackMyCab](http://www.hackmycab.com/?portfolio=usb-polling)

# Linux USB Polling (Kernel/Global settings)
TODO: Screenshots to show this kind of polling problem

Just like on Windows Linux also generally has a USB polling rate of 125Hz. This can of course be changed in several ways, and it depends on the type of device you're using

* Mice - Anything that looks like a mouse, generally just mice
* Joysticks - Anything that looks like a joystick. This includes most DDR/ITG/PIU input adapters, but does NOT include IPACs/JPACs/Keyboards
* Keyboards - Pretty much everything else. This includes IPACs/JPACs, and even some strange things like your power button and input over your HDMI cable (Yeah, this gets...interesting...)

## Polling for mice and joysticks
As of Linux Kernel 4.2?(Pretty sure it's 4.2) there are built-in kernel parameters to control polling of HID devices.
If you're using mouse or joystick based input hardware then you don't need to patch your kernel (You might still want to if you opt for the 'force' kernel to avoid dealing with boot parameters)
* mousepoll - Sets polling interval for all mice
* jspoll - Sets polling interval for all joysticks

## Polling for keyboards
At the time of writing there is no parameter to control the polling rate for keyboards
In order to change this this the Kernel must be rebuilt (And this is not a trivial task).
On the release section of this archive you can find some prebuilt kernels, which should work for any Debian based system (Debian, Ubuntu, Mint, etc)
* 'force' releases change the polling rate of everything to 1ms and require no further configuration
* 'otherhidpoll' releases add the additional parameter 'otherhidpoll' which controls the polling rate for anything that isn't a mouse/joystick.

These releases also have some configuration changes such as making the entire kernel 'tick' at 1000Hz

## Installing a patched Kernel
This bit is fairly easy, you'll just need admin access to the machine to do so. Read the release info carefully incase there's anything special to do
* Download the release
* Extract it
* Double-click on the following packages to install them
  * linux-image-xxxxx.deb
  * linux-firmware-xxxxx.deb
* The other files may be useful if you know what they do

## Setting Kernel parameters
TODO

## Verifying polling rate of a device
TODO: instructions for use of evhz
TODO: modified/patched version of evhz as the stock version is aimed at mice only

# Linux USB Polling (Stepmania)- WARNING: OUTDATED INFORMATION
There are some additional issues within stepmania itself at the time of writing.
These may not be very obvious at all but essentially make stepmania act on a per-frame timing system (Old DDR) vs actual input timestamps (New DDR, ITG/PIU).
If you have the following setup then this section is for you:
* Linux (Any kernel/distro)
* Keyboard based input
  * JPAC
  * IPAC
  * Actual keyboards
  * Anything else that isn't a mouse/joystick (TODO: How to check this)
* Stepmania (using the X11 input driver, you almost definitely are)

Links:
* [Bug report](https://github.com/stepmania/stepmania/issues/1590)
* [Pull request with fix (wip)](https://github.com/stepmania/stepmania/pull/1594)

TODO: Screenshot to show issue, differences between this and device polling rate
* Kernel/hardware polling rate will show as a big wiggly graph - The typical polling issue chart
* stepmania/X11 issue will show as a series of diagonal lines in the bottom timing chart, despite the main graph looking okay. Minimum step distribution will be around 8ms timing error regardless of how well you play

TODO: With some more work this section won't be needed at all, but it's better overall for sm to have polling issues than completely non-functioning input handlers...

To resolve this polling problem there are several solutions
* Increase your framerate - Not recommended, even if you had 1000fps the timing wouldn't be completely correct
* Switch to a joystick based input (Ghettio, arcade input boards)
* TODO: Install a prebuilt Linux release with these fixes - No prebuilt version available, fixes not finished/merged into stepmania upstream.
* Pull the changes to the event driver and rebuild stepmania

Once a working copy of stepmania is installed the following steps should result in a working setup:
* Add the user running stepmania to the 'input' group - This allows the user to access the hardware directly, without going through X11
* Run stepmania once with the default settings and setup the input mappings
* Edit Preferences.ini and set 'InputDrivers=LinuxEvent'
* Run stepmania and check the inputs still work

By setting InputDrivers in Preferences.ini the X11 driver will never be loaded and the Event driver will be used for keyboard inputs.
This does have some rather large side effects (at the time of writing)
* Some key combinations just won't work
* The input device list will show things like your power button and other keyboard-like things (Technically you could use these as input buttons...)
* If anything is wrong in the setup you won't be able to press any buttons and stepmania will stop responding

And if things are still confusing/don't work right just get in touch, it'll push me to produce a finished solution instead of one 'good enough' for my setup.


