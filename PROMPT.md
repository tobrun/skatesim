Build a 3D arcade skateboarding game that runs in the browser, inspired by
classic late-90s combo-driven skate games. Use TypeScript, Three.js and Vite.
All names, characters, levels, art and audio must be original.

CORE FEEL (top priority)
Arcade, not simulation. The skater is fast, responsive and forgiving, and
chaining tricks should feel so good that players replay a 2-minute run over
and over. When realism and fun conflict, choose fun.

CONTROLS (keyboard and gamepad)
- Steer, push, brake
- Ollie: hold to crouch, release to jump (longer hold = higher)
- Flip, grab and grind buttons, each combined with a direction for variants
- Manual: up-down or down-up while riding or just before landing
- Revert: a button press on landing from a ramp, to keep the combo alive

MECHANICS
- Momentum physics with pumping on quarter pipes and halfpipes
- Air spins in 180-degree steps
- Grinds snap to rails and ledges within a generous window
- Balance meter for grinds and manuals that gets harder over time
- Bail when landing sideways, mid-flip or mid-grab, with a quick recovery

SCORING
- Combo score = sum of trick points x number of tricks
- Spins add a bonus; repeating a trick earns less each time
- Points bank only on a clean landing; bailing loses the whole combo
- A special meter fills with combos and unlocks signature tricks

LEVEL AND GOALS
One compact, dense level (for example an abandoned shipyard) where almost
every surface connects into a line. 2-minute runs with goals: two score
targets, collect 5 letters spelling a word, find a hidden item, smash 5
objects, and clear a specific gap. Save progress locally.

PRESENTATION
Stylized low-poly look, a chase camera that never loses the skater, a HUD
with timer, score, live combo string and balance meter, and synthesized
sound effects with an original music loop.

BUILD ORDER
1. Movement, camera and ollie on a flat test box
2. Ramps, air and landing detection
3. Grinds, manuals and balance
4. Tricks, combos and scoring
5. Level, goals and menus
6. Polish: particles, screen shake, audio

After each step, run the game, verify it works, and tell me what to try.
Don't move on until movement feels good. Keep tuning values (speed, gravity,
pop height, snap distance) in one config file, with an in-game debug panel.
Keep physics on a fixed timestep, separate from rendering.
