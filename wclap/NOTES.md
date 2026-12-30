# Dragonfly Reverb

A WCLAP port of [Dragonfly Reverb](https://github.com/michaelwillis/dragonfly-reverb) by Michael Willis and Rob van den Berg (GPL-3.0-or-later): Hall, Room, Plate and
Early Reflections, each a bundle of its own. It is not an official build.

Build: `git submodule update --init dpf`, in `dpf` the same for `dgl/src/pugl-upstream`, then `scripts/build-port.sh ../dragonfly-reverb dragonfly-hall-reverb` (or
one of the other folders in `plugins/`) in `circuit-forge`.

## What was changed

- `Plugin.cpp` and `Plugin.hpp` of all four: a reset by the host clears the tail. In the original it goes on.
- A drag turns the knobs as far at 200 % scaling as at 100 %. By its source, the original needs twice the distance there, because DPF divides the mouse position by the
  scale factor twice (changed in the kit's copy of DPF).

New are this folder and the workflow. The original's workflow is gone.
