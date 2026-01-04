<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TechVision Premium - Hệ Sinh Thái Quảng Cáo Đa Kênh Toàn Cầu</title>
    
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.2/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@300;400;700;900&family=Playfair+Display:wght@700&display=swap" rel="stylesheet">
    <link href="https://unpkg.com/aos@2.3.1/dist/aos.css" rel="stylesheet">
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/swiper@11/swiper-bundle.min.css"/>

    <style>
        /* --- 1. CẤU HÌNH BIẾN TOÀN CỤC (CSS VARIABLES) --- */
        :root {
            --p-color: #00f2fe;
            --s-color: #4facfe;
            --bg-dark: #0a0a0b;
            --bg-card: rgba(255, 255, 255, 0.03);
            --border: rgba(255, 255, 255, 0.1);
            --transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
        }

        /* --- 2. RESET & BASE STYLE --- */
        * { margin: 0; padding: 0; box-sizing: border-box; outline: none; }
        body { 
            font-family: 'Montserrat', sans-serif; 
            background: var(--bg-dark); 
            color: #fff; 
            overflow-x: hidden; 
            scroll-behavior: smooth;
        }

        /* --- 3. HIỆU ỨNG NỀN ĐỘNG (BACKGROUND ANIMATION) --- */
        .bg-animate {
            position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            background: radial-gradient(circle at 20% 30%, #16213e 0%, #0a0a0b 100%);
            z-index: -2;
        }
        .bg-blur {
            position: fixed; width: 400px; height: 400px;
            background: var(--s-color); filter: blur(150px);
            opacity: 0.15; border-radius: 50%; z-index: -1;
            animation: move 20s infinite alternate;
        }
        @keyframes move { from { top: 0; left: 0; } to { top: 60%; left: 70%; } }

        /* --- 4. HEADER & NAVIGATION --- */
        header {
            position: fixed; top: 0; width: 100%; padding: 25px 5%;
            display: flex; justify-content: space-between; align-items: center;
            z-index: 1000; transition: var(--transition);
            background: rgba(10, 10, 11, 0.8); backdrop-filter: blur(15px);
            border-bottom: 1px solid var(--border);
        }
        .nav-links { display: flex; list-style: none; gap: 30px; }
        .nav-links a { text-decoration: none; color: #fff; font-weight: 600; font-size: 0.9rem; text-transform: uppercase; transition: 0.3s; }
        .nav-links a:hover { color: var(--p-color); }

        /* --- 5. HERO SECTION (PHẦN MỞ ĐẦU) --- */
        .hero {
            height: 110vh; display: flex; align-items: center; padding: 0 10%;
            background: url('https://images.unsplash.com/photo-1451187580459-43490279c0fa?auto=format&fit=crop&w=1920&q=80') center/cover no-repeat;
            position: relative;
        }
        .hero::before { content: ''; position: absolute; inset: 0; background: rgba(0,0,0,0.7); }
        .hero-content { position: relative; z-index: 1; max-width: 800px; }
        .hero-content h1 { font-size: 5rem; font-weight: 900; line-height: 1; margin-bottom: 20px; }
        .hero-content h1 span { color: var(--p-color); }
        .hero-content p { font-size: 1.2rem; color: #ccc; margin-bottom: 40px; }

        /* --- 6. PHẦN GIỚI THIỆU CHI TIẾT (DỊCH VỤ) --- */
        .section { padding: 120px 10%; position: relative; }
        .grid-services {
            display: grid; grid-template-columns: repeat(3, 1fr); gap: 30px; margin-top: 60px;
        }
        .service-card {
            background: var(--bg-card); padding: 50px 30px; border-radius: 30px;
            border: 1px solid var(--border); transition: var(--transition);
            text-align: left;
        }
        .service-card:hover { 
            background: rgba(255,255,255,0.08); transform: translateY(-15px);
            border-color: var(--p-color);
        }
        .service-card i { font-size: 3rem; background: var(--p-color); -webkit-background-clip: text; -webkit-text-fill-color: transparent; margin-bottom: 20px; }

        /* --- 7. NÚT BẤM MẠNG XÃ HỘI SIÊU CẤP --- */
        .social-section { background: #000; text-align: center; border-radius: 100px 100px 0 0; }
        .social-title { font-size: 3rem; margin-bottom: 50px; font-family: 'Playfair Display', serif; }
        
        .social-box {
            display: flex; flex-wrap: wrap; justify-content: center; gap: 20px;
        }
        .btn-social-pro {
            position: relative; padding: 20px 40px; border-radius: 15px;
            color: #fff; text-decoration: none; font-weight: 700; font-size: 1.1rem;
            display: flex; align-items: center; gap: 15px; overflow: hidden;
            transition: var(--transition); background: var(--bg-card);
            border: 1px solid var(--border); min-width: 250px;
        }
        .btn-social-pro::before {
            content: ''; position: absolute; top: 0; left: -100%; width: 100%; height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.2), transparent);
            transition: 0.5s;
        }
        .btn-social-pro:hover::before { left: 100%; }
        .btn-social-pro:hover { transform: scale(1.05); box-shadow: 0 0 30px rgba(0,242,254,0.3); border-color: #fff; }

        /* TỪNG ICON MẠNG XÃ HỘI */
        .fb-pro i { color: #1877F2; } .tk-pro i { color: #fff; } 
        .ig-pro i { color: #ff0050; } .wa-pro i { color: #25D366; }
        .tg-pro i { color: #0088cc; }

        /* --- 8. PHẦN FAQ (CÂU HỎI THƯỜNG GẶP) --- */
        .faq-item {
            background: var(--bg-card); margin-bottom: 15px; border-radius: 15px;
            overflow: hidden; border: 1px solid var(--border);
        }
        .faq-question { padding: 25px; cursor: pointer; display: flex; justify-content: space-between; font-weight: 700; }
        .faq-answer { padding: 0 25px; height: 0; overflow: hidden; transition: 0.3s; color: #888; }
        .faq-item.active .faq-answer { padding: 0 25px 25px; height: auto; }

        /* --- 9. FOOTER DÀI & ĐẦY ĐỦ --- */
        footer {
            padding: 100px 10% 40px; background: #050505; border-top: 1px solid var(--border);
        }
        .footer-grid {
            display: grid; grid-template-columns: 2fr 1fr 1fr 1fr; gap: 50px; margin-bottom: 80px;
        }
        .footer-col h3 { margin-bottom: 30px; font-size: 1.5rem; color: var(--p-color); }
        .footer-col p, .footer-col li { color: #777; margin-bottom: 15px; list-style: none; }
        .footer-bottom { border-top: 1px solid var(--border); padding-top: 30px; display: flex; justify-content: space-between; font-size: 0.8rem; color: #444; }

        /* RESPONSIVE */
        @media (max-width: 1024px) {
            .grid-services { grid-template-columns: 1fr 1fr; }
            .hero-content h1 { font-size: 3.5rem; }
        }
        @media (max-width: 768px) {
            .grid-services, .footer-grid { grid-template-columns: 1fr; }
            .hero-content h1 { font-size: 2.8rem; }
            .nav-links { display: none; }
        }
    </style>
</head>
<body>

    <div class="bg-animate"></div>
    <div class="bg-blur"></div>

    <header>
        <div class="logo"><i class="fas fa-atom fa-spin"></i> TECHVISION <span>ULTIMATE</span></div>
        <ul class="nav-links">
            <li><a href="#about">Về chúng tôi</a></li>
            <li><a href="#services">Dịch vụ</a></li>
            <li><a href="#social">Kết nối</a></li>
            <li><a href="#faq">Hỗ trợ</a></li>
        </ul>
        <a href="#social" style="padding: 12px 25px; border: 1px solid var(--p-color); border-radius: 50px; text-decoration: none; color: var(--p-color); font-weight: 700; font-size: 0.8rem;">NHẬN BÁO GIÁ</a>
    </header>

    <section class="hero">
        <div class="hero-content" data-aos="fade-up">
            <h4 style="color: var(--p-color); letter-spacing: 5px; margin-bottom: 20px;">ESTABLISHED 2026</h4>
            <h1>XÂY DỰNG <span>ĐẾ CHẾ</span><br>QUẢNG CÁO ĐA TẦNG</h1>
            <p>Chúng tôi cung cấp giải pháp Marketing tự động hóa dựa trên trí tuệ nhân tạo, giúp doanh nghiệp của bạn phủ sóng mọi nền tảng mạng xã hội lớn nhất hành tinh.</p>
            <div style="display: flex; gap: 20px;">
                <a href="#social" class="btn-social-pro" style="background: var(--p-color); color: #000; border: none; justify-content: center;">BẮT ĐẦU CHIẾN DỊCH</a>
                <a href="#services" class="btn-social-pro" style="justify-content: center;">XEM VIDEO GIỚI THIỆU</a>
            </div>
        </div>
    </section>

    <section id="services" class="section">
        <div style="text-align: center;" data-aos="fade-up">
            <h2 style="font-size: 3rem;">HỆ SINH THÁI DỊCH VỤ</h2>
            <p style="color: #666; max-width: 700px; margin: 20px auto;">Mọi thứ bạn cần để phát triển thương hiệu trên không gian số đều nằm tại đây.</p>
        </div>

        <div class="grid-services">
            <div class="service-card" data-aos="zoom-in" data-aos-delay="100">
                <i class="fas fa-chart-line"></i>
                <h3>Tối ưu hóa chuyển đổi</h3>
                <p>Phân tích dữ liệu người dùng để đưa ra chiến lược quảng cáo chính xác tới từng khách hàng mục tiêu.</p>
            </div>
            <div class="service-card" data-aos="zoom-in" data-aos-delay="200">
                <i class="fas fa-code"></i>
                <h3>Phát triển Website</h3>
                <p>Xây dựng các Landing Page có tốc độ tải trang dưới 1 giây, tối ưu SEO và giao diện người dùng UX/UI.</p>
            </div>
            <div class="service-card" data-aos="zoom-in" data-aos-delay="300">
                <i class="fas fa-robot"></i>
                <h3>AI Automation</h3>
                <p>Tự động hóa quy trình chăm sóc khách hàng bằng Chatbot và hệ thống phản hồi tự động đa kênh.</p>
            </div>
            <div class="service-card" data-aos="zoom-in" data-aos-delay="400">
                <i class="fas fa-video"></i>
                <h3>Sản xuất nội dung</h3>
                <p>Đội ngũ sáng tạo video viral cho TikTok và Reels, giúp thương hiệu tiếp cận hàng triệu view.</p>
            </div>
            <div class="service-card" data-aos="zoom-in" data-aos-delay="500">
                <i class="fas fa-shield-alt"></i>
                <h3>Bảo mật thương hiệu</h3>
                <p>Bảo vệ tài khoản quảng cáo và fanpage trước các cuộc tấn công và vi phạm chính sách.</p>
            </div>
            <div class="service-card" data-aos="zoom-in" data-aos-delay="600">
                <i class="fas fa-globe"></i>
                <h3>Phủ sóng toàn cầu</h3>
                <p>Hỗ trợ chạy quảng cáo đa quốc gia với các phương thức thanh toán quốc tế linh hoạt.</p>
            </div>
        </div>
    </section>

    <section id="social" class="section social-section">
        <h2 class="social-title" data-aos="fade-down">KÊNH TRUYỀN THÔNG CHÍNH THỨC</h2>
        
        <div class="social-box">
            <a href="THEM_LINK_FB" class="btn-social-pro fb-pro" data-aos="fade-right">
                <i class="fab fa-facebook-f"></i>
                <div>
                    <div style="font-size: 0.8rem; opacity: 0.6;">Follow us on</div>
                    <div>FACEBOOK</div>
                </div>
            </a>

            <a href="THEM_LINK_TIKTOK" class="btn-social-pro tk-pro" data-aos="fade-right" data-aos-delay="100">
                <i class="fab fa-tiktok"></i>
                <div>
                    <div style="font-size: 0.8rem; opacity: 0.6;">Watch us on</div>
                    <div>TIKTOK</div>
                </div>
            </a>

            <a href="THEM_LINK_IG" class="btn-social-pro ig-pro" data-aos="fade-right" data-aos-delay="200">
                <i class="fab fa-instagram"></i>
                <div>
                    <div style="font-size: 0.8rem; opacity: 0.6;">Capture with us</div>
                    <div>INSTAGRAM</div>
                </div>
            </a>

            <a href="THEM_LINK_WA" class="btn-social-pro wa-pro" data-aos="fade-left">
                <i class="fab fa-whatsapp"></i>
                <div>
                    <div style="font-size: 0.8rem; opacity: 0.6;">Chat on</div>
                    <div>WHATSAPP</div>
                </div>
            </a>

            <a href="THEM_LINK_TELE" class="btn-social-pro tg-pro" data-aos="fade-left" data-aos-delay="100">
                <i class="fab fa-telegram-plane"></i>
                <div>
                    <div style="font-size: 0.8rem; opacity: 0.6;">Join community</div>
                    <div>TELEGRAM</div>
                </div>
            </a>
        </div>
    </section>

    <section id="faq" class="section">
        <h2 style="text-align: center; margin-bottom: 50px;">CÂU HỎI THƯỜNG GẶP</h2>
        <div style="max-width: 800px; margin: 0 auto;">
            <div class="faq-item" onclick="this.classList.toggle('active')">
                <div class="faq-question">Làm thế nào để bắt đầu hợp tác? <i class="fas fa-plus"></i></div>
                <div class="faq-answer">Bạn chỉ cần nhấn vào nút "Nhận báo giá" hoặc kết nối qua Telegram, đội ngũ chuyên gia sẽ phản hồi trong vòng 5 phút.</div>
            </div>
            <div class="faq-item" onclick="this.classList.toggle('active')">
                <div class="faq-question">Chi phí dịch vụ tính như thế nào? <i class="fas fa-plus"></i></div>
                <div class="faq-answer">Chúng tôi cung cấp các gói linh hoạt từ cá nhân đến doanh nghiệp lớn, đảm bảo phù hợp với mọi ngân sách.</div>
            </div>
        </div>
    </section>

    <footer>
        <div class="footer-grid">
            <div class="footer-col">
                <h3>TECHVISION PRO</h3>
                <p>Tiên phong trong kỷ nguyên quảng cáo số. Chúng tôi mang đến sự khác biệt từ tư duy đến hành động.</p>
                <div style="display: flex; gap: 15px; margin-top: 20px;">
                    <i class="fab fa-cc-visa fa-2x"></i>
                    <i class="fab fa-cc-mastercard fa-2x"></i>
                    <i class="fab fa-bitcoin fa-2x"></i>
                </div>
            </div>
            <div class="footer-col">
                <h4>VỀ CHÚNG TÔI</h4>
                <ul>
                    <li>Lịch sử hình thành</li>
                    <li>Đội ngũ chuyên gia</li>
                    <li>Tuyển dụng 2026</li>
                    <li>Blog công nghệ</li>
                </ul>
            </div>
            <div class="footer-col">
                <h4>CHÍNH SÁCH</h4>
                <ul>
                    <li>Bảo mật dữ liệu</li>
                    <li>Điều khoản dịch vụ</li>
                    <li>Hoàn trả chi phí</li>
                    <li>Quy trình khiếu nại</li>
                </ul>
            </div>
            <div class="footer-col">
                <h4>VĂN PHÒNG</h4>
                <p><i class="fas fa-map-marker-alt"></i> Landmark 81, TP. Hồ Chí Minh</p>
                <p><i class="fas fa-phone"></i> +84 1900 88xx</p>
                <p><i class="fas fa-envelope"></i> admin@techvision.pro</p>
            </div>
        </div>
        <div class="footer-bottom">
            <p>© 2026 TechVision Global Group. All rights reserved.</p>
            <p>Designed with ❤️ by Gemini</p>
        </div>
    </footer>

    <script src="https://unpkg.com/aos@2.3.1/dist/aos.js"></script>
    <script>
        // Khởi tạo hiệu ứng bay ra khi cuộn chuột
        AOS.init({ duration: 1200, once: false });

        // Hiệu ứng Header đổi màu khi cuộn
        window.addEventListener('scroll', () => {
            const header = document.querySelector('header');
            if (window.scrollY > 100) {
                header.style.background = '#000';
                header.style.padding = '15px 5%';
            } else {
                header.style.background = 'rgba(10, 10, 11, 0.8)';
                header.style.padding = '25px 5%';
            }
        });
    </script>
</body>
</html>
