<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <title>KVARDEN</title>

  <!-- Иконки -->
  <link
    rel="stylesheet"
    href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css"
  />

  <link rel="stylesheet" href="style.css">
</head>
<body>

  <div class="card">
    <h1>KVARDEN</h1>
    <p>Офіційні канали</p>

    <a href="https://www.youtube.com/@kvarden_rd" target="_blank" class="btn youtube">
      <i class="fa-brands fa-youtube"></i> YouTube
    </a>

    <a href="https://t.me/KvRediska" target="_blank" class="btn telegram">
      <i class="fa-brands fa-telegram"></i> Telegram
    </a>

    <a href="https://discord.gg/dJBJCzcr" target="_blank" class="btn discord">
      <i class="fa-brands fa-discord"></i> Discord
    </a>

    <a href="https://www.twitch.tv/kvarden_rediska" target="_blank" class="btn twitch">
      <i class="fa-brands fa-twitch"></i> Twitch
    </a>

    <a href="https://www.instagram.com/denchik_denchik06/" target="_blank" class="btn instagram">
      <i class="fa-brands fa-instagram"></i> Instagram
    </a>
  </div>

</body>
</html>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  height: 100vh;
  background: radial-gradient(circle at top, #1e293b, #020617);
  font-family: Arial, sans-serif;
  display: flex;
  justify-content: center;
  align-items: center;
  color: white;
}

.card {
  background: rgba(15, 23, 42, 0.9);
  padding: 40px;
  border-radius: 20px;
  text-align: center;
  width: 320px;
  box-shadow: 0 0 40px rgba(56, 189, 248, 0.2);
}

h1 {
  margin: 0;
  font-size: 42px;
  letter-spacing: 4px;
  text-shadow: 0 0 10px #38bdf8;
}

p {
  margin: 10px 0 30px;
  color: #94a3b8;
}

.btn {
  display: flex;
  align-items: center;
  gap: 12px;
  margin: 12px 0;
  padding: 14px;
  border-radius: 12px;
  text-decoration: none;
  color: white;
  font-weight: bold;
  transition: transform 0.2s, box-shadow 0.2s;
}

.btn i {
  font-size: 20px;
}

.btn:hover {
  transform: scale(1.05);
  box-shadow: 0 0 15px currentColor;
}

/* Цвета */
.youtube { background: #ff0000; }
.telegram { background: #229ED9; }
.discord { background: #5865F2; }
.twitch { background: #9146FF; }
.instagram {
  background: linear-gradient(45deg, #f58529, #dd2a7b, #8134af);
}
