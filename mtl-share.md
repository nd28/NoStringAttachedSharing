# Sharing: mtl (pronounced "metal"), a local-first mood mix app

**Download:** [get the latest mtl for Android](https://github.com/nd28/mtl-releases/releases/latest)
*(Open the link and download the `.apk` file under Assets. The code lives in a private repo for now.)*

## What it is

**mtl** is a place on your phone for the things you save: links, notes, articles, voice
sketches, photos and videos. You group them into "mixes" and play a mix like a playlist,
one save at a time. Everything is stored on your phone. There is no account and no server.

## Getting started (Android, first 5 minutes)

1. Install the app and open it. Three short cards explain what mtl is. You can skip them.
2. You land on **Home** with a few example saves and mixes, each marked "Example", so
   there is something to look at. When you're ready, tap **Clear examples**.
3. Tap the round **plus** button and pick what to save: **Link**, **Note**, **Article**,
   **Voice**, or **Photo or video**. Give it a title and a mood or two (focus, calm,
   energy, night, or your own).
4. Go to **Mixes**, tap the three-dots menu and choose **New mix**. Name it after the
   moment ("Peaceful morning") and add what you just saved. Or choose **Suggest for a mood**
   and let mtl pick.
5. Open the mix and press play to go through everything in it.
6. Later, open any save and leave a comment or a reaction. It will be there when you come back.

## Why I'm sharing it

- It's a personal space: privacy, calm, peace and reflection. For neurodivergent folks
  especially, it's meant to be the app in your phone that's always ready to be your
  go-to place.
- All the familiar social-style elements (notes, comments, reactions, highlights), but
  it's just you. No audience, no performance.
- The apps we use most every day are isolated, and switching between them to find what
  you needed isn't fun. mtl is designed the way your mind actually looks for things.
- You associate things with a feeling or mood, and that's where mixes come in. A saved
  item can belong to multiple mixes, so opening a mood mix surfaces whatever you need:
  a note, an audio clip, a video, a photo, a link, anything.

## A day with mtl

- **Morning** → a notification with a fresh mix made from your own saves ("Today's mix").
- **During the day** → save a link from YouTube, record a voice sketch, write a quick note.
- **Evening** → build a mix from the day's saves and replay it.

## What you can do

- **Home**: today's suggested mix, the mix you were last playing, your new saves, and the
  daily word puzzle.
- **Save** (the plus button): link, note, article, voice, photo or video.
- **Mixes**: make your own, get one suggested for a mood, and play them. Each morning mtl
  also makes a fresh one.
- **Library**: shelves you name yourself, your highlights, and all saves with filters by type
  and tag. You can put a PIN on the Library.
- **Each save**: reactions, comments, and highlights for notes and articles.
- **Search**: find by words straight away. Turn on search by meaning and "calm songs" finds
  a note about a quiet melody. **Ask** shows the passages in your saves that cover a question.
- **Games**: a daily word puzzle, a five-question quiz and a reaction test.
- **Reminders**: the morning mix, a nudge to keep your puzzle streak, and an optional
  practice time. Each has its own time and can be turned off.
- **Settings**: light or dark, PIN, backup, search by meaning, reminders, erase everything.

## Tips

- From YouTube or YouTube Music, tap Share and pick mtl. The link opens ready to save, with
  its title and picture. Links from other apps can be shared in too, but may come in with
  only the site name for now. Instagram does not work yet.
- Use comments to leave a thought on a save, so future-you remembers why it mattered.
- You can replay the intro cards any time: Settings, "What is mtl?".

## Your data and the network

- Your saves stay on your phone. Nothing you save is uploaded anywhere, and there is no
  tracking.
- The app goes online only for these: fetching the title and picture of a link you save,
  playing a YouTube link, and the one-time download for search by meaning (about 156 MB,
  optional, Wi-Fi is best). Search by meaning then runs on the phone.
- Everything else works offline.

## Backups

- Automatic backups are on by default and go to `Documents/mtl-backups/` on the phone. The
  newest five are kept.
- **Export now** in Settings writes a full backup file you can copy somewhere safe.
- **Import backup** shows what is in the file before anything changes, refuses a damaged
  or wrong file, and saves a safety copy of what you have now before it replaces it.
- Uninstalling the app removes its data. Export a backup first if you want to keep it.

## Installing the Android build

1. Download the app file from the link at the top.
2. On your phone, allow installing from your browser or file manager when Android asks.
3. Open the file and install. Needs Android 7.0 or newer.

## Technical details (optional)

- Built as a TanStack Start single-page app, wrapped with Capacitor for Android. Data lives
  in IndexedDB on the device.

## Notes

- This is a personal project and still changing. Screens may look a little different from
  what is described here.
