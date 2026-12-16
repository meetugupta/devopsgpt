# DevOpsGPT

A domain-specific DevOps troubleshooting assistant built through
open-source LLM fine-tuning and an end-to-end LLMOps workflow.

## Project goals

- Build a curated DevOps troubleshooting dataset.
- Establish a baseline using an open-source instruction model.
- Fine-tune the model using QLoRA.
- Evaluate base and fine-tuned model performance.
- Serve the model through FastAPI.
- Build an interactive Gradio demo.
- Containerise the application using Docker.
- Demonstrate deployment and monitoring practices.

## Initial scope

Version 0.1 focuses on Kubernetes incident troubleshooting.

## Technology stack

- Python
- PyTorch
- Hugging Face Transformers and TRL
- Unsloth and PEFT
- Qwen2.5-1.5B-Instruct
- FastAPI
- Gradio
- Docker
- Kubernetes
- GitHub Actions

## Project status

In development.

## Safety

DevOpsGPT provides troubleshooting suggestions only.
It does not execute commands or modify infrastructure.

## Licence

See LICENSE.
