# Angle-Pin Launcher Lab

An interactive 3D simulation of a water balloon slingshot in two versions: the original held by hand, and a modified one with a base, an angle pin and a meter stick.

Live site: https://ryan-abou.github.io/angle-pin-launcher-lab/

## What it shows

1. **Projectile physics engine.** Launch speed, flight time, peak height and landing distance, with a live path plot.
2. **Forces and energy tracker.** Force arrows on the balloon and a bar that follows elastic, kinetic and gravitational energy.
3. **Interactive 3D launcher.** Rotate and zoom a labeled model. The 3D-print model button swaps in the STL file, drawn at full size.
4. **Original against modified.** An accuracy test that fires 20 shots from each launcher at the same settings.
5. **Animated modification.** The pin pulls out, the rail tilts, the pin locks. Step through Load, Release, Flight and Impact.
6. **Momentum and variables.** Momentum and impulse, with sliders for mass, pullback, band stiffness and release height.

## Project write-up on the site

The page also holds the goal, the inspiration (a catapult), the roles of kinematics, forces, energy and momentum, the procedure with a data table, and the labeled blueprint.

## 3D print

`angle-pin-launcher-model.stl` is a 1:6 scale model of the modified launcher (about 217 × 150 × 179 mm) with the pin in the 45° hole. It shows the design and does not work. It is built from the same dimensions as the 3D view, by a script that is not part of this repo.

## Physics

- Energy: `½·k·x² = ½·m·v₀² + m·g·x·sinθ`
- Flight: `x = v₀·cosθ·t`, `y = h + v₀·sinθ·t − ½·g·t²`, with g = 10 m/s²
- Momentum: `p = m·v`, impulse `J = F_avg·Δt = Δp`

Every equation, where it is used in the code, and how it is derived: [equations.html](equations.html) (live: https://ryan-abou.github.io/angle-pin-launcher-lab/equations.html).

Band stiffness slider range: 40 to 200 N/m.

## Assumptions

- No air resistance.
- The bands follow Hooke's law.
- The balloon leaves the pouch at the release height, when the bands return to rest length.
- Balloon mass, band stiffness and handheld wobble are estimates until measured on the real launcher.

Everything is in one file, `index.html`. The 3D view uses three.js.
