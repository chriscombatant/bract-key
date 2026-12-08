# BractKey

**Trace botanical names to the material behind them.**

When a supplier renames an ingredient, a contract manufacturer has to decide whether to keep the existing material ID or create another. A translated name might describe exactly what the manufacturer already buys. A familiar name might hide a switch from root powder to leaf extract. If those records are merged, someone consulting the catalogue later may pull the wrong specification or lab report.

BractKey is seeking design partners for a global botanical ingredient identity API. Our starting point is a decision that a material data manager can check against the original record. A scientist can use that same record to ask whether a paper describes the material under review.

## The products

**Botanical Identity API.** We plan to map names from suppliers, labs and scientific literature to stable, canonical ingredient IDs. For a batch of records, the API would propose candidates across languages and compare the documented species, plant part, preparation and specification. Equivalent records would share an ID. A documented difference would keep related materials separate. Missing details would go to a reviewer, who could see the original wording and record a reason. Versioned decisions would let a customer trace a changed match back to its source while keeping its own item codes.

**Natural-Product Evidence Review Agent.** For a defined review question, the agent would assemble a table linking each research claim to the tested material, assay system, measured result and source passage. A reviewer could open the passage and see when several citations refer to the same experiment. An expert would decide whether the evidence supports or contradicts the claim for the customer's material, or whether a mismatch or missing detail limits its use. The table would retain that reasoning for the next review.

## Why now and how we would charge

Multilingual models can propose matches across English, Chinese and scientific names, and extract the fields a reviewer needs from licensed documents. The pilot will test whether staff can spend less time finding records while still catching the differences that matter.

For manufacturers and extract suppliers, we would test an annual ingredient-data subscription with usage-based API fees. Laboratory information management system (LIMS) and formulation software vendors could license the API for use inside their products. For evidence review, we would offer a project fee for a defined question or annual seats for teams that revisit a portfolio as new papers arrive.

## The first 90 days

- **Days 1–30.** Seek a supplement contract manufacturer and an extract supplier with different catalogues. Have two experts independently label sample pairs, including ambiguous cases, and retain disagreements. Reserve a whole supplier catalogue for blind testing. For evidence review, choose one ingredient family and one completed review using authorized English and Chinese sources. Keep papers describing the same experiment together when setting aside test material.
- **Days 31–60.** On unseen records, compare the batch API with the partner's dictionary and fuzzy-name matching. Aim to validate at least 98% correctness among automatically accepted matches while resolving at least 50% of all test records automatically. Report serious false merges separately, with counts and denominators. For evidence review, have experts compare manual search, general document Q&A and agent-assisted reviews on the same sources with output origins hidden. Check passage support, missed contrary evidence, material mismatches and review time.
- **Days 61–90.** Repeat the identity test on a second partner's unseen catalogue. Test whether review minutes per hundred records fall by at least 30% against that partner's baseline, and whether a software vendor can import results using the API documentation. Seek a paid pilot. For evidence review, repeat the comparison on an unseen material and introduce a later paper. Ask the expert whether it warrants reopening the review and the budget owner whether ongoing monitoring is worth buying.

These are proposed tests and targets. Frequent cross-part or cross-specification merges would narrow the scope of automatic matching. Demand for a single evidence report would support project pricing while leaving annual demand open.

## Design partners

We are looking for a material data manager with a supplier catalogue they can share for testing, a LIMS or formulation product owner with an import workflow, or a botanical-drug biotech, ingredient supplier or scientific or regulatory affairs team with a completed review to revisit. A useful first conversation starts with one disputed match or one paper whose relevance an expert had to decide.

## 中文摘要

BractKey 拟先开发植物原料身份解析 API。供应商目录、实验室记录和文献中的异名可以指向同一原料。物种、部位或规格有差异时，应保留独立编号。第二项产品把研究主张与受试材料、实验体系和原文段落对应起来，由专家判断证据能否用于客户的原料。未来九十天拟招募设计合作伙伴，用预留目录和文献开展盲测，验证误并风险、复核工时和付费意愿。
