_This is just a start w/ bits added as they come up_

## Whitespace Handling
Whitespace is generally removed from values and is handled by each Property by a `Trimmer` class.  The `StrProp` uses the `QuotedSpacePreservingTrimmer` which will preserve whitespace inside of double quotes.  All other standard properties use the `TrimToNullTrimmer`.

The `TrimToNullTrimmer` simply removes all whitespace on either end of a value.  If the result is a zero length string, the value becomes null.  This is appropriate for almost every type of value except for strings where you might actually want to configure a string of spaces (or a tab, which would be better) as line indents for a code formatter.

Since whitespace is handled differently across source formats, the `QuotedSpacePreservingTrimmer` (_QSPT_) uses quoted text to 'solve' whitespace in most situations for string values.  The _QSPT_ first trims to null, then, if the remaining text begins and ends with double quotes, those quotes are removed and the string inside the quotes, including whitespace, is preserved as the actual value.

Here are a few examples of the _QSPT_ trimming behavior, using ... to represent whitespace and :: to separate the raw value on the left from the trimmed value on the right:
* ...&nbsp;&nbsp;&nbsp;&nbsp;::&nbsp;&nbsp;&nbsp;&nbsp;\[\[null]] &nbsp;&nbsp;&nbsp;_(An all whitespace raw value is trimmed to null)_
* \[\[null]] &nbsp;&nbsp;&nbsp;&nbsp;::&nbsp;&nbsp;&nbsp;&nbsp; \[\[null]]
* ...abc... &nbsp;&nbsp;&nbsp;&nbsp;::&nbsp;&nbsp;&nbsp;&nbsp; abc &nbsp;&nbsp;&nbsp;_(whitespace on either side of text removed)_
* "...abc..." &nbsp;&nbsp;&nbsp;&nbsp;::&nbsp;&nbsp;&nbsp;&nbsp; ...abc... &nbsp;&nbsp;&nbsp;_(Quotes are removed and all characters inside preserved)_
* ..."...abc..."... &nbsp;&nbsp;&nbsp;&nbsp;::&nbsp;&nbsp;&nbsp;&nbsp; ...abc... &nbsp;&nbsp;&nbsp;_(same result - whitespace outside the quotes is removed)_
* ...some "words" you said... &nbsp;&nbsp;&nbsp;&nbsp;::&nbsp;&nbsp;&nbsp;&nbsp; some "words" you said &nbsp;&nbsp;&nbsp;_(No special quote handling here)_
* ..".some "words" you said.".. &nbsp;&nbsp;&nbsp;&nbsp;::&nbsp;&nbsp;&nbsp;&nbsp; .some "words" you said.
* .."".. &nbsp;&nbsp;&nbsp;&nbsp;::&nbsp;&nbsp;&nbsp;&nbsp; \[\[Empty String]] &nbsp;&nbsp;&nbsp;_(Using quotes, it is possible to assign an empty string)_