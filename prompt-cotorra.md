# Prompt: cotorra argentina 3D con three.js

Dos versiones del mismo encargo para *Myiopsitta monachus*. Los prompts están en inglés, como el original de Fireship; la interfaz que piden está en español.

Para comparar modelos de forma justa: carpeta vacía, sesión nueva, un solo mensaje y sin correcciones posteriores.

## Versión corta (estilo Fireship)

```text
Create a realistic interactive 3D monk parakeet with three.js. Make no mistakes.
```

## Versión detallada

```text
Create a realistic, interactive 3D monk parakeet (Myiopsitta monachus) with three.js, living in an urban palm tree. The bird is the star: if you have to trade something off, spend the effort on its anatomy, plumage and movement before the scenery.

## Deliverable
- One self-contained file, `index.html`, that works by double-clicking it.
- Load three.js and its addons from a CDN through an import map, pinned to one exact version. No other dependencies.
- Everything is generated in code: geometry, textures, animation and sound. No external models, images or audio files.

## The bird
It must be recognizable as a monk parakeet, not a generic green parrot.
- Proportions: about 29 cm long including the tail, slim body, rounded head, short neck, long graduated tail that tapers to a point.
- Plumage: bright green back, nape, wings and tail; pale grey forehead, cheeks, throat and breast; pale edges on the breast feathers that give a scalloped look; yellowish-green belly; dark blue flight feathers, most visible when the wings open.
- Head: short, deep, strongly hooked horn-to-orange bill with a separate hinged lower mandible, a small cere with nostrils, and dark brown eyes with a glossy cornea, a thin grey eye ring and working eyelids.
- Feet: grey, scaly and zygodactyl (two toes forward, two back), with claws that really wrap around the perch.
- Feathers: model the primaries, secondaries and tail feathers as individual meshes with a shaft and slight curvature. Cover the body with overlapping instanced contour feathers that follow its surface, with small variations in color, size and angle. No bald patches, and no smooth plastic body showing through.

## Rig
- One continuous skeleton: spine, multi-joint neck, head, jaw, eyelids, shoulder, elbow, wrist, legs, toes and tail.
- Wings fold and unfold like real ones: closed, the flight feathers stack flat against the body; open, they fan out from the wrist and forearm. Never just scale or hide the wing.
- Feathers stay attached to the skin in every pose. Feet use inverse kinematics so they do not slide or float.

## Behaviour
Use a state machine with smooth blending between states.
- Perched: breathing, blinking, small quick head turns, weight shifts, preening, fluffing its feathers and sidestepping along the branch. The head follows the cursor within natural neck limits, and sometimes loses interest.
- Flying: crouch, take-off, fast shallow wingbeats, short glides, banking into turns, then braking with spread wings and tail and feet forward to land on a perch. The body reacts to each wingbeat, and the wing shape differs between downstroke and upstroke.
- The flight path avoids the trunk, the fronds and the nest.

## Sound
- Synthesize harsh, chattering monk parakeet calls with the Web Audio API, varied each time, plus soft wing flaps in flight.
- The bill opens in sync with the amplitude of the call.
- Start audio only after a user gesture, and include a mute button.

## Scene
- An urban park in a Mediterranean city: a date palm with a large communal nest of interwoven sticks with several entrance holes, a clear perch near the camera, and simple out-of-focus buildings and trees behind.
- Warm late-afternoon sun with soft shadows, sky light, subtle wind in the fronds, and physically based materials with correct tone mapping and color management.

## Controls and interface
- Drag to orbit, scroll or pinch to zoom, without going through the ground or the bird. Camera modes: free and follow.
- Click the bird: it calls and reacts. Click a perch: it flies there.
- Buttons: fly/land, call, preen, slow motion, mute, reset.
- Anatomy panel: toggles for feathers, skin mesh and skeleton, plus sliders for wing opening, wing flap, neck, jaw and tail fan. Moving a slider pauses the automatic animation of that joint, and a button hands control back.
- Interface in Spanish, compact and collapsible, usable on a phone and with the keyboard. Respect prefers-reduced-motion.

## Performance
- Aim for 60 fps on an ordinary laptop with integrated graphics. Use instancing, cap the pixel ratio, and offer a low/high quality setting.

## Before you finish
Open the page in a real browser if you have one available, and look at screenshots; do not judge it from the code alone. Check:
1. The bird from the front, side, back and above, plus a close-up of the head.
2. Wings folded, half open and fully open, and mid-flight.
3. Take-off and landing in slow motion.
4. Every button and slider, and a phone-sized window.
5. No console errors.

Look for intersecting geometry, detached feathers, floating feet, wrong joint directions and anything that does not look like a monk parakeet. Fix what you find and check again. At the end, tell me what you verified, what you could not verify and any known flaws.
```
