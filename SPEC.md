# CRC-4 Demo Web App — Implementation Spec

Status: **specified, NOT yet implemented.** This document is the complete, self-contained
spec — a new session can implement the app from this document alone. It is the result of a
structured design interview; everything below is settled unless explicitly marked as
"derived" (implementer's discretion, easy to change).

## 1. Goal

A simple web application that demonstrates CRC checksums. The user enters a 10-bit message,
the app computes a 4-bit CRC and **visualizes the full computation process** (XOR long
division, step by step). A receiver mode demonstrates error detection on the receiving side.

## 2. Hard constraints

- Exactly one file: `index.html` at the repo root, fully self-contained (inline CSS + JS).
  No build step, no dependencies, no frameworks, no network requests.
- No persistence (no localStorage, no cookies). No OpenSpec or other process ceremony —
  build directly.
- Vanilla HTML/CSS/JS. Light theme. Bits in monospace, **MSB leftmost**.
- UI language selectable: German / English / French (default: English).

## 3. CRC mathematics (settled, verified — golden data in §9)

- Generator polynomial: **G(x) = x⁴ + x + 1**, binary `10011` (5 bits including the top
  bit), degree 4. (CRC-4/ITU polynomial.)
- Bit order: **MSB-first textbook long division** over GF(2) — XOR instead of subtraction.
- **Sender:** dividend = 10 message bits + 4 appended zeros (14 bits). Divide by `10011`:
  exactly **10 steps** (divisor aligned at positions 0..9, 0-based from the left). At each
  step, if the leading bit of the current 5-bit window is `1`, XOR the window with `10011`;
  if `0`, no XOR (shift only). The last 4 bits are the remainder = **CRC**. Codeword =
  message + CRC (14 bits).
- **Receiver:** divide the received 14-bit word by `10011` the same way (10 steps).
  Remainder `0000` is expected for an intact codeword.
- **Catalogue note:** the reveng catalogue entry for CRC-4/ITU (a.k.a. CRC-4/G-704) uses
  *reflected* input/output (`refin=true`, `refout=true`, check value `0x7`). This demo
  deliberately uses the MSB-first textbook form approved in the design session. **Do not
  "fix" the bit order** — the app is self-consistent; catalogue check values will not match.

## 4. UI structure

**Header:** page title · mode switch (Sender / Receiver) · language selector as segmented
buttons `DE | EN | FR` (active one highlighted).

**Sender mode:**
- 10 bit-toggle buttons (click flips 0/1), plus `Random` and `Reset` buttons.
- Green **`Compute CRC`** button.

**Receiver mode:**
- 14 bit-toggle buttons (bit state independent from sender mode).
- **`Copy message + CRC from sender`** button.
- Green **`Check`** button.
- Flip control: number stepper (range **0–14**) + **`Flip N random bits`** button. Flipped
  bits get a **red marker** (cleared on the next flip, reset, or manual edit).

**Visualization (both modes):** multi-row "paper" long division —
- Top row: the 14-bit dividend (sender: message + `0000`; receiver: the received word).
- One row per step (10 rows), each showing the divisor `10011` aligned at its position and
  the XOR result. Rows appear progressively: at step n, rows 1..n are visible.
- Final row: the 4-bit remainder, highlighted in an accent color.
- One **narration line per step** in the active language, e.g. "Step 3: leading bit is 1 →
  XOR with 10011" / "Step 4: leading bit is 0 → shift only, no XOR".
- Step counter `Step n / 10` (n = 0..10).
- Controls: `prev` / `play-pause` / `next`. Autoplay advances one step per ~1 s.
  `prev` disabled at step 0; `next` and `play` disabled at step 10.

**Collapsible legend panel** (trilingual): G(x) = x⁴ + x + 1 (`10011`); "division uses XOR
instead of subtraction"; sender formula: CRC = remainder of M·x⁴ / G; receiver formula:
remainder of (received word) / G must be `0000`.

**Color coding** (exact palette is the implementer's choice): divisor window highlighted,
XOR results visually distinct, remainder in an accent color, flipped bits red,
Compute/Check buttons green. Light theme overall.

## 5. Interaction rules (settled)

1. **Compute/Check** computes all 10 steps instantly in the background, then lands on
   **step 0, paused** (dividend shown, divisor aligned leftmost, no XOR yet). The user
   walks forward with next/play.
2. **Any manual edit clears all output** in the current mode: toggling a bit, Random,
   Reset, or Copy-from-sender wipes the visualization and result.
3. **Result reveal:** the CRC + codeword (sender) and the verdict (receiver) appear
   **only when the walkthrough reaches the final step (step 10)** — never earlier.
4. **Flip N random bits** instantly re-runs the check and **jumps straight to the final
   step**: full division history visible, red markers on the flipped bits, verdict shown.
   Afterwards prev/next walk back through the steps normally.
5. **Copy from sender** always uses a **freshly computed** CRC from the sender's current
   10 bits (never a stale result), then clears receiver output per rule 2.
6. **Mode switch preserves state**: each mode keeps its own bits and its own output;
   switching modes clears nothing.
7. **Reset** sets the mode's bits to all `0` and clears output. **Random** (sender only)
   sets random bits and clears output.
8. **Language switch** re-renders all strings immediately, preserving all state.

## 6. Receiver verdicts (wording is deliberate)

- Remainder `0000` → **"no error detected"** (never "no error" — the receiver cannot know
  that no error occurred).
- Remainder ≠ `0000` → **"error detected"**.
- If bits were flipped (via the flip button) but the remainder is still `0000`,
  additionally show a **hint** that this error pattern is a multiple of G and therefore
  evades this CRC. Verified example: flipping codeword bits at indices **9, 12, 13**
  (0-based from the left/MSB) — error polynomial x⁴+x+1 = G itself — always yields
  remainder `0000`. See §9 for full statistics.

## 7. i18n

- All user-visible strings (labels, buttons, narrations, verdicts, hints, legend) live in
  a **single translations object** with `de`, `en`, `fr` dictionaries of identical shape.
  The language selector swaps the active dictionary and re-renders.
- Default language: English.
- The implementer authors the DE and FR translations; the user (native German speaker)
  reviews them.

## 8. Derived rules (fixed during the spec session; easy to change)

- Receiver mode also has a `Reset` button (symmetric with sender); no `Random` button in
  receiver mode.
- Exact color palette, page title, precise autoplay interval (~1 s), and the exact
  narration wording are the implementer's choice within the rules above.
- At step 10, play is disabled; to rewatch, press Compute/Check again or step backwards.

## 9. Verification — definition of done

The CRC engine must be verified against an independent reference implementation before
reporting completion:

1. Cross-check the division/CRC logic against a second, independently written
   implementation (e.g. integer-arithmetic long division) for **all 1024** possible
   10-bit messages — results must be identical. (Done during spec writing: 0 mismatches.)
2. For all 1024 messages, dividing the resulting 14-bit codeword must yield remainder
   `0000`. (Done: 0 failures.)
3. Every division of a 14-bit word by `10011` takes exactly **10 steps**. (Done.)
4. Golden test vectors (verified by two independent implementations):

   | Message    | CRC    | Codeword (message+CRC) |
   |------------|--------|------------------------|
   | 0000000000 | 0000   | 00000000000000         |
   | 1011001110 | 0101   | 10110011100101         |
   | 1101001011 | 1011   | 11010010111011         |
   | 1111111111 | 0110   | 11111111110110         |

5. Worked example (verified), message `1011001110`, dividend `10110011100000`.
   Window = the 5 bits under the divisor at that step, 0-based position from the left:

   | Step | Pos | Lead bit | Window before | Action        | Window after |
   |------|-----|----------|---------------|---------------|--------------|
   | 1    | 0   | 1        | 10110         | XOR 10011     | 00101        |
   | 2    | 1   | 0        | 01010         | none (shift)  | 01010        |
   | 3    | 2   | 1        | 10101         | XOR 10011     | 00110        |
   | 4    | 3   | 0        | 01101         | none (shift)  | 01101        |
   | 5    | 4   | 1        | 11011         | XOR 10011     | 01000        |
   | 6    | 5   | 1        | 10000         | XOR 10011     | 00011        |
   | 7    | 6   | 0        | 00110         | none (shift)  | 00110        |
   | 8    | 7   | 0        | 01100         | none (shift)  | 01100        |
   | 9    | 8   | 1        | 11000         | XOR 10011     | 01011        |
   | 10   | 9   | 1        | 10110         | XOR 10011     | 00101        |

   Remainder (last 4 bits) = `0101` → CRC = `0101`.

6. Error-detection statistics (brute-forced over all error patterns on 14 bits;
   codeword-independent by GF(2) linearity — use these to sanity-check the flip feature):

   | Flipped bits | Patterns | Undetected (remainder 0000) |
   |--------------|----------|------------------------------|
   | 1            | 14       | 0 (all detected)             |
   | 2            | 91       | 0 (all detected)             |
   | 3            | 364      | 28                           |
   | 4            | 1001     | 77                           |

   Undetected patterns are exactly the error polynomials that are multiples of G.
