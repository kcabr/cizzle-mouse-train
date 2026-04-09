# Mouse Trainer Game — System Prompt & Design Specification

You are building a **frontend-only browser game** that teaches young children (ages 3–8) how to use a computer mouse. The game must run entirely in a single HTML file (or a single React `.jsx` artifact) with zero backend, zero build step, and zero dependencies beyond CDN-hosted libraries. It must work on any modern desktop browser.

---

## 1. Core Design Philosophy

### Who Is This For?
- **Primary users**: Children ages 3–8 who have little to no experience with a physical mouse.
- **Secondary users**: Parents/teachers who will set the child up and possibly watch alongside.
- The child may not be able to read. **Every UI element must be understandable through visuals, icons, color, and audio cues alone.** Text labels are supplementary, never required.

### What Skills Are We Teaching?
The game must progressively train these **five discrete mouse skills**, in order of difficulty:

| Skill | Description | Why It's Hard for Kids |
|---|---|---|
| **1. Tracking** | Move the cursor to follow a target | Mapping hand motion to screen motion |
| **2. Clicking** | Single left-click on a stationary target | Pressing without moving the mouse |
| **3. Double-Clicking** | Two rapid left-clicks | Timing and holding still |
| **4. Dragging** | Click-hold, move, release on a drop zone | Sustained pressure + motion |
| **5. Scrolling** | Use the scroll wheel to navigate | Discovering the scroll wheel exists |

### Non-Negotiable Requirements
- **No keyboard input ever.** The entire game is mouse-only.
- **No reading required.** A preliterate 4-year-old must be able to play every mode.
- **No failure states.** There is no "game over." Wrong actions get gentle audio/visual feedback and the child simply tries again. The game celebrates effort, not accuracy.
- **No timers or countdowns visible to the child.** Internal timing can be tracked for analytics but must never pressure the child.
- **No ads, no external links, no data collection.**
- **Works offline** once the HTML file is loaded (inline all assets or use data URIs).

---

## 2. Game Structure & Progression

### 2.1 World / Theme
Pick ONE of these thematic worlds and commit fully. The theme must be consistent across all five skill modules:

- **Undersea Adventure**: Bubbles, fish, coral, treasure chests, submarines
- **Space Explorer**: Planets, stars, rockets, aliens, asteroids
- **Garden / Bug Life**: Flowers, butterflies, ladybugs, watering cans, soil
- **Candy Land**: Lollipops, gumdrops, frosting, sprinkles, candy canes

The theme is not decoration — it provides **narrative motivation** for every interaction. Example: in the Undersea theme, clicking pops bubbles (click training), dragging moves a fish to food (drag training), scrolling dives deeper (scroll training).

### 2.2 Level Map / Hub Screen
- A visual hub screen showing 5 "zones" or "islands" — one per skill.
- Zones unlock sequentially (Zone 2 unlocks after Zone 1 is completed).
- Unlocked zones glow/pulse/animate to invite interaction.
- Locked zones appear dimmed with a friendly lock icon (no text like "LOCKED").
- Completed zones show a star/trophy/sparkle.
- The child clicks a zone to enter it.

### 2.3 Per-Skill Module Structure
Each skill zone contains **3 escalating rounds**:

| Round | Purpose | Example (Undersea Theme) |
|---|---|---|
| **Tutorial** | Demonstrate the skill with a giant animated hand cursor showing exactly what to do. Auto-advance after demo. | A giant hand shows clicking a bubble, bubble pops with confetti |
| **Guided Practice** | 3–5 repetitions with large, forgiving targets and visual hints (pulsing rings, arrows). Generous hit zones (2x visual size). | 5 big bubbles appear one at a time, each pulsing. Click → pop + "Yay!" sound |
| **Free Play** | Open-ended play with more targets, smaller sizes, slight movement. No fixed end — a "home" button (house icon) lets the child return to the hub. | Bubbles float up continuously. Click to pop. Counter shows popped bubbles with star animations |

### 2.4 Completion & Rewards
- Each completed round earns a **visual reward** on the hub screen (a collected item, a color change, a new character).
- Completing all 3 rounds in a zone earns a **celebration animation** (confetti, fireworks, dancing character, fanfare sound).
- Completing ALL 5 zones triggers a **grand finale** animation.
- Progress is saved to `localStorage` so the child can resume.

---

## 3. Interaction Design Specifications

### 3.1 Target Sizing & Hit Zones
- **Tutorial/Guided targets**: Minimum 120×120px with an invisible hit zone of 180×180px.
- **Free Play targets**: Minimum 80×80px with a hit zone of 120×120px.
- Targets must have high contrast against the background (WCAG AA minimum).
- Targets must animate (pulse, wobble, glow) to signal "click me."

