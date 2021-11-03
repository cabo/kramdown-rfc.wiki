_This page is a work in progress._

This page documents syntax specific to kramdown-rfc2629. See [kramdown's markdown syntax guide](http://kramdown.gettalong.org/syntax.html) for generic syntax. 

kramdown-rfc2629 documents are markdown documents with multiple sections, each delimited by a new line starting with `---` and followed by a name. The possible sections are:

* Frontmatter - _required_
* Abstract - _required_
* Note(s) - _optional_
* Document Content - _required_
* Backmatter - _optional_

# Frontmatter

The very first YAML section has no name, and contains document metadata that maps to that expected by the [XML format](https://www.rfc-editor.org/rfc/rfc7991.html). This includes:

* `abbrev` (string): Abbreviated variant of the document title 
* `area` (string): The IETF area to which this document relates 
* `author` (array of hashes): Information about a document's author(s); see below for content model 
* `cat` or `category`: Document category
* `date` (date): Publication date 
* `docname`: The document filename 
* `entity` (hash): XML entity declarations that can be referenced as `{{&entityname}}` in the text. 
* `informative` (hash): Informative references; see below for content model
* `ipr` (string): Intellectual property status of the document 
* `kw` (string): Keyword(s) applicable to the document 
* `normative` (hash): Normative references; see below for content model
* `number` (string): The RFC number 
* `obsoletes` (string): RFC number(s) or Internet-Draft name(s) that this document will obsolete, comma-separated 
* `pi` (hash or array): Processing instructions to add to the XML. If a hash, names map to values; if an array, all values are "yes".
* `seriesno`:
* `smart_quotes` (array): Four entity names or character numbers to use as quotes (left single, right single, left double, right double).
* `title` (string): The document title 
* `updates` (string): RFC number(s) or Internet-Draft name(s) that this document will update, comma-separated 
* `wg` or `workgroup` (string): The Working Group (IETF) or Research Group (IRTF) from which this document originates

For example:

~~~ yaml
---
title: My Amazing Document For Everyone To Read and Enjoy
abbrev: MyDoc
docname: draft-wizardsrus-amazing-doc-latest
date: {DATE}
category: info
ipr: trust200902
area: General
wg: gendispatch
keyword: fabulous
pi: [toc, tocindent, sort refs, symrefs, strict, compact, inline]
updates: 1000,1001
entity:
  SELF: "[RFCXXXX]"
~~~

## Authors

Authors (whether of the document of a reference) are hashes with the following content model:

* `abbrev`: An abbreviation for the organization.
* `city`: The author's city of residence.
* `code`: The author's postal code.
* `country`: The author's country of residence.
* `email`: The author's e-mail address.
* `facsimile`: The author's facsimile number.
* `ins`: The author's abbreviated name -- initial(s), followed by surname. _Required_
* `name`: The author's full name. _Required_
* `org`: The author's organization.
* `phone`: The author's telephone number.
* `region`: The author's region of residence (e.g., state, province).
* `role`: The author's role within their organization.
* `street`: The author's street.
* `uri`: A URI for the author (e.g., home page).

For example:

~~~ yaml
author:
  -
    name: John Doe
    ins: J. Doe
    country: Albania
    uri: https://example.com  
~~~

## References

The details of references used in the document are normally held in the `normative` and `informative` hashes, with each key of these hashes being used as the short _reference identifier_ for the reference within the document.

The values of the references can take three forms: automatic, aliased, or full references, depending on your needs. Note that it is not necessary to list references in the front matter if they are fully-defined inline.

### Automatic References

Automatic references occur when the reference identifier matches the form used in [xml2rfc.ietf.org](https://xml2rfc.ietf.org/). 

For example,

~~~ yaml
normative:
  RFC2119:
  I-D.ietf-core-block:
  W3C.REC-xml.xml:
~~~

### Aliased References

An automatic reference can be aliased so that a different reference identifier is used in the document. For example,

~~~ yaml
informative:
  RFC7230: HTTP11
~~~

Here, both references to RFC7230 and the references section will use `[HTTP11]` as a reference identifier, instead of `[RFC2730]`.

### Full References

When a referenced document is not available in [xml2rfc.ietf.org](https://xml2rfc.ietf.org/), the full reference format can be used. It is a hash with the following possible member:

* `-` (string): An alias for the reference (see above)
* `ann` (string): An annotation for the reference
* `author` (array of hashes): The author(s) of the reference; see below for content model
* `date` (date): The publication date of the reference
* `format` (hash): The format(s) that the document is available in
* seriesinfo
* `target` (string): A URL for the referenced document 
* `title` (string): The referenced document's title

For example,

~~~ yaml
informative:
  TypedArray:
    -: ta
    target: https://www.khronos.org/registry/typedarray/specs/1.0/
    title: Typed Array Specification
    author:
      -
        ins: V. Vukicevic
        name: Vladimir Vukicevic
        org: Mozilla Corporation
      -
        ins: K. Russell
        name: Kenneth Russell
        org: Google, Inc.
    seriesinfo:
      ISBN: 9780470747995
      DOI: 10.1109/MIC.2012.29
    date: 2011-02-08
    format:
      TXT: http://foo.bar/baz.txt
      PDF: http://foo.bar/baz.pdf
    ann: >
      This is a long annotation.
~~~

# `abstract` -- Abstract

The abstract comes after the frontmatter, and is a short section describing the document's purpose.

For example,

~~~ markdown
--- abstract

This document documents how documents should document other documents.
~~~

Markup inside an abstract section has the same syntax as document content.

# `note_*` -- Note(s)

One or more additional sections can be created before or after the document content by staring a section header with `note_` and appending what the section's title should become.

For example:

~~~
---note_Note_to_Readers

You probably don't want to read this yet.
~~~

This will insert a section titled "Note to Readers" with the content indicated.

Markup inside a note section has the same syntax as document content.


# `middle` -- Document Content

## External References

References to external documents can take a few different forms. 

### Direct References

When a referenced document is defined in the front matter, it can be referenced inline using its reference identifier:

~~~ markdown
This is a very pleasing paragraph, but to fully understand it, 
you need to read the preceding specification {{RFC9999}}.
~~~

### Inline References

### Section References

## Internal References

## Source Code

## Index Entries

A document index can be created by manually annotating each occurrence of the terms to be indexed, like this:

~~~ markdown
The (((!widget))) can be inserted into the (((flux capacitor))) when necessary.
~~~

Here, the occurrence of "widget" in this sentence will be flagged as the primary reference for the term in the index, due to the `!` preceding the term. "Flux capacitor" will be indexed as well. Use quotes around terms with unusual characters.

Alternatively, indices can be automatically created by using the kramdown "abbrev" syntax somewhere in the document:

~~~ markdown
*[flux capacitor]:
*[widget]: Things
~~~

Here, all occurrences of "flux capacitor" in the document will be indexed, and all occurrences of "widget" will be indexed under "Things".

## Contact Names

## Links

## Comments

## Included Content

## Inline Attributes


# `back` -- Backmatter

Markup inside a back section has the same syntax as document content.
