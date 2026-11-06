# Ollama

## 1. Conclusion

Ollama is a program that runs a language model on your own computer. It is not the model. Download a model separately with `ollama pull`. On 6 November 2026 the official quickstart used `gemma4:e2b`: about 7.2 GB, with 8 GB of VRAM recommended, or 8 GB of unified memory on a Mac. After the download you can chat in the terminal, or let another program call `http://localhost:11434`. A local model keeps the prompt on the machine. A cloud model needs a key, and the prompt leaves the machine. The Ollama program and each model have separate licenses. A finished download is not permission to sell the output.

## 2. Claims

1. Ollama is the player. The model is something else, and you download it by name.
2. `pull` downloads, `run` chats, `ls` lists, and `rm` deletes. The first `run` downloads the model when it is not already local.
3. The local HTTP server lets other programs call the model without sending the prompt to someone else's server.
4. Whether it runs depends on memory, not on the slogan. The model can be wrong. A fluent answer is not evidence.
5. The program license and each model's weight license are separate. A file on disk is not a commercial license for the output.

## 3. Body

Think of a player at home. The disc is the model. Ollama puts the disc in and plays it. With no disc, the player has nothing to say.

Checked on 6 November 2026. Commands and the size come from that day's official docs: [Quickstart](https://docs.ollama.com/quickstart), [CLI Reference](https://docs.ollama.com/cli), and [Linux install](https://docs.ollama.com/linux). Names change. Use the [model library](https://ollama.com/library).

### Install

On macOS and Windows, install from [ollama.com/download](https://ollama.com/download) and open the app.

The Linux docs give this line:

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

It downloads a remote script and runs it. Open `https://ollama.com/install.sh` in a browser before you do. If the command cannot find a server afterward, run `ollama serve` in one terminal and `ollama -v` in another.

### Download and talk

The official quickstart uses `gemma4:e2b` as the local starter. The tag after the colon picks a size inside one family.

```bash
ollama pull gemma4:e2b
ollama run gemma4:e2b
```

`run` opens a chat. Leave it with `/bye`. If you skip `pull` and the tag is not local, `run` downloads it first.

Ask something you already know, such as how many hours are in a day. A correct answer only shows that the path works. Ask something you are unsure about and it can still be fluent and wrong. Fluency is the default behavior, not proof.

List, stop, and delete with the same CLI reference:

```bash
ollama ls
ollama ps
ollama stop gemma4:e2b
ollama rm gemma4:e2b
```

`ls` is what you have downloaded. `ps` is what is loaded in memory. `stop` unloads it. `rm` deletes the files. Pulling the same name again refreshes that tag.

The official note for this one tag: the download is about 7.2 GB, and they recommend 8 GB of free VRAM, or unified memory on a Mac. A longer context needs more memory. If VRAM is short, Ollama can continue in system RAM and get slower. That note is about this tag, not a formula for every model. Before you switch, read the size on that tag's library page.

### Call it from a program

Once the app is open, the machine listens on port `11434`. The local chat request from the quickstart is:

```bash
curl http://localhost:11434/api/chat \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gemma4:e2b",
    "messages": [
      {"role": "user", "content": "Say hello in one sentence."}
    ],
    "stream": false
  }'
```

The same server also exposes an OpenAI-style path, `http://localhost:11434/v1/chat/completions`. The program sends the request to your machine. The model file stays there.

The official docs also describe cloud models. That path needs a sign-in and `OLLAMA_API_KEY`, and the prompt goes to Ollama's cloud. Do not mix the two. A local setup, in this article, is a request to `localhost` with no key.

### What it does not do

Ollama does not train a new base model. It loads a finished one and continues the text from your prompt. To change the system prompt, the CLI reference says to write a Modelfile and create a tag:

```text
FROM gemma4
SYSTEM """You are a happy cat."""
```

```bash
ollama create -f Modelfile
```

Temperature and the other parameters belong to that day's CLI reference. Do not copy a full parameter list from an old blog.

### License

The program's license is the one in the [ollama/ollama](https://github.com/ollama/ollama) repository. Each model you `pull` has its own license on its library page. Read them separately. A file on disk only means the download finished.

### Summary

Ollama runs a model on your machine. `ollama pull` downloads it, `ollama run` chats, and the API is `localhost:11434`. The starter checked on 6 November 2026 was `gemma4:e2b`, about 7.2 GB. Cloud models are a different path, and the prompt leaves the machine. The program license and the model license are separate.

## 4. Next actions

1. Install Ollama, run `ollama pull gemma4:e2b`, then `ollama run gemma4:e2b`.
2. Ask a question you know the answer to, so you can see that the path works. Then ask one you do not know, and write down where it is wrong.
3. Run `ollama ls` and confirm the model is on the machine, not only inside one chat.
4. Send the `curl` above to the local API and confirm another program can call it.
5. Later, pick a tag by the size on its library page. For a cloud model, read the Cloud section of the official quickstart and create a key.

## 5. Occam's razor

Ollama is a local player for models. `pull` downloads, `run` chats. Local requests stay on `localhost`. Cloud requests leave the machine. The program license and the model license are separate.