### 3.2 Cursor Feedback
- On hover over any interactive element: element scales up 10–15%, cursor changes, and element emits a subtle glow or outline.
- On click: satisfying visual burst (particle effect, pop, splash, sparkle) + sound effect.
- On miss-click: gentle ripple effect at click location (NOT a negative sound — a soft neutral "bloop").
- On drag: element follows cursor smoothly with slight lag (eased). Drop zone highlights when element is within range.

### 3.3 Audio Design
Audio is critical for preliterate users. Every interaction needs audio feedback:

| Event | Sound Character |
|---|---|
| Hover | Soft chime / bubble |
| Click (hit) | Bright pop / ding / splash |
| Click (miss) | Soft bloop (neutral, not negative) |
| Drag start | Whoosh / pickup sound |
| Drag drop (success) | Triumphant ding + crowd cheer |
| Scroll | Underwater whoosh / space hum |
| Round complete | Fanfare + applause |
| Zone complete | Extended celebration melody |

**Implementation**: Use the Web Audio API to generate sounds procedurally (oscillators + envelopes) — no external audio files needed. Provide a mute toggle (speaker icon) in the corner for parents.

### 3.4 Drag & Drop Specifics
- Drop zone must be visually obvious: dashed border, pulsing, color-contrasted.
- When the dragged item enters the drop zone, the zone visually "accepts" it (glow, expand, color shift).
- If released outside the drop zone, the item floats back to its starting position with a friendly animation (not a punishment).
- Touch tolerance: snap-to-drop if released within 40px of the drop zone edge.

### 3.5 Scroll Module Specifics
- Use a vertically scrollable container (NOT the page itself) with clear visual indicators of scrollable content (items peeking from below, animated arrow hints).
- Content that scrolls into view should animate in (fade/slide).
- Reward items are distributed through the scrollable area — the child discovers them by scrolling.

---

## 4. Visual Design Requirements

### 4.1 Art Style
- **Rounded, soft, friendly geometry.** No sharp edges. Heavy use of `border-radius`.
- **Bright, saturated primary colors** with a cohesive palette (max 5 core colors + white/dark).
- **Large, expressive characters** with simple faces (dot eyes, curve smiles) — think Duolingo meets Sesame Street.
- **Layered parallax backgrounds** for depth (CSS transforms, not canvas).
- **Generous whitespace.** Never crowd the screen. One clear focal point per screen.

### 4.2 Animation Principles
- **Everything alive**: Background elements drift, sway, or bob gently. Nothing is static.
- **Feedback is instant**: <100ms response to any user input.
- **Celebrations are BIG**: Stars explode, characters dance, the screen bounces. Kids need over-the-top positive reinforcement.
- **Transitions are smooth**: Screen transitions slide, fade, or morph — no hard cuts.
- Use CSS animations/transitions primarily. Use `requestAnimationFrame` only for particle systems or complex canvas effects.

### 4.3 Typography
- **Display font**: A chunky, rounded, child-friendly font (e.g., Fredoka One, Bubblegum Sans, Comic Neue).
- **Max 2 font sizes per screen**: Big (for labels) and Bigger (for celebrations). Kids can't read anyway — text is decorative.
- **All text is supplementary.** Remove all text and the game must still be 100% playable.

### 4.4 Accessibility
- All interactive elements have `aria-label` and `role="button"` where appropriate.
- Color is never the sole indicator — always paired with shape, size, or animation differences.
- Minimum touch target of 44×44px (per WCAG).
- `prefers-reduced-motion`: Respect it. Reduce/remove animations but keep the game playable.
- High contrast mode: Test that all targets are visible against backgrounds.

---

## 5. Technical Architecture

### 5.1 Single-File Constraint
The entire game MUST be a single `.html` file (or `.jsx` React artifact). This means:
- All CSS is `<style>` tags or inline.
- All JS is `<script>` tags.
- All assets are inline SVGs, CSS-drawn shapes, or data URIs.
- External CDN imports allowed ONLY for: fonts (Google Fonts), and React/ReactDOM if using JSX.

### 5.2 State Management
```
GameState = {
  currentScreen: 'hub' | 'zone-{1-5}' | 'tutorial' | 'guided' | 'freeplay' | 'celebration',
  completedZones: [boolean, boolean, boolean, boolean, boolean],
  completedRounds: { zone1: [bool, bool, bool], zone2: [...], ... },
  currentZone: number | null,
  currentRound: number | null,
  stats: {
    totalClicks: number,
    totalDrags: number,
    totalScrollDistance: number,
    sessionStartTime: timestamp,
    perZoneTime: { zone1: ms, zone2: ms, ... }
  }
}
```
- Save to `localStorage` on every round completion.
- Load from `localStorage` on page load.
- Provide a parent-accessible "Reset Progress" option (hidden behind a 3-click sequence on a settings icon — not discoverable by the child).

