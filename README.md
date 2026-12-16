# Coaster Lab: a roller coaster physics simulator

An interactive web simulator where you shape a coaster's hills and drops, watch a car ride it, and see the speed and the g-forces a rider would feel. It checks each design against safety limits and compares the model with real coasters (X2, Tatsu, and Falcon's Flight).

**Live demo:** https://coaster-simulator.vercel.app/ 

<!-- Optional: add a screenshot here, e.g. ![Coaster Lab](screenshots/starter.png) -->

## The question

Can you design a coaster that is thrilling but safe, and how do you know your physics model is right?

## How to use it

- Pick a coaster from the menu, or drag the dots to reshape the track. Double-click empty space to add a point, and double-click a dot to remove it.
- Press **Run** to send the car down the track.
- Sliders control the **start or launch speed**, **rolling friction**, and **air drag**.
- The **PASS/FAIL badge** says whether the car finishes and the g-forces stay within the limits. Unsafe spots are marked in orange on the track.
- For the "Real:" coasters, a line under the charts compares the published top speed with the simulated one.

## The physics

- **Track:** a natural cubic spline through the control points gives the height `y(x)`. The spline keeps the curvature continuous, so the g-force doesn't jump at the dots.
- **Motion along the track:** `dv/dt = -g (sin θ + μ cos θ) - k v|v|`, where θ is the slope angle, μ is rolling friction, and k is the air-drag coefficient. It is stepped forward in 2 ms steps.
- **Felt g-force:** `G = cos θ + v² κ / g`, where κ is the curvature of the track (positive in valleys, negative on hilltops). Below 0 g the rider leaves the seat (airtime).
- **Energy check:** with no friction or drag, speed after a drop of height Δh should be `v = sqrt(v₀² + 2gΔh)`.

## Results

**1. The model passes the energy check.** On the starter track (a 34.5 m drop, 2 m/s start), the formula predicts 26.1 m/s and the simulation gives 26.1 m/s with friction and drag at zero.

**2. Comparison with real coasters.** I tuned the air-drag value on X2 (so it matches by design), then used the same settings on Tatsu without changing anything:

| Coaster | Published top speed | Simulated | Difference |
|---|---|---|---|
| X2 (used to tune k = 0.00097) | 76 mph | 76.0 mph | 0% (tuned) |
| Tatsu (a real test) | 62 mph | 67.5 mph | +8.9% |
| Falcon's Flight | 155 mph | needs about 53 m/s of launch | see below |

- **Tatsu:** the model is about 9% too fast. Possible reasons, which I haven't tested: Tatsu has four inversions and banked turns that cost energy and that a 2D model can't represent, and the published top speed may not be measured at the same point the model measures it.
- **Tatsu's drop number:** the published 111 ft first drop alone can't produce 62 mph (gravity gives at most about 58 mph from that height), so the Tatsu preset uses the full 170 ft of height instead. Published "drop" figures aren't always the total height the train falls.
- **Falcon's Flight** is a launched coaster. With no launch, gravity alone gets the model to only about 120 mph, so it needs about 53 m/s of launch speed to reach the published 155 mph. That number is the amount needed to match, not a published figure. A model with only gravity, friction, and drag can't explain this ride.

**3. Design presets.** Each preset was adjusted so its g-forces stay within the limits (see Limitations for the limits I used):

| Preset | Peak g | Lowest g | Result |
|---|---|---|---|
| Starter | 5.4 | -0.8 | FAIL (valleys too tight, a design challenge) |
| Family Flyer | 1.6 | 0.8 | PASS (no airtime) |
| Classic Camelback | 3.9 | -0.8 | PASS |
| Airtime Hills | 4.6 | -0.4 | PASS |
| Big Drop | 4.6 | -0.4 | PASS (fastest, about 33 m/s) |

The three "Real:" presets show FAIL because the model squeezes each drop into a 200 m wide track, so its pull-out is much tighter than the real one. That's a limit of the model, not a claim about the real rides.

**4. Smoothing matters.** My first version used a spline whose curvature jumped at each control point, which created fake g-force spikes. On the same starter track, switching to a natural cubic spline cut the peak from 7.8 g to 5.4 g.

## What I learned

- The highest g-forces usually happen at the **bottom of big drops**, not at the highest point. That's where the car is fastest and the track bends upward.
- At the bottom of a valley with no friction, `G ≈ 1 + 2Δh / R`, where R is the radius of the curve. A bigger drop means more g's unless the valley is wide enough to make R large. This is why a gentle valley is the key to a comfortable big drop.
- A model needs a test case that wasn't used to tune it. Matching X2 proved nothing, while the Tatsu miss told me something.
- Gravity alone can't explain a launched coaster.

## Limitations

- The track is a 2D height profile, so there are no loops, inversions, or turns, and no sideways forces.
- The rider is treated as a point mass, and the car has no wheel or suspension model.
- The air-drag model is simple, and it was tuned on a single coaster.
- The published speeds come from coaster listings, not my own measurements, and they may be measured at different points than the model uses.
- **The g-force limits (+5 g and -1 g) are simplified numbers I chose, not values from a standard.** ASTM F2291 (Section 7, Acceleration Limits) sets limits that depend on how long a force lasts and which direction it acts, and it measures g the same way this simulator does: total acceleration including gravity, so 1 g is standing still. The exact limits are shown as graphs in the paid standard, so I didn't use them. My fixed limits ignore duration, which means a brief spike and a long squeeze are treated the same.
- The spline can overshoot its control points slightly.

## Sources

Coaster statistics are from the Roller Coaster DataBase (RCDB), accessed December 2026:

| Coaster | RCDB page | Figures used |
|---|---|---|
| X2 (retired September 2026) | https://rcdb.com/750.htm | 175 ft tall, 215 ft drop, 76 mph, 3,610 ft long, 2 inversions |
| Tatsu | https://rcdb.com/3305.htm | 170 ft tall, 111 ft drop, 62 mph, 3,602 ft long, 4 inversions |
| Falcon's Flight | https://rcdb.com/21315.htm | 534.8 ft (163 m) tall hill with a 518.4 ft (158 m) drop, 640 ft (195 m) total elevation change, 155.3 mph, 13,943.6 ft (4,250 m) long, no inversions, LSM launches |

Notes:

- X2's listed drop (215 ft) is larger than its listed height (175 ft), which suggests the track dives below the ride's base level. My X2 preset uses a drop of about 64 m (210 ft).
- Falcon's Flight is often described as "195 m tall," but that is the total elevation change. The tallest point is 163 m, so the preset starts at 195 m to match the total fall.
- Six Flags Magic Mountain announced X2's permanent retirement on September 29, 2026: https://www.sixflags.com/blog/retiring-x2-magic-mountain
- Safety standard: ASTM F2291, *Standard Practice for Design of Amusement Rides and Devices*, Section 7 (Acceleration Limits): https://store.astm.org/f2291-26b.html

## Run it locally

It's a single HTML file with no libraries or build step. Open `index.html` in a browser, or run `python3 -m http.server 8000` in this folder and visit `http://localhost:8000`.

## Built with

HTML, CSS, and JavaScript (canvas).

## Ideas for next steps

- Loops and turns, using a 3D parametric track
- A "challenge mode," such as the most airtime within the g-limits
- Coloring the track by speed or g-force# night-patrol
