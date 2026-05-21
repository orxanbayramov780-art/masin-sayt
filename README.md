<!DOCTYPE html>
<html lang="az">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Avtomobil Hekayəsi - Timeline</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body {
            background: #0b0d14;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            font-family: 'Segoe UI', sans-serif;
        }
        .story-container {
            width: 92%;
            max-width: 430px;
        }

        /* Slayder */
        .slide-frame {
            position: relative;
            width: 100%;
            height: 240px;
            border-radius: 22px;
            overflow: hidden;
            box-shadow: 0 20px 60px rgba(0,0,0,0.7);
        }
        .slide-img {
            position: absolute;
            width: 100%; height: 100%;
            object-fit: cover;
            opacity: 0;
            transform: scale(1.15);
            transition: opacity 1.2s ease, transform 1.5s ease;
        }
        .slide-img.active {
            opacity: 1;
            transform: scale(1);
        }

        /* Proqress bar */
        .progress-track {
            width: 100%;
            height: 3px;
            background: rgba(255,255,255,0.1);
            border-radius: 3px;
            margin-top: 8px;
            overflow: hidden;
        }
        .progress-fill {
            height: 100%;
            background: linear-gradient(90deg, #ff6b00, #ffb347);
            border-radius: 3px;
            width: 0%;
            animation: fillProgress 5s linear infinite;
        }
        @keyframes fillProgress {
            0% { width: 0%; }
            100% { width: 100%; }
        }

        /* Məlumat dəyişən blok */
        .info-stage {
            margin-top: 16px;
            min-height: 200px;
        }
        .info-block {
            background: #151820;
            border: 1px solid #2a2d3a;
            border-radius: 18px;
            padding: 20px;
            display: none;
            animation: fadeSlideIn 0.7s ease;
        }
        .info-block.active {
            display: block;
        }
        @keyframes fadeSlideIn {
            from { opacity: 0; transform: translateY(25px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .info-block h3 {
            font-size: 24px;
            color: #ff9d4d;
            margin-bottom: 6px;
        }
        .info-block .badge {
            display: inline-block;
            background: #ff6b0022;
            color: #ff9d4d;
            border: 1px solid #ff6b0044;
            border-radius: 20px;
            padding: 4px 14px;
            font-size: 12px;
            margin-bottom: 10px;
        }
        .info-block p {
            color: #bcc;
            font-size: 14px;
            line-height: 1.5;
            margin: 6px 0;
        }
        .info-block .highlight {
            color: #fff;
            font-weight: bold;
        }
        .contact-strip {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-top: 14px;
        }
        .contact-btn {
            padding: 10px 22px;
            background: #ff6b00;
            color: #fff;
            border-radius: 25px;
            text-decoration: none;
            font-weight: bold;
        }
    </style>
</head>
<body>
    <div class="story-container">

        <!-- Şəkillər -->
        <div class="slide-frame" id="slideFrame">
            <img class="slide-img active" src="https://images.unsplash.com/photo-1555215695-3004980ad54e?w=600" alt="Ön görünüş">
            <img class="slide-img" src="https://images.unsplash.com/photo-1503376780353-7e6692767b70?w=600" alt="Arxa görünüş">
            <img class="slide-img" src="https://images.unsplash.com/photo-1603584173870-7f23fdae1b7a?w=600" alt="İnteryer">
            <img class="slide-img" src="https://images.unsplash.com/photo-1492144534655-ae79c964c9d7?w=600" alt="Detal">
        </div>

        <!-- Proqress -->
        <div class="progress-track">
            <div class="progress-fill" id="progressFill"></div>
        </div>

        <!-- Dəyişən məlumat blokları -->
        <div class="info-stage">
            <!-- Blok 1 -->
            <div class="info-block active" id="info0">
                <span class="badge">🏁 Eksteryer</span>
                <h3>Agresif Dizayn</h3>
                <p>BMW-nin ikonik <span class="highlight">böyrək panjara</span> və lazer faraları. Karbon dam örtüyü.</p>
                <div class="contact-strip">
                    <span style="color:#aaa;">📸 1 / 4</span>
                    <a href="tel:+994501234567" class="contact-btn">📞 Əlaqə</a>
                </div>
            </div>
            <!-- Blok 2 -->
            <div class="info-block" id="info1">
                <span class="badge">🚀 Performans</span>
                <h3>3.0 Biturbo Mühərrik</h3>
                <p><span class="highlight">510 at gücü</span> • 650 Nm fırlanma anı. Adaptiv asqı sistemi.</p>
                <div class="contact-strip">
                    <span style="color:#aaa;">📸 2 / 4</span>
                    <a href="tel:+994501234567" class="contact-btn">📞 Əlaqə</a>
                </div>
            </div>
            <!-- Blok 3 -->
            <div class="info-block" id="info2">
                <span class="badge">🛋️ İnteryer</span>
                <h3>Dəri & Karbon</h3>
                <p>Qızdırılan idman oturacaqlar, <span class="highlight">Harman Kardon</span> səs sistemi, panoramik tavan.</p>
                <div class="contact-strip">
                    <span style="color:#aaa;">📸 3 / 4</span>
                    <a href="tel:+994501234567" class="contact-btn">📞 Əlaqə</a>
                </div>
            </div>
            <!-- Blok 4 -->
            <div class="info-block" id="info3">
                <span class="badge">💰 Satış Şərtləri</span>
                <h3>Əlverişli Təklif</h3>
                <p>Tam qəzasız, <span class="highlight">1 il zəmanət</span>. Kreditləşmə və takas (trade-in) mümkündür.</p>
                <div class="contact-strip">
                    <span style="color:#aaa;">📸 4 / 4</span>
                    <a href="tel:+994501234567" class="contact-btn">📞 Zəng Et</a>
                </div>
            </div>
        </div>

    </div>

    <script>
        const slides = document.querySelectorAll('.slide-img');
        const infos = document.querySelectorAll('.info-block');
        const progressFill = document.getElementById('progressFill');
        let current = 0;
        const total = slides.length;
        const intervalTime = 5000; // 5 saniyə

        function goToSlide(index) {
            slides[current].classList.remove('active');
            infos[current].classList.remove('active');
            current = index;
            slides[current].classList.add('active');
            infos[current].classList.add('active');
            // Proqress barı yenidən başlat
            progressFill.style.animation = 'none';
            progressFill.offsetHeight; // reflow
            progressFill.style.animation = `fillProgress ${intervalTime/1000}s linear forwards`;
        }

        // İlk proqress başlat
        progressFill.style.animation = `fillProgress ${intervalTime/1000}s linear forwards`;

        // Dövr
        setInterval(() => {
            goToSlide((current + 1) % total);
        }, intervalTime);

        // Əl ilə toxunma (isteğe bağlı sadə keçid)
        document.getElementById('slideFrame').addEventListener('click', () => {
            goToSlide((current + 1) % total);
        });
    </script>
</body>
</html>
