# Ming

Ming is the sister robot of [Zing](https://github.com/sca7r/Zing). It balances on two wheels and carries boxes of up to 1.5 kg.

**[See both at work in your browser](https://sca7r.github.io/mingle/)**

<img src="out/ming_iso.png" alt="Ming with its arms stretched forward" width="420">

Like Zing, it is designed in FreeCAD and runs in the MuJoCo simulator. It has not been built yet.

## What is different from Zing

Body, wheels, sensors and computers are the same. Only the ends of the arms differ:

| | Zing | Ming |
|---|---|---|
| End of the arms | a flat metal tongue with a pin through it | a socket the tongue slides into |
| When locking | holds still | squeezes its arms 6 mm, so that the pins hook behind the sockets |
| When joined | leads | follows |
| Weight | 5.69 kg | 5.65 kg |

Locked together, the two are [Mingle](https://github.com/sca7r/mingle): one robot on four wheels that carries up to 7 kg. The lock needs no extra motor. Ming closes it with the same servo that grips a box.

## Try it

Ming uses Zing's programs, so this repo holds only its model. Clone the three repos next to each other and set up Python as described in [Zing's README](https://github.com/sca7r/Zing#try-it). Then, from the `zing` folder:

```bash
python -m mujoco.viewer --mjcf=../ming/sim/ming.xml   # look at the robot
python sim/test_zing.py ../ming/sim/ming.xml          # balance, pushes, a full turn with a box
```

## Change the design

Both robots come from one file, `cad/zing_design.FCMacro` in the Zing repo. Change the body there. `cad/ming_design.FCMacro` in this repo runs that file with sockets instead of tongues.

## Folders

| Folder | Contents |
|---|---|
| `cad/` | Builds Ming from Zing's design |
| `sim/` | The model for the simulator |
| `out/` | Pictures, the FreeCAD file and the check report |
