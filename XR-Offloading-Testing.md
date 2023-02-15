The goal of this page is to describe an example setup of a real application transmitting the data over FikoRE, mimicking a realistic scenario in which the application is connected to an actual 5G setup. 

In this case, we have decided to use an eXtended Reality (XR) offloading implementation as the reference application. In this setup we have we have an XR 
Head Mounted Display (HMD) which is offloading a particular task to an edge server placed nearby to a 5G gNB to which the HMD is connected. The offloaded task is a latency-critical one, such as split rendering, with high-throughput requirements above 40 Mbps in, at least, the uplink direction. This scenario demands a strong network, in many cases not accessible to application developers. FikoRE can fulfill this gap allowing XR application developers to rapidly test their solutions on realistic 5G setups. 

## XR Offloading Scenario: Real-time Egocentric Human Segmentation

The scenario we are using as an example is the one described in [this paper](https://arxiv.org/abs/2208.12639). In this scenario, the XR HMD is transmitting a video feed from its frontal stereo camera to the edge running the segmentation algorithm. The segmentation algorithm determines which of the pixels corresponds to the XR user's body, creating a segmentation mask which is transmitted back to the device. This mask is used, along with the captured video feed, to render the user's body inside the VR scene. This offloading solution allows the users to see themselves, in real-time, inside the VR scene. The schematic representation of the proposed scenario is the following: 

PICTURE OF OFFLOADING SETUP

In the real scenario, the XR HMD is connected to a 5G network in charge of transmitting the high throughput and low latency XR traffic. To mimic the scenario, the 5G link between the HMD and the edge server is replaced by FikoRE. 