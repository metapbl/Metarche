# readme — README standard

Only for projects that PRD §5 marks as a public repository. In the plan stage, put a "README update" task right before acceptance and write it to this standard.
Sources: the Standard Readme spec, GitHub "About READMEs", the Shields.io docs. Logos, the number of badge rows and decoration have no standard, so the project decides.
The README languages are set by the project (PRD §5), independent of the language the documents are written in.

## §1 Files and languages
- The default `README.md` is in English. Translations live in the root as `README.{language tag}.md`.
- Record the language list in PRD §5. Recommended set and order:

| Order | Shown in the language line as | File |
|---|---|---|
| 1 | English | `README.md` |
| 2 | 한국어 | `README.ko.md` |
| 3 | 简体中文 | `README.zh-CN.md` |
| 4 | 日本語 | `README.ja.md` |
| 5 | Español | `README.es.md` |
| 6 | Русский | `README.ru.md` |

- If only one language is used, there is no language line and no translation notice.
- When the README changes, change every translation in the same commit. Translations match the English version in sections and badges.

## §2 The top (same shape in every file)
1. Language line — centered, relative links, each language named in that language. No flag emoji (Windows shows them as letters).
   ~~~
   <p align="center">
     <strong>Language:</strong>
     <a href="README.md">English</a> |
     <a href="README.ko.md">한국어</a> |
     <a href="README.zh-CN.md">简体中文</a> |
     <a href="README.ja.md">日本語</a> |
     <a href="README.es.md">Español</a> |
     <a href="README.ru.md">Русский</a>
   </p>
   ~~~
2. In a translation, one line under the language line, in that language, saying it is an AI translation of the English version and the English version prevails (sentences per language in §5).
3. Title — the same as the repository name.
4. Badges (§3).
5. One-line description — under 120 characters, the same sentence as the GitHub repository description (About).

## §3 Shields.io badges
- Put them on a centered line. Use one `style` per line (recommended: `flat-square`).
- Take the default set from the PRD: version, license, main language or runtime, supported OS. How many lines and which extra badges is the project's choice.
- Static badge syntax: `https://img.shields.io/badge/{label}-{message}-{color}?style=flat-square&logo={simple-icons name}` (space is `_`, `-` is `--`).
- Link every badge to where it belongs and give it alt text: version → releases page, license → `LICENSE`, OS → the matching README section.
  ~~~
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue?style=flat-square"></a>
  ~~~
- Dynamic badges such as stars, downloads and releases only for public repositories (a private one shows "repo not found").

## §4 Body
Specific but short. The README is the front door: the path a first-time user follows is exact, and everything deeper lives in `docs/` and is linked. Too long beats too short, but when it grows, move content out instead of cutting it.

- Sections, in this order (leave out what does not apply): what it does and why it is useful (PRD §1) · screenshots (§7) · requirements · install · quick start · usage · project-specific sections · project status · help and contributing · security · credits · license.
- Install: the basic case in a few lines, as copy-paste commands; other platforms and special cases in a short sub-section.
- Quick start: the smallest real example from a fresh install, with the expected output or what the user sees. Use real commands from AGENTS.md that actually run.
- After each code block, say in one sentence what happens when it runs.
- Every command the reader is meant to run sits in its own code block, not inside a sentence (GitHub shows the copy button only on code blocks). If the command differs by OS, give each OS its own block that works when pasted as is, with no "replace this path on macOS" note. A command that is only mentioned may stay in the sentence.
- Project status: what is tested and where, what is not tried yet, how much it may still change. Name a virtual machine or a CI runner as such, not as a real device.
- Help and contributing: where to ask questions and report bugs, whether pull requests are accepted and on what terms, and the commands a contributor must run (tests, linters).
- Security: how to report a vulnerability privately (e.g. GitHub private vulnerability reporting), never in a public issue.
- When a section turns into a tutorial, a how-to guide, reference or explanation beyond what a first-time user needs, move it to `docs/`, one kind per document, and link it from the README.
- Link files inside the repository with relative links. Leave no broken links.
- Put the license section last and give it as an SPDX identifier (e.g. `MIT`, `LGPL-2.1-or-later`).
- Never include: secrets, real IP addresses, host or device names, personal data, internal paths (docs/SECURITY_POLICY.md §3 and §7).

