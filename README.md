# 🩺 VoiceSight AI - Medical Assistant

VoiceSight AI is an AI-powered Medical Assistant that allows users to interact using **voice and medical images**. The system listens to the user's voice, analyzes the uploaded medical image, generates an AI-powered medical response, and finally speaks the response back to the user.
This project demonstrates the integration of **Speech-to-Text, Computer Vision, Large Language Models, and Text-to-Speech** into a single healthcare-oriented application.

# Features
Voice Input from Microphone
Medical Image Upload
Speech-to-Text Conversion
AI-powered Medical Analysis
Medical Question Answering
Text-to-Speech Response
Interactive Gradio Interface

# Project Workflow

The application follows the following pipeline:
1. User uploads a medical image.
2. User asks a question using voice.
3. Speech is converted into text using Whisper.
4. The image and text are sent to the Vision AI model.
5. AI generates a medical response.
6. The response is converted into speech.
7. The response is displayed and played back to the user.

# Project Architecture

User Voice
↓
Speech-to-Text (Whisper)

Question Text
↓
Vision + Medical Analysis (Llama Vision)

Medical Response
↓
Text-to-Speech (gTTS)

Audio Response
↓
Gradio User Interface

# Project Structure

```text
VoiceSight-AI/
│
├── brain_of_the_doctor.py
├── voice_of_the_patient.py
├── voice_of_the_doctor.py
├── gradio_app.py
├── requirements.txt
├── .gitignore
└── README.md
```

### File Descriptions

# brain_of_the_doctor.py
Responsible for:
- Medical image analysis
- Prompt engineering
- AI response generation
- Communication with the Groq Vision Model

## voice_of_the_patient.py
Responsible for:
- Accepting patient voice input
- Speech-to-Text conversion
- Generating text transcripts

# voice_of_the_doctor.py
Responsible for:
- Converting AI responses into speech
- Generating MP3 output
- Audio playback support

# gradio_app.py
Responsible for:
- Building the user interface
- Connecting all modules
- Displaying outputs

### Technologies Used

# Programming Language
- Python

# AI Models
- Llama 4 Scout Vision
- Whisper Large v3

# Libraries
- Gradio
- gTTS
- Groq SDK
- Pillow
- Python-dotenv

### Prerequisites
Before running the project, make sure you have:
- Python 3.10+
- Groq API Key
- Internet Connection

### Installation

# Step 1: Clone Repository
```bash
git clone https://github.com/ds-gupta18/VoiceSight-AI---Medical-Assistant.git
```

# Step 2: Move into Project Folder
```bash
cd VoiceSight-AI---Medical-Assistant
```

# Step 3: Create Virtual Environment
Windows:
```bash
python -m venv .venv
```
Activate:

```bash
.venv\Scripts\activate
```

# Step 4: Install Dependencies
```bash
pip install -r requirements.txt
```

# Step 5: Add API Key
Create a file named:
```text
.env
```

Add:
```env
GROQ_API_KEY=your_api_key_here
```

# Step 6: Run Application
```bash
python gradio_app.py
```

### User Interface
The interface provides:

# Inputs
- Microphone Input
- Medical Image Upload

# Outputs
- Speech-to-Text Result
- Doctor's Response
- Doctor Voice Output

### Example Use Case

# User Input
Image: Acne affected skin

Voice Question:
```text
Doctor, what are these red spots on my face?
```

# AI Response
```text
Based on the image, the condition appears to be acne vulgaris.
Maintaining proper skincare and consulting a dermatologist is recommended.
```

# Voice Output
The response is automatically converted into speech and played back.

# Security Note
The following files are intentionally excluded from GitHub:
```text
.env
.venv/
*.mp3
*.wav
__pycache__/
```
This prevents accidental exposure of API keys and generated files.

---

## 🚀 Deployment on AWS EC2 (Linux)

This guide walks you through deploying **VoiceSight AI** on an AWS EC2 instance running Ubuntu Linux, making it publicly accessible for demo and testing purposes.

### 1. Launching the EC2 Instance

