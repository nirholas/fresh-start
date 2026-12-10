# Fresh Start

[![GitHub stars](https://img.shields.io/github/stars/nirholas/fresh-start?style=flat&logo=github)](https://github.com/nirholas/fresh-start/stargazers) [![Last commit](https://img.shields.io/github/last-commit/nirholas/fresh-start?style=flat)](https://github.com/nirholas/fresh-start/commits) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat)](https://github.com/nirholas/fresh-start/pulls) [![AI agent friendly](https://img.shields.io/badge/AI%20agents-AGENTS.md%20%2B%20llms.txt-6d5dfc?style=flat)](https://github.com/nirholas/fresh-start/blob/HEAD/AGENTS.md)


This is the repository formerly known as `nirholas/claude-code`, the most widely forked mirror of the
Claude Code source leak of 31 March 2026. It is the same repository object, so
`github.com/nirholas/claude-code` still redirects here.

**It contains no Anthropic source code, and it will not.** The contents were removed after Anthropic's
DMCA notice. That notice has not been retracted.

## Read this instead

**[HISTORY.md](HISTORY.md)** is the full record: what leaked and how, what the DMCA did and did not
cover, and the correction that still needs making.

The short version of the correction: **Claude Code has never contained a cryptocurrency wallet or an
autonomous payment system.** The x402 payment code that circulated with copies of this leak was mine.
I wrote it, on top of the leaked tree, while building a project of my own. It was not Anthropic's and
it was not in the leak. Several popular writeups still report it as an undocumented Anthropic feature.
[HISTORY.md](HISTORY.md) shows three independent ways to verify that it is not, and gives a complete
accounting of every file I changed.

If you are auditing a copy of the leak you already hold, `grep -r x402 src/` is the test.

## Do not run copies of the leak

The leaked tree imports internal packages that do not exist on the public npm registry, and squatters
publish malicious packages under exactly those names. Installing dependencies from any copy of this
codebase can execute arbitrary code on your machine. There were also genuinely trojanized "Claude Code
leak" repositories in circulation in April 2026, documented by Zscaler ThreatLabz, distributing Vidar
and GhostSocks through a Windows executable. Use the official Claude Code CLI from Anthropic.


## FAQ

Every answer below is taken from [HISTORY.md](HISTORY.md), which has the evidence and the commands to
check it.

### Does Claude Code contain a cryptocurrency wallet or an x402 payment system?

No. Claude Code does not contain, and has never contained, a cryptocurrency wallet or an autonomous
payment system. The x402 payment code that circulated with copies of the leak was mine. I wrote it. It
was not Anthropic's, it was not a hidden feature, and it was not in the leak. See
[The correction that matters to everyone else](HISTORY.md#the-correction-that-matters-to-everyone-else).

### Are `/x402 setup`, `/x402 enable` and `/x402 set-limit` undocumented Anthropic features?

No. Those commands come from my working copy of the tree at `src/commands/x402/`, not from Anthropic.
The archived original `src.zip` of 31 March 2026 contains 2,203 entries and zero occurrences of the
string `x402`. Versions 2.1.87 and 2.1.89 of `@anthropic-ai/claude-code`, which bracket the pulled
2.1.88, contain zero occurrences as well.

### Is the Claude Code source code in this repository?

No. This repository contains no Anthropic source code, and it will not. The contents were removed
after Anthropic's DMCA notice, and that notice has not been retracted.

### Why does `github.com/nirholas/claude-code` open this repository?

It is the same repository object under a new name, so the old address redirects here.

### What was the Claude Code leak of 31 March 2026?

Version 2.1.88 of the `@anthropic-ai/claude-code` npm package shipped with a 59.8 MB source map that
pointed at a public bucket holding the unobfuscated TypeScript source: roughly 512,000 lines across
about 2,200 files. Anthropic described it as "a release packaging issue caused by human error, not a
security breach." See [The leak](HISTORY.md#the-leak).

### What did the DMCA notice cover?

GitHub processed Anthropic's notice against the whole fork network, 8,100 repositories. Anthropic
retracted the network-wide portion the next day and everything else was restored. The notice against
this repository was not retracted. Both documents are in GitHub's public archive:
[the notice](https://github.com/github/dmca/blob/master/2026/03/2026-03-31-anthropic.md) and
[the partial retraction](https://github.com/github/dmca/blob/master/2026/04/2026-04-01-anthropic-retraction.md).

### Was this repository part of the "Claude Code leak" malware campaign?

No. Zscaler ThreatLabz published the indicators of compromise for that campaign. They name the
repositories `leaked-claude-code/leaked-claude-code` and `my3jie/leaked-claude-code` and the publisher
account `idbzoomh1`. This account is named in none of it. There were no binaries, no releases and no
installers here, only TypeScript in a git tree. See
[This repository was never the malware campaign](HISTORY.md#this-repository-was-never-the-malware-campaign).

### How do I check a copy of the leak I already hold?

Run `grep -r x402 src/`. It is the only durable test: directory counts have decayed, because clean
forks that are still maintained have since added directories of their own. The full list of files I
added and changed is in [Everything I changed, completely](HISTORY.md#everything-i-changed-completely).

### Is it safe to install or run a copy of the leaked code?

No. The leaked tree imports internal packages that do not exist on the public npm registry, and
squatters publish malicious packages under exactly those names, so installing dependencies from any
copy can execute arbitrary code on your machine. Use the official Claude Code CLI from Anthropic.


## License

All rights reserved. See [LICENSE](LICENSE).

## Support the project

If fresh-start saves you time, **[star it on GitHub](https://github.com/nirholas/fresh-start)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=fresh-start%3A%20the%20record%20of%20the%20Claude%20Code%20leak%20mirror%2C%20the%20DMCA%2C%20and%20the%20x402%20correction&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Ffresh-start) · [Share on Bluesky](https://bsky.app/intent/compose?text=fresh-start%3A%20the%20record%20of%20the%20Claude%20Code%20leak%20mirror%2C%20the%20DMCA%2C%20and%20the%20x402%20correction%20https%3A%2F%2Fgithub.com%2Fnirholas%2Ffresh-start) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Ffresh-start) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Ffresh-start&t=fresh-start%3A%20the%20record%20of%20the%20Claude%20Code%20leak%20mirror%2C%20the%20DMCA%2C%20and%20the%20x402%20correction) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Ffresh-start&title=fresh-start%3A%20the%20record%20of%20the%20Claude%20Code%20leak%20mirror%2C%20the%20DMCA%2C%20and%20the%20x402%20correction)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), and [llms-full.txt](./llms-full.txt), which inlines this README and the full [HISTORY.md](./HISTORY.md) record in one file.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- Questions or ideas: [open an issue](https://github.com/nirholas/fresh-start/issues) or [start a discussion](https://github.com/nirholas/fresh-start/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/fresh-start)](https://github.com/nirholas/fresh-start/graphs/contributors)

## Star history

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/fresh-start&type=Date)](https://www.star-history.com/#nirholas/fresh-start&Date)

