# Testing · 027–032

Separate setup failures from player difficulties. Keep an unchanged control for comparisons whenever practical.

### 027 · Confirm the playtest setup

On the actual test device, check every required control from hardware signal through mapping to visible game response. Repeat in the relevant menu or gameplay state. If the signal arrives but the action never fires, isolate focus, bindings or state restrictions before drawing conclusions about difficulty.

### 028 · Distinctions without hue

At actual gameplay size, cover labels and compare similar pickups in grayscale. Check the silhouette and internal mark, then repeat in a busy scene. If two items collapse to the same symbol, test different contours or glyphs. Verify identification with players before claiming recognition or broad accessibility.

![A grayscale comparison reveals when two pickups rely on color. Different shapes and internal symbols preserve the distinction.](../assets/028-icons.png)

Use the smallest displayed size as the deciding view. Enlarged icons can make a tiny mark look sufficient.

### 029 · The first minute without coaching

Observe a fresh player without directions. Log their route, pauses, repeated interactions and first sign of understanding the goal. Ask what they expected after the attempt. If a decorative cue keeps drawing them away, vary that cue alone and compare a new attempt with a fresh player.

### 030 · Doing things out of order

Compare the intended path with a legal alternate sequence, such as obtaining an objective before accepting its quest. Check inventory, counters, completion and payout after both orders. If the game forbids the alternate path, verify the restriction is readable and the player can still progress.

### 031 · Interrupting a transaction

Start with a known balance in a disposable save. Compare an uninterrupted transition with suspension after payment but before arrival. On resume check location, unlocks and final balance together. Look for a clean rollback or a single completed transaction according to the design. Repeat near the boundary if a second charge appears.

### 032 · A regression test that can catch the bug

Find the shortest reproduction and use equivalent starting copies on a known broken build and the proposed fix. Require the earlier build to show the specific original symptom and the candidate to meet the expected result. If the baseline cannot be reproduced or inspected, report only the current observation and the missing historical evidence.
