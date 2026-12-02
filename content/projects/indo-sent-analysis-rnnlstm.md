+++
title = "IndoSent"
repo = "https://github.com/Reydeuss/IndoSentAnalysisRnnLstm"
stack = "Python, TensorFlow, Keras"
weight = 3
+++
A controlled comparison of a vanilla RNN and an LSTM for three-class Indonesian sentiment classification on the SmSA dataset from IndoNLU. Both models share the same architecture, splits, and early-stopping rules, so the recurrent layer is the only difference.

The LSTM reached ~0.82 accuracy against ~0.76 for the RNN, mostly because the RNN was unstable: across three seeds its results swung by several points while the LSTM barely moved. Taught me not to trust only a single training run.
