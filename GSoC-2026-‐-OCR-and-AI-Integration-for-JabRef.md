| **Student**            | [Zeyad Abdelfattah](https://github.com/ZiadAbdElFatah) |
|------------------------|--------------------------------------------------------|
| **Organization**       | [JabRef e.V.](https://www.jabref.org) |
| **Primary repository** | [JabRef/JabRef](https://github.com/JabRef/jabref) |
| **Project name**       | OCR and AI Integration for JabRef |
| **Project mentors**    | [@InAnYan](https://github.com/InAnYan/), [@calixtus](https://github.com/calixtus), [@subhramit](https://github.com/subhramit), [@Stewori](https://github.com/Stewori), [@ThiloteE](https://github.com/ThiloteE) |
| **Project page**       | [Google Summer of Code 2026 project page](https://summerofcode.withgoogle.com/programs/2026/projects/G9vyuNcs) |
| **Status**             | Complete |

## Project summary
JabRef, comprehensive literature management software, currently supports both handling metadata and text-based PDF documents. However, a significant limitation arises with scanned PDFs, particularly historical articles, which are not text-searchable due to their image-based format. This project aims to bridge this gap by integrating advanced OCR (Optical Character Recognition) technology, enabling full-text search in scanned PDFs.

---

## Pull requests to main branch

### [#15708](https://github.com/JabRef/jabref/pull/15708) - OCR engines selection ADR

This PR is for choosing the OCR engines that would be integrated into JabRef.
The selection criteria are:
- How the engine would be integrated
- Which license each engine uses to be compatible with JabRef's license
- The size and resources the engine will require, as we wanted the primary engine to be available for all users.

The final decision is to have [OCRmyPDF](https://github.com/ocrmypdf/OCRmyPDF) as the primary engine, as it:
- Handles both OCR and text layer embedding in a single subprocess call.
- Has a plugin system that allows replacing Tesseract with other engines such as PaddleOCR, making it extensible without changes to JabRef's integration code.

### [#15712](https://github.com/JabRef/jabref/pull/15712) - Initial implementation for OCRmyPDF

This PR is an initial implementation for OCR integration in JabRef, which uses OCRmyPDF as the only engine and has a very simple implementation to just test the feature integration and adds the core interface that any added engine in the feature will implement.
It accomplishes the core project goal, adding OCR to JabRef, by integrating OCRmyPDF with a very simple UI to run the basic OCRmyPDF command.

### [#15990](https://github.com/JabRef/jabref/pull/15990) - Add OCR preferences

After integrating OCRmyPDF into JabRef, we found that some users may install OCRmyPDF in a non-standard location, so when running `ocrmypdf`, it will crash although the user installed OCRmyPDF. This PR solves this problem by adding the first OCR preference, which is the OCR engine path, letting users: 
- Browse or type the engine path manually.
- Try to auto-detect the engine path by clicking the auto-detect button that tries to search for the engine in some standard locations.

### [#16082](https://github.com/JabRef/jabref/pull/16082) - Add file notification to OCRed files

This PR improves user experience by adding a file notification that lets users open the OCRed file after performing OCR.

### [#16091](https://github.com/JabRef/jabref/pull/16091) - Remove duplicate notification

This PR removes the original success notification message and leaves the file notification as the only notification for successful OCR.

### [#16136](https://github.com/JabRef/jabref/pull/16136) - Add shortcut and icon for OCR

This PR adds an icon for OCR in menus and a shortcut(`CTRL+ALT+R`) to perform OCR.

### [#16152](https://github.com/JabRef/jabref/pull/16152) - Add skip text and force OCR in preferences

This PR adds the second OCR preference, which is "handling of pre-existing text". When OCRing a PDF that has some text, OCRmyPDF crashes. There are three ways to handle PDFs that have existing text:
- **Skip pages with text**: This skips all pages that contain text.
- **Overwrite text in pages containing text**: This forces OCR for pages that have text and puts the new OCRed text.
- **Redo text in pages containing OCRed text**: This performs OCR again on pages that contain a layer of OCRed text and replaces the old layer with a new one.

### [#16231](https://github.com/JabRef/jabref/pull/16231) - OCR: Add Docling engine

This PR adds the second OCR engine, which is [Docling](https://github.com/docling-project/docling).
It validates the core interface introduced at the beginning of the project, with Docling implementing it without any conflicts with OCRmyPDF.
Docling doesn't have auto-embedding text, unlike OCRmyPDF, so this PR adds an embed OCRed text method to Docling. Docling can output the OCRed text in a JSON file with the coordinates for each OCRed text. The embed OCRed text method parses each text section with its coordinates and adds the text in that position in a new PDF file.

### [#16455](https://github.com/JabRef/jabref/pull/16455) - Add OCR engine selection preference

This PR adds the third PCR preference, which is OCR engine selection. After adding Docling as the second engine, this PR lets users choose between OCRmyPDF and Docling.
Also, this PR removes the path auto-detect button and runs the auto-detection automatically when switching the engine selection.

---

## Screenshots

### Performing OCR

<img width="1335" height="636" alt="perform-ocr" src="https://github.com/user-attachments/assets/5c44db76-8478-4aad-80a6-89ad7ac65e3e" />

### Original and OCRed files 

<img width="960" height="201" alt="original-and-ocred-files" src="https://github.com/user-attachments/assets/a644cf68-e318-4a8e-9c7f-06d6d65cdc57" />

### Original and OCRed file comparison

<img width="2560" height="1552" alt="comparison-between-original-and-ocred-file" src="https://github.com/user-attachments/assets/c5dc7aae-2479-4c98-96b9-3732b4da2371" />

### OCR preferences

<img width="1722" height="1142" alt="ocr-preferences" src="https://github.com/user-attachments/assets/07372409-bb2b-4323-9e18-38ba71df6747" />

### OCR engine selection preference

<img width="1338" height="126" alt="ocr-engine-selection-dropdown" src="https://github.com/user-attachments/assets/9a9f9e3e-10e4-440e-a780-bb3e7bb876be" />

### Engine path text field

<img width="1297" height="76" alt="text-field-for-engine-path" src="https://github.com/user-attachments/assets/7838c81e-8b20-4b31-9fdd-13aa857e8609" />

### Browse engine button

<img width="1542" height="101" alt="browse-engine-path-button" src="https://github.com/user-attachments/assets/235fd71b-7050-44b9-8284-1390d10215ec" />

### Options for handling existing text

<img width="1381" height="310" alt="ocr-options-for-handling-of-pre-existing-text" src="https://github.com/user-attachments/assets/6bf06490-61e0-455e-9c64-83794cdbf786" />

---

## Challenges and important things I learned during the project

Throughout my GSoC project, I encountered various challenges and gained valuable experience across multiple aspects of software development and open-source contribution. 
These experiences have enhanced my skills as a developer and my understanding of large-scale software projects.

- Open source contribution: Gained a deep understanding of the open-source contribution process, including submitting pull requests, reviewing code, and collaborating with maintainers and contributors. 
This experience helped me become familiar with best practices for contributing to large, active open-source projects.
- Working with a large codebase: Gained experience on how to work with a large codebase, navigate through different modules, and understand the architecture of the application.
- JavaFX and MVVM architecture: Gained practical experience with JavaFX and the MVVM architecture, which is used extensively in JabRef.
- Building features from scratch: Integrating OCR into JabRef is a new feature in JabRef, most of the PRs were adding new lines and removing only a very small number of lines.
- Subprocesses: Gained a good understanding of subprocesses, as all the engines added are using CLI commands. Working with subprocesses gave me a lot of experience handling process exceptions and knowing when and how to destroy a process.
- Multithreading and performance optimization: Learned how to separate the OCR process from the UI thread through "Background tasks" to enhance performance, avoiding UI freezes during these operations.
- Working with JSON: To embed text from Docling's output, I had to learn how to parse a JSON file, this was the first time for me to work with JSON, and I gained fundamental knowledge about how to parse a JSON file through a Java code.
- Embedding text into PDF: After parsing text from the JSON file, I had to embed the extracted text into the PDF file, this was the first time I manipulated a PDF file through Java code, I learned how to embed text using Apache PDFBox, and learned how it handles a PDF file.
- Debugging: Gained significant experience in identifying and fixing bugs, both within JabRef's codebase and external libraries.

Special thanks to my mentors [@InAnYan](https://github.com/InAnYan/) and [@subhramit](https://github.com/subhramit) for their guidance and support throughout the project. Without their mentorship, I wouldn't have been able to complete the project.

---