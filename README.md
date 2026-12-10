# 🫙 Overthinking Jar

A cosy late-night corner of the sky where you drop your overthoughts into a glass jar.
Each thought becomes a small glowing pebble. When you're ready, shake your phone
(or tap **Let them go 🌙**) and the pebbles turn into light and drift up to join the stars.

*Put it in the jar. Let it go.*

**Live:** https://thecurioustab.github.io/overthinking-jar/

## Features
- Type a thought and it morphs into a glowing pebble that drops into the jar
- Tap a pebble to peek at its thought
- Shake to release (with an iOS permission button), or use the moon button
- Soft clinks, chimes and a whoosh, all generated with the Web Audio API
- Respects `prefers-reduced-motion`
- Private by design: thoughts stay on your device (localStorage) and nothing is sent anywhere

## Run it
It's a single `index.html` with no build step. Open it in a browser, or serve the folder:

```
python -m http.server 8000
```

Shake needs an https link on phones, so use the hosted GitHub Pages link for that.
