# Anglo Oil Filtration: website concept

A concept redesign of anglooilfiltration.co.za by Studio44 Cape Town. **Not Anglo Oil Filtration's official website.**

All services, history and contact details come from Anglo's current site. No testimonials, figures, certifications or clients were added.

- One static page: `index.html` (no build step), served by GitHub Pages.
- The quote form opens the visitor's email app with the request filled in, addressed to Anglo's operations email (a static page can't submit a form by itself). In a real build this would post to a form service or CRM.
- WhatsApp is on: the number is set in `WHATSAPP` near the top of the script (contact card, phone action bar and a "Send on WhatsApp" form button). Clear it to hide them.
- The logo is redrawn as SVG from Anglo's own logo (yellow drop, grey ring, blue wordmark), and the colours follow it.
- Photos are hotlinked from Unsplash (free under the Unsplash License): Jose Manuel Esp, American Public Power Association, Ian Taylor, Troy Mortier, IYYM, Energie-portal.sk. A real build would use Anglo's own photos.
- `noindex` and `robots.txt` keep the concept out of search results.
