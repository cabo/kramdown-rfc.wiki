This page collects snippets for copy/paste that have been found useful to have on quick-dial.

# Snippets for YAML front matter

## kramdown_options in YAML

These are processing options that are often selected.

~~~
kramdown_options:
  ol_start_at_first_marker: true
  nested_ol_types: 1, i, a
  transliterated_header_ids: true
  auto_id_prefix: sec-
~~~

## xml2rfc v3 options

These are processing instructions understood by xml2rfc.
Right now, this includes silencing warnings and selecting plaintext
table layout variants.

~~~
v3xml2rfc:
  silence:
  - Expected one of the permitted words or phrases from RFC 2119
  - The document date .*? is more than 3 days away from today's date
  - Found SVG with width or height specified
  # table_borders: full
  table_borders: light
  # table_borders: minimal
~~~

## author or contributor section:

Use the vertical bar `|` to separate first name(s) from last name(s).
A text string in the contributor list is used to start the section.
`contribution:` is used for a small text string attached to an entry.

~~~
author:
- name: Carsten Bormann
  org: Universität Bremen TZI
  street: Postfach 330440
  city: Bremen
  code: D-28359
  country: Germany
  phone: +49-99-421-218-63921
  email: cabo@tzi.org

contributor:
- >
    The following people have substantially contributed to this document:
- name: Peter | van der Stok
  org: consultant
  phone: "+3199625097806"
  email: stokcons@123mail.nl
  uri: https://vanderstok.tech
  role: editor
  contribution: >
    Peter started all this.

~~~

## Tools

### Looking for missed opportunities for section references

Emacs (occur on HTML): `[^>]\(Section\|Appendix\)`

