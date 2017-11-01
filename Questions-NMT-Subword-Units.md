1. Why do we need subword units in NMT?

2. If you have the following vocabulary

   { 'w i n </w>' : 3, 'w i n n e r </w>' : 2, 'o l d e s t </w>': 6, 'w i d e s t </w>': 1 }

   What will be the first two BPE merge operations?

3. What are the advantages and disadvantages of *BPE* (independently applied on source and target language) versus 
   *joint BPE*.

   Bonus: Can you come up with some arguments not mentioned in the paper?

4. Section 5.1 says
   "For the 50 000 most frequent words, the representation is the same for all neural networks, and all neural 
    networks achieve comparable unigram F1 for this category"


    Do really all 50k most frequent German words (according to the training set frequency) have the same 
    representation in BPE-Joint90k and WDict.


    Why? Can you prove it?

5. Bonus: In Figure 2, can you explain the drop in unigram F1 of BPE-J90k, C2-50k and C2-200/500k around rank 
   400k?

   What are your answers? (You can answer "I don't know")


   Do you think we should add these two questions or just one of them?
   (I.e. do you think they push us to better understand the issue and/or initiate a discussion,
   without requiring us to spend too much time with answering?)