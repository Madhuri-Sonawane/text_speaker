🗣️ – Voice-Only Text-to-Speech App

A simple, interactive web application built with Flask and JavaScript that converts text input into spoken audio using the browser’s SpeechSynthesis API. Users can select male or female voice and adjust the speech speed.

Features

Input any text and hear it spoken aloud.

Choose between male and female voices.

Adjust speech speed from 0.5x to 2x.

Word highlighting as text is being spoken.

Fully responsive layout for desktop and mobile.

Works directly in modern browsers like Chrome, Edge, and Firefox.

Folder Structure
project_folder/
│
├── app.py                 # Flask application
└── templates/
     └── index.html        # Voice-only HTML interface

Installation

Clone the repository (or download the files).

Install Flask if not already installed:

pip install flask


Ensure your folder structure matches the one above.

Usage

Open terminal and navigate to the project folder.

Run the Flask app:

python app.py


Open Chrome (recommended) and go to:

http://127.0.0.1:5000/


Enter text, select voice and speed, then click Speak.

Notes

Voice availability may vary depending on your OS and browser.

The app uses client-side SpeechSynthesis, so no internet connection is needed for TTS.

For best results, use Chrome or Edge.

License

This project is open-source and free to use.
