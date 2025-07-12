<!DOCTYPE html>
<html lang="bn">
<head>
  <meta charset="UTF-8" />
  <title>🍎 আপেল অফ ফর্চুন সিগন্যাল ভিউয়ার</title>
  <style>
    body {
      background: #111;
      color: white;
      font-family: 'SolaimanLipi', Arial, sans-serif;
      text-align: center;
      padding: 20px;
    }
    .grid {
      display: grid;
      grid-template-columns: repeat(5, 60px);
      gap: 10px;
      justify-content: center;
      margin-top: 20px;
    }
    .cell {
      width: 60px;
      height: 60px;
      line-height: 60px;
      border-radius: 10px;
      font-size: 28px;
      background-color: #333;
      user-select: none;
    }
    .apple {
      background-color: green;
    }
    .bomb {
      background-color: red;
    }
    .sure {
      border: 3px solid gold;
    }
    button {
      margin-top: 25px;
      padding: 12px 25px;
      background: #28a745;
      color: white;
      font-size: 18px;
      border: none;
      border-radius: 8px;
      cursor: pointer;
    }
    button:active {
      background: #1e7e34;
    }
    h1 {
      font-weight: 700;
      margin-bottom: 10px;
    }
    p {
      font-size: 18px;
      margin-top: 0;
    }
  </style>
</head>
<body>
  <h1>🍎 আপেল অফ ফর্চুন সিগন্যাল ভিউয়ার</h1>
  <p>নিচের বাটনে টিপ দিন, সিওর সট ঘর দেখুন আর ইনকাম শুরু করুন!</p>

  <div class="grid" id="grid"></div>

  <button onclick="reveal()">🔍 সিগন্যাল দেখাও</button>

  <script>
    const grid = document.getElementById('grid');
    // ৫০ ঘরের জন্য সিম্পল ডাটা (১ = আপেল, ০ = বোমা)
    let data = Array.from({ length: 50 }, () => Math.random() > 0.3 ? 1 : 0);

    function draw() {
      grid.innerHTML = '';
      data.forEach((v, i) => {
        const cell = document.createElement('div');
        cell.className = 'cell ' + (v ? 'apple' : 'bomb');
        cell.innerText = v ? '🍎' : '💣';
        grid.appendChild(cell);
      });
    }

    function reveal() {
      document.querySelectorAll('.cell').forEach((cell, i) => {
        if (data[i] === 1 && i % 5 === 2) {
          cell.classList.add('sure');
        }
      });
    }

    draw();
  </script>
</body>
</html>