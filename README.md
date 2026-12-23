# Amway Learning Plan

Self-study lessons and assessments for every product in the Amway **All Products Training Guide 2026** (India) and the **Nutrilite Ayurveda** range (Handbook, FAQ and Product Reminder).

**Live site:** https://brainmind2047.github.io/Amway-Learning-Plan/

- 117 lessons across 9 tracks: Nutrition & Wellness, Nutrilite Traditional Herbs, Nutrilite Ayurveda, XS, Artistry, Attitude, Personal Care, Home Care, Home Tech
- Each lesson covers what the product is, who it's for, how to use it, daily cost, conversation starters, answers to common doubts and what to recommend alongside
- 540 multiple-choice questions; pass mark 80%; a 10-question test at the end of each track
- Progress is saved in each learner's own browser
- **Locked:** learners sign in with a login ID and password; each login sees only its assigned tracks, for a set time window. Manage logins at `#admin` (Manage access link in the footer)

Files: `index.html` (the app), `content.json` (lessons, encrypted per track with AES-256-GCM), `users.json` (logins, each encrypted with a key derived from its password). No build step; the access manager updates `users.json` (and `content.json` when lock keys change).

Content is taken from the training guide (prices as on Jan 2026). This is a study aid, not an official Amway publication.
