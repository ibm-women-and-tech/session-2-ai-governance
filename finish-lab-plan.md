# Finish Lab Plan — AI Risk & Compliance Bootcamp

## Top-Level Overview

**Scope (confirmed):** lab content only. The site/deployment is out of scope. No `instructor-prep.md` will be created, and every mention of it has been removed from the repo (archive files, [`lab-review-plan.md`](lab-review-plan.md), [`site/consolidate-steps-plan.md`](site/consolidate-steps-plan.md)).

**What is already done** (verified against the current files): four-step structure in [`README.md`](README.md) and [`guides-directory.md`](guides-directory.md); `lab/0-…` to `lab/4-…`; [`mitigating-incidents.md`](lab/4-incident-management/mitigating-incidents.md) already has the Instructor Setup note, "Your Assignment" box, Issue fallback and Appendix. [`README.md`](README.md) and Step 4 need no further structural change now that the instructor prep guide is dropped.

**What remains:**
1. Participant guide does not cover the UI differences recorded in [`site/notes.md`](site/notes.md) for `Techcorp`, Technical Owner and Use Case Type.
2. Appendix files still contain internal `github.ibm.com` links/images and some typos.

Approach: follow the callout pattern already used in [`usecase-creation-model-owner.md`](lab/1-use-case-creation/usecase-creation-model-owner.md:109) (`> [!NOTE]` for "in some environments…"), so the guide works in both the old and the newer Governance Console UI.

---

## Sub-Task 1 — Cover UI differences in the Use Case creation guide

**Intent:** Participants on the newer environment can complete Step 1 without getting blocked by a missing `Techcorp` entity or missing fields.

**Expected Outcomes:**
- A participant who cannot find `Techcorp` knows how to create it before creating the Use Case.
- A participant who does not see **Use Case Type** or **Technical Owner** knows it is fine to skip them.
- Existing "Submit for Risk Assessment" and "My Tasks" notes stay as they are.

**Todo List:**
1. In Step 3 (field table), add a `> [!NOTE]` after the table: if `Techcorp` is not available as Primary Business Entity, create it first via **Organization → Business Entity** (from [`site/notes.md`](site/notes.md)), then return to the form. Write this as a short numbered step-by-step (open the menu, go to Organization → Business Entity, create `Techcorp`, save, return to the Use Case form) rather than a single sentence. Only the navigation path is documented in `site/notes.md`; the exact button labels need confirming in the environment, and no screenshot exists for it.
2. In the same note, say **Use Case Type = AI** may not be shown; if absent, continue without it.
3. In Step 5, add a `> [!NOTE]` that **Technical Owner** may not be shown on the Use Case page; if absent, skip and continue.
4. Align the "Example Use Case Summary" table (Use Case Type and Technical Owner rows) with those notes, e.g. mark the rows "if shown".
5. Check [`risk-review-rco.md`](lab/1-use-case-creation/risk-review-rco.md) for the same assumptions and add the same wording only if it requires those fields.
6. Carried over from [`lab-review-plan.md`](lab-review-plan.md) sub-task 3: the EU AI Act mandates section (lines 212–222) has no step heading, so participants may read it as optional. Add a numbered heading (e.g. "### 9. Associate the EU AI Act Mandate") above it.

**Relevant Context:**
- [`lab/1-use-case-creation/usecase-creation-model-owner.md`](lab/1-use-case-creation/usecase-creation-model-owner.md) lines 57–58 (field table), 76–83 (Step 5), 101–105 (summary table), 109–110 (existing NOTE pattern)
- [`site/notes.md`](site/notes.md)

**Status:** [x] done

---

## Sub-Task 2 — Remove internal `github.ibm.com` references from appendix

**Intent:** Participants outside IBM's internal GitHub cannot load these images or links; remove or replace them.

**Expected Outcomes:**
- No `github.ibm.com` URL remains under `lab/`.
- The surrounding steps still read coherently without the removed images.

**Todo List:**
1. [`model-validation.md`](lab/3-ai-lifecycle/appendix/validator/model-validation.md) lines 13, 16, 19, 22: four `github.ibm.com/user-attachments` images. Check whether equivalent images exist in `lab/3-ai-lifecycle/appendix/validator/assets/`; if so, point to them, otherwise remove the image lines and keep the text steps.
2. [`model-deployment.md`](lab/3-ai-lifecycle/appendix/deployer/model-deployment.md) line 268: internal "Steps for creating Deployment Space" link. Remove it, or replace with a pointer to content already in the guide.

**Relevant Context:** both files above; confirm with `grep github.ibm.com lab/` afterwards.

**Status:** [x] done

---

## Sub-Task 3 — Typo and terminology pass on appendix task guides

**Intent:** Fix the leftover spelling and terminology issues from [`lab-review-plan.md`](lab-review-plan.md) sub-task 8 that are still present.

**Expected Outcomes:** the listed typos are gone; wording matches the rest of the lab ("Use Case", not "UseCase").

**Todo List:**
1. [`model-validator-tasks.md`](lab/3-ai-lifecycle/appendix/validator/model-validator-tasks.md): "Assessement" (lines 143, 145), "independantly" and "conjuntion" (line 147), and "UseCase" → "Use Case" (lines 31, 46, 48, 51, 102, 103, 113, 139, 142, 143, 145, 157, 158).
2. [`model-developer-tasks.md`](lab/3-ai-lifecycle/appendix/developer/model-developer-tasks.md): "fulfill there requirements" → "fulfil these requirements" (line 44, keeping the British spelling used elsewhere), and "UseCase" → "Use Case" (lines 44, 107).
3. [`integrating-external-evals.md`](lab/4-incident-management/appendix/integrating-external-evals.md) line 9: "UseCase Metrics" image alt → "Use Case Metrics".
4. Correct the spelling in the "Start Use Case Development and Validation process" action label (developer tasks line 32).
5. Rename `model-developement.md` → `model-development.md` and `developement-model0.png` → `development-model0.png`, and update every link and the `site/` route references.

**Relevant Context:** files above. Core lab files ([`risk-endorsement-bul.md`](lab/2-risk-compliance-review/risk-endorsement-bul.md:45) alt text) only have a "UseCase" in an image alt; fix it in the same pass.

**Status:** [x] done

---

## Sub-Task 4 — Final check

**Intent:** Confirm nothing was missed or broken.

**Todo List:**
1. `grep` under the repo (excluding `node_modules`, `_archive`) for `instructor-prep`, `github.ibm.com`, `TOBERESOLVED`, `UseCase\b` and confirm no matches outside intended exceptions.
2. Confirm the relative links in each edited file still resolve.

**Status:** [x] done
