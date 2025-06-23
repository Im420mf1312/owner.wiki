<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Legends of Terra</title>
  <link rel="stylesheet" href="styles.css" />
</head>
<body>
  <header class="hero">
    <div class="overlay">
      <h1>Legends of Terra</h1>
      <p>Ein episches Abenteuer erwartet dich</p>
      <button onclick="startGame()">Spiel starten</button>
    </div>
  </header>

  <section class="info">
    <h2>Features</h2>
    <ul>
      <li>🌍 Riesige offene Welt</li>
      <li>⚔️ 13 einzigartige Charaktere
body {
  margin: 0;
  font-family: 'Segoe UI', sans-serif;
  color: #fff;
  background: #000;
}

.hero {
  background: url('https://images.unsplash.com/photo-1608387068313-7246c51cc0c9?auto=format&fit=crop&w=1920&q=80') no-repeat center center/cover;
  height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
}

.overlay {
  text-align: center;
  background-color: rgba(0,0,0,0.6);
  padding: 3rem;
  border-radius: 20px;
}

.overlay h1 {
  font-size: 3rem;
  margin-bottom: 1rem;
}

.overlay p {
  font-size: 1.2rem;
  margin-bottom: 2rem;
}

.overlay button {
  padding: 1rem 2rem;
  font-size: 1.1rem;
  background-color: #00ccff;
  border: none;
  border-radius: 8px;
  color: #000;
  cursor: pointer;
  transition: background 0.3s;
}

.overlay button:hover {
  background-color: #00aacc;
}

section.info {
  padding: 4rem 2rem;
  background-color: #111;
  text-align: center;
}

section.info h2 {
  font-size: 2rem;
  margin-bottom: 1rem;
}

section.info ul {
  list-style: none;
  padding: 0;
}

section.info li {
  margin: 0.5rem 0;
  font-size: 1.1rem;
}
function startGame() {
  alert("Spiel wird gestartet... 🚀");
  // Hier könnte z. B. ein Redirect zu einer WebGL-Build-Szene folgen
}
