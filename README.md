# Product Description Generator for Shopify & Small Brands

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Claude Code](https://img.shields.io/badge/Claude%20Code-skill-D97757) ![claude.ai](https://img.shields.io/badge/claude.ai-skill-D97757) ![Skills](https://img.shields.io/badge/skills-1-blue) ![Version](https://img.shields.io/badge/version-1.0.0-green)

**Product description generator for Claude: writes SEO product titles, descriptions, meta tags and Instagram captions for Shopify, WooCommerce and handmade brands from real product details, using FABE.**

> Part of **[ai-agent-skills](https://github.com/alikhn-Tech/ai-agent-skills)**: 31 free skills for freelancers and small businesses, one install.

## Quick start

```bash
git clone https://github.com/alikhn-Tech/product-description-generator.git && mkdir -p ~/.claude/skills && cp -r product-description-generator/skills/* ~/.claude/skills/
```

Then open Claude Code and ask: "Write a product page for our gold crystal clutch: [details]"

**Who it's for:** Small brands and freelancers writing product pages for Shopify, WooCommerce or Instagram shops.

## What it does

- Asks for the real product facts first and never invents materials, sizes or reviews.
- Scores the keywords shoppers actually type and places them in title, bullets and description.
- Writes FABE bullets (feature, advantage, benefit, evidence).
- Outputs an SEO title, meta description, product page copy, photo alt text and an Instagram caption.

## Skills in this repo

| Skill | What it does |
|---|---|
| `product-description-writer` | Write product titles, descriptions, SEO meta and Instagram captions for handmade or small-brand products from real product details, using keyword scoring and the FABE framework. |

## Install

### Claude Code

```bash
git clone https://github.com/alikhn-Tech/product-description-generator.git
mkdir -p ~/.claude/skills
cp -r product-description-generator/skills/* ~/.claude/skills/
```

On Windows, copy each folder inside `skills/` into `%USERPROFILE%\.claude\skills\`. To use the skills in one project only, copy them into that project's `.claude/skills/` folder instead. Start a new Claude Code session and the skills load on their own.

### claude.ai

1. Download this repo (Code → Download ZIP) and unzip it.
2. Zip each folder inside `skills/` on its own (the folder that holds `SKILL.md`).
3. In claude.ai, open Settings, find the Skills section, and upload each zip.

## Example prompts

- "Write a product page for our gold crystal clutch: [details]"
- "Write an Instagram caption for this new bag"

## Safety by design

These skills draft and check. They never send, post, pay, apply or sign on their own: every output waits for your written approval.

## Credits

Adapted from product-description-generator in nexscope-ai/eCommerce-Skills ([source](https://github.com/nexscope-ai/eCommerce-Skills)) by Nexscope AI, MIT License. Rewritten and extended for this repo.

## Contributing

Found a bug or have an idea? Open an issue, or read [CONTRIBUTING.md](CONTRIBUTING.md) and send a pull request. Changes are listed in [CHANGELOG.md](CHANGELOG.md).

## Licence

MIT. See [LICENSE](LICENSE).

---

If this skill saves you time, a ⭐ star helps other freelancers find it.

Built by **Ali Khan** · [alikhn.com](https://alikhn.com) · AI automation, web development and growth marketing for small businesses.
