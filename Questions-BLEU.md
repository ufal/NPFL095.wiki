You can skip sections 4 and 5 in the paper.

1) Section 2.1.1. defines p_n as a fraction where the denominator is "_the number of candidate n-grams in the test corpus_".
Compute this denominator for **p_3** and a test corpus with three sentences with lengths **3**, **4** and **5**.
 
2) Do we need source-language sentences for computing BLEU?

3) Let's have a corpus with two sentences:<br>
_Die Katze ist auf der Matte_<br>
_Lesegruppe ist meine Lieblingsklasse_

Reference translation 1:<br>
_The cat is on the mat_<br>
_Reading group is my favourite class_

Reference translation 2:<br>
_There is a cat on the mat_<br>
_I love RG_

Machine translation:<br>
_cat is cat_<br>
_Reading group is my nightmare_

Compute **BLEU** and **BP** (for the whole corpus) of the machine translation compared to the two references.
Use the standard BLEU definition, i.e. _case insensitive_, _N=4_, _w_n=1/4_, _log(x)_ is the natural logarithm (_ln(x)_).

4) We computed a BLEU score for a given test set with three reference translations.
Then a new reference translation became available,
so we computed a new BLEU score for the same test set with four references (three old, one new).
Can the new BLEU score be lower than the old score? Can it be higher? Why?

5) Can you think of any problems in BLEU metrics (for Czech or any other language)? Name them.