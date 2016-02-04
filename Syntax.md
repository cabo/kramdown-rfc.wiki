# Elements of kramdown-rfc syntax

## Additions to the kramdown syntax

Some additional syntax was added to the standard markdown syntax as already exhibited by kramdown.
Reference: `lib/kramdown-rfc2629.rb`, i.e., `class Kramdown::Parser::RFC2629Kramdown`

### {{}} syntax

An internal reference with an empty link text should have the form `[](#RFC7252)`.
Interestingly, this syntax is not specifically supported by kramdown.
So the following syntax was invented

* `{{ref}}` for an internal reference, regardless of biblio, section, figure, table.
* `{{?ref}}` for a biblio reference that automatically generates the entry as informative
* `{{!ref}}` for a biblio reference that automatically generates the entry as normative

### (()) and ((())) syntax

Markdown does not have index entries.  kramdown-rfc emulates some asciidoc/pandoc syntax here.

## Mapping kramdown's markdown elements to RFCXML

It is not always straightforward how to elicit RFCXML behavior where markdown has been shaped by its HTML background.

## The YAML header

Mostly documented by examples in [README.md](https://github.com/cabo/kramdown-rfc2629/blob/master/README.md#the-yaml-header)