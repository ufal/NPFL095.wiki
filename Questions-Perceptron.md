Michael Collins: [Discriminative Training Methods for Hidden Markov Models: Theory and Experiments with Perceptron Algorithms](http://ucrel.lancs.ac.uk/acl/W/W02/W02-1001.pdf), EMNLP 2002. 

1. Suppose you have a tagset consisting of two tags: N(noun) and X(not noun) and a training sentence:<br>
`Luke/N I/X am/X your/X father/N`<br>
During the training, this best tag sequence for this sentence is found:<br>
`N N X N X`<br>
How would this result alter values of _α<sub>X,X,X</sub>_ and _α<sub>N,father</sub>_?<br>
Supposing that the best tag sequence won't change, what would be your answer if "father/N" is replaced by "Luke/X"?

2. Suppose this tagged sentence as the only entry in your training data:<br>
`a/DT boy/NN saw/VBD a/DT girl/NN with/IN a/DT nice/JJ hat/NN`<br>
How many features will a tagger from section 2.4 have, when its training is identical to the one from section 2.1?<br>
(For some reasons, you want to use all 36 tags from Penn Treebank tagset.)<br>
Which tag sequence (z<sub>[1:n_1]</sub>) will be selected for this sentence in the first iteration of the algorithm?

3. What is the difference between Maximum-Entropy and the Perceptron model training in the experiments?

4. Do you think that this task can be parallelized?
How do you think the performance of tagger presented in the paper will change when you introduce parallelism?

5. Given a linearly separable data set, is there only one solution (hyperplane) that a perceptron model can find?

6. Given the sentence from question 2, let's expect a tag sequence `NN NN NN NN NN NN NN NN NN` was selected in the first iteration of the algorithm.<br>
How will the algorithm proceed in the following iterations? How many iterations it will need to obtain the correct tags? How many feature weights with non-zero value it will need?