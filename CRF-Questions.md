# Conditional Random Fields - Questions

1. Definition of CRF in Section 3 contains a formula with a shortcut notation: P(Y<sub>v</sub>|X,Y<sub>w</sub>,w~v)<br>
1a) Try to rewrite this general formula using some more clear notation (or explain it in your words).<br>
1b) Rewrite the formula for the chain-structured case of CRF.<br>
**Hint:** If you don't understand the shortcut notation, just ignore it and use your intuition (vertices connected by edges are not independent).

2. MEMMs suffer from Label Bias Problem. What about HMMs? Why?

3. Which of the following features are meaningful? Why?<br>
3a) X<sub>i</sub> = "can"<br>
3b) X<sub>i</sub> = "can" & Y<sub>i</sub> = N<br>
3c) X<sub>i</sub> = "can" & Y<sub>i-1</sub> = N<br>
3d) X<sub>i-1</sub> = "can" & Y<sub>i</sub> = N & Y<sub>i-1</sub> = V<br>
3e) X<sub>i-1</sub> = "can" & Y<sub>i</sub> = N & Y<sub>i+1</sub> = V<br>
3f) X<sub>i-2</sub> = "can" & Y<sub>i</sub> = V & Y<sub>i-1</sub> = N<br>
3g) X<sub>i+3</sub> = "can" & Y<sub>i</sub> = N & Y<sub>i-2</sub> = V<br>
3h) X<sub>1</sub> = "The" & Y<sub>i-1</sub> = N & Y<sub>i</sub> = N<br>
3i) X<sub>i</sub> has more letters than X<sub>i-1</sub> & Y<sub>i</sub> = N<br>
3j) X contains word "dog" & (Y<sub>i</sub> = N || Y<sub>i</sub> = V)<br>

4. Let's suppose that we have a CRF for the data "he/N can/V can/V a/N can/N" and these features:<br>
f1: X<sub>i</sub> = can & Y<sub>i</sub> = V && (Y<sub>i-1</sub> = N || Y<sub>i-1</sub> = V)<br>
f2: X<sub>i</sub> = can & (Y<sub>i</sub> = N || Y<sub>i</sub> = V) & Y<sub>i-1</sub> = N<br>
g1: X<sub>i</sub> = he & Y<sub>i</sub> = N<br>
<br>
4a) |Y| = ?<br>
4b) Draw a CRF for the given data!<br>
4c) Simplify (as much as possible) the exp(…) expression in Formula 1, given the above definitions of f1, f2 and g1.<br>
**Hint1:** The alpha-like symbol ∝ means "is directly proportional", i.e. A∝B ⇔ A=k*B & k≠0. See [Wikipedia](http://en.wikipedia.org/wiki/Proportionality_%28mathematics%29#Direct_proportionality).<br>
**Hint2:** The vertical bar in "y|<sub>v</sub>" does not mean conditional probability, see its definition under Formula 1.<br>
<br>
4d) (optional) Let's suppose, that λ<sub>1</sub>=1, λ<sub>2</sub>=1, μ<sub>1</sub>=1.<br>
Show, that exp(…) expression in Formula 1 (page 3) and ∏<sub>i=1..n+1</sub>M<sub>i</sub>(y<sub>i-1</sub>,y<sub>i</sub>|x) in formula on page 4 give the same result.
