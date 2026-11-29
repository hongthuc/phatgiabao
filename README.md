<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CÔNG TY TNHH XÂY DỰNG - THƯƠNG MẠI PHÁT GIA BẢO | Cơ Khí & Xây Dựng Đà Nẵng</title>
    <meta name="description" content="Công ty TNHH Xây Dựng - Thương Mại Phát Gia Bảo (phatgiabao.com) chuyên gia công lắp đặt cửa cổng sắt nghệ thuật, mái che, nhà thép tiền chế, cầu thang, lan can, hàng rào và cơ khí dân dụng tại Đà Nẵng. Hotline: 0935.139.512.">

    <!-- Meta Open Graph & Thumbnail Logo khi chia sẻ liên kết trang web (Zalo, Facebook...) -->
    <meta property="og:type" content="website">
    <meta property="og:site_name" content="Phát Gia Bảo - Cơ Khí & Xây Dựng">
    <meta property="og:title" content="CÔNG TY TNHH XÂY DỰNG - THƯƠNG MẠI PHÁT GIA BẢO | phatgiabao.com">
    <meta property="og:description" content="Chuyên thi công cửa cổng sắt, mái che, nhà khung thép tiền chế, cầu thang, lan can, hàng rào và cơ khí theo yêu cầu tại Đà Nẵng. Hotline: 0935.139.512.">
    <meta property="og:url" content="https://phatgiabao.com">
    <!-- Thay thế đường dẫn ảnh logo đã tải lên hosting của bạn (kích thước khuyên dùng 1200x630 hoặc vuông 800x800) -->
    <meta property="og:image" content="https://phatgiabao.com/wp-content/uploads/logo-phat-gia-bao-thumbnail.png">
    <meta property="og:image:alt" content="Logo Công Ty TNHH Xây Dựng - Thương Mại Phát Gia Bảo">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:image" content="https://phatgiabao.com/wp-content/uploads/logo-phat-gia-bao-thumbnail.png">

    <!-- Favicon biểu tượng Logo Phát Gia Bảo -->
    <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'%3E%3Crect width='64' height='64' rx='12' fill='%230F2A4A'/%3E%3Cpath d='M32 10L52 22V42L32 54L12 42V22L32 10Z' fill='none' stroke='%23D97706' stroke-width='3.5'/%3E%3Cpath d='M22 40V22H34C38.5 22 41 24.5 41 28.5C41 32.5 38.5 35 34 35H27.5V40H22ZM27.5 30.2H33.2C34.8 30.2 35.8 29.4 35.8 28.2C35.8 27 34.8 26.2 33.2 26.2H27.5V30.2Z' fill='%23FFFFFF'/%3E%3Cpath d='M36 42L45 33V42H36Z' fill='%23D97706'/%3E%3C/svg%3E">

    <!-- Font Inter & Tailwind CSS -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Cấu hình bảng màu Tailwind đồng bộ 100% theo màu Logo Phát Gia Bảo -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'system-ui', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            navy: '#0F2A4A',       /* Xanh thép đậm chủ đạo của logo */
                            navyDark: '#091C33',   /* Xanh thép sâu cho footer/hover */
                            navyLight: '#1B3F6B',  /* Xanh thép trung gian */
                            amber: '#D97706',      /* Vàng cam cơ khí điểm nhấn của logo */
                            amberHover: '#B45309', /* Vàng cam đậm khi rê chuột */
                            amberSoft: '#FEF3C7',  /* Nền vàng nhạt đồng bộ */
                            surface: '#F5F7FA',    /* Nền xám sáng thanh lịch kiểu Flatsome */
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Chống tràn viền ngang tuyệt đối trên mọi thiết bị */
        *, *::before, *::after {
            box-sizing: border-box;
        }
        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            max-width: 100%;
            overflow-x: hidden;
            font-family: 'Inter', sans-serif;
            scroll-behavior: smooth;
            background-color: #FFFFFF;
            color: #1E293B;
            -webkit-font-smoothing: antialiased;
        }

        /* Chiều ngang giao diện trên máy tính chuẩn 95% kích thước màn hình */
        .site-container {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 12px;
            padding-right: 12px;
        }
        @media (min-width: 640px) {
            .site-container {
                padding-left: 16px;
                padding-right: 16px;
            }
        }
        @media (min-width: 1024px) {
            .site-container {
                width: 95%;
                max-width: 95%;
                padding-left: 0;
                padding-right: 0;
            }
        }

        /* Menu Dropdown kiểu Flatsome mượt mà, không gây tràn ngang */
        .nav-item {
            position: relative;
        }
        .nav-dropdown {
            opacity: 0;
            visibility: hidden;
            transform: translateY(8px);
            transition: opacity 0.18s ease, transform 0.18s ease, visibility 0.18s ease;
        }
        .nav-item:hover > .nav-dropdown,
        .nav-item:focus-within > .nav-dropdown {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }

        /* Tiêu đề Section phong cách Flatsome (UX Builder Section Title) */
        .flatsome-title {
            display: flex;
            align-items: center;
            justify-content: space-between;
            border-bottom: 2px solid #E2E8F0;
            padding-bottom: 10px;
            margin-bottom: 20px;
            position: relative;
        }
        .flatsome-title h2 {
            position: relative;
            display: inline-block;
            color: #0F2A4A;
            font-weight: 800;
            text-transform: uppercase;
            letter-spacing: 0.02em;
        }
        .flatsome-title h2::after {
            content: '';
            position: absolute;
            left: 0;
            bottom: -12px;
            width: 100%;
            height: 2px;
            background-color: #D97706;
        }

        /* Hiệu ứng nhịp nhẹ cho nút Hotline nổi */
        @keyframes pulseRing {
            0% { transform: scale(0.95); opacity: 0.7; }
            70% { transform: scale(1.22); opacity: 0; }
            100% { transform: scale(1.22); opacity: 0; }
        }
        .pulse-ring::before {
            content: '';
            position: absolute;
            inset: 0;
            border-radius: 9999px;
            background-color: #DC2626;
            animation: pulseRing 2s infinite;
            z-index: -1;
        }

        /* Đảm bảo ảnh tỉ lệ đồng đều, sắc nét */
        .product-img-wrap {
            aspect-ratio: 4 / 3;
            overflow: hidden;
            background-color: #F1F5F9;
        }
        .product-img-wrap img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.35s ease;
        }
        .product-card:hover .product-img-wrap img {
            transform: scale(1.05);
        }
    </style>
