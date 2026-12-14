---
name: cyber-titanium-motion
version: 1.0.0
description: Create and edit premium vertical technology tutorials using a mint-green technical blueprint aesthetic, glossy 3D pictograms, bilingual kinetic typography, animated practical diagrams, and persistent chapter progress. Use when producing short-form educational videos, app walkthroughs, AI tutorials, or adapting a supplied video to the Cyber Titanium Army reference style.
metadata:
  author: CYBER TITANIUM ARMY
  telegram: 'https://t.me/+nk7sVaC3mQI2OWI1'
  app: 'https://play.google.com/store/apps/details?id=com.ziptoapkbuild.ctaapp'
  reference: 'ZIP TO APK BUILD premium tutorial v4.mp4'
  language: English
---

# Cyber Titanium Army — Premium Motion Graphics Skill

## 1. Purpose and invocation

Transform a script, tutorial, screen recording, or storyboard into a polished, readable, portrait-first motion-graphics explainer. The signature is a light mint technical interface, green futuristic lettering, one tactile 3D hero pictogram per scene, animated micro-diagrams that explain the action, and a continuously advancing chapter rail. This is a reusable creative and technical instruction set, not a video-rendering engine, model checkpoint, or downloadable font collection.

Use this file as the primary production instruction. For full visual fidelity, read `references/STYLE-ANALYSIS.md`, `references/SCENE-MAP.md`, and `references/MOTION-SPEC.md`; use `references/reference-*.jpg` as visual anchors. Use `templates/production-prompt.md` and `templates/scene-plan.json` to plan new videos. If the environment cannot render video, return a complete timed storyboard, asset list, motion specifications and generation prompts instead of claiming a rendered file exists.

### Mandatory credit (preserve verbatim)

- Creator / skill credit: **CYBER TITANIUM ARMY**
- Telegram channel: https://t.me/+nk7sVaC3mQI2OWI1
- ZIP TO APK BUILD app: https://play.google.com/store/apps/details?id=com.ziptoapkbuild.ctaapp

Keep the creator name in project metadata, the visual header and final credit card. Include the complete links in the exported video description or accompanying credits file; if there is no description channel, include a legible end card with sufficient extra hold time. Do not force long URLs into tiny moving overlays. Do not replace the creator name or strip attribution when adapting this skill. Distinguish creator/skill attribution from claims about third-party products or tools.

## 2. Reference and evidence boundaries

The analyzed source is a 169.13-second portrait video, 1080 × 1920, 30 fps, H.264, with a 48 kHz stereo AAC audio stream. It contains 27 numbered scenes. The entire runtime was examined through approximately two-second visual sampling, closer inspection of representative frames, frame-change detection at 0.1-second intervals, and first-scene motion sampling. Color tokens and animation parameters below are approximate reconstructions, not recovered project files, exact fonts, shaders, or original grading settings. Audio was measured but not audibly reviewed or transcribed. Treat sound-design guidance as proposed, not as a claim about the soundtrack. App UI diagrams are stylized illustrations; verify actual interface and workflow from current user-supplied evidence if factual accuracy is required.

## 3. Non-negotiable visual identity

1. Work on a 9:16 portrait canvas; reference output 1080 × 1920 at 30 fps. Adapt only when asked.
2. Use a pale mint-to-ivory background with subtle square grid, pale corner circles, plus marks, small green particles and a horizontal diamond/dot header separator. The scene must feel like a clean futuristic technical poster rather than a generic stock video.
3. Use a persistent three-part micro-header: creator at left, scene index and chapter keyword centered, and PREMIUM plus a compact barcode at right. Keep the same baseline and alignment across scenes.
4. Display a short green capsule eyebrow and a bold high-contrast headline. Prefer one or two lines; mix Bengali and English when the audience requires it. Keep text live/vector-rendered or independently composited, never trust generated lettering blindly.
5. Place one glossy three-dimensional hero pictogram inside a mint circular medallion with a thick outer ring, dotted perimeter and grounded shadow. Add two or three small rounded label pills that travel around the medallion without obscuring the hero.
6. Place a white-mint rounded PRACTICAL DIAGRAM card beneath the hero. Its thin outline, offset green lower/right edge, simple connected iconography, progress dots and animated state changes form the instructional core.
7. Preserve a slim six-stage bottom navigation rail and continuous thin progress bar, or adapt the labels to the real workflow. Highlight completed/current stages in solid green; future stages use outlined icons. It is an editorial diagram, not an interactive control in the rendered video.
8. Use a single dark olive-green safety/interruption scene when meaningful. Preserve the shield, chart and visual hierarchy; invert text and grid contrast appropriately. Return to the light grade afterward.
9. Close with a large gold bell (or appropriate CTA hero), creator name, concise follow message, and mandatory credits. Do not introduce unrelated colors, logos or gratuitous effects.

