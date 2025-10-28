<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <title>おみくじ</title>
  <style>
    body {
      font-family: "メイリオ", sans-serif;
      text-align: center;
      margin-top: 100px;
    }
    #result {
      font-size: 1.5em;
      margin-bottom: 20px;
    }
    button {
      font-size: 1.2em;
      padding: 10px 20px;
      background-color: #5ea0f0;
      color: white;
      border: none;
      border-radius: 8px;
      cursor: pointer;
    }
    button:hover {
      background-color: #3b82f6;
    }
  </style>
</head>
<body>
  <div id="result">あなたの今日の運勢は・・・？</div>
  <button onclick="omikuji()">もう一度</button>

  <script>
    function omikuji() {
      const fortunes = ["大吉", "中吉", "小吉", "吉", "末吉", "凶"];
      const result = fortunes[Math.floor(Math.random() * fortunes.length)];
      document.getElementById("result").textContent =
        "あなたの今日の運勢は " + result + " です。";
    }
  </script>
</body>
</html>　




