# Model access and provenance

Obtain model weights from the official providers under their respective licenses. The release includes model identifiers and experiment metadata; weights are acquired separately. Record the resolved revision in the run manifest. For gated or rate-limited artifacts, store any required Hugging Face access token in the local environment and keep it out of the repository.

The model families used in the manuscript can be obtained from these official
model-card locations:

- Qwen3-14B: [`Qwen/Qwen3-14B`](https://huggingface.co/Qwen/Qwen3-14B)
- Phi-4: [`microsoft/phi-4`](https://huggingface.co/microsoft/phi-4)
- OLMo 2 13B: [`allenai/OLMo-2-1124-13B-Instruct`](https://huggingface.co/allenai/OLMo-2-1124-13B-Instruct)

For each new run, record the model identifier, revision, tokenizer revision, decoding parameters, device type, software versions, and random seed. Treat changes in revision, tokenizer, quantization, or provider endpoint as new experimental conditions.
