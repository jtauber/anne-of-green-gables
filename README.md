# anne-of-green-gables

text encoding and analysis of Anne of Green Gables

`/raw/` contains various texts downloaded. See `/raw/sources.md` for details.

The four texts with filenames beginning `gutenberg` have been consolidated into an eclectic corrected text `/gutenberg_0.txt`.

The text beginning `wikisource` was corrected in `/wikisource_0.txt`.

The equivalent files in `/text-prep/` are a custom-encoding of the texts such that they can easily be compared to both the raw files and to the corrected texts. The script `/scripts/check-text-prep.py` checks that the `text-prep` files do indeed capture both the raw texts and correct texts.

## The marked-up text

A second transcription, made from Wikisource in 2023, has been marked up in XML. **This is the text to use.**

- `/docs/all.xml` is the marked-up text, also online at <https://jtauber.github.io/anne-of-green-gables/all.xml>. `/text-prep/wikisource_F.xml` is the same text with its DTD, `/text-prep/wikisource_F.dtd`.
- `/docs/all.txt` has one paragraph, heading or line of verse per line, each with a reference such as `20.030`.
- `/anne-markup.tsv` is similar, but keeps the markup. `/scripts/cite_index.py` makes it from `/docs/all.xml`.

## Current Status

In December 2026 the marked-up text was compared with `/wikisource_0.txt`. Chapter titles aside, they differed in 73 places, mostly punctuation. Claude checked each place against scans of the L. C. Page & Company first edition: the [Fourth Impression](https://archive.org/details/cu31924013243963) (September 1908) and the [Eleventh Impression](https://archive.org/details/anneofgreengable00mont_11) (August 1909).

- In 71 places the book agrees with the marked-up text. For 59 of these the check used the automatic text of the 1908 scan; the rest were looked up one by one.
- In one place it agrees with `/wikisource_0.txt`: a closing quotation mark after "And Ruby Gillis says—" (20.030), now added to the marked-up text.
- One place can't be settled: "dinnertime" (4.029), which the book splits at the end of a line, so it could be "dinner-time".

`/wikisource_0.txt` has not been changed, so it still has the errors this found.

The book's own misprints are kept, such as the missing quotation mark after "to forget," (16.007).
