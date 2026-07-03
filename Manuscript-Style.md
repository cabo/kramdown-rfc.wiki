This page will collect view on the style of the markdown manuscript (as opposed to style concerning the XML or the formatted documents).

## NSNL (new sentence, new line)

On 23. Apr 2025, at 16:13, Michael Richardson <mcr+ietf@sandelman.ca> wrote:

What would also help would be if everyone started every new sentence on a
newline.  
It doesn't matter if they wrap the sentence into multiple lines,
but having a new sentence on a newline simplifies git diff.

## sembr (Semantic Line Breaks)

[Semantic Line Breaks](https://sembr.org/)
goes slightly beyond NSNL in terms of
how to think about structuring line breaks
in a document that will be subject to `git diff`.

sembr works well with kramdown-rfc.