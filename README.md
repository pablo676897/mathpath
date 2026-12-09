# MathPath

Duolingo-style app for a first-semester university **Mathematics I** course for computer science (12 chapters): 5 units, 38 lessons, 343 questions, plus 3 timed exam simulations (36 questions). The questions follow the style and difficulty of typical weekly exercise sheets. It has XP, streaks, infinite hearts, a daily goal and mistake review. You can install it as a PWA and it works offline.

**Open the app:** https://pablo676897.github.io/mathpath/

## What's inside

- **Learn**: theory cards with the key formulas, a diagram ("Picture it") and a video link for every topic. Then come questions with numbered, step-by-step worked solutions. Questions marked **📝 Exercise style** are modelled on the exercise sheets. Wrong answers come back until you get them right.
- **Units**: Logic & Sets · Combinatorics & Number Theory · Numbers, Relations & Functions · Vectors & Matrices · Systems, Linear Maps, Determinants & Eigenvalues.
- **Practice**: fix your mistakes, mixed review, and 3 exam simulations. Each one is 90 minutes, with 3 calculation exercises and a theory part, like a written exam. Results and a full review come at the end.
- **✏️ Scratch paper**: tap the pencil at the top of any question to get a paper page (grid, lined or blank) to work things out by hand. On an iPad or tablet in landscape it opens as a side panel next to the question; on smaller screens it fills the page, with the question shown at the top. Apple Pencil and other styluses draw with pressure, and your finger scrolls (tap ✋ to draw with your finger too). You get 4 colours, an eraser, undo, clear and more paper. Your notes stay with each question until you leave the lesson.
- **💬 Ask Claude**: every theory card and every solution has a button that opens Claude with the question already filled in.
- **Dark mode**: tap 🌙 in the top bar, or choose Light / Dark / Auto in Profile → Appearance.

There is **no calculator**, because none is allowed in the exam. Number answers accept `3`, `-0.25`, `0,25` or fractions like `-6/25`. Set answers like `{2,5,8}` can be typed in any order. All answers were checked by code (exact fractions), not typed by hand.

## Install on your phone

- **Android (Chrome):** open the link → menu ⋮ → *Install app*.
- **iPhone (Safari):** open the link → Share → *Add to Home Screen*.

## Use offline without installing

Click **Code → Download ZIP**, unzip, and open `index.html` in your browser. Math formulas need an internet connection the first time.

## Notes

- Progress is saved in the browser on each device (localStorage), so your phone and PC keep separate progress. Use **Profile → Copy progress code** to move it.
- After changing files, bump `CACHE` in `sw.js` (e.g. `mathpath-v2`) so installed apps pick up the update.
