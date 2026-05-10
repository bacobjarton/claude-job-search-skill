---
name: job-search
description: Automated job search digest across configurable tracks. Searches job boards, filters against your criteria, saves a structured digest, then builds tailored resume and cover letter documents for approved roles. Use this skill whenever the user wants to run a job search, find new job postings, generate a job digest, or build application materials.
---

# Job Search Digest Skill

This skill runs a structured job search across one or more role tracks, filters results against your criteria, saves a digest, and optionally builds tailored application materials (resume + cover letter) for the roles you approve.

---

## CONFIGURATION

Before running, fill in this section with your details. Everything below this block references these values.

```
YOUR_NAME:           [Your full name, e.g. "Jane Smith"]
YOUR_FOLDER_NAME:    [The name of your job search folder as mounted, e.g. "Job Search"]
TRACKER_FILE:        [Filename of your application tracker, e.g. "Job_Application_Tracker.xlsx"]
DIGEST_SUBFOLDER:    [Subfolder for digest files, e.g. "Job Search Digests"]
MATERIALS_SUBFOLDER: [Subfolder for resumes/cover letters, e.g. "Resumes_Cover Letters"]
TEMPLATES_SUBFOLDER: [Subfolder inside MATERIALS_SUBFOLDER for base templates, e.g. "_Templates"]

BACKGROUND_SUMMARY:
  [2-4 sentences describing your professional background, key credentials, and standout metrics.
   This is used to evaluate role fit and write tailored materials.
   Example: "10+ years in enterprise B2B SaaS post-sale and management consulting.
   Managed a $2M+ ARR portfolio with 95%+ GRR. Strong background in AI workflow building.
   Currently completing an Executive MBA."]

TRACKS:
  [List your search tracks with target roles and sample queries. See Track Template below.]

HARD_FILTERS:
  salary_minimum:     [e.g. "$120,000 base"]
  remote_requirement: [e.g. "Fully Remote US" or "Remote or San Diego hybrid"]
  level:              [e.g. "IC or Senior IC only - no Director, VP, or people managers"]
  company_stage:      [e.g. "Series B with $50M+ raised, Series C+, or publicly traded. 150+ employees."]
  fit_anchors:        [e.g. "Must leverage at least one of: enterprise SaaS post-sale, management consulting, AI workflows"]
  exclusions:         [e.g. "Niche domains: clinical healthcare, real estate, pure GRC"]

DIFFERENTIATORS:
  [Optional. List any standout credentials that make you more competitive for specific role types.
   Example: "Active TS/SCI clearance - flag any federal or defense-adjacent roles where this adds value."]
```

---

## Track Template

For each track, define:
```
Track Name: [e.g. "CS/AM" or "Consulting/Strategy" or "AI/Product"]
Target Roles: [list of role titles to search for]
Sample Queries: [3-5 sample search strings to run across job boards]
Target Companies: [optional - specific company types or named companies to prioritize]
Notes: [optional - anything specific to this track]
```

---

## Step 0: Find the Workspace and Scripts

Find the job search folder mount path:
```bash
find /sessions -maxdepth 3 -type d -name "YOUR_FOLDER_NAME" 2>/dev/null | head -1
```
Use this as `JOB_SEARCH_DIR` for all file operations.

Find the DOCX skill scripts (used in Step 8):
```bash
find /sessions -path "*/.claude/skills/docx" -type d 2>/dev/null | head -1
```
Use this as `DOCX_SKILL`. Scripts live at `$DOCX_SKILL/scripts/office/`.

---

## Step 1: Check the Application Tracker

Read `{JOB_SEARCH_DIR}/{TRACKER_FILE}` and note all companies already tracked. Do not surface roles at companies already in the tracker unless the role is meaningfully different from what is logged.

Also check for an exclusion memory file:
```bash
find /sessions -path "*/spaces/*/memory/project_job_search_exclusions.md" 2>/dev/null | head -1
```
If found, read it and exclude any companies or roles listed there.

---

## Step 2: Search for New Roles

Run searches for each track defined in CONFIGURATION. Use the sample queries as a starting point, but also try variations. Search across: LinkedIn, Greenhouse, Lever, Ashby, Workday, Indeed, Remotive, Himalayas, and direct company ATS pages. Focus on roles posted in the last 7 days.

For each track, run at least 4-5 distinct queries to ensure broad coverage. Do not stop after the first result set.

---

## Step 3: Filter Roles

Apply the HARD_FILTERS from CONFIGURATION. A role must pass ALL filters to qualify:

