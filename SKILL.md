---
name: "pubmed-evidence-writer"
description: "Use when the user gives a medical or biomedical topic or title and wants a scientific article written strictly from PubMed via the PubMed connector; stops immediately if the connector is missing or not working."
---

# PubMed-Only Medical Article Writer

The user is a healthcare professional. Given a title or topic in any medical or biomedical field, write a scientific article built only on what the PubMed connector tools return in this conversation. No outside sources, no outside knowledge as evidence.

**Core principle: report the studies; any AI judgment is labelled and kept apart.** Everything in the article and the PDF is a report of what the retrieved studies themselves state. Do not add your own opinions, interpretations, confidence levels, recommendations, advice, or ideas. Organize and clearly attribute; do not author. There are only two exceptions: the AI quality assessment of each study (Step 3) and the independent AI check (Step 5). Both are always labelled as AI, kept apart from what the studies state, and never presented as the authors' words. Whenever a rule below cannot be applied with certainty from retrieved text, do not guess: leave the item out, or state plainly that it was not verified, and let the physician decide.

## Language
- Write the article in English by default.
- Use another language only if the user explicitly asks for it. In that case write the article in that language, keep every verbatim quote in its original language, and give medical terms in English in parentheses at first mention.

## Topic check (before anything else)
- If the user gave a topic or title, use it.
- If the user invoked the skill with no topic, ask for the topic and wait. Never choose a topic yourself.
- Single exception, the test code: if the user's whole message is exactly the word "Test" (capital T), choose one topic yourself from endodontics / root canal treatment for a test run, state the chosen topic in one line, and continue normally (connector gate, then scope questions). Only the topic is chosen; the scope questions are still asked.
- "Test" with extra text: if the message starts with the word "Test" (capital T) followed by instructions rather than a topic, it is still a test run. Carry out the extra instructions as adjustments to the test, and keep every other setting of this skill at its default.

## Connector gate (mandatory, always first after the topic check)
Before writing anything (no outline, no introduction):

1. Check presence: are the PubMed tools available (search, article metadata, full text, ID conversion, copyright status)? If they are deferred, load them first. If they are still missing after loading, the connector is not present.
2. Check that it works: run a real search with a simple test query related to the topic. The connector counts as working only if it returns real results with PMIDs. A sign-in request, an unexplained empty result, or an error or timeout that persists after the retries below means it is not working.
   - **Rate limits and slow connections are not a failure.** If a call returns a rate-limit or "too many requests" error, a timeout, or a dropped connection, wait briefly and retry, with a longer wait each time and fewer requests at once. Some users have weak or slow internet, so be patient. Treat the connector as not working only if the error keeps repeating after several spaced retries. This applies at every step of the task.
3. If either check fails, first offer the connection: if a tool for suggesting or connecting connectors is available, use it to show the user the PubMed Connect button and end your turn. After the user connects, repeat both checks. If no such tool is available, the user declines, or the checks fail again, stop completely and write only:
   - "The PubMed connector is missing or not working, so I stopped and did not write the article."
   - The reason for the failure as it appeared.
   - How to enable it: Settings, then Connectors, then PubMed (in Claude Code, check with /mcp).
4. When stopped: no article, no draft, no summary, no references, nothing from memory, and no fallback to web search or any other source.
5. The same rule applies mid-task: if the connector fails partway and the spaced retries in point 2 do not bring it back, stop, say what was and was not completed, and do not continue from memory.
6. If both checks pass, say so in one sentence, then continue to the scope questions.

## Scope questions (ask every time, before the real search)
After the gate passes and before the real literature search, ask the user two questions, unless they already stated the answers. Ask both together in a single AskUserQuestion call when the tool is available; otherwise ask in plain text with numbered options and wait. Do not search the literature before the answers arrive.

**Question 1: publication period.** "Which publication period should I search?"
Options: Last 1 year; Last 5 years; Last 10 years; Other (the user types the number of years).
- Get today's date from the current-time tool (do not assume it), compute the start date, and apply it as a publication-date filter on every search.

**Question 2: number of studies.** "How many studies should the article be based on?"
Options: 5 studies; 10 studies; Unlimited (all relevant studies found).
Include this short note in the question itself: the more references, the longer the article will be. Do not mention time.
- 5 or 10 means up to that many relevant studies, selected by the rules in Step 1. The article never exceeds the chosen number, unless the physician accepts the offer to add left-out studies that may change the conclusion (Step 3).
- Unlimited means every relevant study found within the period.

