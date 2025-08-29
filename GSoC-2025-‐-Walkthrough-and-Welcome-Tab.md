| **Student**            | [Yubo Cao](https://www.yubo-cao.com/)                                                                                                                                                                                           |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Organization**       | [JabRef](https://github.com/JabRef)                                                                                                                                                                                                                        |
| **Primary repository** | [JabRef/jabref](https://github.com/JabRef/jabref)                                                                                                                                                                                                                 |
| **Project name**       | Improved walkthrough and welcome tab                                                                                                                                                                                            |
| **Project mentors**    | [@Siedlerchr](https://github.com/Siedlerchr), [@calixtus](https://github.com/calixtus), [@Houssem Nasri](https://github.com/HoussemNasri), [@ThiloteE](https://github.com/ThiloteE), [@subhramit](https://github.com/subhramit) |
| **Project page**       | [Google Summer of Code 2025 Project Page](https://summerofcode.withgoogle.com/programs/2025/projects/ae6W329p)                                                                                                                      |
| **Status**             | Complete                                                                                                                                                                                                                        |

## Project summary

JabRef is a free, open-source reference manager that has been evolving since 2003. Over the years, our community has continuously added new features to help users manage their references more efficiently. However, some of these features can be challenging for new users to discover, and the default settings for certain features cannot be determined without prior knowledge of a user's intended use case for JabRef. To address such challenges (*e.g.,* [#12664](https://github.com/JabRef/jabref/issues/12664) and [#9491](https://github.com/JabRef/jabref/issues/9491)), walkthroughs and a welcome tab have been created to help new users get started with JabRef without needing to read through the entire documentation.

Refined project issue—[#12272](https://github.com/JabRef/jabref/issues/12272).

This project implements the following features:

1.  **Walkthroughs**:
    -   Setting the main file directory
    -   Customizing the entry table
    -   Linking PDF/external files to entries (e.g. through the built-in full-text download, URL download, and directly by dragging-and-dropping the file)
    -   Grouping entries in a library
    -   Searching through the library using basic full-text search and advanced Lucene syntax
2.  **Welcome Tab**:
    -   Responsive layout
    -   Quick settings:
        -   Set the main file directory
        -   Change JabRef's visual theme
        -   Optimize JabRef for large libraries
        -   Toggle whether citation key should be shown in the entry table
        -   Configure push to application
        -   Configure web search services (such as JabRef checking for updates, web search, Mr. DLib, Grobid and more)
    -   Walkthroughs can be directly opened from the welcome tab, making it easier for new users to get started with JabRef.
    -   Donation Prompt

## Pull Requests to _main_ branch:

### Scope—GSoC

#### [#13182](https://github.com/JabRef/jabref/pull/13182)—Implementation of walkthrough infrastructure

- Implemented walkthrough infrastructure that contains a:
  - Declarative API to create new walkthroughs
  - A walkthrough renderer that can robustly resolve the node that needs to be highlighted, revert to the previous state if the user clicks outside the walkthrough, and handle the case where the node is not visible in the current view

#### [#13595](https://github.com/JabRef/jabref/pull/13595)—Walkthrough Fixes

- Adapted an entirely event-driven approach to render walkthroughs, instead of using a `Timeline` to poll the node in the event tree every 50ms
- Supported more robust walkthrough creation that may involve modifying JabRef's state, such as changing the library or search settings

#### [#13679](https://github.com/JabRef/jabref/pull/13679)—Add more walkthroughs, donation prompt, and responsive layout for welcome tab

- File search and group-adding walkthroughs were implemented
- A donation prompt that would show up annually on the welcome tab was implemented
- Made the welcome tab responsive and changed it from a two-column to a one-column layout for small screens

#### [#13407](https://github.com/JabRef/jabref/pull/13407)—Welcome tab

- Initial refinement of the welcome tab that includes quick settings and a two-column layout

#### [#13763](https://github.com/JabRef/jabref/pull/13763)—Memory leak and bug fixes

### Outside core scope

#### [#13194](https://github.com/JabRef/jabref/pull/13194)—Add Markdown rendering to AI Chat

- Used Flexmark to render Markdown in AI Chat
- Used `rangeShape` to implement a selectable `TextFlow`

#### [#13386](https://github.com/JabRef/jabref/pull/13386)—Dark Titlebar

- Made JabRef's title bar adapt to the system theme

#### [#13192](https://github.com/JabRef/jabref/pull/13192)—Update Gradle Properties

### Before GSoC

#### [#12880](https://github.com/JabRef/jabref/pull/12880)—Add support for LTWA (issue #12276)

- Used Antlr4 to build a title parser
- Implemented support for abbreviating journal titles using ISO 4's [List of Title Words Abbreviations (LTWA)](https://www.issn.org/services/online-services/access-to-the-ltwa/`)

#### [#12978](https://github.com/JabRef/jabref/pull/12978)—Update documentation images and fix spelling

- Updated the getting started guide for new developers

#### [#13764](https://github.com/JabRef/jabref/pull/13764)—Fix theme manager

- A universal patch to the theme management subsystem was implemented

#### [#13783](https://github.com/JabRef/jabref/pull/13783)—Improve error console look and feel

#### [#13786](https://github.com/JabRef/jabref/pull/13786)—Improve add buttons look and feel

Here is a complete [list of my commits](https://github.com/JabRef/jabref/commits?author=Yubo-Cao) to JabRef (main).

## Screenshots

Welcome tab in light theme.

<img alt="Welcome tab in light theme" src="https://github.com/user-attachments/assets/5a09065b-e80e-4d6e-98b1-9fc835118a4e" />

Welcome tab in dark theme.

<img alt="image" src="https://github.com/user-attachments/assets/22d94235-af37-47c3-8056-443eb12f2a2a" />

Link PDF to entry walkthrough:

![link-pdf-walkthrough](https://github.com/user-attachments/assets/dfda3fd1-bcdb-4bf7-b8e3-d2f04a3d73e1)

Change theme quick settings dialog:

![change-theme-settings](https://github.com/user-attachments/assets/697f3d96-9da2-4405-b1b5-539b4c1fdb1b)

## Challenges and learning highlights

Many challenges were encountered during the project, but the most significant were as follows:

1. It was not possible to debug unit tests in Windows because Gradle's long-path mitigation failed to shorten the command line sufficiently to work within Windows's character limit ([#34003](https://github.com/gradle/gradle/issues/34003)).
2. JavaFX's `Platform.runLater` cannot deterministically schedule a task to run on the JavaFX application thread, which not only led to bugs that were not easily reproducible but also made it difficult to debug state transition errors in the walkthrough renderer, especially after switching to a purely event-driven approach ([#13595](https://github.com/JabRef/jabref/pull/13595)).
3. JavaFX's `onMouseClicked` is not as robust as a HTML button's `onClick`. Instead, it can be overridden by a variety of other events, such as `onAction`, event filters, and `onMousePressed` (note: a click is only triggered after a press and release is left unconsumed). As such, to maintain the generality of the walkthrough renderer, it was necessary to read JavaFX's source code and understand how to write an `EventDispatcher`.
4. Stylesheets applied to a JavaFX window do not inherit from the parent window's stylesheet, which requires pop-up windows to have case-by-case styling.

As a result of overcoming these challenges (and many others), I have learned a lot about JavaFX and how to debug JavaFX applications. But perhaps the more important learning highlights are:

1. Working with teams across different time zones and communicating effectively with my mentors, other contributors, and the community.
2. Asking for assistance when needed and presenting my work in ways that are easy to understand and follow during the weekly meetings.

Those learning would not have been possible without the unwavering supports from my mentors. I would like to express my gratitude to my exceptional mentors, including [@Siedlerchr](https://github.com/Siedlerchr), [@calixtus](https://github.com/calixtus), [@Houssem Nasri](https://github.com/HoussemNasri), [@ThiloteE](https://github.com/ThiloteE), and [@subhramit](https://github.com/subhramit), for their guidance and support throughout this journey.

## Blog

The blog page can be found at [Introducing JabRef's New Walkthrough and Welcome Tab](https://blog.jabref.org/2025/08/14/walkthrough-and-welcome-tab/)