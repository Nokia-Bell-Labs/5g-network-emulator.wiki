As we have already mentioned, one of the key processes in our emulator is the resource allocation step. This step relies on the estimated metric for each RB/RBG and UE. There are countless of metric proposed in the state of the art. However, we have only implemented a subset of them, allowing future users to incorporate their own metrics:

- First In First Out (FIFO): this metric does not rely on the Channel State Indicators, it just prioritize the packets in their arrival order.
- Round Robin: Similarly, this metric gives the same priority to all UEs without taking into account their CSIs.
- Blind Equal Throughput: this is another metric which ignores the UEs' channel state. The goal of this metric is to evenly provide the same throughput levels to all the UEs (if possible). It relies only on the previously provided throughput of all the UEs.
- Proportional Fair: similarly to the previous metric, it tries to evenly distribute the throughput among the connected UEs. However, in this case it also tries to maximize the throughput of the UEs with good channel quality.
- Max. Throughput: prioritizes the overall throughput provided by the eNB/gNB by granting transmission resources to UEs with higher channel quality.
- Distributed Delay: the gaol is to fulfill the delay requirements of the individual users.

Besides, we have also provided the emulator with user prioritization capabilities. We achieve this in a very simple manner: regardless the chosen metric, each UE has a prioritization level assigned (if user prioritization is enabled). Later, in each timestep, the estimated metric is multiplied by the prioritization level. This approach is extremely simple but it does the job. The user should, however, carefully choose this prioritization levels to fulfill its own requirements.

## Where the UE priority is applied

The six metric functions return the base expression, **without** the UE priority. The
priority is applied afterwards, in `phy_layer::get_metric`, over the value the metric
produced.

The reason is that `metric_v[]` is only rewritten when the CQI is refreshed. With the
priority folded into that cached value, changing it at runtime would take up to
`cqi_period` to be felt, and the delay would depend on where each UE happens to be in
its CQI cycle. Applying it at the point of reading makes the change effective on the
next TTI for every UE at once.

Two consequences worth knowing:

* The priority is **absolute**: the runtime knob replaces the `.ini` value instead of
  multiplying it. Without a control plane the behaviour is the configured one.
* Under **Round Robin** the priority is ignored, as it always was: `get_metric` derives
  to the round robin rotation before the multiplication happens.
