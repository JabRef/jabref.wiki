# JabRef in Google Summer of Code 2024

<!-- Why JabRef participates in GSoC -->

We strongly believe in open source and provide interaction with a diverse community.
JabRef aims to provide a welcoming experience to open source newcomers.
We have three years of [Google Sommer of Code (GSoC)](https://summerofcode.withgoogle.com/) participation with great results.
All of them are huge steps towards a well-usable research tool.

Participants will grow their technical, coding, and their open source experience.
They will also receive a stipend by Google.
Finally, participants will expand their professional network.

Below, there are some project ideas to serve as start what could be done within a GSoC project.
First some links for some more background information.

### Links

- [GSoC timeline](https://developers.google.com/open-source/gsoc/timeline) 
  - latest proposal deadline: April, 2nd, 18:00 UTC
  - coding until: August, 26th, 18:00 UTC (can be extended under conditions)
- [GSoC stipends](https://developers.google.com/open-source/gsoc/help/student-stipends?hl=en): starting at 750 USD, depending on the country.
- Checklist for items contained in the proposal: https://github.com/JabRef/jabref/wiki/GSOC-Application

(All summarized information is tentative. The definitive information is on the linked pages)

## Projects

This page lists a number of **ideas** for potential projects to be carried out by the persons participating in Google Summer of Code 2024. This is by no means a closed list, so the possible contributors can **feel free to propose alternative activities related to the project** (the [list of feature requests](http://discourse.jabref.org/c/features) and the [GitHub issue tracker](https://github.com/JabRef/jabref/issues) might serve as an additional source of inspiration). Students are strongly encouraged to discuss their ideas with the developers and the community to improve their proposal until submission (e.g., using the [Gitter Channel](https://gitter.im/JabRef/jabref) or the [forum](http://discourse.jabref.org/)). It's also a good idea to start working on [one of the smaller issues](https://github.com/JabRef/jabref/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) to make yourself familiar with [the contribution process](https://github.com/JabRef/jabref/blob/master/CONTRIBUTING.md).


## Improve handling of ancient documents by OCR and AI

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
5. Add the extracted text as a layer to the pdf so that lucene can parse it
6. Add an option to further process the text with Grobid for training and metadata extraction

**Expected outcome:**

A) Develop a common interface within JabRef to accommodate multiple OCR engines, ensuring flexibility and expandability.
B) Enable expert users to fine-tune OCR settings, catering to specific needs or document formats.  
C) Incorporate the OCR-extracted text as a searchable layer in PDFs, allowing Apache Lucene to index and look for the content. 

**Skills required:**

- Proficiency in Java programming.
- A keen interest and curiosity in document processing and AI technologies.

**Possible mentors:**

[@Siedlerchr](https://github.com/Siedlerchr), [@koppor](https://github.com/koppor)

**Project size:**

175h (medium)

## AI-Powered Summarization and "Interaction" with Academic Papers

This project aims to revolutionize the way researchers interact with academic literature in JabRef, utilizing the power of Artificial Intelligence (AI) to enhance user experience and efficiency. The goal is to implement an AI feature allowing users to request a) summaries of PDF documents directly within JabRef and b) ask questions based on the "knowledge" inside the local PDFs. Ideally, the solution should work locally without any external Cloud service.

More ideas: Support ChatGPT-powered search. See https://oa.mg/chatgpt.

**Useful links:**

remote:

- https://scholarai.io/ -- also provides "projects" with a collection of PDFs
- https://smallpdf.com/ai-pdf
- https://www.scholarcy.com/
- https://ai.google.dev/tutorials/rest_quickstart
- https://docs.mistral.ai/api/
- Scholar GPT (a ChatGPT Plugin)

local:

- https://github.com/kherud/java-llama.cpp
- https://github.com/kermitt2/grobid (Optimized for parsing scientific papers; See JabRef Grobid integrations [1](https://discourse.jabref.org/t/extract-information-from-pdf-import/2899) and [2](https://discourse.jabref.org/t/creating-bibtex-or-doi-list-from-bibliography/4109))
- https://github.com/neuml/txtai?tab=readme-ov-file (optimized for RAG; Has Java bindings)

other:

- https://github.com/langchain4j/langchain4j - library to access both local and remote models
- https://github.com/deepset-ai/haystack (Remote, Local, RAG, [Rest API](https://haystack.deepset.ai/tutorials/20_using_haystack_with_rest_api) with Docker)
- https://github.com/lifan0127/ai-research-assistant?tab=readme-ov-file (Aria; a Zotero plugin)
- https://www.baeldung.com/java-ai (List of AI projects in Java)

Popular libraries/frameworks/applications that have been considered, but that don't offer relevant functionality as Rest API or Java bindings:

- https://github.com/run-llama/llama_index (framework specialised for RAG, but offers no Java bindings or Rest API)
- [semantic-kernel](https://github.com/microsoft/semantic-kernel?tab=readme-ov-file#semantic-kernel) (library to interact with local and remote models (by Microsoft), but no RAG for Java yet. See [feature matrix breakdown by programming language](https://learn.microsoft.com/en-us/semantic-kernel/get-started/supported-languages))
- https://github.com/nomic-ai/gpt4all/tree/main/gpt4all-bindings/java (local RAG, Only Python bindings are maintained)
- https://github.com/stanfordnlp/dspy (The framework for programming—not prompting—foundation models)

**Expected outcome:**

Phase 1 (90h): Develop a module to connect JabRef with configurable online AI services that can generate summaries of academic papers and answer questions. Ensure this feature is user-friendly, allowing for seamless interaction (summary, asking questions) and customization according to user preferences.  It has to be possible to ask questions covering selected (or even all) PDF files of a local library (.bib file with attached .pdf files).

Phase 2 (+90h): Develop a module to connect JabRef a local AI service that can generate summaries of academic papers and answer questions. Ensure this feature is user-friendly, allowing for seamless interaction (summary, asking questions) and customization according to user preferences. There must not be any remote connection. It has to be possible to ask questions covering all PDF files of a local library (.bib file with attached .pdf files).

**Possible Mentors:**

[@koppor](https://github.com/koppor), [@Siedlerchr](https://github.com/Siedlerchr), [@ThiloteE](https://github.com/ThiloteE)

**Project size:**

- Phase 1 only: 175h (medium) 
- Phases 1 and 2: 350h (large)

## Welcome Walkthrough

This project aims to create an engaging and informative first start screen for JabRef, enhancing the initial user experience and showcasing the best features of the software. This screen will differ from the standard interface displayed when no database is open, providing a tailored introduction for new users.

**Hints**

1. Configuration of Paper Directory: - Implement a feature allowing users to easily set up and manage their paper directory, as detailed in [Issue #41](https://github.com/koppor/jabref/issues/41).
2. Integration of Online Services: - Include options for update checks, connecting with online services like Grobid (referencing [Issue #566](https://github.com/koppor/jabref/issues/566)), fetchers, and full-text search capabilities.
   - Incorporate telemetry features with a clear and concise privacy statement.
3. Creation of Example Library: - Develop a feature to create an example library, helping new users quickly understand JabRef's functionality.
4. Community Engagement Tools: - Add links to the JabRef forum for support and Mastodon for community interaction.
5. Donation Prompt:- Encourage support for JabRef through a tastefully integrated donation option.
6. User Group-Specific Defaults: - Offer pre-configured default preferences catering to different user groups, such as "relaxed users" wanting all features, and "pro-users" who prefer managing BibTeX files without additional features (as per [Issue #9491](https://github.com/JabRef/jabref/issues/9491)).

(These are just ideas, during the project, this needs to be refined)

**Expected Outcome:**

A welcome dialog with nice and welcoming UX

Examples:

1. The welcome dialog should ask for: Configuration of Paper Direction, Integration of Online Services (Grobid, Telemetry), Creation of Example Library, Community Engagement Tool, Link to Donation page  
2. The welcome dialog should offer some sensitive User Group-Specific Defaults: Offer pre-configured default preferences catering to different user groups, such as "relaxed users" wanting all features, and "pro-users" who prefer managing BibTeX files without additional features (as per [Issue #9491](https://github.com/JabRef/jabref/issues/9491)).

**Skills required:**

- Java, JavaFX

**Possible Mentors:**

[@koppor](https://github.com/koppor), [@tobiasdiez](https://github.com/tobiasdiez)

**Project size:**

- 175h (medium)

## Improved SLR Support

**Description:**

With the ever-growing number of publications in computer science and other fields of research, conducting secondary studies becomes necessary to summarize the current state of the art. For software engineering research, Kitchenham popularized the systematic literature review (SLR) method to address this issue. The main idea is to systematically identify and analyze the majority of relevant publications on a specific topic. This is usually an activity that takes extensive manual effort. Some tool support does exist, but the full potential of tools has not been exploited yet. JabRef also offers basic functionality for systematic literature reviews that is used by a number of researchers to systematically "harvest" related work based on the fetching capabilities of JabRef. While using the feature, various additional feature requests came up. For instance, created search queries are currently transformed internally by JabRef to the query format of the publisher. It should also be possible to directly input a query at the publisher site, e.g., for IEEE or ACM. More information: [Dominik Voigt, Oliver Kopp, Karoline Wild:
Systematic Literature Tools: Are we there yet? ZEUS 2021: 83-88](https://ceur-ws.org/Vol-2839/paper13.pdf)

One key aspect would be the improvement of the fetcher Infrastructure in JabRef to better adapt to new and changing Publisher/Journal websites and to offer a more direct integration. As an inspiration, see [BibDesk](https://bibdesk.sourceforge.io/) 

**Expected outcome:**

An advanced SLR functionality, where a researcher is supported to execute a systematic-literature-review.

We did an initial project organization at https://github.com/users/koppor/projects/2.

**Skills required:**

- Java, JavaFX

**Possible mentors:**

[@koppor](https://github.com/koppor), [@Siedlerchr](https://github.com/Siedlerchr), [@calixtus](https://github.com/calixtus)

**Project size**: 350h (large) - Can also stripped down to medium.

## Improved CSL Support (and more LibreOffice-JabRef improvements)

**Description:**

JabRef can connect to LibreOffice to offer premier reference management for LibreOffice. Currently, custom styles are supported. In this project, this support should be extended to offer support for the "Citation Style Language" files. A user should be able to choose the CSL style for the reference list and the citation style. Then, the LibreOffice document should adapt accordingly. For more information on CSL refer to https://citationstyles.org/. [Details: [#8893](https://github.com/JabRef/jabref/issues/8893)]

In the LaTeX-world, `.bst` is still popular. JabRef has BST support, but currently not visible in the UI.
In LibreOffice, it should be possible to select a `.bst` file, which is then used for rendering. [Details: [#624](https://github.com/JabRef/jabref/issues/624)]

The internal format of references is currently a JabRef-custom format. It should be changed to a format used by Zotero. 
See the discussion at <https://github.com/JabRef/jabref/issues/2146#issuecomment-891432507> for details. This includes:
i) implementation of that format, ii) implementation of a converter from the "old" JabRef-Format to the new one. The converter could be implemented within OpenOffice (similar to [JabRef_LibreOffice_Converter](https://github.com/teertinker/JabRef_LibreOffice_Converter?tab=readme-ov-file#jabref_libreoffice_converter)).

Finally, one can work on improving the JabRef-LibreOffice-Plugin. See https://github.com/JabRef/jabref/issues?q=is%3Aissue+is%3Aopen+sort%3Aupdated-desc+label%3Aopenoffice%2Flibreoffice for ideas. For instance, it should be possible to have footnote-based citations (see https://docs.jabref.org/cite/openofficeintegration#known-issues).

**Expected outcome:**

- It is possible to select and change a CSL style for a LibreOffice document.
- It is possible to select a .bst files
- Internal format of citations changed to Zotero-Format

**Possible Mentors:**

[@koppor](https://github.com/koppor), [@Siedlerchr](https://github.com/Siedlerchr), [@calixtus](https://github.com/calixtus)

**Project size:**

- 90h (small) (if only CSL style selection and work on Zotero format)
- 175h (medium) (CSL + .bst + Zotero + other issues fixed)

## {Your own project}

You can propose another projects. JabRef offers a variaty of places where it can be improved.
Think as user or talk to other users.
Following places are a good start:

- Feature requests prioritized: https://github.com/orgs/JabRef/projects/6
- General list of feature requests: http://discourse.jabref.org/c/features
- Candidates of university projects, the large ones: <https://github.com/orgs/JabRef/projects/3/views/3?filterQuery=status%3A%22free+to+take%22+size-of-project%3Alarge&sortedBy%5Bdirection%5D=desc&sortedBy%5BcolumnId%5D=8246261>