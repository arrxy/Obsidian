# Bidirectional Encoder Representation Transformer BERT

### Encoder refresher:
![[encoder.png|307]]

The word embeddings for each word are passed as input to the encoder block and they are added with the positional encodings. This input is then fed to the multi-head self attention block. This block is responsible for generating the contextualized vector. The input word embeddings are static, i.e., they are made for general understanding of the language. Like bank can mean river bank or money bank. Suppose initially it is at 50% river and 50% money. After passing to the multi-head attention block it will lean more towards any one side based on the context of the sentence. 
The contextualized vector is then passed to Add & LayerNorm for the stability of the training of the model and then to feed forward network. The feed forward network adds some non-linearity to the model. 
Finally the encoder's output is a contextualized representation of every input word. 

some additional details
**Input embeddings.** BERT looks up a learned embedding for each **token** and adds a position embedding. In the original BERT, it also adds a segment embedding to indicate which part of a text pair the token belongs to. This happens once, before the first encoder block. The starting token embedding for `bank` is shared across contexts, although its values can change during training.
**Add & LayerNorm, then feed-forward.** BERT adds the attention output to the input that bypassed attention, then normalizes the sum. The feed-forward network then transforms each token’s vector independently and adds nonlinearity. **A second Add & LayerNorm follows the feed-forward network**, as shown in the diagram.
##### How to convert the output as a Classification ?
The **`[CLS]` vector** is the list of numbers BERT produces for the special first token, `[CLS]`, after the final encoder block. 
```text
Input tokens:   [CLS]   the   pizza   was   great   [SEP]
Output vectors:   ↑      ↑      ↑      ↑      ↑       ↑
                  │
             [CLS] vector
```
Every token gets an output vector. The `[CLS]` position is useful for **making a decision about the whole input** because self-attention lets it gather information from the other tokens. For example, `[CLS]` starts with the same embedding in “the pizza was great” and “the pizza was cold,” but its **final vector can differ** because it has taken in different context.
A classification head reads that final vector and predicts a label like `positive` or `negative`

### Two main reasons for creating BERT model: 
1. **Classification task**: We wanted to use transformers for classification tasks
2. **Transfer learning**: Make a general purpose pre-trained model available so that anyone can later fine tune it for their specific task. 
### Pre-training the BERT
We need to train BERT in such a way that we can use this CLS output for classification task (sentence level) and secondly we want to use individual word output for token level classification.
Pre-training in BERT happens in two phases. One of the phase is masked language modeling and another is next sentence prediction.

***Masked language modeling (MLM).*** BERT learns to predict selected tokens using the surrounding context. For example, given “The [MASK] is blue today, with no clouds in sight,” BERT uses words on either side to predict the original token, sky. The prediction head reads the output vector at the masked position. This objective helps BERT learn contextualized token representations that can later be fine-tuned for tasks like named entity recognition.

***Next sentence prediction (NSP).*** BERT receives two text segments. In half the training examples, the second segment actually follows the first in the source text. In the other half, the second segment is sampled randomly from the corpus. The prediction head uses the final [CLS] representation to classify the pair as IsNext or NotNext. The label is determined by how the pair was constructed, so a randomly sampled segment can still sound like a plausible continuation.

We need to provide some input to the model that acts as a differentiator of segments. We add two more things in the input. 
1. Segment encoding
2. [SEP] token

In BERT, the [SEP] token marks where a segment ends. Segment encoding tells BERT which segment each token belongs to.
```text
Tokens       [CLS]  train  tickets  [SEP]  book  Amtrak  tickets  [SEP]
Segment ID    0      0      0        0      1     1       1        1
Position      0      1      2        3      4     5       6        7
```
**`[SEP]`** marks the end of the query and the end of the document.
 **Segment IDs** select one of two learned embeddings. BERT adds the segment 0 embedding to each token in the query segment and the segment 1 embedding to each token in the document segment.
 **Position IDs** track the order across the full input. They keep counting after the first `[SEP]`.
 For each token, BERT adds three vectors before the first encoder block:
 
$\text{Input vector} = \text{token embedding} + \text{position embedding} + \text{segment embedding}$

# Cross Encoder
A cross encoder used `BERT` to read a query and a candidate passage together and give that pair a relevance score. `BERT` uses `[CLS]` for sentiment classification. Here the `[CLS]` vector represents the whole query-passage pair and the head uses it to score how well the passage answers the query.   
### 1. Read the query and passage together
Suppose the query is **“train from Boston to New York”**. BERT receives this sequence for one candidate:
```text
[CLS] train from Boston to New York [SEP] Amtrak trains leave Boston for New York. [SEP]
```

The query is segment 0, and the passage is segment 1. They go through the **same stack of encoder blocks in one run**, so self-attention lets query tokens use information from passage tokens and vice versa.
### 2. Turn `[CLS]` into a relevance score
BERT still outputs one contextualized vector per token. The vector at layer **N**, position 0, is the final `[CLS]` vector. 
### 3. Train it to rank the relevant passage higher
For each training query, the slide gives the model one relevant passage and several negative passages. **BERT scores each pair in a separate run.** The training loss then compares the scores for that query.

![[cross-encoder.png|636]]

1. Training example document: 
$$
\langle q_i,\ \mathrm{doc}_i^+,\ \{\mathrm{doc}_{i,k}^-\}\rangle
$$
- $q_i$ is the query in training example \(i\), such as “train from Boston to New York.”
- $(\mathrm{doc}_i^+)$ is one passage labeled relevant, such as “Amtrak trains leave Boston for New York.”
- $({\mathrm{doc}_{i,k}^-})$ is a collection of negative passages for that same query. The index $k$ counts them. One might describe trains from New York to Boston, and another might describe buses.