1. **Choose an AMI**: Select **Ubuntu Server 24.04 LTS** or **Ubuntu Server 22.04 LTS** (64-bit x86).
2. **Instance Type**: 
   - Since the AI models (Whisper-large-v3 and Llama-4-Scout) are hosted and queried via the **Groq Cloud API**, the EC2 instance does not require heavy GPU hardware.
   - A **t3.micro** (free tier eligible) or **t3.small** instance is perfectly suitable.
3. **Configure Security Group (Inbound Rules)**:
   - Allow **SSH** (Port 22) from your IP.
   - Allow **Custom TCP** (Port 7860) from Anywhere (`0.0.0.0/0`) to access the Gradio web interface.
   - *(Optional)* Allow HTTP (Port 80) and HTTPS (Port 443) if setting up Nginx.

---

### 2. Connect and Install System Dependencies

Connect to your EC2 instance via SSH:
```bash
ssh -i "your-key-pair.pem" ubuntu@your-ec2-public-dns
```

Update system packages and install python, pip, git, and required audio/media handling system packages:
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install python3-pip python3-venv git ffmpeg portaudio19-dev -y
```
> [!NOTE]
> `portaudio19-dev` is required for building Python sound libraries like `PyAudio`, and `ffmpeg` is necessary for gTTS and Whisper audio file processing.

---

### 3. Clone and Setup the Project

Clone the repository and enter the directory:
```bash
git clone https://github.com/NAVIN-TG/ml-project.git
cd ml-project
```

Create and activate a virtual environment:
```bash
python3 -m venv .venv
source .venv/bin/activate
```

Upgrade pip and install all Python requirements:
```bash
pip install --upgrade pip
pip install -r requirements.txt
```

Configure your environment variables:
```bash
echo "GROQ_API_KEY=your_groq_api_key_here" > .env
```

---

### 4. Running the Application Publicly

By default, Gradio runs on `127.0.0.1:7860`, which is only accessible locally. To bind the app to the EC2 public interface, run it with host `0.0.0.0`.

#### Option A: Direct Launch
In [gradio_app.py](file:///C:/Users/navin/.gemini/antigravity-ide/scratch/ml-project/gradio_app.py), update the launch call to:
```python
iface.launch(server_name="0.0.0.0", server_port=7860, debug=True, share=False)
```
Then run the app:
```bash
python gradio_app.py
```

#### Option B: Port Forwarding / SSH Tunneling
If you prefer not to modify the code or open public ports, you can run the app locally on EC2 (`127.0.0.1:7860`) and set up an SSH tunnel from your local machine:
```bash
ssh -N -L 7860:127.0.0.1:7860 -i "your-key-pair.pem" ubuntu@your-ec2-public-dns
```
Then open `http://localhost:7860` in your local web browser.

---

### 5. Running the Application Persistently in the Background

When you close your SSH terminal, the application will terminate. To keep it running persistently, use one of the following methods:

#### Method A: Using `nohup`
```bash
nohup python gradio_app.py > app.log 2>&1 &
```
*To stop the background process later:*
```bash
kill $(pgrep -f gradio_app.py)
```

#### Method B: Using `tmux`
1. Start a new tmux session:
   ```bash
   tmux new -s voicesight
   ```
2. Activate environment and run the app:
   ```bash
   source .venv/bin/activate
   python gradio_app.py
   ```
3. Detach from session by pressing `Ctrl + B`, then `D`.
4. Re-attach to check on the application:
   ```bash
   tmux attach -t voicesight
   ```

#### Method C: Systemd Service (Production Recommended)
Create a systemd service file:
```bash
sudo nano /etc/systemd/system/voicesight.service
```
Add the following configuration (replace `/home/ubuntu/ml-project` with your actual project path):
```ini
[Unit]
Description=VoiceSight AI Gradio Application
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/ml-project
ExecStart=/home/ubuntu/ml-project/.venv/bin/python /home/ubuntu/ml-project/gradio_app.py
Restart=always

[Install]
WantedBy=multi-user.target
```
Enable and start the service:
```bash
sudo systemctl daemon-reload
sudo systemctl enable voicesight
sudo systemctl start voicesight
```
Check the status of your app:
```bash
sudo systemctl status voicesight
```

