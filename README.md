# SBPDCL Website – Draft Homepage

Draft redesign of the homepage of South Bihar Power Distribution Company Ltd (https://www.sbpdcl.co.in).

## What's here

- `index.html` – the complete homepage in one self-contained file (HTML, CSS and JavaScript). No build step and no other files are needed: upload it to any web server.

## Features

- Light, colourful theme; IBM Plex Sans (English and Hindi)
- Left menu with every section of the original site menu (expandable groups, stays in view on desktop, folds into a Menu button on phones)
- English by default, with a हिंदी / English switch
- Quick bill box, six service tiles with detail panels
- "Give It Up for Bihar" campaign banner and one header button (shown only in these two places) (https://wss.sbpdcl.co.in/surrender/)
- Latest notices, Suvidha Bihar app, help contacts (1912, @seva_sbpdcl)
- Full site-map footer with every link from the current homepage, grouped into For consumers, Apps & portals, Information, Notices & tenders, Projects, Staff & vendors and Archive
- Works on phones and desktops

## Before going live

1. Connect the quick-pay "Continue" button to the real bill-payment page (it shows a demo message now).
2. Replace "Last updated: [date]" in the footer.
3. If hosted on sbpdcl.co.in, the logo can point to `Images/SBLogo.jpg` instead of the full address.
4. Check the unlabelled `a.pdf` link in the SBPDCL Archive.
6. APAR portal (apar.bsphcl.co.in) was returning a server error (502) on 10 Dec 2026 — check with BSPHCL IT.
5. Set the server to open `index.html` as the home page.

## North Bihar (NBPDCL)

- `nbpdcl/index.html` – the same design, in a light blue theme (SBPDCL is light green), for North Bihar Power Distribution Company Ltd (https://nbpdcl.co.in), with NBPDCL's own menu, links, notices, logo, @SEVA_NBPDCL and the NBPDCL surrender page (https://wss.nbpdcl.co.in/surrender/).
