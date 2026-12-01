<html lang="vi">
<head>
    <!-- Cấu hình cơ bản & Responsive -->
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>Trung Tâm Chăm Sóc Xe 3S Đà Nẵng | chamsocxe3s.com</title>
    <meta name="description" content="Trung Tâm Chăm Sóc Xe 3S Đà Nẵng (Công ty TNHH MTV Thái Thịnh Nam) - 477 Nguyễn Hữu Thọ, Cẩm Lệ, Đà Nẵng. Bảo dưỡng định kỳ, sửa chữa máy gầm điện lạnh, thay lốp, cứu hộ 24/7. Hotline: 0983.44.99.79">
    <meta name="keywords" content="chamsocxe3s, Trung Tâm Chăm Sóc Xe 3S Đà Nẵng, Thái Thịnh Nam, gara ô tô Đà Nẵng, bảo dưỡng ô tô Cẩm Lệ, cứu hộ ô tô 24/7 Đà Nẵng">

    <!-- Ảnh thumbnail logo khi chia sẻ link trang web (Open Graph & Twitter Card) -->
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://chamsocxe3s.com/">
    <meta property="og:title" content="Trung Tâm Chăm Sóc Xe 3S Đà Nẵng | chamsocxe3s.com">
    <meta property="og:description" content="Bảo dưỡng định kỳ, sửa chữa động cơ - hộp số, gầm - lái - phanh, điện lạnh và cứu hộ ô tô 24/7 tại 477 Nguyễn Hữu Thọ, Cẩm Lệ, Đà Nẵng. Hotline: 0983.44.99.79">
    <meta property="og:image" content="https://drive.google.com/thumbnail?id=1bUV25lH-KBjg4WMzI1SGG8925a2nLlzr&sz=w1000">
    <meta property="og:image:secure_url" content="https://lh3.googleusercontent.com/d/1bUV25lH-KBjg4WMzI1SGG8925a2nLlzr=w1000">
    <meta property="og:image:alt" content="Logo Trung Tâm Chăm Sóc Xe 3S Đà Nẵng">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="Trung Tâm Chăm Sóc Xe 3S Đà Nẵng | chamsocxe3s.com">
    <meta name="twitter:description" content="Chăm sóc, bảo dưỡng & sửa chữa ô tô chuyên nghiệp tại 477 Nguyễn Hữu Thọ, Cẩm Lệ, Đà Nẵng.">
    <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1bUV25lH-KBjg4WMzI1SGG8925a2nLlzr&sz=w1000">
    <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1bUV25lH-KBjg4WMzI1SGG8925a2nLlzr&sz=w256">

    <!-- Font Inter & Icon Font Awesome -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css">

    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            primary: '#C8102E',     /* Đỏ đậm theo bộ nhận diện 3S */
                            dark: '#9E0B23',        /* Đỏ sẫm khi hover */
                            navy: '#0F2544',        /* Xanh Navy đậm chuẩn gara chuyên nghiệp */
                            navyLight: '#1B3A66',   /* Xanh Navy phụ */
                            surface: '#F6F8FB',     /* Nền xám sáng thanh lịch kiểu Flatsome */
                            border: '#E2E8F0'
                        }
                    }
                }
            }
        }
    </script>

    <!-- CSS tùy chỉnh tối ưu Flatsome UX Builder, khung 95% desktop, banner 1920x600 & 300x250, chống tràn viền -->
    <style>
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
            color: #1E293B;
            background-color: #FFFFFF;
        }

        /* Khung chuẩn 95% màn hình trên máy tính, full 100% gọn gàng trên điện thoại */
        .container-95 {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 12px;
            padding-right: 12px;
        }

        @media (min-width: 1024px) {
            .container-95 {
                width: 95%;
                max-width: 95%;
                padding-left: 0;
                padding-right: 0;
            }
        }

        /* Danh mục 1 hàng trên máy tính: chữ gọn, tuyệt đối không xuống dòng tên danh mục */
        .nav-desktop-list {
            display: flex;
            flex-wrap: nowrap;
            align-items: center;
            justify-content: center;
            gap: 6px;
        }

        .nav-desktop-link {
            white-space: nowrap;
            font-size: 13px;
            font-weight: 600;
            letter-spacing: 0.01em;
            transition: color 0.2s ease, background-color 0.2s ease;
        }

        @media (min-width: 1280px) {
            .nav-desktop-list {
                gap: 18px;
            }
            .nav-desktop-link {
                font-size: 13.5px;
            }
        }

        /* Dropdown Flatsome cho Dịch vụ sửa chữa */
        .nav-dropdown-wrapper {
            position: relative;
        }

        .nav-dropdown-menu {
            opacity: 0;
            visibility: hidden;
            transform: translateY(8px);
            transition: all 0.2s ease;
            pointer-events: none;
        }

        .nav-dropdown-wrapper:hover .nav-dropdown-menu,
        .nav-dropdown-wrapper:focus-within .nav-dropdown-menu {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
            pointer-events: auto;
        }

        /* Banner tự trượt: Mobile chuẩn tỷ lệ 300x250 (6:5), Desktop chuẩn tỷ lệ 1920x600 (16:5) */
        .hero-slider-box {
            position: relative;
            width: 100%;
            overflow: hidden;
            background-color: #0F2544;
        }

        /* Điện thoại: khung 300x250 cân đối, chữ luôn cách xa 4 viền và không mất chữ */
        .hero-slide-ratio {
            position: relative;
            width: 100%;
            aspect-ratio: 300 / 250;
            min-height: 250px;
            max-height: 360px;
        }

        /* Máy tính bảng */
        @media (min-width: 640px) {
            .hero-slide-ratio {
                aspect-ratio: 16 / 7;
                min-height: 320px;
                max-height: 440px;
            }
        }

        /* Máy tính: đúng tỷ lệ 1920 x 600 px */
        @media (min-width: 1024px) {
            .hero-slide-ratio {
                aspect-ratio: 1920 / 600;
                min-height: 360px;
                max-height: 600px;
            }
        }

        .hero-track {
            display: flex;
            width: 100%;
            height: 100%;
            transition: transform 0.65s cubic-bezier(0.22, 1, 0.36, 1);
        }

        .hero-slide {
            flex: 0 0 100%;
            width: 100%;
            height: 100%;
            position: relative;
            overflow: hidden;
        }

        /* Hiệu ứng rung nhẹ cho nút Hotline nổi bật */
        @keyframes softPulse {
            0%, 100% { box-shadow: 0 0 0 0 rgba(200, 16, 46, 0.45); }
            50% { box-shadow: 0 0 0 10px rgba(200, 16, 46, 0); }
        }

        .pulse-hotline {
            animation: softPulse 2.2s infinite;
        }

        /* Tùy chỉnh thanh cuộn cho bảng giá trên màn nhỏ */
        .table-scroll-wrap {
            width: 100%;
            overflow-x: auto;
            -webkit-overflow-scrolling: touch;
        }
    </style>
