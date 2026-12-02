# DCODE Community: concept prototype

A working concept prototype for **DS Group TrenDSetter 5.0**, submitted by team **pgp25yashsushiljalan** (IMT Ghaziabad).

DCODE Community is proposed as an **add-on to DCODE 2.0**, the free digital marketing guide from DS Group, WPP Media and MICA. The guide stays a free download. The community adds a layer on top that keeps it current between editions and helps members write DCODE 3.0.

> This is a concept prototype, not an official DS Group website. Member names, posts and community numbers are illustrative. Rule summaries are not legal advice.

![Preview of the prototype](assets/preview.png)

## Links

- **Live prototype:** https://claude.ai/artifact/7VK33s3m3knEX2ET45ehe7 (the owner must turn on link sharing for others to open it)
- **This repository** can also be published with GitHub Pages (steps below), which gives a public link anyone can open.

## What you can try

| Section | What it does |
|---|---|
| Ask DCODE | Pick one of four questions or type your own. Answers build in step by step and cite their DCODE chapter, edition, reviewer and sources. Switch any answer to Hindi. |
| An add-on to DCODE 2.0 | Compares the current guide with what the community adds. |
| What changed since DCODE 2.0 | Four charts from published 2026 research: AI shoppers, rural internet users, connected TV and the DPDP / ASCI rule timeline. |
| Ad maths | A calculator showing what quick-commerce ads really return after discounts, commission, product cost and ad spend. |
| DCODE 3.0, written in the open | Six proposed new chapters with member notes and review status. |
| Inside the community | Feed with filters, upvotes and saves, a member activity chart, an open brief and live sessions. |
| How it works | A five-stage loop: Learn, Discuss, Prove, Verify, Grow. Works with mouse or arrow keys. |
| Plans | Free, Pro and Brands compared. |

Buttons such as "Join free" and "Solve this brief" show a short message, because sign-up would open at launch.

## Run it

No build step, no install, no internet needed.

- **Quickest:** double-click `index.html` to open it in any browser.
- **Local server (optional):** in this folder run `python3 -m http.server 8000` and open http://localhost:8000

## Publish on GitHub Pages

1. Create a new repository on GitHub, for example `dcode-community-prototype`.
2. Upload every file in this folder, keeping the `assets` folder as it is. Either drag the files onto the repository page ("Add file" > "Upload files"), or use git:
   ```
   git init
   git add .
   git commit -m "DCODE Community prototype"
   git branch -M main
   git remote add origin https://github.com/<your-username>/dcode-community-prototype.git
   git push -u origin main
   ```
3. In the repository, open **Settings > Pages**, set **Source** to "Deploy from a branch", choose `main` and `/ (root)`, and save.
4. After a minute the site is live at `https://<your-username>.github.io/dcode-community-prototype/`.

## Files

```
index.html                 The whole prototype: page, styles and scripts in one file
assets/fonts.css           Self-hosted font definitions
assets/fonts/              Newsreader, IBM Plex Sans, IBM Plex Sans Devanagari, IBM Plex Mono (woff2)
assets/fonts/licenses/     SIL Open Font License files for the fonts
assets/preview.png         Screenshot used in this README
.nojekyll                  Tells GitHub Pages to serve files as they are
DCODE Community prototype (live link).webloc   Shortcut to the hosted version (macOS)
```

## Accessibility and quality checks

- Works with keyboard: every control is a real button, link or slider, with visible focus.
- Respects the system "reduce motion" setting: everything appears instantly.
- Responsive from phone (390 px) to desktop (1440 px).
- Every click path tested with motion on and off, offline, with no console errors.

## Sources used in the prototype

- DS Group, DCODE digital marketing guide page (six chapters of DCODE 2.0): https://www.dsgroup.com/dcode-digital-marketing-guide
- NIQ, Agentic Commerce India 2026 (Aug 2026)
- IAMAI and Kantar, Internet in India 2025
- Ipsos, The State of Digital Marketing in India 2025-26
- MeitY via PIB, DPDP Rules 2025 (Nov 2025)
- ASCI, Guidelines for Responsible Labelling of Synthetically Generated Content in Advertising (Sep 2026)
- dentsu-e4m Digital Advertising Report 2026
- WPP Media, This Year Next Year 2026 trends
- Aggarwal et al., GEO: Generative Engine Optimization, KDD 2024

## Fonts

Newsreader (Production Type) and IBM Plex (IBM) are used under the SIL Open Font License 1.1. Licence texts are in `assets/fonts/licenses/`.
