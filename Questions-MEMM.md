## Maximum Entropy Markov Models - Questions
Andrew McCallum, Dayne Freitag, Fernando Pereira: [Maximum Entropy Markov Models for Information Extraction and Segmentation](http://www.ai.mit.edu/courses/6.891-nlp/READINGS/maxent.pdf)

1. Explain (roughly) how the new formula for α<sub>t+1</sub>(s) is derived (i.e. Formula 1 in the paper).

2. Section 2.1 states “we will split P(s|s',o) into |S| separately trained transition functions”. What are the advantages and disadvantages of this approach?

3. Let S= {V,N} (verb and non-verb)<br>
Training data = `he/N can/V can/V a/N can/N`<br>
_Observation features_ are:<br>
b1 = current word is “he”<br>
b2 = current word is “can”<br>
b3 = current word is “a” and next word is “can”<br>
When implementing MEMM you need to define s<sub>0</sub>, i.e. the previous state before the first token. It may be a special NULL, but for simplicity let’s define it as N.

 * 3a) What are the states (s) and observations (o) for this training data?

 * 3b) Equation (2) defines features f<sub>a</sub> based on _observation features_ b. How many such f<sub>a</sub> features do we have?

 * 3c) Equation (3) defines constraints. How many such constraints do we have?

 * 3d) List all the constraints involving feature b2, i.e. substitute (whenever possible) concrete numbers into Equation (3).

 * 3e) In step 3 of the GIS algorithm you need to compute P<sub>s’</sub><sup>(j)</sup>(s|o).
       Compute P<sub>N</sub><sup>(0)</sup>(N|can) and P<sub>N</sub><sup>(0)</sup>(V|can).

**Hint** : You might be confused by the m<sub>s'</sub> variable (and t<sub>1</sub>, …, t<sub>m<sub>s'</sub></sub>) in Equation (3).
For a given s', t<sub>1</sub>, …, t<sub>m<sub>s'</sub></sub> are the time stamps where the previous state (with time stamp t<sub>i</sub> - 1) is s'. For example, in our training data:<br>
for s'=N, t<sub>1</sub>=1 (because s<sub>0</sub>=N), t<sub>2</sub>=2 (because s<sub>1</sub>=N) and t<sub>3</sub>=5 (because s<sub>4</sub>=N), i.e. m<sub>s'</sub>=3;<br>
for s'=V, t<sub>1</sub>=3 (because s<sub>2</sub>=V), t<sub>2</sub>=4 (because s<sub>3</sub>=V), i.e. m<sub>s'</sub>=2.

OPTIONAL (These papers may or may not help you with the questions and to learn more about Maximum Entropy Markov Models):<br>
http://www.cs.cmu.edu/afs/cs/user/aberger/www/html/tutorial/tutorial.html<br>
http://www.mit.edu/~6.863/spring2011/jmnew/6.pdf<br>
http://www.cs.cornell.edu/courses/cs6784/2010sp/lecture/09-McCallumEtAl00.pdf<br>
http://see.stanford.edu/materials/aimlcs229/cs229-hmm.pdf<br>