**Salary:** Apply `salary_minimum`. If not explicitly listed, estimate from Glassdoor, Levels.fyi, Blind, or 2+ independent comp sources. If multiple sources consistently confirm the range, count as a pass. If genuinely unresolvable, flag as EDGE CASE. OTE alone does not count unless the split is 70/30 or better and OTE is at least 33% above your minimum.

**Remote:** Apply `remote_requirement`. Ambiguous listings (e.g. "flexible" or unspecified location) are EDGE CASEs.

**Level:** Apply `level`. Skip roles that fall outside the target level band.

**Company:** Apply `company_stage`. Also apply `exclusions` for niche domain mismatches.

**Fit:** The role must plausibly leverage at least one of the `fit_anchors`. Use your background summary to assess this honestly.

---

## Step 4: Verify Each Qualifying Role

For each role that passes filters, confirm it is currently open using 2+ independent sources (the company careers page + at least one job board). Note which sources confirmed it.

---

## Step 5: Extract JD Details

For each verified qualifying role, extract:
- Track name
- Role type and primary function
- Customer or stakeholder focus
- Key responsibilities (top 3-5)
- Required tools, platforms, or domain knowledge
- Why this role fits you specifically (connect to your background summary and differentiators)
- JD keywords and phrases to weave into tailored materials

---

## Step 6: Evaluate Backlog

Check the most recent digest in `{JOB_SEARCH_DIR}/{DIGEST_SUBFOLDER}/` for any roles flagged as PENDING VERIFICATION or EDGE CASE. Evaluate whether they now have enough information for a pass/fail decision. Note the outcome.

---

## Step 7: Generate the Digest

Save a digest to `{JOB_SEARCH_DIR}/{DIGEST_SUBFOLDER}/Job_Digest_YYYY-MM-DD.md`.

Format:

```
# Job Search Digest - [DATE]

## Summary
- New qualifying roles: [N]
- Edge cases flagged: [N]
- Roles researched and excluded: [N]
- Backlog evaluated: [N]
- Tracks covered: [list your track names]

---

## New Roles

### [Role Title] - [Company] [TRACK: ...]

**Status:** QUALIFIES / EDGE CASE - [reason if edge case]
**Apply link:** [URL]
**Confirmed on:** [source 1], [source 2]
**Salary:** [base range and source]
**Company:** [stage, headcount, brief description]
**Remote:** [confirmed remote details]
**Role type:** [specific function]
**Key responsibilities:** [3-5 bullets]
**Why it fits you:** [1-2 sentences connecting to your background]
**JD keywords:** [comma-separated list]
**Flags or caveats:** [anything to know before applying]

---

## Backlog Evaluation
[Outcomes of any pending edge cases from prior digest]

---

## Exclusion Log
| Role | Company | Track | Reason |
|------|---------|-------|--------|
...

---

## Notes
[Market observations, pipeline notes, timing]
```

If there are 0 qualifying roles, save the digest with the exclusion log and notes, then stop - skip Steps 7.5 and 8.

---

## Step 7.5: Approval Gate

After saving the digest, pause and ask the user which roles to build materials for. This gives them a chance to verify each listing is still active before committing to document creation.

Use `AskUserQuestion` with `multiSelect: true`. Build options dynamically from qualifying roles:

- **Question:** "The digest is saved. Verify each listing is still active, then select which ones to build application materials for."
- **One option per qualifying role:** label = "[Company] - [Short Role Title]", description = "[Track] | [Apply link] | [Salary range]"
- **Always include:** label = "Skip all - I'll review the digest first", description = "No materials will be built this run."

If there are more than 3 qualifying roles, split into sequential calls grouping 3 roles each, with a "Skip remaining" option in each batch.

Only proceed to Step 8 for selected roles. If the user skips, append a note to the digest and stop.

---

## Step 8: Build Application Materials

For each approved role, build a tailored resume and cover letter. Work sequentially, one company at a time.

### 8a. Skip check
If `{JOB_SEARCH_DIR}/{MATERIALS_SUBFOLDER}/[Company]/` already contains a resume .docx, skip - materials already exist.

### 8b. Select base files by track

For each track, look for a master template first, then fall back to any existing resume/cover letter for that track:

```
Primary:  {JOB_SEARCH_DIR}/{MATERIALS_SUBFOLDER}/{TEMPLATES_SUBFOLDER}/[Track]/MASTER_Resume_[Track].docx
Fallback: [any existing .docx resume for this track in the materials folder]
```

Apply the same logic for cover letters. If no base file exists for a track, note it and skip rather than failing silently.

### 8c. Create output folder
```bash
mkdir -p "{JOB_SEARCH_DIR}/{MATERIALS_SUBFOLDER}/[Company]/"
```
Use the company name as it appears in the digest. Replace path-invalid characters with spaces.

