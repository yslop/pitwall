# Use Pitwall with a local model

[Deutsch](lokale-modelle.md)

Go to **AI connection** on first launch. To reopen setup later, run
`python3 setup/xlrte_setup.py` from the project folder.

Choose **one** option below. The screenshots show the actual dialogue with simulated model lists.
Replace the fictional model names with the identifier on your computer.

## Ollama

1. Start Ollama with a local chat model you have already downloaded.
2. Select **Ollama** and keep **Address** set to `http://127.0.0.1:11434`.
3. Click **Test connection**. Copy the name including its tag into **Model**.
   If the preview omits your model, open `http://127.0.0.1:11434/api/tags` in your browser
   and look for the `name` field in the full [model list](https://docs.ollama.com/api/tags).

![Ollama address, model and connection test result in the German dialogue](media/ollama-de.png)

## Local OpenAI-compatible server

1. Load a chat model and start your local server, for example in [LM Studio](https://lmstudio.ai/docs/developer/openai-compat).
2. Select **Local server, OpenAI-compatible**. Enter a base URL such as
   `http://127.0.0.1:1234/v1` under **Address**. Adjust the port to match your server and keep `/v1`.
3. Click **Test connection**. Enter the exact model ID under **Model**.
   In this example you can find it at `http://127.0.0.1:1234/v1/models` under `data[].id`.

![Local server with an address ending in /v1 and a model ID](media/local-en.png)

## Review and save

The test retrieves the model list and previews up to eight names. It can pass even with a typo in
**Model**. If chat fails, check the ID and address. Pitwall appends `/api/chat` for Ollama
or `/chat/completions` for the compatible server.

Click **Next** and enable **Work locally only** under **Privacy**. This blocks remote providers
but leaves the address up to you. Use a server on `127.0.0.1` that runs the model itself without
forwarding requests. Check the model and privacy setting under **Review**, then click **Save**.
