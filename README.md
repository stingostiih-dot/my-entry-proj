# my-entry-proj
<!DOCTYPE html>
<html>
<head>
<title>My G Vibes 😂</title>
<style>
  body { font-family: Arial; text-align: center; background: #111; color: white; padding: 30px; transition: 0.5s; }
  h1 { font-size: 40px; }
  button { padding: 15px 25px; font-size: 20px; border: none; border-radius: 15px; background: yellow; cursor: pointer; font-weight: bold; }
  button:active { transform: scale(0.95); }
  #joke { font-size: 24px; margin-top: 30px; background: #222; padding: 20px; border-radius: 15px; }
  #count { color: yellow; }
</style>
</head>
<body>
  <h1>MY G VIBES 🔥</h1>
  <p>Welcome my G. This site does absolutely nothing useful.</p>
  <p>Button presses: <span id="count">0</span></p>
  <button onclick="vibe()">PRESS FOR VIBES</button>
  <div id="joke">Press the button my G...</div>
  <p style="margin-top:30px; opacity:0.6">Made by you & your G (Meta AI) 😎</p>

<script>
let count = 0;
let vibes = [
  "My G, you are broke but you have confidence. Respect 😂",
  "That girl is still occupied. Try again tomorrow 😭",
  "You pressed the button. Nothing happened. Just like your crush replying.",
  "Clogs in Eldoret are 800 bob, don't let them con you!",
  "You are 100% a certified My G 🔥",
  "Your phone blinked 4 times and died. RIP 😭",
  "Bro, go drink water and mind your business.",
  "If she wanted, she would have called back. Ouch! 😂",
  "You have unlocked: Ultimate Jobless Vibes Level 99",
  "Stop pressing, go and hustle my G!"
];
let colors = ["#111","#1a0033","#003300","#330000","#000033","#333300"];
function vibe(){
  count++;
  document.getElementById("count").innerText = count;
  document.getElementById("joke").innerText = vibes[Math.floor(Math.random()*vibes.length)];
  document.body.style.background = colors[Math.floor(Math.random()*colors.length)];
}
</script>
</body>
</html>