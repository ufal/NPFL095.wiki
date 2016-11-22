# Conditional Random Fields - Questions

1. Definition of CRF in Section 3 contains a formula with a shortcut notation:
![P(Y_v|X,Y_w,w~v)](https://wiki.ufal.ms.mff.cuni.cz/lib/exe/fetch.php?cache=&media=latex%3Aabef21536e853c1d10438af596bdbc51.png "P(Y_v|X,Y_w,w~v)")

a) Try to rewrite this general formula using some more clear notation (or explain it in your words).
b) Rewrite the formula for the chain-structured case of CRF.

Hint: If you don't understand the shortcut notation, just ignore it and use your intuition (vertices connected by edges are not independent).

2. MEMMs suffer from Label Bias Problem. What about HMMs? Why?

3. Which of the following features are meaningful? Why?

a) X_i == "can"
b) X_i == "can" && Y_i == N
c) X_i == "can" && Y_y-1 == N
d) X_y-1 == "can" && Y_i == N && Y_i-1 == V
e) X_i-1 == "can" && Y_i == N && Y_i+1 == V
f) X_i-2 == "can" && Y_i == V && Y_i-1 == N
g) X_i+3 == "can" && Y_i == N && Y_i-2 == V
h) X_1 == "The" && Y_i-1 == N && Y_i == N
i) X_i has more letters than X_i-1 && Y_i == N
j) X contains word "dog" && (Y_i == N || Y_i == V)

4. Let's suppose, that we have a CRF for the data "he/N can/V can/V a/N can/N" and these features:

f1: X_i == can && Y_i == V && (Y_i-1 == N || Y_i-1 == V)
f2: X_i == can && (Y_i == N || Y_i == V) && Y_i-1 == N
g1: X_i == he && Y_i = N

a) |Y| = ?
b) Draw a CRF for given data!
c) Simplify (as much as possible) the exp(…) expression in Formula 1, given the above definitions of f1, f2 and g1.

Hint1: The alpha-like symbol means "is directly proportional", i.e.
![](https://wiki.ufal.ms.mff.cuni.cz/lib/exe/fetch.php?cache=&media=latex%3A75b5181402d1bb138ce559204b92e8fa.png)
http://en.wikipedia.org/wiki/Proportionality_%28mathematics%29#Direct_proportionality

Hint2: The vertical bar in Graph does not mean conditional probability, see its definition under Formula 1.

d) (optional) Let's suppose, that

  <latex>\lambda_1</latex> = 1
  <latex>\lambda_2</latex> = 1
  <latex>\mu_1</latex> = 1

Show, that exp(…) expression in Formula 1 (page 3) and [](https://wiki.ufal.ms.mff.cuni.cz/lib/exe/fetch.php?cache=&media=latex%3A776b82ff8f205ab4320c119ec436a9bf.png) in formula on page 4
give the same result.
