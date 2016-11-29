# Conditional Random Fields - Questions

1. (motivational) Consider the example sentence from the previous <a href="https://github.com/ufal/NPFL095/wiki/Questions-MEMM">lecture</a>:  
`he/N can/V can/V a/N can/N`<br>
HMM is a generative model, meaning that it models the join probability P(o,s), so it can generate the most probable tag sequence.
<br>Consider the observation b<sub>3</sub> from <a href="https://github.com/ufal/NPFL095/wiki/Questions-MEMM">last lecture</a>?
<div style="text-align:center">b<sub>3</sub> = current word is “a” and next word is “can”</div>
Is there any way to employ such observation in HMM (meaning that if observation b<sub>3</sub> is true it will influence the tag prediction) without changing the states (i.e. tags)?

2. Make sure that you understand *shortcut notation*: P(Y<sub>v</sub>|X,Y<sub>w</sub>,w~v) in the definition of CRF in Section 3<br>
Compare the definition, Figure 2 on page 4 and the Figure below. <br>
<div align="center"><img src="https://s17.postimg.org/ify2b0d3j/crf.png"></div>
Which of those Figures corresponds with the definition?<br>What is missing in Figure 2 in the paper?
<br><br>
Suppose the CRF above (there are only those 3 Ys).<br>
Express the probability P(Y<sub>i-1</sub>|X, Y<sub>i</sub>, Y<sub>i+1</sub>) for the CRF in Figure above (use the definition). <br><br>
**Hint:** If you don't understand the shortcut notation, just ignore it and use your intuition (vertices connected by edges are not independent).

3. MEMMs suffer from Label Bias Problem. What about HMMs? Why?

4. Which of the following features are useful? Why?<br>
4a) X<sub>i</sub> = "can"<br>
4b) X<sub>i</sub> = "can" & Y<sub>i</sub> = N<br>
4c) X<sub>i</sub> = "can" & Y<sub>i-1</sub> = N<br>
4d) X<sub>i-1</sub> = "can" & Y<sub>i</sub> = N & Y<sub>i-1</sub> = V<br>
4e) X<sub>i-1</sub> = "can" & Y<sub>i</sub> = N & Y<sub>i+1</sub> = V<br>
4f) X<sub>i-2</sub> = "can" & Y<sub>i</sub> = V & Y<sub>i-1</sub> = N<br>
4g) X<sub>i+3</sub> = "can" & Y<sub>i</sub> = N & Y<sub>i-2</sub> = V<br>
4h) X<sub>1</sub> = "The" & Y<sub>i-1</sub> = N & Y<sub>i</sub> = N<br>
4i) X<sub>i</sub> has more letters than X<sub>i-1</sub> & Y<sub>i</sub> = N<br>
4j) X contains word "dog" & (Y<sub>i</sub> = N or Y<sub>i</sub> = V)<br>

5. CRFs have been specifically designed to overcome the Label Bias Problem.
From <it>Figure 2</it> you may observe that the only difference between CRF and MEMM is that the orientation of edges is discarded.
The paper states that "CRFs use the observation-dependent normalization Z(x) for conditional distributions" which is then later described as <img src="http://mathurl.com/zgzzzuh.png"> and then the notation is not used in the formula below (just to add more confusion to the paper).
<br>
<div align="center"><img src="http://mathurl.com/zvb4ysa.png"></div>
Let us now recall the formula used in MMEM.
<br>
<div align="center"><img src="http://mathurl.com/z42ko9q.png"></div>
The first formula predicts the probability of the tag sequence, while the second one predicts only probability of one tag, given the word and previous tag. <br>
Suppose that MEMM is given observation sequence o<sub>1</sub>,  o<sub>2</sub>, ...  o<sub>n</sub>. Using the formula above write down formula for the probability of the whole tag sequence, that is 
<br>
<div align="center"><img src="http://mathurl.com/z96tgl4.png"></div>
**Hint:** It is simple. Just use the formula from the <a href="http://www.ai.mit.edu/courses/6.891-nlp/READINGS/maxent.pdf">previous paper</a> written above. <br> If s = s<sub>i</sub> then s' = s<sub>?</sub>

6. Compare your formula from the 4th question and the formula from the paper (the first formula in the 4th question). <br>
What is the main difference?<br>
<br>**Hint:** Notation is different but note that the numerators are quite similar.

7. Let's suppose that we have a CRF for the data "he/N can/V can/V a/N can/N" and these features:<br>
f<sub>1</sub>: X<sub>i</sub> = can & Y<sub>i</sub> = V && (Y<sub>i-1</sub> = N || Y<sub>i-1</sub> = V)<br>
f<sub>2</sub>: X<sub>i</sub> = can & (Y<sub>i</sub> = N || Y<sub>i</sub> = V) & Y<sub>i-1</sub> = N<br>
g<sub>1</sub>: X<sub>i</sub> = he & Y<sub>i</sub> = N<br>
<br>
7a) |Y| = ?<br>
7b) Simplify (as much as possible) the 
<br><div align="center"><img src="http://mathurl.com/jscyj6z.png"></div><br>
expression in Formula 1, given the above definitions of f<sub>1</sub>, f<sub>2</sub> and g<sub>1</sub>.<br><br>
7c) (bonus question) Let's suppose, that λ<sub>1</sub>=1, λ<sub>2</sub>=1, μ<sub>1</sub>=1.<br>
Explain (either in the rigorous math way, or just your own words) why the 
<br><div align="center"><img src="http://mathurl.com/jscyj6z.png"></div><br>
expression in Formula 1 (page 3) and 
<br><div align="center"><img src="http://mathurl.com/grdfp34.png"></div><br>
(numerator in the formula on page 4) give the same result.
<br><br>
**Hint:** The alpha-like symbol ∝ means "is directly proportional", i.e. A∝B ⇔ A=k*B & k≠0. See [Wikipedia](http://en.wikipedia.org/wiki/Proportionality_%28mathematics%29#Direct_proportionality).<br>
The vertical bar in "y|<sub>v</sub>" does not mean conditional probability, see its definition under Formula 1.<br>
<br>
