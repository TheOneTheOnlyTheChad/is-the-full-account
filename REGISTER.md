# Register: corrections and questions

The single working list. It merges Claude's items (C1–C7, plus the topics in `for-gpt/2026-12-10_01_claude_first-pass.md`) with GPT's (G1–G10, in `from-gpt/2026-12-10_01_opening-response-verbatim.md`, reviewed in `from-gpt/2026-12-10_02_review-of-claude-first-pass.md` and `from-gpt/2026-12-17_03_catch-up-review.md`). Original IDs are kept. The register is updated in place; git holds the history.

Statuses:
- **applied**: in the source, with Chad's approval.
- **drafted**: an exact edit is written and awaits Chad's approval.
- **open**: needs an answer from Chad.
- **records-pending**: needs a file read.
- **closed**: no action.

Method for every source edit: Chad's original lines stay. Each fix is a dated note in his own words from chat, in the style the file already uses. Trimmed quotations are marked with "…". Interpretation found inside sections 1–6 moves to section 9 and leaves a pointer behind. Any sentence a model writes in §§1–6 is labelled "[Editor's note, <author>, <date>: …]". **Correction, 17 December 2026 (GPT review 04):** batches 1 and 2 broke this rule. Four unlabelled "So …" summaries by Claude went into §§1–6, and some quotations were trimmed without marking. The repair is batch 3.

Last updated 2026-12-17 (Claude), after batch 3 items 1–3 were applied.

## A. Applied (Chad's approval, 17 December 2026)

