
<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#073f2e">
<title>Túi Rác Dây Rút Chilli | Thi Thi Packaging</title>
<meta name="description" content="Khám phá túi rác dây rút Chilli của Thi Thi Packaging. Thiết kế tiện lợi, quy cách 50 x 55 cm.">

<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">

<style>
:root {
    --forest: #073f2e;
    --green: #0b6848;
    --green2: #16835a;
    --lime: #c9ed69;
    --cream: #f5f6ed;
    --ink: #18352a;
    --muted: #68776d;
    --line: #e4e9df;
    --shadow: 0 24px 70px rgba(5,53,36,.15);
}

* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

html {
    scroll-behavior: smooth;
    scroll-padding-top: 85px;
}

body {
    font-family: "Be Vietnam Pro", Arial, sans-serif;
    color: var(--ink);
    background: white;
    line-height: 1.65;
    overflow-x: hidden;
}

img {
    display: block;
    max-width: 100%;
}

a {
    text-decoration: none;
    color: inherit;
}

.container {
    width: min(1160px, 92%);
    margin: auto;
}

section {
    padding: 88px 0;
}

/* TOP BAR */

.announcement {
    background: var(--forest);
    color: #eaf4e8;
    font-size: 12px;
    padding: 9px 0;
}

.announcement .container {
    display: flex;
    justify-content: space-between;
    gap: 12px;
    flex-wrap: wrap;
}

/* HEADER */

header {
    position: sticky;
    top: 0;
    z-index: 50;
    background: rgba(255,255,255,.92);
    backdrop-filter: blur(16px);
    border-bottom: 1px solid rgba(7,63,46,.08);
}

.nav {
    height: 76px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 24px;
}

.brand {
    display: flex;
    align-items: center;
    gap: 10px;
    color: var(--forest);
    font-weight: 900;
    font-size: 21px;
}

.brand-symbol {
    width: 40px;
    height: 40px;
    border-radius: 13px;
    background: var(--forest);
    color: var(--lime);
    display: grid;
    place-items: center;
    font-size: 22px;
}

.brand small {
    display: block;
    font-size: 9px;
    letter-spacing: 2.7px;
    color: #82948a;
    margin-top: -3px;
}

.nav-links {
    display: flex;
    align-items: center;
    gap: 27px;
    font-size: 13px;
    font-weight: 700;
    color: #42564b;
}

.nav-links a:hover {
    color: var(--green2);
}

.btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 9px;
    border: 0;
    border-radius: 999px;
    padding: 14px 22px;
    font-weight: 800;
    cursor: pointer;
    transition: .3s;
}

.btn:hover {
    transform: translateY(-3px);
    box-shadow: var(--shadow);
}

.btn-lime {
    background: var(--lime);
    color: var(--forest);
}

.btn-dark {
    background: var(--forest);
    color: white;
}

.menu-toggle {
    display: none;
    border: 0;
    background: none;
    font-size: 26px;
    color: var(--forest);
}

/* HERO */

.hero {
    position: relative;
    overflow: hidden;
    isolation: isolate;
    padding: 76px 0 88px;
    background: linear-gradient(
        115deg,
        #f8f9f1,
        #eef4df 52%,
        #dcebc8
    );
}

.hero::before,
.hero::after {
    content: "";
    position: absolute;
    border: 1px solid rgba(7,63,46,.12);
    border-radius: 50%;
    z-index: -1;
    animation: spin 35s linear infinite;
}

.hero::before {
    width: 700px;
    height: 700px;
    right: -210px;
    top: -380px;
}

.hero::after {
    width: 420px;
    height: 420px;
    left: -260px;
    bottom: -300px;
    animation-direction: reverse;
}

.hero-grid {
    display: grid;
    grid-template-columns: .92fr 1.08fr;
    gap: 55px;
    align-items: center;
}

.eyebrow {
    display: inline-flex;
    align-items: center;
    gap: 10px;
    color: var(--green2);
    font-size: 11px;
    font-weight: 900;
    letter-spacing: 2px;
}

.eyebrow::before {
    content: "";
    width: 28px;
    height: 2px;
    background: var(--lime);
}

