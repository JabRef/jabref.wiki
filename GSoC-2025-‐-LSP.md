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

- A Cite As You Write (CAYW) endpoint that can be used as an alternative to Better-BibTeX's CAYW feature for Zotero.
- A Language Server Protocol (LSP) server that provides different features for editing `.bib`, `.bibtex` and `.md` files
  in editors, including VSCode.
- A VSCode extension that integrates with the LSP server to provide a seamless experience for users working with
  bibliography files in VSCode.

## Pull requests regarding the LSP Server

#### [#14162](https://github.com/JabRef/jabref/pull/14162) - fix: update group and version for JabRef language server
#### [#14096](https://github.com/JabRef/jabref/pull/14096) - fix condition to check if jumpToKey is not blank
#### [#14032](https://github.com/JabRef/jabref/pull/14032) - LSP add definition links for Markdown
#### [#13968](https://github.com/JabRef/jabref/pull/13968) - Rework json adr for consistency check options
#### [#13910](https://github.com/JabRef/jabref/pull/13910) - add more consistency check options
#### [#13880](https://github.com/JabRef/jabref/pull/13880) - Add unknown field to lsp consistency check
#### [#13862](https://github.com/JabRef/jabref/pull/13862) - LSP Refactor to use ranges instead of string matching
#### [#13697](https://github.com/JabRef/jabref/pull/13697) - Add Language Server to the UI and add the integrity/consistency check
#### [#13612](https://github.com/JabRef/jabref/pull/13612) - Initial start of implementing a LSP for integrity checks

## Pull requests regarding the VSCode Extension

#### [#61](https://github.com/JabRef/lsp-vscode-extension/pull/61) - add markdown support
#### [#40](https://github.com/JabRef/lsp-vscode-extension/pull/40) - add more Consistency Options
#### [#31](https://github.com/JabRef/lsp-vscode-extension/pull/31) - initial release
#### [#25](https://github.com/JabRef/lsp-vscode-extension/pull/25) - enhance connection handling and configuration options
#### [#11](https://github.com/JabRef/lsp-vscode-extension/pull/11) - Ports the current version to typescript
#### [#10](https://github.com/JabRef/lsp-vscode-extension/pull/10) - add settings support

### Outside core scope (because it was a new repository)

#### [#30](https://github.com/JabRef/lsp-vscode-extension/pull/30) - adapt workflow
#### [#29](https://github.com/JabRef/lsp-vscode-extension/pull/29) - adapt pipeline
#### [#28](https://github.com/JabRef/lsp-vscode-extension/pull/28) - rename scripts
#### [#26](https://github.com/JabRef/lsp-vscode-extension/pull/26) - Add build ci
#### [#13](https://github.com/JabRef/lsp-vscode-extension/pull/13) - adds dependabot configuration
#### [#12](https://github.com/JabRef/lsp-vscode-extension/pull/12) - Adds MIT License


## Pull requests regarding the CAYW Endpoint
#### [#13554](https://github.com/JabRef/jabref/pull/13554) - add select entries cayw feature and command endpoint
#### [#13514](https://github.com/JabRef/jabref/pull/13514) - Refactor PushToApplications and split into logic and GUI
#### [#13478](https://github.com/JabRef/jabref/pull/13478) - Fix errors in cayw endpoint
#### [#13466](https://github.com/JabRef/jabref/pull/13466) - fix jbang run failing
#### [#13459](https://github.com/JabRef/jabref/pull/13459) - fixes jbang jabsrvlauncher build failing
#### [#13447](https://github.com/JabRef/jabref/pull/13447) - Refine CAYW Endpoint
#### [#13185](https://github.com/JabRef/jabref/pull/13185) - Implement a Zotero Picker compatible CAYW Endpoint
#### [#13183](https://github.com/JabRef/jabref/pull/13183) - Refactor Databasesearcher

### Outside core scope

#### [#13848](https://github.com/JabRef/jabref/pull/13848) - Add integrity check to cli
#### [#13593](https://github.com/JabRef/jabref/pull/13593) - add fallback and reenable defaultcomeslast

### Before GSoC

#### [#12783](https://github.com/JabRef/jabref/pull/12783) - workflow added for detecting changelog modification
#### [#12739](https://github.com/JabRef/jabref/pull/12739) - changed preferences and keybind search (issue #12647)
#### [#12668](https://github.com/JabRef/jabref/pull/12668) - Fix that search and groups in sidebar get disabled when no library is opened #12657  
