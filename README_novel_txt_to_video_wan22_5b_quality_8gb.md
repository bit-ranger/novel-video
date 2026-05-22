# Novel TXT to Video - Wan2.2 5B Quality 8GB

对应工作流：`novel_txt_to_video_wan22_5b_quality_8gb.json`

这个工作流把一段小说/剧情文本转换成英文视频提示词，然后用 Wan2.2 TI2V 5B 生成 MP4 视频。它是给 RTX 3060 Ti 8GB 这类 8GB 显存显卡准备的质量优先方案，速度会比较慢。

## 工作流结构

```text
TXT Novel Input
  -> Ollama / qwen2.5:7b
  -> Rewrite novel to English Wan video prompt
  -> CLIPTextEncode positive prompt
  -> Wan2.2 TI2V 5B sampler
  -> Tiled VAE decode
  -> Save MP4 video
```

关键节点：

- `TXT Novel Input`：粘贴小说或剧情文本。建议每次 300-1000 个中文字符，只生成一个连续镜头。
- `Ollama LLM Loader - Qwen rewrite`：调用本地 Ollama 模型 `qwen2.5:7b`。
- `Generated English Wan2.2 video prompt`：显示 LLM 生成的英文视频提示词，便于检查。
- `Load Wan2.2 TI2V 5B diffusion model`：加载 Wan2.2 5B 主模型。
- `Wan2.2 text-to-video latent - quality 8GB offload`：视频尺寸和帧数设置。
- `Sample Wan2.2 5B video - quality mode`：采样参数。
- `Save final Wan2.2 MP4 video`：输出 MP4/H.264。

## 需要的组件

### ComfyUI 自定义节点

需要安装：

- `comfyui_LLM_party`

用途是调用 Ollama/Qwen，把中文小说改写成英文 Wan2.2 视频提示词，并显示生成结果。

Wan2.2 生成部分使用 ComfyUI 自带节点：`UNETLoader`、`CLIPLoader`、`VAELoader`、`ModelSamplingSD3`、`KSampler`、`Wan22ImageToVideoLatent`、`VAEDecodeTiled`、`CreateVideo`、`SaveVideo`。

### Ollama 模型

工作流默认使用：

```text
qwen2.5:7b
```

确认方式：

```powershell
ollama list
```

需要能看到：

```text
qwen2.5:7b
```

如果 ComfyUI 里 `Generated English Wan2.2 video prompt` 为空，先确认 Ollama 正在运行：

```powershell
ollama serve
```

## 需要下载的模型

模型目录按你的 ComfyUI 路径写：`E:\Program\ComfyUIFiles\models`

| 模型 | 放置目录 |
| --- | --- |
| `wan2.2_ti2v_5B_fp16.safetensors` | `E:\Program\ComfyUIFiles\models\diffusion_models` |
| `umt5_xxl_fp8_e4m3fn_scaled.safetensors` | `E:\Program\ComfyUIFiles\models\text_encoders` |
| `wan2.2_vae.safetensors` | `E:\Program\ComfyUIFiles\models\vae` |

推荐用 `aria2c` 多线程下载，比 `curl` / `wget` 默认单连接更适合大模型文件。

安装 aria2：

```powershell
winget install aria2.aria2
```

创建目录：

```powershell
mkdir E:\Program\ComfyUIFiles\models\diffusion_models
mkdir E:\Program\ComfyUIFiles\models\text_encoders
mkdir E:\Program\ComfyUIFiles\models\vae
```

使用国内镜像下载：

```powershell
aria2c -c -x 16 -s 16 -k 1M `
  -d E:\Program\ComfyUIFiles\models\diffusion_models `
  -o wan2.2_ti2v_5B_fp16.safetensors `
  https://hf-mirror.com/Comfy-Org/Wan_2.2_ComfyUI_Repackaged/resolve/main/split_files/diffusion_models/wan2.2_ti2v_5B_fp16.safetensors

aria2c -c -x 16 -s 16 -k 1M `
  -d E:\Program\ComfyUIFiles\models\text_encoders `
  -o umt5_xxl_fp8_e4m3fn_scaled.safetensors `
  https://hf-mirror.com/Comfy-Org/Wan_2.1_ComfyUI_repackaged/resolve/main/split_files/text_encoders/umt5_xxl_fp8_e4m3fn_scaled.safetensors

aria2c -c -x 16 -s 16 -k 1M `
  -d E:\Program\ComfyUIFiles\models\vae `
  -o wan2.2_vae.safetensors `
  https://hf-mirror.com/Comfy-Org/Wan_2.2_ComfyUI_Repackaged/resolve/main/split_files/vae/wan2.2_vae.safetensors
