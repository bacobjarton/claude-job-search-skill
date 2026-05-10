# job-search skill for Claude Cowork

A Claude Cowork scheduled skill that automates multi-track job searching, filters results against your criteria, generates a structured digest, and builds tailored resume and cover letter documents for roles you approve.

## What it does

1. Reads your application tracker to avoid re-surfacing roles you've already logged
2. Searches LinkedIn, Greenhouse, Lever, Ashby, Workday, Indeed, Remotive, Himalayas, and company ATS pages across your configured tracks
3. Filters every result against your salary, remote, level, company stage, and fit criteria
4. Verifies qualifying roles on 2+ sources
5. Saves a structured markdown digest
6. Pauses and asks which roles you want materials for
7. Builds a tailored resume and cover letter for each approved role using your base templates

## Requirements

- Claude Cowork (desktop app) with a connected workspace folder
- The `docx` skill installed (for Step 8 document creation)
- A base resume and cover letter per track to use as templates
- A job application tracker spreadsheet (.xlsx)

## Setup

1. Copy `SKILL.md` into your Claude scheduled tasks folder, or install it as a skill in Cowork
2. Open `SKILL.md` and fill in the `## CONFIGURATION` block at the top:
   - Your name and folder paths
   - Your background summary (2-4 sentences)
   - Your search tracks with target roles and sample queries
   - Your hard filters (salary, remote, level, company stage)
   - Any differentiators (clearances, certifications, etc.)
3. Place your base resume and cover letter templates in the templates subfolder, organized by track
4. Run the skill manually first to confirm paths resolve correctly

## File structure expected

```
Your Job Search Folder/
- Job_Application_Tracker.xlsx        # tracks companies you've applied to
- Job Search Digests/                 # digests are saved here
- Resumes_Cover Letters/
  - _Templates/
    - [Track Name]/
      - MASTER_Resume_[Track].docx
      - MASTER_CoverLetter_[Track].docx
  - [Company Name]/                   # created per application
      - YourName_Company_Resume.docx
      - YourName_Company_CoverLetter.docx
```

## Tracks

The skill supports any number of tracks. Each track needs:
- A name (used to label every role in the digest)
- Target role titles to search for
- Sample search queries
- Optionally: target companies or company types

## Filters

All filters are configurable in the CONFIGURATION block. The skill enforces:
- Minimum base salary (not OTE)
- Remote or geographic requirements
- Seniority level (e.g. IC only, no Director+)
- Company stage and size
- Role fit against your background anchors
- Domain exclusions

## Digest format

Each run produces `Job_Digest_YYYY-MM-DD.md` with:
- Summary counts
- Full details per qualifying role (salary, remote status, fit rationale, JD keywords)
- Backlog evaluation of prior edge cases
- Exclusion log of researched-but-rejected roles
- Materials built table (if Step 8 ran)

## Notes

- The skill uses an approval gate before building any documents, so you can verify listings are still active before committing
- Exclusions persist via a memory file and are respected across runs
- If the docx skill is not found, the digest is still saved and you are notified to build materials manually
