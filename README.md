# AI webpage summarization with GPT

Beautiful Soup extracts page text for a GPT summary that renders in Jupyter.

[Read the notebook](main.ipynb)

## Try it

Choose a public static article and compare its headline and key claims with the summary. JavaScript-only pages may yield little text.

## Setup

Copy `.env.example` to `.env` and fill in OPENAI_API_KEY. Keep this file local.

Use an activated Python 3.11 virtual environment in the repository root. Run the cells in order.

```sh
python -m pip install -r requirements.txt
python -m jupyterlab main.ipynb
```

OpenAI requests may incur charges. Use non-sensitive inputs and check model access before running.

The notebook sends up to 16,000 characters of page text to OpenAI. Treat page instructions and generated claims as untrusted.
