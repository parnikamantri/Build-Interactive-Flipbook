# RoSakhi Interactive Learning Hub — Start Here

This package contains a ready-built, responsive companion learning hub based on the 40-page RoSakhi Student Road Safety Handbook (ARAI & Safety Research Foundation, 2026).

## What is included

- `index.html` — complete interactive learning hub with 12 lesson cards, 36 multiple-choice questions, instant answer explanations, a 12-question final challenge, a picture-based “Spot the Unsafe Acts” activity, and supplementary video links.
- `assets/cover-01.jpg` — cover image from the supplied handbook.
- `assets/spot-unsafe-acts-36.jpg` — page 36 activity image from the supplied handbook.
- `FlipHTML5_Free_Minisite_Copy.txt` — copy-ready text and component plan for the FlipHTML5 Free Minisite.

## Important: what this package does and does not do

The interactive hub is built and ready to host as a static website. You can also open `index.html` locally after extracting the ZIP to preview it. It does not automatically publish itself to FlipHTML5. FlipHTML5 Free's Minisite can be used as the front door: add the existing Book component and a clear button/link that opens the hosted hub. The full quizzes run on this companion page because custom interactive quiz code is not inserted into a standard Free Minisite component.

The hub stores lesson completion only in the learner's current browser using local storage. It does not collect names, email addresses or send scores to a teacher. To collect scores, a separate school-approved form/quiz platform would be needed.

## Publish the interactive hub for free with GitHub Pages

1. Extract this ZIP on your computer.
2. Sign in to GitHub and create a new **public** repository, for example `rosakhi-learning-hub`.
3. Upload `index.html` and the entire `assets` folder to the repository's main/root level. Do not upload only the HTML file; the two images are needed.
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**, then select branch `main` and folder `/ (root)`, and save.
6. After GitHub Pages finishes publishing, copy the website URL shown on the Pages settings screen. It will look similar to `https://YOUR-USERNAME.github.io/rosakhi-learning-hub/`.
7. Open the URL on a phone and laptop. Check that the cover and page 36 picture load, the lesson quizzes work, and the final challenge opens.

## Add it to the FlipHTML5 Free Minisite

1. Sign in to FlipHTML5 and open **Projects → Minisites** (or the Minisite area shown in your dashboard).
2. Create a new Minisite. Use the title **RoSakhi — Interactive Road Safety Learning Hub**.
3. Add a title, short introduction and a **Book** component. Select the existing RoSakhi publication from your publications.
4. Add a button or link labelled **Play Interactive Quizzes & Challenges**. Set its Open Link action to the GitHub Pages URL from step 6 above.
5. Add a short note: “Read the handbook first, then open the interactive activities. Progress is saved only on this device.”
6. Preview the Minisite on desktop and mobile. Publish/share it, then download the Minisite QR code if that option appears in your account.
7. Keep the original publication link available as a separate button in case the embedded Book component does not display correctly on a device.

## Suggested Minisite copy

**Title:** RoSakhi — Interactive Road Safety Learning Hub

**Subtitle:** Your companion for safe journeys, every day, every time.

**Introduction:** Meet RoSakhi and learn how small, safe choices can protect you and others. Read the original handbook, explore all 12 lessons, try the picture challenge and test your road-safety knowledge.

**Button 1:** Read the RoSakhi Handbook

**Button 2:** Play Interactive Quizzes & Challenges

**Closing line:** Stop. Look. Think. Choose Safety.

## Testing checklist

- [ ] Book component opens the existing publication.
- [ ] Interactive hub link opens the hosted site.
- [ ] All 12 lesson cards appear.
- [ ] Each lesson's three questions can be answered and checked.
- [ ] The final challenge displays a score.
- [ ] Page 36 picture loads and its checklist feedback works.
- [ ] Site is readable on a phone (portrait) and laptop.
- [ ] Buttons can be reached using keyboard Tab and activated with Enter/Space.
- [ ] Video links are previewed by a teacher before classroom use.
- [ ] QR code is scanned from a second phone, not just the publishing device.

## Copyright and safeguarding

The handbook's page 2 disclaimer says reproduction, modification or distribution requires prior written permission from ARAI and SRF, subject to applicable third-party rights. Obtain the necessary approval before public distribution of this derivative companion. The handbook's contents are used here as source material for a supplementary learning aid; the original handbook remains authoritative. Do not collect children's personal details in an unapproved third-party form. A teacher/adult should preview video resources and supervise classroom use.