```

## 默认生成参数

当前质量优先设置：

| 节点 | 参数 | 当前值 |
| --- | --- | --- |
| `Wan22ImageToVideoLatent` | width | `1280` |
| `Wan22ImageToVideoLatent` | height | `704` |
| `Wan22ImageToVideoLatent` | length | `121` frames |
| `CreateVideo` | fps | `24` |
| `KSampler` | steps | `32` |
| `KSampler` | cfg | `5` |
| `KSampler` | sampler | `uni_pc` |
| `KSampler` | scheduler | `simple` |
| `ModelSamplingSD3` | shift | `8` |
| `VAEDecodeTiled` | tile_size / overlap | `512 / 64` |
| `VAEDecodeTiled` | temporal_size / temporal_overlap | `32 / 8` |

默认输出约 5 秒视频：`121 / 24 = 5.04s`。

## 运行步骤

1. 确认 Ollama 已运行，并且 `ollama list` 里有 `qwen2.5:7b`。
2. 确认三个 Wan2.2 模型文件已经放到对应目录。
3. 重启 ComfyUI，让模型列表刷新。
4. 把 `novel_txt_to_video_wan22_5b_quality_8gb.json` 拖进 ComfyUI。
5. 在 `TXT Novel Input` 粘贴小说片段。
6. 点击运行。
7. 先看 `Generated English Wan2.2 video prompt` 是否是英文、是否是一个可视化镜头。
8. 最终视频会保存为 `novel_video_wan22_5b_quality` 前缀的 MP4。

## 输入文本建议

Wan2.2 更适合清晰、单镜头、可见动作的提示词。不要一次塞完整章节。

建议输入：

```text
夜雨中，女主站在废弃车站的站台边，手里攥着一封被雨水打湿的信。远处列车灯光慢慢逼近，她转头看向镜头，神情从犹豫变成坚定。
```

不建议输入：

```text
第一章到第三章全文。
```

如果要做长篇小说视频，应该分镜头处理：每段只写一个场景、一个动作、一个镜头运动。

## 常见问题

### 1. 提示缺少模型

说明模型没有放到 ComfyUI 识别的目录。检查文件是否在：

```text
E:\Program\ComfyUIFiles\models\diffusion_models\wan2.2_ti2v_5B_fp16.safetensors
E:\Program\ComfyUIFiles\models\text_encoders\umt5_xxl_fp8_e4m3fn_scaled.safetensors
E:\Program\ComfyUIFiles\models\vae\wan2.2_vae.safetensors
```

放好后重启 ComfyUI。

### 2. Generated English Wan2.2 video prompt 为空

优先检查 Ollama：

```powershell
ollama list
ollama serve
```

还要确认 `Ollama LLM Loader - Qwen rewrite` 里：

```text
model_name = qwen2.5:7b
base_url = http://127.0.0.1:11434/v1/
is_ollama = true
```

### 3. LLM 输出中文

工作流已经在 `Rewrite novel to English Wan video prompt` 节点里强制英文输出。如果仍然输出中文，通常是 Ollama 里的模型模板不对，或模型没有正确导入。可以先在终端测试：

```powershell
ollama run qwen2.5:7b "Rewrite this as one English cinematic video prompt: 雨夜中，一个男人站在空旷街道上"
```

如果终端也输出中文，问题在 Ollama 模型侧，不在 Wan2.2 工作流侧。

### 4. 爆显存或运行失败

不要换回 LTXV。先改 `Wan2.2 text-to-video latent - quality 8GB offload`：

```text
width: 1024
height: 576
length: 97
```

如果仍然失败，再改：

```text
steps: 24
length: 81
```

### 5. 画面还是不够清楚

优先改输入文本，不要只堆画质词。输入要明确这些内容：

- 主体是谁
- 主体穿什么、长什么样
- 场景在哪里
- 正在做什么动作
- 镜头怎么运动
- 光线和情绪是什么

例如：

```text
一个穿深色长风衣的年轻男人站在雨夜的空旷街道中央，湿发贴在额头，手里握着一把黑伞。镜头从远处缓慢推近，霓虹灯在地面积水中反射，他抬头看向远方驶来的车灯。
```

## 适合继续调整的参数

质量更高但更慢：

- `KSampler.steps`: `32 -> 36` 或 `40`
- `Wan22ImageToVideoLatent.length`: `121 -> 145`

更稳更省内存：

- `Wan22ImageToVideoLatent`: `1280x704 -> 1024x576`
- `length`: `121 -> 97` 或 `81`
- `KSampler.steps`: `32 -> 24`

## 当前方案定位

这个工作流的目标是让 8GB 显存机器尽量跑高质量文生视频。它不追求最快速度，也不适合一次生成完整长篇小说。正确用法是把小说拆成多个镜头，逐段生成视频，再后期剪辑拼接。
