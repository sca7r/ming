# Ming

Ming is the sister robot of [Zing](../zing). It balances on two wheels and carries boxes of up to 1.5 kg. Body, wheels, sensors and computer are the same. The difference is at the end of the arms: Zing has tongues, Ming has sockets. That is how the two lock together and become [Mingle](../mingle).

<img src="out/ming_iso.png" alt="Ming with its arms stretched forward" width="420">

## Try it

Keep `zing`, `ming` and `mingle` next to each other in one folder, and set up Python as described in Zing's README. Then, from the `zing` folder:

```bash
python -m mujoco.viewer --mjcf=../ming/sim/ming.xml   # look at the robot
python sim/test_zing.py ../ming/sim/ming.xml          # balance, pushes, a full turn with a box
```

## Changing the design

Both robots come from one file, `zing/cad/zing_design.FCMacro`. Change the body there. `cad/ming_design.FCMacro` in this repo runs that file with the sockets switched on.

## Folders

| Folder | Contents |
|---|---|
| `cad/` | Builds Ming from Zing's design |
| `sim/` | The simulated robot |
| `out/` | Pictures, the FreeCAD file and the check report |
