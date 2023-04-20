# Camera types:

## Chroma types

### Color:  
### Monochrome: composed of one color 
### [NIR (Near-Infrared)](https://www.e-consystems.com/blog/camera/technology/what-is-nir-imaging-and-how-do-nir-cameras-work/)
  + [+] like good sensitivity, 
  + [+] high contrast during inspection of objects, 
  + [+] cost-effective pricing compared to CCD cameras, 
  + [+] user-friendly features
  + [-] Objects beyond the wavelength of 700 nm to 1000 nm may not be visible
  + [-] may need extra illumination at night due to the lack of visible light

  + Usecase:
    + night vision
    + low light vision applications
    + iris recognition
### Color+NIR
### [Depth:](https://www.gideon.ai/resources/3d-depth-sensing-for-robots-101/)
#### ToF (Time of Flight):
illumination unit sends light pulses from the camera, illuminating the entire scene imaged in synchronicity with the emitted light. camera takes two pictures, the first one while the illumination is on and the second one when it’s off. The ToF camera then compares the intensity information and derives the flight time and the range
    + [+] “scanner-less” LiDAR, providing centimeter- or sub-centimeter-accurate distances in a dense depth map with a corresponding point cloud
    + [-] field of view is limited to the camera lens view, illuminator spreads out rather than collimates in a beam, illumination power will drop off significantly after only a few meters (6 to 9 meters)
#### Stereo: 
Stereo imaging and epipolar geometry, most stereo vision sensors use the semi-global matching algorithm today, which offers real-time performance
    + [+] more robust in conditions where active sensors may fail 
    + [+] do not depend on light emission and have no problem operating in broad daylight
    + [+] far less expensive than active sensors
    + [+] native ability to extract a high-quality color image well-aligned to the depth map, color image can be processed by a neural network or another method for detecting objects and providing semantic information through semantic image segmentation
    + [-] sensitive to specific surfaces and conditions in the scene, as they require texture or information in an image area to find a match, low-textured or reflective areas

### LIDAR: 
  + [+] accurate to a centimeter even at longer distances 
  + [+] work with low latencies
  + [+] not affected by ambient light or temperature
  + [-] point cloud is sparse as the performance of the scanning mechanism limits the spatial resolution 
  + [-] rain and fog and the surface’s reflectivity can suppress the intensity of the returning light 
  + [-] complex devices with rotating parts, usually expensive and susceptible to mechanical damage
  + usecases:
    + autonomous cars, which move at higher speeds.

## Shutter types:

### Global shutter
reading the whole sensor all at once
+ [+] no warping or distortion

### Rolling shutter
data from the sensor is read line by line, from top to bottom

## Frame Rate:

# Possible Cameras:

### [ZED Mini Stereo Camera](https://store.stereolabs.com/products/zed-mini) - 399$
### [Intel® RealSense™ Depth Camera D435](https://store.intelrealsense.com/buy-intel-realsense-depth-camera-d435.html) - 314$
### [LI-AR0234CS-STEREO-GMSL2-30](https://www.leopardimaging.com/product/autonomous-camera/maxim-gmsl2-cameras/li-ar0234cs-stereo-gmsl2/li-ar0234cs-stereo-gmsl2-30/) - 399$
### [STEEReoCAM® - 2MP Stereo Camera for NVIDIA® Jetson Nano™/Jetson AGX Xavier™/Jetson™ TX2](https://www.e-consystems.com/nvidia-cameras/jetson-agx-xavier-cameras/stereo-camera.asp?CS_Camera-Type=stereo) - 299$
### [Tara - USB 3.0 Stereo Camera](https://www.e-consystems.com/3D-USB-stereo-camera.asp?CS_Camera-Type=stereo) - 299$
