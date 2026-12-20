# Open questions

## The dotted groups
`r.s.f.d. c.f. f.t′.f.` (S1), `r.l.b. s.n.c.` (S2), `r.l.n.` (S3), `d.s.z.` (S4), `n.t.d.` (S5), `n′.r.n.` (S6).

- They are letters of the song: the squares only match the song when they are counted in.
- They are chosen: 27 letters, all consonants, only ten different ones (b c d f l n r s t z), while 27 letters taken at random from the song would include about ten vowels.
- They are placed: middle row or centre-symmetric pairs.
- In S2 the second group is the first group shifted by one letter in the alphabetical list b c d f l n r s t z (r→s, l→n, b→c), which suggests a 10-letter digit code in alphabetical order.
- Under such a code no group reads as an obvious date, and S1's four-letter group cannot read 19xx.

Most likely: numbers (a date, a class, a school number) in a 10-consonant code. One outside fact, such as the year of burial, the class or the school, would fix the code.

## The remaining differences
Cut once into six pieces, the song accounts for S2 to one letter. S1 most likely begins with the song's title (9 of the 11 letters it has left over without the title are letters of *Einheitslied*); with the title it is 7 letters off. S3 has fewer cells than its text (162 for 170 letters: the writer dropped some letters); S4, S5 and S6 differ by 8–12 letters left over or missing (`results/partition.txt`). For S4 the differences are on the paper: on the 2015 scans its extra *l* are clearly written *l*. The other squares have not been re-checked letter by letter; page 2 (the end of S5 and all of S6) is water-damaged and a few of its letters are uncertain. Whether the differences are the writer's slips or the wording of the printed copy the writer used is open; a GDR songbook or school printing of the song would settle it.

**Where the leftovers come from** (`src/leftovers.py`, `results/leftovers.txt`). Three explanations were tested against random copying slips of the same size:
- **Not a skipped, added or swapped word.** The best single word-level edit (deleting or adding a run of up to four words, or both) explains no more than it does on random slips. So the leftovers are not a different wording of whole words either.
- **Not a misplaced square boundary.** Moving any boundary between two squares on the paper by up to 13 letters improves the total fit by at most 2 letters.
- **Most likely misread handwriting (a lead, not established).** The extra and missing letters pair up as cursive look-alikes (pairs fixed in advance: *e/l, e/i, e/c, i/l, n/u, v/u, a/o*) more often than random slips do: 7 pairs against 4.0 ± 1.6 expected, p ≈ 0.07. Most of it is *e* and *l*, in both directions: S4 has *l* where the song has *e* three times, and S3, just before it, has extra *e* and a missing *l*. S5 adds an *n* for *u*. These are not our misreadings (S4's *l* are clearly the writer's looped *l* on the 2015 scans), so the writer wrote *l* where the source had *e*. That is what copying from someone else's cursive handwriting produces, much more than copying from print: the writer most likely copied the song from a handwritten copy.

## The disagreements left under the key
With Craig Vander Galien's key, 938 of 978 letters fall into place against his reconstruction of the writer's wording; 40 disagree, and 36 cells were left out by the writer when copying (3 in S1, 7 in S3, two rows of S6). Two checks by Youngwoo Yoon ([Cyphersolver #1402](https://github.com/dbourdeau/cyphersolver/issues/1402), December 2026) point at where some of the disagreements come from:
- In S6, row 8 (line 24 of the note), setting aside one letter and inserting one unknown cell brings six more letters into place, and that happens nowhere else on the sheets: a possible copying slip by the writer.
- The 2015 d3.ru transcript reads three cells of S6 as *uri* where our v3.4 reads *rir*; with that reading the row matches 13 of 13 instead of 10 of 13.

Both should be settled on the original sheets or better photographs, not by the fit. Until then v3.4 stays as published.

## The author
No name is written in the note. The profile: someone who knew a GDR youth song well, wrote it out in a neat school hand, and buried the bottle in Baltiysk by Lenin Street 64–66. A guess, not a finding: a child from a Soviet forces family that had lived in East Germany, perhaps around 1994 when the building there was under construction.
