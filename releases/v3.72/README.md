# Smart Ropewalk 3.72

## What changed

- The machine remembers the last working recipe, including twisting and winding targets, RPM, directions and recipe details.
- After restarting, Timer and turn counters start at zero. Motors remain stopped; no automatic cycle resumes.
- Saved preset slots are not overwritten. If no valid last recipe is available, preset 1 remains the startup fallback.
- Changes made while stopped are saved within approximately one second, and recipe parameters are saved before motion starts. Wait at least one second after editing before switching off.
- Existing PDF manuals are unchanged. Optional Web Display ZIP aligned to version 3.72. No screen layout changes.
- Motor drivers, acceleration, pin mapping, calculation formulas, Wi-Fi and activation are unchanged.
- Rigging database rev74 and ship images rev71 remain available through Update Data.

## Update

Use the application .bin for OTA, not the merged image. The merged image is for complete USB installation and may overwrite internal settings.
Existing manuals are retained without a forced new download. Saved presets are preserved.
After updating, reload the Web Display in your browser.

Safety: closing the browser or losing Wi-Fi does not stop motors. Demo-mode restrictions remain active.
