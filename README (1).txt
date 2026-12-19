FORCE, MOTION AND ENERGY - LOGIN WITH SYNCED DAILY PINS
=======================================================

FILES (all 8 in the SAME folder - the root of your repository):
  index.html            the lessons + login + Teacher Panel
  students-config.js    YOUR CLASS FILE (the only file you normally edit)
  sw.js                 makes it work offline
  manifest.json, icon-192.png, icon-512.png    "Install app" info
  firebase-rules.json   rules you paste into Firebase (step B below)
  README.txt            this guide

HOW IT WORKS
  1. Student chooses STUDENT, types their name, taps their name, taps REQUEST PIN.
  2. In your Teacher Panel the student appears as "Requested" (yellow row).
  3. You tap GIVE PIN. The PIN appears on that student's screen by itself (a few seconds).
  4. The student types the PIN and is in. Their name shows at the top.
  - A PIN you gave stays the SAME all day. Late students open the site, tap Request PIN
    and immediately see the same PIN you already gave. Tapping Give PIN again never changes it.
  - Every day at midnight (Philippine time) all PINs are gone and new ones are made when you
    tap Give PIN. Students must request a new PIN each day.
  - TAKE BACK removes a student's PIN: they are logged out and need a new (different) PIN.
  - Sections stay closed until you open them: Give PIN works per student, or for ONE chosen
    section ("Give PIN to the whole section"). It will not work while "All sections" is selected.
  - The teacher side never opens by itself: you must type the teacher password every time
    you open the site in a new browser/tab.

A) SET YOUR TEACHER PASSWORD (once)
   Open the site > I am a TEACHER > "Create or change teacher password" > type the password
   you want > Copy code > paste it in students-config.js:  TEACHER_PASSWORD_HASH: 'paste-here',

B) TURN ON SYNC (free Firebase database - about 10 minutes, once)
   1. Go to https://console.firebase.google.com and sign in with a Google account.
   2. Add project > give it a name > you can turn Google Analytics off > Create.
   3. In the left menu choose Build > Realtime Database > Create Database.
      Pick a location near you (for example Singapore) > start in LOCKED mode > Enable.
   4. Open the RULES tab. Delete what is there, paste everything from firebase-rules.json,
      then press Publish.
   5. Open the DATA tab. At the top you will see the database address, like
      https://my-class-default-rtdb.asia-southeast1.firebasedatabase.app
      Copy it.
   6. In students-config.js paste it here:  FIREBASE_URL: 'paste-the-address-here',
   7. Upload the changed files, change fme-app-v3 to fme-app-v4 in sw.js, upload sw.js too.
   (Menu names can look a little different on the Firebase website, but the steps are the same.)
   Until you do this the site runs in DEMO MODE: everything works but only on ONE device.

C) ENROLL / REMOVE STUDENTS  (students-config.js > STUDENTS)
   Add a line:     { name: 'Juan Dela Cruz', section: 'Grade 8 - Rizal' },
   Remove a line:  delete the student's line (they can no longer log in).

D) STOP A STUDENT FROM PROCEEDING (failed a lesson / topic)
   blockedLessons: [2, 3]     locks Lesson 2 and Lesson 3
   blockedTopics:  ['1.3']    locks only Lesson 1 > Section 3
   Example:  { name: 'Mario Reyes', section: 'Grade 8 - Bonifacio', blockedLessons: [2, 3] },
   To let the student continue again: delete the lock and upload.

E) ADD QUESTIONS FOR SELECTED STUDENTS ONLY (students-config.js > EXTRA_QUESTIONS)
   Use  students: ['Name']  and/or  sections: ['Grade 8 - Rizal'].
   Nobody else sees those questions. Examples are inside the file.

F) AFTER EVERY CHANGE TO FILES
   Upload the changed file(s), then in sw.js change the number (fme-app-v3 -> v4 -> v5 ...).
   Each device updates the next time it opens the site while online.

PUT IT ONLINE (Render): New > Static Site > your repository. Build Command: (empty). Publish Directory: .

IMPORTANT - PLEASE READ
  - This is a classroom lock, not bank security. The site has no private server: students-config.js
    and the database address are visible to anyone who knows how to look, so a technical student
    could read the class list or give himself a PIN. It keeps normal students out. Never put private
    information in these files.
  - PINs need internet to be given and received. After a student is logged in, the lessons keep
    working offline for that day on that device.
  - Worksheet download password is 1234 (search WS_PASS in index.html to change it).
