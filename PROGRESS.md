# Progress

Last updated: 2026-12-07 19:40

## Now
Capstone (Rukiga and Yoruba short text and proverbs dataset) is graded. Working on the lecturer's revision feedback and the Dec 10 seminar poster. Poster follows the Tonative template and has had a reviewer pass (bigger fonts, 63:15 imbalance and scraping challenge in Limitations, RYCDL and token columns spelled out); author line shows Amos's email only, Jesulewami's pending. Talk deck built, and sample table added to a revised copy of the paper (3 pages). All in ~/Downloads/Capstone/revision/.

## Next
000. Presenter guide written: ~/Downloads/Capstone/revision/Presenter_Guide.docx (run of show, numbers, likely questions, checklist). Speaker split is still a proposal until agreed with Jesulewami.
00. Poster now exists in Cynthia's PowerPoint template: ~/Downloads/Capstone/revision/Rukiga_Yoruba_Poster.pptx (+ .pdf). Open it in PowerPoint/LibreOffice to check fonts (template uses Muli), then bring to the Tue 17:00 office hour. Add Jesulewami's email when known. QR decode not yet machine-checked.
0. Author emails: poster now shows amosnabasa4@gmail.com (user has no Tonative address). Waiting on Jesulewami's email; then rebuild with AUTHOR_EMAILS="a, b" and re-export poster.pdf.
0b. Cynthia replied 2026-12-07 05:33 UTC: make a copy of the Canva template, or edit the attached PowerPoint. User has replied to her (2026-12-07).
0c. Tue 2026-12-08 (regular class time): office hour with Cynthia; show the poster, ask if one page is what she expects.
0d. Scan the QR with a phone and open the dataset link while logged out (link returns 200 from curl; QR decode not machine-checked).
1. Review the poster and deck with Jesulewami and agree the presenter split (proposal is in the speaker notes).
2. Copy poster_text.md into the Canva copy of the template (Motivation, Introduction, Methodology, Result, Limitations, Future Work); add emails and the Tonative logo.
3. Read the revised paper (Table 1/2 captions added) and replace the submitted copy if happy; resubmit per Cynthia.
4. Ask Jesulewami to check yor-0015's translation.
5. Rehearse the 10-minute talk before the seminar (Thu 2026-12-10, 19:00 EAT).

## Done recently
- 2026-12-06: poster revised after reviewer feedback (fonts 23/21/19px, Limitations adds imbalance and failed scraping, RYCDL expanded)
- 2026-12-06: sample table added to revised paper (Capstone_Paper_Rukiga_Yoruba_revised.docx/.pdf)
- 2026-12-06: built poster.html/poster.pdf in ~/Downloads/Capstone/revision/ (future-work wording is from the paper, not confirmed plans)
- 2026-12-06: built ~/Downloads/Capstone/revision/seminar_deck.html (stats verified against the paper)
- 2026-12-06: drafted sample table from the released dataset (~/Downloads/Capstone/revision/sample_table.md)
- 2026-12-02: capstone graded 95/100 with revision feedback (sample table, poster)
- 2026-11: practical1 cross-checked review and dataset card (see git log)

## Open questions / blockers
- Canva copy blocked: template is view-only for amosnabasa4@gmail.com until Cynthia shares edit access. Fallback: present from poster.pdf (1920x1080, 1 page).
- No Tonative logo in the local poster (text stand-in); the template page 3 closing logo slide is not included.
- Capstone data lives on branch `practical2-run`; this branch is `practical1-run` (Luganda MasakhaNER, a different task).

## Context to remember
- Capstone paper and source files: ~/Downloads/Capstone/
- Dataset: https://huggingface.co/datasets/rukiga-yoruba-datacuration/rukiga-yoruba-short-text-proverbs (78 entries: 63 Rukiga, 15 Yoruba; custom RYCDL v0.1 licence)
- Feedback contact: amol@tonative.org
