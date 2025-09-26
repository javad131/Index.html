# Index.html
<!DOCTYPE html>
<html lang="fa">
<head>
  <meta charset="UTF-8">
  <title>تولید امضا دیجیتال | JM</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <link href="https://fonts.googleapis.com/css2?family=Pacifico&family=Roboto:wght@400;700&display=swap" rel="stylesheet">
  <style>
    body {
      margin: 0;
      font-family: 'Roboto', sans-serif;
      background-color: #F4F6F8;
      color: #212121;
    }
    header {
      background-color: #ffffff;
      padding: 15px 30px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      box-shadow: 0 2px 4px rgba(0,0,0,0.1);
    }
    .logo {
      font-weight: bold;
      font-size: 20px;
      color: #1A237E;
    }
    nav a {
      margin-left: 20px;
      text-decoration: none;
      color: #212121;
      font-weight: 500;
    }
    .btn-signin {
      background-color: #1A237E;
      color: white;
      padding: 8px 16px;
      border-radius: 5px;
      text-decoration: none;
    }
    .hero {
      background-color: #1A237E;
      color: white;
      text-align: center;
      padding: 60px 20px;
    }
    .hero h1 {
      font-size: 28px;
      margin-bottom: 10px;
    }
    .hero p {
      font-size: 16px;
      margin-bottom: 20px;
    }
    .container {
      padding: 40px 20px;
      text-align: center;
    }
    #signature {
      font-family: 'Pacifico', cursive;
      font-size: 36px;
      margin: 20px auto;
      padding: 20px;
      border: 1px solid #ccc;
      width: 80%;
      max-width: 500px;
      background-color: #fff;
      color: black;
    }
    select, input[type="color"], button {
      margin: 10px;
      padding: 10px;
      font-size: 16px;
      border-radius: 5px;
      border: 1px solid #ccc;
    }
    button {
      background-color: #1A237E;
      color: white;
      cursor: pointer;
    }
    footer {
      background-color: #ffffff;
      text-align: center;
      padding: 20px;
      font-size: 14px;
      color: #555;
      border-top: 1px solid #ddd;
    }
    .signature {
      font-family: 'Pacifico', cursive;
      font-size: 18px;
      color: #1A237E;
    }
  </style>
</head>
<body>

  <header>
    <div class="logo">JM</div>
    <nav>
      <a href="index.html">خانه</a>
      <a href="#">ابزارها</a>
      <a href="#">تماس با ما</a>
      <a class="btn-signin" href="#">ورود</a>
    </nav>
  </header>

  <section class="hero">
    <h1>تولید امضا دیجیتال</h1>
    <p>امضای خود را به‌صورت حرفه‌ای بسازید و دانلود کنید</p>
  </section>

  <section class="container">
    <div id="signature">Javad Mojtabizadeh</div>
    <select id="fontSelect">
      <option value="'Pacifico', cursive">Pacifico</option>
      <option value="'Roboto', sans-serif">Roboto</option>
      <option value="Tahoma">Tahoma</option>
      <option value="Georgia">Georgia</option>
    </select>
    <input type="color" id="colorPicker" value="#000000">
    <button onclick="downloadSignature()">دانلود امضا</button>
  </section>

  <footer>
    <div class="signature">Javad Mojtabizadeh</div>
    <p>Digital Signature ©[43dcd9a7-70db-4a1f-b0ae-981daa162054](https://github.com/FerdiDag/laravel-boolean/tree/76bbe5bc23307df94f0abf9f43b00e47faae2d8d/resources%2Fviews%2Flayouts%2Fapp.blade.php?citationMarker=43dcd9a7-70db-4a1f-b0ae-981daa162054 "1")<!DOCTYPE html>
<html lang="fa">
<head>
  <meta charset="UTF-8">
  <title>خدمات آنلاین | JM</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&family=Pacifico&display=swap" rel="stylesheet">
  <style>
    body {
      margin: 0;
      font-family: 'Roboto', sans-serif;
      background-color: #F4F6F8;
      color: #212121;
    }
    header {
      background-color: #ffffff;
      padding: 15px 30px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      box-shadow: 0 2px 4px rgba(0,0,0,0.1);
    }
    .logo {
      font-weight: bold;
      font-size: 20px;
      color: #1A237E;
    }
    nav a {
      margin-left: 20px;
      text-decoration: none;
      color: #212121;
      font-weight: 500;
    }
    .btn-signin {
      background-color: #1A237E;
      color: white;
      padding: 8px 16px;
      border-radius: 5px;
      text-decoration: none;
    }
    .hero {
      background-color: #1A237E;
      color: white;
      text-align: center;
      padding: 60px 20px;
    }
    .hero h1 {
      font-size: 32px;
      margin-bottom: 10px;
    }
    .hero p {
      font-size: 18px;
      margin-bottom: 20px;
    }
    .hero .cta {
      background-color: white;
      color: #1A237E;
      padding: 10px 20px;
      border-radius: 5px;
      text-decoration: none;
      font-weight: bold;
    }
    .services {
      display: flex;
      justify-content: center;
      gap: 20px;
      padding: 40px 20px;
      flex-wrap: wrap;
    }
    .card {
      background-color: white;
      border: 1px solid #ddd;
      border-radius: 8px;
      padding: 20px;
      width: 280px;
      text-align: center;
      box-shadow: 0 2px 6px rgba(0,0,0,0.05);
    }
    .card h3 a {
      color: #1A237E;
      text-decoration: none;
    }
    .card p {
      font-size: 14px;
      color: #555;
    }
    footer {
      background-color: #ffffff;
      text-align: center;
      padding: 20px;
      font-size: 14px;
      color: #555;
      border-top: 1px solid #ddd;
    }
    .signature {
      font-family: 'Pacifico', cursive;
      font-size: 18px;
      color: #1A237E;
    }
  </style>
</head>
<body>

  <header>
    <div class="logo">JM</div>
    <nav>
      <a href="#">خانه</a>
      <a href="#">درباره ما</a>
      <a href="#">تماس با ما</a>
      <a class="btn-signin" href="#">ورود</a>
    </nav>
  </header>

  <section class="hero">
    <h1>خدمات آنلاین سریع، امن و حرفه‌ای</h1>
    <p>ابزارهایی برای بهره‌وری بیشتر و امنیت بالا در فضای دیجیتال</p>
    <a class="cta" href="signature.html">شروع کنید</a>
  </section>

  <section class="services">
    <div class="card">
      <h3><a href="signature.html">تولید امضا دیجیتال</a></h3>
      <p>امضای خود را به‌صورت حرفه‌ای بسازید و دانلود کنید</p>
    </div>
    <div class="card">
      <h3>فشرده‌سازی تصویر</h3>
      <p>حجم تصاویر را بدون افت کیفیت کاهش دهید</p>
    </div>
    <div class="card">
      <h3>تبدیل فرمت فایل</h3>
      <p>فایل‌های خود را به فرمت‌های مختلف تبدیل کنید</p>
    </div>
  </section>

  <footer>
    <div class="signature">Javad Mojtabizadeh</div>
    <p>Digital Signature © 2025</p>
  </footer>

</body>
</html>
