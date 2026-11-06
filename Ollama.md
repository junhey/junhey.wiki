# Ollama

## 1. 结论

Ollama 是在你自己的电脑上运行语言模型的程序，它本身不是模型。模型要用 `ollama pull` 单独下载。写作时官方快速开始用的例子是 `gemma4:e2b`：大约 7.2 GB，建议有 8 GB 显存，Mac 上则是 8 GB 统一内存。下载之后可以在终端里聊天，也可以让别的程序访问 `http://localhost:11434`。本地模型的问题留在本机；云端模型需要密钥，问题会离开你的电脑。Ollama 这个程序和每个模型的许可分开，下载成功不等于可以商用。

## 2. 核心论点

1. Ollama 是播放器，模型是另一样东西，要按名字下载。
2. `pull` 下载，`run` 对话，`ls` 查看，`rm` 删除。第一次运行如果本地没有模型，也会先下载。
3. 本机 HTTP 服务让其他程序调用模型，不必把提示词发到别人的服务器。
4. 跑不跑得动看内存，不看口号。模型会答错，下载成功不等于它说的是真的。
5. 程序的许可和每个模型权重的许可是分开的。文件在本机，不等于输出可以商用。

## 3. 正文

可以把它理解成家里的播放器。碟片是模型，Ollama 负责把碟片放进去并播放。没有碟片，播放器回答不了问题。

对照日期：2026-11-06。命令和体积来自当天的官方文档：[Quickstart](https://docs.ollama.com/quickstart)、[CLI Reference](https://docs.ollama.com/cli)、[Linux 安装](https://docs.ollama.com/linux)。模型名字会更新，以 [模型库](https://ollama.com/library) 为准。

### 安装

macOS 和 Windows：从 [ollama.com/download](https://ollama.com/download) 安装，然后打开应用。

Linux 官方文档给出的是：

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

这行会下载并执行远程脚本。运行前先在浏览器打开 `https://ollama.com/install.sh` 看一遍。装好后若命令找不到服务，在一个终端执行 `ollama serve`，另一个终端执行 `ollama -v`。

### 下载并对话

官方快速开始把 `gemma4:e2b` 当作本机入门模型。冒号后面是标签，用来区分同一家族里的大小。

```bash
ollama pull gemma4:e2b
ollama run gemma4:e2b
```

`run` 会打开一轮对话。离开对话输入 `/bye`。若跳过 `pull` 直接 `run`，本地没有这个标签时，Ollama 会先下载再对话。

再用一个你已经知道答案的问题试它，例如「一天有多少小时」。答对只说明这条通路是通的；换一个你不确定的问题，它仍可能说得很流利但说错。流利是模型的默认行为，不是证据。

查看、停止和删除，用的是同一份 CLI 参考里的命令：

```bash
ollama ls
ollama ps
ollama stop gemma4:e2b
ollama rm gemma4:e2b
```

`ls` 是已经下载的模型，`ps` 是当前载入内存的模型，`stop` 把它从内存里卸下，`rm` 从本机删掉文件。再次 `pull` 同一个名字，会按标签更新本地副本。

官方对这个例子的硬件说法是：下载约 7.2 GB；建议 8 GB 可用显存，或 Mac 上的统一内存。上下文开得更长，内存要得更多。显存不够时，Ollama 可以用系统内存接着跑，响应会变慢。这是官方对这一个标签的说明，不是所有模型的公式。换模型前先看模型库页面上该标签的大小。

### 让程序来调用

应用打开后，本机会听 `11434` 端口。官方快速开始里的本地聊天请求是：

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

同一台服务也提供与 OpenAI Chat Completions 相近的路径 `http://localhost:11434/v1/chat/completions`。程序把请求发到本机，模型文件仍在你的电脑上。

官方文档同时提供云端模型：那种用法要登录并设置 `OLLAMA_API_KEY`，提示词会送到 Ollama 的云端。本地标签和云端标签不要混着记。没有密钥、请求打到 `localhost`，才是本文说的本地部署。

### 它不做什么

Ollama 不训练一个新的基础模型。它加载已经做好的模型，按你的提示生成下一段文本。要改系统提示，CLI 参考给出的做法是写一个 Modelfile，再创建新标签：

```text
FROM gemma4
SYSTEM """You are a happy cat."""
```

```bash
ollama create -f Modelfile
```

温度和其他参数以当天的 CLI 参考为准，不要从旧博客抄一整份。

### 许可

程序本身的许可证以 [ollama/ollama](https://github.com/ollama/ollama) 仓库为准。你 `pull` 下来的每个模型在模型库页面上有自己的许可证。两边要分开读。模型文件已经在磁盘上，只说明你完成了下载。

### 文章总结

Ollama 负责在本机运行模型。`ollama pull` 下载，`ollama run` 对话，接口在 `localhost:11434`。写作时的入门例子是 `gemma4:e2b`，大约 7.2 GB。云端模型是另一条路，问题会离开电脑。程序许可和模型许可分开。



## 4. 启示与行动指南

1. 安装 Ollama，执行 `ollama pull gemma4:e2b`，再 `ollama run gemma4:e2b`。
2. 问一个你知道答案的问题，确认通路是通的；再问一个你不确定的问题，把答错的地方记下来。
3. 执行 `ollama ls`，确认模型在本机，而不是只存在于某次对话里。
4. 用上面的 `curl` 打一次本机接口，确认别的程序也能调用。
5. 以后按模型库页面上的体积换标签。要用云端模型时，单独阅读官方快速开始里的 Cloud 部分，并准备密钥。

## 5. 奥卡姆剃刀总结

Ollama 是本机上的模型播放器。`pull` 下载，`run` 对话。本地请求留在 `localhost`；云端请求会离开电脑。程序和模型的许可分开。
