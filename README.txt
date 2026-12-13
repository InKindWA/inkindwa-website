InKind WA website  (inkindwa.org.au)
=====================================

This folder IS the website. Every page is a plain .html file you can open in a text editor
(VS Code, Notepad++, or TextEdit in plain-text mode).

PUBLISH (GitHub Pages)
  Upload the CONTENTS of this folder (not the folder itself, and not the zip) to the
  GitHub repository: Add file > Upload files > drag everything in > Commit changes.
  index.html must sit at the top level of the repository.
  The website updates itself within about 10 minutes.
  Full steps (GitHub Pages, GoDaddy domain, activating the forms) are in the
  "InKind WA Website Go-Live Guide".

FORMS
  The three forms send to admin@inkindwa.org.au through FormSubmit (formsubmit.co).
  The first time someone sends a form, FormSubmit emails admin@ asking you to confirm.
  Click the confirm link once. Until then, no messages are delivered.

VISITOR STATISTICS (Google Analytics)
  Every page has a Google Analytics tag (ID G-L6QZ26G8ZB) near the top of its <head>.
  If you add a new page, copy that block into it.
  See the numbers at analytics.google.com or in the Google Analytics phone app.
  privacy.html tells visitors about it ("Cookies and website statistics").
  If you edit pages from an older copy of this folder, first download the current files
  from GitHub (Code > Download ZIP), or uploading the old pages will remove the tag.

HOME PAGE INTRO ANIMATION
  index.html opens with the I'M KIND sticker building itself, then fading into the page
  (about 2.5 seconds). It plays once per visit; a tap, key press or scroll skips it, and
  it is off for visitors whose device is set to reduce motion.
  To remove it, delete the two blocks marked "INTRO ANIMATION" in index.html
  (one near the end of the <head>, one at the top of the <body>).

CNAME
  The file called CNAME tells GitHub the site's address is inkindwa.org.au. Keep it.

BEFORE THE FIRST PUBLISH
  1. Replace  [ADD ABN]  with the association's ABN. It appears once in the footer of every
     page, so use Find & Replace across all .html files.
  2. Ask a native speaker to check zh.html, hi.html, ne.html, vi.html and id.html.
  3. Confirm every board member is happy to be named on about.html.

COMMON EDITS
  Add or change an event ......... events.html and index.html (search for "<article class=\"event\"")
                                   Copy an existing <article> block and change the text.
                                   data-ends="YYYY-MM-DD" hides the event automatically the day after.
  Change a colour ................ assets/css/style.css, top of the file (:root)
  Add Facebook/Instagram links ... search for "SOCIAL LINKS" in each page footer
  Logo ........................... assets/img/logo.svg (full) and assets/img/icon.svg (globe only)

The header and footer are repeated in every page. If you change a menu item,
use Find & Replace across all .html files so every page stays the same.

FILES
  index.html ..................... Home
  about.html ..................... About, values, board, governance
  pathways-to-belonging.html ..... Pathways to Belonging program
  volunteer.html ................. Why volunteer, FAQ, volunteer sign-up form
  events.html .................... Upcoming and planned events
  partners.html .................. For organisations and universities + enquiry form
  contact.html ................... Contact form
  privacy.html ................... Privacy statement
  thank-you.html ................. Shown after any form is sent
  404.html ....................... "Page not found"
  zh / hi / ne / vi / id .html ... Welcome pages in Chinese, Hindi, Nepali, Vietnamese, Indonesian
  sitemap.xml, robots.txt ........ Help Google find the pages
