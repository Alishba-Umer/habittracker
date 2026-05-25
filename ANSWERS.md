

---

## 1. How to Run

No build step required. The entire app is a single `index.html` file.

```bash
# Quickest — just open
open index.html

# Or serve locally (avoids any file:// edge cases)
npx serve .
# → http://localhost:3000
```



---

## 2. Stack & Design Choices

**Stack: Vanilla HTML/CSS/JS — single file.**  
I picked this because the task is fundamentally a data-display problem, not a component-composition problem. There are no async boundaries, no shared state trees, no routing. A framework would add ceremony without adding clarity. A single file is also the most reviewable artifact: you open it, you read it top to bottom, you understand it. I kept state management to two `localStorage` keys (habits array + checks object) and a `render()` function that rebuilds the DOM from scratch on every state change — intentionally simple.

**Visual decision 1 — The grid as the primary surface, not a list.**  
The weekly grid occupies ~80% of the viewport height and is the first thing the eye lands on after the header. I gave the habit names a fixed left column (200px desktop / 130px mobile) and let the seven day columns fill the remaining space equally. The deliberate choice here was to make each day cell *square-ish* — wide enough to be easily tappable (32×32px button inside a min-52px-tall row), narrow enough that 7 fit without horizontal scroll on a 375px phone. This proportion means the user sees the whole week at a glance, which is the core promise of the product. If I'd used a list-per-habit layout (one row per habit, days as a horizontal scroll), the gestalt of "how's my week going?" would require mental assembly rather than a single glance.

**Visual decision 2 — The streak badge tiers.**  
The streak counter next to each habit isn't a raw number styled uniformly. It has four tiers: zero (muted gray dash), 1–3 days (soft green pill), 4–9 days (amber/warm pill), 10+ days (dark background with gold text + fire emoji). This maps to real psychological stages of habit formation: trying → building → momentum → locked in. The color escalates in weight — lighter backgrounds early, heavier contrast when the streak is meaningful — so that a 14-day streak *looks* more significant than a 2-day streak without me having to explain the scale to the user. The fire emoji at 10+ days is the one decoration I let through; it earns its place because that milestone actually means something.

---

## 3. Responsive & Accessibility

**360px phone vs 1440px laptop:**  
On a 360px screen the habit name column shrinks to 130px and the streak column to 56px, keeping the grid scrollable in its wrapper rather than breaking the page layout. The add form stacks vertically (input full-width, button full-width below). Day column widths use `minmax(40px, 1fr)` so they compress gracefully. The delete button is always visible on mobile (on desktop it only appears on hover, since there's no hover on touch).

On a 1440px screen the habit name column grows to 240px, more of the habit title is visible without truncation, and the grid sits inside a 1100px max-width container with comfortable breathing room.

**One accessibility consideration handled:**  
Each checkmark button uses `role="checkbox"` and `aria-checked="true/false"`, with a descriptive `aria-label` like *"Read 30 min on Mon 19 May: not done"*. The weekly column headers have `aria-label` with the full date. The whole grid uses `role="table"` / `role="row"` / `role="cell"` semantics. Tab order follows the natural DOM order (habit name → 7 checkboxes → next habit), and focus states are visible (`outline: 2px solid var(--accent)` on `:focus-visible`).

**One skipped:**  
I didn't implement a live-region announcement when a streak milestone is reached via keyboard — the toast fires visually but a screen reader navigating by keyboard won't get the milestone message read aloud at the right moment. Fixing this properly would mean using `aria-live="assertive"` on a dedicated announcer element and injecting text there separately from the visual toast. I skipped it because it's an enhancement on top of an already-accessible core interaction, and the time was better spent on the grid semantics.

---

## 4. AI Usage

I used ChatGpt to help with two things:

**a) The overall component structure and CSS token system.**  
I asked for a full single-file habit tracker with specific constraints (localStorage, week-starts-Monday, animated checkmarks, four streak tiers, keyboard accessible). The AI generated a complete first draft. What I changed: the initial draft had the delete button always visible at full opacity on all screen sizes. I changed it to `opacity: 0` on desktop (revealed on row hover and focus) because always-visible delete buttons on a grid of 15 habits creates visual noise — 15 little ✕ icons competing with the checkboxes for attention. On mobile I kept them visible since there's no hover state.I also changed the some functionality 
that was not correctly implemented byt Gpt.

**b) The streak calculation logic.**  
I asked specifically about the "today unchecked — do we count from yesterday?" edge case. The AI's first version always started the cursor at today and returned 0 if today wasn't checked. I changed it to: if today is unchecked, start the cursor at yesterday. This is the more user-friendly interpretation — a user who checked off 6 consecutive days and hasn't yet done today's habit shouldn't see their streak reset to 0 just because it's 9am. The streak should show 6 until they either check today (streak becomes 7) or midnight passes (streak resets to 0).

---

## 5. Honest Gap

The weakest part of my submission is **the rename interaction**. Clicking a habit name replaces it with an inline input, which is correct — but the pattern isn't discoverable. There's no edit pencil icon, no "click to rename" tooltip visible until hover, and on mobile (where there's no hover) a user might never find it. 

With another day I'd add a small pencil icon that appears on mobile alongside the delete button, making the edit affordance explicit. I'd also consider a long-press gesture on mobile as a secondary entry point. The interaction works, but it fails the "zero learning curve" bar I'd want for a shipping product.
