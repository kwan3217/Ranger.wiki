# Camera Hardware

The Block III spacecraft (Rangers 6, 7, 8, and 9) were totally focused on a single science objective -- surface imaging vastly better than available from Earth. All other science objectives were abandoned.

Each spacecraft carried a total of six cameras. Each one was custom built for Ranger, but they were made of standardized parts. They each used one of two kinds of lenses, either a 25mm (wide angle) or 75mm (narrow angle) focal length lens. They all used the same vidicon tube hardware and support electronics.

The cameras were divided into two groups -- the full-scan cameras were on the F channel, and the partial-scan channels were on the P channel. Each channel had its own 60W transmitter on its own frequency and used its own battery pack, but they both used the same high-gain antenna for broadcast.

## Camera Fundamentals
Each camera used a [vidicon tube](https://en.wikipedia.org/wiki/Video_camera_tube#Vidicon). This vacuum tube has a photoconductive target on the inside of its flat face, which is at the focal plane of the camera lens. 

The face of the tube consists of three layers, from front (facing in the direction the camera is looking) to back. First is the glass envelope which maintains the vacuum in the tube. Second is a transparent conductive electrode, called the _signal plate_. Finally there is a photoconductive layer. This last is the most critical part -- it is the part that translates from the world of light and optics to the world of electrons.

The rest of the tube consists of plates and grids used to create a cathode ray (electron beam), focus it, and control the electron speed. The electrons in a vidicon tube travel much more slowly than in a television picture tube -- typical voltages are in the hundreds of volts as opposed to the tens of thousands of volts in a picture tube.

The photoconductive layer has a high resistance (tens of megaohms) when not exposed to light, and a low resistance when light hits it.


The target is about 25mm in diameter, but only a small portion of this is actually read out and transmitted. The target is positively charged and photoconductive -- in locations on the target where light hits, electrons are repelled from the target and gather on the surface of the target as a charge-density image. This image is scanned with a relatively low-voltage electron beam. The current from the beam shows up on the target plate, and this current is dependent on the charge density of the image at the point where the beam is striking. This varying current is used to modulate the carrier of the radio transmitter, and this then is the signal which is sent to the ground, along with enough information to reconstruct the scan pattern of the beam. At the receiver, the signal is reconstructed and run through a cathode-ray tube which is scanning in sync with the beam in the camera. This reconstructs the image.

In operation, the signal was used in several ways:

* It was recorded directly on magnetic tape
* It was projected onto a cathode-ray tube and photographed with a film camera, to produce paper prints
* It was projected onto a cathode-ray tube and photographed with a conventional TV camera to be broadcast live.

Vidicon (and television in general) was a relatively mature technology, even in the 1960s when the Ranger missions were flown. It was commonplace to capture a signal at 480i60, IE 480 scan lines and 60 fields per second. This signal was then broadcast live to potentially millions of receivers hundreds of miles away from the transmitter.

## F Channel
The F channel consisted of two cameras, called A and B.