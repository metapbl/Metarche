# help — in-app help standard

For apps with a screen, public or not, when PRD §5 asks for in-app help. In the plan stage, write the help task to this standard.
This file covers the content and the procedure. How the help window looks and behaves belongs to a UI design skill if one is installed, otherwise to the project.
First edition (2026-12-22), drawn from two desktop apps. Adjust it when a project shows a rule does not hold.

## §1 What the PRD settles
- Settle in the PRD: whether there is in-app help, how it opens (menu, shortcut), the topic list, the languages, and where AI translation is disclosed if it is used.
- Leave out of the PRD: the wording, and the layout of the window (one page, topic list, tabs). Acceptance criteria describe the result ("the user can reach every topic"), so a layout change does not reopen the PRD.

## §2 Content
- Split it by topic. The first topic is the quick start; each topic is 1–3 short paragraphs.
- Must include:
  - features the screen does not show (double-click, drag and drop, what happens when nothing is selected)
  - whether an action changes the user's files or data
  - what cannot be undone, and what removes the ability to undo
- Leave out options whose name already explains them; the tooltip covers those. Put the other options in the topic they belong to, not in one options list.
- Write menu, button and option names exactly as on the screen, letter for letter. Name a symbol in words (e.g. "the ? mark").
- Take the shortcut table from the app's own shortcut settings; do not type it by hand.
- Check every statement against the code. Do not describe behavior from memory.

## §3 Help and README
- The code is the source for both. The help is the short version for someone using the app; the README holds install steps and longer how-tos.
- Do not copy long README text into the help. Link to the README section instead (e.g. installing an external program).
- The help itself opens without an internet connection; only such links need one.

## §4 Order of work
1. Write the text in one language, the one the user reviews.
2. Show it in the real window and get approval there. Text approved in a document can still be too long on screen.
3. Then finalize the app's source-language text and translate, in the same commit. If the source language is not the one the user reviewed, it must say the same as the approved text.
4. Match translations by source text, never by position in the file.

## §5 Checks (the help task and audit item 17)
- A test shows that, in every language, the names in the help match the screen and no text is left untranslated.
- The user approved the text in the real window.
- The help opens offline, and its links point to sections that exist in each language's README.
- A task that changes a feature, a name on the screen or a shortcut updates the help, its translations and the README together. Check this again before a release.
