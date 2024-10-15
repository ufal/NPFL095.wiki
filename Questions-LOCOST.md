
1. What other ways (at least one) can we use to achieve less than asymptotically quadratic time complexity (o(n^2)) as a function of context window size?
Some have been shown before but if you have no other ideas or want to see a new one: https://aclanthology.org/2022.findings-naacl.55/

2. Estimate which sentence sets could be chosen by the GSG as the pseudo summary for k = 1 from the document sentence set:

{"cats playing", "dogs sleeping", "cats dogs in house"}

Check by calculating the explicit average ROUGE-1F1 scores with the rest of the document for each sentence.
ROUGE-1recall​= percentage of unigrams from reference contained in candidate
ROUGE-1precision= percentage of unigrams from reference contained in candidate
ROUGE-1F1= 2⋅recall⋅precision / (recall+precision)
F1 score is 0 if both precision and recall are 0.

3. let us have 

```
A = 
1.0 0.0
0.0 2.0

b = (2, 1)^T
c = (1, 3)^T
u = (1, 2)^T
```
calculate the vector y as in eq. 2 using the definition of "causal" convolution in eq. 5


4. Calculate the discrete Fourier transform of u and k and their point-wise product. 
bonus: Show that for two sets of two samples (a0, a1), (b0, b1) multiplying the DFTs and then applying the inverse Fourier transform we get the same expression as for convolution.
hint: to get the vector z containing the discrete Fourier transform of y we use:
```
z0 = y0 + y1
z1 = y0 − y1
y0 = (z0 + z1) / 2
y1 = (z0 - z1) / 2
```

Answers:
6. Recurrent neural networks. Sliding window attention transformers. Convolutional neural networks. Potentially others.
7. There are four possible ways to choose. We first convert them to word sets.
{cats, playing} {dogs, sleeping} {cats dogs in house}
{cats, playing} {dogs, sleeping}
0p 0r f1 = 0
{cats, playing} {cats dogs in house}
.50p .25r f1 = (2*.50*.25)/(.50+.25) = (.25/.75) = 1/3
average f1 is 1/6

{dogs, sleeping} {cats, playing}
.00p .00r f1 = 0
{dogs, sleeping} {cats dogs in house}
.50p .25r f1 = (2*.50*.25)/(.50+.25) = (.25/.75) = 1/3
average f1 is 1/6

{cats dogs in house} {cats, playing}
.25r .50p f1 = (2*.50*.25)/(.50+.25) = (.25/.75) = 1/3
{cats dogs in house} {dogs, sleeping}
.25r .50p f1 = (2*.50*.25)/(.50+.25) = (.25/.75) = 1/3
average f1 is 1/3

the sentence "cats dogs in house" is the only possible choice

3. We just do the convolution of the vector k and vector u.
k =  (c_1b_1 + c_2b_2, A_{11}c_1b_1 + A_{22}c_2b_2)
y_1 =  (A_{11}c_1b_1 + A_{22}c_2b_2)u_1 = (2 + 2*3)*1 = 8
y_2 = (c_1b_1 + c_2b_2)u_2 = (2 + 3)*2 = 10

4. We use the given equations.

K_1 = c_1b_1 + c_2b_2 + A_{11}c_1b_1 + A_{22}c_2b_2
K_2 = c_1b_1 + c_2b_2 - A_{11}c_1b_1 - A_{22}c_2b_2
U_1 = u_1 + u_2
U_2 = u_1 - u_2
Z_1 = K_1XU_1 = (c_1b_1 + c_2b_2 + A_{11}c_1b_1 + A_{22}c_2b_2)X(u_1 + u_2)
Z_2 = K_2XU_2 = (c_1b_1 + c_2b_2 - A_{11}c_1b_1 - A_{22}c_2b_2)X(u_1 - u_2)