</head>
<body class="bg-white text-slate-800">

    <!-- ========================================================= -->
    <!-- HEADER: HÀNG TRÊN (LOGO GỌN + TÌM KIẾM + GIỎ HÀNG)        -->
    <!--         HÀNG DƯỚI (THANH DANH MỤC 1 HÀNG TINH GỌN)        -->
    <!--         KHÔNG CÓ NÚT GỌI NGAY, KHÔNG CÓ THANH UXBUILDER   -->
    <!-- ========================================================= -->
    <header class="sticky top-0 z-40 w-full bg-white shadow-sm border-b border-slate-200">
        <!-- Hàng 1: Logo - Tìm kiếm - Giỏ hàng -->
        <div class="site-container py-2.5 sm:py-3">
            <div class="flex items-center justify-between gap-2 sm:gap-4 lg:gap-6">

                <!-- Nút mở menu trên điện thoại -->
                <button id="openMobileMenuBtn" type="button" aria-label="Mở danh mục" class="lg:hidden flex items-center justify-center w-10 h-10 rounded-lg border border-slate-200 text-brand-navy hover:bg-slate-50 active:bg-slate-100 shrink-0">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16"/>
                    </svg>
                </button>

                <!-- Logo Công Ty Chuyên Nghiệp (Đã thu gọn tinh tế) -->
                <a href="#trang-chu" class="flex items-center gap-2 shrink-0 group focus:outline-none" aria-label="Trang chủ Phát Gia Bảo">
                    <!-- Biểu tượng SVG Vector: Khung lục giác kết cấu thép + Chữ PGB -->
                    <svg class="w-9 h-9 sm:w-10 sm:h-10 shrink-0" viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg">
                        <rect width="64" height="64" rx="12" fill="#0F2A4A"/>
                        <path d="M32 9L52 20.5V43.5L32 55L12 43.5V20.5L32 9Z" stroke="#D97706" stroke-width="3.2"/>
                        <path d="M21 43V21H34.5C39.2 21 42 23.8 42 28.2C42 32.5 39.2 35.2 34.5 35.2H27V43H21ZM27 30.5H33.8C35.5 30.5 36.6 29.6 36.6 28.1C36.6 26.7 35.5 25.8 33.8 25.8H27V30.5Z" fill="#FFFFFF"/>
                        <path d="M35 43L46 32V43H35Z" fill="#D97706"/>
                    </svg>
                    <div class="leading-tight">
                        <div class="text-sm sm:text-base font-extrabold tracking-tight text-brand-navy group-hover:text-brand-amber transition-colors whitespace-nowrap">
                            PHÁT GIA BẢO
                        </div>
                        <div class="text-[9px] sm:text-[10px] font-semibold tracking-wider text-brand-amber uppercase whitespace-nowrap">
                            Xây Dựng &amp; Cơ Khí
                        </div>
                    </div>
                </a>

                <!-- Thanh tìm kiếm sản phẩm (Hiển thị máy tính & tablet) -->
                <div class="hidden sm:flex flex-1 max-w-xl mx-auto min-w-0">
                    <form id="desktopSearchForm" class="relative w-full flex items-center">
                        <input id="desktopSearchInput" type="text" placeholder="Tìm cửa cổng sắt, mái tôn, cầu thang, nhà tiền chế..." class="w-full h-10 pl-4 pr-11 text-sm rounded-lg border border-slate-300 bg-slate-50 focus:bg-white focus:border-brand-navy focus:ring-2 focus:ring-brand-navy/15 outline-none transition-all">
                        <button type="submit" aria-label="Tìm kiếm" class="absolute right-1.5 top-1/2 -translate-y-1/2 w-8 h-8 flex items-center justify-center rounded-md bg-brand-navy text-white hover:bg-brand-amber transition-colors">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m1.85-5.15a7 7 0 11-14 0 7 7 0 0114 0z"/>
                            </svg>
                        </button>
                    </form>
                </div>

                <!-- Cụm nút bên phải: Tìm kiếm (mobile) & Giỏ hàng (KHÔNG có nút Gọi ngay) -->
                <div class="flex items-center gap-2 shrink-0">
                    <!-- Nút bật ô tìm kiếm nhanh trên điện thoại -->
                    <button id="toggleMobileSearchBtn" type="button" aria-label="Tìm kiếm" class="sm:hidden flex items-center justify-center w-10 h-10 rounded-lg border border-slate-200 text-brand-navy hover:bg-slate-50">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m1.85-5.15a7 7 0 11-14 0 7 7 0 0114 0z"/>
                        </svg>
                    </button>

                    <!-- Nút Giỏ hàng -->
                    <button id="openCartBtn" type="button" class="relative flex items-center gap-2 h-10 px-3 sm:px-4 rounded-lg bg-brand-navy text-white hover:bg-brand-amber transition-colors font-semibold text-xs sm:text-sm shrink-0">
                        <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z"/>
                        </svg>
                        <span class="hidden sm:inline whitespace-nowrap">Giỏ hàng</span>
                        <span id="cartCountBadge" class="inline-flex items-center justify-center min-w-[20px] h-5 px-1.5 text-[11px] font-bold rounded-full bg-brand-amber text-white border border-white/30">0</span>
                    </button>
                </div>
            </div>

            <!-- Thanh tìm kiếm trượt xuống trên điện thoại -->
            <div id="mobileSearchWrap" class="hidden sm:hidden mt-2.5 pt-2.5 border-t border-slate-100">
                <form id="mobileSearchForm" class="relative w-full flex items-center">
                    <input id="mobileSearchInput" type="text" placeholder="Tìm sản phẩm cơ khí..." class="w-full h-10 pl-3.5 pr-11 text-sm rounded-lg border border-slate-300 bg-slate-50 focus:bg-white focus:border-brand-navy outline-none">
                    <button type="submit" aria-label="Tìm" class="absolute right-1.5 top-1/2 -translate-y-1/2 w-8 h-8 flex items-center justify-center rounded-md bg-brand-navy text-white">
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m1.85-5.15a7 7 0 11-14 0 7 7 0 0114 0z"/>
                        </svg>
                    </button>
                </form>
            </div>
        </div>

        <!-- Hàng 2: Thanh Danh Mục Máy Tính (Chữ nhỏ gọn, không bao giờ gãy dòng tên danh mục) -->
        <nav class="hidden lg:block w-full bg-brand-navy border-t border-brand-navyLight" aria-label="Danh mục chính">
            <div class="site-container">
                <ul class="flex flex-wrap xl:flex-nowrap items-center justify-center gap-x-1 xl:gap-x-1.5 py-1.5 text-[11.5px] xl:text-[12px] font-semibold text-white">
                    <li class="nav-item shrink-0">
                        <a href="#trang-chu" class="block px-2 py-2 rounded hover:bg-brand-amber transition-colors whitespace-nowrap">Trang chủ</a>
                    </li>
                    <li class="nav-item shrink-0">
                        <a href="#gioi-thieu" class="block px-2 py-2 rounded hover:bg-brand-amber transition-colors whitespace-nowrap">Giới thiệu</a>
                    </li>

                    <!-- Cửa & Cổng Cơ Khí -->
                    <li class="nav-item shrink-0">
                        <a href="#cua-cong-co-khi" class="flex items-center gap-1 px-2 py-2 rounded hover:bg-brand-amber transition-colors whitespace-nowrap">
                            <span>Cửa &amp; Cổng Cơ Khí</span>
                            <svg class="w-3 h-3 opacity-80" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                        </a>
                        <div class="nav-dropdown absolute left-0 top-full pt-1 w-64 z-50">
                            <ul class="bg-white text-slate-800 rounded-lg shadow-xl border border-slate-200 py-1.5 text-xs font-medium">
                                <li><a href="#cua-cong-co-khi" class="block px-4 py-2.5 hover:bg-brand-surface hover:text-brand-amber transition-colors">Cửa cổng sắt nghệ thuật</a></li>
                                <li><a href="#cua-cong-co-khi" class="block px-4 py-2.5 hover:bg-brand-surface hover:text-brand-amber transition-colors">Cửa đi sắt hộp, cửa kính khung thép</a></li>
                                <li><a href="#cua-cong-co-khi" class="block px-4 py-2.5 hover:bg-brand-surface hover:text-brand-amber transition-colors">Cửa cuốn, cửa kéo</a></li>
                            </ul>
                        </div>
                    </li>

                    <!-- Mái Che & Khung Nhà Xưởng -->
                    <li class="nav-item shrink-0">
                        <a href="#mai-che-nha-xuong" class="flex items-center gap-1 px-2 py-2 rounded hover:bg-brand-amber transition-colors whitespace-nowrap">
                            <span>Mái Che &amp; Khung Nhà Xưởng</span>
                            <svg class="w-3 h-3 opacity-80" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                        </a>
                        <div class="nav-dropdown absolute left-0 top-full pt-1 w-72 z-50">
                            <ul class="bg-white text-slate-800 rounded-lg shadow-xl border border-slate-200 py-1.5 text-xs font-medium">
                                <li><a href="#mai-che-nha-xuong" class="block px-4 py-2.5 hover:bg-brand-surface hover:text-brand-amber transition-colors">Mái hiên, mái vòm, mái bạt kéo</a></li>
                                <li><a href="#mai-che-nha-xuong" class="block px-4 py-2.5 hover:bg-brand-surface hover:text-brand-amber transition-colors">Mái tôn chống nóng, mái kính lấy sáng khung sắt/thép</a></li>
                                <li><a href="#mai-che-nha-xuong" class="block px-4 py-2.5 hover:bg-brand-surface hover:text-brand-amber transition-colors">Thi công nhà khung thép dân dụng, nhà tiền chế nhỏ</a></li>
                            </ul>
                        </div>
                    </li>

                    <!-- Cầu Thang & Lan Can -->
                    <li class="nav-item shrink-0">
                        <a href="#cau-thang-lan-can" class="flex items-center gap-1 px-2 py-2 rounded hover:bg-brand-amber transition-colors whitespace-nowrap">
                            <span>Cầu Thang &amp; Lan Can</span>
                            <svg class="w-3 h-3 opacity-80" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                        </a>
                        <div class="nav-dropdown absolute left-0 top-full pt-1 w-72 z-50">
                            <ul class="bg-white text-slate-800 rounded-lg shadow-xl border border-slate-200 py-1.5 text-xs font-medium">
                                <li><a href="#cau-thang-lan-can" class="block px-4 py-2.5 hover:bg-brand-surface hover:text-brand-amber transition-colors">Cầu thang sắt thoát hiểm, cầu thang xương cá</a></li>
                                <li><a href="#cau-thang-lan-can" class="block px-4 py-2.5 hover:bg-brand-surface hover:text-brand-amber transition-colors">Lan can ban công sắt mỹ thuật, lan can kính tay vịn thép/inox</a></li>
                            </ul>
                        </div>
                    </li>

                    <!-- Hàng Rào & Khung Bảo Vệ -->
                    <li class="nav-item shrink-0">
                        <a href="#hang-rao-bao-ve" class="flex items-center gap-1 px-2 py-2 rounded hover:bg-brand-amber transition-colors whitespace-nowrap">
                            <span>Hàng Rào &amp; Khung Bảo Vệ</span>
                            <svg class="w-3 h-3 opacity-80" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                        </a>
                        <div class="nav-dropdown absolute left-0 top-full pt-1 w-64 z-50">
                            <ul class="bg-white text-slate-800 rounded-lg shadow-xl border border-slate-200 py-1.5 text-xs font-medium">
                                <li><a href="#hang-rao-bao-ve" class="block px-4 py-2.5 hover:bg-brand-surface hover:text-brand-amber transition-colors">Hàng rào sắt chống trộm, hàng rào nghệ thuật</a></li>
                                <li><a href="#hang-rao-bao-ve" class="block px-4 py-2.5 hover:bg-brand-surface hover:text-brand-amber transition-colors">Khung bảo vệ cửa sổ, chuồng cọp ban công</a></li>
                            </ul>
                        </div>
                    </li>

                    <!-- Cơ Khí Dân Dụng Theo Yêu Cầu -->
                    <li class="nav-item shrink-0">
                        <a href="#co-khi-theo-yeu-cau" class="flex items-center gap-1 px-2 py-2 rounded hover:bg-brand-amber transition-colors whitespace-nowrap">
                            <span>Cơ Khí Dân Dụng Theo Yêu Cầu</span>
                            <svg class="w-3 h-3 opacity-80" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                        </a>
                        <div class="nav-dropdown absolute right-0 top-full pt-1 w-72 z-50">
                            <ul class="bg-white text-slate-800 rounded-lg shadow-xl border border-slate-200 py-1.5 text-xs font-medium">
                                <li><a href="#co-khi-theo-yeu-cau" class="block px-4 py-2.5 hover:bg-brand-surface hover:text-brand-amber transition-colors">Gia công kệ sắt, bàn ghế khung sắt mặt gỗ, nội thất công nghiệp</a></li>
                                <li><a href="#co-khi-theo-yeu-cau" class="block px-4 py-2.5 hover:bg-brand-surface hover:text-brand-amber transition-colors">Các hạng mục cơ khí đặc thù khác theo bản vẽ kiến trúc sư/khách hàng</a></li>
                            </ul>
                        </div>
                    </li>

                    <li class="nav-item shrink-0">
                        <a href="#cong-trinh" class="block px-2 py-2 rounded hover:bg-brand-amber transition-colors whitespace-nowrap">Công trình</a>
                    </li>
                    <li class="nav-item shrink-0">
                        <a href="#bao-gia" class="block px-2 py-2 rounded hover:bg-brand-amber transition-colors whitespace-nowrap">Báo giá</a>
                    </li>
                    <li class="nav-item shrink-0">
                        <a href="#tin-tuc" class="block px-2 py-2 rounded hover:bg-brand-amber transition-colors whitespace-nowrap">Tin tức</a>
                    </li>
                    <li class="nav-item shrink-0">
                        <a href="#lien-he" class="block px-2 py-2 rounded hover:bg-brand-amber transition-colors whitespace-nowrap">Liên hệ</a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- Thanh danh mục cuộn gọn trên điện thoại (hiển thị đẹp, không tràn trang) -->
        <div class="lg:hidden w-full bg-brand-navy text-white border-t border-brand-navyLight">
            <div class="flex items-center overflow-x-auto gap-1.5 px-3 py-2 text-[11.5px] font-semibold" style="scrollbar-width: none;">
                <a href="#cua-cong-co-khi" class="px-2.5 py-1.5 rounded bg-white/10 hover:bg-brand-amber whitespace-nowrap shrink-0">Cửa &amp; Cổng</a>
                <a href="#mai-che-nha-xuong" class="px-2.5 py-1.5 rounded bg-white/10 hover:bg-brand-amber whitespace-nowrap shrink-0">Mái Che &amp; Nhà Xưởng</a>
                <a href="#cau-thang-lan-can" class="px-2.5 py-1.5 rounded bg-white/10 hover:bg-brand-amber whitespace-nowrap shrink-0">Cầu Thang &amp; Lan Can</a>
                <a href="#hang-rao-bao-ve" class="px-2.5 py-1.5 rounded bg-white/10 hover:bg-brand-amber whitespace-nowrap shrink-0">Hàng Rào &amp; Khung</a>
                <a href="#co-khi-theo-yeu-cau" class="px-2.5 py-1.5 rounded bg-white/10 hover:bg-brand-amber whitespace-nowrap shrink-0">Cơ Khí Yêu Cầu</a>
                <a href="#cong-trinh" class="px-2.5 py-1.5 rounded bg-white/10 hover:bg-brand-amber whitespace-nowrap shrink-0">Công trình</a>
                <a href="#bao-gia" class="px-2.5 py-1.5 rounded bg-white/10 hover:bg-brand-amber whitespace-nowrap shrink-0">Báo giá</a>
                <a href="#tin-tuc" class="px-2.5 py-1.5 rounded bg-white/10 hover:bg-brand-amber whitespace-nowrap shrink-0">Tin tức</a>
                <a href="#lien-he" class="px-2.5 py-1.5 rounded bg-white/10 hover:bg-brand-amber whitespace-nowrap shrink-0">Liên hệ</a>
            </div>
        </div>
    </header>

    <!-- ========================================================= -->
    <!-- MENU TRƯỢT TRÊN ĐIỆN THOẠI (FLATSOME OFF-CANVAS DRAWER)   -->
    <!-- ========================================================= -->
    <div id="mobileMenuOverlay" class="fixed inset-0 z-50 bg-slate-900/60 hidden transition-opacity"></div>
    <aside id="mobileMenuDrawer" class="fixed top-0 left-0 z-50 h-full w-[84%] max-w-[320px] bg-white shadow-2xl transform -translate-x-full transition-transform duration-300 flex flex-col">
        <div class="flex items-center justify-between px-4 py-3.5 bg-brand-navy text-white">
            <div class="font-extrabold text-sm tracking-wide">DANH MỤC PHÁT GIA BẢO</div>
            <button id="closeMobileMenuBtn" type="button" aria-label="Đóng danh mục" class="w-8 h-8 flex items-center justify-center rounded-lg bg-white/10 hover:bg-brand-amber">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
            </button>
        </div>
        <div class="flex-1 overflow-y-auto divide-y divide-slate-100 text-sm font-semibold text-brand-navy">
            <a href="#trang-chu" class="mobile-nav-link block px-4 py-3 hover:bg-brand-surface">Trang chủ</a>
            <a href="#gioi-thieu" class="mobile-nav-link block px-4 py-3 hover:bg-brand-surface">Giới thiệu</a>

            <!-- Accordion: Cửa & Cổng Cơ Khí -->
            <div>
                <button type="button" class="mobile-accordion-btn w-full flex items-center justify-between px-4 py-3 hover:bg-brand-surface text-left">
                    <span>Cửa &amp; Cổng Cơ Khí</span>
                    <svg class="w-4 h-4 transition-transform" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                </button>
                <div class="hidden bg-slate-50 text-xs font-medium text-slate-700 divide-y divide-slate-100">
                    <a href="#cua-cong-co-khi" class="mobile-nav-link block pl-7 pr-4 py-2.5">Cửa cổng sắt nghệ thuật</a>
                    <a href="#cua-cong-co-khi" class="mobile-nav-link block pl-7 pr-4 py-2.5">Cửa đi sắt hộp, cửa kính khung thép</a>
                    <a href="#cua-cong-co-khi" class="mobile-nav-link block pl-7 pr-4 py-2.5">Cửa cuốn, cửa kéo</a>
                </div>
            </div>

            <!-- Accordion: Mái Che & Khung Nhà Xưởng -->
            <div>
                <button type="button" class="mobile-accordion-btn w-full flex items-center justify-between px-4 py-3 hover:bg-brand-surface text-left">
                    <span>Mái Che &amp; Khung Nhà Xưởng</span>
                    <svg class="w-4 h-4 transition-transform" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                </button>
                <div class="hidden bg-slate-50 text-xs font-medium text-slate-700 divide-y divide-slate-100">
                    <a href="#mai-che-nha-xuong" class="mobile-nav-link block pl-7 pr-4 py-2.5">Mái hiên, mái vòm, mái bạt kéo</a>
                    <a href="#mai-che-nha-xuong" class="mobile-nav-link block pl-7 pr-4 py-2.5">Mái tôn chống nóng, mái kính lấy sáng</a>
                    <a href="#mai-che-nha-xuong" class="mobile-nav-link block pl-7 pr-4 py-2.5">Thi công nhà khung thép dân dụng, nhà tiền chế nhỏ</a>
                </div>
            </div>

            <!-- Accordion: Cầu Thang & Lan Can -->
            <div>
                <button type="button" class="mobile-accordion-btn w-full flex items-center justify-between px-4 py-3 hover:bg-brand-surface text-left">
                    <span>Cầu Thang &amp; Lan Can</span>
                    <svg class="w-4 h-4 transition-transform" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                </button>
                <div class="hidden bg-slate-50 text-xs font-medium text-slate-700 divide-y divide-slate-100">
                    <a href="#cau-thang-lan-can" class="mobile-nav-link block pl-7 pr-4 py-2.5">Cầu thang sắt thoát hiểm, cầu thang xương cá</a>
                    <a href="#cau-thang-lan-can" class="mobile-nav-link block pl-7 pr-4 py-2.5">Lan can ban công sắt mỹ thuật, lan can kính tay vịn thép/inox</a>
                </div>
            </div>

            <!-- Accordion: Hàng Rào & Khung Bảo Vệ -->
            <div>
                <button type="button" class="mobile-accordion-btn w-full flex items-center justify-between px-4 py-3 hover:bg-brand-surface text-left">
                    <span>Hàng Rào &amp; Khung Bảo Vệ</span>
                    <svg class="w-4 h-4 transition-transform" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                </button>
                <div class="hidden bg-slate-50 text-xs font-medium text-slate-700 divide-y divide-slate-100">
                    <a href="#hang-rao-bao-ve" class="mobile-nav-link block pl-7 pr-4 py-2.5">Hàng rào sắt chống trộm, hàng rào nghệ thuật</a>
                    <a href="#hang-rao-bao-ve" class="mobile-nav-link block pl-7 pr-4 py-2.5">Khung bảo vệ cửa sổ, chuồng cọp ban công</a>
                </div>
            </div>

            <!-- Accordion: Cơ Khí Dân Dụng Theo Yêu Cầu -->
            <div>
                <button type="button" class="mobile-accordion-btn w-full flex items-center justify-between px-4 py-3 hover:bg-brand-surface text-left">
                    <span>Cơ Khí Dân Dụng Theo Yêu Cầu</span>
                    <svg class="w-4 h-4 transition-transform" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                </button>
                <div class="hidden bg-slate-50 text-xs font-medium text-slate-700 divide-y divide-slate-100">
                    <a href="#co-khi-theo-yeu-cau" class="mobile-nav-link block pl-7 pr-4 py-2.5">Gia công kệ sắt, bàn ghế khung sắt mặt gỗ, nội thất công nghiệp</a>
                    <a href="#co-khi-theo-yeu-cau" class="mobile-nav-link block pl-7 pr-4 py-2.5">Hạng mục cơ khí đặc thù theo bản vẽ kiến trúc sư/khách hàng</a>
                </div>
            </div>

            <a href="#cong-trinh" class="mobile-nav-link block px-4 py-3 hover:bg-brand-surface">Công trình</a>
            <a href="#bao-gia" class="mobile-nav-link block px-4 py-3 hover:bg-brand-surface">Báo giá</a>
            <a href="#tin-tuc" class="mobile-nav-link block px-4 py-3 hover:bg-brand-surface">Tin tức</a>
            <a href="#lien-he" class="mobile-nav-link block px-4 py-3 hover:bg-brand-surface">Liên hệ</a>
        </div>
        <div class="p-4 bg-brand-surface border-t border-slate-200 text-xs text-slate-600">
            <div class="font-bold text-brand-navy">CÔNG TY TNHH XD - TM PHÁT GIA BẢO</div>
            <div class="mt-1">222/16 Trần Đại Nghĩa, Ngũ Hành Sơn, Đà Nẵng</div>
            <div class="mt-1 font-bold text-brand-amber">Hotline: 0935.139.512</div>
        </div>
    </aside>

    <!-- ========================================================= -->
    <!-- MAIN CONTENT                                              -->
    <!-- ========================================================= -->
    <main id="trang-chu" class="w-full overflow-x-hidden">

        <!-- ===================================================== -->
        <!-- SECTION 1: 2 BANNER TỰ TRƯỢT KÍCH THƯỚC BẰNG NHAU     -->
        <!-- Chữ & ảnh nằm gọn bên trong banner, cách xa viền ảnh  -->
        <!-- Hiển thị trọn vẹn chữ trên cả điện thoại và máy tính  -->
        <!-- ===================================================== -->
        <section class="site-container pt-3 sm:pt-4 pb-6">
            <div id="heroSlider" class="relative w-full overflow-hidden rounded-xl shadow-md bg-brand-navy border border-slate-200">
                <!-- Track chứa đúng 2 slide có chiều cao bằng nhau tuyệt đối -->
                <div id="sliderTrack" class="flex transition-transform duration-700 ease-in-out">

                    <!-- BANNER 1 -->
                    <div class="w-full shrink-0 flex items-stretch bg-gradient-to-br from-brand-navy via-brand-navyLight to-brand-navyDark text-white">
                        <div class="w-full grid grid-cols-1 md:grid-cols-12 items-center gap-5 sm:gap-8 px-7 py-8 sm:px-14 sm:py-11 lg:px-20 lg:py-14">
                            <!-- Nội dung chữ cách xa viền banner, không thiếu chữ trên mobile -->
                            <div class="md:col-span-7 space-y-3 sm:space-y-4">
                                <p class="text-[11px] sm:text-xs font-bold uppercase tracking-widest text-amber-400">
                                    CÔNG TY TNHH XÂY DỰNG - THƯƠNG MẠI PHÁT GIA BẢO
                                </p>
                                <h1 class="text-xl sm:text-3xl lg:text-4xl font-extrabold leading-snug text-white">
                                    Thi Công Cơ Khí Dân Dụng &amp; Cửa Cổng Sắt Nghệ Thuật Tại Đà Nẵng
                                </h1>
                                <p class="text-xs sm:text-sm lg:text-base text-slate-200 leading-relaxed max-w-2xl">
                                    Chuyên gia công cửa cổng sắt mỹ thuật, cầu thang, lan can, hàng rào và khung bảo vệ chuẩn kỹ thuật, bền đẹp vượt thời gian với báo giá trực tiếp tại xưởng.
                                </p>
                                <div class="pt-1 flex flex-wrap items-center gap-3">
                                    <a href="#yeu-cau-bao-gia" class="inline-flex items-center justify-center px-5 py-2.5 rounded-lg bg-brand-amber hover:bg-brand-amberHover text-white font-bold text-xs sm:text-sm transition-colors shadow-sm">
                                        Nhận Báo Giá Miễn Phí
                                    </a>
                                    <a href="#cua-cong-co-khi" class="inline-flex items-center justify-center px-5 py-2.5 rounded-lg bg-white/10 hover:bg-white/20 text-white border border-white/30 font-semibold text-xs sm:text-sm transition-colors">
                                        Xem Sản Phẩm
                                    </a>
                                </div>
                            </div>
                            <!-- Hình ảnh nằm gọn bên trong khung banner, cách xa viền -->
                            <div class="md:col-span-5">
                                <div class="rounded-xl overflow-hidden border-2 border-white/20 shadow-lg aspect-[16/10] bg-brand-navyDark">
                                    <img data-drive-id="1yQLMmEfLmMn1oeWYh097cYkVDc7hXmwz" src="https://drive.google.com/thumbnail?id=1yQLMmEfLmMn1oeWYh097cYkVDc7hXmwz&sz=w1000" alt="Thi công cửa cổng sắt nghệ thuật Phát Gia Bảo Đà Nẵng" class="w-full h-full object-cover" onerror="handleImgFallback(this, '1yQLMmEfLmMn1oeWYh097cYkVDc7hXmwz', 'Cua Cong Sat Nghe Thuat')">
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- BANNER 2 -->
                    <div class="w-full shrink-0 flex items-stretch bg-gradient-to-br from-brand-navyDark via-brand-navy to-brand-navyLight text-white">
                        <div class="w-full grid grid-cols-1 md:grid-cols-12 items-center gap-5 sm:gap-8 px-7 py-8 sm:px-14 sm:py-11 lg:px-20 lg:py-14">
                            <!-- Nội dung chữ cách xa viền banner, bố cục đồng nhất 100% với Banner 1 -->
                            <div class="md:col-span-7 space-y-3 sm:space-y-4">
                                <p class="text-[11px] sm:text-xs font-bold uppercase tracking-widest text-amber-400">
                                    PHATGIABAO.COM • KHẢO SÁT TẬN NƠI ĐÀ NẴNG
                                </p>
                                <h2 class="text-xl sm:text-3xl lg:text-4xl font-extrabold leading-snug text-white">
                                    Nhà Thép Tiền Chế, Mái Tôn Chống Nóng &amp; Mái Che Trọn Gói
                                </h2>
                                <p class="text-xs sm:text-sm lg:text-base text-slate-200 leading-relaxed max-w-2xl">
                                    Thiết kế và lắp đặt nhà khung thép quán cafe, nhà hàng, mái hiên nhà phố, mái kính lấy sáng và đóng tôn chống thấm an toàn, đúng tiến độ cam kết.
                                </p>
                                <div class="pt-1 flex flex-wrap items-center gap-3">
                                    <a href="#cong-trinh" class="inline-flex items-center justify-center px-5 py-2.5 rounded-lg bg-brand-amber hover:bg-brand-amberHover text-white font-bold text-xs sm:text-sm transition-colors shadow-sm">
                                        Xem Dự Án Đà Nẵng
                                    </a>
                                    <a href="#bao-gia" class="inline-flex items-center justify-center px-5 py-2.5 rounded-lg bg-white/10 hover:bg-white/20 text-white border border-white/30 font-semibold text-xs sm:text-sm transition-colors">
                                        Xem Bảng Báo Giá
                                    </a>
                                </div>
                            </div>
                            <!-- Hình ảnh dự án thực tế nằm gọn bên trong banner -->
                            <div class="md:col-span-5">
                                <div class="rounded-xl overflow-hidden border-2 border-white/20 shadow-lg aspect-[16/10] bg-brand-navyDark">
                                    <img data-drive-id="1bWMUAfw8sdcM8yeQpxa6OivI0eBCO8HX" src="https://drive.google.com/thumbnail?id=1bWMUAfw8sdcM8yeQpxa6OivI0eBCO8HX&sz=w1000" alt="Thi công nhà thép tiền chế quán cafe nhà hàng Đà Nẵng" class="w-full h-full object-cover" onerror="handleImgFallback(this, '1bWMUAfw8sdcM8yeQpxa6OivI0eBCO8HX', 'Nha Thep Tien Che Da Nang')">
                                </div>
                            </div>
                        </div>
                    </div>

                </div>

                <!-- Nút điều hướng Trái / Phải đặt gọn sát mép, không đè chữ -->
                <button id="prevSlideBtn" type="button" aria-label="Banner trước" class="hidden sm:flex absolute left-2.5 top-1/2 -translate-y-1/2 w-9 h-9 rounded-full bg-black/35 hover:bg-brand-amber text-white items-center justify-center transition-colors z-10">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7"/></svg>
                </button>
                <button id="nextSlideBtn" type="button" aria-label="Banner tiếp theo" class="hidden sm:flex absolute right-2.5 top-1/2 -translate-y-1/2 w-9 h-9 rounded-full bg-black/35 hover:bg-brand-amber text-white items-center justify-center transition-colors z-10">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/></svg>
                </button>

                <!-- Chấm chỉ báo 2 banner -->
                <div class="absolute bottom-2.5 left-1/2 -translate-x-1/2 flex items-center gap-2 z-10">
                    <button type="button" data-slide="0" aria-label="Slide 1" class="slider-dot w-6 h-2 rounded-full bg-brand-amber transition-all"></button>
                    <button type="button" data-slide="1" aria-label="Slide 2" class="slider-dot w-2 h-2 rounded-full bg-white/50 hover:bg-white transition-all"></button>
                </div>
            </div>
        </section>

        <!-- Thanh hiển thị kết quả tìm kiếm (chỉ hiện khi người dùng nhập tìm kiếm) -->
        <section id="searchResultSection" class="site-container pb-8 hidden">
            <div class="bg-brand-surface border border-slate-200 rounded-xl p-4 sm:p-6">
                <div class="flex flex-wrap items-center justify-between gap-2 mb-4 pb-3 border-b border-slate-200">
                    <h2 class="text-sm sm:text-base font-extrabold text-brand-navy uppercase">
                        Kết quả tìm kiếm: <span id="searchKeywordText" class="text-brand-amber"></span>
                    </h2>
                    <button id="clearSearchBtn" type="button" class="text-xs font-semibold text-brand-navy hover:text-brand-amber underline">
                        Xóa tìm kiếm
                    </button>
                </div>
                <div id="searchResultGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-3 sm:gap-5"></div>
            </div>
        </section>

        <!-- ===================================================== -->
        <!-- SECTION 2: GIỚI THIỆU NGẮN (UX BUILDER ROW 2 CỘT)     -->
        <!-- ===================================================== -->
        <section id="gioi-thieu" class="site-container py-6 sm:py-8">
            <div class="bg-brand-surface rounded-xl border border-slate-200 p-5 sm:p-8">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
                    <div class="lg:col-span-7 space-y-3">
                        <div class="text-xs font-bold uppercase tracking-wider text-brand-amber">Về chúng tôi</div>
                        <h2 class="text-lg sm:text-2xl font-extrabold text-brand-navy leading-snug">
                            CÔNG TY TNHH XÂY DỰNG - THƯƠNG MẠI PHÁT GIA BẢO
                        </h2>
                        <p class="text-sm text-slate-600 leading-relaxed">
                            Với đội ngũ thợ cơ khí lành nghề cùng hệ thống máy móc gia công hiện đại tại <strong>222/16 Trần Đại Nghĩa, Phường Ngũ Hành Sơn, TP Đà Nẵng</strong>, Phát Gia Bảo chuyên tư vấn, thiết kế và thi công trọn gói các hạng mục cửa cổng sắt nghệ thuật, mái che, nhà thép tiền chế, cầu thang, lan can, hàng rào và gia công cơ khí dân dụng theo yêu cầu.
                        </p>
                        <p class="text-sm text-slate-600 leading-relaxed">
                            Chúng tôi cam kết sử dụng sắt thép đúng độ dày, mối hàn chắc chắn, sơn chống gỉ chuẩn kỹ thuật và bàn giao đúng tiến độ với mức chi phí hợp lý nhất cho mọi công trình nhà phố, quán cafe, nhà hàng và nhà xưởng tại Đà Nẵng.
                        </p>
                    </div>
                    <div class="lg:col-span-5 grid grid-cols-2 gap-3 sm:gap-4">
                        <div class="bg-white p-4 rounded-xl border border-slate-200">
                            <div class="w-9 h-9 rounded-lg bg-brand-navy text-white flex items-center justify-center mb-2.5">
                                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"/></svg>
                            </div>
                            <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Vật Tư Đúng Chuẩn</h3>
                            <p class="text-xs text-slate-500 mt-1">Thép hộp mạ kẽm, tôn chính hãng, độ dày minh bạch.</p>
                        </div>
                        <div class="bg-white p-4 rounded-xl border border-slate-200">
                            <div class="w-9 h-9 rounded-lg bg-brand-amber text-white flex items-center justify-center mb-2.5">
                                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
                            </div>
                            <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Giá Xưởng Trực Tiếp</h3>
                            <p class="text-xs text-slate-500 mt-1">Gia công tại xưởng, không qua trung gian, tối ưu chi phí.</p>
                        </div>
                        <div class="bg-white p-4 rounded-xl border border-slate-200">
                            <div class="w-9 h-9 rounded-lg bg-brand-navy text-white flex items-center justify-center mb-2.5">
                                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M14.7 6.3a1 1 0 000 1.4l1.6 1.6a1 1 0 001.4 0l3.77-3.77a6 6 0 01-7.94 7.94l-6.91 6.91a2.12 2.12 0 01-3-3l6.91-6.91a6 6 0 017.94-7.94l-3.76 3.76z"/></svg>
                            </div>
                            <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Thợ Tay Nghề Cao</h3>
                            <p class="text-xs text-slate-500 mt-1">Đường hàn sắc nét, thẩm mỹ cao, thi công an toàn.</p>
                        </div>
                        <div class="bg-white p-4 rounded-xl border border-slate-200">
                            <div class="w-9 h-9 rounded-lg bg-brand-amber text-white flex items-center justify-center mb-2.5">
                                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
                            </div>
                            <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Bảo Hành Chu Đáo</h3>
                            <p class="text-xs text-slate-500 mt-1">Hỗ trợ bảo trì nhanh chóng tận nơi khu vực Đà Nẵng.</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ===================================================== -->
        <!-- SECTION 3: DANH MỤC SẢN PHẨM (FLATSOME GRID SECTIONS) -->
        <!-- Chia 2 cột trên điện thoại, 4 cột trên máy tính       -->
        <!-- Hiển thị giá, giảm giá % góc trên bên trái sản phẩm   -->
        <!-- ===================================================== -->
        <div id="productSectionsContainer" class="site-container space-y-10 py-4">
            <!-- Nội dung 5 danh mục sản phẩm được render tự động từ dữ liệu chuẩn bằng JavaScript -->
        </div>

        <!-- ===================================================== -->
        <!-- SECTION 4: DỰ ÁN THỰC TẾ TẠI ĐÀ NẴNG (CÔNG TRÌNH)     -->
        <!-- ===================================================== -->
        <section id="cong-trinh" class="w-full bg-brand-surface border-y border-slate-200 py-10 mt-10">
            <div class="site-container">
                <div class="flatsome-title">
                    <h2 class="text-base sm:text-xl">Dự Án Thực Tế Tại Đà Nẵng</h2>
                    <a href="#yeu-cau-bao-gia" class="text-xs sm:text-sm font-semibold text-brand-amber hover:text-brand-navy whitespace-nowrap">Đặt lịch khảo sát &rarr;</a>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 sm:gap-5">
                    <!-- Dự án 1 -->
                    <article class="bg-white rounded-xl overflow-hidden border border-slate-200 shadow-sm hover:shadow-md transition-shadow flex flex-col">
                        <div class="aspect-[4/3] overflow-hidden bg-slate-100">
                            <img src="https://drive.google.com/thumbnail?id=1bWMUAfw8sdcM8yeQpxa6OivI0eBCO8HX&sz=w1000" alt="Nhà Thép Tiền Chế Cho Nhà Hàng, Quán Cafe Đà Nẵng" class="w-full h-full object-cover hover:scale-105 transition-transform duration-300" onerror="handleImgFallback(this, '1bWMUAfw8sdcM8yeQpxa6OivI0eBCO8HX', 'Nha Thep Tien Che Nha Hang Cafe')">
                        </div>
                        <div class="p-4 flex-1 flex flex-col">
                            <div class="text-[11px] font-bold text-brand-amber uppercase">Ngũ Hành Sơn, Đà Nẵng</div>
                            <h3 class="text-sm sm:text-base font-bold text-brand-navy mt-1 leading-snug">
                                Nhà Thép Tiền Chế Cho Nhà Hàng, Quán Cafe
                            </h3>
                            <p class="text-xs text-slate-600 mt-2 leading-relaxed flex-1">
                                Thi công khung kèo thép I, xà gồ mạ kẽm chịu lực cao, tối ưu không gian kinh doanh mở hiện đại và rút ngắn 50% thời gian xây dựng.
                            </p>
                        </div>
                    </article>

                    <!-- Dự án 2 -->
                    <article class="bg-white rounded-xl overflow-hidden border border-slate-200 shadow-sm hover:shadow-md transition-shadow flex flex-col">
                        <div class="aspect-[4/3] overflow-hidden bg-slate-100">
                            <img src="https://drive.google.com/thumbnail?id=155nmh-RIM23KN49B03gHr4rgz9HUROuZ&sz=w1000" alt="Thi công mái hiên nhà phố Đà Nẵng" class="w-full h-full object-cover hover:scale-105 transition-transform duration-300" onerror="handleImgFallback(this, '155nmh-RIM23KN49B03gHr4rgz9HUROuZ', 'Thi Cong Mai Hien Nha Pho')">
                        </div>
                        <div class="p-4 flex-1 flex flex-col">
                            <div class="text-[11px] font-bold text-brand-amber uppercase">Hải Châu, Đà Nẵng</div>
                            <h3 class="text-sm sm:text-base font-bold text-brand-navy mt-1 leading-snug">
                                Thi Công Mái Hiên Nhà Phố
                            </h3>
                            <p class="text-xs text-slate-600 mt-2 leading-relaxed flex-1">
                                Lắp đặt hệ mái hiên khung sắt sơn tĩnh điện chống gỉ kết hợp tấm che nắng mưa bền bỉ, tăng thẩm mỹ cho mặt tiền nhà phố.
                            </p>
                        </div>
                    </article>

                    <!-- Dự án 3 -->
                    <article class="bg-white rounded-xl overflow-hidden border border-slate-200 shadow-sm hover:shadow-md transition-shadow flex flex-col">
                        <div class="aspect-[4/3] overflow-hidden bg-slate-100">
                            <img src="https://drive.google.com/thumbnail?id=1CHJ-ykyrYvZTBD0K5igXwrhGhmxxpFy0&sz=w1000" alt="Thi công đóng tôn chống thấm Đà Nẵng" class="w-full h-full object-cover hover:scale-105 transition-transform duration-300" onerror="handleImgFallback(this, '1CHJ-ykyrYvZTBD0K5igXwrhGhmxxpFy0', 'Thi Cong Dong Ton Chong Tham')">
                        </div>
                        <div class="p-4 flex-1 flex flex-col">
                            <div class="text-[11px] font-bold text-brand-amber uppercase">Sơn Trà, Đà Nẵng</div>
                            <h3 class="text-sm sm:text-base font-bold text-brand-navy mt-1 leading-snug">
                                Thi Công Đóng Tôn Chống Thấm
                            </h3>
                            <p class="text-xs text-slate-600 mt-2 leading-relaxed flex-1">
                                Đóng tôn tường chống thấm dột mùa mưa bão miền Trung bằng tôn lạnh dày, gia cố khung xương chắc chắn, xử lý keo silicone kín tuyệt đối.
                            </p>
                        </div>
                    </article>

                    <!-- Dự án 4 -->
                    <article class="bg-white rounded-xl overflow-hidden border border-slate-200 shadow-sm hover:shadow-md transition-shadow flex flex-col">
                        <div class="aspect-[4/3] overflow-hidden bg-slate-100">
                            <img src="https://drive.google.com/thumbnail?id=1h5w6T6OysOgf0zCzjgbGemX5mAMXGqEW&sz=w1000" alt="Thi công cầu thang sắt Đà Nẵng" class="w-full h-full object-cover hover:scale-105 transition-transform duration-300" onerror="handleImgFallback(this, '1h5w6T6OysOgf0zCzjgbGemX5mAMXGqEW', 'Thi Cong Cau Thang Sat')">
                        </div>
                        <div class="p-4 flex-1 flex flex-col">
                            <div class="text-[11px] font-bold text-brand-amber uppercase">Cẩm Lệ, Đà Nẵng</div>
                            <h3 class="text-sm sm:text-base font-bold text-brand-navy mt-1 leading-snug">
                                Thi Công Cầu Thang Sắt
                            </h3>
                            <p class="text-xs text-slate-600 mt-2 leading-relaxed flex-1">
                                Gia công và lắp đặt cầu thang sắt kết cấu chịu lực vững chãi, thiết kế gọn gàng tiết kiệm diện tích, bậc chống trượt an toàn.
                            </p>
                        </div>
                    </article>
                </div>
            </div>
        </section>

        <!-- ===================================================== -->
        <!-- SECTION 5: BẢNG BÁO GIÁ THAM KHẢO (UX BUILDER TABLE)  -->
        <!-- ===================================================== -->
        <section id="bao-gia" class="site-container py-10">
            <div class="flatsome-title">
                <h2 class="text-base sm:text-xl">Bảng Báo Giá Cơ Khí Tham Khảo</h2>
                <a href="#yeu-cau-bao-gia" class="text-xs sm:text-sm font-semibold text-brand-amber hover:text-brand-navy whitespace-nowrap">Yêu cầu báo giá chi tiết &rarr;</a>
            </div>

            <div class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm">
                <div class="overflow-x-auto">
                    <table class="w-full text-left border-collapse text-xs sm:text-sm">
                        <thead>
                            <tr class="bg-brand-navy text-white">
                                <th class="py-3 px-4 font-bold">Hạng mục thi công</th>
                                <th class="py-3 px-4 font-bold">Quy cách vật tư tiêu chuẩn</th>
                                <th class="py-3 px-4 font-bold whitespace-nowrap">Đơn vị</th>
                                <th class="py-3 px-4 font-bold text-right whitespace-nowrap">Đơn giá ưu đãi</th>
                            </tr>
                        </thead>
                        <tbody class="divide-y divide-slate-200 text-slate-700">
                            <tr class="hover:bg-brand-surface">
                                <td class="py-3 px-4 font-semibold text-brand-navy">Cửa cổng sắt nghệ thuật / CNC</td>
                                <td class="py-3 px-4">Khung sắt hộp 40x80 dày 1.8mm, hoa văn uốn/cắt CNC, sơn 2 thành phần</td>
                                <td class="py-3 px-4">m²</td>
                                <td class="py-3 px-4 text-right font-bold text-brand-amber whitespace-nowrap">1.850.000đ - 2.900.000đ</td>
                            </tr>
                            <tr class="hover:bg-brand-surface">
                                <td class="py-3 px-4 font-semibold text-brand-navy">Cửa đi sắt hộp, cửa kính khung thép</td>
                                <td class="py-3 px-4">Sắt hộp mạ kẽm 40x80, kính cường lực 8mm - 10mm, phụ kiện đồng bộ</td>
                                <td class="py-3 px-4">m²</td>
                                <td class="py-3 px-4 text-right font-bold text-brand-amber whitespace-nowrap">1.150.000đ - 1.650.000đ</td>
                            </tr>
                            <tr class="hover:bg-brand-surface">
                                <td class="py-3 px-4 font-semibold text-brand-navy">Mái tôn chống nóng, đóng tôn chống thấm</td>
                                <td class="py-3 px-4">Khung kèo sắt mạ kẽm, tôn lạnh PU cách nhiệt Hoa Sen / Đông Á</td>
                                <td class="py-3 px-4">m²</td>
                                <td class="py-3 px-4 text-right font-bold text-brand-amber whitespace-nowrap">320.000đ - 540.000đ</td>
                            </tr>
                            <tr class="hover:bg-brand-surface">
                                <td class="py-3 px-4 font-semibold text-brand-navy">Nhà khung thép dân dụng, nhà tiền chế nhỏ</td>
                                <td class="py-3 px-4">Cột kèo thép tổ hợp / thép hình I, xà gồ C/hộp mạ kẽm, lắp dựng trọn gói</td>
                                <td class="py-3 px-4">m²</td>
                                <td class="py-3 px-4 text-right font-bold text-brand-amber whitespace-nowrap">1.450.000đ - 2.350.000đ</td>
                            </tr>
                            <tr class="hover:bg-brand-surface">
                                <td class="py-3 px-4 font-semibold text-brand-navy">Cầu thang sắt xương cá, cầu thang thoát hiểm</td>
                                <td class="py-3 px-4">Thép tấm chấn / thép hộp dày 2.0-5.0mm, bậc gỗ hoặc tôn gân chống trượt</td>
                                <td class="py-3 px-4">md</td>
                                <td class="py-3 px-4 text-right font-bold text-brand-amber whitespace-nowrap">1.350.000đ - 2.400.000đ</td>
                            </tr>
                            <tr class="hover:bg-brand-surface">
                                <td class="py-3 px-4 font-semibold text-brand-navy">Lan can ban công, hàng rào, khung bảo vệ</td>
                                <td class="py-3 px-4">Sắt đặc uốn mỹ thuật hoặc hộp mạ kẽm 20x40, sơn chống rỉ hoàn thiện</td>
                                <td class="py-3 px-4">m² / md</td>
                                <td class="py-3 px-4 text-right font-bold text-brand-amber whitespace-nowrap">580.000đ - 1.450.000đ</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
                <div class="px-4 py-3 bg-brand-surface text-xs text-slate-600 flex flex-wrap items-center justify-between gap-2">
                    <span>* Đơn giá có thể thay đổi theo khối lượng thực tế và độ dày vật tư. Miễn phí khảo sát, đo đạc tại Đà Nẵng.</span>
                    <a href="tel:0935139512" class="font-bold text-brand-navy hover:text-brand-amber">Tư vấn nhanh: 0935.139.512</a>
                </div>
            </div>
        </section>

        <!-- ===================================================== -->
        <!-- SECTION 6: DANH MỤC CÁC BÀI VIẾT / TIN TỨC TRANG CHỦ  -->
        <!-- Sử dụng đúng 3 ảnh bài viết công trình từ Google Drive-->
        <!-- ===================================================== -->
        <section id="tin-tuc" class="w-full bg-brand-surface border-y border-slate-200 py-10">
            <div class="site-container">
                <div class="flatsome-title">
                    <h2 class="text-base sm:text-xl">Tin Tức &amp; Bài Viết Công Trình</h2>
                    <!-- Bộ lọc danh mục bài viết trang chủ -->
                    <div class="flex flex-wrap items-center gap-1.5">
                        <button type="button" data-article-cat="all" class="article-filter-btn px-3 py-1 rounded-md text-xs font-semibold bg-brand-navy text-white transition-colors">Tất cả</button>
                        <button type="button" data-article-cat="cong-trinh" class="article-filter-btn px-3 py-1 rounded-md text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-amber transition-colors">Công trình</button>
                        <button type="button" data-article-cat="kinh-nghiem" class="article-filter-btn px-3 py-1 rounded-md text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-amber transition-colors">Kinh nghiệm</button>
                    </div>
                </div>

                <div id="articlesGrid" class="grid grid-cols-1 md:grid-cols-3 gap-5">
                    <!-- Bài viết sẽ được render từ mảng ARTICLES -->
                </div>
            </div>
        </section>

        <!-- ===================================================== -->
        <!-- SECTION 7: FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ           -->
        <!-- ===================================================== -->
        <section id="yeu-cau-bao-gia" class="site-container py-10">
            <div class="rounded-xl overflow-hidden bg-brand-navy text-white shadow-md">
                <div class="grid grid-cols-1 lg:grid-cols-12">
                    <!-- Cột thông tin cam kết -->
                    <div class="lg:col-span-5 p-6 sm:p-8 lg:p-10 bg-brand-navyDark flex flex-col justify-between space-y-6">
                        <div class="space-y-3">
                            <div class="text-xs font-bold uppercase tracking-widest text-amber-400">Hỗ trợ nhanh 24/7</div>
                            <h2 class="text-xl sm:text-2xl font-extrabold leading-snug">
                                Đăng Ký Khảo Sát &amp; Nhận Báo Giá Trực Tiếp Tại Xưởng
                            </h2>
                            <p class="text-sm text-slate-300 leading-relaxed">
                                Để lại thông tin hạng mục cần thi công, kỹ thuật viên Công ty Phát Gia Bảo sẽ liên hệ tư vấn mẫu mã, phương án kết cấu tối ưu và gửi bảng dự toán chi tiết trong vòng 15 phút.
                            </p>
                        </div>

                        <div class="space-y-3 text-sm border-t border-white/15 pt-5">
                            <div class="flex items-start gap-3">
                                <span class="w-8 h-8 rounded-lg bg-brand-amber/20 text-amber-400 flex items-center justify-center shrink-0">
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/></svg>
                                </span>
                                <div>
                                    <div class="text-xs text-slate-400">Hotline / Zalo kỹ thuật</div>
                                    <a href="tel:0935139512" class="font-bold text-base text-white hover:text-amber-400">0935.139.512</a>
                                </div>
                            </div>
                            <div class="flex items-start gap-3">
                                <span class="w-8 h-8 rounded-lg bg-brand-amber/20 text-amber-400 flex items-center justify-center shrink-0">
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/><path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/></svg>
                                </span>
                                <div>
                                    <div class="text-xs text-slate-400">Địa chỉ xưởng &amp; văn phòng</div>
                                    <div class="font-medium text-slate-200">222/16 Trần Đại Nghĩa, Phường Ngũ Hành Sơn, TP Đà Nẵng</div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Cột Form nhập yêu cầu -->
                    <div class="lg:col-span-7 p-6 sm:p-8 lg:p-10 bg-white text-slate-800">
                        <form id="quoteForm" class="space-y-4">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                                <div>
                                    <label for="qName" class="block text-xs font-bold text-brand-navy mb-1.5">Họ và tên *</label>
                                    <input id="qName" type="text" required placeholder="Nhập họ tên quý khách" class="w-full h-11 px-3.5 text-sm rounded-lg border border-slate-300 focus:border-brand-navy focus:ring-2 focus:ring-brand-navy/15 outline-none">
                                </div>
                                <div>
                                    <label for="qPhone" class="block text-xs font-bold text-brand-navy mb-1.5">Số điện thoại / Zalo *</label>
                                    <input id="qPhone" type="tel" required placeholder="Ví dụ: 0935..." class="w-full h-11 px-3.5 text-sm rounded-lg border border-slate-300 focus:border-brand-navy focus:ring-2 focus:ring-brand-navy/15 outline-none">
                                </div>
                            </div>

                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                                <div>
                                    <label for="qCategory" class="block text-xs font-bold text-brand-navy mb-1.5">Hạng mục cần báo giá</label>
                                    <select id="qCategory" class="w-full h-11 px-3.5 text-sm rounded-lg border border-slate-300 bg-white focus:border-brand-navy focus:ring-2 focus:ring-brand-navy/15 outline-none">
                                        <option value="Cửa & Cổng Cơ Khí">Cửa &amp; Cổng Cơ Khí</option>
                                        <option value="Mái Che & Khung Nhà Xưởng">Mái Che &amp; Khung Nhà Xưởng</option>
                                        <option value="Cầu Thang & Lan Can">Cầu Thang &amp; Lan Can</option>
                                        <option value="Hàng Rào & Khung Bảo Vệ">Hàng Rào &amp; Khung Bảo Vệ</option>
                                        <option value="Cơ Khí Dân Dụng Theo Yêu Cầu">Cơ Khí Dân Dụng Theo Yêu Cầu</option>
                                        <option value="Nhà Thép Tiền Chế / Đóng Tôn Chống Thấm">Nhà Thép Tiền Chế / Đóng Tôn Chống Thấm</option>
                                    </select>
                                </div>
                                <div>
                                    <label for="qAddress" class="block text-xs font-bold text-brand-navy mb-1.5">Khu vực thi công</label>
                                    <input id="qAddress" type="text" placeholder="Quận/Huyện tại Đà Nẵng hoặc lân cận" class="w-full h-11 px-3.5 text-sm rounded-lg border border-slate-300 focus:border-brand-navy focus:ring-2 focus:ring-brand-navy/15 outline-none">
                                </div>
                            </div>

                            <div>
                                <label for="qNote" class="block text-xs font-bold text-brand-navy mb-1.5">Nội dung yêu cầu / Kích thước dự kiến</label>
                                <textarea id="qNote" rows="3" placeholder="Mô tả sơ bộ diện tích, mẫu mong muốn hoặc thời gian dự kiến thi công..." class="w-full p-3.5 text-sm rounded-lg border border-slate-300 focus:border-brand-navy focus:ring-2 focus:ring-brand-navy/15 outline-none resize-none"></textarea>
                            </div>

                            <button type="submit" class="w-full sm:w-auto px-8 py-3 rounded-lg bg-brand-amber hover:bg-brand-amberHover text-white font-bold text-sm transition-colors shadow-sm">
                                Gửi Yêu Cầu Báo Giá Ngay
                            </button>
                        </form>
                    </div>
                </div>
            </div>
        </section>

        <!-- ===================================================== -->
        <!-- SECTION 8: GOOGLE MAP & FANPAGE FACEBOOK TRANG CHỦ    -->
        <!-- ===================================================== -->
        <section id="lien-he" class="w-full bg-brand-surface border-t border-slate-200 py-10">
            <div class="site-container">
                <div class="flatsome-title">
                    <h2 class="text-base sm:text-xl">Bản Đồ Đường Đi &amp; Fanpage Chính Thức</h2>
                    <span class="text-xs text-slate-500 hidden sm:inline">Kết nối trực tiếp với Phát Gia Bảo</span>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">
                    <!-- Bản đồ Google Map hiển thị trực tiếp ngoài trang chủ -->
                    <div class="lg:col-span-7 bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm flex flex-col">
                        <div class="px-4 py-3 border-b border-slate-100 flex flex-wrap items-center justify-between gap-2">
                            <div>
                                <h3 class="text-sm font-bold text-brand-navy">Bản Đồ Google Maps - Xưởng Phát Gia Bảo</h3>
                                <p class="text-xs text-slate-500">222/16 Trần Đại Nghĩa, Phường Ngũ Hành Sơn, TP Đà Nẵng</p>
                            </div>
                            <a href="https://www.google.com/maps/search/?api=1&query=222/16+Tr%E1%BA%A7n+%C4%90%E1%BA%A1i+Ngh%C4%A9a,+Ng%C5%A9+H%C3%A0nh+S%C6%A1n,+%C4%90%C3%A0+N%E1%BA%B5ng" target="_blank" rel="noopener noreferrer" class="text-xs font-bold text-brand-amber hover:underline whitespace-nowrap">
                                Mở chỉ đường &rarr;
                            </a>
                        </div>
                        <div class="w-full flex-1 min-h-[300px] sm:min-h-[350px] bg-slate-100">
                            <iframe
                                title="Bản đồ Công ty TNHH Xây Dựng - Thương Mại Phát Gia Bảo"
                                src="https://maps.google.com/maps?q=222%2F16%20Tr%E1%BA%A7n%20%C4%90%E1%BA%A1i%20Ngh%C4%A9a%2C%20Ng%C5%A9%20H%C3%A0nh%20S%C6%A1n%2C%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                                class="w-full h-full min-h-[300px] sm:min-h-[350px] border-0"
                                loading="lazy"
                                referrerpolicy="no-referrer-when-downgrade">
                            </iframe>
                        </div>
                    </div>

                    <!-- Fanpage Facebook hiển thị trực tiếp ngoài trang chủ -->
                    <div class="lg:col-span-5 bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm flex flex-col">
                        <div class="px-4 py-3 border-b border-slate-100 flex items-center justify-between gap-2">
                            <div class="flex items-center gap-2">
                                <span class="w-6 h-6 rounded-full bg-[#1877F2] text-white flex items-center justify-center shrink-0">
                                    <svg class="w-3.5 h-3.5 fill-current" viewBox="0 0 24 24"><path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z"/></svg>
                                </span>
                                <h3 class="text-sm font-bold text-brand-navy">Fanpage Facebook Chính Thức</h3>
                            </div>
                            <a href="https://www.facebook.com/profile.php?id=61584276807087" target="_blank" rel="noopener noreferrer" class="text-xs font-bold text-[#1877F2] hover:underline whitespace-nowrap">
                                Ghé thăm &rarr;
                            </a>
                        </div>

                        <!-- Khung nhúng Fanpage Facebook + Thẻ truy cập nhanh dự phòng -->
                        <div class="p-4 flex-1 flex flex-col justify-between gap-4">
                            <!-- Thẻ nhận diện Fanpage luôn hiển thị đẹp kể cả khi trình duyệt chặn cookie bên thứ 3 -->
                            <div class="rounded-xl border border-slate-200 overflow-hidden bg-slate-50">
                                <div class="h-24 bg-gradient-to-r from-brand-navy to-brand-navyLight relative p-3.5 flex items-end">
                                    <div class="flex items-center gap-3">
                                        <div class="w-14 h-14 rounded-xl bg-white p-1.5 shadow border border-slate-200 shrink-0 flex items-center justify-center">
                                            <svg class="w-full h-full" viewBox="0 0 64 64" fill="none">
                                                <rect width="64" height="64" rx="10" fill="#0F2A4A"/>
                                                <path d="M32 9L52 20.5V43.5L32 55L12 43.5V20.5L32 9Z" stroke="#D97706" stroke-width="3.2"/>
                                                <path d="M21 43V21H34.5C39.2 21 42 23.8 42 28.2C42 32.5 39.2 35.2 34.5 35.2H27V43H21ZM27 30.5H33.8C35.5 30.5 36.6 29.6 36.6 28.1C36.6 26.7 35.5 25.8 33.8 25.8H27V30.5Z" fill="#FFFFFF"/>
                                                <path d="M35 43L46 32V43H35Z" fill="#D97706"/>
                                            </svg>
                                        </div>
                                        <div class="text-white">
                                            <div class="text-sm font-bold leading-tight">Cơ Khí - Xây Dựng Phát Gia Bảo</div>
                                            <div class="text-[11px] text-amber-300 mt-0.5">Thi công cơ khí &amp; nhà thép Đà Nẵng</div>
                                        </div>
                                    </div>
                                </div>
                                <div class="p-3.5 flex items-center justify-between gap-2 bg-white">
                                    <span class="text-xs text-slate-600">Cập nhật hình ảnh công trình thực tế mỗi ngày</span>
                                    <a href="https://www.facebook.com/profile.php?id=61584276807087" target="_blank" rel="noopener noreferrer" class="px-3.5 py-2 rounded-lg bg-[#1877F2] hover:bg-blue-700 text-white text-xs font-bold whitespace-nowrap transition-colors">
                                        Theo dõi Trang
                                    </a>
                                </div>
                            </div>

                            <!-- Plugin nhúng chính thức của Facebook Page -->
                            <div class="w-full rounded-lg overflow-hidden border border-slate-200 bg-white flex justify-center">
                                <iframe
                                    title="Fanpage Facebook Công ty TNHH Xây Dựng - Thương Mại Phát Gia Bảo"
                                    src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fprofile.php%3Fid%3D61584276807087&tabs=timeline&width=420&height=210&small_header=true&adapt_container_width=true&hide_cover=false&show_facepile=true"
                                    width="100%"
                                    height="210"
                                    style="border:none;overflow:hidden;max-width:100%;"
                                    scrolling="no"
                                    frameborder="0"
                                    allowfullscreen="true"
                                    allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share">
                                </iframe>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- ========================================================= -->
    <!-- FOOTER CHUẨN FLATSOME 4 CỘT ĐỒNG BỘ MÀU LOGO              -->
    <!-- ========================================================= -->
    <footer class="w-full bg-brand-navyDark text-slate-300 pt-10 pb-6 border-t-4 border-brand-amber">
        <div class="site-container">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8 pb-8 border-b border-white/10">
                <!-- Cột 1: Thông tin công ty & Logo -->
                <div class="space-y-3">
                    <div class="flex items-center gap-2.5">
                        <svg class="w-9 h-9 shrink-0" viewBox="0 0 64 64" fill="none">
                            <rect width="64" height="64" rx="12" fill="#0F2A4A"/>
                            <path d="M32 9L52 20.5V43.5L32 55L12 43.5V20.5L32 9Z" stroke="#D97706" stroke-width="3.2"/>
                            <path d="M21 43V21H34.5C39.2 21 42 23.8 42 28.2C42 32.5 39.2 35.2 34.5 35.2H27V43H21ZM27 30.5H33.8C35.5 30.5 36.6 29.6 36.6 28.1C36.6 26.7 35.5 25.8 33.8 25.8H27V30.5Z" fill="#FFFFFF"/>
                            <path d="M35 43L46 32V43H35Z" fill="#D97706"/>
                        </svg>
                        <div>
                            <div class="text-sm font-extrabold text-white">PHÁT GIA BẢO</div>
                            <div class="text-[10px] font-semibold text-amber-400 uppercase">phatgiabao.com</div>
                        </div>
                    </div>
                    <p class="text-xs leading-relaxed text-slate-300">
                        <strong class="text-white">CÔNG TY TNHH XÂY DỰNG - THƯƠNG MẠI PHÁT GIA BẢO</strong><br>
                        MST: 0402266521<br>
                        Chuyên gia công cơ khí dân dụng, cửa cổng sắt nghệ thuật, mái che, nhà thép tiền chế uy tín tại Đà Nẵng.
                    </p>
                </div>

                <!-- Cột 2: Danh mục sản phẩm -->
                <div>
                    <h3 class="text-xs font-extrabold uppercase tracking-wider text-white mb-3 pb-2 border-b border-white/10">Danh Mục Sản Phẩm</h3>
                    <ul class="space-y-2 text-xs">
                        <li><a href="#cua-cong-co-khi" class="hover:text-amber-400 transition-colors">Cửa &amp; Cổng Cơ Khí</a></li>
                        <li><a href="#mai-che-nha-xuong" class="hover:text-amber-400 transition-colors">Mái Che &amp; Khung Nhà Xưởng</a></li>
                        <li><a href="#cau-thang-lan-can" class="hover:text-amber-400 transition-colors">Cầu Thang &amp; Lan Can</a></li>
                        <li><a href="#hang-rao-bao-ve" class="hover:text-amber-400 transition-colors">Hàng Rào &amp; Khung Bảo Vệ</a></li>
                        <li><a href="#co-khi-theo-yeu-cau" class="hover:text-amber-400 transition-colors">Cơ Khí Dân Dụng Theo Yêu Cầu</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Liên kết nhanh -->
                <div>
                    <h3 class="text-xs font-extrabold uppercase tracking-wider text-white mb-3 pb-2 border-b border-white/10">Thông Tin &amp; Hỗ Trợ</h3>
                    <ul class="space-y-2 text-xs">
                        <li><a href="#gioi-thieu" class="hover:text-amber-400 transition-colors">Giới thiệu công ty</a></li>
                        <li><a href="#cong-trinh" class="hover:text-amber-400 transition-colors">Công trình tại Đà Nẵng</a></li>
                        <li><a href="#bao-gia" class="hover:text-amber-400 transition-colors">Bảng báo giá mới nhất</a></li>
                        <li><a href="#tin-tuc" class="hover:text-amber-400 transition-colors">Tin tức &amp; kinh nghiệm cơ khí</a></li>
                        <li><a href="#yeu-cau-bao-gia" class="hover:text-amber-400 transition-colors">Đăng ký khảo sát miễn phí</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Thông tin liên hệ -->
                <div>
                    <h3 class="text-xs font-extrabold uppercase tracking-wider text-white mb-3 pb-2 border-b border-white/10">Thông Tin Liên Hệ</h3>
                    <ul class="space-y-2.5 text-xs">
                        <li class="flex items-start gap-2">
                            <span class="text-amber-400 font-bold">Địa chỉ:</span>
                            <span>222/16 Trần Đại Nghĩa, Phường Ngũ Hành Sơn, TP Đà Nẵng</span>
                        </li>
                        <li class="flex items-center gap-2">
                            <span class="text-amber-400 font-bold">Hotline:</span>
                            <a href="tel:0935139512" class="text-white font-bold hover:text-amber-400">0935.139.512</a>
                        </li>
                        <li class="flex items-center gap-2">
                            <span class="text-amber-400 font-bold">Website:</span>
                            <a href="https://phatgiabao.com" class="hover:text-amber-400">phatgiabao.com</a>
                        </li>
                        <li class="flex items-center gap-2">
                            <span class="text-amber-400 font-bold">Giờ làm việc:</span>
                            <span>07:30 - 18:00 (Thứ 2 - Chủ Nhật)</span>
                        </li>
                    </ul>
                </div>
            </div>

            <div class="pt-5 text-center text-xs text-slate-400">
                &copy; 2026 CÔNG TY TNHH XÂY DỰNG - THƯƠNG MẠI PHÁT GIA BẢO (phatgiabao.com). Bản quyền thuộc về Phát Gia Bảo.
            </div>
        </div>
    </footer>

    <!-- ========================================================= -->
    <!-- CỤM NÚT LIÊN HỆ NỔI BẬT: ZALO - FACEBOOK - HOTLINE        -->
    <!-- Tương thích hoàn hảo trên máy tính và điện thoại          -->
    <!-- ========================================================= -->
    <div class="fixed bottom-4 right-3 sm:bottom-6 sm:right-5 z-40 flex flex-col items-end gap-2.5">
        <!-- Nút Zalo -->
        <a href="https://zalo.me/0935139512" target="_blank" rel="noopener noreferrer" aria-label="Chat Zalo 0935.139.512" class="group flex items-center gap-2 bg-[#0068FF] hover:bg-blue-700 text-white rounded-full shadow-lg p-1.5 sm:pr-4 transition-all">
            <span class="w-9 h-9 sm:w-10 sm:h-10 rounded-full bg-white text-[#0068FF] font-extrabold text-xs flex items-center justify-center shrink-0">Zalo</span>
            <span class="hidden sm:inline text-xs font-bold whitespace-nowrap">Chat Zalo</span>
        </a>

        <!-- Nút Facebook -->
        <a href="https://www.facebook.com/profile.php?id=61584276807087" target="_blank" rel="noopener noreferrer" aria-label="Fanpage Facebook Phát Gia Bảo" class="group flex items-center gap-2 bg-[#1877F2] hover:bg-blue-800 text-white rounded-full shadow-lg p-1.5 sm:pr-4 transition-all">
            <span class="w-9 h-9 sm:w-10 sm:h-10 rounded-full bg-white text-[#1877F2] flex items-center justify-center shrink-0">
                <svg class="w-5 h-5 fill-current" viewBox="0 0 24 24"><path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z"/></svg>
            </span>
            <span class="hidden sm:inline text-xs font-bold whitespace-nowrap">Facebook</span>
        </a>

        <!-- Nút Hotline -->
        <a href="tel:0935139512" aria-label="Gọi Hotline 0935.139.512" class="relative pulse-ring flex items-center gap-2 bg-[#DC2626] hover:bg-red-700 text-white rounded-full shadow-lg p-1.5 pr-3.5 sm:pr-4 transition-all">
            <span class="w-9 h-9 sm:w-10 sm:h-10 rounded-full bg-white text-[#DC2626] flex items-center justify-center shrink-0">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.3" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/></svg>
            </span>
            <span class="text-xs font-extrabold whitespace-nowrap">0935.139.512</span>
        </a>
    </div>

    <!-- ========================================================= -->
    <!-- NGĂN KÉO GIỎ HÀNG (CART DRAWER)                           -->
    <!-- ========================================================= -->
    <div id="cartOverlay" class="fixed inset-0 z-50 bg-slate-900/60 hidden"></div>
    <aside id="cartDrawer" class="fixed top-0 right-0 z-50 h-full w-[90%] max-w-[380px] bg-white shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col">
        <div class="flex items-center justify-between px-4 py-3.5 bg-brand-navy text-white">
            <div class="font-bold text-sm">GIỎ HÀNG &amp; DỰ TOÁN</div>
            <button id="closeCartBtn" type="button" aria-label="Đóng giỏ hàng" class="w-8 h-8 flex items-center justify-center rounded-lg bg-white/10 hover:bg-brand-amber">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
            </button>
        </div>
        <div id="cartItemsContainer" class="flex-1 overflow-y-auto p-4 space-y-3">
            <!-- Danh sách sản phẩm trong giỏ -->
        </div>
        <div class="p-4 border-t border-slate-200 bg-brand-surface space-y-3">
            <div class="flex items-center justify-between text-sm">
                <span class="font-semibold text-slate-600">Tạm tính:</span>
                <span id="cartTotalPrice" class="text-base font-extrabold text-brand-amber">0đ</span>
            </div>
            <button id="checkoutCartBtn" type="button" class="w-full py-3 rounded-lg bg-brand-navy hover:bg-brand-amber text-white font-bold text-sm transition-colors">
                Gửi Yêu Cầu Đặt Hàng / Báo Giá
            </button>
        </div>
    </aside>

    <!-- ========================================================= -->
    <!-- MODAL XEM CHI TIẾT SẢN PHẨM & BÀI VIẾT                    -->
    <!-- ========================================================= -->
    <div id="detailModal" class="fixed inset-0 z-50 hidden items-center justify-center p-3 sm:p-5 bg-slate-900/70">
        <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
            <button id="closeDetailModalBtn" type="button" aria-label="Đóng" class="absolute top-3 right-3 z-10 w-9 h-9 rounded-full bg-slate-900/70 text-white hover:bg-brand-amber flex items-center justify-center">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
            </button>
            <div id="detailModalBody"></div>
        </div>
    </div>

    <!-- Hộp thông báo Toast (Thay thế hoàn toàn alert()) -->
    <div id="toastBox" class="fixed top-20 right-4 z-50 max-w-xs bg-brand-navy text-white text-xs sm:text-sm font-medium px-4 py-3 rounded-lg shadow-xl border-l-4 border-brand-amber transform translate-x-[130%] transition-transform duration-300">
        <span id="toastMessage">Thông báo</span>
    </div>

    <!-- ========================================================= -->
    <!-- JAVASCRIPT: DỮ LIỆU THỰC TẾ, SLIDER, GIỎ HÀNG & TÌM KIẾM  -->
    <!-- ========================================================= -->
    <script>
        /* Hàm xử lý ảnh Google Drive dự phòng thông minh (đảm bảo không bao giờ lỗi ảnh) */
        function handleImgFallback(imgEl, driveId, fallbackText) {
            try {
                const attempt = parseInt(imgEl.dataset.attempt || '0', 10);
                if (attempt === 0) {
                    imgEl.dataset.attempt = '1';
                    imgEl.src = 'https://lh3.googleusercontent.com/d/' + driveId + '=w1000';
                } else if (attempt === 1) {
                    imgEl.dataset.attempt = '2';
                    imgEl.src = 'https://drive.google.com/uc?export=view&id=' + driveId;
                } else {
                    imgEl.onerror = null;
                    imgEl.src = 'https://placehold.co/600x450/0F2A4A/F59E0B?text=' + encodeURIComponent(fallbackText || 'Phat Gia Bao');
                }
            } catch (e) {
                imgEl.onerror = null;
            }
        }

        function getDriveImgUrl(driveId) {
            return 'https://drive.google.com/thumbnail?id=' + driveId + '&sz=w1000';
        }

        /* Định dạng tiền tệ VNĐ */
        function formatVND(amount) {
            return Number(amount).toLocaleString('vi-VN') + 'đ';
        }

        /* =========================================================
         * DỮ LIỆU 5 DANH MỤC SẢN PHẨM CHÍNH & HÌNH ẢNH GOOGLE DRIVE
         * Mỗi sản phẩm có: tên chuẩn thực tế, giá gốc, giá ưu đãi, % giảm góc trên trái
         * ========================================================= */
        const PRODUCT_CATEGORIES = [
            {
                id: 'cua-cong-co-khi',
                title: 'Cửa & Cổng Cơ Khí',
                subtitle: 'Gia công sắc nét, sơn chống gỉ 2 thành phần bền bỉ',
                items: [
                    {
                        id: 'cc-1',
                        name: 'Cửa Cổng Sắt Nghệ Thuật Hoa Văn Uốn Mỹ Thuật 2 Cánh',
                        driveId: '1yQLMmEfLmMn1oeWYh097cYkVDc7hXmwz',
                        price: 2350000,
                        oldPrice: 2700000,
                        discount: 13,
                        unit: '/m²',
                        specs: 'Khung sắt hộp 40x80 dày 1.8mm, sắt đặc uốn hoa văn nghệ thuật, sơn lót epoxy + sơn hoàn thiện màu đen nhám/nhũ đồng.'
                    },
                    {
                        id: 'cc-2',
                        name: 'Cửa Đi Sắt Hộp Mạ Kẽm Kết Hợp Kính Cường Lực Khung Thép',
                        driveId: '1FM2ypKfD6I6fZ99ookG75-Xis7kCjXKQ',
                        price: 1350000,
                        oldPrice: 1550000,
                        discount: 13,
                        unit: '/m²',
                        specs: 'Thép hộp mạ kẽm Hòa Phát dày 1.4-1.8mm, kính cường lực 8mm-10mm, ron cao su kín khít, khóa tay gạt inox 304.'
                    },
                    {
                        id: 'cc-3',
                        name: 'Cửa Cuốn Khe Thoáng & Cửa Kéo Đài Loan An Toàn',
                        driveId: '1ndS5wUl2SjuiKtV_WIeMGa23k0pD7EkU',
                        price: 1280000,
                        oldPrice: 1450000,
                        discount: 12,
                        unit: '/m²',
                        specs: 'Nan cửa hợp kim nhôm/thép sơn tĩnh điện dày dặn, vận hành êm ái, tích hợp motor tự dừng chống kẹt hoặc kéo tay nhẹ nhàng.'
                    },
                    {
                        id: 'cc-4',
                        name: 'Cửa Cổng Sắt Cắt CNC Hiện Đại 4 Cánh Nhà Phố',
                        driveId: '1yQLMmEfLmMn1oeWYh097cYkVDc7hXmwz',
                        price: 2150000,
                        oldPrice: 2450000,
                        discount: 12,
                        unit: '/m²',
                        specs: 'Tấm thép cắt CNC Laser dày 3-5mm hoa văn phong thủy, khung bao sắt hộp mạ kẽm chống võng, bản lề cối chịu tải lớn.'
                    }
                ]
            },
            {
                id: 'mai-che-nha-xuong',
                title: 'Mái Che & Khung Nhà Xưởng',
                subtitle: 'Kết cấu chịu gió bão miền Trung, chống nóng hiệu quả',
                items: [
                    {
                        id: 'mc-1',
                        name: 'Mái Hiên, Mái Vòm & Mái Bạt Kéo Di Động Sân Thượng',
                        driveId: '13FJRoOSBTj8mIikDrNu6Kw64VEfQUqyN',
                        price: 390000,
                        oldPrice: 460000,
                        discount: 15,
                        unit: '/m²',
                        specs: 'Khung thép mạ kẽm chịu gió lớn, bạt Myung Sung Hàn Quốc chống tia UV và mưa nắng bền bỉ từ 5-8 năm.'
                    },
                    {
                        id: 'mc-2',
                        name: 'Mái Tôn Chống Nóng PU & Mái Kính Lấy Sáng Khung Thép',
                        driveId: '1228KqighTJNGmQ6WS0IxBnCIiKiFbgmP',
                        price: 450000,
                        oldPrice: 520000,
                        discount: 13,
                        unit: '/m²',
                        specs: 'Tôn lạnh cách nhiệt PU 3 lớp Hoa Sen/Đông Á hoặc kính cường lực 10mm khung thép hộp hàn kín, chống dột tuyệt đối.'
                    },
                    {
                        id: 'mc-3',
                        name: 'Thi Công Nhà Khung Thép Dân Dụng & Nhà Tiền Chế Nhỏ',
                        driveId: '1vnHaHW4ajf3ypCTwAz5WpDGBfQGidnup',
                        price: 1650000,
                        oldPrice: 1890000,
                        discount: 13,
                        unit: '/m²',
                        specs: 'Thiết kế hệ khung kèo thép hình I, xà gồ C mạ kẽm tiêu chuẩn, thi công nhanh gọn cho nhà ở, kho xưởng, quán cafe.'
                    },
                    {
                        id: 'mc-4',
                        name: 'Mái Hiên Nhà Phố & Đóng Tôn Chống Thấm Tường Trọn Gói',
                        driveId: '155nmh-RIM23KN49B03gHr4rgz9HUROuZ',
                        price: 340000,
                        oldPrice: 395000,
                        discount: 14,
                        unit: '/m²',
                        specs: 'Giải pháp che mưa nắng mặt tiền và chống thấm tường ngoài triệt để cho nhà phố tại Đà Nẵng, bảo hành chống dột.'
                    }
                ]
            },
            {
                id: 'cau-thang-lan-can',
                title: 'Cầu Thang & Lan Can',
                subtitle: 'Vững chãi, hiện đại, chuẩn kích thước phong thủy',
                items: [
                    {
                        id: 'ct-1',
                        name: 'Cầu Thang Sắt Thoát Hiểm & Cầu Thang Xương Cá Hiện Đại',
                        driveId: '190KtU7NUvP6B141WtCbWIht1Rhx96c-i',
                        price: 1680000,
                        oldPrice: 1950000,
                        discount: 14,
                        unit: '/md',
                        specs: 'Kết cấu thép tấm/thép hộp dày chịu tải cao, chống rung lắc, mặt bậc gỗ tự nhiên hoặc tôn gân chống trượt an toàn.'
                    },
                    {
                        id: 'ct-2',
                        name: 'Lan Can Ban Công Sắt Mỹ Thuật & Lan Can Kính Tay Vịn Thép/Inox',
                        driveId: '1SAT3NM6dZaZkaQP3x_0yEjbC2m2RgQ_6',
                        price: 1150000,
                        oldPrice: 1320000,
                        discount: 13,
                        unit: '/md',
                        specs: 'Thiết kế tinh tế theo kiến trúc biệt thự hoặc nhà phố hiện đại, tay vịn chắc chắn, sơn chống rỉ chịu thời tiết ven biển.'
                    }
                ]
            },
            {
                id: 'hang-rao-bao-ve',
                title: 'Hàng Rào & Khung Bảo Vệ',
                subtitle: 'An toàn chống trộm tối đa, tăng thẩm mỹ mặt tiền',
                items: [
                    {
                        id: 'hr-1',
                        name: 'Hàng Rào Sắt Chống Trộm & Hàng Rào Sắt Nghệ Thuật',
                        driveId: '17w8imITOdCyJ6uju3D1TDf_uOxiylzQU',
                        price: 890000,
                        oldPrice: 1050000,
                        discount: 15,
                        unit: '/m²',
                        specs: 'Sắt đặc hoặc sắt hộp mạ kẽm dày 1.4-1.8mm kết hợp mũi giáo chống trộm sắc nét, sơn phủ chống oxy hóa ngoài trời.'
                    },
                    {
                        id: 'hr-2',
                        name: 'Khung Bảo Vệ Cửa Sổ & Chuồng Cọp Ban Công An Toàn',
                        driveId: '1sPrA80Si5m6dcH59JHfAxbQFP-0wRDfI',
                        price: 620000,
                        oldPrice: 720000,
                        discount: 14,
                        unit: '/m²',
                        specs: 'Gia công theo kích thước ô cửa và ban công, tích hợp cửa thoát hiểm khẩn cấp an toàn cho gia đình có trẻ nhỏ.'
                    }
                ]
            },
            {
                id: 'co-khi-theo-yeu-cau',
                title: 'Cơ Khí Dân Dụng Theo Yêu Cầu',
                subtitle: 'Nhận gia công chuẩn xác theo bản vẽ kỹ thuật & ý tưởng riêng',
                items: [
                    {
                        id: 'ck-1',
                        name: 'Gia Công Kệ Sắt, Bàn Ghế Khung Sắt Mặt Gỗ Nội Thất Công Nghiệp',
                        driveId: '1IbsrHSdhjPf1MgXK4LHzQIZhcfjA_Fcv',
                        price: 1450000,
                        oldPrice: 1680000,
                        discount: 14,
                        unit: '/bộ',
                        specs: 'Khung thép hộp sơn tĩnh điện kết hợp mặt gỗ cao su/thông ghép thanh phủ PU chống ẩm, phù hợp shop, quán cafe, văn phòng.'
                    },
                    {
                        id: 'ck-2',
                        name: 'Gia Công Các Hạng Mục Cơ Khí Đặc Thù Theo Bản Vẽ Kiến Trúc Sư',
                        driveId: '1V_Vc2kX9WMdnLwVuTe9c2SSwzNkcBfmq',
                        price: 950000,
                        oldPrice: 1100000,
                        discount: 14,
                        unit: '/m²',
                        specs: 'Nhận triển khai cắt chấn, hàn lắp kết cấu trang trí, giàn hoa pergola, khung biển bảng và chi tiết cơ khí theo bản vẽ.'
                    }
                ]
            }
        ];

        /* =========================================================
         * DỮ LIỆU BÀI VIẾT / TIN TỨC CÔNG TRÌNH (3 ẢNH DRIVE USER CẤP)
         * ========================================================= */
        const ARTICLES = [
            {
                id: 'art-1',
                category: 'cong-trinh',
                categoryLabel: 'Công trình',
                date: '18/11/2026',
                driveId: '1dSK_gwctnKDv6xjClWk8Re87MgrYqDO6',
                title: 'Quy Trình Thi Công Khung Thép & Cơ Khí Dân Dụng Chuẩn Kỹ Thuật Tại Đà Nẵng',
                excerpt: 'Khám phá quy trình đo đạc, gia công tại xưởng và lắp đặt hoàn thiện các hạng mục cơ khí của Phát Gia Bảo giúp công trình bền chắc trước mưa bão.',
                content: 'Tại Công ty TNHH Xây Dựng - Thương Mại Phát Gia Bảo, mọi hạng mục từ cửa cổng sắt, mái che đến nhà thép tiền chế đều được thực hiện theo quy trình 5 bước khép kín: Khảo sát hiện trạng miễn phí -> Lên bản vẽ và chốt vật tư minh bạch -> Gia công mối hàn và xử lý sơn chống gỉ 2 lớp tại xưởng -> Lắp đặt căn chỉnh chuẩn xác tại công trình -> Nghiệm thu và kích hoạt chế độ bảo hành dài hạn.'
            },
            {
                id: 'art-2',
                category: 'kinh-nghiem',
                categoryLabel: 'Kinh nghiệm',
                date: '12/11/2026',
                driveId: '1wqZSPWXHRC1RcdGT1rPBIik92xuXa-lt',
                title: 'Kinh Nghiệm Chọn Sắt Hộp Mạ Kẽm & Tôn Chống Nóng Bền Đẹp Cho Nhà Phố Ven Biển',
                excerpt: 'Khí hậu ven biển Đà Nẵng có độ ẩm và hơi muối cao. Lựa chọn đúng độ dày thép mạ kẽm và sơn phủ epoxy giúp tăng tuổi thọ công trình lên đến 15 năm.',
                content: 'Với đặc thù thời tiết nắng gắt mùa hè và mưa bão cuối năm tại khu vực Ngũ Hành Sơn, Sơn Trà, TP Đà Nẵng, gia chủ nên ưu tiên sắt hộp mạ kẽm độ dày từ 1.4mm đến 2.0mm cho cửa cổng, lan can và khung mái. Đồng thời cần làm sạch mối hàn, phủ sơn lót chống rỉ chuyên dụng trước khi sơn màu để hạn chế tối đa tình trạng oxy hóa.'
            },
            {
                id: 'art-3',
                category: 'cong-trinh',
                categoryLabel: 'Công trình',
                date: '05/11/2026',
                driveId: '1BPml5vs1xMMSX2uvaie3AvTNYCOUg57r',
                title: 'Tổng Hợp Mẫu Công Trình Mái Che, Cầu Thang & Hàng Rào Đẹp Phát Gia Bảo Đã Bàn Giao',
                excerpt: 'Cập nhật hình ảnh thực tế các công trình nhà hàng, quán cafe và nhà phố do đội ngũ kỹ thuật Phát Gia Bảo trực tiếp thi công trong năm 2026.',
                content: 'Mỗi công trình hoàn thiện là minh chứng cho tâm huyết và uy tín của Phát Gia Bảo. Từ các hệ nhà thép tiền chế mở rộng không gian quán cafe, đóng tôn chống thấm tường cho nhà ống đến các mẫu cầu thang xương cá hiện đại, chúng tôi luôn chú trọng tính an toàn kết cấu song hành cùng thẩm mỹ tinh tế.'
            }
        ];

        /* Gom toàn bộ sản phẩm thành mảng phẳng để tìm kiếm & thêm vào giỏ nhanh */
        const ALL_PRODUCTS = PRODUCT_CATEGORIES.flatMap(cat =>
            cat.items.map(item => ({ ...item, categoryTitle: cat.title }))
        );

        let cart = [];

        /* =========================================================
         * RENDER THẺ SẢN PHẨM (2 CỘT MOBILE, 4 CỘT DESKTOP)
         * - Giảm giá % ở góc trên bên trái
         * - Tên sản phẩm hiển thị đầy đủ, không cắt chữ, không tràn viền
         * ========================================================= */
        function createProductCardHTML(item) {
            return `
                <article class="product-card bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition-all flex flex-col min-w-0">
                    <div class="relative product-img-wrap cursor-pointer" onclick="openProductDetail('${item.id}')">
                        <!-- Giảm giá % góc trên bên trái -->
                        <span class="absolute top-2 left-2 z-10 px-2 py-0.5 rounded bg-brand-amber text-white text-[11px] font-extrabold shadow-sm">
                            -${item.discount}%
                        </span>
                        <img src="${getDriveImgUrl(item.driveId)}" alt="${item.name}" loading="lazy" onerror="handleImgFallback(this, '${item.driveId}', '${item.name.slice(0, 22)}')">
                    </div>
                    <div class="p-2.5 sm:p-4 flex-1 flex flex-col justify-between gap-2 min-w-0">
                        <div class="min-w-0">
                            <h3 onclick="openProductDetail('${item.id}')" class="cursor-pointer text-[13px] sm:text-sm font-bold text-brand-navy hover:text-brand-amber transition-colors leading-snug break-words">
                                ${item.name}
                            </h3>
                        </div>
                        <div class="space-y-2 pt-1">
                            <div class="flex flex-wrap items-baseline gap-x-2 gap-y-0.5">
                                <span class="text-sm sm:text-base font-extrabold text-brand-amber">
                                    ${formatVND(item.price)}<span class="text-[11px] font-semibold text-slate-500">${item.unit}</span>
                                </span>
                                <span class="text-[11px] sm:text-xs text-slate-400 line-through">
                                    ${formatVND(item.oldPrice)}
                                </span>
                            </div>
                            <div class="flex items-center gap-1.5">
                                <button type="button" onclick="addToCart('${item.id}')" class="flex-1 py-2 px-2 rounded-lg bg-brand-navy hover:bg-brand-amber text-white text-[11px] sm:text-xs font-bold transition-colors text-center">
                                    Thêm vào giỏ
                                </button>
                                <button type="button" onclick="openProductDetail('${item.id}')" class="py-2 px-2.5 rounded-lg border border-slate-300 hover:border-brand-navy text-brand-navy text-[11px] sm:text-xs font-semibold transition-colors">
                                    Xem
                                </button>
                            </div>
                        </div>
                    </div>
                </article>
            `;
        }

        /* Render toàn bộ 5 danh mục sản phẩm */
        function renderProductSections() {
            const container = document.getElementById('productSectionsContainer');
            container.innerHTML = PRODUCT_CATEGORIES.map(cat => `
                <section id="${cat.id}" class="scroll-mt-28">
                    <div class="flatsome-title">
                        <div>
                            <h2 class="text-sm sm:text-lg lg:text-xl">${cat.title}</h2>
                        </div>
                        <a href="#yeu-cau-bao-gia" class="text-[11px] sm:text-xs font-bold text-brand-amber hover:text-brand-navy whitespace-nowrap ml-2">
                            Báo giá mục này &rarr;
                        </a>
                    </div>
                    <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-3 sm:gap-5">
                        ${cat.items.map(createProductCardHTML).join('')}
                    </div>
                </section>
            `).join('');
        }

        /* Render danh mục bài viết trang chủ */
        function renderArticles(filterCat = 'all') {
            const grid = document.getElementById('articlesGrid');
            const list = filterCat === 'all' ? ARTICLES : ARTICLES.filter(a => a.category === filterCat);
            grid.innerHTML = list.map(art => `
                <article class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition-shadow flex flex-col">
                    <div class="aspect-[16/10] overflow-hidden bg-slate-100 cursor-pointer" onclick="openArticleDetail('${art.id}')">
                        <img src="${getDriveImgUrl(art.driveId)}" alt="${art.title}" loading="lazy" class="w-full h-full object-cover hover:scale-105 transition-transform duration-300" onerror="handleImgFallback(this, '${art.driveId}', 'Bai Viet Phat Gia Bao')">
                    </div>
                    <div class="p-4 flex-1 flex flex-col justify-between gap-3">
                        <div>
                            <div class="flex items-center justify-between text-[11px] text-slate-500 mb-1.5">
                                <span class="font-bold text-brand-amber uppercase">${art.categoryLabel}</span>
                                <span>${art.date}</span>
                            </div>
                            <h3 onclick="openArticleDetail('${art.id}')" class="cursor-pointer text-sm sm:text-base font-bold text-brand-navy hover:text-brand-amber transition-colors leading-snug">
                                ${art.title}
                            </h3>
                            <p class="text-xs text-slate-600 mt-2 leading-relaxed">
                                ${art.excerpt}
                            </p>
                        </div>
                        <button type="button" onclick="openArticleDetail('${art.id}')" class="self-start text-xs font-bold text-brand-navy hover:text-brand-amber transition-colors">
                            Đọc chi tiết &rarr;
                        </button>
                    </div>
                </article>
            `).join('');
        }

        /* =========================================================
         * THÔNG BÁO TOAST (KHÔNG DÙNG ALERT)
         * ========================================================= */
        let toastTimer;
        function showToast(msg) {
            const box = document.getElementById('toastBox');
            const text = document.getElementById('toastMessage');
            text.textContent = msg;
            box.classList.remove('translate-x-[130%]');
            box.classList.add('translate-x-0');
            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => {
                box.classList.remove('translate-x-0');
                box.classList.add('translate-x-[130%]');
            }, 3000);
        }

        /* =========================================================
         * LOGIC GIỎ HÀNG (THÊM / TĂNG GIẢM / XÓA / GỬI BÁO GIÁ)
         * ========================================================= */
        function addToCart(productId) {
            const prod = ALL_PRODUCTS.find(p => p.id === productId);
            if (!prod) return;
            const existing = cart.find(i => i.id === productId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...prod, qty: 1 });
            }
            updateCartUI();
            showToast('Đã thêm "' + prod.name + '" vào giỏ hàng.');
        }

        function changeCartQty(productId, delta) {
            const idx = cart.findIndex(i => i.id === productId);
            if (idx === -1) return;
            cart[idx].qty += delta;
            if (cart[idx].qty <= 0) {
                cart.splice(idx, 1);
            }
            updateCartUI();
        }

        function updateCartUI() {
            const badge = document.getElementById('cartCountBadge');
            const container = document.getElementById('cartItemsContainer');
            const totalEl = document.getElementById('cartTotalPrice');

            const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
            const totalMoney = cart.reduce((sum, item) => sum + item.price * item.qty, 0);

            badge.textContent = totalQty;
            totalEl.textContent = formatVND(totalMoney);

            if (cart.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-12 text-slate-500 text-sm">
                        <p class="font-semibold text-brand-navy">Giỏ hàng đang trống</p>
                        <p class="text-xs mt-1">Chọn sản phẩm cơ khí để dự toán nhanh chi phí.</p>
                    </div>
                `;
                return;
            }

            container.innerHTML = cart.map(item => `
                <div class="flex gap-3 p-2.5 rounded-lg border border-slate-200 bg-white">
                    <img src="${getDriveImgUrl(item.driveId)}" alt="${item.name}" class="w-16 h-16 rounded-md object-cover shrink-0 bg-slate-100" onerror="handleImgFallback(this, '${item.driveId}', 'PGB')">
                    <div class="flex-1 min-w-0">
                        <div class="text-xs font-bold text-brand-navy leading-snug break-words">${item.name}</div>
                        <div class="text-xs font-extrabold text-brand-amber mt-1">${formatVND(item.price)}${item.unit}</div>
                        <div class="flex items-center gap-2 mt-2">
                            <button type="button" onclick="changeCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">-</button>
                            <span class="text-xs font-bold min-w-[20px] text-center">${item.qty}</span>
                            <button type="button" onclick="changeCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">+</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        /* =========================================================
         * MODAL CHI TIẾT SẢN PHẨM & BÀI VIẾT
         * ========================================================= */
        function openProductDetail(productId) {
            const item = ALL_PRODUCTS.find(p => p.id === productId);
            if (!item) return;
            const modal = document.getElementById('detailModal');
            const body = document.getElementById('detailModalBody');
            body.innerHTML = `
                <div class="grid grid-cols-1 sm:grid-cols-2">
                    <div class="relative bg-slate-100 aspect-[4/3] sm:aspect-auto">
                        <span class="absolute top-3 left-3 px-2.5 py-1 rounded bg-brand-amber text-white text-xs font-extrabold">-${item.discount}%</span>
                        <img src="${getDriveImgUrl(item.driveId)}" alt="${item.name}" class="w-full h-full object-cover" onerror="handleImgFallback(this, '${item.driveId}', 'Phat Gia Bao')">
                    </div>
                    <div class="p-5 sm:p-6 flex flex-col justify-between gap-4">
                        <div class="space-y-2.5">
                            <div class="text-[11px] font-bold uppercase text-brand-amber">${item.categoryTitle}</div>
                            <h3 class="text-base sm:text-lg font-extrabold text-brand-navy leading-snug">${item.name}</h3>
                            <div class="flex items-baseline gap-2.5">
                                <span class="text-xl font-extrabold text-brand-amber">${formatVND(item.price)}<span class="text-xs text-slate-500 font-semibold">${item.unit}</span></span>
                                <span class="text-xs text-slate-400 line-through">${formatVND(item.oldPrice)}</span>
                            </div>
                            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed pt-2 border-t border-slate-100">
                                <strong class="text-brand-navy">Quy cách kỹ thuật:</strong> ${item.specs}
                            </p>
                        </div>
                        <div class="flex flex-col sm:flex-row gap-2">
                            <button type="button" onclick="addToCart('${item.id}'); closeDetailModal();" class="flex-1 py-2.5 px-4 rounded-lg bg-brand-navy hover:bg-brand-amber text-white font-bold text-xs sm:text-sm transition-colors">
                                Thêm vào giỏ hàng
                            </button>
                            <a href="tel:0935139512" class="py-2.5 px-4 rounded-lg border border-brand-navy text-brand-navy hover:bg-brand-surface font-bold text-xs sm:text-sm text-center">
                                Gọi 0935.139.512
                            </a>
                        </div>
                    </div>
                </div>
            `;
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function openArticleDetail(articleId) {
            const art = ARTICLES.find(a => a.id === articleId);
            if (!art) return;
            const modal = document.getElementById('detailModal');
            const body = document.getElementById('detailModalBody');
            body.innerHTML = `
                <div>
                    <div class="aspect-[16/9] bg-slate-100 overflow-hidden">
                        <img src="${getDriveImgUrl(art.driveId)}" alt="${art.title}" class="w-full h-full object-cover" onerror="handleImgFallback(this, '${art.driveId}', 'Tin Tuc Phat Gia Bao')">
                    </div>
                    <div class="p-5 sm:p-6 space-y-3">
                        <div class="flex items-center gap-3 text-xs text-slate-500">
                            <span class="font-bold text-brand-amber uppercase">${art.categoryLabel}</span>
                            <span>•</span>
                            <span>${art.date}</span>
                        </div>
                        <h3 class="text-lg sm:text-xl font-extrabold text-brand-navy leading-snug">${art.title}</h3>
                        <p class="text-sm text-slate-700 leading-relaxed">${art.excerpt}</p>
                        <p class="text-sm text-slate-700 leading-relaxed">${art.content}</p>
                        <div class="pt-3 border-t border-slate-100 flex flex-wrap items-center justify-between gap-2">
                            <span class="text-xs font-semibold text-brand-navy">Cần tư vấn thi công tại Đà Nẵng?</span>
                            <a href="#yeu-cau-bao-gia" onclick="closeDetailModal()" class="px-4 py-2 rounded-lg bg-brand-amber text-white text-xs font-bold hover:bg-brand-amberHover">Nhận báo giá ngay</a>
                        </div>
                    </div>
                </div>
            `;
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeDetailModal() {
            const modal = document.getElementById('detailModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        /* =========================================================
         * TÌM KIẾM SẢN PHẨM TRỰC TIẾP
         * ========================================================= */
        function executeSearch(keyword) {
            const q = (keyword || '').trim().toLowerCase();
            const sec = document.getElementById('searchResultSection');
            const grid = document.getElementById('searchResultGrid');
            const label = document.getElementById('searchKeywordText');

            if (!q) {
                sec.classList.add('hidden');
                return;
            }

            const matched = ALL_PRODUCTS.filter(p =>
                p.name.toLowerCase().includes(q) ||
                p.categoryTitle.toLowerCase().includes(q) ||
                p.specs.toLowerCase().includes(q)
            );

            label.textContent = '"' + keyword.trim() + '" (' + matched.length + ' sản phẩm)';
            sec.classList.remove('hidden');

            if (matched.length === 0) {
                grid.innerHTML = `<div class="col-span-full text-center py-6 text-sm text-slate-500">Không tìm thấy sản phẩm phù hợp. Quý khách vui lòng gọi <strong>0935.139.512</strong> để được gia công theo yêu cầu.</div>`;
            } else {
                grid.innerHTML = matched.map(createProductCardHTML).join('');
            }
            sec.scrollIntoView({ behavior: 'smooth', block: 'start' });
        }

        /* =========================================================
         * KHỞI TẠO SLIDER 2 BANNER TỰ TRƯỢT + TƯƠNG TÁC GIAO DIỆN
         * ========================================================= */
        window.addEventListener('DOMContentLoaded', function () {
            renderProductSections();
            renderArticles('all');
            updateCartUI();

            /* Slider 2 Banner tự trượt 5 giây + hỗ trợ vuốt tay trên điện thoại */
            let currentSlide = 0;
            const totalSlides = 2;
            const track = document.getElementById('sliderTrack');
            const dots = document.querySelectorAll('.slider-dot');
            const sliderEl = document.getElementById('heroSlider');
            let slideInterval;

            function goToSlide(index) {
                currentSlide = (index + totalSlides) % totalSlides;
                track.style.transform = 'translateX(-' + (currentSlide * 100) + '%)';
                dots.forEach((dot, idx) => {
                    if (idx === currentSlide) {
                        dot.classList.remove('w-2', 'bg-white/50');
                        dot.classList.add('w-6', 'bg-brand-amber');
                    } else {
                        dot.classList.remove('w-6', 'bg-brand-amber');
                        dot.classList.add('w-2', 'bg-white/50');
                    }
                });
            }

            function startAutoSlide() {
                clearInterval(slideInterval);
                slideInterval = setInterval(() => goToSlide(currentSlide + 1), 5000);
            }

            document.getElementById('prevSlideBtn').addEventListener('click', () => {
                goToSlide(currentSlide - 1);
                startAutoSlide();
            });
            document.getElementById('nextSlideBtn').addEventListener('click', () => {
                goToSlide(currentSlide + 1);
                startAutoSlide();
            });
            dots.forEach(dot => {
                dot.addEventListener('click', () => {
                    goToSlide(parseInt(dot.dataset.slide, 10));
                    startAutoSlide();
                });
            });

            /* Vuốt cảm ứng cho Banner trên điện thoại */
            let touchStartX = 0;
            sliderEl.addEventListener('touchstart', e => { touchStartX = e.changedTouches[0].screenX; }, { passive: true });
            sliderEl.addEventListener('touchend', e => {
                const diff = touchStartX - e.changedTouches[0].screenX;
                if (Math.abs(diff) > 40) {
                    goToSlide(diff > 0 ? currentSlide + 1 : currentSlide - 1);
                    startAutoSlide();
                }
            }, { passive: true });

            startAutoSlide();

            /* Menu trượt điện thoại */
            const mobileDrawer = document.getElementById('mobileMenuDrawer');
            const mobileOverlay = document.getElementById('mobileMenuOverlay');
            function toggleMobileMenu(open) {
                if (open) {
                    mobileOverlay.classList.remove('hidden');
                    mobileDrawer.classList.remove('-translate-x-full');
                } else {
                    mobileOverlay.classList.add('hidden');
                    mobileDrawer.classList.add('-translate-x-full');
                }
            }
            document.getElementById('openMobileMenuBtn').addEventListener('click', () => toggleMobileMenu(true));
            document.getElementById('closeMobileMenuBtn').addEventListener('click', () => toggleMobileMenu(false));
            mobileOverlay.addEventListener('click', () => toggleMobileMenu(false));
            document.querySelectorAll('.mobile-nav-link').forEach(link => {
                link.addEventListener('click', () => toggleMobileMenu(false));
            });

            /* Accordion danh mục con trên mobile */
            document.querySelectorAll('.mobile-accordion-btn').forEach(btn => {
                btn.addEventListener('click', () => {
                    const sub = btn.nextElementSibling;
                    const icon = btn.querySelector('svg');
                    sub.classList.toggle('hidden');
                    icon.classList.toggle('rotate-180');
                });
            });

            /* Bật/tắt ô tìm kiếm trên điện thoại */
            document.getElementById('toggleMobileSearchBtn').addEventListener('click', () => {
                const wrap = document.getElementById('mobileSearchWrap');
                wrap.classList.toggle('hidden');
                if (!wrap.classList.contains('hidden')) {
                    document.getElementById('mobileSearchInput').focus();
                }
            });

            /* Sự kiện tìm kiếm */
            document.getElementById('desktopSearchForm').addEventListener('submit', e => {
                e.preventDefault();
                executeSearch(document.getElementById('desktopSearchInput').value);
            });
            document.getElementById('mobileSearchForm').addEventListener('submit', e => {
                e.preventDefault();
                executeSearch(document.getElementById('mobileSearchInput').value);
            });
            document.getElementById('clearSearchBtn').addEventListener('click', () => {
                document.getElementById('desktopSearchInput').value = '';
                document.getElementById('mobileSearchInput').value = '';
                document.getElementById('searchResultSection').classList.add('hidden');
            });

            /* Ngăn kéo Giỏ hàng */
            const cartDrawer = document.getElementById('cartDrawer');
            const cartOverlay = document.getElementById('cartOverlay');
            function toggleCart(open) {
                if (open) {
                    cartOverlay.classList.remove('hidden');
                    cartDrawer.classList.remove('translate-x-full');
                } else {
                    cartOverlay.classList.add('hidden');
                    cartDrawer.classList.add('translate-x-full');
                }
            }
            document.getElementById('openCartBtn').addEventListener('click', () => toggleCart(true));
            document.getElementById('closeCartBtn').addEventListener('click', () => toggleCart(false));
            cartOverlay.addEventListener('click', () => toggleCart(false));

            document.getElementById('checkoutCartBtn').addEventListener('click', () => {
                if (cart.length === 0) {
                    showToast('Vui lòng chọn ít nhất 1 sản phẩm trước khi gửi báo giá.');
                    return;
                }
                const summary = cart.map(i => i.name + ' (SL: ' + i.qty + ')').join('; ');
                document.getElementById('qNote').value = 'Yêu cầu báo giá các sản phẩm trong giỏ: ' + summary;
                toggleCart(false);
                document.getElementById('yeu-cau-bao-gia').scrollIntoView({ behavior: 'smooth' });
                showToast('Đã chuyển danh sách giỏ hàng vào biểu mẫu báo giá.');
            });

            /* Lọc danh mục bài viết trang chủ */
            document.querySelectorAll('.article-filter-btn').forEach(btn => {
                btn.addEventListener('click', () => {
                    document.querySelectorAll('.article-filter-btn').forEach(b => {
                        b.classList.remove('bg-brand-navy', 'text-white');
                        b.classList.add('bg-white', 'text-slate-700', 'border', 'border-slate-200');
                    });
                    btn.classList.remove('bg-white', 'text-slate-700', 'border', 'border-slate-200');
                    btn.classList.add('bg-brand-navy', 'text-white');
                    renderArticles(btn.dataset.articleCat);
                });
            });

            /* Đóng modal chi tiết */
            document.getElementById('closeDetailModalBtn').addEventListener('click', closeDetailModal);
            document.getElementById('detailModal').addEventListener('click', e => {
                if (e.target.id === 'detailModal') closeDetailModal();
            });

            /* Gửi Form Yêu Cầu & Báo Giá */
            document.getElementById('quoteForm').addEventListener('submit', e => {
                e.preventDefault();
                const name = document.getElementById('qName').value.trim();
                const phone = document.getElementById('qPhone').value.trim();
                if (!name || !phone) {
                    showToast('Vui lòng nhập đầy đủ Họ tên và Số điện thoại.');
                    return;
                }
                showToast('Cảm ơn ' + name + '! Phát Gia Bảo đã nhận yêu cầu và sẽ gọi lại số ' + phone + ' sớm nhất.');
                e.target.reset();
            });
        });
    </script>
</body>
</html>
