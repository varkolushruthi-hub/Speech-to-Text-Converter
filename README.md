# 🎙️ Speech-to-Text Converter

Speech-to-Text Converter is an AI-powered voice transcription application built using **Google Gemini AI** and **Gradio**. The application allows users to record audio through their microphone and instantly convert spoken words into text.

It provides a simple and interactive interface for accurate speech transcription using Gemini's multimodal capabilities.

## 🚀 Features

### 🎤 Voice Recording

Record audio directly from your microphone.

### 📝 Speech-to-Text Conversion

Convert spoken language into readable text instantly.

### ⚡ Real-Time Processing

Fast transcription powered by Gemini AI.

### 🎯 Accurate Transcripts

Preserves punctuation and original speech content.

### 🌐 Interactive Web Interface

Easy-to-use Gradio interface for seamless interaction.

## 🛠️ Tech Stack

* Python
* Google Gemini 2.5 Flash
* Gradio

## 📂 Project Structure

```bash
Speech-to-Text-Converter/
│
├── app.py
├── requirements.txt
├── README.md
└── assets/
```

## ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/your-username/speech-to-text-converter.git
cd speech-to-text-converter
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Configure Gemini API Key

Replace:

```python
client = genai.Client(api_key="YOUR_API_KEY")
```

with your Gemini API key.

### Run Application

```bash
python app.py
```

## 🎯 How It Works

1. Record your voice using the microphone.
2. Click the **Transcribe** button.
3. The audio file is uploaded to Gemini.
4. Gemini processes the audio and generates a transcript.
5. The transcribed text is displayed in the output box.

## 🔄 Workflow

```text
User Speech
     │
     ▼
Microphone Recording
     │
     ▼
Audio Upload
     │
     ▼
Gemini AI
(Audio Processing)
     │
     ▼
Speech Recognition
     │
     ▼
Text Transcript
```

## 📋 Example

### Input

```text
Hello everyone, welcome to today's session on Artificial Intelligence.
```

### Output

```text
Hello everyone, welcome to today's session on Artificial Intelligence.
```

## 💡 Use Cases

### Students

* Convert lectures into notes
* Create study materials

### Content Creators

* Generate transcripts for videos
* Create subtitles

### Professionals

* Meeting transcription
* Voice note conversion

### General Users

* Convert voice recordings into text
* Quick note-taking

## 📈 Future Enhancements

* Multi-language transcription
* Speaker identification
* Audio file upload support
* Translation of transcripts
* Download transcript as PDF or TXT
* Real-time live transcription

## 🎓 Learning Outcomes

This project demonstrates:

* Speech Recognition
* Multimodal AI Applications
* Audio Processing
* Generative AI Integration
* Gradio Interface Development
* Human-Computer Interaction

## 🤝 Contributing

Contributions and improvements are welcome.

## 📜 License

This project is licensed under the MIT License.
