# Reels Hook Lab

A Claude skill that reads Instagram Reel insights and turns them into decisions: which opening to use, which topic to pick, how to test on Trial reels, and what happens when you upload the same reel twice.

Every rule comes from a real test and says why it holds and how much data stands behind it. Rules that failed are kept in a "withdrawn" list.

By [@sarvar.rasulev](https://www.instagram.com/sarvar.rasulev/). The tests ran on that account.

Companion skill: [light-prompt-lab](https://github.com/Sarsher/light-prompt-lab), lighting for AI image and video prompts.

## What is inside

| File | What it holds |
|---|---|
| `SKILL.md` | How to read a reel's insights step by step, and the core findings |
| `references/hook-rules.md` | Ten rules for the first seconds, topic rules, withdrawn rules |
| `references/trial-reels.md` | Trial reels, repeat uploads, what to check at 0–3 views, a test routine |
| `references/evidence.md` | The cases and figures behind the rules |
| `references/checklist.md` | A one-page check of an opening before posting |
| `references/log-template.md` | An empty results log to fill with your own reels |
| `references/open-questions.md` | What has not been tested yet |

## A few findings

- One reel body with three different openings got about 240, 420 and 360,000 views.
- The decision to stay is made in the first 3 seconds.
- Followers skip at 45–56% whatever the opening is. Test openings on non-followers.
- Instagram matches the picture. A copy with new music or speed gets almost no reach.

## Install

Copy the folder into your Claude skills directory, for one project or for all of them:

```bash
git clone https://github.com/Sarsher/reels-hook-lab.git ~/.claude/skills/reels-hook-lab
```

Then send Claude your reel's insights screenshots and ask, for example: "Read these insights and tell me what to change in the opening of my next reel."

## Limits

The data comes from one account, a few weeks of posting, and mostly long voiced story reels of 1.5–3 minutes. Many rules rest on one to three reels. Use them as starting points and check them against your own log.

The skill analyses and recommends. It does not edit video or post anything.

## Contributing

Results from other accounts are welcome, especially ones that contradict a rule. Open an issue with the reel's age, placement (Trial or regular), first line, what frame 0 shows, and the figures.

## License

MIT. See `LICENSE`.
