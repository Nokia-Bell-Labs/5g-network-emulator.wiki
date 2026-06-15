We have shown the implemented functionality and models for the different layers/modules. The overall information flow, happening every logical timestep, can be represented as:

![OverallFlow.svg](https://github.com/nokia/5g-network-emulator/blob/main/docs/figures/OverallFlow.svg)

In real-time mode the timestep is triggered according to `period` in the configuration file, typically 1 ms. In offline mode, when `period` is lower than zero, the same logical flow runs as fast as possible. Monitoring, text logging and dashboard output are side effects of the same loop and do not change the radio model itself.
