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
- webrtcvad
- sounddevice
- vosk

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
├── requirements.txt
├── .gitignore
└── README.MD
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

## Usage

### Modes

| Script | What it does |
|---|---|
| `translation_mode.py` | Recognizes English speech with Picovoice Leopard, translates it to Spanish with the Google Translate API, and shows the Spanish text on the OLED. |
| `caption_mode.py` | Recognizes English speech with Picovoice Leopard and shows it as captions on the OLED (no translation). |
| `vosk_mode.py` | Recognizes German speech offline with Vosk, then translates it to English with the Google Translate API (requires internet for the translation step). |

All three modes expect an SH1106 OLED display connected over I2C.

### Install

```bash
pip install -r requirements.txt
```

### API keys

Replace the placeholders in the configuration section at the top of each script:

- `translation_mode.py`: `YOUR_LEOPARD_ACCESS_KEY` and `YOUR_GOOGLE_API_KEY`
- `caption_mode.py`: `YOUR_LEOPARD_ACCESS_KEY`
- `vosk_mode.py`: `YOUR_GOOGLE_API_KEY`

### Vosk German model (vosk_mode.py only)

Download a German model from https://alphacephei.com/vosk/models, unzip it, and set `MODEL_PATH` in the `Config` class of `vosk_mode.py` to the model folder (it is set to `"path/to/vosk-model-de"` by default).

### Run

```bash
python translation_mode.py   # English → Spanish
python caption_mode.py       # English captions
python vosk_mode.py          # German → English
```

Press `Ctrl+C` to stop. `translation_mode.py` and `caption_mode.py` export the session to a text file on exit.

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

