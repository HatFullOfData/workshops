# Agent instructions for HatFullOfData/workshops

This is a Hugo site publishing hands-on workshop materials. Content lives under [content/workshops/](content/workshops/), with each workshop as a section and each lab as a page bundle (`lab-NN-<slug>/index.md` plus its screenshot `.png` files). Site configuration is in [config/](config/), custom layouts in [layouts/](layouts/).

## House rules

- **Never run `hugo server` or automated site verification.** The user always runs `hugo server` themselves from their own terminal. After content changes, prompt them to run it to preview.
- **Microsoft Learn links must end with `?wt.mc_id=DX-MVP-5003563`.** This applies to every `learn.microsoft.com` URL added anywhere in the repo. Verify links resolve before adding them.
- **UK English spelling** in prose (organise, colour, practise), but quote product UI labels exactly as they appear on screen.
- Do not rename or renumber existing lab folders; lab weight = lab number × 10.

## Lab note format

Lab pages follow a strict shared format: TOML front matter, `## Introduction`, task sections with `> [!NOTE]Instructions` numbered callouts (steps all numbered `1.`, **bold** UI elements, `backticked` names/values), screenshot after each callout, `## Lab N Complete` end-state summary, and `## Useful References`.

When writing or expanding lab notes — especially from a workshop recording transcript — use the `transcript-to-lab` skill in [.github/skills/transcript-to-lab/SKILL.md](.github/skills/transcript-to-lab/SKILL.md). It documents the full format and the names of items (pipelines, notebooks, dataflows, tables) created in earlier labs; keep its naming table up to date when a new lab creates named items.
