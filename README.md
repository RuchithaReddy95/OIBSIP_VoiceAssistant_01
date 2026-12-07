# Voice Assistant using Python

A simple Python-based voice assistant that recognizes spoken commands and performs basic tasks such as opening websites, playing songs through YouTube search, telling the current time, and converting speech to text.

## Features

- Speech recognition using your microphone
- Text-to-speech responses
- Open Google and YouTube
- Search and play songs through YouTube
- Tell the current time
- Stop the assistant using voice commands

## Technologies Used

- Python
- SpeechRecognition
- pyttsx3
- datetime
- webbrowser

## Installation

1. Clone this repository:

   ```bash
   git clone https://github.com/RuchithaReddy95/OIBSIP_VoiceAssistant_01.git
   ```

2. Navigate into the project folder:

   ```bash
   cd OIBSIP_VoiceAssistant_01
   ```

3. Install the required libraries:

   ```bash
   pip install SpeechRecognition pyttsx3
   ```

4. Run the application:

   ```bash
   python voice_assistant.py
   ```

**Note:** Microphone access and the appropriate audio dependencies are required. PyAudio installation may need additional setup depending on your operating system.

## Available Commands

| Voice Command         | Action                           |
|---                    |                               ---|
| Open Google           | Opens Google                     |
| Open YouTube          | Opens YouTube                    |
| Play [song name]      | Searches for the song on YouTube |
| What is the time?     | Announces the current time       |
| Stop / Exit / Goodbye | Stops the assistant              |

## How It Works

1. Initializes the text-to-speech engine.
2. Listens for voice input through the microphone.
3. Converts speech into text.
4. Identifies the requested command.
5. Performs the corresponding action.
6. Continues listening until a stop command is received.

## Author

**Ruchitha**