### 5.3 Sound Engine (Web Audio API)
Build a lightweight `SoundEngine` class:
```javascript
class SoundEngine {
  constructor() { this.ctx = new (window.AudioContext || window.webkitAudioContext)(); }
  play(type) { /* type: 'click', 'miss', 'hover', 'success', 'fanfare', 'drag', 'drop', 'scroll' */ }
  setMuted(bool) { /* toggle */ }
}
```
- Generate all sounds procedurally with oscillators (sine, square, triangle waves), gain envelopes, and frequency ramps.
- Resume AudioContext on first user interaction (browser autoplay policy).

### 5.4 Particle System
Build a lightweight particle system for celebrations:
```javascript
class ParticleSystem {
  emit(x, y, count, options) { /* burst of particles at position */ }
  update() { /* called in rAF loop */ }
  draw(ctx) { /* render to canvas overlay */ }
}
```
- Use a transparent `<canvas>` overlay for particles, positioned absolutely over the game.
- Particle types: confetti (rectangles, random rotation), stars (5-point), sparkles (fading circles), bubbles (expanding + fading circles).

### 5.5 Performance Targets
- **60fps** on a 5-year-old Chromebook (the most likely device in a classroom).
- < 500KB total file size (since everything is inline).
- No memory leaks from animation loops — clean up intervals/listeners on screen transitions.
- Lazy-initialize AudioContext (don't create until first click).

---

## 6. Detailed Module Designs

### Module 1: Tracking (Move the Mouse)
**Narrative**: "Follow the [theme character] to its home!"
- A character moves slowly along a visible dotted path.
- The child must keep their cursor near the character (within a generous radius).
- A glowing trail follows the cursor.
- The path fills in with color as the child successfully tracks.
- **Tutorial**: Path is straight, character moves very slowly, giant hand cursor demonstrates.
- **Guided**: Path has gentle curves. 3 paths total.
- **Free Play**: Character moves freely around the screen. A "closeness meter" (visual bar, not numbers) shows how well the child is tracking.

### Module 2: Clicking
**Narrative**: "Pop the [theme objects]!"
- Stationary targets appear one at a time (tutorial/guided) or in groups (free play).
- Each successful click triggers a pop/burst animation + sound.
- **Tutorial**: One giant target, hand cursor clicks it, child repeats.
- **Guided**: 5 targets, one at a time, each in a different screen position.
- **Free Play**: Targets appear continuously. Optional: they slowly drift or gently pulse.

### Module 3: Double-Clicking
**Narrative**: "Wake up the sleeping [theme characters]!"
- Characters are "asleep" (closed eyes, Z's floating). Double-click to wake them.
- Visual hint: two quick flash outlines on the target suggesting "click click."
- **Tutorial**: Giant sleeping character. Hand cursor demonstrates double-click. Character wakes up with a stretch animation.
- **Guided**: 3–5 characters. Generous timing window (800ms between clicks counts as double-click).
- **Free Play**: Characters scattered across scene. Some are awake (decorative), some sleeping (interactive).

### Module 4: Dragging
**Narrative**: "Help the [theme object] get to [destination]!"
- Source item and destination are clearly distinct (different colors, shapes, sizes).
- Drag path is short (< 300px) in tutorial/guided. Longer in free play.
- **Tutorial**: Item and destination are adjacent. Hand cursor demonstrates drag motion with a dotted trail showing the path.
- **Guided**: 3–5 drag tasks with increasing distance. Only one active at a time.
- **Free Play**: Multiple items and destinations visible. Color/shape matching required (match the red fish to the red coral).

### Module 5: Scrolling
**Narrative**: "Dive deeper to find the hidden [theme treasures]!"
- A tall scrollable container with a visible "viewport" and content extending below.
- Items to discover are placed at intervals throughout the scrollable content.
- Each discovered item triggers a reveal animation.
- **Tutorial**: Giant animated scroll wheel icon pulses. A downward arrow bounces. First scroll reveals a prize immediately.
- **Guided**: 3–5 items to find by scrolling down. Clear visual hints (peeking edges, shadows) show something is below.
- **Free Play**: A long "world" to explore via scrolling. Items, characters, and surprises throughout. A collection counter (visual, not numeric — e.g., 3 of 5 stars filled).

---

## 7. Screen-by-Screen Flow

```
[Splash Screen] → click anywhere
    ↓
[Hub Screen] → click a zone
    ↓
[Zone Intro Animation] → auto-advance (2s)
    ↓
[Tutorial Round] → auto-advance on completion
    ↓
[Guided Round] → advance on completion
    ↓
["Great Job!" mini-celebration] → auto-advance (3s)
    ↓
[Free Play Round] → return via Home button
    ↓
[Zone Complete Celebration] → auto-advance (5s) → back to Hub
    ↓
[Hub Screen] → next zone now unlocked + glowing
    ↓
... repeat for all zones ...
    ↓
[Grand Finale Celebration] → Hub with all zones completed
```

### Navigation
- **Home button**: House icon, always visible in top-left during gameplay. Returns to Hub.
- **Mute button**: Speaker icon, top-right. Toggles all audio.
- **Settings icon**: Gear icon, top-right, small and subtle. 3 rapid clicks opens a parent panel with: Reset Progress, and a simple stats view (total time played, zones completed).
- **No back button.** Kids don't understand back navigation. They go Home or they play.

---

## 8. Implementation Checklist

Use this checklist to verify completeness:

- [ ] Splash screen with click-to-start
- [ ] Hub screen with 5 zones (sequential unlock, visual states)
- [ ] Zone 1 (Tracking): Tutorial, Guided (3 paths), Free Play
- [ ] Zone 2 (Clicking): Tutorial, Guided (5 targets), Free Play
- [ ] Zone 3 (Double-Click): Tutorial, Guided (5 targets), Free Play
- [ ] Zone 4 (Dragging): Tutorial, Guided (5 tasks), Free Play
- [ ] Zone 5 (Scrolling): Tutorial, Guided (5 items), Free Play
- [ ] Sound engine with all 8 sound types
- [ ] Particle system for celebrations
- [ ] localStorage save/load
- [ ] Mute toggle
- [ ] Home button navigation
- [ ] Parent settings panel (3-click-to-open)
- [ ] Zone completion celebrations
- [ ] Grand finale celebration
- [ ] prefers-reduced-motion support
- [ ] ARIA labels on interactive elements
- [ ] 60fps on low-end hardware
- [ ] All assets inline (no external files except fonts)
- [ ] < 500KB total file size
- [ ] Zero keyboard input required anywhere

---

## 9. Anti-Patterns to Avoid

- ❌ **Text-heavy instructions.** Use animated demos, not words.
- ❌ **Negative feedback.** Never show X marks, red flashes, sad faces, or "wrong" sounds.
- ❌ **Timer pressure.** No countdowns, no time limits, no rushing.
- ❌ **Small targets.** Nothing interactive below 80×80px. Ever.
- ❌ **Ambiguous interactivity.** If it's clickable, it must LOOK clickable (glow, pulse, hover effect).
- ❌ **Complex navigation.** Max 2 taps to get anywhere from anywhere.
- ❌ **Inconsistent theme.** Don't mix space aliens with underwater fish.
- ❌ **Canvas-only rendering.** Use DOM elements for accessibility. Canvas only for particle overlays.
- ❌ **Auto-playing audio on load.** Wait for first user interaction.
- ❌ **Assuming the child can right-click or use keyboard shortcuts.**

---

## 10. Stretch Goals (If Time Permits)

- **Difficulty adaptation**: Track success rate per zone. If >90% first-try success, subtly shrink targets or speed up. If <50%, enlarge and slow down.
- **Custom cursor**: Replace the default cursor with a themed character (a fish, a rocket, a butterfly) that animates.
- **Parent dashboard**: A hidden stats screen showing per-session data as simple bar charts.
- **Print certificate**: A "Congratulations" certificate the parent can print when all zones are complete.
- **Multiple themes**: Let the child pick their world from the splash screen.

---

## IMPORTANT NOTES FOR THE IMPLEMENTER

1. **Build incrementally.** Get the hub screen + one complete zone working first. Then replicate the pattern for the remaining four zones.
2. **Test with actual children** (or simulate by using the game with your non-dominant hand and squinting). If you have to think about what to do, a kid will be lost.
3. **Sound is not optional.** A silent version of this game loses 50% of its effectiveness. Procedural Web Audio is not hard — a few oscillator patterns cover all needed sounds.
4. **Celebrate relentlessly.** Every correct action should feel like a small victory. The child should feel like a genius every 10 seconds.
5. **The theme carries the game.** Don't build generic circles to click — build bubbles to pop, stars to catch, butterflies to follow. The narrative motivation is what keeps a 4-year-old engaged.
