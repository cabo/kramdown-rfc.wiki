# Sourcecode Folding

Kramdown-rfc can fold (RFC 8792) your sourcecode (code) blocks so they fit into the 72 columns allocated for plaintext RFCs (minus 3 columns for indentation, resulting in 69 columns).

This can be done during including a file, or during post-processing a code block and creating a `<sourcecode>` element.

[types]: https://www.rfc-editor.org/rpc/wiki/doku.php?id=sourcecode-types

Examples (here for json -- you must give a [sourcecode type][types] so kramdown-rfc selects `<sourcecode>` over `<artwork>`.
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
```

The first example does the folding while processing an include.
The second example demonstrates folding during post-processing (if you like your examples to be in the .md instead of including them).

Traditionally, we have kept sourcecode outside the manuscripts so we could run tools on that, even if they really were edited by humans and should be seen in the context of the markdown.
`kramdown-rfc-extract-sourcecode` changes that by neatly arranging all the sourcecode elements from an RFCXML file into a file tree; CI can now work on that.

The Datatracker's YANG checks do not do 8792 unfolding, the recommendation is not to fold YANG modules. Instead, wrap the descriptions in the source YANG file.

## Advanced Usage (styles)

The "fold" mechanics actually has options:

```
{::include-fold55left2dry filename}
or
post="fold55left2dry"
```

The optional first number gives the number of columns (default as needed for RFC: 69, 55 in the above example).
The additional string “left” is optional and causes aligning of broken off fragments to the left (default is to the right); if "left" is given, a number (here 2) is the number of columns used as indent for that (default 0).
The additional string “dry” is optional and leaves out the many equals signs from the Note: line (style question). 

So mainly the decision is: align the broken-off fragments left or right, and, if left, how much indent to give.
Right-aligned generally works best (and is default), so the fragments does not get into the way of seeing the start of the lines.
For the OCD crowd, left-aligned provides something more orderly; "left" is much better if it is combined with an indent (like the 2 above).

Note that you can use kramdown's ALD syntax to set a folding style:

    {:myfold: post="fold55left2dry"}

       ...

    {: #fig4711 myfold title="pseudocode for using 4711 in practice"}

## TODOs:

a way to prefer breaking on specific characters, e.g., prefer break on “#” over break on “-“.

## RFC 8792 folding and `kramdown-rfc-extract-sourcecode`

If `kramdown-rfc-extract-sourcecode` sees RFC 8792 folding, this is undone before the extracted file is written out.