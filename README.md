# Voice_Based_Personal_Assistant_using_GPT-2
This project demonstrates the development of a Voice-Based Personal Assistant powered by Natural Language Processing (NLP) and Speech Technologies. The assistant captures user voice input, processes it using a pre-trained GPT-2 model, and responds both in text and synthesized speech.

It showcases the integration of:

Speech Recognition

Text Generation (Transformers)

Text-to-Speech (TTS)

🎯 Key Features

🎤 Voice Input using SpeechRecognition

🤖 AI Response Generation using GPT-2 (Hugging Face Transformers)

🔊 Text-to-Speech Output using Google TTS (gTTS)

⚡ Real-time interaction loop

🧩 Modular and extensible design

🏗️ Tech Stack

Component	Technology Used

NLP Model	GPT-2 (transformers)

Speech Recognition	speech_recognition

Text-to-Speech	gTTS

Backend Logic	Python

Deep Learning	PyTorch

⚙️ How It Works

🎙️ User speaks into the microphone

📝 Speech is converted into text

🧠 GPT-2 processes the text and generates a response

🔊 Response is converted into speech

▶️ Audio is played back to the user

🧪 Code Workflow
# Load Model
tokenizer = GPT2Tokenizer.from_pretrained("gpt2")
model = GPT2LMHeadModel.from_pretrained("gpt2")

# Speech Input
recognizer = sr.Recognizer()

# Generate Response
output_ids = model.generate(...)

# Convert to Speech
speak(response)

This project highlights:

Practical implementation of end-to-end AI pipelines

Combining NLP + Speech Processing

Working with pre-trained transformer models

Real-world application of AI assistants
