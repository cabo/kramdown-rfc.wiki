## References to papers

For scientific publications, typically just using the DOI of a document is enough, as in the front YAML:

    informative:
      myanchor: DOI.10.1109/MIC.2012.29

or inline in the text:

    {{?anotheranchor=DOI.10.1109/MCOM.2017.1600534}}

If you want to add an annotation, YAML syntax requires that you pull down the DOI reference:

    informative:
      thebook:
        =: DOI.10.1002/9780470686218
        ann: >
          This contains the original description of the technique later described in RFC 8930.

Note that the RFC editor is likely to tweak the references automatically generated from DOIs, so maybe you can leave the details to Ted Harrison, RFC production center's Citation Specialist (and possibly leave him an annotation to work from).

## Section References into Reference Groups

https://mailarchive.ietf.org/arch/msg/rfc-markdown/XZQ5f7YHQJ58e7sUfGHBWJ14xe8/

```
[Rfc-markdown] 1.7.2: Handle section references into referencegroups
Carsten Bormann <cabo@tzi.org> Sat, 28 October 2023 19:50 UTC

Up to now, it was really hard to reference into a referencegroup (STD
or BCP reference), as that reference could possibly contain multiple
RFCs, and one would need to be explicit which one was meant with the
section reference.

For RFC 9485, the RPC devised a way to express in RFCXML section
references into RFCs that are in reference groups.  
This convention is now supported by kramdown-rfc.

New syntax: RFC8949@STD94
(Single RFC @ Reference Group)

This can be used for section references:

See {{Section 10 of RFC8996@BCP195}}.
See {{Section 10 ("Security Considerations") and 11 ("Privacy Considerations") of RFC8996@BCP195}}.

Nicknames (-xxx) and norm/inform flags only work to the right side of an @:

See {{Appendix D of RFC8949@!STD94}}.
See {{Appendix D of RFC8949@-cbor}}.

The left hand side of an @ MUST be an RFC number; breakage otherwise.
(Indirection would be great for the left hand side; 
this is for further study.)

For completeness, the @ syntax somewhat redundantly also works for
non-section references into reference groups:

See {{RFC8949@?STD94}}.
See {{RFC8949@STD94}}.
```