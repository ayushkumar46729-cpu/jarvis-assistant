# jarvis-assistant
My AI assistant 

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>JARVIS 1.0</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  background: #050b16;
  color: #e4f5ff;
  font-family: Arial, sans-serif;
  text-align: center;
  min-height: 100vh;
  padding: 25px 15px;
}

h1 {
  color: #39caff;
  letter-spacing: 5px;
  margin-top: 20px;
}

.subtitle {
  color: #8caabd;
  font-size: 13px;
}

.circle {
  width: 190px;
  height: 190px;
  border: 3px solid #16baff;
  border-radius: 50%;
  margin: 35px auto 20px;
  display: flex;
  justify-content: center;
  align-items: center;
  box-shadow: 0 0 25px #008cff,
              inset 0 0 25px #008cff;
  animation: pulse 2s infinite;
}

.circle span {
  font-size: 65px;
}

@keyframes pulse {
  50% {
    box-shadow: 0 0 45px #00c8ff,
                inset 0 0 35px #008cff;
  }
}

.status {
  color: #36caff;
  margin: 20px;
  min-height: 20px;
}

button {
  background: #092b42;
  color: white;
  border: 1px solid #12baff;
  border-radius: 10px;
  padding: 13px 18px;
  margin: 5px;
  font-size: 14px;
}

button:active {
  background: #087ca8;
}

.mic {
  background: #007cbb;
  border-radius: 50%;
  width: 75px;
  height: 75px;
  font-size: 28px;
  margin: 15px;
}

.chat {
  text-align: left;
  background: #0b1728;
  border: 1px solid #173a55;
  border-radius: 12px;
  padding: 15px;
  margin: 25px auto;
  max-width: 500px;
  min-height: 100px;
  max-height: 240px;
  overflow-y: auto;
}

input {
  width: 65%;
  padding: 13px;
  border-radius: 8px;
  border: 1px solid #168ec0;
  background: #101e30;
  color: white;
}

.small {
  color: #829bad;
  font-size: 12px;
}
</style>
</head>

<body>

<h1>J.A.R.V.I.S</h1>
<p class="subtitle">JUST A RATHER VERY INTELLIGENT SYSTEM</p>

<div class="circle">
  <span>◉</span>
</div>

<div class="status" id="status">
  SYSTEM READY
</div>

<p>Select your language</p>

<button onclick="setLanguage('en-IN')">
  English
</button>

<button onclick="setLanguage('hi-IN')">
  हिंदी
</button>

<br>

<button class="mic" onclick="listen()">🎙️</button>

<p class="small">Press the microphone and speak</p>

<div class="chat" id="chat">
  <b>JARVIS:</b> Hello! Systems are ready.
</div>

<input
  id="message"
  type="text"
  placeholder="Type a command..."
/>

<button onclick="sendMessage()">Send</button>

<script>

let selectedLanguage = "en-IN";

const statusText = document.getElementById("status");
const chat = document.getElementById("chat");

function setLanguage(language) {
  selectedLanguage = language;

  statusText.innerText =
    language === "hi-IN"
    ? "हिंदी भाषा चुनी गई"
    : "ENGLISH SELECTED";

  speak(
    language === "hi-IN"
    ? "हिंदी भाषा चालू हो गई है।"
    : "English language activated."
  );
}

function addMessage(sender, message) {
  const p = document.createElement("p");
  const b = document.createElement("b");

  b.textContent = sender + ": ";
  p.appendChild(b);
  p.appendChild(document.createTextNode(message));

  chat.appendChild(p);
  chat.scrollTop = chat.scrollHeight;
}

function speak(text) {
  window.speechSynthesis.cancel();

  const speech = new SpeechSynthesisUtterance(text);

  speech.lang = selectedLanguage;
  speech.rate = 0.95;
  speech.pitch = 1;

  window.speechSynthesis.speak(speech);
}

function reply(text) {
  addMessage("JARVIS", text);
  speak(text);
}

function listen() {

  const Recognition =
    window.SpeechRecognition ||
    window.webkitSpeechRecognition;

  if (!Recognition) {
    statusText.innerText =
      "Speech recognition not supported. Try Chrome.";
    return;
  }

  const recognition = new Recognition();

  recognition.lang = selectedLanguage;
  recognition.continuous = false;
  recognition.interimResults = false;

  statusText.innerText = "LISTENING...";

  recognition.onresult = function(event) {

    const userText =
      event.results[0][0].transcript;

    addMessage("YOU", userText);

    statusText.innerText = "PROCESSING...";

    processCommand(userText.toLowerCase());
  };

  recognition.onerror = function(event) {
    statusText.innerText =
      "Microphone error: " + event.error;
  };

  recognition.onend = function() {
    if (statusText.innerText === "LISTENING...") {
      statusText.innerText = "SYSTEM READY";
    }
  };

  try {
    recognition.start();
  } catch(error) {
    statusText.innerText = "Please try again.";
  }
}

function processCommand(command) {

  const hindi = selectedLanguage === "hi-IN";

  if (
    command.includes("hello") ||
    command.includes("hi") ||
    command.includes("नमस्ते") ||
    command.includes("हेलो")
  ) {
    reply(hindi
      ? "नमस्ते सर। मैं आपकी सहायता के लिए तैयार हूँ।"
      : "Hello sir. I am ready to assist you."
    );
  }

  else if (
    command.includes("your name") ||
    command.includes("तुम्हारा नाम")
  ) {
    reply(hindi
      ? "मेरा नाम जार्विस है।"
      : "My name is JARVIS."
    );
  }

  else if (
    command.includes("how are you") ||
    command.includes("कैसे हो")
  ) {
    reply(hindi
      ? "मैं बिल्कुल ठीक हूँ। आपकी सहायता के लिए तैयार हूँ।"
      : "I am functioning perfectly. Ready to assist you."
    );
  }

  else if (
    command.includes("time") ||
    command.includes("समय")
  ) {
    const time = new Date().toLocaleTimeString(
      hindi ? "hi-IN" : "en-IN",
      {hour: "2-digit", minute: "2-digit"}
    );

    reply(hindi
      ? "अभी समय है " + time
      : "The current time is " + time
    );
  }

  else if (
    command.includes("date") ||
    command.includes("तारीख")
  ) {
    const date = new Date().toLocaleDateString(
      hindi ? "hi-IN" : "en-IN",
      {day: "numeric", month: "long", year: "numeric"}
    );

    reply(hindi
      ? "आज की तारीख है " + date
      : "Today's date is " + date
    );
  }

  else if (
    command.includes("youtube") ||
    command.includes("यूट्यूब")
  ) {
    reply(hindi
      ? "यूट्यूब खोल रहा हूँ।"
      : "Opening YouTube."
    );

    window.open("https://www.youtube.com", "_blank");
  }

  else if (
    command.includes("stop") ||
    command.includes("रुको")
  ) {
    window.speechSynthesis.cancel();

    statusText.innerText = "VOICE STOPPED";
  }

  else {
    reply(hindi
      ? "माफ़ कीजिए सर, मैं अभी इस कमांड को नहीं समझ पाया।"
      : "Sorry sir, I do not understand this command yet."
    );
  }

  statusText.innerText = "SYSTEM READY";
}

function sendMessage() {

  const input = document.getElementById("message");

  const message = input.value.trim();

  if (!message) return;

  addMessage("YOU", message);

  input.value = "";

  processCommand(message.toLowerCase());
}

</script>

</body>
</html>