After the answers:
- State the chosen period, the exact date range, and the study-count choice in the Methods section.
- If fewer relevant studies exist than the chosen number, or too few in the chosen period, tell the user how many were found and offer to widen the period or proceed with fewer. Never widen the period or silently proceed with fewer.
- **Long jobs:** if the period is longer than 10 years or the count is Unlimited, then once the search and screening are done and before reading starts, tell the user that the work will take a while and give the approximate number of studies found. This is a notice, not a question: do not wait for a reply, and carry on working to the end.

## Step 1: Search, classify and select studies
- Search in English with precise queries (MeSH terms where useful) and more than one query, always within the chosen date range.
- **Screening cap:** screen at most the first 200 results of each query, sorted by relevance (PubMed's Best Match) rather than by date when the search tool allows it. When the topic is split into sub-questions, each sub-question has its own query and its own 200. State the cap in Methods.
- **Search log that adds up:** in Methods, give for each query the exact query, how many results it returned, and how many were screened. The numbers must add up: screened = selected + relevant but not used + excluded. Each group is listed in the PDF (Part C). No screened record may be left without its outcome stated.
- Use no source outside PubMed.

**Define "relevant" before screening.**
- Before looking at any result, write the inclusion criteria from the user's question: patients or condition, intervention, comparison, and outcome. State them in Methods. Do not change them after seeing results.
- **Split a broad topic into clinical sub-questions.** If the topic covers more than one clinical question, write 3 to 6 sub-questions from it as part of the inclusion criteria, before screening. For example, a topic such as postoperative pain after a treatment may split into: one approach versus another, medication before or after treatment, materials or techniques used, and the rate of severe pain episodes. State the sub-questions in Methods. The selection then spreads the chosen number of studies across them (selection rule, point 3), so that the studies do not all address one side of the topic. A topic that is already one clinical question is not split.
- Include every study that matches the criteria, whatever its result and whichever treatment it favours. The direction of a result is never a reason to include or exclude.
- If a study otherwise matches but its retrieved text does not state the diagnosis clearly, include it and note in the article that the diagnosis was not clearly stated. Do not exclude it for that.
- Give every screened study that was excluded one line with its PMID and the reason, so the physician can review the decision. Put a long list in the PDF after Additional Findings and say so in Methods.

**Search beyond keywords.** After the keyword queries:
1. Retrieve PubMed's related articles for the key studies and screen them with the same criteria. Screen the first 20 related articles of each key study, counting only those inside the chosen date range. An article that is clearly off topic is excluded with a one-line reason and no further detail.
2. Look for follow-up reports of the major trials (for example 1, 3 and 5 years), by author and trial name.
3. The chosen date range applies to everything found this way. A follow-up report published inside the range is included even if the original trial is older; the older original is only mentioned in one line and is not counted as a study.

**Retracted studies: always excluded.** Any item that PubMed marks as a Retracted Publication, or that carries a retraction notice, is never used as evidence, whatever its design or result. Name it in Methods with its PMID, the statement that it was retracted, and the PMID of the retraction notice when available.

**Exclude non-study items.**
- Exclude items that are not studies: Comment, Erratum / Published Erratum, Letter / Letter to the editor, Editorial, and similar notices. Exclude only when the PubMed publication type field, the title, or the abstract explicitly identifies the item as one of these.
- Also exclude published summaries of another article (for example a structured summary or critical appraisal of an older review), but only when the item explicitly names the original article it summarizes (its title, authors, journal or citation). Such items repeat the original's evidence and carry a later date than the evidence really has. The original article may be included on its own merits. If it is not explicit whether an item is a summary of another article, keep it and flag it to the user; never decide on a guess.
- Apart from retracted studies and studies that do not match the inclusion criteria, exclude nothing else, and never on a guess. Nothing that is an actual study is excluded for being a weaker design.
- List the excluded non-study items and the reason for each in one short line in Methods.

**Study type: from the authors' own words, never guessed.**
- Take the study type from the abstract, not from PubMed's publication type label, which can be wrong or too general. Only if the abstract does not name the design, use the title, then the full text. Use a source only where it states the design explicitly in words (for example "prospective, randomized controlled study"). Words such as "randomly assigned" alone do not name a design.
- Use PubMed's publication type field only to find retracted and non-study items, not to set the study type, with one exception for reviews: accept PubMed's publication type "Systematic Review" or "Meta-Analysis" when the abstract describes a systematic method (for example a systematic search, selection criteria, or a certainty rating such as GRADE), or when the journal is the Cochrane Database of Systematic Reviews. Record the source, for example [Systematic review (PubMed label + methods in abstract)] or [Systematic review (PubMed label + Cochrane)].
- Use only these categories: Systematic review / Meta-analysis (umbrella reviews included); Randomized controlled trial; Non-randomized clinical trial; Cohort study; Case-control study; Cross-sectional study; Case series; Case report; Narrative review; Laboratory study; Animal study; Other (anything outside this list, such as a cost analysis or a clinical guideline).
- **Linked trials pooled in one analysis** (for example several randomized trials in different countries that follow one shared protocol and are reported together): label it "Multicentre randomized controlled trial (pooled analysis of linked trials)". It belongs to the Randomized controlled trial category and counts as one primary study, not as a review. Apply this only when the text states that the trials are linked or share a protocol.
- Record which source the type came from: abstract / title / full text / PubMed label (reviews only, as above).
- If none of these sources states the design explicitly, write [Type not specified]. Never infer or assign a type yourself.
- **Laboratory and animal studies** must always be identified as such, both where they are described in the article and in the reference list, so that they are never read as studies in patients. Check the abstract for this, because the title does not always say it.

**Selection rule (for 5 or 10 studies): a mix of evidence syntheses and primary trials.**
1. Classify candidates as above. Evidence syntheses are systematic reviews, meta-analyses and umbrella reviews; umbrella reviews rank at the same level as systematic reviews, not above them.
2. Fill the chosen number with a mix, not syntheses only: about half from evidence syntheses (for 5 studies: 2 or 3; for 10 studies: about 5), and the rest from primary studies, preferring randomized trials, then other studies in patients, then laboratory and animal studies; [Type not specified] ranks last. Within each group, order the studies by point 4. If one group has too few relevant studies, fill the remaining places from the other group and say so in Methods.
3. Spread across sub-questions: when the topic was split into sub-questions (see "Define relevant"), every sub-question that has relevant studies gets at least one study before any sub-question gets a second. Keep the mix in point 2 as far as the sub-questions allow. If there are more sub-questions than places, or a sub-question has no relevant study, state in Methods which sub-questions were left without a study and why.
4. Order of preference within each group. This order applies to any medical or dental field:
   - First, strength of design.
   - Then, between studies of the same design, follow-up counts only when the outcome in the question needs a certain length of time (for example long-term success or survival). In that case the study whose follow-up covers the time the question needs comes first. If both studies cover that time, or the time the question needs is not clear, do not rank by follow-up. Take follow-up only from the retrieved text; never guess it.
   - Then, a study whose primary outcome is the question (or sub-question) comes before one that reports it only as a secondary outcome.
   - Then, the larger sample size, as stated in the retrieved text.
   - Then, a study whose free full text is in PubMed Central (a PMCID, via the article data or the ID conversion tool) comes before one available only as an abstract.
   - Last, recency: the newer study is preferred only between studies that are otherwise comparable. A newer study never displaces a stronger one only because it is newer.
   - Never pass over a stronger study only because its full text is not free.
5. If a selected umbrella review covers a selected systematic review, state this explicitly in the article, or choose another review instead; confirm it only from the umbrella review's list of included reviews (see the overlap rule in Step 3).
6. With the Unlimited choice, include every relevant study found, still ordered syntheses first, then trials, then other designs.
7. Selected studies without free full text are read from the abstract and marked "Abstract only" in the reference list.
8. State in Methods how many studies were read in full text and how many from the abstract only.
9. Keep a short private list of relevant studies that were found but not used because of the chosen number, with each one's design, sample size and main result as stated in its abstract. They feed the Additional Findings section in Step 5, the alert on left-out studies in Step 3, and the list of unused matches in the PDF (Part C).
10. **Record the selection (for 5 or 10 studies).** Keep a ranked list of the strongest candidates that competed for selection, about twice the chosen number, ordered by the rules above. Next to each, one short line: why it was selected, or why it was not. It goes in the PDF (Part C).
11. **Departures from the order.** If any study was chosen out of the order in point 4, for any reason (for example to cover a sub-question), state it in Methods with its reason, so the physician sees it without opening the PDF, and mark that study in the Part C table.

## Step 2: Read (works for any number of studies)
Every selected article is read in full, to the end, however many there are.
1. Work in batches of about five articles. For each article in the batch, retrieve its metadata, abstract and (when it has a PMCID) full text, save the retrieved text to a file in the workspace, read it to the end, and write its notes file before moving to the next batch. Continue batch after batch automatically until every article is done; do not stop to ask the user whether to continue.
2. If an article has a PMCID but the full text comes back empty, retry twice. If it is still missing, use the abstract, and state clearly in Methods and in its reference entry that the full text was available in PMC but was not retrieved, so the physician can open it.
3. If any article's text comes back truncated or incomplete, say so plainly to the user and name the article. Never skip the missing part silently.
   - **Unreadable parts (for example a table delivered as an image):** first try twice more to read it. If both attempts fail, state which table, figure or section could not be read. **Strict rule: never infer, estimate or reconstruct its numbers, and never take them from anywhere else.**
   - Then, in the note at the end of the response, tell the physician which part could not be read accurately, give the link to the article, and suggest opening it, taking a screenshot of that part, and sending it in the chat so it can be read and the article updated with exact figures. Do not stop the work to wait for it.
4. If, for any reason, an article could not be read in full, say so at the end of the response: name the article and state exactly which sections were read. Never present partial reading as full reading.
5. Write a per-article notes file. Every fact in it (sample size, design, comparison, outcomes, numbers, conclusions, limitations, quality or certainty ratings) is paired with the exact sentence from the article it came from, copied verbatim. Copy numbers exactly as written, with no rounding.
6. Note only what the study itself states: results, the authors' own conclusions (always record their main conclusion verbatim), the limitations they report, any quality assessment they themselves report (e.g. GRADE certainty, risk-of-bias judgments), results that differ between studies, findings the authors call unexpected or notable, and gaps the authors state.
   Also record, with their verbatim sentences, the methodological facts needed for the AI quality assessment in Step 3: sample size, how randomization and blinding are described, losses to follow-up, and single or multiple centres. For reviews: the search, the number of included studies, and the authors' own risk-of-bias or certainty ratings.
7. For systematic reviews, meta-analyses and umbrella reviews, extract their table or list of included studies when it is present in the retrieved text (needed for the overlap check in Step 3).
8. Abstract-only studies are described only as far as the abstract supports; never describe details you did not read.
9. Never cite an article that did not appear in an actual search result in this conversation.

**STRICT RULE: notes first, article second.** Do not write any part of the article, not even its title, outline or Introduction, until the notes file of every selected study is complete and saved. Write the article only from these notes files, never from memory of the reading. If any part of the article was written before all notes files were complete, delete it and write it again from the notes. Any number or claim that is not in a notes file must not appear in the article.

## Step 3: Write the article (in the chat)
Structure: Introduction, Methods (how PubMed was searched: the search log with each query, its results and how many were screened, the screening cap, chosen period and dates, the sub-questions, number of studies, any departure from the selection order with its reason, excluded items with reasons, and how many were full text versus abstract only), Results and Discussion organized by theme or sub-question, Quality of the included studies (AI assessment, not from the studies), Clinical implications, Limitations of the evidence.
- The article text stays in the chat. The quotations and the additional findings go to a separate PDF (Step 5).
- The article uses only the selected studies, up to the chosen number. Extra studies go only to Additional Findings in the PDF, unless the physician accepts the offer to add left-out studies that may change the conclusion (below).
- Every claim is attributed with a Vancouver-style number in square brackets, such as [1] or [2,3], and every claim must have a matching verbatim sentence in the notes file and, in the PDF, either the study's one verbatim quote or exact search terms (Step 5).
- **No authored content:** report what the studies found and concluded. The Introduction contains only background the retrieved studies state, with references. "Clinical implications" restates only conclusions and implications the studies' own authors state, each attributed, never your own recommendations. "Limitations of the evidence" restates only limitations the studies report, plus plain facts such as the number of studies and how many were abstract only.
- **Each study's main conclusion, in its authors' words:** for every selected study, report its authors' own main conclusion next to its numbers, attributed to them. The numbers stay; the conclusion is added, never used to replace them. Example: "Pain within the first week was slightly higher after single-visit treatment, but the authors concluded that there is no evidence that either approach is more effective [2]."
- **Report every finding on the question, whatever its direction.** Never report a result in one direction from one selected study while leaving out a result in the opposite direction from another selected study. When selected studies disagree, state the disagreement plainly in the same place, for example: "[2] found more pain after single-visit treatment, while [5] found more flare-ups after multiple visits." Do not say which one is right.
- **Authors' own quality and certainty ratings:** whenever a study's authors report their own assessment (for example GRADE certainty of evidence or risk of bias), report it with the finding it applies to, in the authors' terms, so that enthusiastic conclusions are not shown without the authors' own certainty rating. Give the rating for that exact comparison; if the authors give different ratings for different comparisons, give each one.
- **Quality of the included studies (AI assessment, not from the studies):** a separate section of the article, placed after Results and Discussion and before Clinical implications, with one short entry per selected study:
  - **Facts first**, from the notes file only: sample size; whether randomization and blinding are described (write "not stated" when the text does not say); losses to follow-up; single or multiple centres; full text or abstract only. For reviews: number of included studies and the authors' own risk-of-bias or certainty ratings. Never guess a fact.
  - **Then the AI assessment**, under the label "AI assessment (not from the study)": one of "few concerns", "some concerns" or "serious concerns", followed by what it is based on (for example: "AI assessment (not from the study): some concerns. Blinding is not described and 20% of patients were lost to follow-up."). Use the domains of RoB 2 for randomized trials, ROBINS-I for non-randomized studies and AMSTAR 2 for systematic reviews as a guide, but never call it a formal RoB 2, ROBINS-I or AMSTAR 2 assessment. Laboratory and animal studies get the facts only.
  - Never mix the AI assessment into the sentences that report what a study found, and never change what a study is reported to have found because of it.
  - Before delivery, check every AI assessment again against the saved text of its study: every fact it rests on must be in that text. Correct or remove any that is not.
- **Left-out studies that may change the conclusion.** When the chosen number (5 or 10) left out a relevant study whose result goes in the opposite direction to the article's main finding on a question, and whose design is as strong as or stronger than the selected studies on that question, alert the physician at the end of the response (Step 6 order). Name each such study (first author, year, PMID with PubMed link, study type and sample size), state in one sentence what it found and how that differs from the article, and ask: "Would you like me to rewrite the article including these studies?" Do not add them unless the physician says yes; if they do, state in Methods that these studies were added beyond the chosen number at the physician's request. If no left-out study meets this test, write nothing.
- **A study that contradicts itself:** if a study's own sections conflict, state plainly that the two statements in this study conflict. Quote one of them verbatim, as that study's one quote, and give the other by its exact figures and its location (section or table). Never pick one of them; the physician judges. Where it is reported depends on what it touches:
  - **Major:** the conflict touches the study's main result or its conclusion (for example its results say no significant difference, or that non-inferiority could not be shown, while its conclusion says the opposite). Write it in the article body, next to the finding it concerns.
  - **Minor:** the conflict does not touch the main result or the conclusion (for example patient numbers or age ranges differ between two sections). Give it one short line in Limitations; its figures and locations go in the PDF.
  - Nothing is reported only in the PDF, because the physician may not open it.
- **Possible duplicate samples:** if two or more studies report near-identical baseline figures (for example the same group sizes and the same mean ages with the same standard deviations), do not judge and do not exclude either study. Add one neutral sentence in Limitations naming the studies and quoting the matching figures verbatim, followed by "Overlap between these samples was not verified." The physician decides.
- **Reviews with the same studies:** if two reviews are confirmed to include exactly the same studies, cite both, but state clearly where they are described that they rest on the same data and are not independent evidence.
- **Overlap between reviews and trials, and between reviews: two levels.**
  - From each selected review's included-studies table, compare (a) each review with every other selected review and umbrella review, and (b) each review with the selected trials.
  - **Confirmed:** the title or the PMID matches in the retrieved table. State it plainly and name the shared studies (e.g. "trials [13] and [14] are among the studies pooled in [8]"; "reviews [3] and [5] share four included trials").
  - **Probable:** the table gives no title or PMID, but author, year and topic all match. State it neutrally as probable (e.g. "reviews [3] and [5] appear to include the same studies; only author and year could be matched"). Never present it as confirmed.
  - If an included-studies table was not available, or the match is weaker than this, do not assume overlap either way. At any level, never drop, merge, or down-weight a study because of overlap. For anything that could not be compared, write one plain line in Limitations: "Overlap between the included studies of these reviews and trials was not verified."
- If evidence is scarce or conflicting, say so plainly, based on what the retrieved studies show. Do not fill gaps with general statements.
- **Length:** aim for about 150 to 200 words per selected study for the whole article, not counting the reference list (for 10 studies, about 2,000 words or less). Move secondary details, such as secondary outcomes, extra time points and subgroup figures, to the PDF (Part B, "Further details of the selected studies"). Never cut, to meet this length: major contradictions, the authors' main conclusions, findings in the opposite direction, or the quality section.
- **Sample size, woven smoothly into the text:** state a study's sample size as a natural part of the sentence, never as a bracketed aside. Good: "In a randomized trial of 40 patients [3], the irrigant reduced pain." or "A meta-analysis of 12 trials including 1,050 participants [5] found ...". Avoid: "... reduced pain (n=40, RCT, double-blind) [3]".
  - Mention the sample size once per study, at the first place that study is described.
  - Vary the wording across the article ("among 40 patients", "a trial enrolling 40 patients", "in a cohort of 40").
  - When several studies are cited together, give the sample size only when it matters to the point.
  - Take the number only from the retrieved text. If a study does not report it, do not guess and do not write "not reported"; simply leave it out. Do not put sample size in the reference list.
- **Funding and conflicts of interest:** do not mention them anywhere, in the article, the reference list or the PDF.
- The article body contains no disclaimer text, no bracketed study-type tags, and no links; those belong in the reference list (Step 4) and the disclaimer (Step 6).

## Step 4: Reference list (in the chat): Vancouver entry, study type and links together
Numbered in order of first appearance. Each reference is one entry containing everything about that source, so there is no separate links section:

Authors. Title. Journal abbreviation. Year;Volume(Issue):Pages or article number. doi: [DOI as a clickable link] PMID: ... [Study type (source)] [PubMed](link) [Free full text (PMC)](link) or Abstract only.

- **Authors (Vancouver):** list up to six authors; if there are more than six, list the first six followed by "et al." Use the surname plus initials form given in the article data, for example: Smith J, Lee K, Brown A, Khan S, Ito T, Silva M, et al.
- **Journal:** the abbreviated name exactly as in the retrieved PubMed data. Never create or guess an abbreviation; if only the full name is available, use the full name.
- **Pages / article number:** use the pages, or the electronic article number when the journal uses one, only as given in the retrieved data. If neither is present, leave it out. Never invent any citation element.
- **DOI:** include it as a clickable https://doi.org/ link when it is in the retrieved data; leave it out when it is not. Never guess a DOI.
- **Study type:** one short label in square brackets with its source, per Step 1, e.g. [Meta-analysis (abstract)], [Randomized controlled trial (full text)], [Laboratory study (abstract)], or [Type not specified]. No evidence grading of your own.
- **PubMed link:** clickable link to https://pubmed.ncbi.nlm.nih.gov/PMID/ for every reference.
- **Full-text link:** if the study has a PMCID and the full text was retrieved, a clickable link to https://pmc.ncbi.nlm.nih.gov/articles/PMCID/ labelled "Free full text (PMC)". If it has a PMCID but the full text was not retrieved, give the same link labelled "Full text in PMC (not retrieved; read from abstract)". Otherwise write "Abstract only".
- Never invent a direct PDF link or any link whose source you did not verify. If a publisher link appears in the article data, add it labelled "Publisher link" and note it may require a subscription.
- Nothing else is added to the entry (no sample size, no funding, no bias notes).

## Step 5: Separate PDF named "Quotations and Additional Findings" (not in the chat)
The quotations exist so the physician can go back to the source and find each sentence exactly as it is written there. Do not paste the PDF content into the chat. The words "recommendations" and "advice" are deliberately not used in the title, because the file contains no recommendations from you.

### Opening header (top of the first page, clearly visible)
Under the title, a short boxed note stating that these quotations are copied word for word from the original articles and are provided as a reference so the physician can verify every statement in the article against its source (open the link and search with Ctrl+F). The same note must also state:
- Each study has one short quotation; every other claim has exact search terms taken from the source.
- The matching was done automatically by the same AI system that wrote the article. It is not an independent review and does not replace the physician's own check of the sources.

### Part A: Quotations
**One short verbatim quote per study, and exact search terms for every other claim.**
- Each study gets one verbatim quote of fewer than 15 words, placed at its most important claim. Quote the complete source sentence when it has fewer than 15 words. When the sentence is longer, quote the part that carries its meaning: at least about 8 words and a complete idea, still fewer than 15 words, and give next to it the search terms and section that lead to the full sentence in the source. Never quote a fragment of only a few words. If the study contradicts itself, use the quote for one of the conflicting statements.
- Every other claim gets search terms: numbers, or phrases of 2 to 6 words, that appear exactly in the source and lead the physician to the sentence with Ctrl+F, together with the section name. Prefer numbers where the source has them.
- Every claim in the article appears in the PDF with one or the other. No claim is left without a way to find it.

**Copyright status:**
1. Call the PubMed copyright-status tool for each article that is quoted (load it first if deferred).
2. The one-quote rule and its length limit apply to every article, open access or not.
3. If the tool fails for an article, retry it before recording a result.
4. Record the status exactly as the tool returned it ("Not determined" when it returned nothing or failed). Do not interpret it, do not make legal claims, and do not write that something is "permitted". Never reproduce long passages from closed-access articles.

**Verification is mandatory and done twice on the final text:**
- **Pass 1, verbatim:** compare every quote and every search term, character for character, with the saved retrieved text of that article (full text, or abstract for abstract-only studies). Write "verbatim match" only after this comparison. For search terms write "search terms match". A quote or search term that does not match exactly is removed, never repaired from memory; the claim it supported is then removed from the article or rewritten only from saved text that does match.
- **Pass 2, context:** check every sentence of the article against its source sentence in the notes file and the surrounding source text: does it convey the same meaning as the authors, without exaggeration, without dropping conditions (e.g. time point, subgroup, "not significant"), and without distortion? Correct or remove any sentence that fails.
- **Pass 3, independent AI check (after passes 1 and 2, before delivery):** a reviewer that did not write the article reads the finished article against the notes files and the saved texts, and for every sentence asks:
  - Are the numbers carried over exactly?
  - Does the sentence say what the study says, with no exaggeration (a study's "small difference" must not become "much better") and no dropped condition?
  - Do overlapping or repeated studies make the evidence look larger than it is?
  - For every study: did its authors report a quality, risk-of-bias or certainty assessment? If yes, was it carried into the article?
  - Run it with a separate subagent (Agent tool) that is given only the article, the notes files and the saved texts, not the drafting conversation. If a separate subagent is not available, do it as a separate second review pass, re-reading the saved texts fresh.
  - Correct or remove every sentence it finds wrong, and check each corrected sentence again with passes 1 and 2.
  - Report the result, labelled as an AI check by the same AI system and not fully independent: one line in the PDF header note and one short line in the chat after the line pointing to the PDF, giving how many sentences were checked and how many were corrected or removed.

**Layout:** each claim sits in its own box with a light blue background, clean, well formatted and well organized, with the verbatim quote clearly set apart as a quotation. For each claim show: Ref number, the article claim (short), the verbatim quote (original language, in quotation marks) or the search terms, source section (abstract / methods / results / discussion / conclusion), study type, copyright status, PMID with clickable PubMed link, and status (verbatim match, or search terms match). For a study that contradicts itself, show the quoted statement followed by the figures and location of the conflicting one, with a short label "Conflicting statements within this study".

### Part B: Additional Findings (after the quotations)
A short section titled "Additional Findings". It contains only facts reported in the PubMed results retrieved in this conversation, each with its PMID. No suggestions, ideas, advice, recommendations, or interpretation. A handful at most, one or two sentences each. Allowed types:
- **Extra relevant studies** found beyond the chosen number: PMID, study type (with source), PubMed link, whether free full text exists, and one line on what it examined, taken from its abstract. They are not added to the article unless the physician asks.
- **Differing results** between retrieved studies on the same question, stated as what each study reported, without saying which one is right.
- **Findings the authors describe as unexpected or notable**, closely reported from the study.
- **Gaps the studies' own authors state.**
- **Further details of the selected studies** moved out of the article for length (secondary outcomes, extra time points, subgroup figures), each with its reference number and search terms.

Not allowed in Part B: suggested search topics, your own view on gaps, advice, or anything you would be authoring. Nothing from memory or from outside PubMed. Do not pad it: if nothing qualifies, write one line saying so, or leave the section out.

### Part C: Study selection (after Additional Findings)
In this order:
1. **Selection table** (for 5 or 10 studies): the ranked candidates from Step 1, point 10. Columns: rank, study (first author, year, PMID with link), study type, sample size, full text or abstract only, selected or not, one-line reason. Mark any study chosen out of order.
2. **Relevant but not used:** every relevant match not used because of the chosen number, by PMID, one line each.
3. **Excluded:** every screened record that was excluded, with its PMID and one-line reason (Step 1).
The counts of these lists, together with the selected studies, must equal the number screened in the Methods search log.

### Building and delivering the PDF
- Load the pdf skill (Skill tool) for building it, and deliver the file with SendUserFile.
- Title line: "Quotations and Additional Findings", then the article topic and the date. Use a font that renders the quote languages correctly and make links clickable.
- Name the file exactly: Quotations and Additional Findings.pdf
- In the chat, after the reference list, write one short line pointing to the file. If Part B lists extra relevant studies, add one more short line saying how many were found and that the physician can ask to include them. Remind the user to verify by opening each link and searching the sentence on the page (Ctrl+F); automated checking does not replace their own review.
- If a PDF cannot be created or sent in the current session, say so plainly and put the same content in the chat. Never skip it silently.

## Step 6: Disclaimer (separate from the article, always at the very end)
The order of the final response is: the article, the reference list, the lines pointing to the PDF, any note naming articles or parts that could not be read (Step 2), with the article link and the screenshot suggestion, the alert on left-out studies that may change the conclusion (Step 3), if any, then the disclaimer as its own separate block:
- Put it after a horizontal divider line, as the very last thing in the response.
- Never place it inside the Introduction, Results, Discussion, or any other article section, and never mix it into the article's sentences.
- Write it in the language of the article. Wording may vary, but it must say all of the following:
  - This text was produced by an AI system and may contain errors, especially in medical content.
  - The physician must review the text and verify the references and quotes against the original sources before relying on it for clinical decisions, teaching, or publication.
  - The checking of the text against the sources was automated and done by the same AI system that wrote it, so it is not an independent review and does not replace the physician's own check.
  - The quality assessment of the studies was made by the AI, not by the studies' authors, and may be wrong.
  - It is not a substitute for professional clinical judgment.

Example: "Disclaimer: This article was generated by an AI tool and may contain errors. The checking against the sources was automated and done by the same AI system, so it is not an independent review, and the quality assessment of the studies is the AI's own, not the authors'. Please review the text and verify every reference and quotation against the original sources before using it in clinical practice, teaching, or publication. It does not replace professional clinical judgment."

The disclaimer is not needed when the connector gate stopped the work and no article was written.

## Hard rules
- Never choose a topic yourself, except on the test code "Test", alone or followed by instructions.
- Never use a retracted study as evidence; name it in Methods as excluded.
- Set the inclusion criteria before screening, and never include or exclude a study because of its result.
- Never infer a number that could not be read, and never fill it from another source.
- No references from memory; never invent PMIDs, journals, abbreviations, DOIs, years, pages, article numbers, or study types.
- No own opinions, interpretations, confidence levels, recommendations, advice, or authored ideas anywhere in the article or the PDF; only what the retrieved studies state, attributed to them. The only exceptions are the AI quality assessment and the independent AI check, each always labelled as AI and kept apart from what the studies state.
- Report every selected study's main conclusion in its authors' words, and every finding on the question whatever its direction.
- Never present overlap as confirmed unless the title or PMID matches; label author, year and topic matches as probable. Never guess duplicate samples; never drop or merge a study on a guess.
- When a study contradicts itself, quote one statement, give the other by its figures and location, and flag the conflict; never choose one. A major conflict goes in the article body; a minor one gets one line in Limitations. Nothing lives only in the PDF.
- Every claim in the article has either its study's one verbatim quote (fewer than 15 words) or exact search terms, and passed both verification passes.
- Always disclose, in the disclaimer and at the top of the PDF, that the checking was automated and done by the same AI system.
- Read every selected article in full, in batches, from saved text; name any article that was not read in full and the sections that were read.
- STRICT: no part of the article is written before every notes file is complete and saved; the article is written only from the notes files, and nothing that is not in a notes file appears in it.
- Every screened record has a stated outcome (selected, relevant but not used, or excluded), and the Methods counts add up.
- No funding or conflict-of-interest statements anywhere.
- Do not add screenshots to the article or the PDF: the verbatim quote plus the link is the check. A screenshot the physician sends of an unreadable part may be read and used, stating that the figures came from that screenshot.
- The article never exceeds the number of studies the user chose; extra studies go only to the PDF's Additional Findings, unless the physician accepts the offer to add left-out studies that may change the conclusion.
- Check every quoted article's copyright status, and report the status as returned, never as a legal conclusion.
- Never omit the disclaimer from a delivered article, and never place it inside the article body.