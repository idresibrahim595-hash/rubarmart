<!DOCTYPE html>
<html lang="ku">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>روبار مارت - نرخێن کەلەپۆرا</title>
  <style>
    body {
      font-family: system-ui, -apple-system, sans-serif;
      background-color: #000000;
      color: #ffffff;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      margin: 0;
      padding: 16px;
      box-sizing: border-box;
      direction: rtl;
    }
    .card {
      background-color: #121212;
      padding: 24px;
      border-radius: 12px;
      width: 100%;
      max-width: 400px;
      text-align: center;
      box-shadow: 0 4px 20px rgba(0,0,0,0.8);
      border: 1px solid #222;
    }
    h1 { margin-top: 0; color: #00b4d8; font-size: 1.8rem; }
    p { color: #cccccc; font-size: 0.95rem; line-height: 1.5; }
    input {
      width: 100%;
      padding: 12px;
      margin: 16px 0;
      border-radius: 6px;
      border: 1px solid #333;
      background-color: #1e1e1e;
      color: #fff;
      font-size: 1.2rem;
      text-align: center;
      box-sizing: border-box;
    }
    button {
      width: 100%;
      padding: 12px;
      border-radius: 6px;
      border: none;
      background-color: #ff7b00;
      color: #fff;
      font-size: 1.1rem;
      font-weight: bold;
      cursor: pointer;
    }
    .hidden { display: none; }
    .price-item {
      display: flex;
      justify-content: space-between;
      padding: 12px 0;
      border-bottom: 1px solid #222;
      font-size: 1.05rem;
    }
    .error { color: #ff4d4d; font-size: 0.9rem; margin-top: 8px; }
  </style>
</head>
<body>

  <div class="card">
    <!-- LOCK SCREEN -->
    <div id="lock-screen">
      <h1>روبار مارت</h1>
      <p>کۆدا 3 ژمارەیی یا ل ناڤ مارکێتێ هاتیا هەلاویستن بنڤێسە بۆ دیتنا نرخێن کەلەپۆرا:</p>
      <input type="number" id="passcode" placeholder="کۆدی بنڤێسە (m.g. 123)">
      <button onclick="unlockPrices()">ببینە</button>
      <p id="error-msg" class="error hidden">کۆد خەلەتە! ژکەرەما خۆ سحکە تابلۆیا ناڤ مارکێتێ.</p>
    </div>

    <!-- PRICE LIST -->
    <div id="price-screen" class="hidden">
      <h1>لیستا نرخێن کەلەپۆرا</h1>
      <div class="price-item"><span>تشتێ 1</span> <span>1,500 IQD</span></div>
      <div class="price-item"><span>تشتێ 2</span> <span>3,000 IQD</span></div>
      <div class="price-item"><span>تشتێ 3</span> <span>4,250 IQD</span></div>
    </div>
  </div>

  <script>
    const STORE_CODE = "123";

    function unlockPrices() {
      const userEntry = document.getElementById('passcode').value;
      const errorMsg = document.getElementById('error-msg');

      if (userEntry === STORE_CODE) {
        document.getElementById('lock-screen').classList.add('hidden');
        document.getElementById('price-screen').classList.remove('hidden');
      } else {
        errorMsg.classList.remove('hidden');
      }
    }
  </script>

</body>
</html>
