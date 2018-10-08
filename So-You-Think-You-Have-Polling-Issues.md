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
And in very recent kernels (I'm using 4.18) there's also a paramter for keyboards, which renders all the custom kernels/etc here moot.
* usbhid.mousepoll - Sets polling interval for all mice
* usbhid.jspoll - Sets polling interval for all joysticks
* usbhid.kbpoll - Sets polling interval for all keyboards

## Setting Kernel parameters
TODO - Just google for this, it's not that complicated

## Verifying polling rate of a device
Verifying your polling rate through gameplay is tricky, even if your FA is good
Instead it's best to use the [EVHZ](evhz-usage) utility.

## Polling for keyboards - Section moot if usbhid.kbpoll available
At the time of writing there is no parameter to control the polling rate for keyboards
In order to change this this the Kernel must be rebuilt (And this is not a trivial task).
On the release section of this archive you can find some prebuilt kernels, which should work for any Debian based system (Debian, Ubuntu, Mint, etc)
* 'force' releases change the polling rate of everything to 1ms and require no further configuration
* 'otherhidpoll' releases add the additional parameter 'otherhidpoll' which controls the polling rate for anything that isn't a mouse/joystick.

These releases also have some configuration changes such as making the entire kernel 'tick' at 1000Hz

## Installing a patched Kernel - Section moot if usbhid.kbpoll available
This bit is fairly easy, you'll just need admin access to the machine to do so. Read the release info carefully incase there's anything special to do
* Download the release
* Extract it
* Double-click on the following packages to install them
  * linux-image-xxxxx.deb
  * linux-firmware-xxxxx.deb
* The other files may be useful if you know what they do

# Linux USB Polling (Stepmania) - Section moot after 20180610
If you have the following setup then this section is for you:
* Linux (Any kernel/distro)
* Keyboard based input
  * JPAC
  * IPAC
  * Actual keyboards
  * Anything else that isn't a mouse/joystick (TODO: How to check this)
* Stepmania (using the X11 input driver, you almost definitely are)

In this case you need to make sure SM5 is rebuilt with at least these changes: https://github.com/stepmania/stepmania/commit/9bd2770fed48c444c31dd578fb3ff10229423d93
(If building 5.1+ after 20180610 you should have these changes)

If you don't have these changes then your polling rate is limited to your framerate, i.e old DDR style polling.

TODO: Screenshot to show issue, differences between this and device polling rate
* Kernel/hardware polling rate will show as a big wiggly graph - The typical polling issue chart
* stepmania/X11 issue will show as a series of diagonal lines in the bottom timing chart, despite the main graph looking okay. Minimum step distribution will be around 8ms timing error regardless of how well you play


And if things are still confusing/don't work right just get in touch, it'll push me to produce a finished solution instead of one 'good enough' for my setup.


