All the configurable parameters can be manually selected by the user. The current implementation doesn't allow to reconfigure the emulator dynamically and has to be done before the simulator is run. The configuration file, with *.ini extension, has the following format:
```
# Comments
[VariableSuperclass1]
Variable1: value
```
The comments are preceeded by a #. In "[ ]" we define the superclass to which the following variables are part of. The variables are defined followed by a ":" with NO spaces. The value is written right after, with a space in between the ":" and the value. 

## [Global]

* **seed**: run seed, an integer. It selects which realization of the stochastic models
  the run explores, and two runs with the same seed are identical. Absent, `random_v`
  decides: `true` seeds from the wall clock and `false` behaves as seed `0`. The
  configured variances are honoured either way -reproducibility is not the absence of
  stochasticity- and each generator draws from its own stream, so fading, mobility,
  background traffic and each UE are independent and repeatable.
* **run_id**: name of the run's log directory, written under `logs/`. Absent, the run
  is named after the local time it started, as `%Y_%m_%d_%H_%M_%S`. Naming it is what
  lets a regression suite compare two runs without renaming anything afterwards.

## [Control]

Runtime control plane. Without this section the emulator behaves exactly as it always
has. Full description in [Runtime Control](Runtime-Control).

```
[Control]
enabled: true
transport: unix          # unix | tcp | file | none
address: /tmp/fikore-control.sock
port: 0                  # tcp only
sync_mode: async         # async | barrier
credit_timeout_ms: 30000
on_timeout: continue     # continue | abort
on_peer_loss: abort      # abort | continue
timeline_file: none      # NDJSON script, used by transport: file
journal_file: none       # every applied command, in the same format
max_cmds_per_tick: 256
```

* **enabled**: turns the control plane on. Off by default.
* **transport**: `unix` and `tcp` open a socket with its own thread; `file` replays a
  NDJSON script from disk and needs no network; `none` leaves the plane inert.
* **address / port**: unix socket path, or bind address and port for tcp. The unix
  socket is created with mode 0600, and a tcp address outside loopback is warned about at
  startup because the channel has no authentication.
* **sync_mode**: `async` never waits. `barrier` only advances up to the granted TTI, and
  is refused with a warning when `period > 0`.
* **credit_timeout_ms / on_timeout**: how long the barrier waits for credit, and whether
  to carry on or end the run when it does not arrive.
* **on_peer_loss**: what to do in barrier mode when a controller that had connected goes
  away. `abort`, the default, ends the run: nothing would drive it any more, and the rest
  of the output would be a silence recorded as if it were data. `continue` carries on
  free running for the rest of the run, which is what an interactive session wants.
* **timeline_file**: NDJSON script applied by simulated time.
* **journal_file**: every applied command, written in the same format, so a session can
  be replayed as a script.
* **max_cmds_per_tick**: upper bound on commands applied in a single step.

In `[Monitoring]`, `emit_control` (default `true`) controls the `control` measurement,
which reports what the control plane did in each window.
