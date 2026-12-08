# tODD Assembly and Operating Manual

The temporal Odour Delivery Device (tODD) is a multi-channel olfactometer for delivering programmable odour pulses, trains and plume-derived stimuli. Separate reservoirs feed independently controlled valves; a carrier stream transports the selected odour to the outlet. Paired blank channels can maintain baseline flow until an odour stimulus is selected, and PulseBoy configures valve commands, Trial Banks and synchronisation signals.

Use this manual to assemble a specific hardware revision, map its channels, calibrate odour and blank flows, and verify delivery with a reference pulse before running an experiment.

· [tODD GitHub repository](https://github.com/ackels-lab/tODD) <br>
· Paper: bioRxiv link here soon.

<section class="home-overview">
  <figure>
    <img src="assets/assembled-todd.png" alt="Overview of the assembled tODD, showing the air supply, reservoirs, carrier line, valve manifold and PulseBoy control.">
    <figcaption></figcaption>
  </figure>
  <div>
    <h2>Getting started</h2>
    <p>Build and verify a specific hardware revision before running an experiment.</p>
    <ol>
      <li><strong>Identify the build:</strong> Match the device revision to the <a href="parts/">parts list and downloads</a>.</li>
      <li><strong>Assemble:</strong> Connect the air supply, reservoirs, valve manifold, outlet and controller using <a href="assembly/">Assemble the device</a>.</li>
      <li><strong>Configure PulseBoy:</strong> Map each reservoir to its physical valve and software channel, then run the <a href="pulseboy/">first valve test</a>.</li>
      <li><strong>Calibrate:</strong> Set inlet and carrier conditions, match odour/blank flows, and record a <a href="calibration/">reference pulse</a>.</li>
      <li><strong>Run and maintain:</strong> Choose a <a href="operation/">stimulus protocol</a> and use <a href="troubleshooting/">maintenance and troubleshooting</a> guidance.</li>
    </ol>
  </div>
</section>

## Stimulus capabilities

- **Single pulses and trains:** Set pulse duration, timing, frequency and repetition.
- **PWM and pulse shattering:** Modulate valve commands and check whether the PID resolves individual pulses or a smoothed envelope.
- **Plume replay:** Replay a time-varying command sequence derived from a plume recording.
- **Simultaneous delivery:** Overlap selected odour channels with defined timing.
- **Complementary odour and blank:** Switch between paired streams to reduce outlet-flow changes during delivery.
- **External triggering and TTL:** Synchronise trial starts, valve commands and acquisition.

Each protocol page describes the parameters to set and the output to verify. Use the command and PID trace together to confirm that the odour was delivered as intended.
