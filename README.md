# Cocoon
Tẩy tế bào chết
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Cocoon Cà Phê Đắk Lắk</title>

  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #f6f1eb;
      color: #333;
    }

    header {
      background: #5c3d2e;
      color: white;
      padding: 20px;
      text-align: center;
    }

    header h1 {
      margin: 0;
    }

    .hero img {
      width: 100%;
      height: auto;
    }

    .container {
      padding: 20px;
      max-width: 900px;
      margin: auto;
    }

    h2 {
      color: #5c3d2e;
    }

    .grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 15px;
    }

    .box {
      background: white;
      padding: 15px;
      border-radius: 10px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    }

    .product-img {
      width: 100%;
      border-radius: 10px;
    }

    button {
      width: 100%;
      padding: 15px;
      background: #8b5e3c;
      color: white;
      border: none;
      border-radius: 10px;
      font-size: 16px;
      margin-top: 20px;
    }

    footer {
      text-align: center;
      padding: 15px;
      color: gray;
      font-size: 14px;
    }

    @media(max-width: 600px) {
      .grid {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>

<body>

<header>
  <h1>Cocoon Cà Phê Đắk Lắk</h1>
  <p>Tẩy tế bào chết từ thiên nhiên</p>
</header>

<div class="hero">
  <img src="https://images.unsplash.com/photo-1600180758890-6b94519a8ba6">
</div>

<div class="container">

  <h2>🧴 Giới thiệu sản phẩm</h2>
  <p>
    Tẩy tế bào chết Cocoon cà phê Đắk Lắk là sản phẩm chăm sóc da có nguồn gốc từ thiên nhiên,
    giúp loại bỏ tế bào chết và mang lại làn da mịn màng hơn.
  </p>

  <img class="product-img" src="https://product.hstatic.net/1000406063/product/cocoon-ca-phe-dak-lak_2f6e5e5d9b9a4b8f8d8c1b4bfc2f7f55.jpg">

  <h2>✨ Công dụng chính</h2>
  <div class="grid">
    <div class="box">✔ Làm sạch tế bào chết</div>
    <div class="box">✔ Giúp da mềm mịn</div>
    <div class="box">✔ Dưỡng ẩm từ bơ cacao</div>
    <div class="box">✔ Hương cà phê dễ chịu</div>
  </div>

  <h2>🌿 Thành phần nổi bật</h2>
  <div class="grid">
    <div class="box">☕ Cà phê Đắk Lắk</div>
    <div class="box">🥑 Bơ cacao</div>
  </div>

  <h2>🤔 Đánh giá</h2>
  <p>
    Đây là sản phẩm phù hợp với những người muốn tẩy tế bào chết nhẹ nhàng.
    Hiệu quả có thể thấy sau một thời gian sử dụng đều đặn.
  </p>

  <button onclick="window.location.href='https://shopee.vn'">
    Xem sản phẩm
  </button>

</div>

<footer>
  © 2026 - Website giới thiệu sản phẩm Cocoon
</footer>

</body>
</html>
