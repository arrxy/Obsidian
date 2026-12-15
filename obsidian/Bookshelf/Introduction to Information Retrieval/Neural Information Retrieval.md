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