## 4. Design tokens and geometry

Use approximate sampled colors from the compressed source as a starting point, then match the reference visually in a color-managed SDR preview. Suggested values: paper `#F4FCF4`, warm mint `#ECFCE4`, mint base `#DCF4CC`, corner/ring `#C4E4B4`, primary olive `#648C4C`, deeper headline `#466E36`, dark safety `#43652F`, phone accent `#00DB55`, deep hero green `#17683C`, silver `#C9D1CE`, gold `#D5A64F`. The last six are design approximations rather than dominant sampled colors. Preserve metallic highlights and dark object edges; do not apply a uniform green filter over every material.

Coordinate defaults for 1080 × 1920 (approximate; top-left origin):

| Zone | Layout |
|---|---|
| Header | x 60–1020; y 65–180 |
| Diamond/dot divider | y 205–215 |
| Eyebrow | centered; y 240–320; height 70–85 |
| Headline | x 75–1005; y 365–720; 110–165 px depending on line length |
| Hero medallion | center near x 540, y 985; diameter 510–570 px |
| Ghost headline | behind hero; y 740–1000; opacity 5–12% |
| Practical diagram | x 85–1000; y 1245–1640; radius 36–45 px |
| Chapter rail | y 1700–1815; six equally spaced icons |
| Progress line | x 85–1000; y 1840–1860 |
| Corner crosses | near 40 px from frame corners |

These are measured/estimated layout anchors, not immutable positions. Prevent overlap and keep meaningful text within platform-specific safe areas. The reference places branding and the rail near edges; for social platforms with UI overlays, produce an alternate safe-area version rather than sacrificing readability. At preview size, verify Bengali conjuncts and small labels remain legible.

### Typography

Use a bold squared techno sans for uppercase English, with wide geometric counters, compact line spacing, rounded-square corners and a subtle shadow. Orbitron or a similar licensed geometric display face is a possible substitute, not a confirmed source font. Pair with a properly shaped Bengali bold sans (for example Noto Sans Bengali or Hind Siliguri, subject to the required license). Use a lighter geometric face for technical micro-labels. Never stretch Bengali glyphs or break conjuncts. Keep eyebrow white on green, light-scene headline dark green, and dark-scene headline near ivory/pale mint. Add a controlled animated white-green specular sweep to headline lettering; the text must remain readable when the sweep passes.

## 5. Hero asset system

Use tactile, premium 3D emoji-like objects, not flat OS emoji or cartoon stickers. Each hero is a single object or compact cluster, rendered with soft studio lighting, highlights, coherent shadows, and restrained perspective. Choose the object that explains the action:

| Hero | Visual direction | Meaning |
|---|---|---|
| ZIP pouch | Rich green rectangular soft case with silver zipper, diagonal three-quarter angle | source file / import |
| Smartphone | Black rounded frame, glossy green screen, angled diagonally, visible depth | search / install / connect / download |
| Rocket | White body, rich green nose/fins, upward-right diagonal, subtle silver detail | roadmap / launch / recap |
| Cube/box | Glossy green rounded-edge package with lid seam and controlled reflections | features / APK type / output library |
| Shield | Polished silver rim, split green and brushed silver face, substantial depth | support / safety / AI repair |
| Cloud | White and mint softly clustered spheres, glossy ceramic/pearl finish | cloud build / build progress |
| Key | Gold metallic key, circular bow and toothed shaft pointing right | token / access / API configuration |
| Bell | Polished gold bell, loop, visible clapper and warm metallic reflections | follow / CTA |

Lighting defaults: broad upper-left key light, gentle opposing fill, narrow specular rim, soft contact shadow. Use clean cutouts or transparent assets; avoid baked text, labels, backgrounds and uncontrolled highlights. Do not add decorative emoji to every sentence. Use small outline icons in diagrams separately from the hero assets.

## 6. Motion grammar

