FastAI MiniE 250K LM

A small language model built around a compact LLaMA-style architecture and packaged in GGUF format

FastAI MiniE 250K LM is an experimental project focused on building and running a very small language model without needing a powerful machine

The goal is simple — make a compact model that can be experimented with locally and explore what is possible with a smaller transformer architecture

About

FastAI MiniE 250K LM is part of the FastAI MiniE project

It uses a small transformer architecture with only two layers and a compact embedding size

The model is packaged as a GGUF file so it can be used with compatible local inference software

This project is mainly about experimenting with small models and understanding how they work in practice

Model Specifications

Specification	Value
Model name	FastAI MiniE 250K LM
Architecture	LLaMA
Model format	GGUF
GGUF version	3
Transformer layers	2
Embedding dimensions	96
Attention heads	4
Feed-forward size	256
Vocabulary size	334
Context length	1,028 tokens
Quantization	Q8_0
Tensor count	20

Features

* Small model file
* Compact transformer architecture
* GGUF format support
* Designed for local inference
* Custom tokenizer vocabulary
* Chat template support
* Suitable for experimentation and testing

Installation

Download the model file from the repository

You will need software that supports GGUF models and the model’s architecture

One option is llama.cpp

Repository: https://github.com/ggml-org/llama.cpp

Running the Model

After installing a compatible version of llama.cpp you can try loading the model with:

llama-cli -m FastAI-MiniE-250K-LM.gguf -p "Hello"

The exact command and compatibility may depend on your llama.cpp build and model configuration

Model Files

File	Description
FastAI-MiniE-250K-LM.gguf	Main language model

Why Make Such a Small Model?

Most popular language models require a lot of memory and computing power

I wanted to experiment with something much smaller

FastAI MiniE is an attempt to explore compact transformer architectures and see how they behave when the model size and vocabulary are heavily reduced

It is also a learning project where I can experiment with model structures and local AI inference

Development

This project is still experimental

Future work may include:

* Improving model quality
* Expanding the tokenizer vocabulary
* Testing different training configurations
* Improving inference compatibility
* Experimenting with different model architectures
* Adding more documentation and examples

Verification

The model has been verified by its developer

Its GGUF structure and metadata have been inspected

License

See the LICENSE file for the licensing terms

Credits

Created as part of the FastAI MiniE project

Thanks to the developers of GGUF and llama.cpp for their work on local model formats and inference tools

⸻

FastAI MiniE 250K LM

Small model
Small footprint
