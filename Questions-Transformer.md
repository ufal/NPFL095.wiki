# Questions Transformer

1. Is Transformer faster than RNN-based sequence-to-sequence models?<br>
When and why yes (or not)?<br>
**Hint**: RNN-based models are the recurrent models (such as LSTM or GRU) mentioned in the Introduction.

2. What does "auto-regressive" mean? Is Transformer auto-regressive?

3. Section 3.2.3 states that
"_In a self-attention layer all of the keys, values and queries come from the same place, in this case, the output of the previous layer in the encoder._"<br>
So can we in this case simplify Equation (1) from Section 3.2.1 into
`Attention(L) = softmax(LL^T/sqrt(d_k))*L`,
where L is the output of the previous layer? Why?

4. BONUS: Why is the positional encoding added to word embeddings instead of concatenation?
