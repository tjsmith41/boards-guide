# Anesthesia Boards Navigator

An unofficial study guide for anesthesiology residents, built on the American Board of Anesthesiology's Initial Certification Content Outline (BASIC and ADVANCED).

**Open the guide:** https://boardsnavigator.com/

**Made by AI.** Everything here should be independently verified.

- Every topic in the outline, with a page for each section, topic and subtopic, plus search (words or outline codes like II.C.2).
- A private My notes box on every topic. Notes stay in each resident's own browser, and the My notes page backs them up and restores them.
- Signing in is optional. With an account (Google, or an email and password), a resident's notes, practice answers and settings are saved to the account and follow them to every device. Signing out removes them from that browser, so a shared computer keeps nobody's notes, and the account can be deleted at any time.
- Study notes written for the guide appear as each topic is finished.
- A Critical care medicine exam part follows the American Board of Anesthesiology's Critical Care Medicine Content Outline (January 2024), for critical care fellows and for residents on ICU rotations: basic pathophysiology, then diagnosis and management, then specialized areas, in the board's own numbering. It has its own choice in the Exam filter.
- A Rotation picker in the menu narrows the topic list and search to one rotation on the residency schedule. Each rotation has a page with the outline sections it covers and the related topics their notes link to most.
- A Review button lists the points still open from the November 2026 review of every note against Miller's Anesthesia (10th edition) and current guidelines: open questions, errors not fixed yet, book vs current differences, points that could say more, wording, and the parts the review didn't check. A topic with open points shows them in a closed Under review box at the top of its page. Every point has a Send info button, so a resident who knows the answer or has a source can send it for that point.
- A Practice button opens board-style practice questions written from the guide's notes. Pick the exam, the sections or your rotation, and how many. Each question is a short case with three choices and one best answer, and the answer and its explanation show as soon as you submit (there's no timer). Topics with questions end in a Check yourself box. Answers and scores stay in each resident's own browser (and in their account, if they sign in), and Something wrong? under a question sends a note about it through the feedback form.
- A Case prep part gives one page per operation, to read the night before: what the surgeon does, what to check, how to set up, how to run the anesthetic, the pain plan and what can go wrong. The pages are written for this guide from open-license papers, journal summaries, society guidelines and the guide's own notes, and each one lists its sources. They're in the menu, in the search and on the rotation pages.
- An Attending page, apart from the residents' guide, covers the points that the board says board-certified anesthesiologists miss most often on MOCA Minute, from its public High-Priority Topics Reports (2021 to the first half of 2026). Each point is a short card in the guide's own words with checked sources and links to the board's report. The cards can be shown by subject or by year.
- A Feedback button on every page sends a comment through a Google Form. It's anonymous unless the resident adds a name. Send info goes the same way, tagged with the review point.

The site is the file `index.html`, which is generated, plus the `questions/` folder of practice questions that it loads when they're needed, `attending.json` with the Attending page's cards, which loads when that page is opened, the `cases/` folder with the case prep pages' text (one file per group of operations), which loads when a case is opened, the `pages/` folder with the text of the critical care part's pages (one file per section), which loads when one of them is opened or in a search, and the `account/` folder with the sign-in code, which loads only when someone signs in.