## §5 Translation notice sentences
| File | Sentence |
|---|---|
| `README.ko.md` | 이 문서는 영어판을 AI로 번역한 것입니다. 내용이 다르면 영어판을 따릅니다. |
| `README.zh-CN.md` | 本文档由 AI 从英文版翻译而来。如有出入，以英文版为准。 |
| `README.ja.md` | この文書は英語版を AI で翻訳したものです。内容が異なる場合は英語版に従ってください。 |
| `README.es.md` | Este documento es una traducción automática con IA de la versión en inglés. Si hay diferencias, prevalece la versión en inglés. |
| `README.ru.md` | Этот документ переведён с английской версии с помощью ИИ. При расхождениях ориентируйтесь на английскую версию. |

## §6 Checks (the README update task and audit item 16)
- Every file in the language line exists, and each translation has as many `##` headings and badges as the English version.
- Actually run the install and usage commands (dangerous commands: check they exist only). Follow the quick start from a fresh clone and compare with the expected output it shows.
- Search every language file for commands left inside sentences (e.g. `winget install`, `brew install`, `apt install`, `pip install`) and for code blocks that only work on one OS without saying so.
- The project status, help and contributing, and security sections exist and are current (status matches what was actually tested).
- Every file a relative link points to exists.
- Open the badge images. For badges with `logo=`, confirm the logo actually shows (an icon dropped from the set disappears silently).
- In-page links (`#heading`) use each translation's own headings.
- Search for the §4 forbidden information and show there is none.
- If §7 applies: every image exists, is at most 2 MB and has alt text; it was regenerated after the last change to the screens it shows; opening each one shows none of the §4 forbidden information; third-party assets have an attribution line.
- If §8 applies: its checks passed, and the README names only the OS versions and CPU types they passed on.

## §7 Screenshots
Only when PRD §5 says the project has a screen users see (GUI, web page, TUI, or terminal output that shows the tool better than words).
- Place: a `## Screenshots` section right after "what it does". Every translation uses the same images.
- Generate them, do not capture by hand: a script or test option in the repository renders the screens with sample data and writes the image files. Rerun it whenever the screens it shows change, and list the command in AGENTS.md.
- Sample data only: no real names, IP addresses, host or device names, file paths, accounts or personal data on screen (§4). A hand capture needs this check on every frame, which is why generation is the default.
- Third-party assets in the images (pictures, media, icons): public domain or a license that allows it, with a one-line attribution under the images.
- Format: PNG for a still screen; a short looping animation (e.g. GIF) for a flow, showing the main path in a few scenes. Store under `docs/images/`, at most 2 MB per file. Give every image alt text that says what happens in it.
- When an image's content changes, change its file name (e.g. a `-v2` suffix) and the links. GitHub serves README images through a cache that keeps showing the old image under the same name.
- If the app has light and dark themes, show both side by side in a table, light on the left and dark on the right.

## §8 Building the app on the user's own computer
Only when the PRD says that no finished app is distributed for an OS (e.g. macOS without signing and notarization) and that users build it themselves.
- One paste does everything: it installs what is missing, gets the source, builds the app, puts it where apps belong and opens it. Never split it into steps the user types one by one. The same command works on every CPU type the README lists.

In the README, in this order:
1. Before the command: what must be installed first, the supported OS versions, and any step that takes long, looks stuck or asks for a password. People follow a README from the top, so a prerequisite below the command is read after the error.
2. The command, alone in its code block.
3. After it: what the script installs and where the app goes, how to update, that the app is not signed, and that it is meant for the computer that built it.
4. The steps for running from source instead.

The script:
- It lives in the repository, so users can read it before running it. If it is piped into a shell, wrap it in a function called on the last line, so a cut-off download runs nothing.
- It stops with a clear message if the OS version is not supported or the app is running. Running it again updates the app.
- It checks the signature or a pinned hash of every installer and program it downloads directly.
- It builds the latest release, or the README says that it builds the development branch.

The app:
- Settings and logs live outside the app bundle; otherwise the next build deletes them.
- An app opened from the desktop does not see the shell's PATH. Look for external programs in their usual install folders too.

Checks:
- Run the README command on a clean system without the tools it installs. CI runners already have many of them, so hide those or the install steps are skipped and never tested.
- Run it again: the app is updated and the settings are kept. Then open and quit the built app.
- An OS version or CPU type that was not tried is listed as not tried.
