_This page is a work in progress._

This page documents syntax specific to kramdown-rfc2629. See [kramdown's markdown syntax guide](http://kramdown.gettalong.org/syntax.html) for generic syntax. 

## Document Metadata

The YAML header contains document metadata that maps to that expected by the [XML format](https://www.rfc-editor.org/rfc/rfc7991.html). This includes:

* `abbrev`: Abbreviated variant of the document title ([`abbrev` attribute of `title`](https://www.rfc-editor.org/rfc/rfc7991.html#section-2.60.1))
* `area`: The IETF area to which this document relates ([`area` element](https://www.rfc-editor.org/rfc/rfc7991.html#section-2.4))
* `author`: Information about a document's author ([`author` element](https://www.rfc-editor.org/rfc/rfc7991.html#section-2.7))
* `cat`: 
* `date`: Publication date ([`date` element](https://www.rfc-editor.org/rfc/rfc7991.html#section-2.17))
* `docname`: 
* `entity`: 
* `ipr`: Intellectual property status of the document ([`ipr` attribute of `rfc`](https://www.rfc-editor.org/rfc/rfc7991.html#section-2.17))
* `kw`: Keyword(s) applicable to the document ([`keyword` element](https://www.rfc-editor.org/rfc/rfc7991.html#section-2.28))
* `number`: 
* `obsoletes`: RFC number(s) or Internet-Draft name(s) that this document will obsolete ([`obsoletes` attribute of `rfc`](https://www.rfc-editor.org/rfc/rfc7991.html#section-2.45.8)
* `pi`:
* `seriesno`:
* `title`: The document title ([`title` element](https://www.rfc-editor.org/rfc/rfc7991.html#section-2.60))
* `updates`: RFC number(s) or Internet-Draft name(s) that this document will update ([`updates` attribute of `RFCs`](https://www.rfc-editor.org/rfc/rfc7991.html#section-2.45.16)
* `wg`: The Working Group (IETF) or Research Group (IRTF) from which this document originates ([`workgroup` element](https://www.rfc-editor.org/rfc/rfc7991.html#section-2.65))

## References