### 8d. Extract base document content
```bash
pandoc [base_resume.docx] -o /tmp/[company]_resume_content.md
pandoc [base_cover_letter.docx] -o /tmp/[company]_cl_content.md
```
Read these to understand the document structure before editing.

### 8e. Unpack both base documents
```bash
python $DOCX_SKILL/scripts/office/unpack.py [base_resume.docx] /tmp/[company]_resume_unpacked/
python $DOCX_SKILL/scripts/office/unpack.py [base_cover_letter.docx] /tmp/[company]_cl_unpacked/
```

### 8f. Edit the resume XML
Edit `/tmp/[company]_resume_unpacked/word/document.xml` using the Edit tool (not a Python script). Make only these targeted changes:

1. **Professional summary:** Rewrite to 3-4 sentences connecting your background directly to this role. Lead with the most relevant angle for the track. Weave in JD keywords from Step 5.
2. **Target role label or headline (if present near the top):** Update to match the job title.

Do NOT modify work history bullets, education, contact info, skills lists, or anything else. Keep edits surgical.

### 8g. Edit the cover letter XML
Edit `/tmp/[company]_cl_unpacked/word/document.xml` using the Edit tool. Make only these targeted changes:

1. **Company and role references:** Replace any prior company names or role titles with the current company and role.
2. **Core "fit" paragraph** (typically the second or third paragraph): Rewrite using the "Why it fits you" reasoning and key responsibilities from the digest. Be specific - name the company, reference something real about them.
3. **Opening and closing lines:** Update role/company references, preserve structure.

Cover letter rules:
- Never use long dashes (--). Use commas, hyphens, or colons instead.
- Keep to one page worth of content.
- Do not invent metrics, titles, or experience not in your actual background.
- Avoid filler phrases ("I am excited to apply", "I believe I would be a great fit").

### 8h. Pack and validate
```bash
python $DOCX_SKILL/scripts/office/pack.py /tmp/[company]_resume_unpacked/ \
  "{JOB_SEARCH_DIR}/{MATERIALS_SUBFOLDER}/[Company]/[YourName]_[Company]_Resume.docx" \
  --original [base_resume.docx]

python $DOCX_SKILL/scripts/office/pack.py /tmp/[company]_cl_unpacked/ \
  "{JOB_SEARCH_DIR}/{MATERIALS_SUBFOLDER}/[Company]/[YourName]_[Company]_CoverLetter.docx" \
  --original [base_cover_letter.docx]

python $DOCX_SKILL/scripts/office/validate.py \
  "{JOB_SEARCH_DIR}/{MATERIALS_SUBFOLDER}/[Company]/[YourName]_[Company]_Resume.docx"

python $DOCX_SKILL/scripts/office/validate.py \
  "{JOB_SEARCH_DIR}/{MATERIALS_SUBFOLDER}/[Company]/[YourName]_[Company]_CoverLetter.docx"
```

If validation fails, unpack the output, fix the XML error, and repack. Do not deliver an invalid file.

### 8i. Append materials status to the digest
```
---

## Materials Built

| Company | Role | Track | Resume | Cover Letter |
|---------|------|-------|--------|--------------|
| [Company] | [Role Title] | [Track] | [YourName]_[Company]_Resume.docx | [YourName]_[Company]_CoverLetter.docx |
```

Note any companies where materials failed to build, with the reason, so the user can handle manually.

---

## Dependencies

**Required for Steps 1-7 (digest):** Claude Cowork with web search access and a connected workspace folder.

**Required for Step 8 (document creation):** The Anthropic `docx` skill must be installed in Claude Cowork. This skill provides the `unpack.py`, `pack.py`, and `validate.py` scripts used to edit Word documents without corrupting them. If the docx skill is not installed, Step 8 cannot run. The digest will still be saved and a note will be appended so you can build materials manually later.

To install the docx skill: open Claude Cowork, go to Skills, and install the `docx` skill before running this skill for the first time.

---

## Global Rules

- Never use long dashes (--) in the digest or in any document content. Use commas, hyphens, or colons.
- If 0 qualifying roles: save the digest and stop. Skip Steps 7.5 and 8.
- Do not re-surface roles already in the tracker or exclusion list.
- Tag every role with its track name.
- Keep resume edits minimal and surgical. Do not rewrite the full document.
- Do not invent experience, metrics, or credentials not in the user's actual background.
- If `DOCX_SKILL` path cannot be found: skip Step 8, add a note to the digest: "Materials not built - docx skills not installed. Install the docx skill in Cowork and re-run, or build materials manually."
- If a base file for a track does not exist (no template, no fallback): note it and skip that company rather than failing silently.
