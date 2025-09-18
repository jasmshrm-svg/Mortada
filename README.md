# Mortada
حلاقه رجاليه
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>كوافير مرتضى النعيمي</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #000;
            color: #fff;
            line-height: 1.6;
        }
        header {
            background: linear-gradient(rgba(0,0,0,0.7), rgba(0,0,0,0.7)), url('https://via.placeholder.com/1920x600') no-repeat center center/cover;
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 0 20px;
        }
        h1 {
            font-size: 3rem;
            margin-bottom: 20px;
            color: #FFD700; /* ذهبي */
        }
        .btn {
            padding: 15px 30px;
            background-color: #FFD700;
            color: #000;
            text-decoration: none;
            border-radius: 5px;
            font-weight: bold;
            font-size: 1.2rem;
            transition: all 0.3s ease;
        }
        .btn:hover {
            background-color: #FFC107;
            transform: scale(1.05);
        }
        section {
            padding: 60px 20px;
            text-align: center;
        }
        .services {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 30px;
            margin-top: 40px;
        }
        .service-box {
            background-color: #111;
            padding: 30px;
            border-radius: 10px;
            width: 200px;
            box-shadow: 0 5px 15px rgba(255, 215, 0, 0.3);
            transition: transform 0.3s ease;
        }
        .service-box:hover {
            transform: translateY(-10px);
        }
        .service-box h3 {
            color: #FFD700;
            margin-bottom: 15px;
        }
        footer {
            background-color: #111;
            padding: 30px;
            text-align: center;
        }
        .contact-btn {
            display: inline-block;
            margin: 10px;
            padding: 12px 25px;
            background-color: #25D366;
            color: white;
            text-decoration: none;
            border-radius: 5px;
            font-weight: bold;
        }
    </style>
</head>
<body>
    <header>
        <h1>كوافير مرتضى النعيمي</h1>
        <p>حيث تبدأ الأناقة... من القصة الأولى 💈</p>
        <a href="#booking" class="btn">احجز موعدك الآن ⏱️</a>
    </header>

    <section id="services">
        <h2>خدماتنا</h2>
        <div class="services">
            <div class="service-box">
                <h3>✂️ قص شعر</h3>
                <p>قصات عصرية تناسب كل الأذواق</p>
            </div>
            <div class="service-box">
                <h3>🧔 حلاقة لحية</h3>
                <p>تشذيب وتصميم اللحية بدقة</p>
            </div>
            <div class="service-box">
                <h3>🎨 صبغ</h3>
                <p>ألوان حديثة وعصرية</p>
            </div>
            <div class="service-box">
                <h3>💨 تسريحات</h3>
                <p>تسريحات مميزة لكل المناسبات</p>
            </div>
            <div class="service-box">
                <h3>🧴 العناية باللحية</h3>
                <p>منتجات خاصة للعناية الفائقة</p>
            </div>
        </div>
    </section>

    <section id="booking">
        <h2>احجز موعدك</h2>
        <form style="max-width: 500px; margin: 40px auto; background: #111; padding: 30px; border-radius: 10px;">
            <input type="text" placeholder="اسمك" style="width: 100%; padding: 12px; margin: 10px 0; background: #222; border: 1px solid #444; color: white; border-radius: 5px;" required><br>
            <input type="tel" placeholder="رقم الجوال" value="+964" style="width: 100%; padding: 12px; margin: 10px 0; background: #222; border: 1px solid #444; color: white; border-radius: 5px;" required><br>
            <input type="date" style="width: 100%; padding: 12px; margin: 10px 0; background: #222; border: 1px solid #444; color: white; border-radius: 5px;" required><br>
            <input type="time" style="width: 100%; padding: 12px; margin: 10px 0; background: #222; border: 1px solid #444; color: white; border-radius: 5px;" required><br>
            <select style="width: 100%; padding: 12px; margin: 10px 0; background: #222; border: 1px solid #444; color: white; border-radius: 5px;" required>
                <option value="">اختر الخدمة</option>
                <option>قص شعر</option>
                <option>حلاقة لحية</option>
                <option>صبغ</option>
                <option>تسريحات</option>
                <option>العناية باللحية</option>
            </select><br>
            <button type="submit" class="btn" style="border: none; cursor: pointer;">أرسل الطلب</button>
        </form>
    </section>

    <section id="contact">
        <h2>اتصل بنا</h2>
        <p>نهاية شارع البراري، مقابيل، مدرسة الإبراهيمية</p>
        <div style="margin: 30px auto; max-width: 90%;">
            <!-- خريطة وهمية -->
            <img src="https://via.placeholder.com/800x300?text=خريطة+الموقع" alt="خريطة الموقع" style="width: 100%; border-radius: 10px;">
        </div>
        <a href="https://wa.me/9647876147333" class="contact-btn">راسلنا على واتساب 📲</a>
        <p>أو اتصل مباشرة: <a href="tel:+9647876147333" style="color: #FFD700; text-decoration: none;">+964 787 614 7333</a></p>
    </section>

    <footer>
        <p>جميع الحقوق محفوظة © 2025 كوافير مرتضى النعيمي 💈</p>
    </footer>
</body>
</html>
