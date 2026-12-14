# HANDOFF - Lock Setup page

**Project:** Single-page HTML, Android (Material 3 / Pixel lock screen) style lock setup + unlock.

**Stack:** Plain HTML/CSS/JS, no libraries. Data localStorage me (key `locks`, theme key `theme`).

**Layout:** `index.html` (sab kuch ek file me: home list, setup form, PIN keypad, pattern grid, password field, unlock).

**Rules (user ke):**
- Secret hash nahi hota, plain save (user ne bola)
- SVG icons only, emoji nahi
- Dark + light theme dono; palette cream (#FBF8F1) + blue (#0B57D0)
- Hinglish, seedha jawab

**Flow:** Home -> New lock -> Name + Type dropdown (PIN/Pattern/Password) -> secret set -> confirm -> saved. Home me item tap -> unlock screen.

**Status:** v2 - theme Cream + Blue (developer.android.com jaisa). Device test pending.

**Baaki kaam:** device test result, fix agar kuch toot raha ho.
