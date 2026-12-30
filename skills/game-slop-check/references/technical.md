# Technical · 019–026

Use copies and controlled test fixtures. Record version, device, starting state and the one variable changed. Keep examples separate from project requirements.

### 019 · Saving when an optional service fails

Simulate an unavailable analytics endpoint in an isolated test environment. Acquire a persistent item, save, close the game, restart offline and use the item. Compare against the normal path. If saving waits on an optional request, trace the order of the local commit and network call. Verify offline recovery before considering the problem resolved.

### 020 · Old progress in a new build

Duplicate a supported older save mid-quest. Record its flags, balance and inventory. Load in the candidate build, complete the quest, save, reload and try the hand-in again. Verify both the final state and the exact reward delta. A completion flag can look right while the player is paid twice.

### 021 · Frame times under peak load

Capture individual frame times during a reproducible heavy scene on the lowest supported hardware. Derive the target in milliseconds as 1000 divided by target FPS. Report spikes, how long they last and when players need to react. Repeat with one suspected cost removed. State the hardware actually tested if the target device is unavailable.

### 022 · Changing devices mid-action

Select an item in a test shop with one device, disconnect or switch, then confirm with another. Track focus, prompt glyphs, inventory and balance. One press should act on the highlighted item exactly once. If it repeats, compare input edges and whether both device handlers accepted the event.

### 023 · A build away from the author’s machine

Compare the same revision in a known environment and a clean, isolated checkout with empty build caches and the declared tools. Load a representative level with custom content. Check asset references, case, import settings and packaged output. A successful compile can still leave missing art. Document any undeclared dependency and repeat the clean path.

### 024 · Replaying a seed

Generate twice with the same seed, revision, settings and input sequence. Compare gameplay state such as placement, loot and spawn order. Then toggle a cosmetic-only effect and compare again. If the first divergence follows a decorative random draw, investigate shared random state. Respect the reproducibility guarantees the game actually makes.

### 025 · Movement across frame rates

Replay a timed input trace at low, target and high render rates, holding simulation settings constant. Compare peak height, landing time and reach in world units against the intended tolerance. Sample simulation ticks so a missing render frame cannot hide the peak. Isolate update rate and input sampling before retuning the level.

### 026 · A projectile crossing a thin obstacle

Choose a step long enough for both endpoints to be clear while the projectile passes through the obstacle. Compare a slow control with the fast case. Check the swept shape, including its radius, and the first contact point along the path. If tunneling occurs, try continuous detection or a shape sweep and retest a nearby clean miss.

![An object crosses a narrow barrier within one step. A sweep catches contact before the center reaches the wall.](../assets/026-sweep.png)

For straight motion along positive X toward a vertical face, contact occurs when the center reaches the face coordinate minus the radius. Use the game’s collision geometry for other shapes.
