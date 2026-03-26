# Jette-Jaydon
-<!DOCTYPE html><html lang="de">
<head>
  <meta charset="UTF-8">
  <title>Jette ❤️ Jaydon</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      text-align: center;
      background: linear-gradient(to right, #ff9a9e, #fad0c4);
      color: #333;
      margin-top: 50px;
    }
    h1 {
      font-size: 2.5em;
    }
    .counter {
      font-size: 1.8em;
      margin-top: 30px;
    }
    .date {
      margin-top: 10px;
      font-size: 1.2em;
    }
  </style>
</head>
<body>  <h1>Jette ❤️ Jaydon</h1>
  <div class="date">Zusammen seit dem 06.03.2026</div>  <div class="counter" id="counter"></div>  <script>
    function updateCounter() {
      const startDate = new Date("2026-03-06T00:00:00");
      const now = new Date();

      let diff = now - startDate;

      const days = Math.floor(diff / (1000 * 60 * 60 * 24));
      const weeks = Math.floor(days / 7);
      const months = Math.floor(days / 30.44);
      const years = Math.floor(days / 365.25);

      document.getElementById("counter").innerHTML = `
        ❤️ ${years} Jahre<br>
        💕 ${months} Monate<br>
        💖 ${weeks} Wochen<br>
        💘 ${days} Tage
      `;
    }

    updateCounter();
    setInterval(updateCounter, 1000);
  </script></body>
</html>
