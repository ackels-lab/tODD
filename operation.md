# Run stimuli

Start from an example Trial Bank for the installed PulseBoy version. Load the bank, map its logical channels to the physical device, preview the outputs and test with the detector at the outlet. Record the bank version and any substitutions. Verify flow compensation when changing the channel combination or stimulus pattern.

| Protocol | Parameters to check | Bench verification |
| --- | --- | --- |
| Single pulse or train | Onset, duration, train frequency and duty cycle | Record the valve command and PID response. For trains inspect the peaks and troughs over the full epoch. |
| PWM and pulse shattering | Underlying pulse-train frequency and duty, shattering frequency and duty | Check the executed valve timing and the chemical output. At 100% duty the underlying valve command is a sustained opening before any shattering is applied. |
| Plume replay | Imported file, time base, odour output and complementary blank output | Record repeat replays. Preserve the original plume recording, the binary command and the measured replay signal as separate files or channels. |
| Simultaneous delivery | Participating channels, overlap, carrier flow and blank configuration | Measure the combined outlet flow and PID signal in the intended valve state. |
| External triggering and TTL | Trigger input, edge, bank to execute and auxiliary output mapping | Record the trigger, valve command and PID signal on a common time base. Check delay from trigger to valve and from valve to chemical onset. |

**Release check.** Link each example to the software release. Document how the plume file was converted and imported, including its time base and any quantisation. For triggering include a small example with a measured input edge and the resulting output command.
