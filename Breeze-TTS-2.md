# Breeze TTS 2

本地怎么装、怎么出声音。这台 Mac 上的现成目录在 `english-start` 的 `video/voice/`，推理代码和权重都在 `.gitignore` 里，不进主仓库。

官方材料：

- 推理代码：[breezeblue-ai/breeze-tts](https://github.com/breezeblue-ai/breeze-tts)
- 权重：[BreezeBlue/Breeze-TTS-2](https://huggingface.co/BreezeBlue/Breeze-TTS-2)（`BreezeBlue/breeze-tts-2` 会跳到这个地址）
- 介绍：[breezeblue.ai/breeze-tts-2](https://breezeblue.ai/breeze-tts-2)

## 它能做什么

一个开源权重的文本转语音模型，同一套权重说英文和中文。按输入分成四种：

| 你给什么 | 模式 | 结果 |
| --- | --- | --- |
| 只有文本 | 普通朗读 | 默认音色把这句话说出来 |
| 文本 + 自然语言音色描述 | Voice Design | 不需要参考音频，按描述出声 |
| 参考音频 + 逐字稿 | Voice Clone | 贴近参考音色、节奏和情绪 |
| 参考音频 + 逐字稿 + 语气指令 | Voice Direction | 保留参考音色，同时改语气、语速、情绪 |

英文里用圆括号插事件，例如 `(laugh)`、`(sigh)`、`(cough)`、`(clears throat)`。中文用方括号，例如 `[笑]`、`[叹气]`、`[咳嗽]`、`[清嗓子]`。音色描述的语言跟要说的句子保持一致。

## 许可

推理代码是 Apache 2.0。权重、衍生模型和自托管生成的声音受 [BreezeBlue Research and Non-Commercial License](https://huggingface.co/BreezeBlue/Breeze-TTS-2/blob/main/LICENSE) 约束，只限研究和非商业用途。官网付费订阅只覆盖他们托管的 API，不会把自托管输出变成商用授权。参考音频和克隆出来的声音要自己保证有权使用。

## 这台机器上已经有的目录

路径都相对 `english-start` 仓库根目录。

| 路径 | 作用 |
| --- | --- |
| `video/voice/breeze-tts` | 推理代码，来自上游 `daa6cb2` |
| `video/voice/breeze-tts/.venv` | Python 3.12.10 虚拟环境 |
| `video/voice/Breeze-TTS-2` | 权重，大约 7.2 GB，里面必须有 `audio_tokenizer/` |
| `video/voice/breeze-mps.patch` | 没有 CUDA 时允许走 Apple MPS |
| `scripts/breeze-speak.py` | 模型只加载一次，按任务列表写多条 WAV |
| `scripts/video-flow.mjs` | 《迷路猫头鹰》整片：配音、对齐镜头、导出 |

官方安装说明写的是 Linux 加 NVIDIA GPU。这台 Mac 走的是 MPS 上的 eager 推理。`--fast-all` 以及各个 `--fast-*` 是 CUDA Graph，不要在 Mac 上开。

## 从零部署（Apple Silicon）

需要 Python 3.10 或更新（这里用的是 3.12）、约 8 GB 磁盘放权重，以及能跑 PyTorch MPS 的 Apple 芯片。官方 eager 推理大约占 7.7 GiB 显存；Mac 上这 7.2 GB 权重走统一内存。

```bash
cd /path/to/english-start

git clone https://github.com/breezeblue-ai/breeze-tts.git video/voice/breeze-tts
cd video/voice/breeze-tts
python3.12 -m venv .venv
.venv/bin/python -m pip install -U pip
.venv/bin/python -m pip install -r requirements.txt

# 让 resolve_device() 认 BREEZE_DEVICE，并在没有 CUDA 时使用 MPS
patch -p1 < ../breeze-mps.patch
```

`requirements.txt` 里锁的是 `torch==2.9.1`、`torchaudio==2.9.1`、`transformers==4.57.3`，另外还有 `qwen-tts`、`soundfile`、`fastapi`。权重包自带音频 tokenizer，不用再下 Qwen 的那一份。

下载权重：

```bash
cd video/voice/breeze-tts
.venv/bin/python - << 'PY'
from huggingface_hub import snapshot_download
snapshot_download("BreezeBlue/Breeze-TTS-2", local_dir="../Breeze-TTS-2")
PY
```

下完后目录里应有 `config.json`、`model-00001-of-00002.safetensors`、`model-00002-of-00002.safetensors` 和 `audio_tokenizer/`。

`video/voice/breeze-mps.patch` 改的是 `breeze_infer/runtime.py` 里的 `resolve_device()`：先看环境变量 `BREEZE_DEVICE`，再看 CUDA，再看 MPS，最后才是 CPU。当前这份检出已经打过这个补丁。

## 单句生成

`infer.py` 的 import 指向仓库内部模块，工作目录必须是 `video/voice/breeze-tts`。

Voice Design（本片用的就是这种，不要参考音频）：

```bash
cd video/voice/breeze-tts
BREEZE_DEVICE=mps PYTORCH_ENABLE_MPS_FALLBACK=1 \
  .venv/bin/python infer.py ../Breeze-TTS-2 \
  --text "A little owl is lost." \
  --instruction "A warm, clear young woman telling a children's story. Friendly, unhurried, each sentence easy for a child to repeat." \
  --cfg-scale 4 \
  --seed 42 \
  --output /tmp/owl.wav
```

Voice Clone：

```bash
BREEZE_DEVICE=mps PYTORCH_ENABLE_MPS_FALLBACK=1 \
  .venv/bin/python infer.py ../Breeze-TTS-2 \
  --ref-audio /path/to/reference.wav \
  --ref-text "参考音频里实际说出的完整文字，重复的也要写上。" \
  --text "Hello! What is your name?" \
  --output /tmp/clone.wav
```

`--ref-audio` 和 `--ref-text` 必须一起给。加上 `--instruction` 就会从克隆变成 Voice Direction。参考音频要干净、背景安静，文字稿要和音频对得上。

Voice Direction 在克隆命令上再加 `--instruction` 和 `--cfg-scale 4`。`--cfg-scale 4` 用来加强指令服从。克隆且不改语气时用默认的 `1`。

设备：

- `BREEZE_DEVICE=mps`：这台 Mac 的默认选择
- `BREEZE_DEVICE=cpu`：MPS 算子失败时的退路，会慢很多
- `BREEZE_DEVICE=cuda:0`：有 NVIDIA GPU 时
- `PYTORCH_ENABLE_MPS_FALLBACK=1`：个别算子没有 MPS 实现时回退到 CPU，避免直接崩

## 一次说很多句

`scripts/breeze-speak.py` 只加载一次模型。在 `english-start` 根目录准备 `jobs.json`：

```json
[
  {"id": "01-lost", "text": "A little owl is lost.", "output": "/absolute/path/01-lost.wav"}
]
```

然后：

```bash
BREEZE_DEVICE=mps PYTORCH_ENABLE_MPS_FALLBACK=1 \
  video/voice/breeze-tts/.venv/bin/python scripts/breeze-speak.py \
  video/voice/Breeze-TTS-2 jobs.json \
  "A warm, clear young woman telling a children's story. Friendly, unhurried, each sentence easy for a child to repeat."
```

第三个参数是可选的音色描述。脚本固定 `speaker=S0`、`cfg_scale=4`、`seed=42`、`max_new_tokens=1500`，并用 1.1 的重复惩罚。采样率从权重配置里读，官方流式接口写的是单声道 24 kHz。

## 接到成片

《迷路猫头鹰》整套流程：

```bash
node scripts/video-flow.mjs the-lost-owl
```

它会用上面的脚本给 9 句配音，转成 mp3，按句长改 HyperFrames 时间轴，再导出视频。默认 `BREEZE_DEVICE=mps`。MPS 失败会自动改用 CPU 再跑一次。目前这个脚本只接 `the-lost-owl`。

## 本地 HTTP 服务

单并发。默认 eager，不要在 Mac 上加 `--fast-all`。

```bash
cd video/voice/breeze-tts
BREEZE_DEVICE=mps PYTORCH_ENABLE_MPS_FALLBACK=1 \
  .venv/bin/python -m breeze_infer.api ../Breeze-TTS-2 --host 127.0.0.1 --port 7860
```

Voice Design：

```bash
curl -X POST http://127.0.0.1:7860/v1/audio/speech \
  -F "cfg_scale=4" \
  -F "text=A little owl is lost." \
  -F "instruction=A warm, clear young woman telling a children's story." \
  -F "seed=42" \
  --output owl.pcm
```

返回的是流式单声道 24 kHz、有符号 16 位小端 PCM。转成 WAV：

```bash
ffmpeg -f s16le -ar 24000 -ac 1 -i owl.pcm owl.wav
```

离线多句走 `POST /v1/audio/speech/batch`。`texts` 是 JSON 数组，最多 128 句，和正在跑的请求共用一把锁，忙时返回 409。`GET /v1/model` 能看到帧率、权重摘要和 `max_new_tokens`（上限 1500）。

模型参数可以是本地目录，也可以是 Hugging Face 仓库名。仓库名会下到 Hugging Face 缓存，可用 `--revision` 钉住版本。

## NVIDIA 与 Docker

有 CUDA 时按上游来：Linux、Python 3.10+、一块至少 12 GB 的 NVIDIA GPU。eager 大约 7.7 GiB；`--fast-all` 大约 14.4 GiB，建议 24 GB。H100 上预热后的快路径，官方数字是首包低于 40 ms、实时因子约 0.32。这是 H100 的数字，不是这台 Mac 的速度。

Docker 镜像基于 PyTorch 2.9.1 CUDA 12.8，默认编给 H100（`sm90`）。A100 要 `FLASH_ATTN_CUDA_ARCHS=80 bash docker/build.sh`。权重挂进容器，不打进镜像。见上游 `docker/README.md`。

## 遇到这些情况

- `Bundled audio tokenizer not found`：权重目录不完整，缺 `audio_tokenizer/`。
- 在仓库根目录直接跑 `infer.py` 报 import 错：先 `cd video/voice/breeze-tts`。
- MPS 报不支持的算子：确认有 `PYTORCH_ENABLE_MPS_FALLBACK=1`。还不行就 `BREEZE_DEVICE=cpu`。
- 想商用：自托管这条链路不行，看许可一节。
