<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For My Asawa 🩷</title>

<style>
body {
  margin: 0;
  font-family: 'Segoe UI', sans-serif;
  background: linear-gradient(135deg, #ffc2d1, #ffe6f0);
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
  text-align: center;
  overflow: hidden;
}

.container {
  position: relative;
  z-index: 2;
  background: white;
  padding: 30px;
  border-radius: 20px;
  box-shadow: 0 15px 40px rgba(0,0,0,0.15);
  width: 90%;
  max-width: 420px;
  animation: fadeIn 0.8s ease;
}

h1, h2, p {
  color: #e60073;
}

button {
  background-color: #ff4d88;
  color: white;
  border: none;
  padding: 10px 20px;
  margin: 8px;
  border-radius: 25px;
  cursor: pointer;
  font-size: 15px;
  transition: 0.3s ease;
}

button:hover {
  background-color: #e6005c;
  transform: scale(1.08);
}

.hidden { display: none; }

/* Tulip Design */
.tulips {
  position: absolute;
  bottom: 0;
  width: 100%;
  display: flex;
  justify-content: space-around;
  animation: float 3s ease-in-out infinite alternate;
  pointer-events: none;
  z-index: 0;
}

.tulip {
  font-size: 40px;
}

@keyframes float {
  from { transform: translateY(0px); }
  to { transform: translateY(-10px); }
}

@keyframes fadeIn {
  from {opacity: 0; transform: translateY(10px);}
  to {opacity: 1; transform: translateY(0);}
}
</style>
</head>

<body>

<div class="container">

<!-- FIRST PAGE -->
<div id="page1">
  <h1>Happy Valentine’s Day, Asawa Ko! 🩷</h1>
  <h2>I have a message for you. Do you want to read it now?</h2>
  <button onclick="yesClick()">Yes</button>
  <button onclick="noClick()">No</button>
</div>

<!-- YES PATH -->
<div id="yes1" class="hidden">
  <h2>Yehey! Are you sure about that, asawa? 😏</h2>
  <button onclick="showMessage()">Yes</button>
  <button onclick="showMessage()">No</button>
</div>

<!-- NO PATH -->
<div id="no1" class="hidden">
  <h2>Aww… that’s so sad 🥺</h2>
  <h2>Are you sure?</h2>
  <button onclick="showMessage()">Yes</button>
  <button onclick="page1()">No</button>
</div>

<!-- FINAL MESSAGE -->
<div id="message" class="hidden">
  <h1>Happy Valentine’s Day, Asawa Ko! 🩷</h1>
  <p>
    Thank you for being my best friend, my safe place, and my favorite person in the world.
    I may not always say it perfectly, but I love you more than words can explain.
  </p>
  <p>
    I am always grateful for you and so proud of you—like, super proud.
    Thank you so much for everything.
  </p>
  <p>
    I love you, asawa ko!!! 🩷
  </p>
</div>

</div>

<!-- Tulips at Bottom -->
<div class="tulips">
  <div class="tulip">🌷</div>
  <div class="tulip">🌷</div>
  <div class="tulip">🌷</div>
  <div class="tulip">🌷</div>
</div>

<script>
function yesClick() {
  document.getElementById("page1").classList.add("hidden");
  document.getElementById("yes1").classList.remove("hidden");
}

function noClick() {
  document.getElementById("page1").classList.add("hidden");
  document.getElementById("no1").classList.remove("hidden");
}

function page1() {
  document.getElementById("no1").classList.add("hidden");
  document.getElementById("page1").classList.remove("hidden");
}

function showMessage() {
  document.getElementById("yes1").classList.add("hidden");
  document.getElementById("no1").classList.add("hidden");
  document.getElementById("message").classList.remove("hidden");
}
</script>

</body>
</html>
