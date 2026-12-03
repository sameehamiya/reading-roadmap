# Reading Roadmap 2027–2029

A personal reading tracker for a three-year programme of philosophy, literature, political thought, psychology, South Asian history and warfare. It runs as a single web page, saves your progress on your device, and syncs between devices when you sign in with Google.

**Live page:** https://sameehamiya.github.io/reading-roadmap/

## What it does

- **33-book plan in 8 phases**, from January 2027 to December 2029, with philosophy first and a flex month built in.
- **Progress tracking** with a bar in the top bar, the sidebar and the intro, plus a count for each phase and a "next up" book.
- **Book covers** loaded from Open Library, with a plain title tile if a cover can't be found.
- **Optional shelf** of extra books that don't count toward your total until you move them into a phase.
- **Your own books:** add a title, and the page looks up the page count (or you enter it) and works out reading time from your pace in pages per day.
- **Move and remove books:** drag a book between phases and the shelf, or use the "Move to…" menu (best on phones). Every book has a "Remove" button with a confirmation.
- **Your own phases:** create, edit, reorder and delete phases. Deleting a phase moves its books to the optional shelf.
- **Schedule shift:** push all unread books back one month (or pull them forward) when a month goes badly. Books you've read keep their dates.
- **Search and filter:** search by title, author or topic, and filter by All, Unread, Completed or Added by me.
- **Reading log:** record books you've read with the date and a one-line note. Each entry also has four optional boxes for the reading lenses: Understand, Examine, Challenge and Reflect.
- **JSON import and backup:** import a list of read books or a backup file, and export your whole roadmap as a JSON backup marked `version: 2`.
- **Reset:** "Reset all choices" restores the original plan after a confirmation.

## How to use it

1. Open the page and tick **Mark as completed** on each book as you finish it.
2. Tap **Sign in to sync** and choose your Google account. After that, your progress, added books, phases and log are saved to your account and appear on every device you sign in on.
3. Use **Add your own book** to add a title to a phase or to the optional shelf.
4. Use **My reading log** to write down what you took from each book.
5. Use **Export backup** from time to time to keep a copy of your data.

Progress is saved on the device automatically, and **Save progress** forces a save right away.

## Setting up your own copy

You need a Google account, a GitHub account and about ten minutes.

### 1. Firebase

1. Create a project in the [Firebase console](https://console.firebase.google.com).
2. Create a **Firestore** database in **Production mode**. Keep the database ID as `(default)`.
3. Open the **Rules** tab and publish these rules, so only you can read or write your own data:

   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /roadmap/{uid} {
         allow read, write: if request.auth != null && request.auth.uid == uid;
       }
     }
   }
   ```

4. Go to **Authentication** → **Sign-in method** and turn on **Google**.
5. Go to **Project settings** → **Your apps**, register a **Web** app, and copy `apiKey`, `authDomain`, `projectId` and `appId`.
6. In `index.html`, paste those four values into the `firebaseConfig` object at the top of the script.
7. Go to **Authentication** → **Settings** → **Authorized domains** and add `yourusername.github.io`.

The values in `firebaseConfig` are not secrets. The Firestore rules above are what protect your data.

### 2. GitHub Pages

1. Create a **public** repository and upload `index.html` to it.
2. Open **Settings** → **Pages**, set Source to **Deploy from a branch**, choose `main` and `/(root)`, and save.
3. After a minute or two, your page is live at `https://yourusername.github.io/your-repository/`.

To update the page later, upload the new `index.html` to the same repository and replace the old file. Reload with Ctrl+Shift+R to see the change.

## Where your data lives

| Place | What is stored |
| --- | --- |
| This browser (local storage) | Your full roadmap state, and a cache of book-cover lookups |
| Firestore, one document per Google account | Your full roadmap state: completed books, added books, phases, reading log and pace |

Your data is not shared with other users, and signing out switches the page back to the roadmap saved in that browser.

## Import format

Use **Upload books from JSON** in the reading log with either a list of books or a backup exported from this page:

```json
[
  { "title": "Meditations", "author": "Marcus Aurelius", "completionDate": "2026-12-02", "note": "Optional" }
]
```

Files over 5 MB or with more than 1,000 entries are rejected. Entries without a title and duplicates are skipped, and only your log and completed ticks are changed.

## Notes and limits

- Covers, banner photos and fonts need an internet connection.
- Dragging with a finger often doesn't work on phones. Use the **Move to…** menu on each book instead.
- Changes made on two devices at once are resolved by the most recent save, so give a device a moment to sync before editing on another.
- Phase descriptions are not rewritten by the schedule shift, so edit them by hand if a date in the text goes out of date.

## Built with

- Plain HTML, CSS and JavaScript in a single file
- [Firebase](https://firebase.google.com) Authentication and Firestore for sign-in and sync
- [Open Library](https://openlibrary.org) for book covers and page counts
- [Unsplash](https://unsplash.com) for phase photographs
- Google Fonts: Newsreader and Instrument Sans
