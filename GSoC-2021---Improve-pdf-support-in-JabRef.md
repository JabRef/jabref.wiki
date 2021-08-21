| __Student__            | Benedikt Tutzer                           |
|------------------------|-------------------------------------------|
| __Organization__       | [JabRef]                                  |
| __Primary repository__ | [JabRef/jabref]                           |
| __Project name__       | Improve pdf support in JabRef             |
| __Project mentors__    | Oliver Kopp and Carl Christian Snethlage  |
| __Project page__       | [Google Summer of Code 2021 Project Page](https://summerofcode.withgoogle.com/projects/#6217308319514624) |
| __Status__             | Complete                                  |

## Project summary

JabRef had only limited support to interact with pdfs. It could only read XMP metadata and open linked PDFs. Since pdfs are a common format to share scientific papers, this needed to be improved.
Thanks to the features implemented by Benedikt Tutzer during Google Summer of Code 2021, JabRef users can now:

* write XMP metadata to PDFs from the command line
* extract PDF metadata
* * by sending the PDF to JabRefs [Grobid] server
* * by importing embedded BibTeX files
* * by importing a verbatim BibTeX entry given on the first page of the PDF
* * by merging the metadata obtained from the methods mentioned above automatically or using a merge dialogue.
* search the contents of all linked PDF documents

## Pull requests to _main_ branch

### Project-related work

#### [7814] CLI option to write XMP metadata to pdfs
This expands JabRef's CLI to allow users to write XMP metadata of selected entries in their database to linked PDFs.

#### [2383] Search in PDF Files
Started in May 2017 by Linus Dietz, this PR implements a fulltext-search feature based on [Apache Lucene].
The PR was taken over by Benedikt Tutzer as Part of this GSoC project.
Tasks done by Benedikt:
* Fix and update dependencies
* Redefine what fields are indexed
* Synchronization of Index with Bib-Database
* * At startup:
* * * Add all PDF's to the index that were not indexed before
* * * Update all index-entries for PDF's that changed since they were indexed
* * * Remove all index-entries for PDF's that were removed
* * During use:
* * * Add PDFs that are linked by the user
* * * Remove PDFs that are unlinked by the user
* Interface to search in the index
* Presentation of search results

#### [7931] Fix broken GroupDialog
This PR fixes an issue introduced with the fulltext-search feature

#### [7980] Fulltext Index: Only index local pdf files
This PR makes sure only local PDF files are added to the index.

#### [7981] Improved progress indication for fulltext-index operations
This PR improves the presentation of the indexing-progress.

#### [7989] Improve presentation of fulltext search results _(under review)_
This PR improves how results are presented to the users.

#### [7947] Implement more pdf importers
This PR adds multiple importers that can be used to determine metadata from PDF files:
* PdfVerbatimBibTextImporter looks for a verbatim BibTeX entry on the first page of the pdf
* PdfEmbeddedBibFileImporter looks for an embedded BibTeX file in the pdf
* PdfGrobidMetadataImporter sends the pdf to the Web API at http://grobid.jabref.org to determine the metadata using the Deep-Learning Library [Grobid]
* PdfMergeMetadataImporter merges the metadata found by other importers. If identifiers were found (DOI or ISBN), metadata is fetched for the identifier as well.

#### [7963] Remove DOI lookup from PdfContentImporter
As the PdfMergeMetadataImporter now looks-up DOI and ISBN anyhow, there is no need to do that in the individual importers any more. This PR removes the DOI lookup from the previousely existing PdfContentImporter.

#### [7929] Implement an interface to import PDF metadata from multiple sources (XMP, Grobid, ...)  _(under review)_
This implements an n-way merge dialog to allow the user to extract metadata from multiple sources and then select what metadata to store in the database.
#### [8001] Reordered Pdf-Importer priorities
This PR reorders the priorities of the pdf-importers.

#### [8002] Preferences for Grobid  _(under review)_
This PR makes all interaction with the Grobid-Server Opt-in. This is to make sure JabRef does not send PDF's to the Web-Service without the users clear intent to do so.

#### [8003] Refactor processCitation in GrobidService to match processPdf
Follow up that improves the UnitTests.


### Out of the project

#### [7797] Added auto-key-generation task to task-progress
#### [7804] JournalAbbreviation search feature
#### [7907] Removed references to apache commons logging
#### [8006] [PoC] Introduced read/write interface for preferences
This is a proof-of-concept to change how passing preferences objects is handeled in JabRef.

## Pull requests related to project in other repositories
The API of Grobid maily returns [TEI] for most requests. We added BibTeX support for the request we use for the metadata extraction.
#### [800] Accept application/x-bibtex for processHeaderDocument

## Before GSoC

#### [6469] Fix bracket collisions
#### [6443] Implement task progress indicator (and dialog) in the toolbar
#### [6437] Fixed entry duplication on file download
#### [6436] Cleanup dead code
#### [6381] Added a download checkbox to the import dialog

## Statistics

| __Total commits__ |   10 |
|-------------------|------|
| __Lines added__   | 1710 |
| __Lines removed__ |  211 |

(For commits made by Benedikt Tutzer during GSoC 2021 to JabRef's main branch only. Commits were squashed before counting.)

## Blog posts
[Project blogpost]

[JabRef]: http://www.jabref.org
[JabRef/jabref]: http://github.com/JabRef/jabref
[Google Summer of Code 2019 Project Page]: https://summerofcode.withgoogle.com/projects/#6055042405105664
[TEI]: https://tei-c.org/
[Apache Lucene]: https://lucene.apache.org/
[Grobid]: https://grobid.readthedocs.io/en/latest/

[7814]: https://github.com/JabRef/jabref/pull/7814
[7929]: https://github.com/JabRef/jabref/pull/7929
[7931]: https://github.com/JabRef/jabref/pull/7931
[7947]: https://github.com/JabRef/jabref/pull/7947
[7963]: https://github.com/JabRef/jabref/pull/7963
[7980]: https://github.com/JabRef/jabref/pull/7980
[7981]: https://github.com/JabRef/jabref/pull/7981
[7989]: https://github.com/JabRef/jabref/pull/7989
[8001]: https://github.com/JabRef/jabref/pull/8001
[8002]: https://github.com/JabRef/jabref/pull/8002
[8003]: https://github.com/JabRef/jabref/pull/8003
[8006]: https://github.com/JabRef/jabref/pull/8006
[2838]: https://github.com/JabRef/jabref/pull/2838

[7797]: https://github.com/JabRef/jabref/pull/7797
[7804]: https://github.com/JabRef/jabref/pull/7804
[7907]: https://github.com/JabRef/jabref/pull/7907


[6469]: https://github.com/JabRef/jabref/pull/6469
[6443]: https://github.com/JabRef/jabref/pull/6443
[6437]: https://github.com/JabRef/jabref/pull/6437
[6436]: https://github.com/JabRef/jabref/pull/6436
[6381]: https://github.com/JabRef/jabref/pull/6381

[800]: https://github.com/kermitt2/grobid/pull/6381

[Project blogpost]: https://blog.jabref.org/#july-04-2021-%E2%80%93-jabref-gsoc%E2%80%9921-projects