# Long Short-Term Memory in NLP

**Academic assignment · Computational linguistics · Sequence modeling**

This coursework explores how long short-term memory (LSTM) networks process sequences and preserve relevant context for natural language processing tasks.

## Assignment

[Read the Computational Linguistics and NLP assignment (PDF)](cl-nlp%20assignment.pdf)

This repository contains the assignment document and a conceptual study summary. It does not currently include a runnable notebook, dataset, trained model or benchmark results.

## Key concepts

| Concept | Role |
| --- | --- |
| Tokenization and encoding | Converts text into a numerical representation. |
| Recurrent neural networks | Process sequence elements while maintaining a hidden state. |
| Forget gate | Modulates which information from the previous cell state is retained. |
| Input gate | Modulates new information added to the cell state. |
| Output gate | Controls the hidden-state output using the updated cell state. |
| LSTM cell state | Provides a path for retaining relevant information across time steps. |

## Conceptual NLP pipeline

```mermaid
flowchart LR
    A[Raw text] --> B[Preprocessing and tokenization]
    B --> C[Numerical sequences]
    C --> D[Embedding]
    D --> E[LSTM sequence model]
    E --> F[Task-specific output]
```

Examples of applications include sentiment classification, sequence labeling and language modeling. A future implementation could use Python, TensorFlow/Keras and a suitable evaluation dataset; metrics would depend on the selected task.

---

[Developer portfolio](https://github.com/Vaishnavi-Yadav07) · [LinkedIn](https://www.linkedin.com/in/vaishnaviyadav07/)