Read `references/MOTION-SPEC.md` for timing. Establish the background and diagram shell first; reveal the eyebrow and headline, bring the hero from the side with eased movement, then animate diagram states. Keep the graphic scene mostly stable while small dots drift, labels orbit, light sweeps travel across the headline, and a line or active node advances. Use a short full-frame pale mint flash/blank between ordinary scenes as seen in the reference; do not insert long gaps. Hold the end card long enough for the viewer to act. Use eased, smooth motion and consistent speed. Avoid gratuitous camera shake, large zooms, strobing, glitch effects, or high-speed unreadable text.

## 7. Practical diagram grammar

Select exactly one primary teaching pattern per scene: sequential flow (nodes, thin arrows, active fill), phone UI mockup with a leader line and tap ring, checklist (one row fills/checks at a time), toggle list, branching choice, circular progress meter, file library strip, or CTA button with radiating arcs. Use thin technical outline icons and labels that correspond to the narration. Animate only the relevant state, not all components at once. Use micro bars/dots at the bottom of the card as a repeating visual texture, not as a claim of measured audio data. Never fabricate a working interface, build result, credentials, or verified product features. Mask all tokens, API keys and personal data; prefer the narrowest permissions actually required by the verified workflow. Avoid displaying real secrets, including in mockups or screenshots.

## 8. Production workflow

1. **Intake:** Identify topic, target audience, language, duration, source assets, narration, platform, desired deliverable and credit requirements. If inputs are missing, use reference defaults for visual decisions and clearly label content assumptions. Do not invent product functionality.
2. **Script and structure:** Draft a concise hook, problem, roadmap, ordered steps, relevant safety note, recap, and CTA. One clear idea per scene. Keep narration in the requested language; the skill itself is English. Keep source text exact where required.
3. **Storyboard:** Create scene IDs, durations, headline, eyebrow, hero, labels, diagram type/state, chapter status, VO and transition. See JSON template. Match motion density to narration rather than copying the 27-scene count blindly.
4. **Assets:** Prepare background, medallion, independently rendered hero cutouts, typography, line icons, diagrams and any genuine screenshots. Lock reusable components. For image/video generation, render assets separately; overlay exact text and interface details in post.
5. **Animation:** Build consistent layer order: background → ghost word → medallion → hero → floating labels → headline/eyebrow → diagram → chrome/progress. Mask overlap where required. Apply scene-specific visual changes, token-safety dark variant and motion timing.
6. **Audio:** If voiceover is supplied, align scenes and meaningful diagram changes to it. Proposed production guidance: use subtle electronic music and soft UI ticks, a restrained whoosh or transition cue where useful, and leave narration dominant. Do not claim this matches the unreviewed source soundtrack. Use licensed audio. Target approximately -16 to -14 LUFS integrated with peaks below -1 dBTP if platform requires; verify by measurement.
7. **Render:** Export H.264 MP4, 1080 × 1920, 30 fps, yuv420p, SDR Rec.709 delivery where supported, AAC 48 kHz stereo, approximately 8–16 Mbps for crisp graphics (recommended delivery target, not source bitrate). Export clean captions/description separately if needed. Do not simulate completed exports if render is unavailable.
8. **Review:** Scrub all scenes at full resolution and playback speed. Inspect text, material colors, composition, timing, continuity, audio sync, safe areas, factual accuracy, masked credentials, and all credits. Fix accidental blank frames beyond intentional transitions, clipped objects, warped lettering, and misleading UI states.

## 9. Deliverable contract

When asked to create a video, return the actual render only if the available tools successfully produced it. Otherwise return a production-ready storyboard, scene manifest, detailed prompts, and explicit capability limitations. When adapting this skill, include the original creator attribution and links in the output metadata or companion description. Deliver a consistent visual result, not an unrelated redesign. Use `templates/production-prompt.md` as a portable prompt for other editors or AI tools; their actual rendering and skill-loading support varies.

## 10. Final quality gate

- Every scene conveys one clear idea; diagram supports it.
- Mint grid, technical chrome, hero medallion, labels, practical diagram, chapter rail, and progress form one consistent system.
- Headline and Bengali shaping are correct, legible, stable, and free of generative spelling artifacts.
- Hero assets are material-consistent, with shadows, metallic reflections and no awkward cutouts.
- Motion is intentional, sequential, smooth and not overly busy; final card holds long enough.
- No invented product results, live credentials or unsupported claims.
- All three mandatory credit strings are preserved exactly.
- Output dimensions, frame rate, color handling and audio levels are verified when rendering is possible.
