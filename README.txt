TAYZAR & HSULAE — WEDDING INVITATION STARTER

CONTENTS
- index.html: complete responsive invitation website
- assets/: add your own images and music here

1) ADD YOUR CANVA DESIGN
Export your Canva invitation artwork as JPG/PNG. Add it to assets/ as cover.jpg.
You can also export individual page art and use it as a photo in the gallery.

2) ADD PHOTOS
Add three couple photos named photo1.jpg, photo2.jpg, photo3.jpg in assets/.
Use JPG or PNG; if PNG, update the image filenames in index.html.

3) ADD MUSIC
Add an MP3 file named music.mp3 in assets/.
Browsers block autoplay. Guests must tap “Play our song”; this is expected browser behavior.

4) SET WEDDING DETAILS
Open index.html in a text editor and find:
const CONFIG = {
Update:
- weddingDate: "2027-01-01T10:00:00+06:30" (use your actual date and local time)
- dateLabel
- timeLabel
- venueName
- venueAddress
- mapQuery (venue name and city)
- rsvpFormUrl (optional Google Forms URL)

5) RSVP
For reliable guest collection, create a Google Form with name, attendance, guest count and message.
Paste its public responder URL into rsvpFormUrl. The starter currently opens an email draft if no Google Form URL is configured.

6) PREVIEW
Open index.html in Chrome. Test the envelope, countdown, music, map, and RSVP.

7) PUBLISH FREE WITH VERCEL
- Create a free account at https://vercel.com/
- Install/use Vercel CLI, or import this folder through a GitHub repository.
- For easiest deployment: create a GitHub repository, upload index.html and the assets folder, then import that repository in Vercel.
- Vercel will provide a public https://...vercel.app URL.
- Create a QR code from that public URL after deployment.

IMPORTANT
The included date, map location and RSVP behavior are placeholders until you replace them.
This is a static starter site; it does not store RSVP responses by itself. Connect Google Forms for collection.
