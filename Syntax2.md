_This page is a work in progress._

This page documents syntax specific to kramdown-rfc2629. See [kramdown's markdown syntax guide](http://kramdown.gettalong.org/syntax.html) for generic syntax. 

## Document Metadata

The YAML header contains document metadata that maps to that expected by the [XML format](https://www.rfc-editor.org/rfc/rfc7991.html). This includes:

* `abbrev` (string): Abbreviated variant of the document title ([`abbrev` attribute of `title`](https://www.rfc-editor.org/rfc/rfc7991.html#section-2.60.1))
* `area` (string): The IETF area to which this document relates ([`area` element](https://www.rfc-editor.org/rfc/rfc7991.html#section-2.4))
* `author` (hash): Information about a document's author; see below for content model ([`author` element](https://www.rfc-editor.org/rfc/rfc7991.html#section-2.7))
* `cat` or `category`: Document category ([`category` attribute of `rfc`](https://www.rfc-editor.org/rfc/rfc7991.html#section-2.45.1))
* `date` (date): Publication date ([`date` element](https://www.rfc-editor.org/rfc/rfc7991.html#section-2.17))
* `docname`: The document filename ([`docName` attribute of `rfc`](https://www.rfc-editor.org/rfc/rfc7991.html#section-2.45.3))
* `entity` (hash): Additional entity declarations that can be referenced as `{{&entityname}} in the text. 
* `informative` (hash): Informative references; see below for content model
* `ipr` (string): Intellectual property status of the document ([`ipr` attribute of `rfc`](https://www.rfc-editor.org/rfc/rfc7991.html#section-2.17))
* `kw` (string): Keyword(s) applicable to the document ([`keyword` element](https://www.rfc-editor.org/rfc/rfc7991.html#section-2.28))
* `normative` (hash): Normative references; see below for content model
* `number` (string): The RFC number ([`number` attribute of `rfc`](https://www.rfc-editor.org/rfc/rfc7991.html#section-2.45.7))
* `obsoletes` (string): RFC number(s) or Internet-Draft name(s) that this document will obsolete ([`obsoletes` attribute of `rfc`](https://www.rfc-editor.org/rfc/rfc7991.html#section-2.45.8))
* `pi` (hash or array): Processing instructions to add to the XML. If a hash, names map to values; if an array, all values are "yes".
* `seriesno`:
* `title` (string): The document title ([`title` element](https://www.rfc-editor.org/rfc/rfc7991.html#section-2.60))
* `updates` (string): RFC number(s) or Internet-Draft name(s) that this document will update ([`updates` attribute of `RFCs`](https://www.rfc-editor.org/rfc/rfc7991.html#section-2.45.16))
* `wg` or `workgroup` (string): The Working Group (IETF) or Research Group (IRTF) from which this document originates ([`workgroup` element](https://www.rfc-editor.org/rfc/rfc7991.html#section-2.65))

For example:

~~~ yaml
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
entity:
  SELF: "[RFCXXXX]"
~~~

### Authors

### References