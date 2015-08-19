# Preface

[aaa](https://rawgit.com/github.com/cytan299/field_derotator/blob/master/frontend/derot/help/introduction/introduction.html)

Most telescopes used for astrophotography are equatorially
mounted. However, the more popular computer controlled telescopes are
alt-az mounted and are usually deemed unsuitable for
astrophotography. The reason is that alt-az mounted telescopes have
one more degree of freedom that is not corrected because it does not
affect visual observations of celestial objects. Unfortunately, by
leaving it uncorrected, alt-az telescopes cannot be used for long
exposure astrophotography. In order to overcome this flaw in alt-az
mounted telescopes, I have designed and built a field derotator that
removes this degree of freedom and thus allows alt-az telescopes to
become astrophotography platforms.

# Goal

I have built a fully functional field derotator that consists of both
a mechanical derotator and an Arduino based controller for the
LX200. All hardware, drawings, schematics, software and documentation
are open source with the respective licenses described below.

I hope that this device will be useful for astrophotographers who find
polar mounts a real pain in the rear to use, and prefer alt-az mounts
instead.

# IMPORTANT!

Field derotation **cannot** work without an off-axis guider. If you
don't plan on investing in an off-axis guider, don't bother building
this device because field derotation will not work without it.
See the document [An Analysis Of Field De-rotation For Alt-Az Mounted Telescopes](https://github.com/cytan299/field_derotator/blob/master/field_derotator_formula/field_derotator_formula.pdf) for
the explanation.

# Documents

Here are the documents that I have written to support the installation and use of the Field DeRotator.

**Note:** The links here gives a taste as to what is in the distribution. Unfortunately, the relative/absolute links in these files prevent full display of the html files. These files can be viewed with unbroken links using the GUI frontend->Help

* **Introduction** The [introduction](http://htmlpreview.github.com/?https://github.com/cytan299/field_derotator/blob/master/frontend/derot/help/introduction/introduction.html) to the Field DeRotator.
* **Install** How to [install](http://htmlpreview.github.com/?https://github.com/cytan299/field_derotator/blob/master/frontend/derot/help/help_install/help_install.html) the derotator to the telescope and camera.
* **GUI interface** The [GUI interface](http://htmlpreview.github.com/?https://github.com/cytan299/field_derotator/blob/master/frontend/derot/help/help_interface/help_interface.html) to control the field derotator remotely with a computer.
* **Controller** The [Controller interface](http://htmlpreview.github.com/?https://github.com/cytan299/field_derotator/blob/master/frontend/derot/help/help_controller/help_controller.html) to allow standalone operation of the derotator.

# Features of the Field DeRotator

I have built the field derotator to work as autonomously as possible. Here are some features that I have built into the system

* Control of the field derotator with a GUI via WIFI or USB serial.
* Control of the field derotator in standalone mode with a controller box.
* Dynamic query of the LX200 for the direction it is pointing --- the user does not need to input star coordinates or the latitude of where the telescope is mounted. Of course, the user must have already 2-star aligned the LX200 for this to work :)
* Derotation corrections are done automatically after the user presses a single button.
* Hardware home position so that the user can always rotate the camera to a known position.
* Software rotation limits that can be set by the user.
* Derotator can be rotated to any arbitrary position to find a good guide star.
* A software home position can be defined w.r.t. the hardware home position.
* All limits and one software home position can be saved in EEPROM on the controller and retrieved at any time.

# The completed Field DeRotator

## The controller and the derotator

![The completed Field DeRotator](https://github.com/cytan299/field_derotator/blob/master/frontend/derot/help/introduction/pics/controller_derotator.png)

## The field derotator mounted on my LX200

![The field derotator mounted on an LX200](https://github.com/cytan299/field_derotator/blob/master/frontend/derot/help/help_install/pics/setup.png)

## The GUI frontend

![The GUI frontend](https://github.com/cytan299/field_derotator/blob/master/frontend/derot/help/help_interface/pics/derotator_interface.png)

# Results from first light on 27 May 2015

These photos taken on the evening of 27 May 2015 with an exposure time of 480 s of the Hercules cluster with the derotator turned *off*. I have placed an arrow to a star that is clearly oblong.


![M13 without derotator](https://github.com/cytan299/field_derotator/blob/master/wiki_pics/Photo8_M13_bad.jpg)

This is the Hercules cluster with the derotator turned *on* with the same integration time. It is clear that the stars the round! And if you look carefully, the central part of the cluster is also clearer. Success!!!!

![M13 with derotator](https://github.com/cytan299/field_derotator/blob/master/wiki_pics/Photo9_M13_good.jpg)

# Acknowledgements

I would like to thank D. Johnson and J. Larson for modifying the gears used in this project. The field derotator could not have been built without their help.

# Copyright
All the software, documentation, hardware that I have written is
copyright 2015 C.Y. Tan.

All software is released under GPLv3

All documentation is released under Creative Commons
Attribution-ShareAlike 3.0 Unported License or GNU Free
Documentation License, Version 1.3

All hardware is released under CERN Hardware Open License v1.2