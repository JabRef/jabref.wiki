| __Student__            | Houssem Nasri                                                |
| ---------------------- | ------------------------------------------------------------ |
| __Organization__       | [JabRef]                                                     |
| __Primary repository__ | [JabRef/jabref]                                              |
| __Project name__       | Implement a Three Way Merge UI for merging BibTeX entries    |
| __Project mentors__    | @Siedlerchr, @calixtus, @koppor et al.                       |
| __Project page__       | [Google Summer of Code 2022 Project Page](https://summerofcode.withgoogle.com/programs/2022/projects/yn3uYVWW) |
| __Status__             | Work in progress                                             |



## Project Summary
Merging duplicates and resolving conflicts is a major use case for JabRef users, according to a 2019 research conducted by JabRef developers [^1]

Currently, both features are implemented using a two-way merge UI. This often leads to a poor user experience as users cannot see the merged entry immediately. 

The goal of this project is to design and implement a new UI concept for merging entries that allow for a three-way merge. As well as implementing additional new features for making the merging process as easy and convenient as possible.

### Pull Requests to *main* branch

###### GSOC Related

####  [#8945](https://github.com/JabRef/jabref/pull/8945) — [GSOC22] - A - Implement a fully functional three way merge UI

In this PR, I completed the first and second milestones listed in my proposal, which include designing and implementing a 3-way merge UI and replacing the existing merge UI with the new one in components that depend on it, which are:

- Duplicate resolver dialog
- External changes resolver dialog
- Merge entries dialog

#### [#9022](https://github.com/JabRef/jabref/pull/9022) — [GSOC22] - B - Implement merging fields in the three way merge UI
#### [#9021](https://github.com/JabRef/jabref/pull/9021) — [GSOC22] - C - Improve the external changes resolver dialog
#### [#9069](https://github.com/JabRef/jabref/pull/9069) — [GSOC22] - D - Test the Three Way Merge UI
#### [#8994](https://github.com/JabRef/jabref/pull/8994) — Fix external group metadata changes are not merged
#### [#9088](https://github.com/JabRef/jabref/pull/9088) — Show a warning in the merge dialog when authors are the same but formatted differently
#### [#9057](https://github.com/JabRef/jabref/pull/9057) — Add the three-way merge changes to CHANGELOG.md 
#### [#9110](https://github.com/JabRef/jabref/pull/9110) — Hide diffs when one of the field values is blank a.k.a no conflict 
#### [#9140](https://github.com/JabRef/jabref/pull/9140) — Clarify the duplicates resolver dialog actions
#### [user-documentation#404](https://github.com/JabRef/user-documentation/pull/404) — Update Merge entries dialog documentation

###### Outside of GSOC

#### [#8874](https://github.com/JabRef/jabref/pull/8874) — Use JDK 15 text blocks to improve injected languages readability
#### [#8892](https://github.com/JabRef/jabref/pull/8892) — Redesign "Manage field names & content" dialog
#### [#8936](https://github.com/JabRef/jabref/pull/8936) — Remember Sidepane width after restart
#### [#8939](https://github.com/JabRef/jabref/pull/8939) — Fix theme switching exception
#### [#8973](https://github.com/JabRef/jabref/pull/8973) — Improve Automatic Field Editor Dialog
#### [#8993](https://github.com/JabRef/jabref/pull/8993) — Sync group view mode and main table
#### [#9150](https://github.com/JabRef/jabref/pull/9150) — Fix missing CSS for some dialogs

### Screenshots

#### The Duplicate Resolver Dialog


| Light Theme  | <img src="https://user-images.githubusercontent.com/21198231/188290779-1c4deb51-80e7-4533-88c9-be9c3a4a02a6.png" width="1280px"></img> |
| :-------------: | :-------------: |
| **Dark Theme** |<img src="https://user-images.githubusercontent.com/21198231/188290784-6b22af2d-3510-415e-ad5c-62822eb66115.png" width="1280px"></img>|

____
#### The External Changes Resolver Dialog

| Light Theme  | <img src="https://user-images.githubusercontent.com/21198231/185716838-33402eeb-c86b-4668-a3e9-0fe5ce7b9fba.png" width="1280px"></img> |
| :-------------: | :-------------: |
| **Dark Theme** |<img src="https://user-images.githubusercontent.com/21198231/185716881-528ded9d-8468-44e5-9077-22b761b833b9.png" width="1280px"></img>|

### Blog Posts
- [GSOC22 — Implement a Three Way Merge UI for merging BibTeX entries](https://blog.jabref.org/#august-13-2022-%E2%80%93-gsoc22-%E2%80%94-implement-a-three-way-merge-ui-for-mer)

### Project plan

#### May 20 - Jun. 12 (2 weeks / Community Bonding)

- Remain in touch with my mentor and ask as many questions as possible.
- Check what is reuseable from import merger dialog of last years GSoC project of btut.
- Work on smaller features and issues to gain a better understanding of the codebase.

#### Jun. 13 - Jul. 3 (3 weeks / Coding officially begins!)

- [x] Milestone 1: Deliver a new UI concept for merging entries (required)
- [x] Create mockups and diagrams e.g. user flow diagram.
- [x] Deliver a design prototype using Figma or another program.
- [x] Discuss UI/UX decisions with the other devs and community members.
- [x] Start implementing the new design in code.

#### Jul. 4 - Jul. 24 (3 weeks)

- [x] Milestone 2: Deliver a fully functional 3-way merge (required)
- [x] Finish implementing the new design in code.
- [x] Implement the three-way merge.
- [x] Improve diff highlighting.

#### Jul. 25 - Aug. 14 (3 weeks)

- [x] Milestone 3: Fix issues related to merging entries (required)
- [x] Merge keywords koppor#12.
- [x] Assign merged entry to all groups of input entries #8024.
- [x] Fix trimmed spaces in merge dialog koppor#371.

#### Aug. 15 - Aug. 28 (2 weeks)

- [x] Milestone 4: Update user documentation and write tests (required)
- [x] Update Find duplicates documentation.
- [x] Update Merge entries documentation.
- [x] Write tests.

#### Aug. 29 - Sep. 12 (2 weeks)

- A Buffer of two weeks is kept for any unpredictable delay

#### Project goals

- [x] Deliver a fully functional 3-way merge #6190.
- [x] Deliver a new UI concept for merging entries.
- [ ] ~~Implement Previous Difference/Next Difference.~~ *(Turns out to be useless as most users don't have that many fields)*
- [ ] ~~Implement synchronized scrolling and make soft-wrap optional.~~ *(It was decided that this is useless)*
- [x] Improve diff highlighting.
- [x] Implement keyword merging as described in koppor#12.

### References
[^1]:
    Simon, Martin K., et al. “Analyzing the Importance of JabRef Features from the User Perspective.” ZEUS. 2019