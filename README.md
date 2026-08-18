# English–Tamil Neural Machine Translation

An experimental study of neural machine translation from English to Tamil using
Seq2Seq LSTM and Transformer architectures. The project focuses on comparing
sequence-to-sequence modeling approaches and evaluating the impact of
subword tokenization for Tamil.

## Models

### 1. Seq2Seq LSTM

A sequence-to-sequence encoder-decoder model was implemented using LSTM networks.

- English: GloVe 100D embeddings
- Tamil: FastText embeddings
- Word-level tokenization
- Teacher forcing during training
- Adam optimizer with learning-rate scheduling
- BLEU@1–4 evaluation

The model was trained on 59,373 sentence pairs with 16,925 validation
samples and 8,471 test samples. :contentReference[oaicite:0]{index=0}

### 2. Transformer

A Transformer encoder-decoder architecture was implemented with:

- 3 encoder layers
- 3 decoder layers
- 8 attention heads
- 256-dimensional model representation
- 512-dimensional feed-forward layer
- SentencePiece BPE tokenization
- 8,000 BPE tokens per language
- GloVe embeddings for English
- FastText embeddings for Tamil
- Label smoothing and Noam learning-rate warmup
- Mixed-precision training

The model contains approximately 9.3M trainable parameters. :contentReference[oaicite:1]{index=1}

## Key Experiment: Subword Tokenization

Word-level tokenization resulted in approximately 60–80% `<unk>` tokens
in Tamil outputs, with BLEU@1 around 2–3.

Replacing word-level tokenization with SentencePiece BPE eliminated
out-of-vocabulary tokens and increased BLEU@1 to approximately 23 without
changing the model architecture. :contentReference[oaicite:2]{index=2}

## Results

### Seq2Seq LSTM

| Metric | Test |
|---|---:|
| BLEU@1 | 0.0791 |
| BLEU@2 | — |
| BLEU@3 | — |
| BLEU@4 | 0.0208 |

The LSTM demonstrated basic translation capability but struggled with longer
sentences due to the fixed-size context representation and absence of an
attention mechanism. :contentReference[oaicite:3]{index=3}

### Transformer

| Metric | Test |
|---|---:|
| BLEU@1 | 23.46 |
| BLEU@2 | 10.35 |
| BLEU@3 | 5.26 |
| BLEU@4 | 2.91 |

The best Transformer checkpoint was restored from epoch 13, with validation
loss of 5.0124. Training loss decreased from 8.08 to 3.94. :contentReference[oaicite:4]{index=4} :contentReference[oaicite:5]{index=5}

## Key Findings

- SentencePiece BPE was critical for handling Tamil's rich morphology and
  eliminating OOV tokens.
- Pretrained GloVe and FastText embeddings provided the initial word
  representations for the two languages.
- The Transformer produced substantially more fluent translations than the
  Seq2Seq LSTM baseline.
- Longer and complex sentences remained challenging, with some repetitive
  generations. :contentReference[oaicite:6]{index=6}

## Repository Structure

```text
english-tamil-neural-machine-translation/
├── machine-translation-lstm.ipynb
├── machine-translation-transformer.ipynb
└── README.md
