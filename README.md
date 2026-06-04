# 🎨 AI Text-to-Image Generator

An AI-powered Text-to-Image Generator built using **Python, Gradio, PyTorch, and Sana Sprint Diffusion Models**.

Generate high-quality AI images from text prompts with multiple image variations and downloadable outputs through an interactive web interface.

---

## 🚀 Features

* Convert text prompts into AI-generated images
* Generate 3 unique image variations simultaneously
* Multiple resolution options
* Download generated images instantly
* GPU acceleration support (NVIDIA GPUs)
* User-friendly Gradio interface
* Supports CPU and GPU execution

---

## 🛠️ Technologies Used

* Python
* PyTorch
* Gradio
* Diffusers
* Transformers
* Accelerate
* PEFT
* Pillow (PIL)

---

## 📂 Project Structure

```text
AI-TEXT-TO-IMAGE-GENERATOR/
│
├── stable_diffusion.py
├── requirements.txt
├── README.md
│
└── generated_images/
```

---

## ⚙️ Installation

### Clone the Repository

```bash
git clone https://github.com/your-username/AI-TEXT-TO-IMAGE-GENERATOR.git
cd AI-TEXT-TO-IMAGE-GENERATOR
```

---

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Virtual Environment

#### Windows

```bash
.\venv\Scripts\activate
```

If PowerShell blocks execution:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Then activate again:

```bash
.\venv\Scripts\activate
```

---

## 📦 Install Dependencies

### Using Requirements File

```bash
pip install -r requirements.txt
```

---

## 🔥 GPU Installation (Recommended)

For NVIDIA GPUs (RTX 3050, RTX 3060, RTX 4050, RTX 4060, RTX 4070, etc.):

```bash
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121
```

---

## 💻 CPU Installation

```bash
pip install torch torchvision torchaudio
```

---

## ▶️ Run the Application

```bash
python stable_diffusion.py
```

After launching, open the Gradio URL shown in the terminal.

---

## 🖼️ Supported Resolutions

* 512 × 512
* 768 × 768
* 1024 × 1024
* 1920 × 1080
* 3840 × 2160

---

## 🎯 How to Use

1. Launch the application.
2. Enter a text prompt.
3. Select image resolution.
4. Click **Generate**.
5. View 3 AI-generated image variations.
6. Download your preferred image.

---

## 📝 Example Prompts

```text
A futuristic city at sunset
A dragon flying above mountains
A cyberpunk warrior in neon lights
A realistic tiger wearing sunglasses
A fantasy castle floating in the sky
```

---

## 📸 Sample Output

The model generates three different image variations for the same prompt, providing creative alternatives for users.

---

## 🔮 Future Improvements

* Negative Prompt Support
* Custom Seed Selection
* Image-to-Image Generation
* Inpainting & Outpainting
* Batch Image Generation
* Cloud Deployment

---

## 👨‍💻 Author

**Abishek A**

B.Tech Artificial Intelligence & Machine Learning

---

## 📄 License

This project is intended for educational, research, and learning purposes.
