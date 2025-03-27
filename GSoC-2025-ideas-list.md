# JabRef in Google Summer of Code 2025

JabRef is a powerful, open-source, cross-platform citation and reference management tool designed to help researchers stay organized and efficient. With JabRef, you can effortlessly collect, organize, and manage your literature sources, giving you more time to focus on what truly matters: your research.

By contributing to JabRef, you contribute to advancing global research. Trusted by over 10,000 researchers worldwide, JabRef plays a vital role in shaping the future of academic and scientific discovery. Your skills and creativity can help push the boundaries of what JabRef can achieve.

Built in Java, JabRef is designed with a strong emphasis on high-quality, modern, and maintainable code. As a contributor, you’ll have the opportunity to enhance your technical skills, deepen your understanding of Java development, and learn best practices in open source collaboration. Whether you're a beginner or an experienced developer, working on JabRef will help you grow as a programmer while making a meaningful impact on a tool that supports researchers around the globe.

<!-- Why JabRef participates in GSoC -->

We are passionate about open source and pride ourselves on fostering collaboration within a diverse and inclusive community. JabRef is dedicated to providing a welcoming environment for newcomers to open source, making it an ideal starting point for anyone eager to contribute. With [four successful years](https://www.gsocorganizations.dev/organization/jabref-e.v./) of [Google Summer of Code (GSoC)](https://summerofcode.withgoogle.com/) participation, we’ve achieved significant milestones in enhancing JabRef as a user-friendly research tool. Each project has been a meaningful step toward empowering researchers worldwide. As a GSoC participant with JabRef, you'll have the opportunity to grow your technical skills, coding expertise, and open source experience. Beyond the invaluable learning, participants receive a stipend from Google and gain access to a global professional network that can open doors for their future.

Below, you’ll find some project ideas to inspire your contributions to JabRef through GSoC. We’ve also included links to provide more background information and context.

### Links

- [What is Google Summer of Code?](https://google.github.io/gsocguides/student/index)
- [GSoC timeline](https://developers.google.com/open-source/gsoc/timeline) 
  - latest proposal deadline: TBA
  - coding until: TBA 18:00 UTC (can be extended under conditions)
- [GSoC stipends](https://developers.google.com/open-source/gsoc/help/student-stipends?hl=en): starting at 750 USD, depending on the country.
- [Google's guide on making first contact](https://google.github.io/gsocguides/student/making-first-contact)
- [Checklist for items contained in the proposal](https://github.com/JabRef/jabref/wiki/GSoC-Application)
- [Google's guide on wrting a good proposal](https://google.github.io/gsocguides/student/writing-a-proposal)

(All summarized information is tentative. The definitive information is on the linked pages.)

## Projects

This page lists a number of **ideas** for potential projects to be carried out by the persons participating in Google Summer of Code 2025. This is by no means a closed list, so the possible contributors can **feel free to propose alternative activities related to the project** (the [list of feature requests](http://discourse.jabref.org/c/features) and the [GitHub issue tracker](https://github.com/JabRef/jabref/issues) might serve as an additional source of inspiration). Students are strongly encouraged to discuss their ideas with the developers and the community to improve their proposal until submission (e.g., using the [Gitter Channel](https://gitter.im/JabRef/jabref) or the [forum](http://discourse.jabref.org/)). It's also a good idea to start working on [one of the smaller issues](https://github.com/JabRef/jabref/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) to make yourself familiar with [the contribution process](https://github.com/JabRef/jabref/blob/master/CONTRIBUTING.md).
Successful pull requests increase the chance of being accepted as a mentee.



### Improve handling of ancient documents by OCR and AI

JabRef, a comprehensive literature management software, currently supports both handling metadata and text-based PDF documents. However, a significant limitation arises with scanned PDFs, particularly historical articles, which are not text-searchable due to their image-based format. This project aims to bridge this gap by integrating advanced OCR (Optical Character Recognition) technology, enabling full-text search in scanned PDFs.

**Useful links:**

- A Document AI Package: https://github.com/deepdoctection/deepdoctection
- Hand-written text recognition in historical documents: https://github.com/githubharald/SimpleHTR#handwritten-text-recognition-with-tensorflow
- Java OCR with Tesseract: [Baeldung Guide](https://www.baeldung.com/java-ocr-tesseract)
- OCRmyPDF Installation and Usage: [GitHub Repository](https://github.com/ocrmypdf/OCRmyPDF#installation)
- ChatOCR and ChatGPT Integration: [Blog Article](https://www.blogmojo.de/chatgpt-plugin/chatocr/)
- AI-Powered OCR: [Addepto Blog](https://addepto.com/blog/ai-powered-ocr-optical-character-recognition-enhancing-accuracy-and-efficiency-in-document-analysis/)
- Tika OCR Integration: [Apache Tika Wiki](https://cwiki.apache.org/confluence/display/tika/tikaocr)
- Tesseract OCR Library: [Official Documentation](https://tesseract-ocr.github.io/)
- Surya AI powered SOTA OCR, better than Tesseract but coded in python https://github.com/VikParuchuri/surya

**Some aspects:**

1. Add an option to call an OCR engine from JabRef, e.g., cloud based or local installs
2. Define a common interface to support multiple OCR engines
3. Provide a good default set of settings for the OCR engines
4. Support expert configuration of the settings
5. Add the extracted text as a layer to the pdf so that Apache Lucene can parse it
6. Add an option to further process the text with Grobid for training and metadata extraction

**Expected outcome:**

A) Develop a common interface within JabRef to accommodate multiple OCR engines, ensuring flexibility and expandability.
B) Enable expert users to fine-tune OCR settings, catering to specific needs or document formats.  
C) Incorporate the OCR-extracted text as a searchable layer in PDFs, allowing Apache Lucene to index and look for the content. 

**Skills required:**

- Proficiency in Java programming.
- A keen interest and curiosity in document processing and AI technologies.

**Possible mentors:**

[@Siedlerchr](https://github.com/Siedlerchr), [@InAnYan](https://github.com/InAnYan/), [@calixtus](https://github.com/calixtus)

**Project size:**

175h (medium)

### **Integrating JabRef's Integrity Check with VS Code via Language Server Protocol (LSP)**

**Synopsis**

JabRef is a widely used open-source reference manager supporting BibTeX and BibLaTeX. One of its features is the *Integrity Check*, which helps users identify potential issues in their bibliographic entries. This project aims to leverage JabRef's Integrity Check to provide real-time feedback in Visual Studio Code (VS Code) by implementing a Language Server Protocol (LSP)-based extension.

**Benefits to the Community**

Currently, users rely on JabRef’s graphical interface to run integrity checks manually. By integrating these checks into VS Code, users can receive immediate feedback while editing BibTeX/BibLaTeX files, improving the quality of bibliographic data and ensuring compliance with best practices. The integration will also make JabRef’s functionality more accessible to users who prefer VS Code for LaTeX editing.

**Deliverables**

- A **VS Code extension** that communicates with an LSP server to analyze BibTeX/BibLaTeX files.
- An **LSP server** that integrates JabRef’s Integrity Check and returns structured diagnostics (e.g., warnings and errors).
- **Real-time feedback** in VS Code’s Problems panel, highlighting issues in bibliography files.
- **Unit tests** and documentation to ensure maintainability and ease of use.

**Technical Details**

- The **LSP server** will be implemented in Java, leveraging JabRef’s existing Integrity Check logic.
- The **VS Code extension** will be written in TypeScript and communicate with the LSP server.
- Diagnostics will be provided in **real-time** as users edit `.bib` files.
- Optional: **Quick fixes** for common integrity issues.
- Related work: https://plugins.jetbrains.com/plugin/9473-texify-idea offers BibTeX error reporting in IntelliJ idea.

**Expected Outcomes**

By the end of GSoC, the VS Code extension should be functional and capable of detecting integrity issues in `.bib` files. The project will enhance the JabRef ecosystem by expanding its usability in modern LaTeX workflows.

**First steps**

1. Get to know to [Check Integrity](https://docs.jabref.org/finding-sorting-and-cleaning-entries/checkintegrity)
2. Try to convert the result of the check integrity to [errorformat](https://github.com/reviewdog/errorformat): `file:col:line: message`
3. Serve the error format file using [efm-langserver](https://github.com/mattn/efm-langserver)

Then, you have an initial skilset on the JabRef API and language servers. then, you can include an LSP into JabRef.

**Skills Required**

- Java (for LSP server and integration with JabRef)
- TypeScript (for VS Code extension development)
- Experience with Language Server Protocol (LSP) is a plus
- Familiarity with LaTeX/BibTeX/BibLaTeX is beneficial

**Possible mentors:**

[@koppor](https://github.com/koppor), [@calixtus](https://github.com/calixtus)

**Project size:**

175h (medium)

### Welcome Walkthrough

This project aims to create an engaging and informative first start screen for JabRef, enhancing the initial user experience and showcasing the best features of the software. This screen will differ from the standard interface displayed when no database is open, providing a tailored introduction for new users.

Moreover, this project aims for adding various walkthrouhgs through JabRef's features: Users should be guided to the interesting features of JabRef (instead of having to read the the documentation)

For walkthroughts, read on at https://www.appcues.com/blog/the-5-best-walkthrough-examples.


**Hints on the welcome tab**

1. Configuration of Paper Directory: 
   - Implement a feature allowing users to easily set up and manage their [paper directory](https://docs.jabref.org/finding-sorting-and-cleaning-entries/filelinks#directories-for-files). 
   - This should include a dialog asking for a directory if none is set. 
2. Integration of Online Services: 
   - Include options for update checks, connecting with online services like Grobid, fetchers, and full-text search capabilities.
   - Incorporate telemetry features with a clear and concise privacy statement.
3. Creation of Example Library: 
   - Develop a feature to create an example library, helping new users quickly understand JabRef's functionality.
4. Community Engagement Tools -> https://github.com/JabRef/jabref/pull/12461#issuecomment-2708900164
   - Add links to the JabRef forum for support and Mastodon for community interaction.
5. Donation Prompt:
   - Encourage support for JabRef through a tastefully integrated donation option.
6. User Group-Specific Defaults: 
   - Offer pre-configured default preferences catering to different user groups, such as "relaxed users" wanting all features, and "pro-users" who prefer managing BibTeX files without additional features

(These are just ideas - during the project, these need to be refined.)

**Expected Outcome:**

1. A welcome dialog with nice and welcoming UX.
1. Multiple walkthroughs through JabRef's features.

Examples:

1. The welcome dialog should ask for: Configuration of Paper Direction, Integration of Online Services (Grobid, Telemetry), Creation of Example Library, Community Engagement Tool, Link to Donation page  
2. The welcome dialog should offer some sensitive User Group-Specific Defaults: Offer pre-configured default preferences catering to different user groups, such as "relaxed users" wanting all features, and "pro-users" who prefer managing BibTeX files without additional features (as per [Issue #9491](https://github.com/JabRef/jabref/issues/9491)).
3. Walk through: Guide through collecting papers and refining the bibliography data - until the publication of data on an HTML page

**Skills required:**

- Java, JavaFX
- Understanding of (potential) JabRef users

**Possible Mentors:**

[@koppor](https://github.com/koppor), [@tobiasdiez](https://github.com/tobiasdiez)

**Project size:**

- 90h (small) - if only welcome tab is improved (and some more minor JabRef fixes are made)
- 175h (medium) - if walkthroughs are made

**The GSoC proposal should include one initial idea of a walk through**

Issue: https://github.com/JabRef/jabref/issues/12664

### Using PostgreSQL as full backend for JabRef

Currently, JabRef holds all entries in memory. It even converts LaTeX to Unicode and vice versa to support better search. While this is a great UX, this leads to a huge memory consumption. The more "proper" way is to use a database (such as PostgreSQL) to store the entries. Then, not all entries need to be loaded in memory. The first step is to introduce a data-access layer: The maintable should read from SQL database, not from all in-memory. Possible future work may be: <https://www.zotero.org/support/dev/client_coding/direct_sqlite_database_access> and <https://github.com/zotero/zotero/blob/main/resource/schema/userdata.sql>.

There can be an initial phase to evluate whether PostgreSQL is the right DBMS as backend for JabRef. For instance, DuckDB and SQLite were also discussed. Currently, PostgeSQL turned out best (especially for handling regular expression search on the database itself), but things may have changed in 2025.

This is issue https://github.com/JabRef/jabref/issues/12708

**Skills required:**

- PostgreSQL, Java, JavaFX

**Possible Mentors:**

[@koppor](https://github.com/koppor), [@InAnYan](https://github.com/InAnYan/), [@calixtus](https://github.com/calixtus)

**Project size:**

- 175h (medium)


### Improved LibreOffice-JabRef integration

**Description:**

JabRef can connect to LibreOffice to offer premier reference management by allowing users to cite library entries directly into the document, and then generate bibliographies based on the cited entries. See [JabRef LibreOffice Integration](https://docs.jabref.org/cite/openofficeintegration).

We have a collection of independent projects available for the LibreOffice/OpenOffice integration feature of JabRef.

1. **BST style support:** Currently, custom styles (JStyles) and CSL styles are supported. In the LaTeX-world, BST styles (specified via `.bst` files) are still popular. JabRef already has BST support, but it is currently not accessible via the UI.

    - Expected deliverable: It should be possible to select a `.bst` file, which is then used for rendering into the LibreOffice document. [Details: [#624](https://github.com/JabRef/jabref/issues/624)]

2. **Improved support for CSL styles:** Support for CSL styles in the LibreOffice integration has been a popular new feature in JabRef that [users look forward to](https://discourse.jabref.org/t/error-when-connecting-to-libreoffice/5431/14?u=subhramit). This project aims to enhance the integration further by introducing:

    a) **Footnote-based citation support for CSL styles:** Currently, using CSL styles in footnotes of the LibreOffice document causes unexpected behavior, especially for numeric styles. There should be a proper definition of the "global order" of the citations so that they can be used in footnotes. This problem is already solved for JStyles (see a high-level overview [here](https://devdocs.jabref.org/code-howtos/openoffice/order-of-appearance.html)), so the solution needs to be extended/adapted for CSL styles (and BST styles, if project 1 is also undertaken).

    - Expected deliverable: It is possible to use CSL styles in the footnotes of the documents, without any unexpected/broken ordering in the bibliography or numeric citations. [Tracking issue: [#12484](https://github.com/JabRef/jabref/issues/12484)]  

    b) **Support for custom CSL styles:** Sometimes, users wish to use external (or their own custom designed) CSL style files with JabRef that have not been (or not yet been) officially accepted by the Zotero-CSL community. There are plenty of [websites](https://editor.citationstyles.org/visualEditor/)/tools available that enable users to create custom CSL styles, enabling full flexibility in terms of how they want to style their citations. Adding support for using external CSL style files would thus be beneficial for such users. 

    - Expected deliverable: It is possible to load an external CSL style file in JabRef and use it for citing. [Tracking issue: [#12337](https://github.com/JabRef/jabref/issues/12337)]

3. **Cross-compatibility with other reference management software**: In case of CSL styles, reference management software like [Zotero](https://www.zotero.org/) and [Mendeley](https://www.mendeley.com/) can read each other's citations in LibreOffice. This is made possible by following a specific format of document annotations, embedding information in CSL JSON. In JabRef, the internal format of references is currently a JabRef-custom format. It should be changed to a format used by Zotero, so that cross-compatibility can be ensured. 
See the discussion at <https://github.com/JabRef/jabref/issues/2146#issuecomment-891432507> for details. This includes:
i) Implementation of that format, ii) Implementation of a converter from the "old" JabRef-Format to the new one. The converter could be implemented within OpenOffice (similar to [JabRef_LibreOffice_Converter](https://github.com/teertinker/JabRef_LibreOffice_Converter?tab=readme-ov-file#jabref_libreoffice_converter)).

    - Expected deliverable: One can seamlessly switch working with LibreOffice documents having citations from Zotero and JabRef.

4. **Seamless citation style type switching:** JabRef in LibreOffice should support auto-updation of references when switching from CSL-based formats to JStyle (or BST)-based formats and back. Currently, if the user messes up and realizes that they had to use another style family, the workaround is to re-cite all entries again with the new style, then refresh the bibliography. This may not be very user-friendly when citation styles need to be updated when submitting papers to different journals (one use-case), or simply because of last-minute change in decisions. For this project, the starting step will be unifying the "reference mark" (document annotation) format for all these style types, so that the entry information can be parsed across styles. This project thus goes very well coupled with Project 1 and Project 3.

    - Expected deliverable: On changing style type (CSL/BST/JStyle), all references in the documents should seamlessly adapt to the new style.

**Skills required:**

- Java, JavaFX

**Possible Mentors:**

[@Siedlerchr](https://github.com/Siedlerchr), [@subhramit](https://github.com/subhramit)

**Project size:**
- **350h (large)**: If (Project 1 + Project 2 + Project 3 + Project 4)

- **175h (medium)**: If (Project 1 + Project 2) **OR** (Project 2 + Project 3) **OR** (Project 1 + Project 3) 

- **90h (small)**: If Project 1 **OR** Project 2 **OR** Project 3



### Improved SLR Support

**Description:**

With the ever-growing number of publications in computer science and other fields of research, conducting secondary studies becomes necessary to summarize the current state of the art. For software engineering research, Kitchenham popularized the systematic literature review (SLR) method to address this issue. The main idea is to systematically identify and analyze the majority of relevant publications on a specific topic. This is usually an activity that takes extensive manual effort. Some tool support does exist, but the full potential of tools has not been exploited yet. JabRef also offers basic functionality for systematic literature reviews that is used by a number of researchers to systematically "harvest" related work based on the fetching capabilities of JabRef. While using the feature, various additional feature requests came up. For instance, created search queries are currently transformed internally by JabRef to the query format of the publisher. It should also be possible to directly input a query at the publisher site, e.g., for IEEE or ACM. 

More background information: [Paper: Systematic Literature Tools: Are we there yet?](https://ceur-ws.org/Vol-2839/paper13.pdf); **[Presentation](https://speakerdeck.com/koppor/systematic-literature-tools-are-we-there-yet-zeus-2021)**.

One key aspect would be the improvement of the fetcher infrastructure in JabRef to better adapt to new and changing Publisher/Journal websites and to offer a more direct integration. As an inspiration, see [BibDesk](https://bibdesk.sourceforge.io/).

**Expected outcome:**

An advanced SLR functionality, where a researcher is supported to execute a systematic-literature-review.

We did an initial project organization at https://github.com/users/koppor/projects/2.

**Skills required:**

- Java, JavaFX

**Possible mentors:**

[@koppor](https://github.com/koppor), [@calixtus](https://github.com/calixtus)

**Project size:**

175h (medium)


### Improved Journal Abbreviations

Currently, JabRef has a single list of journal abbreviations. This list is a combined list of the `.csv` files at <https://github.com/JabRef/abbrv.jabref.org/tree/main/journals>.
Instead of the dropdown of JabRef should not show a single "JabRef built in list", but should show the various lists we offer: built-in lists, external lists, custom lists. 
Then, one can enable and disable with a click. This eases the users to find issues in abbreviation lists and allows users to customize the lists according to their field (e.g., physics, information science, ...).

Fore more context, see: https://github.com/JabRef/jabref/issues/12364 and list of all abbreviation issues: https://github.com/jabref/jabref/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22component%3A%20journal%20abbreviations%22. Please also check existing pull requests and comments on them.

**Skills required:**

- Java, JavaFX

**Possible Mentors:**

[@calixtus](https://github.com/calixtus), [@koppor](https://github.com/koppor)

**Project size:**

- 90h (small) to medium

**Expected Outcome:**

A UI view which allows selecting/including journal abbreviations by category. 

### {Your own project}

You can propose other projects. JabRef offers various places where it can be improved.
Think as a user or talk to other users.
The following places are a good start:

- Switch to Apache Velocity: https://github.com/JabRef/jabref/issues/12418
- Big projects: https://github.com/JabRef/jabref/issues?q=sort%3Aupdated-desc+state%3Aopen+label%3A%22size%3A+big%22
- Feature requests prioritized: https://github.com/orgs/JabRef/projects/6
- General list of feature requests: http://discourse.jabref.org/c/features
- Candidates of university projects, the large ones: <https://github.com/orgs/JabRef/projects/3/views/3?filterQuery=status%3A%22free+to+take%22+size-of-project%3Alarge&sortedBy%5Bdirection%5D=desc&sortedBy%5BcolumnId%5D=8246261>