</head>
<body class="bg-white text-slate-800 antialiased">

    <!-- ===================================================================== -->
    <!-- HEADER CHUẨN FLATSOME: HÀNG 1 (LOGO NHỎ GỌN + TÌM KIẾM + GIỎ HÀNG)    -->
    <!-- KHÔNG ĐỂ NÚT GỌI NGAY TRÊN HEADER ĐỂ TRÁNH TRÀN VIỀN                  -->
    <!-- ===================================================================== -->
    <header class="sticky top-0 z-40 w-full bg-white shadow-sm border-b border-slate-200">
        <!-- Hàng trên: Logo + Ô tìm kiếm + Giỏ hàng -->
        <div class="w-full border-b border-slate-100 bg-white">
            <div class="container-95 py-2.5 flex items-center justify-between gap-2 sm:gap-4">
                <!-- Nút mở menu trên điện thoại -->
                <button id="mobileMenuBtn" type="button" aria-label="Mở danh mục"
                    class="lg:hidden flex items-center justify-center w-10 h-10 rounded-lg border border-slate-200 text-brand-navy hover:bg-slate-50 shrink-0">
                    <i class="fa-solid fa-bars text-lg"></i>
                </button>

                <!-- Logo chỉnh gọn nhỏ lại -->
                <a href="#trang-chu" class="flex items-center gap-2 shrink-0 min-w-0">
                    <img
                        src="https://drive.google.com/thumbnail?id=1bUV25lH-KBjg4WMzI1SGG8925a2nLlzr&sz=w600"
                        data-drive-id="1bUV25lH-KBjg4WMzI1SGG8925a2nLlzr"
                        alt="Logo Trung Tâm Chăm Sóc Xe 3S Đà Nẵng"
                        onerror="handleImgError(this, '1bUV25lH-KBjg4WMzI1SGG8925a2nLlzr', '3S DA NANG')"
                        class="h-9 sm:h-11 w-auto max-w-[125px] sm:max-w-[160px] object-contain rounded-md"
                    >
                    <div class="hidden xl:flex flex-col leading-tight">
                        <span class="text-sm font-extrabold text-brand-navy uppercase tracking-tight">Chăm Sóc Xe 3S</span>
                        <span class="text-[11px] font-medium text-brand-primary">chamsocxe3s.com</span>
                    </div>
                </a>

                <!-- Thanh tìm kiếm sản phẩm & dịch vụ (Hàng trên) -->
                <form id="headerSearchForm" class="flex-1 max-w-xl mx-1 sm:mx-4" onsubmit="handleSearchSubmit(event)">
                    <div class="relative flex items-center w-full">
                        <input
                            id="headerSearchInput"
                            type="text"
                            placeholder="Tìm dịch vụ, lốp, nhớt, ắc quy..."
                            class="w-full h-9 sm:h-10 pl-3.5 pr-10 text-xs sm:text-sm bg-slate-50 border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary focus:bg-white transition"
                        >
                        <button type="submit" aria-label="Tìm kiếm"
                            class="absolute right-0 top-0 h-9 sm:h-10 w-9 sm:w-10 flex items-center justify-center bg-brand-primary hover:bg-brand-dark text-white rounded-r-lg transition">
                            <i class="fa-solid fa-magnifying-glass text-xs sm:text-sm"></i>
                        </button>
                    </div>
                </form>

                <!-- Nút giỏ hàng (Hàng trên) -->
                <button id="openCartBtn" type="button" onclick="toggleCartDrawer(true)"
                    class="relative flex items-center gap-2 h-9 sm:h-10 px-2.5 sm:px-3.5 rounded-lg bg-brand-navy hover:bg-brand-navyLight text-white transition shrink-0">
                    <i class="fa-solid fa-cart-shopping text-sm"></i>
                    <span class="hidden sm:inline text-xs font-semibold whitespace-nowrap">Giỏ hàng</span>
                    <span id="cartCountBadge"
                        class="inline-flex items-center justify-center min-w-[20px] h-5 px-1 text-[11px] font-bold bg-brand-primary text-white rounded-full">0</span>
                </button>
            </div>
        </div>

        <!-- Hàng dưới (Máy tính): Thanh danh mục 1 hàng gọn đẹp, không xuống dòng -->
        <nav class="hidden lg:block w-full bg-brand-navy text-white">
            <div class="container-95">
                <ul class="nav-desktop-list py-2.5">
                    <li>
                        <a href="#trang-chu" class="nav-desktop-link px-3 py-1.5 rounded-md text-white hover:bg-white/10 uppercase">
                            Trang chủ
                        </a>
                    </li>
                    <li>
                        <a href="#gioi-thieu" class="nav-desktop-link px-3 py-1.5 rounded-md text-white hover:bg-white/10 uppercase">
                            Giới thiệu
                        </a>
                    </li>
                    <li class="nav-dropdown-wrapper">
                        <a href="#dich-vu-sua-chua" class="nav-desktop-link px-3 py-1.5 rounded-md text-white hover:bg-white/10 uppercase inline-flex items-center gap-1.5">
                            <span>Dịch vụ sửa chữa</span>
                            <i class="fa-solid fa-chevron-down text-[10px]"></i>
                        </a>
                        <!-- Menu con 5 hạng mục dịch vụ -->
                        <div class="nav-dropdown-menu absolute left-0 top-full pt-2 w-80 z-50">
                            <div class="bg-white text-slate-800 rounded-xl shadow-xl border border-slate-200 py-2 overflow-hidden">
                                <a href="#dv-bao-duong" class="block px-4 py-2.5 text-xs font-semibold hover:bg-slate-50 hover:text-brand-primary border-b border-slate-100">
                                    1. Bảo dưỡng định kỳ
                                </a>
                                <a href="#dv-dong-co" class="block px-4 py-2.5 text-xs font-semibold hover:bg-slate-50 hover:text-brand-primary border-b border-slate-100">
                                    2. Sửa chữa Động cơ – Hộp số
                                </a>
                                <a href="#dv-gam-lai" class="block px-4 py-2.5 text-xs font-semibold hover:bg-slate-50 hover:text-brand-primary border-b border-slate-100">
                                    3. Sửa chữa Hệ thống Gầm – Lái – Phanh
                                </a>
                                <a href="#dv-dien-lanh" class="block px-4 py-2.5 text-xs font-semibold hover:bg-slate-50 hover:text-brand-primary border-b border-slate-100">
                                    4. Điện – Điện lạnh ô tô
                                </a>
                                <a href="#dv-cuu-ho" class="block px-4 py-2.5 text-xs font-semibold hover:bg-slate-50 hover:text-brand-primary">
                                    5. Cứu hộ ô tô 24/7
                                </a>
                            </div>
                        </div>
                    </li>
                    <li>
                        <a href="#san-pham" class="nav-desktop-link px-3 py-1.5 rounded-md text-white hover:bg-white/10 uppercase">
                            Sản phẩm &amp; Phụ tùng
                        </a>
                    </li>
                    <li>
                        <a href="#bang-gia" class="nav-desktop-link px-3 py-1.5 rounded-md text-white hover:bg-white/10 uppercase">
                            Bảng giá
                        </a>
                    </li>
                    <li>
                        <a href="#tin-tuc" class="nav-desktop-link px-3 py-1.5 rounded-md text-white hover:bg-white/10 uppercase">
                            Tin tức
                        </a>
                    </li>
                    <li>
                        <a href="#lien-he" class="nav-desktop-link px-3 py-1.5 rounded-md text-white hover:bg-white/10 uppercase">
                            Liên hệ
                        </a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- Thanh danh mục cuộn ngang cực gọn trên điện thoại (tối ưu trải nghiệm chọn nhanh) -->
        <div class="lg:hidden w-full bg-brand-navy text-white overflow-x-auto">
            <div class="flex items-center gap-1 px-2 py-2 min-w-max">
                <a href="#trang-chu" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15">Trang chủ</a>
                <a href="#gioi-thieu" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15">Giới thiệu</a>
                <a href="#dich-vu-sua-chua" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15">Dịch vụ sửa chữa</a>
                <a href="#bang-gia" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15">Bảng giá</a>
                <a href="#tin-tuc" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15">Tin tức</a>
                <a href="#lien-he" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15">Liên hệ</a>
            </div>
        </div>
    </header>

    <!-- ===================================================================== -->
    <!-- MENU DRAWER CHO ĐIỆN THOẠI (CHUẨN FLATSOME OFF-CANVAS)                -->
    <!-- ===================================================================== -->
    <div id="mobileMenuOverlay" class="fixed inset-0 bg-slate-900/60 z-50 hidden" onclick="toggleMobileMenu(false)"></div>
    <aside id="mobileMenuDrawer" class="fixed top-0 left-0 bottom-0 w-72 max-w-[85vw] bg-white z-50 shadow-2xl transform -translate-x-full transition-transform duration-300 flex flex-col">
        <div class="flex items-center justify-between p-4 border-b border-slate-200 bg-brand-navy text-white">
            <span class="font-bold text-sm uppercase tracking-wide">Danh mục 3S Đà Nẵng</span>
            <button type="button" onclick="toggleMobileMenu(false)" aria-label="Đóng menu" class="w-8 h-8 flex items-center justify-center rounded-lg bg-white/10 hover:bg-white/20">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>
        <div class="flex-1 overflow-y-auto py-2">
            <a href="#trang-chu" onclick="toggleMobileMenu(false)" class="block px-4 py-3 text-sm font-semibold text-slate-800 border-b border-slate-100 hover:bg-slate-50">Trang chủ</a>
            <a href="#gioi-thieu" onclick="toggleMobileMenu(false)" class="block px-4 py-3 text-sm font-semibold text-slate-800 border-b border-slate-100 hover:bg-slate-50">Giới thiệu</a>

            <!-- Nhóm Dịch vụ sửa chữa -->
            <div class="border-b border-slate-100">
                <button type="button" onclick="toggleMobileSubmenu()" class="w-full flex items-center justify-between px-4 py-3 text-sm font-semibold text-slate-800 hover:bg-slate-50">
                    <span>Dịch vụ sửa chữa</span>
                    <i id="mobileSubmenuIcon" class="fa-solid fa-chevron-down text-xs text-slate-500 transition-transform"></i>
                </button>
                <div id="mobileSubmenuList" class="bg-slate-50 px-4 py-1 space-y-1">
                    <a href="#dv-bao-duong" onclick="toggleMobileMenu(false)" class="block py-2 text-xs font-medium text-slate-700 hover:text-brand-primary">• Bảo dưỡng định kỳ</a>
                    <a href="#dv-dong-co" onclick="toggleMobileMenu(false)" class="block py-2 text-xs font-medium text-slate-700 hover:text-brand-primary">• Sửa chữa Động cơ – Hộp số</a>
                    <a href="#dv-gam-lai" onclick="toggleMobileMenu(false)" class="block py-2 text-xs font-medium text-slate-700 hover:text-brand-primary">• Hệ thống Gầm – Lái – Phanh</a>
                    <a href="#dv-dien-lanh" onclick="toggleMobileMenu(false)" class="block py-2 text-xs font-medium text-slate-700 hover:text-brand-primary">• Điện – Điện lạnh ô tô</a>
                    <a href="#dv-cuu-ho" onclick="toggleMobileMenu(false)" class="block py-2 text-xs font-medium text-slate-700 hover:text-brand-primary">• Cứu hộ ô tô 24/7</a>
                </div>
            </div>

            <a href="#san-pham" onclick="toggleMobileMenu(false)" class="block px-4 py-3 text-sm font-semibold text-slate-800 border-b border-slate-100 hover:bg-slate-50">Sản phẩm &amp; Phụ tùng</a>
            <a href="#bang-gia" onclick="toggleMobileMenu(false)" class="block px-4 py-3 text-sm font-semibold text-slate-800 border-b border-slate-100 hover:bg-slate-50">Bảng giá</a>
            <a href="#tin-tuc" onclick="toggleMobileMenu(false)" class="block px-4 py-3 text-sm font-semibold text-slate-800 border-b border-slate-100 hover:bg-slate-50">Tin tức</a>
            <a href="#lien-he" onclick="toggleMobileMenu(false)" class="block px-4 py-3 text-sm font-semibold text-slate-800 hover:bg-slate-50">Liên hệ</a>
        </div>
        <div class="p-4 border-t border-slate-200 bg-slate-50 text-xs text-slate-600 space-y-1">
            <p class="font-bold text-brand-navy">477 Nguyễn Hữu Thọ, Cẩm Lệ, Đà Nẵng</p>
            <p>Hotline / Zalo: <strong class="text-brand-primary">0983.44.99.79</strong></p>
        </div>
    </aside>

    <!-- ===================================================================== -->
    <!-- SECTION 1: 2 BANNER TỰ TRƯỢT CHUYÊN NGHIỆP                            -->
    <!-- DESKTOP: 1920 x 600 px | MOBILE: 300 x 250 px                         -->
    <!-- HÌNH ẢNH VÀ CHỮ NẰM GỌN TRONG BANNER, CÁCH XA VIỀN, KHÔNG THIẾU CHỮ   -->
    <!-- ===================================================================== -->
    <section id="trang-chu" class="w-full bg-slate-100 py-2 sm:py-3">
        <div class="container-95">
            <div id="heroSliderBox" class="hero-slider-box rounded-xl shadow-md">
                <div class="hero-slide-ratio">
                    <div id="heroTrack" class="hero-track">

                        <!-- BANNER 1: TRUNG TÂM CHĂM SÓC XE 3S ĐÀ NẴNG -->
                        <div class="hero-slide">
                            <!-- Ảnh nền thực tế tại Gara nằm gọn trong khung -->
                            <img
                                src="https://drive.google.com/thumbnail?id=1jExzF72wBtUtRnMLuPbChR_xIO2amiqy&sz=w1600"
                                alt="Trung Tâm Chăm Sóc Xe 3S Đà Nẵng - Xưởng dịch vụ"
                                onerror="handleImgError(this, '1jExzF72wBtUtRnMLuPbChR_xIO2amiqy', 'TRUNG TAM CHAM SOC XE 3S DA NANG')"
                                class="absolute inset-0 w-full h-full object-cover object-center"
                            >
                            <!-- Lớp phủ tối tạo độ tương phản chữ rõ ràng -->
                            <div class="absolute inset-0 bg-gradient-to-r from-[#0B1B33]/92 via-[#0F2544]/78 to-[#0F2544]/40"></div>

                            <!-- Nội dung chữ đặt sâu vào trong, cách xa 4 viền banner -->
                            <div class="relative z-10 w-full h-full flex items-center px-10 py-6 sm:px-16 sm:py-10 lg:px-24 lg:py-12">
                                <div class="max-w-full sm:max-w-xl lg:max-w-2xl text-white space-y-2 sm:space-y-3.5">
                                    <p class="text-[10px] sm:text-xs lg:text-sm font-semibold uppercase tracking-widest text-amber-300">
                                        Công Ty TNHH MTV Thái Thịnh Nam • Đà Nẵng
                                    </p>
                                    <h1 class="text-base sm:text-2xl lg:text-4xl font-extrabold leading-snug text-white">
                                        TRUNG TÂM CHĂM SÓC XE 3S ĐÀ NẴNG
                                    </h1>
                                    <p class="text-[11px] sm:text-sm lg:text-base text-slate-200 leading-relaxed">
                                        Bảo dưỡng định kỳ – Sửa chữa Máy, Gầm, Điện lạnh – Thay lốp &amp; Phụ tùng chính hãng tại 477 Nguyễn Hữu Thọ, Cẩm Lệ.
                                    </p>
                                    <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                                        <a href="#bao-gia-form" class="inline-flex items-center gap-1.5 px-3.5 py-2 sm:px-5 sm:py-2.5 text-[11px] sm:text-sm font-bold bg-brand-primary hover:bg-brand-dark text-white rounded-lg transition">
                                            <i class="fa-solid fa-calendar-check"></i>
                                            <span>Đặt lịch &amp; Báo giá</span>
                                        </a>
                                        <a href="#dich-vu-sua-chua" class="inline-flex items-center gap-1.5 px-3.5 py-2 sm:px-5 sm:py-2.5 text-[11px] sm:text-sm font-semibold bg-white/15 hover:bg-white/25 text-white border border-white/30 rounded-lg transition">
                                            <span>Xem dịch vụ</span>
                                        </a>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <!-- BANNER 2: BẢO DƯỠNG TOÀN DIỆN & CỨU HỘ 24/7 -->
                        <div class="hero-slide">
                            <img
                                src="https://drive.google.com/thumbnail?id=19FKSSFk_7mhto7FhTzZSajWCLP2X7oby&sz=w1600"
                                alt="Bảo dưỡng định kỳ và Cứu hộ ô tô 24/7 Đà Nẵng"
                                onerror="handleImgError(this, '19FKSSFk_7mhto7FhTzZSajWCLP2X7oby', 'BAO DUONG VA CUU HO 24/7')"
                                class="absolute inset-0 w-full h-full object-cover object-center"
                            >
                            <div class="absolute inset-0 bg-gradient-to-r from-[#1A0D12]/92 via-[#0F2544]/80 to-[#0F2544]/40"></div>

                            <div class="relative z-10 w-full h-full flex items-center px-10 py-6 sm:px-16 sm:py-10 lg:px-24 lg:py-12">
                                <div class="max-w-full sm:max-w-xl lg:max-w-2xl text-white space-y-2 sm:space-y-3.5">
                                    <p class="text-[10px] sm:text-xs lg:text-sm font-semibold uppercase tracking-widest text-amber-300">
                                        Chẩn đoán chuyên sâu • Báo giá minh bạch
                                    </p>
                                    <h2 class="text-base sm:text-2xl lg:text-4xl font-extrabold leading-snug text-white">
                                        BẢO DƯỠNG CHUẨN HÃNG &amp; CỨU HỘ Ô TÔ 24/7
                                    </h2>
                                    <p class="text-[11px] sm:text-sm lg:text-base text-slate-200 leading-relaxed">
                                        Hỗ trợ nhanh kích bình ắc quy, thay lốp lưu động, cẩu kéo xe gặp sự cố tại Đà Nẵng. Gọi ngay 0983.44.99.79.
                                    </p>
                                    <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                                        <a href="tel:0983449979" class="inline-flex items-center gap-1.5 px-3.5 py-2 sm:px-5 sm:py-2.5 text-[11px] sm:text-sm font-bold bg-brand-primary hover:bg-brand-dark text-white rounded-lg transition">
                                            <i class="fa-solid fa-phone"></i>
                                            <span>Hotline: 0983.44.99.79</span>
                                        </a>
                                        <a href="#bang-gia" class="inline-flex items-center gap-1.5 px-3.5 py-2 sm:px-5 sm:py-2.5 text-[11px] sm:text-sm font-semibold bg-white/15 hover:bg-white/25 text-white border border-white/30 rounded-lg transition">
                                            <span>Xem bảng giá</span>
                                        </a>
                                    </div>
                                </div>
                            </div>
                        </div>

                    </div>
                </div>

                <!-- Nút chuyển trái / phải gọn gàng -->
                <button type="button" onclick="prevSlide()" aria-label="Banner trước"
                    class="absolute left-2 sm:left-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/40 hover:bg-brand-primary text-white flex items-center justify-center transition">
                    <i class="fa-solid fa-chevron-left text-xs sm:text-sm"></i>
                </button>
                <button type="button" onclick="nextSlide()" aria-label="Banner tiếp theo"
                    class="absolute right-2 sm:right-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/40 hover:bg-brand-primary text-white flex items-center justify-center transition">
                    <i class="fa-solid fa-chevron-right text-xs sm:text-sm"></i>
                </button>

                <!-- Chỉ báo slide -->
                <div class="absolute bottom-2.5 sm:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                    <button type="button" onclick="goToSlide(0)" id="dot-0" aria-label="Chuyển banner 1" class="w-6 h-2 rounded-full bg-brand-primary transition-all"></button>
                    <button type="button" onclick="goToSlide(1)" id="dot-1" aria-label="Chuyển banner 2" class="w-2.5 h-2 rounded-full bg-white/60 hover:bg-white transition-all"></button>
                </div>
            </div>
        </div>
    </section>

    <!-- ===================================================================== -->
    <!-- SECTION 2: 4 CAM KẾT CỐT LÕI (PHONG CÁCH OTOBAOKHOA / FLATSOME)       -->
    <!-- ===================================================================== -->
    <section class="w-full py-6 sm:py-8 bg-white border-b border-slate-100">
        <div class="container-95">
            <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-5">
                <div class="flex items-start gap-3 p-3.5 sm:p-4 rounded-xl bg-brand-surface border border-slate-200/80">
                    <div class="w-10 h-10 rounded-lg bg-brand-primary/10 text-brand-primary flex items-center justify-center shrink-0">
                        <i class="fa-solid fa-truck-medical text-lg"></i>
                    </div>
                    <div class="min-w-0">
                        <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Cứu hộ 24/7</h3>
                        <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5">Hỗ trợ nhanh toàn Đà Nẵng</p>
                    </div>
                </div>
                <div class="flex items-start gap-3 p-3.5 sm:p-4 rounded-xl bg-brand-surface border border-slate-200/80">
                    <div class="w-10 h-10 rounded-lg bg-brand-primary/10 text-brand-primary flex items-center justify-center shrink-0">
                        <i class="fa-solid fa-shield-halved text-lg"></i>
                    </div>
                    <div class="min-w-0">
                        <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Phụ tùng chính hãng</h3>
                        <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5">Xuất xứ rõ ràng, bảo hành đầy đủ</p>
                    </div>
                </div>
                <div class="flex items-start gap-3 p-3.5 sm:p-4 rounded-xl bg-brand-surface border border-slate-200/80">
                    <div class="w-10 h-10 rounded-lg bg-brand-primary/10 text-brand-primary flex items-center justify-center shrink-0">
                        <i class="fa-solid fa-screwdriver-wrench text-lg"></i>
                    </div>
                    <div class="min-w-0">
                        <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Kỹ thuật viên giỏi</h3>
                        <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5">Giàu kinh nghiệm đa dòng xe</p>
                    </div>
                </div>
                <div class="flex items-start gap-3 p-3.5 sm:p-4 rounded-xl bg-brand-surface border border-slate-200/80">
                    <div class="w-10 h-10 rounded-lg bg-brand-primary/10 text-brand-primary flex items-center justify-center shrink-0">
                        <i class="fa-solid fa-file-invoice-dollar text-lg"></i>
                    </div>
                    <div class="min-w-0">
                        <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Báo giá minh bạch</h3>
                        <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5">Duyệt giá rõ ràng trước khi làm</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- ===================================================================== -->
    <!-- SECTION 3: GIỚI THIỆU TRUNG TÂM CHĂM SÓC XE 3S ĐÀ NẴNG                -->
    <!-- ===================================================================== -->
    <section id="gioi-thieu" class="w-full py-10 sm:py-14 bg-white">
        <div class="container-95">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-10 items-center">
                <!-- Cột trái: Ảnh xưởng thực tế -->
                <div class="lg:col-span-6">
                    <div class="rounded-xl overflow-hidden border border-slate-200 shadow-sm bg-slate-100">
                        <img
                            src="https://drive.google.com/thumbnail?id=1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu&sz=w1200"
                            alt="Không gian xưởng Trung Tâm Chăm Sóc Xe 3S Đà Nẵng"
                            onerror="handleImgError(this, '1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu', 'XUONG 3S DA NANG')"
                            class="w-full aspect-[16/10] object-cover"
                        >
                    </div>
                </div>

                <!-- Cột phải: Nội dung giới thiệu -->
                <div class="lg:col-span-6 space-y-4">
                    <div>
                        <p class="text-xs font-bold uppercase tracking-wider text-brand-primary">Về chúng tôi</p>
                        <h2 class="text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand-navy mt-1 leading-snug">
                            Trung Tâm Chăm Sóc Xe 3S Đà Nẵng – Công Ty TNHH MTV Thái Thịnh Nam
                        </h2>
                        <div class="w-16 h-1 bg-brand-primary rounded-full mt-3"></div>
                    </div>

                    <p class="text-sm sm:text-[15px] text-slate-600 leading-relaxed">
                        Tọa lạc tại mặt tiền rộng rãi <strong>477 Nguyễn Hữu Thọ, Cẩm Lệ, Đà Nẵng</strong>, Trung Tâm Chăm Sóc Xe 3S Đà Nẵng là địa chỉ uy tín hàng đầu chuyên bảo dưỡng định kỳ, sửa chữa máy – gầm – điện lạnh, phân phối lốp ô tô, dầu nhớt và bình ắc quy chính hãng cho mọi dòng xe du lịch và bán tải.
                    </p>
                    <p class="text-sm sm:text-[15px] text-slate-600 leading-relaxed">
                        Với hệ thống cầu nâng hiện đại, máy đọc lỗi chẩn đoán chuyên dụng, thiết bị cân chỉnh thước lái cùng đội ngũ kỹ thuật viên tay nghề cao, chúng tôi cam kết chăm sóc chiếc xe của bạn đúng kỹ thuật, tối ưu chi phí và đảm bảo an toàn tuyệt đối trên mọi hành trình.
                    </p>

                    <!-- Thông số uy tín dạng lưới đơn giản dễ dựng UX Builder -->
                    <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 pt-2">
                        <div class="p-3 rounded-xl bg-brand-surface text-center border border-slate-200/70">
                            <div class="text-lg sm:text-xl font-extrabold text-brand-primary">10+</div>
                            <div class="text-[11px] sm:text-xs font-medium text-slate-600">Năm kinh nghiệm</div>
                        </div>
                        <div class="p-3 rounded-xl bg-brand-surface text-center border border-slate-200/70">
                            <div class="text-lg sm:text-xl font-extrabold text-brand-primary">5000+</div>
                            <div class="text-[11px] sm:text-xs font-medium text-slate-600">Lượt xe phục vụ</div>
                        </div>
                        <div class="p-3 rounded-xl bg-brand-surface text-center border border-slate-200/70">
                            <div class="text-lg sm:text-xl font-extrabold text-brand-primary">100%</div>
                            <div class="text-[11px] sm:text-xs font-medium text-slate-600">Vật tư chính hãng</div>
                        </div>
                        <div class="p-3 rounded-xl bg-brand-surface text-center border border-slate-200/70">
                            <div class="text-lg sm:text-xl font-extrabold text-brand-primary">24/7</div>
                            <div class="text-[11px] sm:text-xs font-medium text-slate-600">Cứu hộ khẩn cấp</div>
                        </div>
                    </div>

                    <div class="pt-2 flex flex-wrap gap-3">
                        <a href="#bao-gia-form" class="px-5 py-2.5 text-sm font-bold bg-brand-primary hover:bg-brand-dark text-white rounded-lg transition">
                            Nhận tư vấn miễn phí
                        </a>
                        <a href="#lien-he" class="px-5 py-2.5 text-sm font-semibold border border-brand-navy text-brand-navy hover:bg-brand-navy hover:text-white rounded-lg transition">
                            Xem bản đồ gara
                        </a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- ===================================================================== -->
    <!-- SECTION 4: DỊCH VỤ SỬA CHỮA (5 HẠNG MỤC CHÍNH & ẢNH DRIVE THỰC TẾ)    -->
    <!-- ===================================================================== -->
    <section id="dich-vu-sua-chua" class="w-full py-10 sm:py-14 bg-brand-surface border-y border-slate-200/70">
        <div class="container-95">
            <!-- Tiêu đề mục chuẩn Flatsome -->
            <div class="text-center max-w-2xl mx-auto mb-8 sm:mb-10">
                <p class="text-xs font-bold uppercase tracking-wider text-brand-primary">Dịch vụ chuyên nghiệp</p>
                <h2 class="text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand-navy mt-1">
                    Dịch Vụ Sửa Chữa &amp; Bảo Dưỡng Ô Tô 3S
                </h2>
                <div class="w-16 h-1 bg-brand-primary rounded-full mx-auto mt-3"></div>
                <p class="text-xs sm:text-sm text-slate-600 mt-3">
                    Quy trình tiếp nhận, kiểm tra và báo giá rõ ràng từng hạng mục cho mọi dòng xe Toyota, Hyundai, Kia, Mazda, Ford, Honda, VinFast, Mercedes, BMW...
                </p>
            </div>

            <!-- Lưới 5 dịch vụ: 1 cột mobile / 2 cột tablet / 3 cột desktop -->
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-5 sm:gap-6">

                <!-- 1. Bảo dưỡng định kỳ -->
                <article id="dv-bao-duong" class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
                    <div class="w-full aspect-[16/10] bg-slate-100 overflow-hidden">
                        <img
                            src="https://drive.google.com/thumbnail?id=1a3CRD0OD18IqYnifu1aszKoBytwDypd0&sz=w1000"
                            alt="Bảo dưỡng định kỳ ô tô 3S Đà Nẵng"
                            onerror="handleImgError(this, '1a3CRD0OD18IqYnifu1aszKoBytwDypd0', 'BAO DUONG DINH KY')"
                            class="w-full h-full object-cover hover:scale-105 transition duration-500"
                        >
                    </div>
                    <div class="p-4 sm:p-5 flex-1 flex flex-col">
                        <h3 class="text-base sm:text-lg font-bold text-brand-navy">Bảo dưỡng định kỳ</h3>
                        <p class="text-xs sm:text-sm text-slate-600 mt-2 leading-relaxed flex-1">
                            Thay nhớt động cơ, lọc nhớt, lọc gió động cơ, lọc gió điều hòa và bảo dưỡng tổng thể theo cấp (5.000km, 10.000km, 20.000km, 40.000km...) giúp xe vận hành bền bỉ, tiết kiệm nhiên liệu.
                        </p>
                        <div class="mt-4 pt-3 border-t border-slate-100 flex items-center justify-between gap-2">
                            <button type="button" onclick="selectServiceForQuote('Bảo dưỡng định kỳ')"
                                class="text-xs sm:text-sm font-bold text-brand-primary hover:text-brand-dark inline-flex items-center gap-1.5">
                                <span>Đặt lịch bảo dưỡng</span>
                                <i class="fa-solid fa-arrow-right text-xs"></i>
                            </button>
                            <a href="tel:0983449979" class="text-xs font-semibold text-slate-500 hover:text-brand-navy">0983.44.99.79</a>
                        </div>
                    </div>
                </article>

                <!-- 2. Sửa chữa Động cơ – Hộp số -->
                <article id="dv-dong-co" class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
                    <div class="w-full aspect-[16/10] bg-slate-100 overflow-hidden">
                        <img
                            src="https://drive.google.com/thumbnail?id=1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX&sz=w1000"
                            alt="Sửa chữa Động cơ – Hộp số ô tô"
                            onerror="handleImgError(this, '1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX', 'DONG CO HOP SO')"
                            class="w-full h-full object-cover hover:scale-105 transition duration-500"
                        >
                    </div>
                    <div class="p-4 sm:p-5 flex-1 flex flex-col">
                        <h3 class="text-base sm:text-lg font-bold text-brand-navy">Sửa chữa Động cơ – Hộp số</h3>
                        <p class="text-xs sm:text-sm text-slate-600 mt-2 leading-relaxed flex-1">
                            Đại tu máy, sửa chữa hộp số tự động / số sàn, thay dầu hộp số tuần hoàn, xử lý triệt để tình trạng chảy nhớt, động cơ rung giật, máy yếu, hao xăng và quá nhiệt.
                        </p>
                        <div class="mt-4 pt-3 border-t border-slate-100 flex items-center justify-between gap-2">
                            <button type="button" onclick="selectServiceForQuote('Sửa chữa Động cơ – Hộp số')"
                                class="text-xs sm:text-sm font-bold text-brand-primary hover:text-brand-dark inline-flex items-center gap-1.5">
                                <span>Yêu cầu kiểm tra</span>
                                <i class="fa-solid fa-arrow-right text-xs"></i>
                            </button>
                            <a href="tel:0983449979" class="text-xs font-semibold text-slate-500 hover:text-brand-navy">0983.44.99.79</a>
                        </div>
                    </div>
                </article>

                <!-- 3. Sửa chữa Hệ thống Gầm – Lái – Phanh -->
                <article id="dv-gam-lai" class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
                    <div class="w-full aspect-[16/10] bg-slate-100 overflow-hidden">
                        <img
                            src="https://drive.google.com/thumbnail?id=1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0&sz=w1000"
                            alt="Sửa chữa Hệ thống Gầm – Lái – Phanh ô tô"
                            onerror="handleImgError(this, '1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0', 'GAM LAI PHANH')"
                            class="w-full h-full object-cover hover:scale-105 transition duration-500"
                        >
                    </div>
                    <div class="p-4 sm:p-5 flex-1 flex flex-col">
                        <h3 class="text-base sm:text-lg font-bold text-brand-navy">Sửa chữa Hệ thống Gầm – Lái – Phanh</h3>
                        <p class="text-xs sm:text-sm text-slate-600 mt-2 leading-relaxed flex-1">
                            Cân chỉnh thước lái, cân bằng động bánh xe, thay phuộc giảm xóc, bảo dưỡng hệ thống phanh (thắng), láng đĩa phanh, thay má phanh và rô-tuyn giúp xe chạy êm, chắc lái.
                        </p>
                        <div class="mt-4 pt-3 border-t border-slate-100 flex items-center justify-between gap-2">
                            <button type="button" onclick="selectServiceForQuote('Sửa chữa Hệ thống Gầm – Lái – Phanh')"
                                class="text-xs sm:text-sm font-bold text-brand-primary hover:text-brand-dark inline-flex items-center gap-1.5">
                                <span>Đặt lịch kiểm tra</span>
                                <i class="fa-solid fa-arrow-right text-xs"></i>
                            </button>
                            <a href="tel:0983449979" class="text-xs font-semibold text-slate-500 hover:text-brand-navy">0983.44.99.79</a>
                        </div>
                    </div>
                </article>

                <!-- 4. Điện – Điện lạnh ô tô -->
                <article id="dv-dien-lanh" class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
                    <div class="w-full aspect-[16/10] bg-slate-100 overflow-hidden">
                        <img
                            src="https://drive.google.com/thumbnail?id=1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ&sz=w1000"
                            alt="Điện – Điện lạnh ô tô chuyên sâu"
                            onerror="handleImgError(this, '1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ', 'DIEN - DIEN LANH')"
                            class="w-full h-full object-cover hover:scale-105 transition duration-500"
                        >
                    </div>
                    <div class="p-4 sm:p-5 flex-1 flex flex-col">
                        <h3 class="text-base sm:text-lg font-bold text-brand-navy">Điện – Điện lạnh ô tô</h3>
                        <p class="text-xs sm:text-sm text-slate-600 mt-2 leading-relaxed flex-1">
                            Sửa chữa hệ thống điều hòa (bơm gas lạnh, vệ sinh dàn lạnh nội soi, thay lốc lạnh), chẩn đoán lỗi hộp đen ECU bằng máy đọc lỗi chuyên dụng, sửa hệ thống khởi động và máy phát.
                        </p>
                        <div class="mt-4 pt-3 border-t border-slate-100 flex items-center justify-between gap-2">
                            <button type="button" onclick="selectServiceForQuote('Điện – Điện lạnh ô tô')"
                                class="text-xs sm:text-sm font-bold text-brand-primary hover:text-brand-dark inline-flex items-center gap-1.5">
                                <span>Nhận báo giá ngay</span>
                                <i class="fa-solid fa-arrow-right text-xs"></i>
                            </button>
                            <a href="tel:0983449979" class="text-xs font-semibold text-slate-500 hover:text-brand-navy">0983.44.99.79</a>
                        </div>
                    </div>
                </article>

                <!-- 5. Cứu hộ ô tô 24/7 -->
                <article id="dv-cuu-ho" class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
                    <div class="w-full aspect-[16/10] bg-slate-100 overflow-hidden">
                        <img
                            src="https://drive.google.com/thumbnail?id=1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514&sz=w1000"
                            alt="Cứu hộ ô tô 24/7 tại Đà Nẵng"
                            onerror="handleImgError(this, '1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514', 'CUU HO O TO 24/7')"
                            class="w-full h-full object-cover hover:scale-105 transition duration-500"
                        >
                    </div>
                    <div class="p-4 sm:p-5 flex-1 flex flex-col">
                        <h3 class="text-base sm:text-lg font-bold text-brand-navy">Cứu hộ ô tô 24/7</h3>
                        <p class="text-xs sm:text-sm text-slate-600 mt-2 leading-relaxed flex-1">
                            Phục vụ khẩn cấp 24/7 trên địa bàn Đà Nẵng và khu vực lân cận: kích bình ắc quy, thay bình tận nơi, thay lốp dự phòng, vá lốp lưu động và cẩu kéo xe gặp sự cố về xưởng.
                        </p>
                        <div class="mt-4 pt-3 border-t border-slate-100 flex items-center justify-between gap-2">
                            <button type="button" onclick="selectServiceForQuote('Cứu hộ ô tô 24/7')"
                                class="text-xs sm:text-sm font-bold text-brand-primary hover:text-brand-dark inline-flex items-center gap-1.5">
                                <span>Gọi cứu hộ khẩn cấp</span>
                                <i class="fa-solid fa-arrow-right text-xs"></i>
                            </button>
                            <a href="tel:0983449979" class="text-xs font-semibold text-slate-500 hover:text-brand-navy">0983.44.99.79</a>
                        </div>
                    </div>
                </article>

                <!-- Thẻ hỗ trợ nhanh theo phong cách otobaokhoa -->
                <div class="bg-brand-navy text-white rounded-xl p-5 sm:p-6 flex flex-col justify-between shadow-sm">
                    <div class="space-y-3">
                        <p class="text-xs font-semibold uppercase tracking-wider text-amber-300">Hỗ trợ kỹ thuật trực tiếp</p>
                        <h3 class="text-lg sm:text-xl font-extrabold leading-snug">
                            Xe bạn đang có dấu hiệu bất thường?
                        </h3>
                        <p class="text-xs sm:text-sm text-slate-300 leading-relaxed">
                            Liên hệ trực tiếp kỹ thuật viên Trung Tâm Chăm Sóc Xe 3S Đà Nẵng để được kiểm tra lỗi miễn phí và báo giá chi tiết trước khi thực hiện.
                        </p>
                    </div>
                    <div class="mt-6 space-y-2.5">
                        <a href="tel:0983449979" class="w-full py-2.5 px-4 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-sm font-bold flex items-center justify-center gap-2 transition">
                            <i class="fa-solid fa-phone-volume"></i>
                            <span>Hotline: 0983.44.99.79</span>
                        </a>
                        <a href="https://zalo.me/0983449979" target="_blank" rel="noopener" class="w-full py-2.5 px-4 rounded-lg bg-white/10 hover:bg-white/20 text-white text-sm font-semibold flex items-center justify-center gap-2 border border-white/20 transition">
                            <i class="fa-solid fa-comments"></i>
                            <span>Nhắn Zalo gửi tình trạng xe</span>
                        </a>
                    </div>
                </div>

            </div>
        </div>
    </section>

    <!-- ===================================================================== -->
    <!-- SECTION 5: SẢN PHẨM & GÓI DỊCH VỤ (CHIA 2 CỘT TRÊN ĐIỆN THOẠI)        -->
    <!-- TÊN SẢN PHẨM HIỂN THỊ ĐẦY ĐỦ, KHÔNG TRÀN VIỀN, KHÔNG THIẾU CHỮ        -->
    <!-- ===================================================================== -->
    <section id="san-pham" class="w-full py-10 sm:py-14 bg-white">
        <div class="container-95">
            <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-6 sm:mb-8">
                <div>
                    <p class="text-xs font-bold uppercase tracking-wider text-brand-primary">Sản phẩm &amp; Gói dịch vụ 3S</p>
                    <h2 class="text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand-navy mt-1">
                        Lốp Xe – Dầu Nhớt – Ắc Quy – Gói Bảo Dưỡng
                    </h2>
                    <div class="w-16 h-1 bg-brand-primary rounded-full mt-2.5"></div>
                </div>

                <!-- Bộ lọc danh mục sản phẩm gọn gàng -->
                <div id="productFilterTabs" class="flex flex-wrap gap-1.5 sm:gap-2">
                    <button type="button" data-cat="all" onclick="filterProducts('all')"
                        class="prod-filter-btn px-3 py-1.5 text-xs font-semibold rounded-lg bg-brand-navy text-white transition">Tất cả</button>
                    <button type="button" data-cat="baoduong" onclick="filterProducts('baoduong')"
                        class="prod-filter-btn px-3 py-1.5 text-xs font-semibold rounded-lg bg-slate-100 text-slate-700 hover:bg-slate-200 transition">Gói bảo dưỡng</button>
                    <button type="button" data-cat="daunhot" onclick="filterProducts('daunhot')"
                        class="prod-filter-btn px-3 py-1.5 text-xs font-semibold rounded-lg bg-slate-100 text-slate-700 hover:bg-slate-200 transition">Dầu nhớt</button>
                    <button type="button" data-cat="lopxe" onclick="filterProducts('lopxe')"
                        class="prod-filter-btn px-3 py-1.5 text-xs font-semibold rounded-lg bg-slate-100 text-slate-700 hover:bg-slate-200 transition">Lốp &amp; Gầm</button>
                    <button type="button" data-cat="acquy" onclick="filterProducts('acquy')"
                        class="prod-filter-btn px-3 py-1.5 text-xs font-semibold rounded-lg bg-slate-100 text-slate-700 hover:bg-slate-200 transition">Ắc quy &amp; Điện lạnh</button>
                </div>
            </div>

            <!-- Thông báo kết quả tìm kiếm (nếu người dùng tìm từ header) -->
            <div id="searchStatusBar" class="hidden mb-5 p-3 rounded-lg bg-slate-50 border border-slate-200 flex items-center justify-between gap-2 text-xs sm:text-sm">
                <span id="searchStatusText" class="text-slate-700"></span>
                <button type="button" onclick="resetSearch()" class="text-brand-primary font-bold hover:underline shrink-0">Xem tất cả</button>
            </div>

            <!-- Lưới sản phẩm: CHẮC CHẮN 2 CỘT TRÊN ĐIỆN THOẠI (grid-cols-2), 4 CỘT TRÊN MÁY TÍNH -->
            <div id="productGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-3 sm:gap-5">
                <!-- Danh sách sản phẩm được render tự động từ JS bên dưới -->
            </div>
        </div>
    </section>

    <!-- ===================================================================== -->
    <!-- SECTION 6: BẢNG GIÁ DỊCH VỤ MINH BẠCH                                 -->
    <!-- ===================================================================== -->
    <section id="bang-gia" class="w-full py-10 sm:py-14 bg-brand-surface border-y border-slate-200/70">
        <div class="container-95">
            <div class="text-center max-w-2xl mx-auto mb-8">
                <p class="text-xs font-bold uppercase tracking-wider text-brand-primary">Chi phí rõ ràng</p>
                <h2 class="text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand-navy mt-1">
                    Bảng Giá Dịch Vụ Tham Khảo
                </h2>
                <div class="w-16 h-1 bg-brand-primary rounded-full mx-auto mt-3"></div>
                <p class="text-xs sm:text-sm text-slate-600 mt-3">
                    Giá có thể thay đổi tùy theo dòng xe và loại vật tư khách hàng lựa chọn. Chúng tôi luôn gửi bảng báo giá chi tiết trước khi tiến hành sửa chữa.
                </p>
            </div>

            <div class="bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden">
                <div class="table-scroll-wrap">
                    <table class="w-full text-left border-collapse min-w-[600px]">
                        <thead>
                            <tr class="bg-brand-navy text-white text-xs sm:text-sm">
                                <th class="py-3.5 px-4 font-bold">Hạng mục dịch vụ</th>
                                <th class="py-3.5 px-4 font-bold">Nội dung thực hiện cơ bản</th>
                                <th class="py-3.5 px-4 font-bold whitespace-nowrap">Giá tham khảo</th>
                                <th class="py-3.5 px-4 font-bold text-center whitespace-nowrap">Đặt lịch</th>
                            </tr>
                        </thead>
                        <tbody class="divide-y divide-slate-200 text-xs sm:text-sm text-slate-700">
                            <tr class="hover:bg-slate-50 transition">
                                <td class="py-3.5 px-4 font-bold text-brand-navy">Bảo dưỡng cấp 5.000 km</td>
                                <td class="py-3.5 px-4">Thay nhớt động cơ, vệ sinh lọc gió, kiểm tra gầm, lốp và hệ thống phanh</td>
                                <td class="py-3.5 px-4 font-bold text-brand-primary whitespace-nowrap">Từ 650.000đ</td>
                                <td class="py-3.5 px-4 text-center">
                                    <button type="button" onclick="selectServiceForQuote('Bảo dưỡng cấp 5.000 km')"
                                        class="px-3 py-1.5 text-xs font-semibold bg-brand-navy hover:bg-brand-primary text-white rounded-md transition whitespace-nowrap">Chọn gói</button>
                                </td>
                            </tr>
                            <tr class="hover:bg-slate-50 transition">
                                <td class="py-3.5 px-4 font-bold text-brand-navy">Bảo dưỡng cấp 10.000 km</td>
                                <td class="py-3.5 px-4">Thay nhớt, lọc nhớt, đảo lốp cân bằng động, kiểm tra ắc quy &amp; nước làm mát</td>
                                <td class="py-3.5 px-4 font-bold text-brand-primary whitespace-nowrap">Từ 1.150.000đ</td>
                                <td class="py-3.5 px-4 text-center">
                                    <button type="button" onclick="selectServiceForQuote('Bảo dưỡng cấp 10.000 km')"
                                        class="px-3 py-1.5 text-xs font-semibold bg-brand-navy hover:bg-brand-primary text-white rounded-md transition whitespace-nowrap">Chọn gói</button>
                                </td>
                            </tr>
                            <tr class="hover:bg-slate-50 transition">
                                <td class="py-3.5 px-4 font-bold text-brand-navy">Bảo dưỡng cấp lớn 40.000 km</td>
                                <td class="py-3.5 px-4">Thay nhớt, lọc nhớt, lọc gió, bugi, dầu phanh, dầu hộp số, kiểm tra toàn bộ gầm</td>
                                <td class="py-3.5 px-4 font-bold text-brand-primary whitespace-nowrap">Từ 2.850.000đ</td>
                                <td class="py-3.5 px-4 text-center">
                                    <button type="button" onclick="selectServiceForQuote('Bảo dưỡng cấp lớn 40.000 km')"
                                        class="px-3 py-1.5 text-xs font-semibold bg-brand-navy hover:bg-brand-primary text-white rounded-md transition whitespace-nowrap">Chọn gói</button>
                                </td>
                            </tr>
                            <tr class="hover:bg-slate-50 transition">
                                <td class="py-3.5 px-4 font-bold text-brand-navy">Cân chỉnh thước lái &amp; bảo dưỡng phanh</td>
                                <td class="py-3.5 px-4">Cân chỉnh góc đặt bánh xe, vệ sinh bảo dưỡng 4 cụm phanh, kiểm tra rô-tuyn</td>
                                <td class="py-3.5 px-4 font-bold text-brand-primary whitespace-nowrap">Từ 450.000đ</td>
                                <td class="py-3.5 px-4 text-center">
                                    <button type="button" onclick="selectServiceForQuote('Cân chỉnh thước lái & bảo dưỡng phanh')"
                                        class="px-3 py-1.5 text-xs font-semibold bg-brand-navy hover:bg-brand-primary text-white rounded-md transition whitespace-nowrap">Chọn gói</button>
                                </td>
                            </tr>
                            <tr class="hover:bg-slate-50 transition">
                                <td class="py-3.5 px-4 font-bold text-brand-navy">Vệ sinh dàn lạnh &amp; nạp gas điều hòa</td>
                                <td class="py-3.5 px-4">Vệ sinh dàn lạnh nội soi không tháo táp-lô, hút chân không và nạp gas lạnh R134a</td>
                                <td class="py-3.5 px-4 font-bold text-brand-primary whitespace-nowrap">Từ 550.000đ</td>
                                <td class="py-3.5 px-4 text-center">
                                    <button type="button" onclick="selectServiceForQuote('Vệ sinh dàn lạnh & nạp gas điều hòa')"
                                        class="px-3 py-1.5 text-xs font-semibold bg-brand-navy hover:bg-brand-primary text-white rounded-md transition whitespace-nowrap">Chọn gói</button>
                                </td>
                            </tr>
                            <tr class="hover:bg-slate-50 transition">
                                <td class="py-3.5 px-4 font-bold text-brand-navy">Cứu hộ ô tô 24/7 tại Đà Nẵng</td>
                                <td class="py-3.5 px-4">Kích bình ắc quy, vá/thay lốp dự phòng tận nơi, xe sàn trượt kéo xe về gara</td>
                                <td class="py-3.5 px-4 font-bold text-brand-primary whitespace-nowrap">Liên hệ nhanh</td>
                                <td class="py-3.5 px-4 text-center">
                                    <a href="tel:0983449979"
                                        class="inline-block px-3 py-1.5 text-xs font-semibold bg-brand-primary hover:bg-brand-dark text-white rounded-md transition whitespace-nowrap">Gọi 0983.44.99.79</a>
                                </td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>
        </div>
    </section>

    <!-- ===================================================================== -->
    <!-- SECTION 7: HÌNH ẢNH THỰC TẾ TẠI GARA 3S ĐÀ NẴNG (ĐỦ 9 ẢNH DRIVE)     -->
    <!-- ===================================================================== -->
    <section id="hinh-anh-gara" class="w-full py-10 sm:py-14 bg-white">
        <div class="container-95">
            <div class="text-center max-w-2xl mx-auto mb-8">
                <p class="text-xs font-bold uppercase tracking-wider text-brand-primary">Cơ sở vật chất</p>
                <h2 class="text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand-navy mt-1">
                    Hình Ảnh Thực Tế Tại Gara 3S Đà Nẵng
                </h2>
                <div class="w-16 h-1 bg-brand-primary rounded-full mx-auto mt-3"></div>
                <p class="text-xs sm:text-sm text-slate-600 mt-3">
                    Không gian xưởng rộng rãi tại 477 Nguyễn Hữu Thọ, Cẩm Lệ với đầy đủ cầu nâng, thiết bị kiểm tra và kho phụ tùng chính hãng.
                </p>
            </div>

            <!-- Lưới 9 ảnh thực tế (2 cột mobile, 3 cột desktop), bấm xem phóng to -->
            <div id="garageGalleryGrid" class="grid grid-cols-2 md:grid-cols-3 gap-3 sm:gap-4">
                <!-- Render 9 ảnh thực tế tại Gara từ JS -->
            </div>
        </div>
    </section>

    <!-- ===================================================================== -->
    <!-- SECTION 8: TIN TỨC & DANH MỤC CÁC BÀI VIẾT TRANG CHỦ (ĐỦ 3 ẢNH DRIVE) -->
    <!-- ===================================================================== -->
    <section id="tin-tuc" class="w-full py-10 sm:py-14 bg-brand-surface border-y border-slate-200/70">
        <div class="container-95">
            <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-8">
                <div>
                    <p class="text-xs font-bold uppercase tracking-wider text-brand-primary">Tin tức &amp; Cẩm nang xe</p>
                    <h2 class="text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand-navy mt-1">
                        Danh Mục Bài Viết &amp; Kinh Nghiệm Chăm Sóc Xe
                    </h2>
                    <div class="w-16 h-1 bg-brand-primary rounded-full mt-2.5"></div>
                </div>

                <!-- Danh mục bài viết trang chủ gọn gàng -->
                <div class="flex flex-wrap gap-1.5 sm:gap-2">
                    <button type="button" onclick="filterNews('all')" data-news-cat="all"
                        class="news-cat-btn px-3 py-1.5 text-xs font-semibold rounded-lg bg-brand-navy text-white transition">Tất cả bài viết</button>
                    <button type="button" onclick="filterNews('baoduong')" data-news-cat="baoduong"
                        class="news-cat-btn px-3 py-1.5 text-xs font-semibold rounded-lg bg-white border border-slate-200 text-slate-700 hover:bg-slate-100 transition">Bảo dưỡng định kỳ</button>
                    <button type="button" onclick="filterNews('kythuat')" data-news-cat="kythuat"
                        class="news-cat-btn px-3 py-1.5 text-xs font-semibold rounded-lg bg-white border border-slate-200 text-slate-700 hover:bg-slate-100 transition">Kỹ thuật sửa chữa</button>
                    <button type="button" onclick="filterNews('antoan')" data-news-cat="antoan"
                        class="news-cat-btn px-3 py-1.5 text-xs font-semibold rounded-lg bg-white border border-slate-200 text-slate-700 hover:bg-slate-100 transition">An toàn &amp; Lốp xe</button>
                </div>
            </div>

            <!-- Danh sách bài viết trang chủ -->
            <div id="newsGrid" class="grid grid-cols-1 md:grid-cols-3 gap-5 sm:gap-6">
                <!-- Render 3 bài viết chuẩn ảnh Drive từ JS -->
            </div>
        </div>
    </section>

    <!-- ===================================================================== -->
    <!-- SECTION 9: FORM YÊU CẦU BÁO GIÁ + GOOGLE MAP + FANPAGE TRANG CHỦ      -->
    <!-- ===================================================================== -->
    <section id="lien-he" class="w-full py-10 sm:py-14 bg-white">
        <div class="container-95 space-y-8 sm:space-y-10">

            <!-- Tiêu đề Liên hệ -->
            <div class="text-center max-w-2xl mx-auto">
                <p class="text-xs font-bold uppercase tracking-wider text-brand-primary">Kết nối với 3S Đà Nẵng</p>
                <h2 class="text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand-navy mt-1">
                    Yêu Cầu Báo Giá – Bản Đồ Gara – Fanpage Chính Thức
                </h2>
                <div class="w-16 h-1 bg-brand-primary rounded-full mx-auto mt-3"></div>
            </div>

            <!-- Hàng 1: Form Yêu Cầu & Báo Giá + Thông tin liên hệ trực tiếp -->
            <div id="bao-gia-form" class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">
                <!-- Cột Form Báo Giá -->
                <div class="lg:col-span-7 bg-brand-surface rounded-xl border border-slate-200 p-5 sm:p-7">
                    <h3 class="text-lg sm:text-xl font-bold text-brand-navy">Form Yêu Cầu Tư Vấn &amp; Báo Giá</h3>
                    <p class="text-xs sm:text-sm text-slate-600 mt-1 mb-5">
                        Để lại thông tin dòng xe và hạng mục cần kiểm tra, cố vấn kỹ thuật 3S Đà Nẵng sẽ gọi lại báo giá trong vòng 15 phút.
                    </p>

                    <form id="quoteForm" onsubmit="handleQuoteSubmit(event)" class="space-y-4">
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div>
                                <label for="qName" class="block text-xs font-semibold text-slate-700 mb-1.5">Họ và tên *</label>
                                <input id="qName" type="text" required placeholder="Nhập họ tên của bạn"
                                    class="w-full px-3.5 py-2.5 text-sm bg-white border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                            </div>
                            <div>
                                <label for="qPhone" class="block text-xs font-semibold text-slate-700 mb-1.5">Số điện thoại / Zalo *</label>
                                <input id="qPhone" type="tel" required placeholder="VD: 0983.44.99.79"
                                    class="w-full px-3.5 py-2.5 text-sm bg-white border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                            </div>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div>
                                <label for="qCar" class="block text-xs font-semibold text-slate-700 mb-1.5">Dòng xe / Đời xe</label>
                                <input id="qCar" type="text" placeholder="VD: Mazda CX-5 2022, Toyota Vios..."
                                    class="w-full px-3.5 py-2.5 text-sm bg-white border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                            </div>
                            <div>
                                <label for="qService" class="block text-xs font-semibold text-slate-700 mb-1.5">Hạng mục yêu cầu</label>
                                <select id="qService"
                                    class="w-full px-3.5 py-2.5 text-sm bg-white border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                                    <option value="Bảo dưỡng định kỳ">Bảo dưỡng định kỳ</option>
                                    <option value="Sửa chữa Động cơ – Hộp số">Sửa chữa Động cơ – Hộp số</option>
                                    <option value="Sửa chữa Hệ thống Gầm – Lái – Phanh">Sửa chữa Hệ thống Gầm – Lái – Phanh</option>
                                    <option value="Điện – Điện lạnh ô tô">Điện – Điện lạnh ô tô</option>
                                    <option value="Cứu hộ ô tô 24/7">Cứu hộ ô tô 24/7</option>
                                    <option value="Thay lốp / Ắc quy / Dầu nhớt">Thay lốp / Ắc quy / Dầu nhớt</option>
                                </select>
                            </div>
                        </div>

                        <div>
                            <label for="qNote" class="block text-xs font-semibold text-slate-700 mb-1.5">Mô tả tình trạng xe hoặc yêu cầu báo giá</label>
                            <textarea id="qNote" rows="3" placeholder="Ví dụ: Cần báo giá thay nhớt cấp 10.000km, kiểm tra điều hòa mát yếu..."
                                class="w-full px-3.5 py-2.5 text-sm bg-white border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary"></textarea>
                        </div>

                        <div id="quoteSuccessMsg" class="hidden p-3.5 rounded-lg bg-emerald-50 border border-emerald-200 text-emerald-800 text-xs sm:text-sm font-medium">
                            <i class="fa-solid fa-circle-check mr-1.5 text-emerald-600"></i>
                            Đã gửi yêu cầu thành công! Trung Tâm Chăm Sóc Xe 3S Đà Nẵng sẽ liên hệ lại với bạn sớm nhất.
                        </div>

                        <button type="submit"
                            class="w-full sm:w-auto px-6 py-3 text-sm font-bold bg-brand-primary hover:bg-brand-dark text-white rounded-lg transition inline-flex items-center justify-center gap-2">
                            <i class="fa-solid fa-paper-plane"></i>
                            <span>Gửi yêu cầu báo giá ngay</span>
                        </button>
                    </form>
                </div>

                <!-- Cột Thông tin Gara -->
                <div class="lg:col-span-5 bg-brand-navy text-white rounded-xl p-5 sm:p-7 flex flex-col justify-between">
                    <div class="space-y-4">
                        <h3 class="text-lg sm:text-xl font-bold">Thông Tin Liên Hệ Trực Tiếp</h3>
                        <p class="text-xs sm:text-sm text-slate-300 leading-relaxed">
                            Quý khách có thể đưa xe trực tiếp đến xưởng hoặc liên hệ trước qua Hotline / Zalo để được ưu tiên cầu nâng và tiết kiệm thời gian chờ.
                        </p>

                        <div class="space-y-3.5 pt-2 text-xs sm:text-sm">
                            <div class="flex items-start gap-3">
                                <div class="w-9 h-9 rounded-lg bg-white/10 flex items-center justify-center shrink-0 text-amber-300">
                                    <i class="fa-solid fa-building"></i>
                                </div>
                                <div>
                                    <div class="font-bold text-white">Công Ty TNHH MTV Thái Thịnh Nam</div>
                                    <div class="text-slate-300">Trung Tâm Chăm Sóc Xe 3S Đà Nẵng</div>
                                </div>
                            </div>

                            <div class="flex items-start gap-3">
                                <div class="w-9 h-9 rounded-lg bg-white/10 flex items-center justify-center shrink-0 text-amber-300">
                                    <i class="fa-solid fa-location-dot"></i>
                                </div>
                                <div>
                                    <div class="font-bold text-white">Địa chỉ xưởng</div>
                                    <div class="text-slate-300">477 Nguyễn Hữu Thọ, Cẩm Lệ, Đà Nẵng</div>
                                </div>
                            </div>

                            <div class="flex items-start gap-3">
                                <div class="w-9 h-9 rounded-lg bg-white/10 flex items-center justify-center shrink-0 text-amber-300">
                                    <i class="fa-solid fa-phone"></i>
                                </div>
                                <div>
                                    <div class="font-bold text-white">Hotline &amp; Cứu hộ 24/7</div>
                                    <a href="tel:0983449979" class="text-amber-300 font-extrabold text-base hover:underline">0983.44.99.79</a>
                                </div>
                            </div>

                            <div class="flex items-start gap-3">
                                <div class="w-9 h-9 rounded-lg bg-white/10 flex items-center justify-center shrink-0 text-amber-300">
                                    <i class="fa-solid fa-clock"></i>
                                </div>
                                <div>
                                    <div class="font-bold text-white">Giờ làm việc</div>
                                    <div class="text-slate-300">Thứ 2 – Thứ 7: 07:00 – 18:00 | Chủ Nhật: 07:00 – 12:00</div>
                                </div>
                            </div>

                            <div class="flex items-start gap-3">
                                <div class="w-9 h-9 rounded-lg bg-white/10 flex items-center justify-center shrink-0 text-amber-300">
                                    <i class="fa-solid fa-globe"></i>
                                </div>
                                <div>
                                    <div class="font-bold text-white">Website</div>
                                    <div class="text-slate-300">chamsocxe3s.com</div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <div class="pt-5 mt-5 border-t border-white/15 flex flex-wrap gap-2.5">
                        <a href="https://share.google/10U2fJRjyUI0Ze4Iu" target="_blank" rel="noopener"
                            class="flex-1 py-2.5 px-3 rounded-lg bg-white text-brand-navy text-xs font-bold text-center hover:bg-slate-100 transition">
                            <i class="fa-solid fa-map-location-dot mr-1"></i> Chỉ đường Google Map
                        </a>
                        <a href="https://www.facebook.com/CongTyTnhhmtvthaiThinhNam" target="_blank" rel="noopener"
                            class="flex-1 py-2.5 px-3 rounded-lg bg-[#1877F2] text-white text-xs font-bold text-center hover:opacity-90 transition">
                            <i class="fa-brands fa-facebook-f mr-1"></i> Mở Fanpage
                        </a>
                    </div>
                </div>
            </div>

            <!-- Hàng 2: Bản đồ Google Map & Fanpage Facebook hiển thị ngay ngoài trang chủ -->
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">
                <!-- Google Map nhúng trực tiếp trang chủ -->
                <div class="lg:col-span-7 bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm flex flex-col">
                    <div class="px-4 py-3 bg-slate-50 border-b border-slate-200 flex items-center justify-between gap-2">
                        <div class="flex items-center gap-2 min-w-0">
                            <i class="fa-solid fa-map-pin text-brand-primary"></i>
                            <h3 class="text-xs sm:text-sm font-bold text-brand-navy truncate">Bản đồ Google Map – 477 Nguyễn Hữu Thọ, Cẩm Lệ, Đà Nẵng</h3>
                        </div>
                        <a href="https://share.google/10U2fJRjyUI0Ze4Iu" target="_blank" rel="noopener"
                            class="text-xs font-bold text-brand-primary hover:underline whitespace-nowrap shrink-0">
                            Mở bản đồ lớn <i class="fa-solid fa-arrow-up-right-from-square text-[10px] ml-0.5"></i>
                        </a>
                    </div>
                    <div class="w-full flex-1 min-h-[320px] sm:min-h-[380px] bg-slate-100">
                        <iframe
                            title="Bản đồ Trung Tâm Chăm Sóc Xe 3S Đà Nẵng - 477 Nguyễn Hữu Thọ, Cẩm Lệ, Đà Nẵng"
                            src="https://maps.google.com/maps?q=477%20Nguy%E1%BB%85n%20H%E1%BB%AFu%20Th%E1%BB%8D,%20C%E1%BA%A9m%20L%E1%BB%87,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                            class="w-full h-full min-h-[320px] sm:min-h-[380px] border-0"
                            loading="lazy"
                            referrerpolicy="no-referrer-when-downgrade"
                            allowfullscreen>
                        </iframe>
                    </div>
                </div>

                <!-- Fanpage Facebook đưa ra ngoài trang chủ -->
                <div class="lg:col-span-5 bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm flex flex-col">
                    <div class="px-4 py-3 bg-slate-50 border-b border-slate-200 flex items-center justify-between gap-2">
                        <div class="flex items-center gap-2 min-w-0">
                            <i class="fa-brands fa-facebook text-[#1877F2]"></i>
                            <h3 class="text-xs sm:text-sm font-bold text-brand-navy truncate">Fanpage Trung Tâm Chăm Sóc Xe 3S</h3>
                        </div>
                        <a href="https://www.facebook.com/CongTyTnhhmtvthaiThinhNam" target="_blank" rel="noopener"
                            class="text-xs font-bold text-[#1877F2] hover:underline whitespace-nowrap shrink-0">
                            Theo dõi <i class="fa-solid fa-arrow-up-right-from-square text-[10px] ml-0.5"></i>
                        </a>
                    </div>

                    <div class="p-3 sm:p-4 flex-1 flex flex-col justify-between bg-slate-50/50">
                        <!-- Khung nhúng Fanpage chính thức -->
                        <div class="w-full overflow-hidden rounded-lg border border-slate-200 bg-white">
                            <iframe
                                title="Fanpage Trung Tâm Chăm Sóc Xe 3S Đà Nẵng"
                                src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2FCongTyTnhhmtvthaiThinhNam&tabs=timeline&width=480&height=320&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                                class="w-full h-[320px] border-0 overflow-hidden"
                                scrolling="no"
                                frameborder="0"
                                allowfullscreen="true"
                                allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share">
                            </iframe>
                        </div>

                        <!-- Thẻ liên kết dự phòng thân thiện nếu trình duyệt chặn plugin Facebook -->
                        <div class="mt-3 p-3 rounded-lg bg-white border border-slate-200 flex items-center justify-between gap-3">
                            <div class="flex items-center gap-2.5 min-w-0">
                                <img
                                    src="https://drive.google.com/thumbnail?id=1bUV25lH-KBjg4WMzI1SGG8925a2nLlzr&sz=w200"
                                    alt="Logo 3S"
                                    onerror="handleImgError(this, '1bUV25lH-KBjg4WMzI1SGG8925a2nLlzr', '3S')"
                                    class="w-10 h-10 object-contain rounded-md border border-slate-200 shrink-0 bg-white p-0.5"
                                >
                                <div class="min-w-0">
                                    <div class="text-xs font-bold text-brand-navy truncate">Công Ty TNHH MTV Thái Thịnh Nam</div>
                                    <div class="text-[11px] text-slate-500 truncate">Cập nhật hình ảnh sửa chữa thực tế hằng ngày</div>
                                </div>
                            </div>
                            <a href="https://www.facebook.com/CongTyTnhhmtvthaiThinhNam" target="_blank" rel="noopener"
                                class="px-3 py-1.5 text-xs font-bold bg-[#1877F2] hover:bg-blue-700 text-white rounded-md shrink-0 transition">
                                Xem ngay
                            </a>
                        </div>
                    </div>
                </div>
            </div>

        </div>
    </section>

    <!-- ===================================================================== -->
    <!-- FOOTER CHUẨN FLATSOME                                                 -->
    <!-- ===================================================================== -->
    <footer class="w-full bg-[#0B1B33] text-slate-300 pt-10 pb-20 lg:pb-8 border-t-4 border-brand-primary">
        <div class="container-95">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-7 pb-8 border-b border-white/10">
                <!-- Cột 1: Thương hiệu -->
                <div class="space-y-3">
                    <div class="inline-flex items-center gap-2 bg-white px-2.5 py-1.5 rounded-lg">
                        <img
                            src="https://drive.google.com/thumbnail?id=1bUV25lH-KBjg4WMzI1SGG8925a2nLlzr&sz=w400"
                            alt="Logo Trung Tâm Chăm Sóc Xe 3S Đà Nẵng"
                            onerror="handleImgError(this, '1bUV25lH-KBjg4WMzI1SGG8925a2nLlzr', '3S DA NANG')"
                            class="h-8 w-auto object-contain"
                        >
                    </div>
                    <h4 class="text-sm font-bold text-white uppercase">Trung Tâm Chăm Sóc Xe 3S Đà Nẵng</h4>
                    <p class="text-xs text-slate-400 leading-relaxed">
                        Công ty TNHH MTV Thái Thịnh Nam – Chuyên bảo dưỡng định kỳ, sửa chữa máy – gầm – điện lạnh, phân phối lốp, dầu nhớt, ắc quy chính hãng và cứu hộ 24/7 tại Đà Nẵng.
                    </p>
                </div>

                <!-- Cột 2: Dịch vụ chính -->
                <div>
                    <h4 class="text-sm font-bold text-white uppercase mb-3">Dịch vụ sửa chữa</h4>
                    <ul class="space-y-2 text-xs">
                        <li><a href="#dv-bao-duong" class="hover:text-white transition">• Bảo dưỡng định kỳ theo cấp</a></li>
                        <li><a href="#dv-dong-co" class="hover:text-white transition">• Sửa chữa Động cơ – Hộp số</a></li>
                        <li><a href="#dv-gam-lai" class="hover:text-white transition">• Sửa chữa Hệ thống Gầm – Lái – Phanh</a></li>
                        <li><a href="#dv-dien-lanh" class="hover:text-white transition">• Điện – Điện lạnh ô tô</a></li>
                        <li><a href="#dv-cuu-ho" class="hover:text-white transition">• Cứu hộ ô tô 24/7 Đà Nẵng</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Danh mục nhanh -->
                <div>
                    <h4 class="text-sm font-bold text-white uppercase mb-3">Danh mục website</h4>
                    <ul class="space-y-2 text-xs">
                        <li><a href="#trang-chu" class="hover:text-white transition">• Trang chủ</a></li>
                        <li><a href="#gioi-thieu" class="hover:text-white transition">• Giới thiệu</a></li>
                        <li><a href="#san-pham" class="hover:text-white transition">• Sản phẩm &amp; Phụ tùng</a></li>
                        <li><a href="#bang-gia" class="hover:text-white transition">• Bảng giá dịch vụ</a></li>
                        <li><a href="#tin-tuc" class="hover:text-white transition">• Tin tức &amp; Cẩm nang</a></li>
                        <li><a href="#lien-he" class="hover:text-white transition">• Liên hệ &amp; Đặt lịch</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Thông tin liên hệ -->
                <div>
                    <h4 class="text-sm font-bold text-white uppercase mb-3">Thông tin liên hệ</h4>
                    <ul class="space-y-2.5 text-xs">
                        <li class="flex items-start gap-2">
                            <i class="fa-solid fa-location-dot text-brand-primary mt-0.5"></i>
                            <span>477 Nguyễn Hữu Thọ, Cẩm Lệ, Đà Nẵng</span>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fa-solid fa-phone text-brand-primary"></i>
                            <a href="tel:0983449979" class="font-bold text-white hover:text-amber-300">0983.44.99.79</a>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fa-solid fa-globe text-brand-primary"></i>
                            <span>chamsocxe3s.com</span>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fa-brands fa-facebook text-brand-primary"></i>
                            <a href="https://www.facebook.com/CongTyTnhhmtvthaiThinhNam" target="_blank" rel="noopener" class="hover:text-white">Fanpage Thái Thịnh Nam 3S</a>
                        </li>
                    </ul>
                </div>
            </div>

            <div class="pt-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-400">
                <p>© 2026 Trung Tâm Chăm Sóc Xe 3S Đà Nẵng (chamsocxe3s.com). Bảo lưu mọi quyền.</p>
                <p>477 Nguyễn Hữu Thọ, Cẩm Lệ, Đà Nẵng • Hotline: 0983.44.99.79</p>
            </div>
        </div>
    </footer>

    <!-- ===================================================================== -->
    <!-- CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE                      -->
    <!-- TƯƠNG THÍCH TRÊN CẢ MÁY TÍNH (GÓC PHẢI) VÀ ĐIỆN THOẠI (THANH DƯỚI)    -->
    <!-- ===================================================================== -->
    <!-- Giao diện Máy tính: Cụm nút tròn/viên thuốc nổi góc dưới phải -->
    <div class="hidden lg:flex fixed right-5 bottom-6 z-40 flex-col gap-3">
        <a href="https://zalo.me/0983449979" target="_blank" rel="noopener" title="Chat Zalo 0983.44.99.79"
            class="flex items-center gap-2.5 pl-3 pr-4 py-2.5 rounded-full bg-[#0068FF] hover:bg-blue-700 text-white shadow-lg transition hover:-translate-y-0.5">
            <span class="w-8 h-8 rounded-full bg-white text-[#0068FF] font-extrabold text-xs flex items-center justify-center shrink-0">Zalo</span>
            <span class="text-xs font-bold whitespace-nowrap">Chat Zalo</span>
        </a>

        <a href="https://www.facebook.com/CongTyTnhhmtvthaiThinhNam" target="_blank" rel="noopener" title="Fanpage Facebook"
            class="flex items-center gap-2.5 pl-3 pr-4 py-2.5 rounded-full bg-[#1877F2] hover:bg-blue-800 text-white shadow-lg transition hover:-translate-y-0.5">
            <span class="w-8 h-8 rounded-full bg-white text-[#1877F2] flex items-center justify-center shrink-0">
                <i class="fa-brands fa-facebook-f text-sm"></i>
            </span>
            <span class="text-xs font-bold whitespace-nowrap">Facebook</span>
        </a>

        <a href="tel:0983449979" title="Gọi Hotline 0983.44.99.79"
            class="pulse-hotline flex items-center gap-2.5 pl-3 pr-4 py-2.5 rounded-full bg-brand-primary hover:bg-brand-dark text-white shadow-lg transition hover:-translate-y-0.5">
            <span class="w-8 h-8 rounded-full bg-white text-brand-primary flex items-center justify-center shrink-0">
                <i class="fa-solid fa-phone-volume text-sm"></i>
            </span>
            <span class="text-xs font-extrabold whitespace-nowrap">0983.44.99.79</span>
        </a>
    </div>

    <!-- Giao diện Điện thoại: Thanh liên hệ nổi cố định dưới cùng (không che nội dung, không tràn viền) -->
    <div class="lg:hidden fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-slate-200 shadow-[0_-4px_15px_rgba(0,0,0,0.08)] px-2 py-2">
        <div class="grid grid-cols-3 gap-2">
            <a href="https://zalo.me/0983449979" target="_blank" rel="noopener"
                class="flex items-center justify-center gap-1.5 py-2.5 rounded-lg bg-[#0068FF] text-white text-xs font-bold">
                <span class="font-extrabold">Zalo</span>
            </a>
            <a href="https://www.facebook.com/CongTyTnhhmtvthaiThinhNam" target="_blank" rel="noopener"
                class="flex items-center justify-center gap-1.5 py-2.5 rounded-lg bg-[#1877F2] text-white text-xs font-bold">
                <i class="fa-brands fa-facebook-f"></i>
                <span>Facebook</span>
            </a>
            <a href="tel:0983449979"
                class="flex items-center justify-center gap-1.5 py-2.5 rounded-lg bg-brand-primary text-white text-xs font-bold">
                <i class="fa-solid fa-phone-volume"></i>
                <span>Hotline</span>
            </a>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- NGĂN KÉO GIỎ HÀNG (CART DRAWER)                                       -->
    <!-- ===================================================================== -->
    <div id="cartOverlay" class="fixed inset-0 bg-slate-900/60 z-50 hidden" onclick="toggleCartDrawer(false)"></div>
    <aside id="cartDrawer" class="fixed top-0 right-0 bottom-0 w-80 sm:w-96 max-w-[92vw] bg-white z-50 shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col">
        <div class="flex items-center justify-between p-4 border-b border-slate-200 bg-brand-navy text-white">
            <div class="flex items-center gap-2">
                <i class="fa-solid fa-cart-shopping"></i>
                <h3 class="font-bold text-sm uppercase">Giỏ hàng của bạn</h3>
            </div>
            <button type="button" onclick="toggleCartDrawer(false)" aria-label="Đóng giỏ hàng" class="w-8 h-8 rounded-lg bg-white/10 hover:bg-white/20 flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>

        <div id="cartItemsList" class="flex-1 overflow-y-auto p-4 space-y-3">
            <!-- Sản phẩm trong giỏ -->
        </div>

        <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
            <div class="flex items-center justify-between text-sm">
                <span class="font-semibold text-slate-600">Tạm tính:</span>
                <span id="cartTotalPrice" class="text-base font-extrabold text-brand-primary">0đ</span>
            </div>
            <button type="button" onclick="checkoutToQuoteForm()"
                class="w-full py-2.5 px-4 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-sm font-bold transition">
                Gửi đơn đặt lịch &amp; báo giá
            </button>
        </div>
    </aside>

    <!-- ===================================================================== -->
    <!-- MODAL XEM ẢNH PHÓNG TO (LIGHTBOX) & ĐỌC BÀI VIẾT                      -->
    <!-- ===================================================================== -->
    <div id="contentModal" class="fixed inset-0 bg-slate-900/75 z-50 hidden items-center justify-center p-3 sm:p-6" onclick="closeContentModal()">
        <div class="bg-white rounded-xl max-w-2xl w-full max-h-[88vh] overflow-y-auto shadow-2xl" onclick="event.stopPropagation()">
            <div class="flex items-center justify-between p-4 border-b border-slate-200 sticky top-0 bg-white z-10">
                <h3 id="modalTitle" class="text-sm sm:text-base font-bold text-brand-navy pr-4">Chi tiết</h3>
                <button type="button" onclick="closeContentModal()" aria-label="Đóng hộp thoại"
                    class="w-8 h-8 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-700 flex items-center justify-center shrink-0">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>
            <div id="modalBody" class="p-4 sm:p-6"></div>
        </div>
    </div>

    <!-- Thông báo Toast nhẹ khi thêm vào giỏ hàng (thay thế hoàn toàn alert) -->
    <div id="toastNotice" class="fixed top-20 right-4 z-50 hidden bg-brand-navy text-white text-xs sm:text-sm font-medium px-4 py-3 rounded-lg shadow-xl border-l-4 border-brand-primary max-w-[90vw]">
        <span id="toastText"></span>
    </div>

    <!-- ===================================================================== -->
    <!-- JAVASCRIPT: SLIDER TỰ TRƯỢT, GIỎ HÀNG, TÌM KIẾM, GALLERY, TIN TỨC    -->
    <!-- ===================================================================== -->
    <script>
        /* -------------------------------------------------------------------
         * 1. HÀM XỬ LÝ DỰ PHÒNG ẢNH GOOGLE DRIVE (CHỐNG LỖI HIỂN THỊ)
         * ------------------------------------------------------------------- */
        function handleImgError(imgEl, driveId, fallbackLabel) {
            const step = Number(imgEl.dataset.fallbackStep || 0);
            if (step === 0 && driveId) {
                imgEl.dataset.fallbackStep = '1';
                imgEl.src = `https://lh3.googleusercontent.com/d/${driveId}=w1000`;
            } else {
                imgEl.onerror = null;
                const safeText = encodeURIComponent(fallbackLabel || '3S DA NANG');
                imgEl.src = `https://placehold.co/800x550/0F2544/FFFFFF?text=${safeText}`;
            }
        }

        function getDriveImg(id, size = 'w1000') {
            return `https://drive.google.com/thumbnail?id=${id}&sz=${size}`;
        }

        /* -------------------------------------------------------------------
         * 2. DỮ LIỆU SẢN PHẨM & GÓI DỊCH VỤ CHÍNH HÃNG TẠI 3S ĐÀ NẴNG
         * ------------------------------------------------------------------- */
        const productsData = [
            {
                id: 'sp-1',
                name: 'Gói Bảo Dưỡng Định Kỳ Cấp 5.000km – Thay Nhớt & Kiểm Tra Tổng Thể',
                category: 'baoduong',
                price: 650000,
                priceLabel: '650.000đ',
                driveId: '1a3CRD0OD18IqYnifu1aszKoBytwDypd0'
            },
            {
                id: 'sp-2',
                name: 'Gói Bảo Dưỡng Định Kỳ Cấp 10.000km – Nhớt, Lọc Nhớt & Đảo Lốp',
                category: 'baoduong',
                price: 1150000,
                priceLabel: '1.150.000đ',
                driveId: '1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r'
            },
            {
                id: 'sp-3',
                name: 'Dầu Nhớt Ô Tô Castrol EDGE / Mobil 1 Tổng Hợp Toàn Phần (Can 4L)',
                category: 'daunhot',
                price: 1250000,
                priceLabel: '1.250.000đ',
                driveId: '1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX'
            },
            {
                id: 'sp-4',
                name: 'Dầu Nhớt Ô Tô Motul / Shell Helix Chính Hãng Cho Xe Du Lịch',
                category: 'daunhot',
                price: 890000,
                priceLabel: '890.000đ',
                driveId: '1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB'
            },
            {
                id: 'sp-5',
                name: 'Lốp Xe Ô Tô Michelin / Bridgestone Chính Hãng & Miễn Phí Cân Bằng Động',
                category: 'lopxe',
                price: 1950000,
                priceLabel: 'Từ 1.950.000đ',
                driveId: '1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0'
            },
            {
                id: 'sp-6',
                name: 'Dịch Vụ Cân Chỉnh Thước Lái 3D & Bảo Dưỡng Hệ Thống Phanh 4 Bánh',
                category: 'lopxe',
                price: 450000,
                priceLabel: '450.000đ',
                driveId: '1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY'
            },
            {
                id: 'sp-7',
                name: 'Bình Ắc Quy Ô Tô GS / Varta / Delkor Chính Hãng – Lắp Đặt Tận Nơi',
                category: 'acquy',
                price: 1450000,
                priceLabel: 'Từ 1.450.000đ',
                driveId: '1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ'
            },
            {
                id: 'sp-8',
                name: 'Gói Vệ Sinh Dàn Lạnh Nội Soi & Bơm Gas Điều Hòa Ô Tô R134a',
                category: 'acquy',
                price: 550000,
                priceLabel: '550.000đ',
                driveId: '1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr'
            }
        ];

        /* -------------------------------------------------------------------
         * 3. DỮ LIỆU 9 ẢNH THỰC TẾ TẠI GARA 3S ĐÀ NẴNG
         * ------------------------------------------------------------------- */
        const garageImages = [
            { id: '1jExzF72wBtUtRnMLuPbChR_xIO2amiqy', caption: 'Khu vực tiếp nhận và xưởng dịch vụ 3S Đà Nẵng' },
            { id: '1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu', caption: 'Không gian cầu nâng sửa chữa bảo dưỡng hiện đại' },
            { id: '19FKSSFk_7mhto7FhTzZSajWCLP2X7oby', caption: 'Đội ngũ kỹ thuật viên kiểm tra xe chuyên nghiệp' },
            { id: '1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB', caption: 'Quy trình bảo dưỡng thay dầu nhớt chuẩn kỹ thuật' },
            { id: '1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r', caption: 'Kiểm tra hệ thống máy và khoang động cơ' },
            { id: '1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY', caption: 'Khu vực cân chỉnh gầm, lái và lốp ô tô' },
            { id: '1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr', caption: 'Thiết bị chẩn đoán và sửa chữa điện – điện lạnh' },
            { id: '1ao5xVECmAkAeT1EviHnuARrHJY5Kq3AN', caption: 'Kiểm tra chất lượng xe trước khi bàn giao khách hàng' },
            { id: '1ExYuc2uQhI-YWtkyaXWa3-fpebEUr42Z', caption: 'Trung Tâm Chăm Sóc Xe 3S – 477 Nguyễn Hữu Thọ, Đà Nẵng' }
        ];

        /* -------------------------------------------------------------------
         * 4. DỮ LIỆU TIN TỨC & CẨM NANG (ĐỦ 3 ẢNH GOOGLE DRIVE NGƯỜI DÙNG GỬI)
         * ------------------------------------------------------------------- */
        const newsData = [
            {
                id: 'tin-1',
                category: 'baoduong',
                categoryName: 'Bảo dưỡng định kỳ',
                date: '25/11/2026',
                driveId: '1Q-SrJKiINXm4dsXyn8XqGn3lCTm2h7O1',
                title: 'Các mốc bảo dưỡng định kỳ ô tô 5.000km – 10.000km – 40.000km chủ xe cần nhớ',
                excerpt: 'Bảo dưỡng đúng mốc giúp phát hiện sớm các hao mòn ở động cơ, hệ thống phanh và gầm lái, kéo dài tuổi thọ xe và tiết kiệm chi phí sửa chữa lớn.',
                content: 'Để chiếc xe luôn vận hành êm ái và bền bỉ trong điều kiện giao thông tại Việt Nam, chủ xe nên tuân thủ lịch bảo dưỡng định kỳ tại Trung Tâm Chăm Sóc Xe 3S Đà Nẵng:<br><br><strong>• Mốc 5.000km (Cấp nhỏ):</strong> Thay nhớt động cơ, vệ sinh lọc gió động cơ và lọc gió điều hòa, kiểm tra áp suất lốp, nước làm mát và hệ thống đèn.<br><br><strong>• Mốc 10.000km (Cấp trung bình):</strong> Thay nhớt, lọc nhớt, đảo lốp cân bằng động, kiểm tra độ mòn má phanh và tình trạng bình ắc quy.<br><br><strong>• Mốc 40.000km (Cấp lớn):</strong> Kiểm tra toàn diện gầm – lái – phanh, thay bugi, dầu phanh, dầu hộp số, lọc nhiên liệu và vệ sinh kim phun buồng đốt.'
            },
            {
                id: 'tin-2',
                category: 'kythuat',
                categoryName: 'Kỹ thuật sửa chữa',
                date: '18/11/2026',
                driveId: '1tGP-z_UF1Of5n-yrcZ8xQcMy8I0Dcii1',
                title: 'Dấu hiệu hệ thống phanh, thước lái và điều hòa ô tô cần kiểm tra ngay',
                excerpt: 'Vô lăng lệch, phanh kêu rít hoặc điều hòa mát yếu là những cảnh báo sớm cần đưa xe đến gara 3S kiểm tra để đảm bảo an toàn khi lưu thông.',
                content: 'Trong quá trình sử dụng hằng ngày, nếu xe xuất hiện một trong các dấu hiệu sau, quý khách nên mang xe tới 477 Nguyễn Hữu Thọ để được kỹ thuật viên kiểm tra bằng máy chuyên dụng:<br><br><strong>1. Hệ thống phanh &amp; gầm lái:</strong> Phanh phát ra tiếng kêu kin kít, đạp phanh bị hụt hoặc vô lăng bị lệch khi đi thẳng, có tiếng lục cục khi qua gờ giảm tốc.<br><br><strong>2. Động cơ – Hộp số:</strong> Xe đề khó nổ, hao nhiên liệu bất thường, nổi đèn cá vàng (Check Engine) hoặc có vết rò rỉ nhớt dưới gầm.<br><br><strong>3. Điện lạnh:</strong> Điều hòa lâu mát, có mùi hôi khó chịu cần vệ sinh dàn lạnh nội soi và kiểm tra lượng gas.'
            },
            {
                id: 'tin-3',
                category: 'antoan',
                categoryName: 'An toàn & Lốp xe',
                date: '10/11/2026',
                driveId: '1xGMnyh1VJU2aUqWkzhdEE8DQ5VtI4weI',
                title: 'Kinh nghiệm kiểm tra lốp xe, bình ắc quy và xử lý sự cố dọc đường tại Đà Nẵng',
                excerpt: 'Hướng dẫn kiểm tra gai lốp, điện áp bình ắc quy trước mỗi chuyến đi xa và cách gọi dịch vụ cứu hộ ô tô 24/7 nhanh chóng khi gặp sự cố.',
                content: 'Lốp xe và bình ắc quy là hai bộ phận dễ phát sinh sự cố bất ngờ nhất khi di chuyển đường dài hoặc trong mùa mưa bão tại Đà Nẵng:<br><br><strong>• Kiểm tra lốp xe:</strong> Nên kiểm tra áp suất lốp 2 tuần/lần, cân bằng động định kỳ mỗi 10.000km và thay lốp mới khi gai mòn tới vạch chỉ thị hoặc lốp quá 5 năm sử dụng.<br><br><strong>• Kiểm tra bình ắc quy:</strong> Tuổi thọ trung bình từ 2 đến 3 năm. Nếu thấy đèn yếu hoặc khởi động chậm vào buổi sáng, hãy ghé 3S Đà Nẵng đo kiểm dòng điện miễn phí.<br><br><strong>• Cứu hộ 24/7:</strong> Khi gặp sự cố hết bình, xịt lốp hoặc chết máy dọc đường, hãy bật đèn cảnh báo nguy hiểm và gọi ngay <strong>0983.44.99.79</strong> để đội cứu hộ 3S hỗ trợ nhanh nhất.'
            }
        ];

        /* -------------------------------------------------------------------
         * 5. QUẢN LÝ SLIDER 2 BANNER TỰ TRƯỢT + VUỐT CẢM ỨNG TRÊN ĐIỆN THOẠI
         * ------------------------------------------------------------------- */
        let currentSlide = 0;
        const totalSlides = 2;
        let sliderTimer = null;

        function updateSliderUI() {
            const track = document.getElementById('heroTrack');
            if (!track) return;
            track.style.transform = `translateX(-${currentSlide * 100}%)`;

            for (let i = 0; i < totalSlides; i++) {
                const dot = document.getElementById(`dot-${i}`);
                if (!dot) continue;
                if (i === currentSlide) {
                    dot.className = 'w-6 h-2 rounded-full bg-brand-primary transition-all';
                } else {
                    dot.className = 'w-2.5 h-2 rounded-full bg-white/60 hover:bg-white transition-all';
                }
            }
        }

        function nextSlide() {
            currentSlide = (currentSlide + 1) % totalSlides;
            updateSliderUI();
            resetSliderAutoPlay();
        }

        function prevSlide() {
            currentSlide = (currentSlide - 1 + totalSlides) % totalSlides;
            updateSliderUI();
            resetSliderAutoPlay();
        }

        function goToSlide(index) {
            currentSlide = index;
            updateSliderUI();
            resetSliderAutoPlay();
        }

        function startSliderAutoPlay() {
            sliderTimer = setInterval(() => {
                currentSlide = (currentSlide + 1) % totalSlides;
                updateSliderUI();
            }, 5000);
        }

        function resetSliderAutoPlay() {
            if (sliderTimer) clearInterval(sliderTimer);
            startSliderAutoPlay();
        }

        /* -------------------------------------------------------------------
         * 6. RENDER SẢN PHẨM (2 CỘT TRÊN MOBILE, KHÔNG CẮT CHỮ TÊN SẢN PHẨM)
         * ------------------------------------------------------------------- */
        let activeProductCategory = 'all';
        let activeSearchQuery = '';

        function renderProducts() {
            const grid = document.getElementById('productGrid');
            const statusBar = document.getElementById('searchStatusBar');
            const statusText = document.getElementById('searchStatusText');
            if (!grid) return;

            const keyword = activeSearchQuery.trim().toLowerCase();
            const filtered = productsData.filter(item => {
                const matchCat = activeProductCategory === 'all' || item.category === activeProductCategory;
                const matchSearch = !keyword || item.name.toLowerCase().includes(keyword);
                return matchCat && matchSearch;
            });

            if (keyword) {
                statusBar.classList.remove('hidden');
                statusText.textContent = `Tìm thấy ${filtered.length} kết quả cho từ khóa "${activeSearchQuery}"`;
            } else {
                statusBar.classList.add('hidden');
            }

            if (filtered.length === 0) {
                grid.innerHTML = `
                    <div class="col-span-2 md:col-span-3 lg:col-span-4 text-center py-10 bg-slate-50 rounded-xl border border-slate-200">
                        <p class="text-sm text-slate-600 mb-3">Không tìm thấy sản phẩm hoặc dịch vụ phù hợp.</p>
                        <button type="button" onclick="resetSearch()" class="px-4 py-2 text-xs font-bold bg-brand-primary text-white rounded-lg">Xem tất cả sản phẩm</button>
                    </div>
                `;
                return;
            }

            grid.innerHTML = filtered.map(item => `
                <div class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
                    <div class="w-full aspect-[4/3] bg-slate-100 overflow-hidden">
                        <img
                            src="${getDriveImg(item.driveId, 'w800')}"
                            alt="${item.name}"
                            onerror="handleImgError(this, '${item.driveId}', 'SAN PHAM 3S')"
                            class="w-full h-full object-cover hover:scale-105 transition duration-500"
                        >
                    </div>
                    <div class="p-2.5 sm:p-4 flex-1 flex flex-col justify-between">
                        <div>
                            <h3 class="text-[12.5px] sm:text-sm font-bold text-brand-navy leading-snug break-words">
                                ${item.name}
                            </h3>
                        </div>
                        <div class="mt-3 pt-2.5 border-t border-slate-100 space-y-2">
                            <div class="text-xs sm:text-sm font-extrabold text-brand-primary">
                                ${item.priceLabel}
                            </div>
                            <button type="button" onclick="addToCart('${item.id}')"
                                class="w-full py-2 px-2 text-[11px] sm:text-xs font-bold bg-brand-navy hover:bg-brand-primary text-white rounded-lg transition flex items-center justify-center gap-1.5">
                                <i class="fa-solid fa-cart-plus"></i>
                                <span>Thêm vào giỏ</span>
                            </button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function filterProducts(cat) {
            activeProductCategory = cat;
            document.querySelectorAll('.prod-filter-btn').forEach(btn => {
                if (btn.dataset.cat === cat) {
                    btn.className = 'prod-filter-btn px-3 py-1.5 text-xs font-semibold rounded-lg bg-brand-navy text-white transition';
                } else {
                    btn.className = 'prod-filter-btn px-3 py-1.5 text-xs font-semibold rounded-lg bg-slate-100 text-slate-700 hover:bg-slate-200 transition';
                }
            });
            renderProducts();
        }

        function handleSearchSubmit(e) {
            e.preventDefault();
            const input = document.getElementById('headerSearchInput');
            activeSearchQuery = input ? input.value : '';
            activeProductCategory = 'all';
            filterProducts('all');
            const target = document.getElementById('san-pham');
            if (target) target.scrollIntoView({ behavior: 'smooth' });
        }

        function resetSearch() {
            const input = document.getElementById('headerSearchInput');
            if (input) input.value = '';
            activeSearchQuery = '';
            filterProducts('all');
        }

        /* -------------------------------------------------------------------
         * 7. RENDER 9 ẢNH THỰC TẾ TẠI GARA & XEM PHÓNG TO
         * ------------------------------------------------------------------- */
        function renderGarageGallery() {
            const grid = document.getElementById('garageGalleryGrid');
            if (!grid) return;
            grid.innerHTML = garageImages.map((img, idx) => `
                <button type="button" onclick="openImageModal(${idx})"
                    class="group relative rounded-xl overflow-hidden border border-slate-200 bg-slate-100 text-left focus:outline-none">
                    <div class="w-full aspect-[4/3] overflow-hidden">
                        <img
                            src="${getDriveImg(img.id, 'w900')}"
                            alt="${img.caption}"
                            onerror="handleImgError(this, '${img.id}', 'GARA 3S DA NANG')"
                            class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
                        >
                    </div>
                    <div class="p-2 sm:p-2.5 bg-white border-t border-slate-100">
                        <p class="text-[11px] sm:text-xs font-medium text-slate-700 leading-snug">${img.caption}</p>
                    </div>
                </button>
            `).join('');
        }

        function openImageModal(idx) {
            const item = garageImages[idx];
            if (!item) return;
            document.getElementById('modalTitle').textContent = item.caption;
            document.getElementById('modalBody').innerHTML = `
                <img src="${getDriveImg(item.id, 'w1400')}" alt="${item.caption}"
                    onerror="handleImgError(this, '${item.id}', 'GARA 3S DA NANG')"
                    class="w-full h-auto rounded-lg border border-slate-200">
                <p class="text-xs sm:text-sm text-slate-600 mt-3 text-center">${item.caption} – 477 Nguyễn Hữu Thọ, Cẩm Lệ, Đà Nẵng.</p>
            `;
            openContentModal();
        }

        /* -------------------------------------------------------------------
         * 8. RENDER TIN TỨC & ĐỌC BÀI VIẾT CHI TIẾT
         * ------------------------------------------------------------------- */
        function renderNews(cat = 'all') {
            const grid = document.getElementById('newsGrid');
            if (!grid) return;

            const list = cat === 'all' ? newsData : newsData.filter(n => n.category === cat);
            grid.innerHTML = list.map(article => `
                <article class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
                    <div class="w-full aspect-[16/10] bg-slate-100 overflow-hidden cursor-pointer" onclick="openArticleModal('${article.id}')">
                        <img
                            src="${getDriveImg(article.driveId, 'w1000')}"
                            alt="${article.title}"
                            onerror="handleImgError(this, '${article.driveId}', 'TIN TUC 3S')"
                            class="w-full h-full object-cover hover:scale-105 transition duration-500"
                        >
                    </div>
                    <div class="p-4 sm:p-5 flex-1 flex flex-col justify-between">
                        <div>
                            <div class="flex items-center justify-between text-[11px] text-slate-500 mb-2">
                                <span class="font-semibold text-brand-primary">${article.categoryName}</span>
                                <span><i class="fa-regular fa-calendar mr-1"></i>${article.date}</span>
                            </div>
                            <h3 onclick="openArticleModal('${article.id}')" class="text-sm sm:text-base font-bold text-brand-navy hover:text-brand-primary cursor-pointer leading-snug">
                                ${article.title}
                            </h3>
                            <p class="text-xs sm:text-sm text-slate-600 mt-2 leading-relaxed">
                                ${article.excerpt}
                            </p>
                        </div>
                        <div class="mt-4 pt-3 border-t border-slate-100">
                            <button type="button" onclick="openArticleModal('${article.id}')"
                                class="text-xs sm:text-sm font-bold text-brand-primary hover:text-brand-dark inline-flex items-center gap-1.5">
                                <span>Đọc chi tiết</span>
                                <i class="fa-solid fa-arrow-right text-xs"></i>
                            </button>
                        </div>
                    </div>
                </article>
            `).join('');
        }

        function filterNews(cat) {
            document.querySelectorAll('.news-cat-btn').forEach(btn => {
                if (btn.dataset.newsCat === cat) {
                    btn.className = 'news-cat-btn px-3 py-1.5 text-xs font-semibold rounded-lg bg-brand-navy text-white transition';
                } else {
                    btn.className = 'news-cat-btn px-3 py-1.5 text-xs font-semibold rounded-lg bg-white border border-slate-200 text-slate-700 hover:bg-slate-100 transition';
                }
            });
            renderNews(cat);
        }

        function openArticleModal(articleId) {
            const article = newsData.find(a => a.id === articleId);
            if (!article) return;
            document.getElementById('modalTitle').textContent = article.title;
            document.getElementById('modalBody').innerHTML = `
                <div class="space-y-4">
                    <div class="flex items-center gap-3 text-xs text-slate-500">
                        <span class="font-semibold text-brand-primary">${article.categoryName}</span>
                        <span>•</span>
                        <span>${article.date}</span>
                    </div>
                    <img src="${getDriveImg(article.driveId, 'w1200')}" alt="${article.title}"
                        onerror="handleImgError(this, '${article.driveId}', 'TIN TUC 3S')"
                        class="w-full aspect-[16/10] object-cover rounded-lg border border-slate-200">
                    <div class="text-sm text-slate-700 leading-relaxed">${article.content}</div>
                    <div class="pt-3 border-t border-slate-200 flex flex-wrap gap-2">
                        <button type="button" onclick="closeContentModal(); selectServiceForQuote('${article.categoryName}')"
                            class="px-4 py-2 text-xs font-bold bg-brand-primary text-white rounded-lg">Đặt lịch kiểm tra ngay</button>
                        <a href="tel:0983449979" class="px-4 py-2 text-xs font-bold bg-brand-navy text-white rounded-lg">Gọi 0983.44.99.79</a>
                    </div>
                </div>
            `;
            openContentModal();
        }

        /* -------------------------------------------------------------------
         * 9. GIỎ HÀNG TƯƠNG TÁC (CART DRAWER)
         * ------------------------------------------------------------------- */
        let cart = [];

        function formatVND(amount) {
            return amount.toLocaleString('vi-VN') + 'đ';
        }

        function addToCart(productId) {
            const prod = productsData.find(p => p.id === productId);
            if (!prod) return;

            const existing = cart.find(c => c.id === productId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...prod, qty: 1 });
            }
            updateCartUI();
            showToast(`Đã thêm "${prod.name}" vào giỏ hàng.`);
        }

        function changeCartQty(productId, delta) {
            const item = cart.find(c => c.id === productId);
            if (!item) return;
            item.qty += delta;
            if (item.qty <= 0) {
                cart = cart.filter(c => c.id !== productId);
            }
            updateCartUI();
        }

        function updateCartUI() {
            const badge = document.getElementById('cartCountBadge');
            const listEl = document.getElementById('cartItemsList');
            const totalEl = document.getElementById('cartTotalPrice');

            const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
            const totalPrice = cart.reduce((sum, item) => sum + item.price * item.qty, 0);

            if (badge) badge.textContent = totalQty;
            if (totalEl) totalEl.textContent = formatVND(totalPrice);

            if (!listEl) return;
            if (cart.length === 0) {
                listEl.innerHTML = `
                    <div class="text-center py-12 text-slate-500 space-y-2">
                        <i class="fa-solid fa-cart-shopping text-3xl text-slate-300"></i>
                        <p class="text-xs sm:text-sm">Giỏ hàng của bạn đang trống.</p>
                    </div>
                `;
                return;
            }

            listEl.innerHTML = cart.map(item => `
                <div class="flex gap-3 p-2.5 rounded-lg border border-slate-200 bg-white">
                    <img src="${getDriveImg(item.driveId, 'w300')}" alt="${item.name}"
                        onerror="handleImgError(this, '${item.driveId}', '3S')"
                        class="w-16 h-16 rounded-md object-cover shrink-0 bg-slate-100">
                    <div class="flex-1 min-w-0">
                        <div class="text-xs font-bold text-brand-navy leading-snug">${item.name}</div>
                        <div class="text-xs font-bold text-brand-primary mt-1">${formatVND(item.price)}</div>
                        <div class="flex items-center gap-2 mt-2">
                            <button type="button" onclick="changeCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">-</button>
                            <span class="text-xs font-semibold">${item.qty}</span>
                            <button type="button" onclick="changeCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">+</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function checkoutToQuoteForm() {
            if (cart.length === 0) {
                showToast('Vui lòng chọn ít nhất 1 sản phẩm hoặc dịch vụ.');
                return;
            }
            const summary = cart.map(i => `${i.name} (SL: ${i.qty})`).join('; ');
            const noteEl = document.getElementById('qNote');
            if (noteEl) {
                noteEl.value = `Yêu cầu báo giá & đặt lịch cho các mục đã chọn: ${summary}`;
            }
            toggleCartDrawer(false);
            const formSection = document.getElementById('bao-gia-form');
            if (formSection) formSection.scrollIntoView({ behavior: 'smooth' });
            showToast('Đã chuyển danh sách giỏ hàng sang form báo giá.');
        }

        /* -------------------------------------------------------------------
         * 10. ĐIỀU KHIỂN MENU MOBILE, DRAWER, MODAL, FORM BÁO GIÁ & TOAST
         * ------------------------------------------------------------------- */
        function toggleMobileMenu(show) {
            const overlay = document.getElementById('mobileMenuOverlay');
            const drawer = document.getElementById('mobileMenuDrawer');
            if (show) {
                overlay.classList.remove('hidden');
                drawer.classList.remove('-translate-x-full');
            } else {
                overlay.classList.add('hidden');
                drawer.classList.add('-translate-x-full');
            }
        }

        function toggleMobileSubmenu() {
            const list = document.getElementById('mobileSubmenuList');
            const icon = document.getElementById('mobileSubmenuIcon');
            list.classList.toggle('hidden');
            icon.classList.toggle('rotate-180');
        }

        function toggleCartDrawer(show) {
            const overlay = document.getElementById('cartOverlay');
            const drawer = document.getElementById('cartDrawer');
            if (show) {
                overlay.classList.remove('hidden');
                drawer.classList.remove('translate-x-full');
            } else {
                overlay.classList.add('hidden');
                drawer.classList.add('translate-x-full');
            }
        }

        function openContentModal() {
            const modal = document.getElementById('contentModal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeContentModal() {
            const modal = document.getElementById('contentModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function selectServiceForQuote(serviceName) {
            const selectEl = document.getElementById('qService');
            const noteEl = document.getElementById('qNote');
            if (selectEl) {
                let matched = false;
                for (let opt of selectEl.options) {
                    if (opt.value.toLowerCase().includes(serviceName.toLowerCase())) {
                        selectEl.value = opt.value;
                        matched = true;
                        break;
                    }
                }
                if (!matched && noteEl) {
                    noteEl.value = `Tôi muốn tư vấn và báo giá dịch vụ: ${serviceName}`;
                }
            }
            const formSection = document.getElementById('bao-gia-form');
            if (formSection) formSection.scrollIntoView({ behavior: 'smooth' });
        }

        function handleQuoteSubmit(e) {
            e.preventDefault();
            const msg = document.getElementById('quoteSuccessMsg');
            if (msg) msg.classList.remove('hidden');
            e.target.reset();
            showToast('Đã gửi yêu cầu báo giá thành công! Chúng tôi sẽ gọi lại sớm.');
        }

        let toastTimer = null;
        function showToast(message) {
            const toast = document.getElementById('toastNotice');
            const text = document.getElementById('toastText');
            if (!toast || !text) return;
            text.textContent = message;
            toast.classList.remove('hidden');
            if (toastTimer) clearTimeout(toastTimer);
            toastTimer = setTimeout(() => {
                toast.classList.add('hidden');
            }, 3000);
        }

        /* -------------------------------------------------------------------
         * 11. KHỞI TẠO KHI TẢI TRANG (HỖ TRỢ VUỐT CẢM ỨNG BANNER)
         * ------------------------------------------------------------------- */
        window.addEventListener('DOMContentLoaded', () => {
            document.getElementById('mobileMenuBtn').addEventListener('click', () => toggleMobileMenu(true));

            renderProducts();
            renderGarageGallery();
            renderNews('all');
            updateCartUI();
            updateSliderUI();
            startSliderAutoPlay();

            // Tạm dừng banner khi di chuột vào trên máy tính
            const sliderBox = document.getElementById('heroSliderBox');
            if (sliderBox) {
                sliderBox.addEventListener('mouseenter', () => {
                    if (sliderTimer) clearInterval(sliderTimer);
                });
                sliderBox.addEventListener('mouseleave', () => {
                    startSliderAutoPlay();
                });

                // Hỗ trợ vuốt trái / phải trên điện thoại
                let touchStartX = 0;
                sliderBox.addEventListener('touchstart', (e) => {
                    touchStartX = e.changedTouches[0].screenX;
                }, { passive: true });
                sliderBox.addEventListener('touchend', (e) => {
                    const touchEndX = e.changedTouches[0].screenX;
                    if (touchStartX - touchEndX > 45) nextSlide();
                    if (touchEndX - touchStartX > 45) prevSlide();
                }, { passive: true });
            }
        });
    </script>
</body>
</html>
