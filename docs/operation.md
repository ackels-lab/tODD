# Run stimuli

For each protocol, map the logical channels to the physical device, preview the outputs and check delivery with the detector at the outlet. Save the configured trial and record its name, software version and any changes. Verify flow compensation after changing channels or stimulus patterns.

The [PulseBoy repository](https://github.com/ackels-lab/PulseBoy) includes [example Trial Banks](https://github.com/ackels-lab/PulseBoy/tree/master/TrialBanks). Check their channel assignments and settings against the installed software and hardware before use. The procedures below describe what to configure and verify; compare the digital command with a measured outlet signal because a command preview alone does not verify chemical delivery.

## Concentration and channel assignment

Where possible, dedicate odour bottles and valve paths to individual odorants or concentration ranges, especially when switching between conditions with large concentration differences. Pair each odour path with a blank path. Use liquid-phase dilution for broad concentration changes and adjust air-phase dilution through the odour/blank flow balance for finer changes, within the stable operating range of the flow paths. The carrier stream also dilutes the delivered stimulus. Record the liquid dilution as the preparation concentration; use the PID to measure the delivered output.

## Single pulses and trains

**What it does:** Delivers one odour pulse or a repeated sequence.

**Set:** Odour and paired blank channels, onset, pulse duration, pulse count, interval or frequency, and repeats.

**Check:** Confirm one PID response per command. For a train, inspect every pulse and the baseline between pulses. Save the command and PID trace together.

## PWM and pulse shattering

**What it does:** Modulates a pulse train or divides a longer command into shorter valve openings.

**Set:** Underlying pulse duration, frequency and duty cycle; shattering frequency and duty cycle; epoch length; and channel pair.

**Check:** Confirm the executed valve edges, then see whether the PID resolves individual pulses or forms a smoothed envelope. At 100% underlying duty, the command is sustained before shattering is applied.

## Complementary odour and blank

**What it does:** Keeps a blank stream flowing at baseline and switches to the paired odour stream during delivery, reducing changes in total outlet flow.

**Set:** Pair the odour and blank outputs, assign the same sequence to both, and enable **Invert blank off state** if it is available in the installed release. Set and record the flow regulators for the matched pair.

**Check:** Preview both digital outputs to confirm they switch complementarily. Measure outlet flow in baseline and odour states; confirm the pair meets the laboratory's documented flow-match criterion.

## Plume replay

**What it does:** Replays a time-varying odour command derived from a plume recording.

**Set:** Input file and time base, any conversion or quantisation, odour and blank outputs, `target_max` threshold, replay duration and repeats. If shattering is used, set its frequency and duty cycle independently.

**Check:** Preview the imported sequence and executed valve edges. Compare repeated commands, then acquire and inspect the PID response on the same time base. Keep the original recording, replay sequence and measured trace together.

## Simultaneous delivery

**What it does:** Opens multiple odour channels with defined temporal overlap.

**Set:** Participating channels, onsets, durations, overlap, carrier flow and blank configuration.

**Check:** Confirm each command and measure combined outlet flow and PID signal in the intended valve state. Recheck flow compensation when changing channel combinations.

## External triggering and TTL

**What it does:** Starts a trial from an external event and/or emits synchronisation outputs.

**Set:** Trigger input and edge, trial to execute, output mapping, TTL duration and acquisition channels.

**Check:** Record trigger, valve command and PID signal on one time base. Check trigger-to-command and command-to-chemical-onset delays.
