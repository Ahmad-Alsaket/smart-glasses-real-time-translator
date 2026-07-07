# Smart Glasses Real-Time Translator

A real-time speech translation system developed as a Computer Engineering graduation project.

The system captures spoken language through a microphone, converts speech to text using speech recognition, translates the recognized text into another language, and displays the translated output on a compact OLED display mounted on smart glasses.

This project combines embedded systems, machine learning, natural language processing, and hardware integration to provide live translation assistance.

---

## Features

- 🎤 Real-time speech recognition
- 🌍 Live language translation
- 📺 OLED display for translated text
- 🍓 Raspberry Pi implementation
- 🔊 Voice Activity Detection (VAD)
- ⚡ Low-latency processing
- 🧵 Multi-threaded architecture
- 📝 Session logging and transcript export
- ⚙️ Configurable translation settings
- 💾 Translation caching
- 🔘 Optional hardware button controls
- 💡 Status LED indicators

---

## Technologies Used

### Programming

- Python

### Machine Learning & Speech Recognition

- Picovoice Leopard
- Vosk
- WebRTC Voice Activity Detection

### Hardware

- Raspberry Pi
- SH1106 OLED Display
- USB Microphone

### Libraries

- PyAudio
- NumPy
- Requests
- Pillow
- luma.oled
- threading
- queue
- logging

---

## Project Architecture

```text
Microphone
      │
      ▼
Voice Activity Detection
      │
      ▼
Speech Recognition
(Leopard / Vosk)
      │
      ▼
Translation API
(Google Translate)
      │
      ▼
OLED Display
      │
      ▼
User
```

---

## Project Structure

```text
smart-glasses-real-time-translator/
│
├── translation_mode.py
├── caption_mode.py
├── vosk_mode.py
├── config.py
├── README.md
├── requirements.txt
├── images/
└── docs/
```

---

## How It Works

1. The microphone continuously captures speech.
2. Voice Activity Detection identifies spoken segments.
3. Speech is converted into text using Leopard or Vosk.
4. The recognized text is translated using Google's Translation API.
5. The translated sentence is displayed on the OLED screen.
6. Translations are optionally saved for later review.

---

## Hardware

- Raspberry Pi
- SH1106 OLED Display
- USB Microphone
- Push Button (optional)
- Status LED (optional)

---

## Future Improvements

- Offline translation
- Whisper integration
- Additional language support
- Bluetooth audio input
- Battery optimization
- Mobile application
- Speaker identification
- AI-powered conversation summaries

---

## Skills Demonstrated
- Embedded Systems
- Python Development
- Speech Recognition
- Natural Language Processing
- API Integration
- Multithreading
- Hardware Programming
- Raspberry Pi Development
- Software Architecture
- Real-Time Systems

---

## Author

**Ahmad Alsaket**

Computer Engineering Student

German Jordanian University

