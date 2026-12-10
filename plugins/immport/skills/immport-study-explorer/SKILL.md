---
name: immport-study-explorer
description: Read this before the first ImmPort MCP search_studies or search_subjects call. It has the filter rules that decide between 0 results and the right ones (full stored disease names, short terms, age filters). Find, compare and assess ImmPort immunology studies (SDY accessions). Use when the user asks to find ImmPort studies on a topic (a disease such as RA or lupus, a vaccine, a pathogen, an assay, a population such as female or older subjects), compare several studies, check what data a study has, see when a study was released or updated, or pick the best study for an analysis. Not for analysing downloaded Tab.zip files; use immport-tab-analysis for that.
---

# Explore and compare ImmPort studies

ImmPort holds immunology studies from NIAID-funded research. Each study has an accession like
`SDY180`. These steps use the ImmPort MCP server's tools; they are the same whether the server is
the hosted connector (mcp.immport.org) or `uvx immport-mcp`.

## Workflow

1. **Find candidate studies.** Use `search_studies` and always set `source_fields` to just what
   you need, because full documents are very large. The response has `total` (all matches),
   `returned`, `studies` and `facets`; if `total` is more than the page size, page with
   `from_record`.
   Useful fields: `study_accession`, `brief_title`, `condition_or_disease`, `research_focus`,
   `actual_enrollment`, `assay_method_count`, `gender`, `pubmed`, `minimum_age`, `maximum_age`,
   `species`. The `immport://search-fields` resource lists them all.

   Search rules that matter (they decide whether you get 0 results or the right ones):
   - **Keep `term` to one or two keywords.** Every word must match, so a phrase like
     "influenza vaccine older adults" returns 0. Express sex, age, assays and disease with filters
     instead of putting them in `term`.
   - **For a disease, use the `condition_or_disease` filter, not `term`.** `term` matches anywhere
     in the study (e.g. "rheumatoid arthritis" as a term finds 47 studies, including juvenile
     arthritis and MS studies; as a condition filter it finds the 18 RA studies).
   - **Filter values must be the full stored value; case doesn't matter.** `"Rheumatoid Arthritis"`
     and `"rheumatoid arthritis"` both work, but part of a name matches nothing (`"arthritis"`
     alone returns 0). If unsure, get the exact values first from a broad search with
     `facets=["condition_or_disease"]` (or `"gender"`, `"assay_method"`, `"age"`), or from
     `lookup_controlled_vocabulary`.
   - **A filtered search that returns 0 is a clue, not an answer.** Read the `hint` and
     `suggestions` it returns, check the spelling of each filter value, and drop one filter at a
     time before telling the user nothing exists.
   - **Age:** `min_age` is currently not applied by the search API. Use `age_range` with a facet
     bucket such as `"60 - 69"` (it matches studies whose age range overlaps it), or filter on
     `minimum_age`/`maximum_age` yourself (they are strings, sometimes blank like `"    .00"`).
   - Facet counts and filtered totals can differ; report the `total` of the filtered search.
   - Tell the user the term and filters you used and the total, so they can repeat the search.

2. **See what data each study has, for all candidates in one call.**
   `get_study_data_availability(study_accession="SDY180,SDY212,SDY269")` returns per-table record
   counts for up to 20 studies. Use them to decide what to fetch:
   - `hai_result`, `elisa_result`, `mbaa_result`, `fcs_analyzed_result`, … > 0 → that assay is
     worth fetching (`get_assay_results`)
   - `subject` gives the cohort size; `lab_test` and `assessment_component` hold clinical data
   - a count of 0 means not parsed into the database, not necessarily absent: check the study's
     files (`get_study_files(action="manifest")`) before saying the data doesn't exist
   - a study can come back with an `error` entry (e.g. no release file); report it and carry on
     with the others
   - `get_assay_results` time filters (`study_time_collected*`) may not be applied; check the
     `studyTimeCollected` of the rows you get and filter them yourself if needed

3. **Compare with multi-study calls.** `get_study_data` takes up to 20 comma-separated studies
   for every resource, and every row carries `studyAccession`. Make one call per resource for all
   studies, and run independent calls in parallel:
   - `resource="summary"` (one entry per study): title, PI, description, design, enrollment
   - `resource="arm"`, `"planned_visits"`, `"conditions"`, `"experiments"`
   - `resource="demographic"` (one row per subject) for sex, age, race and ethnicity breakdowns.
     It's large; for more than a few hundred subjects per study, summarise rather than list.
   Never loop one call per study when a multi-study call does it.

4. **Release history when it matters.** `get_release_notes(study_accession="SDY180")` lists each
   release (`DR6` … `DR58`) with date, status (Initial or Updated) and notes;
   `version="latest"` gives only the study's most recent one. `get_release_notes(version="DR68")`
   describes a whole data release.

5. **Large or detailed data → Tab.zip.** If you need more than two resources for one study, or a
   table is large (e.g. `assessment_component` > 10,000, `fcs_analyzed_result`), get the study's
   Tab.zip instead of many API calls: `get_study_files(action="manifest",
   study_accession=..., file_type="release_file")`, find `_Tab.zip`, then
   `get_study_files(action="download", file_uuid=...)`. In a hosted chat, give the user the
   download link (the sandbox can't reach it); a coding agent on the user's computer can
   download it with curl when asked. Then use the immport-tab-analysis skill.

## Presenting results

- Put comparisons in one table: rows = studies, columns = what was asked (title, condition,
  subjects, arms, start date, key assays with counts, latest release).
- **Account for every result.** If the search returned 13 studies, show 13 or say how many you
  left out and why. Don't put a study that matched a filter under "not specified".
- Say which numbers come from counts of parsed records and which from the study description
  (e.g. planned vs. actual enrollment). **When they disagree, say so**: an arm described as
  "10 patients" whose biosamples come from 18 subjects is worth pointing out, not smoothing over.
- **Sizes:** convert `filesizeBytes` carefully (1 GB = 1,000,000,000 bytes; 11,661,769,072 bytes is
  11.7 GB, not TB) and give the byte count for anything large.
- Name each study by its accession and short title, and link it as
  `https://www.immport.org/shared/study/SDY180`.
- If the user's premise doesn't match the data (e.g. a study isn't about the condition they
  named), say so plainly.
- End with how to check the answer: the tool calls and filters used, so the user can verify it.

## Access

Searching, controlled vocabularies and the data model need no login. Study data, assay results,
files and release notes need ImmPort access: the connector's sign-in, or `IMMPORT_API_KEY` for the
command-line server (keys from https://www.immport.org/auth/api/keys, valid 30 days). If a tool
says authentication is missing or expired, tell the user how to fix it instead of retrying.
