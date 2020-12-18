#ROS Installation on a Raspberry Pi 4

##1. Hardware Setup
* Raspberry Pi 4 Model B 8GB (PiShop.us link)
* A microSD card, preferably 128GB or greater, Class 10 or above
  * Generally any model will do, we used a Samsung 128GB microSD card (Amazon link).
  * Here is some information about SD card speeds benchmarked on Raspberry Pi.
  * Here is information SD card speed ratings.
* Raspberry Pi CPU cooler
  * A cooler is required to get the full performance out of the Pi. Coolers integrated with cases for the Raspberry Pi are common, but for embedded applications, a case is not strictly necessary and limits cooling potential. We opted for a copper heat pipe cooler for strong cooling performance with a bottom mounting plate, link is here (Amazon link).
  * To use a screw terminal connector bus with the GPIO (recommended), you will also need a 90 degree connector (Amazon link), as well as the screw terminal bus itself (Amazon link)
* Voltage buck regulator 4-38V to 1.25-36V/5A (Amazon link)
* A monitor (preferably a portable one for field work) with the appropriate display adapters
  * Note: the Raspberry Pi 4 uses a microHDMI (unlike older models which use the standard HDMI connector)
  * Note: if you do purchase a portable monitor, make sure that you pick one that supports display over HDMI or DisplayPort (the two modern display standards). Do not pick a monitor that uses “DisplayLink” (requires a Windows-only software driver that sends display over USB 3.0), and do not pick a monitor that only supports display over USB-C (the Raspberry Pi 4 has a USB-C port, but it is for charging only and does not support display output). Ideally this monitor should support display over HDMI and power via USB or some type of direct power input jack (like a barrel connector). We used both this one and this one.
* A keyboard and mouse. Aternatively, we use the Logitech K400+, which is an inexpensive keyboard with a built in trackpad. This works well for field work, as you only need to worry about a single USB dongle.
