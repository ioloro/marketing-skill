# marketing-copy

A marketing skill for copy, launch creative, search discovery and acquisition measurement.

## Modes

| Mode | Use it for |
| --- | --- |
| Copy Review | Review existing copy section by section with GTM, CMO and Copywriter perspectives. |
| PR Kit | Build a press kit with verified facts, positioning and press-ready materials. |
| App Preview | Plan a silent-first App Store video, its story, captions and production requirements. |
| App Screenshots | Plan a focused screenshot story, native captures, layout and localized variants. |
| ASO & Growth | Research keywords, localized metadata, custom product pages, release events, web/AI search and acquisition measurement. |

The skill reuses product facts and authorization already supplied. Its default proposal-and-review process remains available; explicit instructions to implement or review a batch take precedence over repeated confirmation.

## Examples

- “Review the pricing page. The tiers aren't reading clearly.”
- “Build a press kit for our major update.”
- “Plan our App Store preview and the first screenshots.”
- “Research keyword opportunities for each listing language, including rank, demand and estimated difficulty.”
- “Plan custom product pages for distinct search intents and tell me how we'll measure them.”
- “Prepare a major-update event and check whether the app destination is ready.”
- “Improve our web and AI search discovery without claiming a ranking lift we haven't measured.”

## Install

The entry point is `skill.md`. Install the `references` directory with it; ASO and launch guidance is loaded from those files when relevant.

Clone and link both the entry point and references for a fresh installation:

```bash
git clone https://github.com/ioloro/marketing-skill.git ~/marketing-skill
mkdir -p ~/.claude/skills/marketing-copy
ln -s ~/marketing-skill/skill.md ~/.claude/skills/marketing-copy/skill.md
ln -s ~/marketing-skill/references ~/.claude/skills/marketing-copy/references
```

Or download the complete bundle:

```bash
marketing_skill_dir="$HOME/.claude/skills/marketing-copy"
mkdir -p "$marketing_skill_dir/references"
curl --fail --location \
  https://raw.githubusercontent.com/ioloro/marketing-skill/main/skill.md \
  --output "$marketing_skill_dir/skill.md"
for marketing_reference in aso-and-keywords.md launch-and-creative.md measurement-and-search.md; do
  curl --fail --location \
    "https://raw.githubusercontent.com/ioloro/marketing-skill/main/references/$marketing_reference" \
    --output "$marketing_skill_dir/references/$marketing_reference"
done
```

Preserve any local customizations before updating an existing installation. Once installed, invoke `/marketing-copy` or describe the marketing task.

## Evidence and review

The ASO guidance distinguishes observed rank, estimated difficulty, demand and conversion. It treats unavailable keyword evidence as unknown, keeps competitor data limits explicit, and separates a published change from measured lift.

Screenshots use the number of images that adds value. Intent pages need an audience and traffic path. Localized claims must match the product. Event destinations need real launch, access and return-path verification. Reporting thresholds do not establish experiment winners.

The references link primary Apple and Google documentation. Platform rules and CLI capabilities change, so verify current requirements when doing production work. Company-specific preferences, credentials and unreleased campaign details belong in the product workspace.
