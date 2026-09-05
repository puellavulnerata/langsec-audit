# branco-set-theory-slides-2018

Slide deck for the same work as [[branco-set-theory-exploits-2018]]; see
`branco-set-theory-exploits-2018.md`. Read for phase 2 and found to add nothing beyond the
paper except one admission the paper does not make: the slide defining exploit-primitive
properties states "Limitation: We did not model partial", so the model's five properties
(arbitrary addresses, content, operation, number of times, time) are all-or-nothing and a
partially controlled read or write has no representation in it — which matters because
partial control is the common case in real bugs and the model would score it as no
primitive at all.
