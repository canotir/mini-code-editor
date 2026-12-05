# Mini Code

> This content was generated with AI support (Claude, Anthropic) and subsequently checked and, where necessary, revised by a human. Examine it before use.

A small code editor in one HTML file. It looks and works like a simple version of Visual Studio Code (VS Code): an explorer on the left, an editor with tabs in the middle, and search across all files.

![Mini Code with the comments panel: comments with kinds and priorities, a question from Claude that waits for an answer, and a comment that Claude resolved](docs/images/comments.png)

*Screenshot with sample content, made automatically with a headless browser.*

You can use Mini Code in two modes:

- **Claude artifact mode.** The skill `mini-code` publishes the page as an artifact on claude.ai with a project database. Then Claude can read and write the same files, and you can add comments to code for Claude. Refer to [Install or update](#install-or-update).
- **Browser-only mode.** Open `skill/mini-code/assets/index.html` in a browser. The files stay in the storage of your browser. Refer to [Browser-only mode](#browser-only-mode).

## Install or update

Send this prompt to Claude in a chat on claude.ai. The chat must have a shell that can reach GitHub. Use the same prompt for an update of the skill.

```text
Install or update the Claude skill mini-code from https://github.com/canotir/mini-code-editor.
1. Find the newest release tag vX.Y.Z (no suffix) with git ls-remote. Clone this tag into a new, empty folder. Do not use a branch.
2. Check that skill/mini-code/SKILL.md exists and has the line "Jelk-package: mini-code@X.Y.Z" with the version of the tag. If not, tell me and stop.
3. Make the file mini-code.skill: a ZIP file of the folder skill/mini-code, with the folder mini-code/ at the top level.
4. Send me the file. Tell me the version and the files in it.
```

Then do these steps:

1. Save the skill from the file card. If the card cannot save skills, download the file and upload it in **Customize > Skills**. If the upload refuses the extension `.skill`, rename the file to `mini-code.zip`.
2. Type `/mini-code new` to publish a new Mini Code page, or `/mini-code update` to update your pages. Your files and comments stay.

Read `CHANGELOG.md` before an update. A prompt cannot save a skill for you. You always save it yourself.

> [!NOTE]
> Up to version 0.7.0, the jelk package manager installed this package. jelk no longer installs or updates packages. Your pages and their data stay. Install the skill with the prompt above, then type `/mini-code update`. The old skill tells you to use `/jelk update mini-code`: do not use this command anymore.

The skill [jelk](https://github.com/canotir/jelk) shows all your jelk packages and their versions on one page.

### Browser-only mode

Mini Code has no dependencies and no build step.

1. Download `skill/mini-code/assets/index.html`.
2. Open it in a current browser (Chrome, Edge, Firefox or Safari).

If the database is not available, the page starts in browser-only mode. The status bar then shows "Browser storage only". In this mode the files stay only in your browser, and Claude cannot read them.

## Skill commands

The skill folder is `skill/mini-code/`. It contains the skill (`SKILL.md`), the page (`assets/index.html`), the rules for Claude (`references/`) and the page script (`scripts/page_check.py`).

| Command | Function |
|---|---|
| `/mini-code new` | Publish a new Mini Code page with its database |
| `/mini-code open` | Show the open comments and the newest changeset of one project, and continue the work |
| `/mini-code list` | List your Mini Code pages and their versions, compared with the skill. Changes nothing |
| `/mini-code update` | Update your Mini Code pages to the version of the skill. Asks before each page. Your files and comments stay |
| `/mini-code` | Ask which of the commands above you want |

The skill publishes only its own page, without changes. It updates only pages that are older than the skill, and it asks before each page. The update replaces the page file: changes that you made to the page file yourself are lost. After each publish, the skill compares the page on claude.ai with its own file. `references/integration.md` tells Claude how to read and change a project.

## Use

The shortcuts work with all keyboard layouts on Windows, Linux and macOS. Mini Code does not use Alt or Option shortcuts, because these keys type characters on many layouts (for example AltGr or Option+N).

To see all commands, press `Ctrl+Shift+P` (macOS: `⌘⇧P`) or `F1`. The command palette also shows the shortcuts.

| Action | Windows and Linux | macOS |
|--------|-------------------|-------|
| Show all commands | `Ctrl+Shift+P` or `F1` | `⌘⇧P` or `F1` |
| Go to file | `Ctrl+P` | `⌘P` |
| Go to line | `Ctrl+G` | `⌃G` |
| Save · save all | `Ctrl+S` · `Ctrl+Shift+S` | `⌘S` · `⌘⇧S` |
| Find in this file | `Ctrl+F` | `⌘F` |
| Search in files · replace in files | `Ctrl+Shift+F` · `Ctrl+Shift+H` | `⌘⇧F` · `⌘⇧H` |
| Toggle line comment | `Ctrl+/` or `Ctrl+#` | `⌘/` or `⌘#` |
| Toggle sidebar | `Ctrl+B` | `⌘B` |
| New file | `Ctrl+K` then `N` | `⌘K` then `N` |
| Close tab | `Ctrl+K` then `W` | `⌘K` then `W` |
| Previous tab · next tab | `Ctrl+K` then `←` · `→` | `⌘K` then `←` · `→` |
| Comment on the selection (artifact mode) | `Ctrl+K` then `C` | `⌘K` then `C` |
| Toggle comments panel (artifact mode) | `Ctrl+K` then `M` | `⌘K` then `M` |
| Rename · delete (in the explorer) | `F2` · `Del` | `F2` · `⌘⌫` |

Notes:

- On German keyboards, use `Ctrl+#` to toggle a line comment, as in VS Code.
- Shortcuts use the letter that is printed on the key. Thus they also work with AZERTY and QWERTZ layouts.
- Some browsers keep a shortcut for themselves (for example `Ctrl+W`, `⌘W`, `Ctrl+N`). For this reason, Mini Code uses `Ctrl+K` chords. All commands are also in the command palette.

## Features

- Explorer: create, rename, delete and move files and folders. Move them with drag and drop. Import files or a full folder.
- Editor: tabs, line numbers, syntax colors for 15 languages ([list](#supported-languages)), indent and outdent, auto-indent, line comments, undo for each tab.
- Command palette with all commands (`Ctrl+Shift+P`, `⌘⇧P` or `F1`). Go to file and go to line.
- Find and replace in the current file (`Ctrl+F`).
- Search and replace in all files (`Ctrl+Shift+F`): match case, whole word, regular expressions, files to include and to exclude.
- Light and dark theme. Layout for phones.
- Claude artifact mode only: live updates, a conflict bar with a compare view, and comments on selected text (`Ctrl+K` then `C`; macOS: `⌘K` then `C`).
- Claude artifact mode only, from version 0.5.0:
  - File history: the last 5 revisions of each file. Compare a revision with the current text and restore it. Restore deleted files.
  - Activity: one changeset for each Claude turn, with the changed files, comments, test results, open points and items not tested. Review the diff of a changeset and undo it. Apply or reject a proposal.
  - Change markers: a dot marks files that changed since you opened them the last time. The markers are kept for each person and work across devices.
  - Path rules in the Explorer menu: read-only for Claude, focus files for Claude, and pinned files at the top.
  - Comment kinds (note, question, bug, to-do, idea), priorities, "Waiting for you" and "Waiting for Claude", a kind filter, and sorting.
- Claude artifact mode only, from version 0.7.0:
  - Data model version in the project database. A page that is older than the data opens read-only, so it cannot damage data of a newer version. Refer to [skill/mini-code/references/data-notes.md](skill/mini-code/references/data-notes.md).
- From version 1.0.0: the skill contains the page. It publishes and updates the page without a download.

## Supported languages

Mini Code shows syntax colors for these languages. It finds the language from the file extension or the file name.

| Language | File extensions and file names |
|----------|--------------------------------|
| C and C++ (also Arduino) | `.c` `.h` `.cpp` `.cc` `.hpp` `.ino` |
| Python | `.py` |
| JavaScript | `.js` `.mjs` `.cjs` `.jsx` |
| TypeScript | `.ts` `.tsx` |
| Java | `.java` |
| Go | `.go` |
| Rust | `.rs` |
| Shell | `.sh` `.bash` `.zsh`, `Makefile`, `Dockerfile`, `.gitignore`, `.bashrc` |
| HTML and XML | `.html` `.htm` `.xml` `.svg` `.vue` |
| CSS | `.css` `.scss` |
| JSON | `.json` |
| Markdown | `.md` `.markdown` |
| INI | `.ini` `.cfg` `.conf` |
| TOML | `.toml` |
| YAML | `.yml` `.yaml` |

Mini Code shows all other files as plain text. You can edit and search them.

The syntax colors are simple. They show comments, strings, numbers, keywords and function calls. For HTML they also show tags and attributes. For Markdown they also show headings, lists and code. Mini Code does not analyze the code. For `Makefile` and `Dockerfile`, it uses the shell colors as an approximation.

The user interface is in English only.

## Screenshots

All screenshots show sample content. They were made automatically with a headless browser.

| | |
|---|---|
| ![Comment box at a selection in main.cpp](docs/images/write-comment.png) | ![Search panel with a replace preview across files](docs/images/search-replace.png) |
| Comment on selected text. Each comment gets a number, such as #4. | Search and replace in all files, with a preview of each change. |
| ![Command palette with all commands and their shortcuts](docs/images/command-palette.png) | ![Comments panel with open and resolved comments](docs/images/comments.png) |
| The command palette shows all commands and their shortcuts. | Claude replies to comments and resolves them. |
| ![Activity panel with two changesets from Claude: changed files, comments, test result, open points and items not tested](docs/images/activity.png) | ![Review of a changeset: the diff of each changed file and the Undo button](docs/images/review.png) |
| Activity shows one changeset for each Claude turn (version 0.5.0). | Review the diff of a changeset and undo it. |
| ![Explorer with a pinned file, change markers, a lock icon and the menu with the path rules](docs/images/explorer-rules.png) | |
| Dots mark changed files. The Explorer menu sets the path rules. | |

## Limits

- Browser-only mode keeps the files in the local storage of one browser. The limit is approximately 5 MB. Other devices cannot see the files. Make backups.
- Mini Code has no terminal and no Git integration.
- The page cannot start downloads in the claude.ai artifact frame. Use the **Copy** button.
- If a newer version of Mini Code changed the data of a project, an older page can only read that project. Update the page with `/mini-code update`.
- The publish tool makes Claude read the full page file (about 175 KB). A publish or an update uses a large part of the chat context.

## Tests

The tests were done manually and with automated browser scripts (Playwright and headless Chrome) during development. The repository does not contain test scripts at this time.

## Disclaimer

Mini Code is an independent hobby project. It is not affiliated with, sponsored by or endorsed by Microsoft. Visual Studio Code and VS Code are trademarks of Microsoft Corporation. Mini Code does not contain code, icons or other assets from Visual Studio Code.

## License

MIT. Refer to [LICENSE](LICENSE). Mini Code uses no external code, fonts or images. Refer to [NOTICE.md](NOTICE.md).

## AI disclosure

This content was generated with AI support (Claude, Anthropic) and subsequently checked and, where necessary, revised by a human.

- Claude (Anthropic) wrote most of the code and the documentation.
- A human specified the requirements, tested the editor and examined the result.
- Claude made the screenshots automatically with a headless browser. They show sample content. They are not edited.
- Examine the code before you use it for important work.
