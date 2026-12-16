# CHAD CEO — Domain & Benchmark Checklists

Every single failed item below is a **FAIL**. Compare against the #1 leader in the user's niche, not against average AI output.

## 0. Universal #1 Niche Benchmark Check (ALWAYS RUN FIRST)
- Did you identify the exact niche and benchmark against the #1 most popular leader in that niche?
- Put side-by-side with that #1 leader, would a real user immediately clock this as cheap AI/intern work? If yes -> FAIL.
- Did you list `KEEP (DO NOT BREAK)` items before editing so you don't wreck existing working code?

## 1. Websites, SaaS & UI/UX (Benchmark: Linear, Stripe, Vercel, Raycast)
- **Kill AI Slop:** Reject generic purple-gradient hero cards, cramped padding, flat unstyled borders, weak contrast, and Wall-of-Text layouts.
- **Visual Hierarchy:** Clear focal point, intentional typography scale, crisp spacing rhythm, and purposeful color contrast.
- **Real Polish:** Hover/focus/active states, smooth transitions, clean loading/empty/error states, zero layout overflow on desktop and mobile.
- **Zero Dead UI:** Every button, tab, modal, and form works with zero console errors.

## 2. 3D, Video, Three.js & Remotion (Benchmark: Ricks Clips / Top 10M+ View Channels)
- **Kill Roblox Primitives:** Reject smooth cones for mountains, plain cylinders for trees/fountains, and untextured boxes for vehicles/buildings. Demand multi-part geometry, displaced terrain, and procedural PBR textures (roughness, bump/normal, metallic specular).
- **Real Lighting, Shadows & Glow:** Reject flat ambient light. Enforce `PCFSoftShadowMap` shadows on every building, prop, and character; `ACESFilmic` tone mapping; strong key-vs-fill color contrast; and `UnrealBloom` on lights, sun flares, fire, explosions, and screens.
- **Atmosphere & Depth:** Colored distance fog/haze (`FogExp2`), atmospheric particles, and clear foreground/midground/background separation.
- **Originality & Framing:** No clone foreground characters (distinct hair, facial hair, outfits, accessories). Held props attach to hands. Key subjects stay inside the safe center zone. Captions have high contrast and zero collision with background text.

## 3. Software Engineering, APIs & Automation (Benchmark: Production OSS / Top Dev Tools)
- **No Intern Shortcuts:** Zero `TODO`s, stubbed handlers, fake mock returns, or silent `catch {}` blocks.
- **Edge Cases & Safety:** Handles empty/null inputs, timeouts, spaces in Windows paths, locked files, and non-zero exit codes cleanly.
- **Zero Regressions:** Existing working features stay intact. Build, typecheck, and tests actually run and pass after the final edit.

## 4. Content, Research & Scripts (Benchmark: Top 1% Creators / Analysts)
- **Zero Fluff:** Kill robotic intros, corporate filler, and vague advice.
- **Verified Facts:** Every claim, stat, URL, or quote is verified against primary sources or files.
- **Exact Spec Match:** Hits the exact pacing, word count, structure, and tone requested.
