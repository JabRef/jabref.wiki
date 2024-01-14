# JabRef in Google Summer of Code 2024

This page lists a number of ideas for potential projects to be carried out by the persons participating in Google Summer of Code 2024. This is by no means a closed list, so the possible contributors can feel free to propose alternative activities related to the project (the [list of feature requests](http://discourse.jabref.org/c/features) and the [GitHub issue tracker](https://github.com/JabRef/jabref/issues) might serve as an additional source of inspiration). Students are strongly encouraged to discuss their ideas with the developers and the community to improve their proposal until submission (e.g., using the [Gitter Channel](https://gitter.im/JabRef/jabref) or the [forum](http://discourse.jabref.org/)). It's also a good idea to start working on [one of the smaller issues](https://github.com/JabRef/jabref/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) to make yourself familiar with [the contribution process](https://github.com/JabRef/jabref/blob/master/CONTRIBUTING.md).


## Improve handling of ancient documents by OCR and AI

JabRef is a literature management software allowing to both handle meta-data of documents and documents itself. Currently, JabRef supports parsing and indexing normal PDFs using Apache Lucene. However, some PDFs (especially historic articles) can be scans and these cannot be searched. This is inconvenient. In this GSoC project, PDFs being only images or scanned text should be converted to searchable documents.

_Expected outcome:_ 

A) Add an option to call an OCR engine from JabRef, e.g., cloud based and local installations.
B) Add the extracted text as a layer to the PDF so that Lucerne can parse it. C)
C) Add a configuration interface for tweaking the extractions
D) Add an option to further process the text with Grobid for training and metadata extraction

**Skills required:**

- Java
- Curiosity

**Expected outcome:**

JabRef offers a full text search on scanned PDF files.

**Possible mentors:**

[@Siedlerchr](https://github.com/Siedlerchr), [@koppor](https://github.com/koppor)

**Project size:**

175h (medium)


