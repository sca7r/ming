# Ming

Ming is the sister robot of [Zing](https://github.com/sca7r/Zing). It balances on two wheels and carries boxes of up to 1.5 kg.

**[See both at work in your browser](https://sca7r.github.io/mingle/)**

<p align="center">
  <img src="out/ming.webp" alt="Ming on its two wheels, holding a box between its arms" width="49%">
  <img src="out/ming_back.webp" alt="Ming from behind" width="49%">
</p>

Like Zing, it is designed in FreeCAD and runs in the MuJoCo simulator. It has not been built yet.

## What is different from Zing

Body, wheels, sensors and computers are the same. Only the ends of the arms differ:

| | Zing | Ming |
|---|---|---|
| End of the arms | a flat metal tongue with a pin through it | a socket the tongue slides into |
| When locking | holds still | closes its arms by 5 mm, so that the sockets hook behind the pins |
| When joined | leads | follows |
| Weight | 5.69 kg | 5.65 kg |

Locked together, the two are [Mingle](https://github.com/sca7r/mingle): one robot on four wheels that carries up to 7 kg. The lock needs no extra motor. Ming closes it with the same servo that grips a box.

## Who is steering?

Nobody, and certainly not Zing. Ming has its own sensors, its own computer and its own route:

- **Which box?** The two tell each other by radio how long they would need. The faster one goes, brother or not.
- **Which way?** Ming works out where it is and plans its own route around people. Nobody warns it about them.
- **Who goes first?** When the two meet in an aisle, the one with a box does. The other one makes room.
- **And when locked?** Then Zing plans the route for both and Ming follows. No complaints so far.

## How the socket works

The socket has to do two opposite things: let the tongue in easily, and then hold it without play.

- **Getting in.** The mouth is 12.6 mm wide and the tongue 6 mm thick. The edges of the mouth are slanted, so the tongue may arrive up to 3 mm off and still slides in.
- **Holding.** Ming closes its arms by 5 mm on each side. That pushes the socket sideways over a 4 mm steel pin in the tongue, and the pin then sits 3.7 mm behind the socket's edge. Pulling the robots apart presses the pin against that edge.
- **Not slipping sideways.** The left and the right arm close towards each other. Whatever would free one side presses the other one tighter.
- **Letting go.** Ming opens its arms by the same 5 mm, and the robots drive apart. Zing's arms don't have to move.

The [lock's description](https://github.com/sca7r/mingle/blob/main/docs/lock.md) has the sizes and the checks. The socket is meant to be printed in PETG and still needs a load test.

## Software

Ming runs the same programs as Zing: balance, map, route and gripping are described in [Zing's README](https://github.com/sca7r/Zing#system-architecture). When the two lock, the program is the same as well. Each robot only knows which kind it is, tongue or socket, and that decides who squeezes and who leads.

One set of programs for both means that a fix for one is a fix for the other. The tests run on both models, because their weights differ by 45 g.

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
