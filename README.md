# No. 2 Daily

A static website for daily SAT Reading & Writing practice, styled like a digital SAT exam room.

- Upload a PDF of questions with answers. It is read in your browser and never uploaded anywhere.
- Each day gives you 10 questions: easy first (with a couple of medium ones mixed in), then medium, then hard. If the PDF has no difficulty labels, questions come in PDF order.
- Exam screen: passage and question side by side, timer with Hide, Mark for Review, answer crossing-out, question map, review page.
- After you submit: score, bubble answer sheet, skill breakdown, and every answer with its explanation.
- Progress is saved in the browser (localStorage). No account, no server.

Unofficial practice tool. Not affiliated with or endorsed by the College Board.

## Run locally

Open `index.html` in a browser (internet is needed for the PDF reader and fonts).

## What you can drop in

PDFs, pictures (PNG, JPG, GIF, WebP), screenshots pasted with Ctrl+V, and text files. Question numbers and the letters A-D are not required. Answers can be under each question or in a list at the end. Pictures and PDFs made of pictures are read with OCR (slower, can make small mistakes). Each question is cut out of your file as a picture, exactly as it looks there (underlines, graphs and tables included); you only pick A, B, C or D. You can switch to text mode and edit every question before saving.

## Automatic check and Math
- After a file is read, every question is checked automatically. Only problem questions are shown in red (missing answer, fewer than 4 choices, identical choices, answer text mixed into the question, broken picture, duplicates). Good questions are collapsed. "Save the N good questions" skips the red ones.
- Math: questions with choices or typed answers, a calculator, and a reference sheet. A set with both sections is split into two sets when saved.

## Sign-in with Google or email (Firebase, free)
Sign-in needs a free Firebase project. One-time setup:
1. Go to console.firebase.google.com, press "Add project", and give it any name.
2. Build, Authentication, Get started. Turn on **Google** and **Email/Password** under Sign-in method.
3. Authentication, Settings, Authorized domains: add `safarlims-collab.github.io`.
4. Build, Firestore Database, Create database (production mode). Open the Rules tab and paste:
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```
5. Project settings, "Your apps", add a Web app (`</>`). Copy the `firebaseConfig` values.
6. In `index.html` find `var FIREBASE=null;` and replace it with `var FIREBASE={apiKey:"...",authDomain:"...",projectId:"...",appId:"..."};`.
Question sets and progress sync to the account. Question pictures stay on the device where the PDF was added.
