# Design Brief

## Direction

Siri-Inspired Voice Assistant — Futuristic, premium voice interface with animated gradient microphone button as focal hero element.

## Tone

Polished minimalism with bold accents. Apple-adjacent premium tech aesthetic, not playful or decorative.

## Differentiation

Animated microphone button with multi-directional cyan-blue gradient that pulses when listening; centered, single-focus composition.

## Color Palette

| Token      | OKLCH            | Role                     |
| ---------- | ---------------- | ------------------------ |
| background | 0.145 0.014 260  | Deep charcoal base       |
| foreground | 0.95 0.01 260    | Light text               |
| card       | 0.18 0.014 260   | Elevated surface         |
| primary    | 0.75 0.15 190    | Vivid cyan accent        |
| accent     | 0.75 0.15 190    | Gradient highlight       |
| border     | 0.28 0.02 260    | Subtle dividers          |

## Typography

- Display: Space Grotesk — geometric, tech-forward, headings and UI labels
- Body: General Sans — clean, refined, body text and descriptions
- Scale: hero `text-6xl md:text-7xl font-bold`, h2 `text-3xl font-semibold`, label `text-sm font-medium`, body `text-base`

## Elevation & Depth

Soft elevated shadows via subtle offsets and blur. Card surfaces slightly raised above background with `shadow-md`. Microphone button has elevated shadow and gradient background.

## Structural Zones

| Zone    | Background  | Border   | Notes                          |
| ------- | ----------- | -------- | ------------------------------ |
| Header  | background  | —        | Minimal, centered text only    |
| Content | background  | —        | Centered mic button + transcript area |
| Footer  | background  | —        | Minimal status or theme toggle |

## Spacing & Rhythm

Spacious, centered composition. 64px gap from header to mic button, 40px gap from mic to transcript area. Micro-spacing: 8px, 16px, 24px tokens.

## Component Patterns

- Buttons: rounded `12px`, no borders, gradient background for primary, text-only for secondary
- Mic button: `128px` circle, gradient background, animated pulse-glow effect
- Cards: rounded `12px`, `bg-card`, subtle border

## Motion

- Entrance: fade-in `0.3s` on page load
- Hover: slight brightness increase + scale-up `0.2s` on interactive elements
- Decorative: pulse-glow animation on mic button (2s cycle), concentric ring pulses on listen state

## Constraints

- No playful or bouncy animations
- Centered layout at all times
- Cyan/blue gradient as primary visual element
- Dark mode only (not light mode)

## Signature Detail

Animated gradient microphone button with pulsing glow effect and concentric ring animation during voice input — the centerpiece of the interface.