2. For a BERT style encoder with N layers:
$$
\operatorname{Rep}(q,\mathrm{doc})
= \operatorname{Dense}\!\left(\operatorname{Enc}([q;\mathrm{doc}])_{N,0}\right)
$$
	Read it from the inside out:
	 $[q;\mathrm{doc}]$ joins the query and document into one input, typically `[CLS] query [SEP] document [SEP]`.
	 $\operatorname{Enc}$ runs that input through BERT. The query and document tokens can attend to each other along the way. $(N,0)$
	 $(N,0)$ selects the final layer $(N)$ and the first token position $(0)$. That gives you the final `[CLS]` vector.
	$(\operatorname{Dense})$ takes that vector and outputs one number, the relevance score $(\operatorname{Rep}(q,\mathrm{doc}))$.

3. Training loss function, negative log likelihood of the positive passage
$$
-\log\left(
\frac{
  \exp\!\left(\operatorname{Rep}(q_i,\mathrm{doc}_i^+)\right)
}{
  \exp\!\left(\operatorname{Rep}(q_i,\mathrm{doc}_i^+)\right)
  + \sum_{j=1}^{n}
    \exp\!\left(\operatorname{Rep}(q_i,\mathrm{doc}_{i,j}^-)\right)
}
\right)
$$
This is not scalable. 

# Dense Passage Retriever (DPR)

![[dpr.png]]

The Green Query encoder and the blue passage encoder each produce a final `[CLS]` vector. The gray attention lines stay within each tower. The two vectors meet at dot product which produces the final similarity score
#### Score one query–passage pair
DPR uses two BERT-style encoders. $\operatorname{EncQ}$ encodes the query, and $\operatorname{EncD}$ encodes the passage. Each encoder produces its own final `[CLS]` vector.
$$
\operatorname{Sim}(q,\mathrm{doc})
=
\operatorname{EncQ}(q)_{N,0}^{\top}
\operatorname{EncD}(\mathrm{doc})_{N,0}
$$
- $N$ is the final encoder layer.
- $0$ is the first token position, where `[CLS]` sits.
- The transpose $\top$ lets us write the **dot product** as a multiplication. Multiply matching entries in the two vectors, then add the products.
The vectors are computed separately. The dot product is where they meet. That lets DPR compute and store passage vectors ahead of time.
#### Compute the training loss for one query
For query $q_i$, line 2 gives a score for the positive passage $\mathrm{doc}_i^+$ and a score for each of the $n$ negative passages $\mathrm{doc}_{i,j}^-$. Line 3 applies **softmax** to those scores and takes the **negative log of the positive passage’s probability**.

$$
\mathcal{L}_i =
-\log\left(
\frac{
\exp\!\left(\operatorname{Sim}(q_i,\mathrm{doc}_i^+)\right)
}{
\exp\!\left(\operatorname{Sim}(q_i,\mathrm{doc}_i^+)\right)
+
\sum_{j=1}^{n}
\exp\!\left(\operatorname{Sim}(q_i,\mathrm{doc}_{i,j}^-)\right)
}
\right)
$$

- The **numerator** is the exponentiated score for the positive passage.
- The **denominator** adds the exponentiated scores for the positive passage and all the negatives for that query.
- The **fraction** is the positive passage’s softmax probability among those candidates. The closer it is to $1$, the closer the loss is to $0$.
Highly scalable, but very limited query/doc interactions. 

# ColBERT

![[colBERT.png|574]]


The picture shows how ColBERT scores one <query, passage> pair. 
The green encoder produces 3 query token vectors. and the blue encoder produces 5 passage token vectors. They’re encoded separately and meet in the grid.
### 1. Each cell compares two token vectors
A **row** represents a query token. A **column** represents a passage token. For example, `0.55` in the top-left cell is the **dot product** between the first query token’s vector and the first passage token’s vector. 
### 2. Each Query token picks its best match
### 3. Add those best tokens
$\operatorname{MaxSim} = 0.85 + 0.84 + 0.97 = 2.66$

That’s one score for the entire passage. The max step asks where does each query token find its strongest match? The sum combines those matches into a score for ranking.
This is called late interaction because the two texts first interact after BERT has produced their token vectors. DPR does one comparison between two [CLS] vectors. ColBERT does many token-level comparisons while still letting the search engine precompute the passage vectors.

# SPLADE

![[splade.png|454]]
#### BERT encodes each input token
The top purple boxes $t_1, t_2, t_3$ represent the three contextualized token vectors. Each vector already carries information from the surrounding text. 
The gray boxes on the left are labels for terms in BERT’s vocabulary. Each $(w_j)$ stands for one possible token, such as car, rental, or a piece of a word. The diagram shows five rows as a sample of the full vocabulary.

Each **column** comes from one input token position. Each **row** represents one possible vocabulary term. The cells all say $(s)$ in the diagram, but each holds its own score. For example, the cell at row $(w_2)$, column $(t_3)$shows how strongly the third token’s vector activates vocabulary term $(w_2)$.

Combine each row into one term weight
If every score in a row is zero or negative, the final weight is **zero**. Most vocabulary terms end up with zero weight, which is what makes the representation **sparse**.

The diagram stops at the orange column. **At search time, SPLADE builds that column separately for the query and the passage.** Then it takes a dot product, so a term contributes to the relevance score when it has a positive weight on both sides.