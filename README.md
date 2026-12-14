<div align="center">

# MuseAi-Skill-video-editing
![FED-OS Muse Skills hero banner](assets/hero.svg)

> FED-OS Muse Skills — self-contained skill packages for AI Muse agents, including the video-editor skill. No build step.
![Muse AI](https://img.shields.io/badge/Muse%20AI-7c5cfc?style=for-the-badge)
![museai](https://img.shields.io/badge/museai-7c5cfc?style=flat-square)
![FedPromptly](https://img.shields.io/badge/FedPromptly-fedpromptly.com-ff7a59?style=flat-square)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
</div>
---

# FED-OS Muse Skills

A fleet of self-contained skill packages for AI Muse agents. Each skill lives in
its own folder, follows a shared contract, and is ready to install on its own.
This umbrella repository contains five production skills and the static site
that presents them. No build step or package manager is required.

---

## What's in here

| Path | What it is |
| --- | --- |
| `skills/muse-video-editor/` | Cut, caption, and assemble vertical video with ffmpeg |
| `skills/muse-footer-layout/` | Classify links by visibility → public footer plan + gated list |
| `skills/muse-cname-guard/` | Refuse to ship a stray `CNAME` file that hijacks a domain |
| `skills/muse-cloudflare-deploy/` | Preflight a Cloudflare Pages/Workers deploy before it leaks assets |
| `skills/muse-funding-buttons/` | Plan funding surfaces by canonical handle — never a live checkout URL |
| `site/` | Multi-page static site: home, skills, field guide, community, and custom 404 |
| `.github/` | Issue templates, funding config, CI |
| `docs/` | Architecture decisions, roadmap, deploy/build/install notes |
| `prompts/` | Reusable generation prompts (landing page, social preview, wiki) |
| `scripts/` | Repo-level helper scripts |
| `promo/` | Coordinated promotion images |

---

## The skill contract

Every skill folder is identical in shape. That sameness is the whole point — it
means the installer can assume a layout for skill number 1 and skill number 50.

```
<skill-name>/
├── SKILL.md            # the playbook the agent executes (the actual product)
├── manifest.json       # machine-readable ID, deps, capabilities, hashes
├── README.md           # human-facing install + usage
├── LICENSE             # MIT
├── SECURITY.md         # disclosure path
├── CHANGELOG.md        # version discipline
├── .gitignore
├── .github/
├── references/         # data the SKILL.md reads (optional)
└── scripts/            # helper scripts the SKILL.md calls (optional)
```

If a file isn't load-bearing — if you can't say what breaks when it's removed —
it doesn't belong.

---

## Install a skill

The umbrella repository does not publish individual skill archives. Clone it,
verify the package manifests, and copy the folder you want:

```bash
git clone https://github.com/Git-FED/fed-os-muse-skills.git
cd fed-os-muse-skills
make verify
mkdir -p ~/workspace/custom-skills
cp -r skills/muse-footer-layout ~/workspace/custom-skills/
```

Then ask your Muse agent to use the skill by name.

---

## The rules these skills encode

These are the guardrails the whole fleet shares. They came out of a long audit
of what *looks* like it belongs in a repo versus what actually does.

1. **No HTML in skill repos.** A skill's output is a *plan*, not markup.
2. **No live credentials, ever.** Client IDs, publishable keys, buy-button IDs,
   merchant IDs, OAuth `state`, and `redirect_uri` are read from the environment
   when needed — never from a tracked file or a URL.
3. **Canonical links only.** Reference platforms by handle
   (`patreon: fedpromptly`), resolve to a live URL at render time.
4. **Disclose referrals.** Any link that pays you carries
   `"disclosure": "referral"` and a plain-language line above it.
5. **No fake gates.** A client-side "I am 18+" checkbox is not verification.
   Gate the content server-side or don't claim to gate at all.
6. **Hashes are checked.** `make verify` checks recorded file hashes against
   each skill's current contents.

---

## Support

If these skills are useful and you want to try Muse itself, this is my referral
link:

- Join Muse: https://muse.ai/join — code `5F2V31`

*Disclosure: I receive a referral credit when someone signs up through this
link. It costs you nothing and doesn't change the price. The skills work
without it.*

---

## License

MIT — see [LICENSE](LICENSE).

<!-- YOUFLOW1-CURRENT-START -->
## YouFlow 1 (current, Git-FED Dec 13-14, 2026)

0. Hook: black and white, slow zoom, bottom pop-up subtitles ON the hook. Hook must land on SPEECH, not silence. Builder refuses a mostly-silent hook. Hook sound checked.
1. Remove silence. NEVER create silence. Creating silence means the workflow was not followed.
2. Bad words cut, Dolphin sound, subtitles keep the word.
3. Moderator talk cut.
4. SOUND EFFECT OPTIMIZATION: no sound should be significantly higher than the other sounds, and none of them should be significantly higher than Git-FED voice. Every sound measured against the other sounds and against his voice, numbers side by side. Any sound significantly higher = FAIL, lower it, measure again. ALL sounds, every video.
5. Subscribe GIF at start.
6. Fast Whoosh in and out, chime full.
7. Bottom pop-up subtitles.
8. Live chat transparent, avatar bottom right, pop-up cards 4 per 2 minutes.
9. Main end fade, outro whoosh. Nothing ends abruptly.
10. TTS opinion card, fade out, ad fade in and out.
11. His end card, fanfare fade.
12. LISTEN CHECK: sound scanner tool listens to the WHOLE finished video, reports silent stretches and levels at hook, intro, main, middle, end, summary, ad, end card. Silent stretch over 2 seconds = FAIL. Silent beginning = FAIL.
13. LISTEN AGAIN after any fix, new numbers.
14. Eyes plus sound watch. Frames alone is not watching.
15. PROOF in every report: episode number, title, sound scan numbers, Drive link. No proof = not done.
16. Show Git-FED videos ONE BY ONE. No upload until pass.
17. Titles file with every batch.

If a silent video ships again, the workflow was not used.
<!-- YOUFLOW1-CURRENT-END -->

## Leo and Spider-Man memes (Git-FED Dec 14, 2026)
Leo and Spider-Man memes are allowed WITH NO SOUND, NO FADE, hard in and out, his voice keeps going underneath. Silent meme only, never meme audio, never fading a meme in or out. Appropriate timing, joke already there.
