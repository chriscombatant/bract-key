# BractKey

## Hero

**Trace botanical names to the material behind them.**

We’re developing an API that maps supplier, lab and literature names to traceable ingredient IDs. Different names can share an ID when the species, plant part and specification agree.

[Become a design partner](#) · [See how it works](#how-it-works)

## Problem

**Would you file both entries under the same ingredient?**

A translated name can make a familiar material look new. A supplier can also keep the old name after changing the specification. Whoever imports the catalogue needs a way to tell those cases apart and leave a reason the next person can check.

## How it works

1. **Bring the original record.** Start with the name as written, the source, and any species, part, preparation or specification the source provides.
2. **Compare candidate materials.** Look up common names, translations and scientific names. Check the details that would make two entries distinct.
3. **Record the decision.** Return a canonical ID for a supported match. Keep documented differences separate. Flag missing details for expert review and retain the source and reason with each decision.

**Illustrative example — a catalogue entry called “mint”**

| What the accompanying specification says | Illustrative canonical ID |
| --- | --- |
| Peppermint, dried leaf, cut and sifted | `mint-A` |
| Spearmint, dried leaf, cut and sifted | `mint-B` |
| Peppermint, dried stem, cut and sifted | `mint-C` |
| Peppermint, dried leaf, finely milled | `mint-D` |

A lab record labelled “mint” with the same specification as the first row would map to `mint-A`. A record containing only “mint” would stay unresolved until the reviewer gets more detail.

## Two products

**Botanical Identity API**  
Our first product is designed for catalogue imports and record reconciliation. A batch response would connect each accepted name to a material ID and show which source details support the match. Reviewers could see what changed when a decision is revised.

**Natural-Product Evidence Review Agent**  
Which material did the authors actually test? The planned agent would link each claim to the tested material, assay system, measured result and source passage. Your expert would judge whether the finding applies to your material and record why.

## Who it’s for

- **Supplement contract manufacturers and botanical extract suppliers** reconciling supplier item codes with internal ingredient records.
- **Laboratory information management system (LIMS) and formulation software vendors** bringing those identity decisions into the tools their customers use.
- **Botanical-drug biotechs, ingredient suppliers and scientific or regulatory affairs teams** deciding which studies belong in a material review.

## Why now

**A closer read across languages.**

Multilingual search can surface candidate names and relevant passages for inspection. A material specialist can then focus on the decisive detail, such as which part of the plant a supplier processed or a researcher tested.

## Design partners

**Bring a catalogue or a review question.**

We’re looking for teams with records they can share and an expert who knows the material. We’d like to run a blind comparison with your current workflow and examine the disagreements together.

[Become a design partner](#)

## Footer

BractKey  
Early-stage. Provisional name. Not yet launched.
