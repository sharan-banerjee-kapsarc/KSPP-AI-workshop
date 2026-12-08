# KSPP AI Workshop: prompt cards

A one-page site where participants pick their group's reader, fill in the blanks and copy the prompts for
Activity 1, find Card 3, the links and the scorecard for Activity 2 (the source race), Card 4 with the
four audits for Activity 3, and Card 5 with the review parts for Activity 4 (plan your project). It also holds
the activity slides and the prompting cheat sheet.

The page is generated: edit `_build/workshop_content.py` in the workshop folder, then run
`python _build/build_site.py --slides` and commit the result.

## Publish with GitHub Pages

1. Create a new public repository on GitHub (for example `kspp-ai-workshop`).
2. Upload the contents of this folder to it (`index.html`, `slides/`, `.nojekyll`, this README).
3. In the repository, open **Settings > Pages**, set **Source** to *Deploy from a branch*, branch `main`,
   folder `/ (root)`, and save.
4. After a minute the page is live at `https://<your-user>.github.io/kspp-ai-workshop/`.
5. Put that link and a QR code on slides 4 and 14. Show the short link too: people scan on a phone but
   paste on a laptop.

Nothing is sent anywhere: the blanks people fill in are saved only in their own browser.
