The current simulator has been designed to run in emulation mode principally. This requires real-time processing which satisfies the chosen time granularity, typically 1 ms: all the processes happening in a single timestep should meet this deadline. Consequently, the emulator has been implemented in C++ specifically designed to efficiently allow concurrent processing.

The MAC Layer processes run first, with UEs processed immediately after. This is done as some results from the MAC Layer step are required by the UE processes. For debugging purposes, the user can choose to run the emulator with reduced threading, however, this is discouraged when the emulator must run in real-time.

As the emulator is designed to handle real traffic, the emulator should be able to precisely run a timestep every millisecond to ensure consistency between the IP packets and emulator's timing. We implemented a simple ticker module in charge of synchronizing the emulator, triggering a signal every configured period:

![Ticker.svg](https://github.com/nokia/5g-network-emulator/blob/main/docs/figures/Ticker.svg)

The main configuration parameters are:

```
[Global]
duration: -1
period: 1
progress_log_period_s: 10
multithreading: true
threads: 16
```

Which define:

* `period`: signal triggering period in ms. If set to `<0`, simulation mode is used and the emulator runs as fast as possible.
* `duration`: duration of the simulation in seconds. Use `-1` for an indefinite real-time run.
* `progress_log_period_s`: period for progress logs in simulated seconds.
* `multithreading`: enable/disable threaded execution.
* `threads`: number of UE worker threads.

For actual IP traffic, use the workflow described in [Run Scripts and NFQUEUE Lab](Run-Scripts-and-NFQUEUE-Lab). It prepares the Linux namespace topology and the NFQUEUE rules required for deterministic real-traffic experiments.

## Runtime control in real time

The control plane described in [Runtime Control](Runtime-Control) works in real time as
well: commands are applied at the start of the step, before the MAC layer, and cost
nothing measurable when the inbox is empty.

What is **not** available in real time is `sync_mode: barrier`. Blocking the simulation
thread until an external controller grants credit means missing the 1 ms deadline, which
is the whole point of this mode. The emulator refuses it at startup: with `period > 0`
the mode degrades to `async` and a warning is written to the log. Use the barrier in
fast mode, where simulated time is what is being gated.
