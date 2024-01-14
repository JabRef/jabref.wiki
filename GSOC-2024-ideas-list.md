# JabRef in Google Summer of Code 2024

This page lists a number of ideas for potential projects to be carried out by the persons participating in Google Summer of Code 2024. This is by no means a closed list, so the possible contributors can feel free to propose alternative activities related to the project (the [list of feature requests](http://discourse.jabref.org/c/features) and the [GitHub issue tracker](https://github.com/JabRef/jabref/issues) might serve as an additional source of inspiration). Students are strongly encouraged to discuss their ideas with the developers and the community to improve their proposal until submission (e.g., using the [Gitter Channel](https://gitter.im/JabRef/jabref) or the [forum](http://discourse.jabref.org/)). It's also a good idea to start working on [one of the smaller issues](https://github.com/JabRef/jabref/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) to make yourself familiar with [the contribution process](https://github.com/JabRef/jabref/blob/master/CONTRIBUTING.md).


## Improve handling of ancient documents by OCR and AI

JabRef, a comprehensive literature management software, currently supports both handling metadata and text-based PDF documents. However, a significant limitation arises with scanned PDFs, particularly historical articles, which are not text-searchable due to their image-based format. This project aims to bridge this gap by integrating advanced OCR (Optical Character Recognition) technology, enabling full-text search in scanned PDFs.

**Expected outcome:**

A) Develop a common interface within JabRef to accommodate multiple OCR engines, ensuring flexibility and expandability.
B) Enable expert users to fine-tune OCR settings, catering to specific needs or document formats.
C) Incorporate the OCR-extracted text as a searchable layer in PDFs, allowing Apache Lucene to index and look for the content. 

**Skills required:**

- Java, JavaFX
- Curiosity

**Possible mentors:**

[@Siedlerchr](https://github.com/Siedlerchr), [@koppor](https://github.com/koppor)

**Project size:**

175h (medium)

## AI-Powered Summarization of Academic Papers

This project aims to revolutionize the way researchers interact with academic literature in JabRef, utilizing the power of Artificial Intelligence (AI) to enhance user experience and efficiency. The goal would be to implement an AI feature allowing users to request summaries of PDF documents directly within JabRef. Optionally, develop a solution that works locally

**Expected outcome:***  Phase 1: Develop a module to connect JabRef with configurable online AI services that can generate summaries of academic papers. Ensure this feature is user-friendly, allowing for seamless interaction and customization according to user preferences.

Phase 2: Expand the functionality to use local Large Language Models (LLMs) and machine learning algorithms for paper summarization and indexing. This step focuses on offline capabilities, providing users with powerful tools without the need for constant internet access. 

**Possible Mentors:**

[@koppor](https://github.com/koppor), [@Siedlerchr](https://github.com/Siedlerchr)

**Project size:**

- Phase 1 only: 175h (medium) 
- Phases 1 and 2: 350h (large)

## Welcome Walkthrough

This project aims to create an engaging and informative first start screen for JabRef, enhancing the initial user experience and showcasing the best features of the software. This screen will differ from the standard interface displayed when no database is open, providing a tailored introduction for new users.

**Expected Outcome:**

1. The welcome dialog should ask for: Configuration of Paper Direction, Integration of Online Services (Grobid, Telemetry),  Creation of Example Library, Community Engagement Tool, Link to Donation page  
2. The welcome group should offer some sensitive User Group-Specific Defaults: Offer pre-configured default preferences catering to different user groups, such as "relaxed users" wanting all features, and "pro-users" who prefer managing BibTeX files without additional features (as per [Issue #9491](https://github.com/JabRef/jabref/issues/9491)).


(These are just ideas, during the project, this needs to be refined)


**Skills required:**

- Java, JavaFX

**Possible Mentors:**

[@koppor](https://github.com/koppor), [@tobiasdiez](https://github.com/tobiasdiez)

**Project size:**

- 175h (medium)  
