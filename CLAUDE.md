# Working in this repo

A single static page (`index.html`) served by GitHub Pages from `main`. No build step.

- The owner wants changes pushed straight to `main`. Do not open pull requests or leave
  finished work on a side branch: verify the change, then push it to `main`. Pages redeploys
  on its own within a minute or two.
- Verify before pushing: serve the folder locally and load `index.html` in a headless browser,
  checking the section you changed. The README explains every self-updating part.
- The News cards are picked by hand in `index.html`: only stories about the lab's own work or
  about Fyodor. The IGI website blocks automated requests, so do not add a script that fetches
  from it.
- Keep the writing style of the page and README: plain sentences, no em dashes.
- Keep the look plain and editorial so it never reads as generated: real photos lead, no
  scroll gimmicks, glows, tickers or monospace decoration, one small corner radius (`--radius`).
  The one exception the owner asked for: the "Partners and supporters" logos scroll in a slow
  loop. Keep it, and keep it still for visitors who ask for reduced motion.
- The lab owns `urlab.bio` through Squarespace. The switch is the "Switch to www.urlab.bio"
  workflow (`.github/workflows/go-live.yml`), run once the DNS records listed under "Moving to
  www.urlab.bio" in the README are in place. It writes the `CNAME` file and swaps the site
  URLs itself. Until a `CNAME` file exists on `main`, keep the github.io URLs in the files.
