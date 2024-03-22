# Camera Hardware

The Block III spacecraft (Rangers 6, 7, 8, and 9) were totally focused on a single science objective -- surface imaging vastly better than available from Earth. All other science objectives were abandoned.

Each spacecraft carried a total of six cameras. Each one was custom built for Ranger, but they were made of standardized parts. They each used one of two kinds of lenses, either a 25mm (wide angle) or 75mm (narrow angle) focal length lens. They all used the same vidicon tube hardware and support electronics.

The cameras were divided into two groups -- the full-scan cameras were on the F channel, and the partial-scan channels were on the P channel. Each channel had its own 60W transmitter on its own frequency and used its own battery pack, but they both used the same high-gain antenna for broadcast.

## Camera Fundamentals

### Vidicon theory
Each camera used a [vidicon tube](https://en.wikipedia.org/wiki/Video_camera_tube#Vidicon). This vacuum tube has a photoconductive target on the inside of its flat face, which is at the focal plane of the camera lens. 

The face of the tube consists of three layers, from front (facing in the direction the camera is looking) to back. First is the glass envelope which maintains the vacuum in the tube. Second is a transparent conductive electrode, called the _signal plate_. Finally there is a photoconductive layer. This layer will be called the _target_, since it is the focal point for both the optical image and the electron beam. This last is the most critical part -- it is the part that translates from the world of light and optics to the world of electrons.

The rest of the tube consists of plates and grids used to create a cathode ray (electron beam), focus it, and control the electron speed. The electrons in a vidicon tube travel much more slowly than in a television picture tube -- typical voltages are in the hundreds of volts as opposed to the tens of thousands of volts in a picture tube.

The target has a high resistance (tens of megaohms) when not exposed to light, and a low resistance when light hits it. It also appears to have a large resistance horizontally along the plane of the target, so that electrons do not move in that direction. This enables the target to hold an image, without the electrons smearing the image out.

The back side of the target is exposed directly to the electron beam. Effectively the beam is used as a probe -- a simple conductive path that completes a circuit. In principle we could remove the electron beam and just poke at points on the target with a wire, but that could only be moved at mechanical speeds. By using an electron beam, we can steer the beam much faster.

We are going to use the "leaky capacitor" model for the tube. The target is the dielectric of a capacitor, the signal plate is one plate. The other plate is a little bit more fuzzy to me, but I think it is the electrons deposited on the other side by previous passes of the beam. The back side of the plate is the reference for the system, and is considered 0 volts when there is no image.

In the Ranger camera, the light strikes the target only for a very short time (2-5ms). During this time, the electrons on the back side of the target conduct through it and are drawn away by the signal plate, which is charged positively at tens of volts, maybe +40V. This in turn affects the voltage on the back side of the plate, which varies from 0V depending on how conductive (leaky) the target is, which in turn depends on how much light hit the target. I'm not sure exactly why, but electrons do not travel horizontally along the target, so the plate can be considered a zillion independent leaky capacitors. In the dark, all the capacitors are charged to +40V because the signal plate is maintained at that voltage and the target back side was put at 0V by the previous passes of the electron beam. Once exposed to light, some of the capacitors leak. The electrons at 0V on the back side are attracted to the +40V signal plate, and some of them are sucked through depending on the conductance of the target. This leaves the back side at a net positive charge, since there are fewer electrons there.

Once the shutter closes, no more light hits the target. It stops conducting, all of the capacitors stop leaking, and the electrons and voltages get frozen in place. We now have a _charge density image_ on the back of the target -- the voltage is higher where more light hit, and lower where less light hit. The image will stay there indefinitely, until leakage through the target or by some other path causes the image to decay, or until the back of the target is swept by an electron beam to get back to 0V.

Once the image is in place, if we were to use a voltmeter with one end connected to 0V and the other probe poked on the back side of the plate, we would see a positive voltage which depended on the amount of light that hit the target.

Instead, we sweep an electron beam over it. As noted above, this beam is conductive (in the same way that water allows water flow) so it completes a circuit. Current will flow through the beam depending on the voltage on the back. This current flow will start to re-charge the capacitors since the positively-charged areas represent a deficiency in electrons that the electrons in the beam are happy to fill. We then measure the current by measuring the voltage across a load resistor in this path.

![](https://electronics-club.com/wp-content/uploads/2019/10/Schematic-representation-of-a-Vidicon-target-area.jpg)

### Erasing
The scanning of the image during readout might not be enough to completely recharge the capacitors back to 40V, so the tube might have an erase function. This function might scan more slowly, might use higher-velocity electrons, or might scan multiple times. In any case, the goal is to shove enough electrons onto the back of the target such that it completely levels out the image. 

On Ranger, the erase process used some additional hardware. A bank of erase lamps was arranged around the tube such that their light hit the back of the target. During an erase, the lights were turned on so that the target became fully conductive. We then set the voltage on the signal plate to 0V. Since the target is conductive, the back side will quickly reach 0V as well, and the charge image will be erased. After this, the lamps are turned off. Once the inside of the target is in darkness again and we are ready to expose, the voltage on the signal plate is set back to +40V.

### Ranger cameras
In the Ranger vidicon tubes, the target is about 25mm in diameter, but only a small portion of this is actually read out and transmitted. The readout voltage from the vidicon tube is run through a voltage follower amplifier to act as a buffer, then used to modulate the carrier of the radio transmitter. This then is the signal which is sent to the ground, along with enough information to reconstruct the scan pattern of the beam. The signal is similar in principle to normal NTSC broadcast video, in that the synchronization signals are in-band with the video data, but different in many details. 

At the receiver, the signal is reconstructed and run through a cathode-ray tube which is scanning in sync with the beam in the camera. This reconstructs the image.

In operation, the received signal was used in several ways:

* It was recorded directly on magnetic tape
* It was projected onto a cathode-ray tube and photographed with a film camera, to produce paper prints
* It was projected onto a cathode-ray tube and photographed with a conventional TV camera to be broadcast live.

Note that this is an analog process from end-to-end. Also notice that this generates a continuous stream of analog data which never has to be stored on the spacecraft. This was before the days of digital image capture and packetization. Other parts of the telemetry may have been digital, but the TV signal was not.

### Shutter
The Ranger cameras each had a mechanical shutter. This used a linear servo motor to push the shutter blade across the camera field of view. The blade had a slit cut into it, and this slit slid across the focal plane to expose each part of the image in turn. All Ranger cameras used the same motor and ran at the same linear speed. Exposure time was controlled by controlling the width of the slit in the shutter blade. Note that this is what is now called a "rolling" shutter, as opposed to a "global" shutter. Each point may be exposed for only a few milliseconds, but it takes much longer for the slit to get all the way across the image. I have seen things like that the full stroke takes about 80ms, but a lot of that is acceleration before the slit gets to the image, so that it is moving at a constant speed while it goes across.

### Bandwidth
As will be seen below, the video signal is something like 500kHz (or 500 kilocycles (kc) as used in the original documentation). An NTSC television signal has a bandwidth of 6MHz. The bandwidth had to be much less than a normal television signal because of the distance involved in the communication. 

Terrestrial television uses a tens-of-kilowatt broadcast, and is picked up with a medium-gain directional antenna a few miles to tens of miles away from the transmitter. Ranger uses a 60W transmitter and is transmitted to the receiver over 200,000 miles away. Even though the receiver is orders-of-magnitude better, the total link bandwidth is still narrower than terrestrial television.

## F Channel
The F channel consisted of two cameras, called A and B. The A camera used a 25mm focal length lens and created an image on its vidicon, of which the central 11x11mm area was scanned. The B camera used identical electronics and scanning, but a 75mm focal length lens to create a narrower field of view in the same 11x11mm area. 

Each camera was exposed for 5ms (controlled by the mechanical shutter), read out for the remainder of 2.56s from the "go" signal, then erased and reset for the next exposure in the next 2.56s. The whole channel runs on a 5.12s cadence, where each camera is exposed and read out for 2.56s, then erased and readied for the next exposure in 2.56s while the other camera is being exposed and read out. The signal from the F channel is then an image every 2.56s, alternating between A and B cameras.

The 11x11mm area was scanned with a square raster pattern with 1150 scan lines. This by itself seems amazing, as it implies a scan spacing of less than 10um (more than 100 lines/mm). Scan spacing can be done arbitrarily small, but in order to be meaningful, the spot size and charge image resolution would have to be similar. The image was scanned at 450 lines per second, giving a total readout time of almost exactly 2.555s. At 450 lines per second, each line takes 2.22ms to scan. If the along-line resolution was as good as the line resolution, the signal would have 1150 "pixels" per line, of which each one would take 1.932us, or a "pixel" rate of 517500 Hz. That is a good order-of-magniutde of the signal bandwidth which is needed to carry the signal.

The 25mm focal-length A camera has a 

## P Channel
The point of the P channel is to get one last image as close to the ground as possible. On the F channel, the last image is taken within 2.56s, but the transmission of that image is cut off by impact. The last *complete* image is taken between 2.56s and 5.12s before impact. The spacecraft is moving at near lunar escape velocity, but not completely vertically. In any case, the altitude is decreasing by about 2km/s, meaning that the last complete F image is taken between 5 and 10km altitude. This was not considered close enough.

In order to read out the cameras faster without increasing the video bandwidth, it was decided to just scan a smaller part of the target. Thus we have the P channel, for partial scanning. Four P channel cameras are provided, with a cadence of 200ms. With this, the last complete image is expected to be taken between 400m and 800m. These images will therefore have between 6-12x improvement in spatial resolution.

The P channel consisted of four cameras, called P1, P2, P3, and P4. P1 and P2 used 25mm lenses exactly like A, and P3 and P4 used 75mm lenses exactly like B. The difference is that instead of scanning an 11x11mm portion of the face of the vidicon, these cameras only scan a 3x3mm section. The raster spacing is the same, but only 300 lines are scanned, and only a 3mm portion instead of 11mm line is scanned each time. The field of view is narrower given the same focal length lens, but the angular resolution is the same.

If the raster has the same spacing, speed, and bandwidth, but 300 lines instead of 1150, then one image can be scanned in (1150/300)^2, or about 14.69x faster than an F image. This would give a readout time of 173.9ms, which fits well within the 200ms allocated. As it happens, the P cameras are scanned at 1500 lines/sec, which gives a readout time of exactly 200ms. Each line is scanned in 667us, with an equivalent "pixel" rate of 2.222us or 450000 Hz bandwidth. The P cameras are therefore actually scanned a little bit *slower* than the F cameras.

Each of the 4 cameras was triggered in turn, 200ms apart. During the 200ms readout time of one camera, the next camera was exposed and prepared for readout so that no gap occurred between images. The cameras were fired in the sequence 1-3-2-4, which alternates narrow-angle and wide-angle exposures. After a cycle of cameras completes, the system does another task for another 40ms before restarting the cycle, resulting in a cycle cadence of 840ms.