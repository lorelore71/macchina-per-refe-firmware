# Smart Ropewalk 3.71

## What changed

- The main page now shows Timer instead of the target T/W ratio box.
- Timer measures motor-running time in AUTO, adding twisting and winding time. It stops during manual pauses and the automatic pause between phases, and resumes with START or AUTO.
- RESET clears both Timer and the turn counters. Manual controls and Serving do not add time. The elapsed time is not saved when the machine restarts.
- Timer shows minutes and seconds, or hours, minutes and seconds after one hour. The label is the same in all three languages.
- Updated Italian, English and Spanish PDF manuals with native Timer screenshots, plus the optional Web Display ZIP. The browser mirrors Timer directly from the machine.
- Motor control, acceleration, pin mapping, calculation formulas, saved presets, Wi-Fi settings and activation are unchanged.
- Rigging database rev72 and ship images rev71 are unchanged. No data update is required for Timer.

## Update

Use the application .bin for OTA, not the merged image. The merged image is for complete USB installation and can overwrite internal settings.

The newer PDF manuals are downloaded automatically to /manuale/ on the microSD during firmware OTA. Saved recipes are preserved.

For Web Display, open http:// followed by the machine IP on the same Wi-Fi network, then reload after updating. The optional ZIP includes instructions in English, Italian and Spanish.

Safety: closing the browser or losing Wi-Fi does not stop the motors. Demo-mode restrictions remain active. Timer follows the machine's motion state; it does not detect a mechanically stalled motor.
