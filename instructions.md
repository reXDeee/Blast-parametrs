Build a single-page interactive web app: "EDST Blast Wave Parameter Calculator"

PURPOSE
A teaching/portfolio tool that estimates reflected overpressure and wave 
planarity status for an Explosive-Driven Shock Tube (EDST) setup, based on 
user-adjustable input sliders.

TECH STACK
React (functional components, hooks), Tailwind for styling, Recharts for 
any plots. Single file, no backend — all calculations run client-side in JS.

INPUTS (sliders, each with live numeric readout + reasonable min/max/step)
1. Explosive mass (C4 equivalent), grams — range 5 to 500 g
2. Stand-off distance, meters — range 0.1 to 3 m
3. Tube diameter, meters — range 0.1 to 1 m
4. Tube length, meters — range 0.5 to 5 m

CALCULATIONS
1. Scaled distance (Hopkinson-Cranz): Z = R / W^(1/3)
   where R = stand-off distance (m), W = TNT-equivalent mass (kg).
   [PLACEHOLDER: apply my C4-to-TNT equivalence factor here — I'll supply it]

2. Reflected pressure estimate:
   [PLACEHOLDER: insert my Kingery-Bulmash / Henrych / Louar-Ousji 
   correlation here — I'll paste the exact equation or lookup table 
   from my thesis]. Structure the code so this is a single, clearly 
   commented function `calculateReflectedPressure(Z)` that's easy for 
   me to swap out.

3. Wave planarity check:
   Compare tube diameter to a "planar distance" derived from stand-off 
   and tube geometry. Flag status as:
   - "Non-planar" if distance-to-diameter ratio < 50% threshold
   - "Transitional" if between 50–75%
   - "Planar" if ≥ 75% of tube diameter
   [PLACEHOLDER: I'll give the exact ratio/threshold logic from my 
   parametric study]

OUTPUTS (update live as sliders move)
- Reflected pressure (kPa or MPa, with unit toggle)
- Scaled distance Z (m/kg^1/3)
- Wave planarity status, shown as a colored badge (red/yellow/green)
- A simple schematic (SVG) of the tube showing charge position, 
  stand-off distance, and a shaded region indicating planar vs 
  non-planar wave zone, updating proportionally with slider values
- A line chart: reflected pressure vs. scaled distance, with the 
  current operating point marked

UX DETAILS
- Clean, lab-report aesthetic (not too playful) — think engineering 
  dashboard, muted colors, monospace font for numeric readouts
- Include a small "Assumptions & correlations used" collapsible panel 
  citing the equations/sources
- Responsive layout: sliders + schematic side by side on desktop, 
  stacked on mobile

STRETCH GOALS (only if time allows)
- Export current configuration + results as CSV
- Overlay a second "reference" configuration for comparison
- Toggle between different empirical correlations (e.g., Kingery-Bulmash 
  vs. Henrych) to compare estimates

Please build this iteratively: first get sliders + basic calculation 
wired up and working, then add the schematic, then the chart, then polish.
