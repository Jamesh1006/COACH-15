# Overload Coach v3

Mobile-first browser app optimized for iPhone 15 Pro.

Key updates:
- The supplied body-model artwork is retained as the visual base, but rendered through an interactive canvas.
- Tapping muscle regions opens their rank/XP details.
- Muscle colours dynamically change according to each muscle group's rank.
- Every muscle group starts at WOOD I / 0 XP.
- Rank thresholds become progressively harder through Wood, Copper, Bronze, Iron, Silver, Gold, Platinum and Diamond tiers.
- XP is awarded only for completing an exercise (+10), a new personal record (+50), or completing a recommended overload target (+25).
- New Overload tab with weight/reps/RIR/target-range based recommendations.
- Progressive overload recommendations increase reps within the target range before increasing weight, with a gradual 2.5 kg step when appropriate.
- Workout dates use the device's current date and can be selected through an interactive calendar.
- No hard-coded 2024 workout date.
- iPhone 15 Pro viewport/safe-area/dynamic-height optimization.
- Local persistence plus JSON backup export/import.

- The supplied body artwork remains the base image, with muscle-group regions dynamically tinted to the current rank colour.
- A rank-up immediately redraws the diagram so the affected muscle group changes colour automatically.

- v5 fixes the missing body model caused by the undefined colour conversion helper and uses the supplied artwork's actual muscle-colour regions for rank-based recolouring.
