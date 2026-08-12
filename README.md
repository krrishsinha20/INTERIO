<div align="center">

# ✦ INTERIO

### AI-Powered Interior Design Reimagination

*Upload a photo of your room. Describe a style. Watch it transform.*

![INTERIO Banner](https://img.shields.io/badge/INTERIO-AI%20Interior%20Designer-c88a3a?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0xMiAyTDIgN2wxMCA1IDEwLTV6TTIgMTdsOSA1IDktNXYtNUwxMiAxNyAyIDEyeiIvPjwvc3ZnPg==)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![FastAPI](https://img.shields.io/badge/FastAPI-0.100%2B-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-Required-76B900?style=for-the-badge&logo=nvidia&logoColor=white)

</div>

---

## 🏠 What is INTERIO?

**INTERIO** is a full-stack AI interior design application that uses **Stable Diffusion XL** with **ControlNet (Canny)** to completely reimagine the aesthetic of any room — while preserving its structural layout and geometry.

Just upload a photo of your living space, describe the style you want, and INTERIO generates a photorealistic redesign in seconds.

> *"Mexican hacienda with terracotta walls and Talavera tiles"* → Your room, completely transformed.

---

## ✨ Features

- 🖼️ **Side-by-side comparison** — Original and redesigned room shown together
- 🧠 **Structure-preserving AI** — ControlNet Canny keeps walls, furniture layout, and architecture intact
- ✍️ **Natural language prompts** — Describe any style in plain English
- ⚡ **Fast generation** — Optimized with attention slicing, VAE tiling, and fp16 inference
- 🎨 **Premium UI** — Elegant glassmorphism design with smooth micro-animations

---

## 🏗️ Architecture

```
INTERIO/
├── interior-ai/          # React + Vite frontend
│   ├── src/
│   │   ├── App.jsx       # Main application component
│   │   ├── App.css       # Component styles
│   │   └── index.css     # Global styles
│   ├── index.html
│   └── package.json
│
├── backendy/             # FastAPI backend
│   ├── main.py           # API server & inference pipeline
│   ├── loading.py        # Image preprocessing utilities
│   └── req.txt           # Python dependencies
│
└── README.md
```

> **Note:** AI model weights (`ai interior models/`) are excluded from this repository due to their large size (~10 GB). See [Model Setup](#-model-setup) below.

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | React 19, Vite, Vanilla CSS |
| **Backend** | FastAPI, Uvicorn, Python 3.10+ |
| **AI – Base Model** | Stable Diffusion XL (SDXL) |
| **AI – Control** | ControlNet (Canny Edge Detection) |
| **Inference** | PyTorch (CUDA / fp16) |
| **Image Processing** | Pillow, controlnet-aux |

---

## ⚙️ Setup & Installation

### Prerequisites

- **GPU**: NVIDIA GPU with ≥ 8 GB VRAM (12 GB+ recommended)
- **CUDA**: CUDA 11.8 or 12.x
- **Python**: 3.10+
- **Node.js**: 18+

---

### 1. Clone the Repository

```bash
git clone https://github.com/krrishsinha20/INTERIO.git
cd INTERIO
```

---

### 2. Backend Setup

```bash
cd backendy

# Create and activate a virtual environment
python -m venv venv
# Windows
venv\Scripts\activate
# Linux / macOS
source venv/bin/activate

# Install PyTorch with CUDA (adjust for your CUDA version)
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118

# Install remaining dependencies
pip install -r req.txt
```

---

### 3. Model Setup

INTERIO requires two large model checkpoints downloaded locally via Hugging Face:

```python
from huggingface_hub import snapshot_download

# Download SDXL base model
snapshot_download(
    repo_id="stabilityai/stable-diffusion-xl-base-1.0",
    local_dir="./ai interior models/sdxlmainmodel"
)

# Download ControlNet Canny SDXL
snapshot_download(
    repo_id="diffusers/controlnet-canny-sdxl-1.0",
    local_dir="./ai interior models/controlnetcannysdxl"
)
```

Then update the paths in `backendy/main.py`:

```python
CONTROLNET_PATH = r"./ai interior models/controlnetcannysdxl/snapshots/<hash>"
SDXL_PATH       = r"./ai interior models/sdxlmainmodel/snapshots/<hash>"
```

---

### 4. Run the Backend

```bash
cd backendy
python main.py
```

The API server starts on `http://localhost:8000`. You can verify it's working at:

```
GET http://localhost:8000/health
```

> **Tip:** For remote GPU access, expose the server via [ngrok](https://ngrok.com/):
> ```bash
> ngrok http 8000
> ```
> Then update `BASE_URL` in `interior-ai/src/App.jsx` with the ngrok URL.

---

### 5. Frontend Setup

```bash
cd interior-ai

# Install dependencies
npm install

# Update the backend URL in src/App.jsx
# const BASE_URL = "http://localhost:8000";  ← change this

# Start the dev server
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

---

## 🔌 API Reference

### `GET /health`
Returns server and GPU status.

```json
{ "status": "ok", "gpu": "NVIDIA RTX 4090", "models_loaded": true }
```

### `POST /redesign`
Redesigns a room image based on a text prompt.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `image` | File | required | Room photo (JPG / PNG) |
| `prompt` | string | required | Style description |
| `negative_prompt` | string | `"ugly, blurry..."` | What to avoid |
| `num_inference_steps` | int | `50` | More steps = higher quality |
| `guidance_scale` | float | `7.5` | Prompt adherence |
| `controlnet_scale` | float | `0.9` | Structure preservation strength |
| `low_threshold` | int | `100` | Canny edge low threshold |
| `high_threshold` | int | `200` | Canny edge high threshold |

**Returns:** `image/png` stream of the redesigned room.

### `POST /edges`
Returns the Canny edge map for a given image (useful for debugging).

### `POST /view-original`
Returns the preprocessed (resized) version of the uploaded image.

---

## 💡 Prompt Examples

| Style | Example Prompt |
|-------|---------------|
| Scandinavian | `Minimalist Scandinavian living room, white walls, light oak wood, cozy neutral tones` |
| Industrial | `Raw industrial loft, exposed brick, steel beams, Edison bulbs, dark moody palette` |
| Japandi | `Japandi style, wabi-sabi aesthetics, zen minimalism, natural textures, muted earthy tones` |
| Bohemian | `Boho chic room, layered textiles, rattan furniture, warm terracotta and plant accents` |
| Luxury | `High-end luxury interior, marble floors, gold accents, velvet furniture, dramatic lighting` |
| Mexican | `Mexican hacienda, terracotta walls, Talavera tiles, carved wood furniture, vibrant textiles` |

---

## 📋 Requirements

### Backend (`backendy/req.txt`)

```
fastapi
uvicorn
torch
nest-asyncio
pillow
diffusers
transformers
accelerate
controlnet-aux
```

### Frontend

Managed via `interior-ai/package.json` (React 19, Vite 8).

---

## ⚡ Performance Tips

- Use **fp16** precision (already configured) to halve VRAM usage
- Enable **attention slicing** for GPUs with < 12 GB VRAM
- Use **768×768** input images (larger = slower, diminishing returns)
- Lower `num_inference_steps` to `30` for faster (slightly lower quality) results

---

## 🚧 Known Limitations

- Requires a CUDA-capable NVIDIA GPU — CPU inference is not supported
- Generation takes ~30–90 seconds depending on GPU and steps
- Very dark or low-contrast rooms may produce unexpected edge maps
- The model does not add or remove furniture — it only reskins existing structures

---

## 📄 License

This project is for educational and personal use. Model weights are subject to their respective licenses:
- [SDXL License](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0/blob/main/LICENSE.md)
- [ControlNet License](https://github.com/lllyasviel/ControlNet/blob/main/LICENSE)

---

<div align="center">

Made with ❤️ by **Krrish Sinha**

*INTERIO — Where AI meets interior design*

</div>
