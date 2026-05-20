import speech_recognition as sr
import pyttsx3
import datetime
import webbrowser

engine = pyttsx3.init()
engine.setProperty("rate", 170)

def speak(text):
    engine.say(text)
    engine.runAndWait()

def listen():
    r = sr.Recognizer()
    with sr.Microphone() as source:
        print("Listening...")
        r.adjust_for_ambient_noise(source)
        audio = r.listen(source)

    try:
        command = r.recognize_google(audio)
        print("You said:", command)
        return command.lower()
    except:
        speak("Sorry, I did not understand")
        return ""

speak("Hello boss, I am Jarvis")

while True:   
    cmd = listen()

    if "time" in cmd:
        time = datetime.datetime.now().strftime("%H:%M")
        speak("Current time is " + time)

    elif "open google" in cmd:
        webbrowser.open("https://google.com")
        speak("Opening Google")

    elif "exit" in cmd or "bye" in cmd:
        speak("Goodbye boss")
        break
