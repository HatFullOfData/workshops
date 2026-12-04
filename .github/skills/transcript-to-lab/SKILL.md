---
name: transcript-to-lab
description: Convert a workshop recording transcript (VTT) into Hugo lab notes that match the existing lab format in content/workshops. Use whenever asked to expand, write, or update lab notes from a transcript or recording.
---

# Transcript to Lab Notes

Turn a workshop recording transcript (usually a `.vtt` file) into lab notes with the same format and feel as the existing labs.

## Where labs live

Each lab is a page bundle: `content/workshops/<workshop>/lab-NN-<slug>/index.md`, with its screenshots as `.png` files in the same folder. For the Fabric workshop: `content/workshops/fabric-introduction/lab-06-updating-pipelines/index.md`.

Stub pages usually already exist with front matter and empty `##` section headings. Keep the existing headings as the outline (reorder or reword only if the transcript clearly requires it) and expand each one. `## Resources` in a stub becomes `## Useful References` in the finished lab.

## Process

1. Read the whole transcript first. It is spoken instruction: steps, names, and asides are interleaved, and the speaker may correct themselves ("well, actually...") — use the corrected version.
2. Read the finished labs that the transcript references (earlier labs in the same folder) to get the exact names of items created there. Never guess a name; find it.
3. Write the lab following the format below.
4. Verify every external link resolves (fetch it) before including it.
5. Do not run `hugo server` or any build to verify. Finish by prompting the user to run `hugo server` themselves.
6. If the lab folder has no screenshots yet, do not invent image references. Note which sections would benefit from screenshots so the user can capture them (the VTT timestamps indicate where in the recording each step happens).

## Page format

### Front matter

TOML front matter. Lab number N gets weight N0:

```toml
+++
title = "Lab 6: Updating the Pipelines"
weight = 60
+++
```

### Section order

1. `## Introduction` — short context: what this lab does, how it builds on previous labs (name them: "In Lab 3 you..."), and where it fits in the medallion architecture with the layer in bold (**Bronze layer**, **Silver layer**, **Gold layer**).
2. One `##` section per task, in the order performed. Headings are Title Case and action-oriented ("Create a Dataflow Gen2", "Set the API Source", "Adding Orders Silver Dataflow").
3. `## Exercise - ...` or `## Exercise: ...` section when the transcript sets homework — describe the goal and numbered steps, but do not spell out every click; it repeats a pattern just taught.
4. `## Lab N Complete` — one short paragraph describing the end state the learner should have (items in the workspace, tables/files in the lakehouse), so they can self-check.
5. `## Useful References` — bullet list of links (see below).

### Task section pattern

Each task section follows this rhythm:

```markdown
## Section Title

One or two sentences of context: what we are about to do and why.

> [!NOTE]Instructions
> 1. Open the **Activities** ribbon and select **Notebook**.
> 1. On the **General** tab, name the activity `Silver Products`.
> 1. On the **Home** ribbon, select **Save**.

![Screenshots of the above instructions](<create pipeline.png>)

Optional follow-up paragraph: what the learner should now see, or a concept
the instructor explained as an aside (keep these — they are the teaching).
```

Rules:

- Instructions always go in a `> [!NOTE]Instructions` callout (no space before `Instructions`). Exercises inside a callout use `> [!NOTE]Exercise`.
- Number every step `1.` and let Markdown renumber.
- **Bold** every UI element the learner clicks or opens (ribbons, tabs, buttons, menu entries): **Save**, **Get data**, **Settings**.
- Backticks for anything typed or named: item names (`Products_Pipeline`), file names (`orders.json`), values.
- Image syntax: `![descriptive alt text](<file name.png>)` — angle brackets around the file name when it contains spaces. Alt text describes the screenshot ("Screenshots of the above instructions" is the common default).
- Keep instructor asides as short prose between callouts (e.g. what the green on-success tick means, why renaming queries is good practice). Do not put explanations inside the instruction steps.
- UK English spelling in prose (organise, colour), but match Fabric UI labels exactly as they appear on screen.

### Useful References

- Bullet list, link text `Microsoft Learn - <page title>` (or `Microsoft Support - ...` etc.).
- Every Microsoft Learn URL must end with `?wt.mc_id=DX-MVP-5003563`.
- Prefer 2–4 links directly relevant to the features used in the lab (the transcript often says which topics to link).

## Naming reference (Fabric Introduction workshop)

Items created in earlier labs, for cross-referencing:

| Item | Name |
|---|---|
| Lakehouse / Warehouse (Lab 2) | Unique per learner, e.g. `LGB_Workshop_Lakehouse`, `LGB_Workshop_Warehouse` |
| Pipelines (Lab 3) | `Products_Pipeline`, `Customers_Pipeline`, `Orders_Pipeline` |
| Copy activities (Lab 3) | `Get Products JSON file`, `Customer JSON file`, `Order JSON file` |
| Lakehouse files (Lab 3) | `products.json`, `customers.json`, `orders.json` in **Files** |
| Notebook (Lab 4) | `Products_Silver_Notebook` |
| Dataflow (Lab 5) | `Orders Data flow` (query renamed `Orders`) |
| Silver tables | `products`, `orders`, `customers` in the `dbo` schema |
| Pipeline activities (Lab 6) | `Silver Products` (notebook), `Orders Silver Transformations` (dataflow) |
| Saved SQL query (Lab 7) | `Active Products` (lakehouse SQL endpoint) |
| Warehouse views (Lab 7) | `vw_customers`, `vw_products`, `vw_orders`, `vw_orderlines` in `dbo` |
| Warehouse tables (Lab 8) | `customers`, `orders`, `orderlines`, `products` in `dbo` |
| Pipeline activities (Lab 8) | `Customers Gold` (script), `Gold Orders` (copy data) |

Update this table when a new lab creates named items.
