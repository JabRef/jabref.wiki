|                          |                                                                                                                                   |
|--------------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| **Student**              | [Philip](https://github.com/palukku)                                                                                              |
| **Organization**         | [JabRef e.V.](https://verein.jabref.org/)                                                                                         |
| **Primary repositories** | [JabRef/jabref](https://github.com/JabRef/jabref) & [JabRef/lsp-vscode-extension](https://github.com/JabRef/lsp-vscode-extension) |
| **Project name**         | JabRef for Visual Studio Code (JabRef4VSCode)                                                                                     |
| **Project mentors**      | [@koppor](https://github.com/koppor/), [@InAnYan](https://github.com/InAnYan), [@subhramit](https://github.com/subhramit)         |
| **Project page**         | [Google Summer of Code 2025 Project Page](https://summerofcode.withgoogle.com/programs/2025/projects/6Z6Fqv6g)                    |
| **Status**               | Work in Progress                                                                                                                  |

---

## Project summary

JabRef is a popular open-source bibliography reference manager that helps researchers and academics organize and manage
their references efficiently.
This project aims to develop three things:

- A Cite As You Write (CAYW) endpoint that can be used as an alternative to Better-BibTeX's CAYW feature for Zotero
  which can run alongside JabRef or as a part of JabSrv (JabRefs' HTTP-server, which offers an API for working with the
  bibliographies opened in JabRef).
- A Language Server Protocol (LSP) server that provides different features for editing `.bib`, `.bibtex`, `.md` and `.tex` files
  in editors, including VSCode. Which can run inside JabRef or as a standalone server.
- A VSCode extension that integrates with the LSP server to provide a seamless experience for users working with
  bibliography files in VSCode. The VSCode extension connects to the running LSP server (or can start a standalone
  version if JabRef isn't running) and provides features such as
  integrity checks, hover information, jump to definition, select the key in JabRef (when running) or opening the CAYW
  endpoint.

## Pull requests for the LSP Server

#### [#14260](https://github.com/JabRef/jabref/pull/14260) - Feat: Add definition links for TeX Files

#### [#14162](https://github.com/JabRef/jabref/pull/14162) - Fix: update group and version for JabRef language server

#### [#14096](https://github.com/JabRef/jabref/pull/14096) - Fix: condition to check if jumpToKey is not blank

#### [#14032](https://github.com/JabRef/jabref/pull/14032) - Feat: Add definition links for Markdown Files

#### [#13968](https://github.com/JabRef/jabref/pull/13968) - Chore: Rework json ADR for consistency check options

#### [#13910](https://github.com/JabRef/jabref/pull/13910) - Feat: Add more consistency check options

#### [#13880](https://github.com/JabRef/jabref/pull/13880) - Feat: Add 'unknown' field check to consistency check

#### [#13862](https://github.com/JabRef/jabref/pull/13862) - Fix: Refactor BibtexParser to use ranges of articles and work with them in the LSP instead of string matching

#### [#13697](https://github.com/JabRef/jabref/pull/13697) - Feat: Add Language Server to the UI and add the core integrity/consistency check functionality

#### [#13612](https://github.com/JabRef/jabref/pull/13612) - Feat: Initial implementation of an LSP for integrity checks

## Pull requests for the VSCode Extension

#### [#70](https://github.com/JabRef/lsp-vscode-extension/pull/70) - Feat: Add the ability to call the LSP for tex language files

#### [#69](https://github.com/JabRef/lsp-vscode-extension/pull/69) - Feat: Add keybind for calling the CAYW endpoint

#### [#68](https://github.com/JabRef/lsp-vscode-extension/pull/68) - Feat: Add messages for the user and states to the ui

#### [#63](https://github.com/JabRef/lsp-vscode-extension/pull/63) - Feat: Add logic for connecting to the LSP server or downloading and starting it if it's not running

#### [#61](https://github.com/JabRef/lsp-vscode-extension/pull/61) - Feat: Add the ability to call the LSP for markdown files

#### [#40](https://github.com/JabRef/lsp-vscode-extension/pull/40) - Feat: Add more consistency check options

#### [#31](https://github.com/JabRef/lsp-vscode-extension/pull/31) - Feat: first initial release

#### [#25](https://github.com/JabRef/lsp-vscode-extension/pull/25) - Feat: enhance connection handling and configuration options

#### [#11](https://github.com/JabRef/lsp-vscode-extension/pull/11) - Chore: Port the js current version to typescript

#### [#10](https://github.com/JabRef/lsp-vscode-extension/pull/10) - Feat: Added settings support for enabling/disabling features

### Outside core scope (because it was a new repository)

#### [#30](https://github.com/JabRef/lsp-vscode-extension/pull/30) - Fix: Adapt workflow to test a successful build

#### [#29](https://github.com/JabRef/lsp-vscode-extension/pull/29) - Fix: Adapt pipeline to test a successful build

#### [#28](https://github.com/JabRef/lsp-vscode-extension/pull/28) - Chore: Rename scripts and adapt pipeline for successful builds

#### [#26](https://github.com/JabRef/lsp-vscode-extension/pull/26) - Chore: Add build ci to test for a successful build

#### [#13](https://github.com/JabRef/lsp-vscode-extension/pull/13) - Chore: Add dependabot configuration

#### [#12](https://github.com/JabRef/lsp-vscode-extension/pull/12) - Chore: Add MIT License

## Pull requests for the CAYW Endpoint

#### [#13554](https://github.com/JabRef/jabref/pull/13554) - Feat: Add select entries CAYW feature and command endpoint

#### [#13514](https://github.com/JabRef/jabref/pull/13514) - Fix: Refactor `PushToApplications` and split into logic and GUI

#### [#13478](https://github.com/JabRef/jabref/pull/13478) - Fix: Errors in CAYW endpoint

#### [#13466](https://github.com/JabRef/jabref/pull/13466) - Fix: jbang run failing

#### [#13459](https://github.com/JabRef/jabref/pull/13459) - Fix: jbang jabsrvlauncher build failing

#### [#13447](https://github.com/JabRef/jabref/pull/13447) - Feat: Refine and add more options to the CAYW endpoint

#### [#13185](https://github.com/JabRef/jabref/pull/13185) - Feat: Implement a basic Zotero picker compatible CAYW endpoint

#### [#13183](https://github.com/JabRef/jabref/pull/13183) - Fix: Refactor DatabaseSearcher

### Outside core scope

#### [#13848](https://github.com/JabRef/jabref/pull/13848) - Feat: Add integrity check to cli

#### [#13593](https://github.com/JabRef/jabref/pull/13593) - Chore: add fallback and re-enable `defaultcomeslast` for openrewrite

### Before GSoC

#### [#12783](https://github.com/JabRef/jabref/pull/12783) - Chore: workflow added for detecting changelog modification

#### [#12739](https://github.com/JabRef/jabref/pull/12739) - Fix: changed preferences and keybind search

#### [#12668](https://github.com/JabRef/jabref/pull/12668) - Fix: search and groups in sidebar get disabled when no library is opened  
