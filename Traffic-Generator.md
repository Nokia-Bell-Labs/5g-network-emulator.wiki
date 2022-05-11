The traffic generator is in charge of periodically creating simulated IP packets for both uplink and downlink transmission directions. It’s up to the emulator’s users to decide and implement their own traffic generators. Within the current version emulator there is only one simple traffic generator model included in which the only parameters to be determined are:  

- Target UL Throughput.
- Target DL Throughput.
- IP packets size.

With this information, the traffic generator creates, in each time step, as many packets (each of the specified size) as necessary according to the selected target throughput. We included random variability around the target throughput following a normal distribution. In each time step of 1 ms, we add this variability around the necessary bits that must be generated to achieve that target throughput.

We built the traffic generator as a base class from which other custom traffic model can override the base methods. In the base class we have implemented a simple traffic generator model in which, in every time step, we generate as many UL or DL bits as required to fulfill the target data rate configured by the user. We add some white noise around the target throughput in each time step. We haven't implemented other traffic generator models, but can be easily implemented as class inheriting and overriding the base class. There is a higher level class which can select the model from all the implemented traffic generator class inheriting from the base class.

There is one traffic generator instance per user and it can be different for each of them. The traffic generation models can be different for each transmission direction, UL/DL. This functionality, however, has not been implemented as a selectable option in the configuration file and is left as a future step.

5 configuration parameters can be defined by the user, for each group of UE types:
```
[UE]
# ...
traffic_type: 0
ul_target: 5.0
dl_target: 10.0
var_perc: 0.10
pkt_size: 12000
```
Which define:

- traffic_type: selected traffic generator models for this type of UEs.
- ul_target/_dl_target: target throughput for UL and DL respectively.
- var_perc: size of the variance of the generated noise.
- pkt_size: virtual IP packet size in bits.
