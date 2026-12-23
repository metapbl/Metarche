# help — in-app help standard

For apps with a screen, public or not, when PRD §5 asks for in-app help. In the plan stage, write the help task to this standard.
This file covers the content and the procedure. How the help window looks and behaves belongs to a UI design skill if one is installed, otherwise to the project.
Revised 2026-12-23 after two desktop apps applied it. Adjust it when a project shows a rule does not hold.

## §1 What the PRD settles
- Settle in the PRD: whether there is in-app help, how it opens (menu, shortcut), the topic list, the languages, and where AI translation is disclosed if it is used.
- Leave out of the PRD: the wording, and the layout of the window (one page, topic list, tabs). Acceptance criteria describe the result ("the user can reach every topic"), so a layout change does not reopen the PRD.

## §2 Content
- Split it by topic. The first topic is the quick start. Add "when something goes wrong" and "reading the values on the screen" where the app needs them.
- Each topic says what the feature does, when to use it and what to watch out for, usually in 1–4 short paragraphs. Text that only says what a feature does reads as thin.
- Must include:
  - features the screen does not show (double-click, drag and drop, what happens when nothing is selected)
  - whether an action changes the user's files or data
  - what cannot be undone, and what removes the ability to undo
- Leave out options whose name already explains them; the tooltip covers those. Put the other options in the topic they belong to, not in one options list.
- Write menu, button and option names exactly as on the screen, letter for letter. Name a symbol in words (e.g. "the ? mark").
- Take every shortcut from the app's own shortcut settings, in sentences as well as in the shortcut table (e.g. through a placeholder). A shortcut typed by hand is wrong on another OS.
- Do not describe behavior from memory; §4 step 2 checks it against the code.

## §3 Help and README
- The code is the source for both. The help is the short version for someone using the app; the README holds install steps and longer how-tos.
- Do not copy long README text into the help. Link to the README section instead (e.g. installing an external program).
- The help itself opens without an internet connection; only such links need one.

## §4 Order of work
1. Write the text in one language, the one the user reviews.
2. Check each claim about behavior and each number against the code, noting the code location. Recommended: a reviewer without the writing context (agents.md §6). The user's approval does not replace this step.
3. Show it in the real window and get approval there. Text approved in a document can still be too long or too thin on screen.
4. Then finalize the app's source-language text and translate, in the same commit. If the source language is not the one the user reviewed, it must say the same as the approved text.
5. Match translations by source text, never by position in the file.
6. If a sentence changes after approval, show it to the user again and update its translations.

## §5 Checks (the help task and audit item 17)
- A test shows that, in every language, the names in the help match the screen and no text is left untranslated. It compares with the names in the screen code, not with strings the help or the test itself lists; otherwise it still passes after a name on the screen changes.
- If options change what the help shows, check it with all of them on as well.
- Claims and numbers were checked against the code (§4 step 2).
- Each shortcut in the help was pressed on a real machine for every supported OS. The OS can take a key before the app receives it, and automated tests do not show this. If no machine is available, record that shortcut as unchecked on that OS instead of stating that it works.
- The user approved the text in the real window.
- The help opens offline, and its links point to sections that exist in each language's README.
- A task that changes a feature, a name on the screen or a shortcut updates the help, its translations and the README together. Check this again before a release.
