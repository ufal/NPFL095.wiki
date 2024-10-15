1. What other ways (at least one) can we use to achieve less than asymptotically quadratic time complexity (o(n^2)) as a function of context window size?
Some have been shown before but if you have no other ideas or want to see a new one: https://aclanthology.org/2022.findings-naacl.55/

2. Estimate which sentence sets could be chosen by the GSG as the pseudo summary for k = 1 from the document sentence set:

{"cats playing", "dogs sleeping", "cats dogs in house"}

Check by calculating the explicit average ROUGE-1F1 scores with the rest of the document for each sentence.
ROUGE-1recall​ is the percentage of unigrams from reference contained in candidate.
ROUGE-1precision is the percentage of unigrams from reference contained in candidate.
ROUGE-1F1 = 2⋅recall⋅precision / (recall+precision).
F1 score is 0 if both precision and recall are 0.

calculate the explicit ROUGE-1 scores with the rest of the document for each sentence

3. let us have 

```
A = 
1.0 0.0
0.0 0.5

d = (2, 1)^T
c = (1, 2)^T
u = (1, 2)^T
```
calculate the vector y as in eq. 2 using the definition of "causal" convolution in eq. 5


4. only if you have nothing better to do, hand calculate the convolution using the discrete Fourier transform or the fast Fourier transform
hint: to get the vector y containing the Fourier transform of x we use:
```
y0 = x0 + x1
y1 = x0 − x1
x0 = 1/y0 + 1/y1
x1 = 1/y0 - 1/y1
```


