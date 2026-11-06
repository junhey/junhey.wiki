# Breeze TTS 2

## 1. 结论

Breeze TTS 2 是一套可以下载的语音合成权重：文字进去，语音出来。同一套权重能说英文和中文。只加一句音色描述，它按描述设计声音；若再给一段参考音频和与之对齐的文字稿，它模仿那段声音，或在模仿的同时改语气。推理代码是 Apache 2.0。权重，以及你在自己机器上生成的声音，官方限定为研究和非商业用途。官方测试过的运行环境是 Linux 加 NVIDIA GPU。

## 2. 核心论点

1. 它做的是文本转语音，不是聊天，也不自动获得「克隆任何人」的权利。
2. 用法由两样输入决定：有没有参考音频，有没有文字指令。
3. 官方能按文档跑通的环境是 Linux 与 NVIDIA GPU。快路径依赖 CUDA，显存按官方说明准备。
4. 代码许可和权重许可不是同一份。自托管生成的声音不能因为代码是 Apache 就拿去商用。

## 3. 正文

对照日期：2026-11-06。机制、命令和显存来自当天可读的官方材料：[推理代码仓库](https://github.com/breezeblue-ai/breeze-tts)、[权重页](https://huggingface.co/BreezeBlue/Breeze-TTS-2)、[项目页](https://breezeblue.ai/breeze-tts-2)。

可以把它理解成一次录音棚。文字是乐谱，音色描述是指挥的手势，参考音频是一段必须对得上词的原唱。模型先预测一串音频编码，再由自带的音频解码器把编码变成波形。手势或原唱变了，编码就变，听感跟着变。这个类比只解释输入如何分工；真正写进文件的是波形，不是乐谱。

### 四种输入

| 你给什么 | 模式 | 结果 |
| --- | --- | --- |
| 只有文本 | 普通朗读 | 用默认方式把这句话说出来 |
| 文本 + 音色描述 | Voice Design | 不需要参考音频，按描述出声 |
| 参考音频 + 逐字稿 | Voice Clone | 贴近参考的音色、节奏和情绪 |
| 参考音频 + 逐字稿 + 语气指令 | Voice Direction | 保留参考音色，同时改语气、语速或情绪 |

参考音频和文字稿必须一起给，而且文字稿要覆盖音频里说出来的内容，重复的句子也要写上。只加 `--instruction`、不给参考音频，走的是 Voice Design。克隆时再加指令，就变成 Voice Direction。官方建议用 `--cfg-scale 4` 加强「听指令」的程度；纯克隆可以保持默认的 `1`。

音色描述的语言跟要说的句子一致：英文句子配英文描述，中文句子配中文描述。英文里用圆括号插入事件，例如 `(laugh)`、`(sigh)`、`(cough)`、`(clears throat)`。中文用方括号，例如 `[笑]`、`[叹气]`、`[咳嗽]`、`[清嗓子]`。参考音频要干净，背景人声和噪声会一起被学进去。

### 在自己的机器上生成一句

官方要求 Linux、Python 3.10 或更新，以及一块 NVIDIA GPU。权重页的全部文件都要在，其中包括 `audio_tokenizer` 目录，缺了它无法把编码解成声音。

```bash
git clone https://github.com/breezeblue-ai/breeze-tts.git
cd breeze-tts
python -m pip install -r requirements.txt
```

写作时依赖文件里锁定的是 `torch==2.9.1` 与 `transformers==4.57.3`。下载权重可以用：

```bash
python - << 'PY'
from huggingface_hub import snapshot_download
snapshot_download("BreezeBlue/Breeze-TTS-2", local_dir="../Breeze-TTS-2")
PY
```

`BreezeBlue/breeze-tts-2` 会跳到 `BreezeBlue/Breeze-TTS-2`。Voice Design 的官方用法是在 `breeze-tts` 目录里执行 `infer.py`，因为程序从这里导入自己的模块：

```bash
python infer.py ../Breeze-TTS-2 \
  --text "Welcome aboard. Your journey begins now." \
  --instruction "A warm, thoughtful young woman with a clear voice and a calm, reflective delivery." \
  --cfg-scale 4 \
  --output outputs/voice_design_en.wav
```

克隆则换成一对参考：

```bash
python infer.py ../Breeze-TTS-2 \
  --ref-audio reference.wav \
  --ref-text "这里写成参考音频里实际说出的全部文字。" \
  --text "Hello. It is good to hear your voice again." \
  --output outputs/voice_clone.wav
```

要在模仿的同时改语气，保留 `--ref-audio` 和 `--ref-text`，再加 `--instruction` 与 `--cfg-scale 4`。

官方给出的显存是：eager 推理大约 7.7 GiB，建议 12 GB 显卡；打开 `--fast-all` 大约 14.4 GiB，建议 24 GB。`--fast-all` 以及各个 `--fast-*` 用 CUDA Graph 加速，没有 NVIDIA GPU 就不要开。官方在 NVIDIA H100 上、快路径预热之后的数字是：首段音频低于 40 毫秒，实时因子约 0.32，也就是生成速度快于播放。这是 H100 上的官方数字，不是每台机器的速度。

同一套运行时可以起一个单并发的 HTTP 服务：

```bash
python -m breeze_infer.api ../Breeze-TTS-2 --host 127.0.0.1 --port 7860
```

`POST /v1/audio/speech` 返回的是流式单声道、24 kHz、有符号 16 位小端 PCM。服务忙时返回 409。批量接口是 `POST /v1/audio/speech/batch`。这些细节以仓库 README 为准，端口可以改。

仓库里的 Docker 构建面向带 CUDA 的环境，权重挂进容器，不打进镜像。A100 和 H100 的编译目标不同，按仓库 `docker/README.md` 选择。

### 许可

推理代码是 [Apache 2.0](https://github.com/breezeblue-ai/breeze-tts/blob/main/LICENSE)。权重、衍生模型和自托管输出受 [BreezeBlue Research and Non-Commercial License](https://huggingface.co/BreezeBlue/Breeze-TTS-2/blob/main/LICENSE) 约束。官方写明：付费订阅只覆盖他们托管平台上的输出，不会把自托管模型变成商业授权。参考音频里的声音也要你自己有权使用。未授权的模仿、冒充和欺诈不在使用范围内。

### 文章总结

Breeze TTS 2 把文字变成中文或英文语音。音色描述负责设计声音，对齐的参考音频负责模仿。代码是 Apache 2.0，权重和自托管声音按官方许可只用于研究和非商业。官方运行环境是 Linux 加 NVIDIA GPU。

## 4. 启示与行动指南

1. 打开 [权重许可](https://huggingface.co/BreezeBlue/Breeze-TTS-2/blob/main/LICENSE)，确认你的用途落在研究和非商业里面。
2. 有 NVIDIA GPU 时，按上一节克隆仓库、安装依赖、下载权重，生成一条 Voice Design 的 WAV。
3. 保持文本不变，只改三句不同的 `--instruction`，听音色是否跟着描述变化。
4. 需要商用时，阅读 [breezeblue.ai](https://breezeblue.ai/) 的托管服务条款，不要把自托管输出当成商业授权。

## 5. 奥卡姆剃刀总结

文字进去，声音出来。一句描述换音色，一段对齐的参考音频用来模仿。代码开源，权重和自托管声音按官方许可只用于研究和非商业。官方环境是 Linux 加 NVIDIA GPU。
