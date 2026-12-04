DARKLAKE WEBSITE
================
A static, Apple-style website for DARKLAKE, based in Cyprus.
No build tools needed. Just HTML and CSS.

FILES
-----
index.html            The whole website
README.txt            This file
images/logo-dark.png  Logo shown first in the intro animation
images/logo-light.png Logo it changes into (also used in the hero)

INTRO ANIMATION
---------------
1. The first logo (dark) appears on a black screen.
2. It changes into the second logo (light) as the screen turns white.
3. Below the second logo, the slogan slowly fades in:
   Betrial is more than "DEATH"
4. The site is revealed. Tap anywhere to skip.

If the two logos appear in the wrong order, swap the file names of
logo-dark.png and logo-light.png. To change the slogan, search
index.html for "Betrial".

PUBLISH ON GITHUB (FREE, WORKS ON ANY PHONE)
--------------------------------------------
1. Sign in at github.com and tap "New repository".
2. Name it darklake (or anything), set it to Public, and create it.
3. Tap "Add file" > "Upload files". Upload index.html, README.txt and
   the images folder (keep the folder structure: images/logo-dark.png
   and images/logo-light.png). Tap "Commit changes".
4. Go to Settings > Pages.
5. Under "Build and deployment", set Source to "Deploy from a branch",
   Branch to "main", Folder to "/ (root)". Tap Save.
6. Wait 1-2 minutes. Your site will be live at:
   https://YOUR-USERNAME.github.io/darklake/
7. Open that link on any phone.

TIP: Naming the repository YOUR-USERNAME.github.io gives you the shorter
link https://YOUR-USERNAME.github.io/

THINGS TO EDIT BEFORE GOING PUBLIC
----------------------------------
- Email: search index.html for hello@darklake.example and replace it with
  your real address. The contact form opens the visitor's email app.
- Location: add your city, address or phone in the "Based in Cyprus" section.
- Services, statistics and FAQ: placeholder text. Change it to match
  what DARKLAKE really offers. Only keep claims (24/7, GDPR, etc.) that are true.
- Privacy Policy and Terms: short placeholders. Have them reviewed
  before you collect real customer data.

NOTES
-----
- The footer year updates automatically.
- Works on iPhone, Android and desktop, in light conditions and dark.
- Animations are skipped for visitors who have reduced motion turned on.