.hero h1 {
    font-size: clamp(42px,5.2vw,70px);
    line-height: 1.06;
    letter-spacing: -2.7px;
    color: var(--forest);
    margin: 19px 0;
}

.hero h1 em {
    color: #78a52d;
    font-style: normal;
}

.hero-copy > p {
    font-size: 17px;
    color: #5b6c60;
    margin-bottom: 28px;
}

.hero-actions {
    display: flex;
    gap: 12px;
    flex-wrap: wrap;
}

.quick-points {
    display: flex;
    gap: 18px;
    flex-wrap: wrap;
    margin-top: 27px;
    color: #50665a;
    font-size: 12px;
    font-weight: 600;
}

.quick-points span::before {
    content: "✓";
    display: inline-grid;
    place-items: center;
    width: 19px;
    height: 19px;
    border-radius: 50%;
    background: #e0edc7;
    color: var(--green);
    margin-right: 6px;
}

.hero-visual {
    position: relative;
}

.hero-visual::before {
    content: "";
    position: absolute;
    inset: 8% -4% -5% 8%;
    border: 2px solid rgba(255,255,255,.8);
    border-radius: 32px;
    transform: rotate(3deg);
}

.hero-visual img {
    position: relative;
    width: 100%;
    height: 450px;
    object-fit: cover;
    border-radius: 28px;
    border: 8px solid rgba(255,255,255,.88);
    box-shadow: var(--shadow);
    transition: transform .7s;
}

.hero-visual:hover img {
    transform: scale(1.025);
}

.floating-spec {
    position: absolute;
    left: -24px;
    bottom: 24px;
    background: white;
    padding: 15px 20px;
    border-radius: 17px;
    box-shadow: var(--shadow);
    color: var(--forest);
    animation: float 4s ease-in-out infinite;
}

.floating-spec strong {
    display: block;
    font-size: 22px;
}

.floating-spec small {
    font-size: 11px;
    color: var(--muted);
}

.floating-stamp {
    position: absolute;
    right: -17px;
    top: 24px;
    background: var(--lime);
    color: var(--forest);
    padding: 12px 16px;
    border-radius: 14px;
    font-size: 11px;
    font-weight: 900;
    box-shadow: var(--shadow);
    transform: rotate(5deg);
}

/* STATS */

.stats {
    padding: 24px 0;
    background: white;
    border-bottom: 1px solid var(--line);
}

.stats-grid {
    display: grid;
    grid-template-columns: repeat(3,1fr);
    gap: 20px;
    text-align: center;
}

.stat {
    font-size: 12px;
    color: var(--muted);
}

.stat strong {
    display: block;
    color: var(--forest);
    font-size: 15px;
}

/* SECTION TITLE */

.section-heading {
    text-align: center;
    max-width: 700px;
    margin: 0 auto 44px;
}

.section-heading h2 {
    font-size: clamp(30px,4vw,46px);
    line-height: 1.15;
    color: var(--forest);
    margin: 13px 0;
}

.section-heading p {
    color: var(--muted);
    font-size: 14px;
}

/* BENEFITS */

.benefits {
    background: white;
}

.benefit-grid {
    display: grid;
    grid-template-columns: repeat(3,1fr);
    gap: 18px;
}