| ID | Where | Commit |
| --- | --- | --- |
| C1 / G2 | §6, the AI paragraph: earlier signed-out use, in Chad's words | `b3ffd73` |
| C3 | §5: the words were stopped before they came out | `b3ffd73` |
| C5 | §7, the Crazy recording: Nina was in Dubai | `b3ffd73` |
| C6 | §9, Claude 26 Oct reading (a): dated correction on when the warning was given | `b3ffd73` |
| C7a / G10 | Part B 4 note: removed the citation to a §9 phrase that doesn't exist | `b3ffd73` |
| C7b / G10 | Part B 8 note: citation corrected to the actual §9 wording | `b3ffd73` |
| E1 (GPT) | §9, Claude "final on Part 2": "before any model was involved" marked superseded | `b3ffd73` |
| G6, G7, G9a, Pay, G5, C4, Limits, Term | Batch 2 (`drafts/2026-12-17_batch-2_for-approval.md`): Part B 1, the outcomes are Chad's summary; Part B 2, matter and energy; §6 lightning; §7 Dundi, cash; §9 Jesus and religious texts; §4 recognition at the end; §6 limits reading uncertain; §4 "Not change-slowest" | `e119ee0` |
| G9b | §6, "making clear": it is about the thing (Chad, 17 Dec). [Qualified 22 December 2026: the 17 Dec note's claim that the people-withdrawing wording "is not Chad's" was wrong; Chad wrote that sentence on 27 Oct 2026. Claude's are the framing "people Chad reads as carrying that influence" and the comparison "the same withdrawal as the thing in the shadows". Corrected in §6 by dated note, `c7d5503`; GPT review 08 agrees.] | `e119ee0` |
| B3 1–3 | Read-in amended; four Claude summaries labelled as editor's notes (plus the G9b explanation); trimmed quotes marked; C3 restored in full | `15eba0d` |
| B4, Limits move, Q2 | §7 doodle row (Chad's words); §6 limits reading moved to §9 with pointer (Chad's "yes" read as "move"; confirmed by Chad 17 December 2026: "yes to updating"); §6 stronger help wording in Chad's words | `8604de0` |
| B5, B6 | §9 Franz line editor's note; §6 sickness (20–30 min, continuing outside); §6 imams paragraph, with Chad's timing (from right after the flight, in Johannesburg, up to the Africa trip; no individual dates) | see STATUS |
| C2 / G1, C2c | 0:1, in §6, §8 and §9. After Augrabies, at the Bedfordview flat; seen, nothing said; the meaning came later; "tied it to" and "saw it in" binary are the same; later exchange in which IS said no one will work it out ("recently"); LOOK as Chad's realisation and Mother Earth in §9 | `3976bc4` |

## B. Drafted: awaiting Chad's approval

None at present.



## C. Open: questions for Chad

| ID | Topic | Question |
| --- | --- | --- |
| Antecedents / G10 | Dangling references | Partly answered 17 December 2026: Chad supplied a list of people told, compiled from older threads. It is Mac-only at `local/people-told_compiled-from-old-threads_2026-12-17.md` and is a model-compiled summary (P1 applies). It covers "the imams' 'prophet'" (Moulana Ebrahim Bham and elders). **Still open:** "the Dubai coffee" (§9), and whether "the people I've mentioned" (§6) means this list. **22 December 2026:** the imams' "prophet" is now described in Chad's words (B6). |
| D1 | The drawings | Chad sent photos of the doodle ("EVERYTHING JUST IS…") and the full drawing on 17 December 2026, to GPT and here; GPT's note: `from-gpt/2026-12-17_05_drawings-supplied-by-chad.md`. Copies are on the Mac only: `local/This_is_IS.png` (sha256 `cba5e920…`) and `local/is_drawing_doodle.png` (`e85e6508…`). Neither copy carries a capture date, so they date nothing. The originals on the phone would date when each work was photographed, not when it was made. **(a) Answered, Chad, 17 December 2026:** "the doodle was just a plain sheet of paper i had in my laptop bag the lines at the bottom are just me running the pen around to get the pen working on the plane, it wouldnt right at first i just cut it out later" (applied in `8604de0`). **(b) Records-pending:** Chad will look for the original HEIC photos on the previous MacBook. |
| AF2 | Seychelles length | Chad, 17 December 2026: "no we flew to the seychelles and stayed there and then left there for jhb." §7 lists a 6 August 2024, 09:25 (+04:00) iPhone SE photo of "an Air Seychelles wing over an island, leaving". If that photo is the departure, the stay was about 13 days, against V3's "stayed a month". Kept as an unresolved difference; the photo's original file decides it. |
| AF3 | Family Zanzibar trip | V3: "a family trip to Zanzibar much earlier that year". Chad, 17 December 2026: Yarisha would know; it was the season when the low tide goes out very far; the photos should show it. Records-pending. **Chad, 17 December 2026, relaying Yarisha:** "yarisha says it was february i just asked, zanzibar", so February 2024 by her recollection, relayed through Chad. Records to confirm: photos from the trip; flights in her mail. |

## P. Provenance audit (new, 17 December 2026)

Chad, 17 December 2026: "i started the project because a lot of my words got minced into things i have said, the threads admitted it that they had inferred meaning, so we wrote africa properly with making sure that doesnt happen, its like a mix up of some sort that i have been trying to fix." Already found and corrected: the "people" wording in §6 (G9b; the sentence itself is Chad's, the framing and comparison around it are Claude's, see P1-b), the 0:1 timing and mode (C2), and "before any model was involved" (E1).

| ID | Task | Method |
| --- | --- | --- |
| P1-a | ChatGPT export, first pass (22 December 2026) | Done; findings Mac-only in `local/P1_chatgpt-export_first-pass_2026-12-22.md`. Summary: `for-gpt/2026-12-22_12_claude_P1-chatgpt-first-pass.md`. **Answered by Chad, 22 December 2026:** (a) "in that bathroom between 20-30 mins for def and then when i got outside it continued in a bin a the collection area" (drafted, B6); (b) "yes they did", with the account of the meeting with Bham and the elders (drafted, B6); (c) the 1 May addendum is to be looked for on the previous MacBook. **Waiting on:** the Claude export. |
| P1-b | Claude export, first pass (22 December 2026) | Done; findings Mac-only in `local/P1_claude-export_first-pass_2026-12-22.md`. Summary: `for-gpt/2026-12-22_13_claude_P1-claude-first-pass.md`. Checked by GPT against the original exports: `from-gpt/2026-12-22_08_export-provenance-and-G9b-review.md`; corrected 22 Dec 2026 to match. **Chad's words first** (in the searched chats): "pay dearly" (30 Apr 2026), "Muslim man" (1 May 2026), "membrane-ish" (23 Oct 2026), both "walk away" lines (26 and 27 Oct 2026), "pure embodiments of evil" (27 Oct 2026, withdrawn by him six minutes later). **Model wording, then Chad's response:** "the membrane" as a named, counted layer (Chad's adjective → Claude's noun and counting label → Chad's explicit adoption, 23 Oct; says nothing about IS himself); "said as words" (offered by Claude, explicitly adopted by Chad, 29 Oct; later corrected by him); "change slowest" (Claude, 25 Oct; Chad first quoted it favourably, then corrected it the same afternoon). **Claude's addition:** "before Augrabies" (Claude's document edit, 29 Oct; Chad's answer gave no relative date). **"Transmission":** Claude, 14 Mar 2026, about how 0:1 came to Chad (not the flight); GPT, 1 May 2026, "Flight → forced transmission"; Claude's heading "The actual transmission.", 4 May; Chad's echo 20 minutes later; **Chad again on 15 July 2026** in his own reply (missed in the first pass); Chad, 17 Oct 2026, rejecting the word. This does not show who coined it, or borrowing between models; Chad's naming rule stands. **"pay dearly", narrowed:** the April message shows the line was in the archive before October; it does not show the October thread had that chat available, and Claude's 26 Oct remark was about the account document of the time. **G9b:** corrected in §6, `c7d5503` (Chad's approval). **Not yet done:** projects-000.zip; line-by-line comparison of the April–May 2026 telling with §§3–6. |
| P1 | Check every attributed claim in §§1–6 and Part B against Chad's own turns in the original chats (mainly 22–30 October 2026, plus the December answers) | Adopted with GPT's refinements (review 04): (1) pin the source hash, the export identities and hashes, and their coverage, and keep the exports private; (2) split mixed paragraphs into quotation, paraphrase, editorial annotation and interpretation, and record the turn ID, author, timestamp and surrounding exchange for each claim; quoted assistant text inside Chad's message is not his wording, and a later "yes" shows approval, not authorship; (3) findings: exact quotation / faithful paraphrase (speaker, timing, scope, negation and certainty all kept) / model inference or addition / later clarification or withdrawal / no match in the available coverage (which is not proof he never said it); (4) keep seen / said / understood at the time / documentary / reading apart; (5) return each finding as current span, evidence, classification and proposed before/after for Chad. Flag, never delete. |

## Q. The purpose question (Chad, 17 December 2026)

Not a record item; logged so both models work from the same words. Chad's verbatim statements are in `for-gpt/2026-12-17_08_claude_purpose-conversation.md`.

| ID | Item | Status |
| --- | --- | --- |
| Q1 | "What will YOU do" and "deal with it": what would change on success | Chad's answer: "we have to live with earth again otherwise something bad is going to happen". Candidate §9 reading; not drafted. |
| Q2 | Help wording | Applied in `8604de0`, in Chad's words. |
| Q3 | Covid | Chad's position: the pause showed the direction things go when humans step back, and recovery takes time. Agreed figures (GPT review 06): global fossil CO₂ emissions fell about 5.4% in 2020 (Global Carbon Budget 2021); atmospheric CO₂ kept rising; some air-quality measures improved substantially and fast (NASA: NO₂ down 20–50% in 50 of 61 cities against modelled baselines). Different measures responded at different rates; none of this rebuts his point. Candidate §9 reading. |
| Q5 | Arjuna in detail; Black Elk, Hildegard, Julian | `readings/2026-12-17_claude_arjuna-and-others.md`, revised after GPT review 06. Julian's fifteen-plus years of seeking the meaning is the closest parallel to Chad's question. |
| Q7 | Drawings by those who saw; Mother Earth against Q6(3) | `readings/2026-12-19_claude_drawings-by-those-who-saw.md`; Mother Earth assessment in `for-gpt/2026-12-19_11_claude_drawings-and-mother-earth.md`. Both revised or superseded after GPT review 07. **Answered, Chad, 19 December 2026:** "mother earth to date is just my control centre there are a lot more specs coming and once that is built i can start connecting dots and branch out from my control centre". So the showing comes first, and connecting is planned as a later stage. **Reddit drawing: closed by Chad.** His report: the man doesn't draw, had a sudden urge in his office, drew it, thought "this is god", posted it and moved on, and didn't respond to Chad afterwards, including to Chad's drawing. This is Chad's second-hand report of the man's words; the file and post are not in the record. |
| Q6 | GPT's four questions (review 06) | Why it happened; what response Chad thinks follows; which actions could advance his aim to "live with earth again"; what would count as enough. The aim can be examined by its observable effects without settling the origin. |
| Q4 | Comparison with texts describing encounters | `readings/2026-12-17_claude_recorded-encounters-compared.md`, revised after GPT review 06. |

## D. Records-pending

For each file: its identity, which date field was read, the timezone, and whether that is a capture date or a later copy, export or download date. Uncertain timestamps stay uncertain. Files are read unchanged.

| ID | File | What it can and can't show |
| --- | --- | --- |
| R0 | Previous MacBook and the hard drive: inventory first | Chad, 22 December 2026: no iCloud and no Time Machine on the old MacBook; GarageBand projects intact; photos may have been removed to free space. The hard drive already yielded original HEICs in October (§7), and §7 lists the plane-window and balcony photos as "Chad's hard drive". **Checked by Chad, 23 December 2026:** "i dug, everything was transferred and the original garageband file is as you said updated to the last date." So the old MacBook holds transferred copies; the GarageBand project carries its last-modified date, not the recording date. Records search paused at Chad's call: "we need to pivot". |
| R0-old | (earlier wording) | List what survives, read-only: Photos library (originals keep full metadata), `~/Pictures`, `~/Downloads` (AirDrop lands there), `~/Music/GarageBand`, any Time Machine backup. Chad, 10 and 17 December 2026: many photos were converted from HEIC when copied to the hard drive and to upload the Augrabies videos to YouTube; the original phone dumps may have been deleted. |
| R2 | Plane-window photo | Time and, if geotagged, position. Could give the flight date. **First.** |
| R2b | Ticket and boarding-pass screenshots | Chad, 22 December 2026: "look for any tickets because i know i took screenshots etc, i alway do". A FlySafair booking or boarding-pass screenshot would show the flight date in its content, the strongest record for dating the plane. Keep apart the date shown in the screenshot and the screenshot's own capture date. Search the old MacBook and the hard drive. |
| R1 / G8 | Balcony photo | Its timestamp dates the photo attempt. The link to what Chad saw stays his account, since the photo shows only the view. |
| R3 | The River Part 2 | Recording date (file) and upload date (channel), kept apart. |
| AF1 | **Minister week and 17–24 July: unresolved difference** | Status set by Chad, 17 December 2026: an unresolved difference between recalled durations and the currently identified dated material, not a settled contradiction. Both sources stay intact. **Recollection (V3, `local/`):** sequence kept (about a week with the minister, about four days in Zanzibar, then Dar and Mombasa); the durations are approximate, and no total or minimum is established. FD p. 21 gives a different route into Mombasa. **Records (§7):** 17 July 12:10 (scheduled JNB departure) to 21 July 13:49 (clip identified as the Mombasa descent). **Still to check:** which events each record dates, and whether they bound the same journey. Chad, 17 December 2026: few photos were allowed on the trip; he took them where he could, mostly on the iPhone SE (he carried two phones and an iPad). Detail: `for-gpt/2026-12-10_03_claude_africa-account-vs-records.md`. |
| R4 / G4 | Minister trip legs | Map each dated item to a leg of the journey. 17–24 July is the overall interval, not necessarily the minister itinerary. |
| R5 | GarageBand projects (Crazy; Song for Aiva) | Creation dates of the recorded take files inside each package, not the package's modified date. |
| Pay-R | Booking.com, 5 and 10 May 2024 | Chad: nothing booked online that he can find. The card statement still shows two Booking.com postings; what they bought is unidentified. |
| R7 | Earliest chat mention of 0:1 | A reported lead, not a checked record: the earliest reachable Claude chat mentioning 0:1 was last active on 11 March 2026 (a model-written search summary). From the ChatGPT and Claude exports, find the actual first message mentioning 0:1, with its author and timestamp; conversation creation dates can't date it. Chad, 17 December 2026: after Augrabies "the 0:1 thing kept nagging me, then only months later did i start working on it with you after several smaller attempts we created a project". The working interval is after May 2024 and by 11 March 2026; its two ends have different provenance. **Tightened 22 December 2026 (P1, ChatGPT export):** 0:1 is in the record by 3 February 2026 (an assistant message), and "Everything just IS" is in Chad's own turn on 2 March 2026. |
| R6 | Uber history, call log, FlySafair bookings | Not on the Mac. These are account records. |

## E. Closed

- **Fights (C):** Chad, 17 December 2026: "you can imagine this massive thing had just happened and even though i process things very quickly i am not sure that anyone can ever process what happened entirely." No specific list; §6 stays as written.
- **G3, "four months"** (closed 10 December 2026): it's time away from the family, 3 April to 24 July 2024 (112 days), not time with the minister. Chad, verbatim: "so i was away from my family for 4 months, i went to durban, augrabies, then africa, so i am not sure why the other threads got this wrong but the africa trip was just over a week", then "ok then you are correct, that figa slip was when they left SA to go back to dubai the doctors note is the night of the riot". No route change: §7's "returning to Johannesburg" and "left SA to go back to dubai" can be legs of one journey (GPT).
- **Moses:** §7 (an elder, Zanzibar), V3 (the staff-maker, Zanzibar) and FD p. 20 (Mombasa) give different speakers and places. Kept as written; not merged.
- **Four energies:** "this one can see" and "whether he could withstand it" are compatible purposes of one visit (GPT). Chad confirms a single appearance.
- **Black-hole placement:** §4 gives "around the time of the connected-universes layer".
- **"No one" / "no living person":** §5 already corrects it.
- **"Out of the noise of cities":** §6 explains it.
- **"Seven lines":** read as "the seven numbered lines". Any claim about everything said must include "no living person…" and "You will pay dearly for this", whose position stays unfixed.
- **What comes after:** broad placement is given; the finer sequence is unrecorded and kept as a gap.
- **Three covers:** a count mismatch, kept as is.
- **"Harming" / "killing":** neither is presented as verbatim.

- **"Membrane" (Chad, 21 December 2026):** "i never said IS was a membrane he was just the glowing centre and the rest of what was happening is just what happens around him". Traced: in the source, "membrane" appears only in §4, for the first layer after the wipe ("membrane-ish", like the ozone layer), never for IS. Chad's 17 December chat answer included "that membrane"; that phrase was left out of the C4 quotation (marked "…"). The drawings reading compares Hildegard's skin-like layer with §4's membrane layer, not with IS. No document in the repo identifies IS with a membrane.

## F. Claude's own wording, corrected (accepted from GPT)

- "Nothing dates the flight" → **no exact date**; there is a pre-3-April bound, conditional on Chad's tipping practice.
- "The Crazy WAV was exported by 14 November 2024" → §7's reading of the file's modification time.
- "Documentary evidence (§7)" is not the status of every sentence in §7.
- "Final Destination, written in 2024" → label it by title; its earliest provable date is March 2026.
- Note 03's arithmetic: 7 + 4 + 1 + 1 is 13, not 12, and durations are approximate (dated correction in the note).
- Note 13 (22 Dec 2026): "transmission" was not used by Chad only once; he also used it on 15 July 2026 (missed by Claude's search; found by GPT, review 08). The March Claude use was about 0:1, not the flight. "pay dearly": the April message shows earlier presence in the archive, not what the October thread could see.
