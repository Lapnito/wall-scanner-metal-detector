# MetalHunt limitations

Maintained by the developer (lapnito.cz s.r.o.). Verified against the stores on 2026-11-27.

## What can MetalHunt not find?

MetalHunt cannot find gold, silver, copper, aluminium or brass. The phone's magnetometer reacts to ferromagnetic materials only: iron, steel and nickel. The Google Play listing states that no app on any phone can find the other metals.

## Can MetalHunt find wooden studs?

Not the wood itself. The README explains that wood is not magnetic, so a wooden stud shows up only through the steel nails, screws or fasteners in it.

## Does MetalHunt measure how deep something is?

No. MetalHunt measures magnetic field strength, not depth. A strong reading can come from a small object close to the surface or a large one further in.

## Is MetalHunt a safety device?

No. The Google Play listing states that MetalHunt is not a medical or safety device, and says: always confirm with a proper stud finder before you drill.

## Can I use MetalHunt to check whether a wire is live?

No. Copper wire is not ferromagnetic, and the README itself says an EMF reading is approximate and not a substitute for a proper circuit tester. Use a circuit tester for any electrical work.

## When is a MetalHunt reading unreliable?

- Before calibration. Until the app confirms the figure eight, a reading can show a find on an empty table.
- In Wall Map with an uneven sweep. Wall Map is in beta and divides rows by time, not distance.
- With a magnetic phone case or a magnet near the phone. The README says this saturates the sensor and that the app shows a saturation warning.
- With stainless steel. The README lists it as detectable only sometimes, depending on the grade.
- On some Android phones. The README says magnetometer accuracy varies between Android devices.

## How should I read the EMF Inspector?

The EMF Inspector shows a magnetic field reading next to the typical published range for an appliance. It is a comparison, not a health assessment; MetalHunt is not a medical device.

## When is another tool the better choice?

- Before drilling: a proper stud finder, as the store listing says.
- For gold, silver or other non-ferrous metals: the README points to a pulse-induction metal detector.
- For live wires: a circuit tester.

See [features](features.md) for what the app does do.
