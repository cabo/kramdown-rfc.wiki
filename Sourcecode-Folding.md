# Sourcecode Folding

Kramdown-rfc can fold (RFC 8792) your sourcecode (code) blocks so they fit into the 72 columns allocated for plaintext RFCs (minus 3 columns for indentation, resulting in 69 columns).

This can be done during including a file, or during post-processing a code block and creating a `<sourcecode>` element.

Examples (here for json -- you must give a type so kramdown-rfc selects `<sourcecode>` over `<artwork>`.
```
~~~ json
{::include-fold filename}
~~~
```

```
~~~ json
{ "a": "verylongstringthatjsoncannotbreakintomultiplelinesoweneedRFC8792todothatwork" }
~~~
{: post="fold" }

The first example does the folding with an include.
The second is an option if there is no include (if you like your examples to be in the .md).

## advanced use

The "fold" mechanics actually has options:

```
{::include-fold55left2dry filename}
post="fold55left2dry"
```

The optional first number gives the number of columns (default as needed for RFC: 69, 55 in the above example).
The additional string “left” is optional and causes aligning of broken off fragments to the left (default is right); if "left" is given, a number (here 2) is the number of columns used as indent for that (default 0).
The additional string “dry” is optional and leaves out the many equals signs from the Note: line (style question). 

So mainly the decision is align the broken-off fragments left or right, and, if left, how much indent to give.
Right-aligned generally works best (and is default), so the fragments doe not get into the way of seeing the start of the lines.
For the OCD crowd, left-aligned provides something more orderly; "left" is much better if it is combined with an indent (like the 2 above).

## TODOs:

a way to prefer breaking on specific characters, e.g., prefer break on “#” over break on “-“.

## RFC 8792 folding and `kramdown-rfc-extract-sourcecode`

If `kramdown-rfc-extract-sourcecode` sees RFC 8792 folding, this is undone before the extracted file is written out.