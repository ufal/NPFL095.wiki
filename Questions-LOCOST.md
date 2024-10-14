1. What other ways (at least one) can we use to achieve less than asymptotically quadratic computational complexity (o(n^2)) as a function of context window size?
Hint if you have no other ideas: https://aclanthology.org/2022.findings-naacl.55/

2. Which sentence sets could be chosen by the GSG as the pseudo summary for k = 1 from the document sentence set:
{"My cat is playing.", "My dog is sleeping", "My cat and my dog are in the house."}
calculate the explicit ROUGE-1 scores with the rest of the document for each sentence

3. let us have 

A = ```
1.0 0.0
0.0 0.5
```
d = ```(2, 1)^T```
c = ```((1, 2)^T```(
u = ```((1, 2)^T```(
calculate the vector y as in eq. 2 using the definition of "causal" convolution in eq. 5


4. only if you have nothing better to do, hand calculate the convolution using the discrete Fourier transform or the fast Fourier transform
hint: to get the vector y containing the Fourier transform of x we use:
y~0~ = x~0~ + x~1~
y~1~ = x~0~ − x~1~
and to get back we use
x~0~ = y~0~^{-1}^ + y~1~^{-1}^
x~1~ = y~0~^{-1}^ - y~1~^{-1}^


