TEDDY & NANA — FIVE-MINUTE ILLUSTRATED ANIME STORY

RUN THE MOVIE
1. Open a terminal in this folder.
2. Run: python -m http.server 8000
3. Open http://localhost:8000 in a browser.
4. The on-screen lock prompt checks the LOCK_PASSWORD value in index.html.
5. Choose Play or Begin our story. The 15 scenes run for 20 seconds each
   (five minutes total). Use the progress slider to seek, and use Restart,
   Fullscreen, and the on-screen story captions.
6. The permanent two-song playlist is bundled with the page and plays for
   2:30 per track (five minutes total) when a visitor starts the story.
   Use the previous/next buttons or Music volume slider.

LOCK SCREEN LIMITATION
The password prompt is visual only. GitHub Pages serves this HTML and all
assets publicly, and the password check runs in the browser, so visitors can
inspect or bypass it and open the images/audio directly. Do not use a real or
reused sensitive password here. Genuine access control requires hosting that
checks authentication before serving the page and its assets.

ARTWORK STATUS
All 15 scene image files are now present. Seven supplied anime illustrations
were reused to fill the 15 scene slots as requested; several scenes therefore
show the same source artwork with different crop positions. The original
source files are preserved. No narration, unrelated stock photos, or CSS
character drawings are used. See assets/images/README.txt for the source map
and the 15 scene briefs if you later replace these with unique artwork.

EXPECTED IMAGE FILES
01_temple.jpg
02_first_look.jpg
03_phone_number.jpg
04_lost_number.jpg
05_first_call.jpg
06_nana_answers.jpg
07_nicknames.jpg
08_travel.jpg
09_happy_memories.jpg
10_birthday_preparation.jpg
11_birthday_surprise.jpg
12_pondicherry_trip.jpg
13_beach_memory.jpg
14_reconciliation.png
15_forever.jpg

Use original 16:9 landscape images (1920x1080 recommended). Keep the filenames
exactly as listed. The player applies responsive cover-crops with per-scene
focal positions, slow camera moves, and cinematic fades. On-screen story
captions remain; spoken narration has been removed. The permanent playlist is
assets/music/love-story.mp3 followed by assets/music/mann-mera.mp3. Keep both
files deployed with index.html so the songs are available on every device.

STORY DETAILS
Nana is Subhash and Teddy is Saipriya. The story begins at the temple on
February 9, 2019; Teddy's birthday surprise is January 24, 2023; and their
Pondicherry beach memory is January 24, 2025. The final chapter preserves the
original seven-years-of-us wording.