.benefit {
    position: relative;
    padding: 29px;
    border: 1px solid var(--line);
    border-radius: 22px;
    background: linear-gradient(145deg,#fff,#fbfcf8);
    transition: .35s;
    overflow: hidden;
}

.benefit:hover {
    transform: translateY(-8px);
    box-shadow: var(--shadow);
    border-color: #cbdcae;
}

.benefit-icon {
    width: 49px;
    height: 49px;
    display: grid;
    place-items: center;
    border-radius: 15px;
    background: #edf5dc;
    color: var(--green);
    font-size: 23px;
    margin-bottom: 18px;
}

.benefit h3 {
    color: var(--forest);
    font-size: 17px;
    margin-bottom: 8px;
}

.benefit p {
    color: var(--muted);
    font-size: 13px;
}

/* PRODUCT */

.product-section {
    background: var(--cream);
}

.product-grid {
    display: grid;
    grid-template-columns: 1.03fr .97fr;
    gap: 62px;
    align-items: center;
}

.product-photo {
    position: relative;
}

.product-photo img {
    width: 100%;
    border-radius: 25px;
    box-shadow: var(--shadow);
}

.product-photo::after {
    content: "";
    position: absolute;
    inset: 14px -13px -13px 14px;
    border: 2px solid var(--lime);
    border-radius: 25px;
    z-index: 0;
    pointer-events: none;
}

.product-info {
    position: relative;
    z-index: 1;
}

.product-info h2 {
    font-size: clamp(32px,4vw,46px);
    line-height: 1.12;
    color: var(--forest);
    margin: 14px 0;
}

.product-info > p {
    font-size: 14px;
    color: var(--muted);
}

.spec-list {
    margin: 25px 0;
    border-top: 1px solid #dce3d6;
}

.spec-row {
    display: flex;
    justify-content: space-between;
    gap: 16px;
    padding: 13px 0;
    border-bottom: 1px solid #dce3d6;
    font-size: 13px;
}

.spec-row span {
    color: var(--muted);
}

.spec-row strong {
    color: var(--forest);
    text-align: right;
}

/* WAREHOUSE */

.warehouse {
    background: white;
}

.warehouse-grid {
    display: grid;
    grid-template-columns: .9fr 1.1fr;
    gap: 55px;
    align-items: center;
}

.warehouse-copy h2 {
    font-size: clamp(31px,4vw,45px);
    line-height: 1.14;
    color: var(--forest);
    margin: 14px 0;
}

.warehouse-copy p {
    font-size: 14px;
    color: var(--muted);
    margin-bottom: 20px;
}

.warehouse-photo {
    position: relative;
}

.warehouse-photo img {
    width: 100%;
    border-radius: 25px;
    box-shadow: var(--shadow);
    transition: .6s;
}

.warehouse-photo:hover img {
    transform: scale(1.02);
}

.warehouse-label {
    position: absolute;
    right: 18px;
    bottom: 18px;
    padding: 11px 15px;
    border-radius: 12px;
    background: rgba(255,255,255,.93);
    font-size: 11px;
    font-weight: 800;
    color: var(--forest);
}

/* APPLICATION */

.usage {
    background: #f5f7ef;
}

.usage-grid {
    display: grid;
    grid-template-columns: repeat(3,1fr);
    gap: 18px;
}

.usage-card {
    padding: 26px;
    border-radius: 20px;
    background: white;
    border: 1px solid #e6ebdf;
    transition: .3s;
}

.usage-card:hover {
    transform: translateY(-6px);
    box-shadow: var(--shadow);
}

.usage-number {
    font-size: 11px;
    font-weight: 900;
    color: #86a832;
}

.usage-card h3 {
    color: var(--forest);
    font-size: 17px;
    margin: 9px 0;
}

.usage-card p {
    font-size: 13px;
    color: var(--muted);
}

/* CONTACT */

.closing {
    position: relative;
    overflow: hidden;
    background: linear-gradient(110deg,#063d2c,#0b6547);
    color: white;
}

.closing-inner {
    position: relative;
    z-index: 1;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 30px;
}

.closing h2 {
    font-size: clamp(30px,4vw,45px);
    line-height: 1.13;
    margin-bottom: 10px;
}

.closing p {
    font-size: 14px;
    color: #d1e2d6;
}

/* FOOTER */

footer {
    background: #052f23;
    color: #d8e5dc;
    padding: 30px 0;
    font-size: 12px;
}

.footer-inner {
    display: flex;
    justify-content: space-between;
    gap: 20px;
    flex-wrap: wrap;
}

.mobile-cta {
    display: none;
}

/* ANIMATION */

.reveal {
    opacity: 0;
    transform: translateY(28px);
    transition: opacity .7s ease, transform .7s ease;
}

.reveal.visible {
    opacity: 1;
    transform: translateY(0);
}

@keyframes float {
    0%,100% { transform: translateY(0); }
    50% { transform: translateY(-9px); }
}

@keyframes spin {
    to { transform: rotate(360deg); }
}

/* MOBILE */

@media(max-width:850px) {

    .nav-links {
        display: none;
        position: absolute;
        top: 76px;
        left: 0;
        right: 0;
        background: white;
        padding: 22px 4%;
        flex-direction: column;
        align-items: flex-start;
        border-bottom: 1px solid var(--line);
    }

    .nav-links.open {
        display: flex;
    }

    .menu-toggle {
        display: block;
    }

    .nav > .btn {
        display: none;
    }

    .hero {
        padding: 48px 0 60px;
    }

    .hero-grid,
    .product-grid,
    .warehouse-grid {
        grid-template-columns: 1fr;
        gap: 34px;
    }

    .hero-visual {
        order: -1;
    }

    .hero-visual img {
        height: 330px;
    }

    .floating-spec {
        left: 10px;
    }

    .floating-stamp {
        right: 8px;
    }

    .benefit-grid,
    .usage-grid {
        grid-template-columns: 1fr;
    }

    .stats-grid {
        grid-template-columns: 1fr;
        gap: 13px;
    }

    section {
        padding: 62px 0;
    }

    .closing-inner {
        align-items: flex-start;
        flex-direction: column;
    }

    .mobile-cta {
        display: flex;
        position: fixed;
        z-index: 60;
        left: 12px;
        right: 12px;
        bottom: 12px;
        box-shadow: 0 12px 32px rgba(0,0,0,.2);
    }

    footer {
        padding-bottom: 88px;
    }
}

@media(prefers-reduced-motion:reduce) {
    *,*::before,*::after {
        animation: none !important;
        transition: none !important;
    }

    .reveal {
        opacity: 1;
        transform: none;
    }
}

</style>
</head>

<body>

<!-- THANH THÔNG BÁO -->

<div class="announcement">
    <div class="container">
        <span>THI THI PACKAGING · GIẢI PHÁP BAO BÌ</span>
        <span>GIỚI THIỆU SẢN PHẨM MỚI: TÚI RÁC DÂY RÚT CHILLI</span>
    </div>
</div>

<!-- HEADER -->

<header>
    <div class="container nav">

        <a class="brand" href="#">
            <span class="brand-symbol">T</span>
            <span>THI THI<small>PACKAGING</small></span>
        </a>

        <nav class="nav-links" id="navLinks">
            <a href="#uu-diem">Ưu điểm</a>
            <a href="#san-pham">Sản phẩm</a>
            <a href="#kho-hang">Kho hàng</a>
            <a href="#lien-he">Liên hệ</a>
        </nav>

        <a class="btn btn-lime" href="#lien-he">
            Nhận báo giá ↗
        </a>

        <button class="menu-toggle" onclick="toggleMenu()">
            ☰
        </button>

    </div>
</header>

<main>

<!-- BANNER CHÍNH -->

<section class="hero">

    <div class="container hero-grid">

        <div class="hero-copy">

            <div class="eyebrow">
                SẢN PHẨM MỚI · CHILLI
            </div>

            <h1>
                Thu gom gọn gàng hơn với
                <em>túi rác dây rút</em>
            </h1>

            <p>
                Thiết kế dây rút tiện lợi, hỗ trợ gom miệng túi
                nhanh chóng khi thu gom rác.
                Một lựa chọn gọn gàng cho nhu cầu sinh hoạt
                và vận hành hằng ngày.
            </p>

            <div class="hero-actions">

                <a href="#lien-he" class="btn btn-lime">
                    Nhận tư vấn & báo giá →
                </a>

                <a href="#san-pham" class="btn btn-dark">
                    Khám phá sản phẩm
                </a>

            </div>

            <div class="quick-points">
                <span>Thiết kế dây rút</span>
                <span>Dạng cuộn tiện dụng</span>
                <span>Đóng hộp gọn gàng</span>
            </div>

        </div>

        <div class="hero-visual">

            <img
                src="assets/tui-rac-day-rut.webp"
                alt="Hộp túi rác dây rút Chilli"
            >

            <div class="floating-spec">
                <strong>50 × 55 cm</strong>
                <small>Kích thước túi</small>
            </div>

            <div class="floating-stamp">
                CHILLI<br>
                DRAWSTRING BAGS
            </div>

        </div>

    </div>

</section>

<!-- THÔNG TIN NHANH -->

<div class="stats">

    <div class="container stats-grid">

        <div class="stat">
            <strong>THIẾT KẾ DÂY RÚT</strong>
            Gom miệng túi thuận tiện
        </div>

        <div class="stat">
            <strong>DẠNG CUỘN – ĐÓNG HỘP</strong>
            Dễ sắp xếp và bảo quản
        </div>

        <div class="stat">
            <strong>THI THI PACKAGING</strong>
            Tư vấn theo nhu cầu đặt hàng
        </div>

    </div>

</div>

<!-- ƯU ĐIỂM -->

<section class="benefits" id="uu-diem">

    <div class="container">

        <div class="section-heading reveal">

            <div class="eyebrow">
                ĐIỂM NỔI BẬT
            </div>

            <h2>
                Thiết kế nhỏ gọn, thao tác thuận tiện
            </h2>

            <p>
                Tập trung vào những tiện ích thiết thực
                trong quá trình sử dụng và thu gom rác.
            </p>

        </div>

        <div class="benefit-grid">

            <article class="benefit reveal">

                <div class="benefit-icon">↗</div>

                <h3>Dây rút tiện dụng</h3>

                <p>
                    Hỗ trợ gom miệng túi nhanh chóng
                    khi cần buộc và mang đi thu gom.
                </p>

            </article>

            <article class="benefit reveal">

                <div class="benefit-icon">▤</div>

                <h3>Dạng cuộn gọn gàng</h3>

                <p>
                    Các cuộn túi được đóng hộp,
                    thuận tiện lưu trữ và lấy ra sử dụng.
                </p>

            </article>

            <article class="benefit reveal">

                <div class="benefit-icon">◫</div>

                <h3>Quy cách rõ ràng</h3>

                <p>
                    Thông tin kích thước và quy cách
                    đóng gói được thể hiện trên bao bì.
                </p>

            </article>

        </div>

    </div>

</section>

<!-- SẢN PHẨM -->

<section class="product-section" id="san-pham">

    <div class="container product-grid">

        <div class="product-photo reveal">

            <img
                src="assets/tui-rac-day-rut.webp"
                alt="Ảnh sản phẩm túi rác dây rút Chilli"
            >

        </div>

        <div class="product-info reveal">

            <div class="eyebrow">
                CHILLI · DRAWSTRING BAGS
            </div>

            <h2>
                Túi rác dây rút Chilli
            </h2>

            <p>
                Túi màu đen kết hợp phần dây rút xanh lá,
                đóng gói dạng cuộn trong hộp sản phẩm Chilli.
            </p>

            <div class="spec-list">

                <div class="spec-row">
                    <span>Tên sản phẩm</span>
                    <strong>Túi rác dây rút Chilli</strong>
                </div>

                <div class="spec-row">
                    <span>Kích thước</span>
                    <strong>50 × 55 cm</strong>
                </div>

                <div class="spec-row">
                    <span>Quy cách thùng</span>
                    <strong>50 cuộn / thùng</strong>
                </div>

                <div class="spec-row">
                    <span>Số lượng</span>
                    <strong>1.000 túi / thùng</strong>
                </div>

            </div>

            <a class="btn btn-dark" href="#lien-he">
                Hỏi thêm về sản phẩm →
            </a>

        </div>

    </div>

</section>

<!-- KHO HÀNG -->

<section class="warehouse" id="kho-hang">

    <div class="container warehouse-grid">

        <div class="warehouse-copy reveal">

            <div class="eyebrow">
                HÌNH ẢNH KHO HÀNG
            </div>

            <h2>
                Hình ảnh sản phẩm trong khu vực lưu trữ
            </h2>

            <p>
                Hình ảnh thực tế do Thi Thi Packaging cung cấp,
                giới thiệu sản phẩm Chilli cùng quy cách
                đóng hộp và lưu trữ tại kho.
            </p>

            <a class="btn btn-lime" href="#lien-he">
                Liên hệ Thi Thi Packaging →
            </a>

        </div>

        <div class="warehouse-photo reveal">

            <img
                src="assets/kho-hang-chilli.webp"
                alt="Kho hàng túi rác dây rút Chilli"
            >

            <div class="warehouse-label">
                CHILLI · PRODUCT & WAREHOUSE
            </div>

        </div>

    </div>

</section>

<!-- ỨNG DỤNG -->

<section class="usage">

    <div class="container">

        <div class="section-heading reveal">

            <div class="eyebrow">
                NHU CẦU SỬ DỤNG
            </div>

            <h2>
                Phù hợp với nhiều không gian
            </h2>

            <p>
                Tham khảo cho nhu cầu thu gom rác
                trong sinh hoạt và hoạt động kinh doanh.
            </p>

        </div>

        <div class="usage-grid">

            <article class="usage-card reveal">

                <div class="usage-number">
                    01 / GIA ĐÌNH
                </div>

                <h3>Không gian gia đình</h3>

                <p>
                    Sử dụng trong khu vực bếp,
                    phòng sinh hoạt và các khu vực
                    cần thu gom rác.
                </p>

            </article>

            <article class="usage-card reveal">

                <div class="usage-number">
                    02 / VĂN PHÒNG
                </div>

                <h3>Văn phòng – cửa hàng</h3>

                <p>
                    Hỗ trợ việc thu gom rác
                    trong quá trình vận hành hằng ngày.
                </p>

            </article>

            <article class="usage-card reveal">

                <div class="usage-number">
                    03 / DỊCH VỤ
                </div>

                <h3>Cơ sở dịch vụ</h3>

                <p>
                    Tham khảo cho đơn vị có nhu cầu
                    sử dụng túi rác dạng cuộn.
                </p>

            </article>

        </div>

    </div>

</section>

<!-- LIÊN HỆ -->

<section class="closing" id="lien-he">

    <div class="container closing-inner">

        <div>

            <h2>
                Bạn cần tư vấn hoặc báo giá?
            </h2>

            <p>
                Liên hệ Thi Thi Packaging để được hỗ trợ
                về sản phẩm và quy cách đặt hàng.
            </p>

        </div>

        <a
            class="btn btn-lime"
            href="https://thithipackaging.com.vn/"
            target="_blank"
            rel="noopener"
        >
            Liên hệ ngay ↗
        </a>

    </div>

</section>

</main>

<!-- FOOTER -->

<footer>

    <div class="container footer-inner">

        <div>
            <strong>THI THI PACKAGING</strong>
            <br>
            Giải pháp bao bì cho doanh nghiệp
        </div>

        <div>
            Website: thithipackaging.com.vn
            <br>
            Vui lòng liên hệ để xác nhận giá và tồn kho.
        </div>

        <div>
            © <span id="year"></span> Thi Thi Packaging
        </div>

    </div>

</footer>

<!-- NÚT LIÊN HỆ MOBILE -->

<a href="#lien-he" class="btn btn-lime mobile-cta">
    Nhận báo giá ngay →
</a>

<script>

// Hiển thị năm hiện tại
document.getElementById("year").textContent =
    new Date().getFullYear();

// Menu điện thoại
function toggleMenu() {
    document.getElementById("navLinks")
        .classList.toggle("open");
}

// Tự đóng menu khi bấm liên kết
document.querySelectorAll(".nav-links a").forEach(link => {

    link.addEventListener("click", () => {

        document.getElementById("navLinks")
            .classList.remove("open");

    });

});

// Hiệu ứng xuất hiện khi cuộn trang
const observer = new IntersectionObserver((entries) => {

    entries.forEach(entry => {

        if (entry.isIntersecting) {

            entry.target.classList.add("visible");

            observer.unobserve(entry.target);

        }

    });

}, {
    threshold: 0.12
});

document.querySelectorAll(".reveal").forEach(element => {

    observer.observe(element);

});

</script>

</body>
</html>
