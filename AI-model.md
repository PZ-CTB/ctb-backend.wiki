The AI model used for stock predictions was created with two layers:
* GRU layer (with two sublayers)
* Linear (dense) layer.

The GRU is like a long short-term memory (LSTM) with a forget gate, but has fewer parameters than LSTM, as it lacks an output gate.
After the linear layer, there is no activation function so that the output can be any real value.

The model parametrized with a configuration file.