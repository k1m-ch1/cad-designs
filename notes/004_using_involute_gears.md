So without going into details about how the involute geometry makes the gear mesh well, from a user standpoint, there are just a couple of parameters that are kinda important.

- number of teeths
- module: this determines the tooth size

![labeling of the spur gear](https://www.automotioncomponents.co.uk/image/media/landing-pages/basic%20spur%20gear%20terminology_11.03.2021@725w.jpg?v=1714466335&l=am)

Basically, in order to make it fit theoretically, the 2 gear's equivalent circle should be tangent (touching at one point), so that it makes the whole system equivalent to like 2 circles that are meshing without slippage.

there's also the pressure angle, but we can leave it at default 20 deg.

Circular pitch is basically the distance along the arc, from one teeth to another teeth.

We can intuitive see that for 2 gears to mesh, they must have the same circular pitch.

Now, a module looks kinda weird, because how do you even geometrically interpret that? What does it mean to take the circular pitch (which we can clearly see on the gear), and then scale it down by $\pi$?

Actually, it makes sense because it makes it "more likely" to get rational numbers (if we multiply commonly used numbers by $pi$, it's most likely that we'll get some kind of weird irrational number)

The module is basically a scaled down version of the circular pitch, that is, we make $m$ non-dependent on the diameter, that is:

$$
m = \frac{p}{\pi}
$$

Let's look at some common 3d printing gear modules to choose:

| Gear Ratio | Driving Teeth | Driven Teeth | Driving Pitch Diameter | Driven Pitch Diameter | Center Distance |
|:----------:|--------------:|-------------:|-----------------------:|----------------------:|----------------:|
| 1:1        | 20            | 20           | 30 mm                  | 30 mm                 | 30 mm           |
| 2:1        | 20            | 40           | 30 mm                  | 60 mm                 | 45 mm           |
| 3:1        | 20            | 60           | 30 mm                  | 90 mm                 | 60 mm           |
| 4:1        | 20            | 80           | 30 mm                  | 120 mm                | 75 mm           |
| 5:1        | 20            | 100          | 30 mm                  | 150 mm                | 90 mm           |
| 6:1        | 20            | 120          | 30 mm                  | 180 mm                | 105 mm          |
| 8:1        | 20            | 160          | 30 mm                  | 240 mm                | 135 mm          |
| 10:1       | 20            | 200          | 30 mm                  | 300 mm                | 165 mm          |

Default parameters

Module:                 1.5 mm
Number of teeth:        20
Pressure angle:         20°
Addendum coefficient:  1.0
Dedendum coefficient:  1.25
Root fillet coefficient: Default
Profile shift coefficient: 0.0
Helix angle:            0°

# Common gears

## Module 0.8 mm — Small mechanisms

Application: miniature mechanisms, lightweight robotics, small actuators.

| Ratio | Driving / Driven Teeth |
|---:|---:|
| 1:1 | 20 / 20 |
| 2:1 | 20 / 40 |
| 3:1 | 20 / 60 |
| 4:1 | 20 / 80 |
| 5:1 | 20 / 100 |

## Module 1.0 mm — General-purpose small gears

Application: hobby robotics, small motor gearboxes, 3D printer accessories.

| Ratio | Driving / Driven Teeth |
|---:|---:|
| 1:1 | 20 / 20 |
| 2:1 | 20 / 40 |
| 3:1 | 20 / 60 |
| 4:1 | 20 / 80 |
| 5:1 | 20 / 100 |
| 6:1 | 20 / 120 |

## Module 1.5 mm — General-purpose mechanical gears

Application: robotics, moderate-load mechanisms, motor-driven assemblies.

| Ratio | Driving / Driven Teeth |
|---:|---:|
| 1:1 | 20 / 20 |
| 2:1 | 20 / 40 |
| 3:1 | 20 / 60 |
| 4:1 | 20 / 80 |
| 5:1 | 20 / 100 |
| 6:1 | 20 / 120 |
| 8:1 | 20 / 160 |
| 10:1 | 20 / 200 |

## Module 2.0 mm — Larger, stronger gears
Application: larger robotics projects, heavier mechanisms, slower actuators.

| Ratio | Driving / Driven Teeth |
|---:|---:|
| 1:1 | 20 / 20 |
| 2:1 | 20 / 40 |
| 3:1 | 20 / 60 |
| 4:1 | 20 / 80 |
| 5:1 | 20 / 100 |
| 6:1 | 20 / 120 |
| 8:1 | 20 / 160 |

## Module 2.5 mm — Large mechanical gears
Application: low-speed mechanisms, larger printed machinery, heavy-duty prototypes.

| Ratio | Driving / Driven Teeth |
|---:|---:|
| 1:1 | 20 / 20 |
| 2:1 | 20 / 40 |
| 3:1 | 20 / 60 |
| 4:1 | 20 / 80 |
| 5:1 | 20 / 100 |
| 6:1 | 20 / 120 |

## Common defaults

| Parameter | Value |
|---|---:|
| Pressure angle | 20° |
| Addendum coefficient | 1.0 |
| Dedendum coefficient | 1.25 |
| Root fillet coefficient | Default |
| Profile shift coefficient | 0.0 |
| Helix angle | 0° |
| Nozzle diameter | 0.4 mm |

# Chaining gears

So sometimes, for a more compact design, perhaps we can chain gears.

So normally, we can chain gears by 
