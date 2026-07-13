# Bedrock API Requests

A small Jupyter notebook demonstrating how to have a multi-turn chat with Anthropic's Claude model through the **Amazon Bedrock** runtime API (`boto3`).

## What it does

[`001_Api_Requests.ipynb`](001_Api_Requests.ipynb) walks through:

1. Creating a Bedrock runtime client with `boto3` (region `us-west-2`, model `global.anthropic.claude-sonnet-5`).
2. Helper functions to build a conversation:
   - `add_user_message(messages, text)` — append a user turn
   - `add_assistant_message(messages, text)` — append an assistant turn
   - `chat(messages, system_prompt)` — call `client.converse(...)` and return the model's reply
3. An interactive loop that reads input from the terminal and keeps the running conversation history, so the assistant remembers earlier turns. The example uses a system prompt scoping the assistant to AWS-only questions.

## Prerequisites

- Python 3.10+
- `boto3` installed: `pip install boto3`
- AWS credentials configured (e.g. `aws configure` or environment variables) with access to Amazon Bedrock
- Bedrock model access enabled for the Claude model in your AWS account/region

## Usage

Open the notebook in Jupyter and run the cells top to bottom:

```bash
jupyter notebook 001_Api_Requests.ipynb
```

The final cell starts an interactive prompt (`>`). Type a question and press Enter; the assistant responds and the conversation continues. Interrupt the kernel to stop.

## Notes

- The model id and region are hard-coded in the first cell — change them to match your Bedrock setup.
- This is a learning/demo project; there is no error handling or rate-limit backoff.
