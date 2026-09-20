| __Student__            | [Hancong Zhang](https://github.com/pluto-han)                                                                 |
|------------------------|----------------------------------------------------------------------------------------------------------------|
| __Organization__       | [JabRef](https://www.jabref.org/)                                                                                                       
| __Primary repository__ | [JabRef/jabref](https://github.com/JabRef/jabref)                                                                                                |
| __Project name__       | Improved LibreOffice-JabRef integration                               |
| __Project mentors__    | [@Siedlerchr](https://github.com/Siedlerchr), [@subhramit](https://github.com/subhramit), [@ThiloteE](https://github.com/ThiloteE), [@k3KAW8Pnf7mkmdSMPHz27](https://github.com/k3KAW8Pnf7mkmdSMPHz27)                                                                                          |
| __Project page__       | [Google Summer of Code 2026 Project Page](https://summerofcode.withgoogle.com/programs/2026/projects/Aj2w4sr7) |
| __Status__             | Complete                                                                                                 |

## Project summary
A previous [GSoC project](https://github.com/JabRef/jabref/wiki/GSoC-2024-%E2%80%90-Improved-CSL-Support-(and-more-LibreOffice%E2%80%90JabRef-integration-enhancements)) introduced CSL support for JabRef's LibreOffice/OpenOffice integration, making the component more comprehensive and versatile. However, interoperability with other reference management software, such as [Zotero](https://www.zotero.org/), was still limited. Several issues also remained unresolved, including incorrect ordering of numeric citations in footnotes.

Project meta issue - [(#15869)](https://github.com/JabRef/jabref/issues/15869).

This project improves the existing LibreOffice/OpenOffice integration with a focus on Zotero compatibility and citation handling in five main areas:
- Supporting documents containing citations inserted by Zotero.
- Generating Zotero-compatible citations that can be recognized by Zotero.
- Synchronizing citation styles between JabRef and Zotero-compatible documents.
- Ensuring consistent ordering of numeric citations in both the main text and footnotes.
- Extending integration settings to provide users with more configuration options.

### Pull Requests to *main* branch
###### Scope - GSoC
#### [#15867](https://github.com/JabRef/jabref/pull/15867) - JabRef-Zotero Compatibility - A (Support for "Article")

Highlights:
- Implemented support for CSL item-type `journal-article`.
- Designed basic structure of CSL JSON parser and DTO.

#### [#15946](https://github.com/JabRef/jabref/pull/15946) - JabRef-Zotero Compatibility - B (Support other item types)

Highlights:
- Implemented support for other CSL item-types.
- Added a class to store mappings between item types and their fields.

#### [#16210](https://github.com/JabRef/jabref/pull/16210) - JabRef-Zotero Compatibility - C (Insert jabref-entrytype into meta.xml)

Highlights:
- Added `jabref-entrytype` data to meta.xml to preserve JabRef entry types.
- Although reverted in [#16282](https://github.com/JabRef/jabref/pull/16282), it served as a reference for the implementation in [#16358](https://github.com/JabRef/jabref/pull/16358).

#### [#16282](https://github.com/JabRef/jabref/pull/16282) - JabRef-Zotero Compatibility - D (Implement Zotero-parseable reference mark)

Highlights:
- Added Zotero-compatible reference marks and bibliography marks.
- Introduced a preference for switching between JabRef-only and Zotero-compatible mode.
- Added logic to link Zotero citations with matching entries in the JabRef library.

#### [#16358](https://github.com/JabRef/jabref/pull/16358) - JabRef-Zotero Compatibility - E (Introduce operations on meta.xml)

Highlights:
- Added support for reading and inserting user preferences stored in meta.xml.
- Enabled JabRef to detect and synchronize the citation style used by Zotero, and vice versa.

#### [#15706](https://github.com/JabRef/jabref/pull/15706) - Cite multiple entries as a single citation for CSL in-text

#### [#15728](https://github.com/JabRef/jabref/pull/15728) - Add cursor area awareness to CSL citations

#### [#15735](https://github.com/JabRef/jabref/pull/15735) - Extract magic string to constant

#### [#15907](https://github.com/JabRef/jabref/pull/15907) - ADR for entry type and item type mapping selection

#### [#15994](https://github.com/JabRef/jabref/pull/15994) - Update entry type/field mapping

#### [#16025](https://github.com/JabRef/jabref/pull/16025) - Add ADR for preference for the compatiblity mode

#### [#16199](https://github.com/JabRef/jabref/pull/16199) - Add hyperlink in ADR

#### [#16230](https://github.com/JabRef/jabref/pull/16230) - Add no-arg constructor

#### [#16355](https://github.com/JabRef/jabref/pull/16355) - Update ADR title

#### [#16368](https://github.com/JabRef/jabref/pull/16368) - Fix footnote ordering for non-jstyle style types

#### [#16372](https://github.com/JabRef/jabref/pull/16372) - Add "add space before citation" option

#### [#16398](https://github.com/JabRef/jabref/pull/16398) - Fix formatting issues with CSL styles

#### [#16420](https://github.com/JabRef/jabref/pull/16420) - Add existing space-awareness to "add space after citation"

#### [#16457](https://github.com/JabRef/jabref/pull/16457) - Add a space after insersion when there are no texts after a cursor

#### [#16461](https://github.com/JabRef/jabref/pull/16461) - BetterOpenOffice - A [Optimize settings]

#### [#16517](https://github.com/JabRef/jabref/pull/16517) - BetterOpenOffice - B [Reintroduce space after citations + Miscellaneous bug fixes]

#### [#16870](https://github.com/JabRef/jabref/pull/16870) - Add infer style button

#### [#16860](https://github.com/JabRef/jabref/pull/16860) - Move more openoffice setting to preference tab

###### Outside core scope
#### [#16871](https://github.com/JabRef/jabref/pull/16871) - add subset search

#### [#16845](https://github.com/JabRef/jabref/pull/16845) - Select newly added entry

#### [#16928](https://github.com/JabRef/jabref/pull/16928) - Align button in entry editor

#### [#16973](https://github.com/JabRef/jabref/pull/16973) - Improve Entry editor button ergonomics

###### Upstream PRs in scope
#### [#344](https://github.com/michel-kraemer/citeproc-java/pull/344) (citeproc-java) - Add formatting attribute to support more bibliography styles

#### [#269](https://github.com/citation-js/citation-js/pull/269) (citation-js) - Reformat json file

#### [#8172](https://github.com/citation-style-language/styles/pull/8172) (citation-style-language) - Fix typos in a variety of styles

###### Before GSoC
#### [#15107](https://github.com/JabRef/jabref/pull/15107) - Fix: Prevent creating duplicate and empty entry type

#### [#15167](https://github.com/JabRef/jabref/pull/15167) - Fix: Reset External File Type to default

#### [#15168](https://github.com/JabRef/jabref/pull/15168) - Fix: Prevent creating empty or duplicate fields

#### [#15242](https://github.com/JabRef/jabref/pull/15242) - Fix: Unable to remove multiline property from field

#### [#15248](https://github.com/JabRef/jabref/pull/15248) - Fix: exception dialog shows up when moving sidepanel down/up

#### [#15290](https://github.com/JabRef/jabref/pull/15290) - Enhance customization of entry types

#### [#15316](https://github.com/JabRef/jabref/pull/15316) - Extract references from related work section (Part 1)

#### [#15381](https://github.com/JabRef/jabref/pull/15381) - Embed in-text nature in reference marks for CSL citations

#### [#15437](https://github.com/JabRef/jabref/pull/15437) - Persist citation nature in the CSL reference mark

#### [#15463](https://github.com/JabRef/jabref/pull/15463) - Fix CSL files are not removed properly if already exist

#### [#15538](https://github.com/JabRef/jabref/pull/15538) - Fix failed test on Windows

### Other tools developed during GSoC
#### [Zotero-JSON-Extractor](https://github.com/pluto-han/Zotero-JSON-Extractor)
I made this tool to extract the CSL JSON in the .odt file, so that I do not need to look for it manually. This saves a lot of time when doing tests.

#### [Sim-PR-Lifier](https://github.com/pluto-han/Sim-PR-Lifier)
I made this tool to help me review my and other contributors' changes. It helps me to filter core changes, tests and documents, allowing me to focus on reviewing one specific type of change.


### Demos
#### Read and insert Zotero-style reference mark
<img width="1400" height="500" alt="cite" src="https://github.com/user-attachments/assets/ee7d17e9-a69e-4494-894e-6ceed5ab2ebd" />

#### Synchronize styles
<img width="1400" height="500" alt="style" src="https://github.com/user-attachments/assets/0e4b53b9-8bdd-4839-b202-d76a9fcdd449" />

#### Footnote citations
<img width="1400" height="500" alt="footnote" src="https://github.com/user-attachments/assets/c9ad329e-b219-476e-b4e9-8081c94246f7" />

## Future work
- Extend support to fields of more CSL item types. Currently, only the fields of commonly used types are fully supported. 
- Refactor code in OpenOffice component, in order to improve readability and extensibility.
- Rework the settings in OpenOffice component.

## Challenges and learning highlights
Following are the main challenges that I encountered duriung the project:
- Choosing a proper mapping method between JabRef's entry type and CSL JSON's item-type. I tested and examined every methods and finally chose [citation-js](https://github.com/citation-js/citation-js)'s mapping. (see [ADR-64](https://github.com/JabRef/jabref/blob/main/docs/decisions/0064-use-citation-js-mapping.md))
- Deciding whether to add a preference for Zotero-compatiblity mode or not.
- Understanding Zotero's citation logic and how it is implemented in the codebase, and then adapting our code to work with Zotero's logic.
- Understanding the use of LibreOffice's UNO API.

Through overcoming these challenges, I learned much valuable experience in software development, especially:
1. Investigating a bug or an unfamiliar codebase by adding and tracing logs.
2. LibreOffice programming in Java.
3. Communicating and collaborating with a team.
4. Using clear and academic language in documentations and code reviews.

## Code statistics

|        Changes        | **During GSoC** |      **All**        |
|-----------------------|-----------------|---------------------|
| **(+) Lines added**   |      6301       |        8397         |
| **(-) Lines removed** |      1457       |        1683         |  
  
Here is a complete [list of my commits](https://github.com/JabRef/jabref/commits?author=pluto-han) to JabRef (main).

## Blog post
You can check out the blog post [here](https://blog.jabref.org/2026/08/15/Improved-LibreOffice-Intergration/).

## Thanks
I would like to end this report by borrowing Boromir's famous line, with a small twist: "_One does not simply define interoperability._" Designing software is one thing, making it work well with other software is another. Interoperability is rarely something that can be defined once and considered finished. There will always be edge cases to understand, features to improve, and bugs to fix and the implementation details, if interoperability is a desirable outcome, then may have to be propagated across the ecosystem, which can require coordination or even negotiations.

Hence, this project was far from a straightforward journey, there were many decisions, twists and turns. So I sincerely thank my mentors [@Siedlerchr](https://github.com/Siedlerchr), [@subhramit](https://github.com/subhramit), [@ThiloteE](https://github.com/ThiloteE), [@k3KAW8Pnf7mkmdSMPHz27](https://github.com/k3KAW8Pnf7mkmdSMPHz27) for helping me understand the project and giving me guidance in each meetings. This project would not be completed without their technical support, detailed feedback and encouragement. 

Specail thanks to maintainers of [citation-js](https://github.com/citation-js/citation-js) for their entry type <-> CSL item type mapping.
