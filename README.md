<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>Xe Chuyển Trọ Đà Nẵng - Xe Tải Phú Tây | xechuyentrodanang.com</title>
  <meta name="description" content="Dịch vụ xe chuyển trọ Đà Nẵng, thuê xe tải chở đồ 500kg - 2 tấn, chuyển trọ sinh viên giá rẻ, chuyển nhà trọn gói A-Z uy tín. Hotline: 0905.507.857 - 175 Kiều Phụng, Hòa Xuân, Đà Nẵng." />

  <!-- Meta Open Graph Thumbnail khi chia sẻ link trang web (lấy từ logo chính thức) -->
  <meta property="og:type" content="website" />
  <meta property="og:site_name" content="xechuyentrodanang.com" />
  <meta property="og:title" content="Xe Chuyển Trọ Đà Nẵng - Xe Tải Phú Tây | Giá Rẻ, Nhanh Chóng" />
  <meta property="og:description" content="Thuê xe tải chở đồ, chuyển trọ trọn gói A-Z, chuyển trọ sinh viên giá rẻ, chuyển nhà chung cư, bốc xếp tại Đà Nẵng. Hotline: 0905.507.857." />
  <meta property="og:url" content="https://xechuyentrodanang.com/" />
  <meta property="og:image" content="https://lh3.googleusercontent.com/d/13MPnYMenW8ggCetWbnPLlNwIpvCrUtIP=w1200" />
  <meta property="og:image:secure_url" content="https://lh3.googleusercontent.com/d/13MPnYMenW8ggCetWbnPLlNwIpvCrUtIP=w1200" />
  <meta property="og:image:alt" content="Logo Xe Chuyển Trọ Đà Nẵng - Xe Tải Phú Tây" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/13MPnYMenW8ggCetWbnPLlNwIpvCrUtIP=w1200" />
  <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/13MPnYMenW8ggCetWbnPLlNwIpvCrUtIP=w256" />

  <!-- Google Fonts: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Font Awesome 6 Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css" />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', 'sans-serif'],
          },
          colors: {
            brand: {
              primary: '#0B4A8C',
              dark: '#072F5F',
              light: '#EBF4FF',
              accent: '#F26522',
              accentHover: '#D95314',
              sale: '#D62828',
            }
          }
        }
      }
    };
  </script>

  <style>
    /* ============================================================
       BIẾN MÀU CHỦ ĐẠO THEO LOGO (DỄ TÙY CHỈNH LẠI TRONG FLATSOME)
       ============================================================ */
    :root {
      --primary-color: #0B4A8C;
      --primary-dark: #072F5F;
      --accent-color: #F26522;
      --sale-badge-bg: #D62828;
      --text-main: #222222;
      --text-muted: #555555;
      --border-light: #E5E7EB;
    }

    *, *::before, *::after {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
      overflow-x: hidden;
      max-width: 100%;
    }

    body {
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
      color: var(--text-main);
      background-color: #F8FAFC;
      overflow-x: hidden;
      max-width: 100%;
      margin: 0;
      padding: 0;
    }

    /* Chiều ngang giao diện trên máy tính chuẩn 98% màn hình, không tràn viền */
    .flatsome-container {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 10px;
      padding-right: 10px;
    }

    @media (min-width: 1024px) {
      .flatsome-container {
        width: 98%;
        max-width: 98%;
        padding-left: 12px;
        padding-right: 12px;
      }
    }

    /* Tiêu đề section chuẩn Flatsome có gạch chân giữa */
    .flatsome-section-title {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 12px;
      margin-bottom: 1.25rem;
    }

    .flatsome-section-title::before,
    .flatsome-section-title::after {
      content: "";
      flex: 1;
      height: 2px;
      background-color: #E2E8F0;
    }

    /* Banner Slider: Chuẩn kích thước 300x250 (Mobile) và 1920x1000 (Desktop) */
    .hero-banner-wrapper {
      position: relative;
      width: 100%;
      overflow: hidden;
      border-radius: 12px;
      background-color: #072042;
      aspect-ratio: 300 / 250;
    }

    @media (min-width: 768px) {
      .hero-banner-wrapper {
        aspect-ratio: 1920 / 1000;
      }
    }

    .hero-slides-track {
      display: flex;
      width: 200%;
      height: 100%;
      transition: transform 0.7s cubic-bezier(0.25, 0.8, 0.25, 1);
    }

    .hero-slide {
      width: 50%;
      height: 100%;
      position: relative;
      flex-shrink: 0;
      overflow: hidden;
    }

    /* Badge giảm giá chuẩn Flatsome nằm góc trái phía trên */
    .flatsome-sale-badge {
      position: absolute;
      top: 8px;
      left: 8px;
      z-index: 10;
      width: 40px;
      height: 40px;
      border-radius: 9999px;
      background-color: var(--sale-badge-bg);
      color: #FFFFFF;
      font-size: 11px;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.18);
      line-height: 1;
    }

    @media (min-width: 768px) {
      .flatsome-sale-badge {
        top: 10px;
        left: 10px;
        width: 44px;
        height: 44px;
        font-size: 12px;
      }
    }

    /* Menu dropdown trên máy tính */
    .nav-item-dropdown {
      position: relative;
    }

    .nav-item-dropdown .nav-dropdown-menu {
      opacity: 0;
      visibility: hidden;
      transform: translateY(6px);
      transition: all 0.2s ease;
    }

    .nav-item-dropdown:hover .nav-dropdown-menu,
    .nav-item-dropdown:focus-within .nav-dropdown-menu {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }

    /* Ẩn thanh cuộn cho thanh danh mục trượt ngang trên mobile */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }

    /* Hiệu ứng rung nhẹ cho nút Hotline nổi */
    @keyframes phonePulse {
      0%, 100% {
        box-shadow: 0 0 0 0 rgba(242, 101, 34, 0.55);
      }
      50% {
        box-shadow: 0 0 0 10px rgba(242, 101, 34, 0);
      }
    }

    .pulse-hotline {
      animation: phonePulse 2s infinite;
    }

    /* Thẻ sản phẩm Flatsome hover nhẹ */
    .flatsome-product-card {
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }

    .flatsome-product-card:hover {
      transform: translateY(-2px);
      box-shadow: 0 10px 24px -8px rgba(11, 74, 140, 0.15);
    }
  </style>
</head>
<body class="antialiased selection:bg-brand-primary selection:text-white">

  <!-- ============================================================
       SECTION 1: HEADER CHUẨN FLATSOME (2 HÀNG)
       - Hàng trên: Logo gọn nhỏ | Thanh tìm kiếm | Giỏ hàng (KHÔNG có nút Gọi ngay)
       - Hàng dưới: Danh mục chính 1 hàng ngang gọn đẹp, không xuống dòng tên danh mục
       ============================================================ -->
  <header class="sticky top-0 z-40 bg-white shadow-sm border-b border-gray-200 w-full">
    <!-- Hàng trên: Logo, Tìm kiếm, Giỏ hàng -->
    <div class="flatsome-container py-2 sm:py-2.5">
      <div class="flex items-center justify-between gap-2 sm:gap-4">
        <!-- Nút mở menu trên điện thoại -->
        <button
          id="mobileMenuBtn"
          type="button"
          aria-label="Mở danh mục"
          class="lg:hidden flex items-center justify-center w-10 h-10 rounded-lg text-brand-primary hover:bg-brand-light transition shrink-0"
        >
          <i class="fa-solid fa-bars text-lg"></i>
        </button>

        <!-- Logo thu gọn nhỏ lại + tên miền -->
        <a href="#trang-chu" class="flex items-center gap-2 shrink-0 min-w-0">
          <img
            src="https://lh3.googleusercontent.com/d/13MPnYMenW8ggCetWbnPLlNwIpvCrUtIP=w400"
            alt="Logo Xe Chuyển Trọ Đà Nẵng"
            data-drive-id="13MPnYMenW8ggCetWbnPLlNwIpvCrUtIP"
            data-fallback-text="XE TAI PHU TAY"
            onerror="handleDriveImageError(this)"
            class="h-8 sm:h-10 w-auto max-w-[110px] sm:max-w-[140px] object-contain rounded"
          />
          <div class="hidden sm:flex flex-col leading-tight">
            <span class="text-xs md:text-sm font-extrabold text-brand-primary tracking-tight uppercase">Xe Chuyển Trọ Đà Nẵng</span>
            <span class="text-[11px] font-medium text-gray-500">xechuyentrodanang.com</span>
          </div>
        </a>

        <!-- Ô tìm kiếm ở giữa -->
        <form id="headerSearchForm" class="flex-1 max-w-xl mx-1 sm:mx-3">
          <div class="relative flex items-center w-full">
            <input
              id="searchInput"
              type="text"
              placeholder="Tìm dịch vụ, xe 500kg, 1 tấn, chuyển trọ..."
              class="w-full h-9 sm:h-10 pl-3 pr-10 text-xs sm:text-sm bg-gray-100 border border-gray-200 rounded-full focus:outline-none focus:bg-white focus:border-brand-primary transition"
            />
            <button
              type="submit"
              aria-label="Tìm kiếm"
              class="absolute right-1 top-1/2 -translate-y-1/2 w-7 h-7 sm:w-8 sm:h-8 rounded-full bg-brand-primary text-white hover:bg-brand-dark flex items-center justify-center transition"
            >
              <i class="fa-solid fa-magnifying-glass text-xs"></i>
            </button>
          </div>
        </form>

        <!-- Nút Giỏ hàng / Dự toán dịch vụ -->
        <button
          id="openCartBtn"
          type="button"
          class="relative flex items-center gap-2 px-2.5 sm:px-3.5 h-9 sm:h-10 rounded-full border border-gray-200 hover:border-brand-primary hover:bg-brand-light text-brand-primary transition shrink-0"
          aria-label="Mở giỏ dịch vụ"
        >
          <span class="hidden md:inline text-xs font-semibold whitespace-nowrap">Giỏ dịch vụ</span>
          <div class="relative flex items-center justify-center">
            <i class="fa-solid fa-cart-shopping text-base"></i>
            <span
              id="cartCountBadge"
              class="absolute -top-2 -right-2.5 min-w-[18px] h-[18px] px-1 rounded-full bg-brand-accent text-white text-[10px] font-bold flex items-center justify-center"
            >0</span>
          </div>
        </button>
      </div>
    </div>

    <!-- Hàng dưới: Thanh danh mục điều hướng trên máy tính (1 hàng ngang, chữ nhỏ gọn, không xuống dòng) -->
    <nav class="hidden lg:block bg-brand-primary text-white border-t border-blue-900/20" aria-label="Danh mục chính">
      <div class="flatsome-container">
        <ul class="flex items-center justify-center flex-wrap gap-x-1 xl:gap-x-3 py-0">
          <li>
            <a href="#trang-chu" class="block px-3 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-white/10 rounded transition">
              TRANG CHỦ
            </a>
          </li>

          <!-- Dropdown DỊCH VỤ -->
          <li class="nav-item-dropdown">
            <a href="#dich-vu" class="flex items-center gap-1.5 px-3 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-white/10 rounded transition">
              <span>DỊCH VỤ</span>
              <i class="fa-solid fa-chevron-down text-[10px] opacity-80"></i>
            </a>
            <div class="nav-dropdown-menu absolute left-0 top-full w-64 bg-white text-gray-800 rounded-b-xl shadow-xl border border-gray-100 py-1.5 z-50">
              <a href="#dich-vu" onclick="filterServices('thue-xe-tai')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary transition">Thuê xe tải chở đồ</a>
              <a href="#dich-vu" onclick="filterServices('chuyen-tro-tron-goi')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary transition">Chuyển trọ trọn gói (A-Z)</a>
              <a href="#dich-vu" onclick="filterServices('chuyen-tro-sinh-vien')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary transition">Chuyển phòng trọ sinh viên (Giá rẻ)</a>
              <a href="#dich-vu" onclick="filterServices('chuyen-nha-chung-cu')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary transition">Chuyển nhà / Căn hộ chung cư</a>
              <a href="#dich-vu" onclick="filterServices('chuyen-van-phong')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary transition">Chuyển văn phòng nhỏ</a>
              <a href="#dich-vu" onclick="filterServices('boc-xep-thao-lap')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary transition">Dịch vụ bốc xếp / Tháo lắp nội thất</a>
            </div>
          </li>

          <!-- Dropdown BẢNG GIÁ -->
          <li class="nav-item-dropdown">
            <a href="#bang-gia" class="flex items-center gap-1.5 px-3 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-white/10 rounded transition">
              <span>BẢNG GIÁ</span>
              <i class="fa-solid fa-chevron-down text-[10px] opacity-80"></i>
            </a>
            <div class="nav-dropdown-menu absolute left-0 top-full w-72 bg-white text-gray-800 rounded-b-xl shadow-xl border border-gray-100 py-1.5 z-50">
              <a href="#bang-gia" onclick="switchPriceTab('tai-trong')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary transition">Bảng giá thuê xe theo tải trọng (500kg - 2 tấn)</a>
              <a href="#bang-gia" onclick="switchPriceTab('tron-goi')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary transition">Bảng giá gói chuyển trọ trọn gói</a>
              <a href="#bang-gia" onclick="switchPriceTab('phu-phi')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary transition">Phụ phí (phí chờ, đi tỉnh, bưng bê lên lầu)</a>
            </div>
          </li>

          <li>
            <a href="#quy-trinh" class="block px-3 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-white/10 rounded transition">
              QUY TRÌNH
            </a>
          </li>
          <li>
            <a href="#tin-tuc" class="block px-3 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-white/10 rounded transition">
              TIN TỨC
            </a>
          </li>
          <li>
            <a href="#lien-he" class="block px-3 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-white/10 rounded transition">
              LIÊN HỆ
            </a>
          </li>
        </ul>
      </div>
    </nav>

    <!-- Thanh danh mục cuộn ngang gọn gàng trên điện thoại -->
    <div class="lg:hidden bg-brand-primary text-white border-t border-blue-900/20">
      <div class="flex items-center overflow-x-auto no-scrollbar px-2 py-1.5 gap-1">
        <a href="#trang-chu" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15">Trang chủ</a>
        <a href="#dich-vu" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15">Dịch vụ</a>
        <a href="#bang-gia" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15">Bảng giá</a>
        <a href="#quy-trinh" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15">Quy trình</a>
        <a href="#tin-tuc" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15">Tin tức</a>
        <a href="#lien-he" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15">Liên hệ</a>
      </div>
    </div>
  </header>

  <!-- Menu trượt bên trái dành cho điện thoại -->
  <div id="mobileDrawerOverlay" class="fixed inset-0 bg-black/50 z-50 hidden transition-opacity"></div>
  <aside id="mobileDrawer" class="fixed top-0 left-0 bottom-0 w-72 max-w-[85vw] bg-white z-50 transform -translate-x-full transition-transform duration-300 shadow-2xl flex flex-col">
    <div class="flex items-center justify-between px-4 py-3 bg-brand-primary text-white">
      <div class="flex items-center gap-2">
        <img
          src="https://lh3.googleusercontent.com/d/13MPnYMenW8ggCetWbnPLlNwIpvCrUtIP=w256"
          alt="Logo"
          data-drive-id="13MPnYMenW8ggCetWbnPLlNwIpvCrUtIP"
          data-fallback-text="PHU TAY"
          onerror="handleDriveImageError(this)"
          class="h-7 w-auto object-contain bg-white rounded p-0.5"
        />
        <span class="text-xs font-bold uppercase">Xe Chuyển Trọ ĐN</span>
      </div>
      <button id="closeMobileMenuBtn" type="button" class="w-8 h-8 flex items-center justify-center rounded-lg hover:bg-white/15">
        <i class="fa-solid fa-xmark text-lg"></i>
      </button>
    </div>

    <div class="flex-1 overflow-y-auto py-2 px-3 space-y-1 text-sm">
      <a href="#trang-chu" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-lg font-semibold text-gray-800 hover:bg-brand-light hover:text-brand-primary">TRANG CHỦ</a>

      <div class="border-t border-gray-100 pt-1">
        <a href="#dich-vu" onclick="closeMobileMenu()" class="block px-3 py-2 font-semibold text-brand-primary">DỊCH VỤ</a>
        <div class="pl-4 space-y-0.5 text-xs text-gray-600">
          <a href="#dich-vu" onclick="filterServices('thue-xe-tai'); closeMobileMenu();" class="block py-1.5 hover:text-brand-primary">• Thuê xe tải chở đồ</a>
          <a href="#dich-vu" onclick="filterServices('chuyen-tro-tron-goi'); closeMobileMenu();" class="block py-1.5 hover:text-brand-primary">• Chuyển trọ trọn gói (A-Z)</a>
          <a href="#dich-vu" onclick="filterServices('chuyen-tro-sinh-vien'); closeMobileMenu();" class="block py-1.5 hover:text-brand-primary">• Chuyển phòng trọ sinh viên</a>
          <a href="#dich-vu" onclick="filterServices('chuyen-nha-chung-cu'); closeMobileMenu();" class="block py-1.5 hover:text-brand-primary">• Chuyển nhà / Căn hộ chung cư</a>
          <a href="#dich-vu" onclick="filterServices('chuyen-van-phong'); closeMobileMenu();" class="block py-1.5 hover:text-brand-primary">• Chuyển văn phòng nhỏ</a>
          <a href="#dich-vu" onclick="filterServices('boc-xep-thao-lap'); closeMobileMenu();" class="block py-1.5 hover:text-brand-primary">• Bốc xếp / Tháo lắp nội thất</a>
        </div>
      </div>

      <div class="border-t border-gray-100 pt-1">
        <a href="#bang-gia" onclick="closeMobileMenu()" class="block px-3 py-2 font-semibold text-brand-primary">BẢNG GIÁ</a>
        <div class="pl-4 space-y-0.5 text-xs text-gray-600">
          <a href="#bang-gia" onclick="switchPriceTab('tai-trong'); closeMobileMenu();" class="block py-1.5 hover:text-brand-primary">• Thuê xe theo tải trọng</a>
          <a href="#bang-gia" onclick="switchPriceTab('tron-goi'); closeMobileMenu();" class="block py-1.5 hover:text-brand-primary">• Gói chuyển trọ trọn gói</a>
          <a href="#bang-gia" onclick="switchPriceTab('phu-phi'); closeMobileMenu();" class="block py-1.5 hover:text-brand-primary">• Phụ phí vận chuyển</a>
        </div>
      </div>

      <a href="#quy-trinh" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-lg font-semibold text-gray-800 hover:bg-brand-light hover:text-brand-primary border-t border-gray-100">QUY TRÌNH</a>
      <a href="#tin-tuc" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-lg font-semibold text-gray-800 hover:bg-brand-light hover:text-brand-primary border-t border-gray-100">TIN TỨC</a>
      <a href="#lien-he" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-lg font-semibold text-gray-800 hover:bg-brand-light hover:text-brand-primary border-t border-gray-100">LIÊN HỆ</a>
    </div>

    <div class="p-3 bg-gray-50 border-t border-gray-200 text-xs text-gray-600 space-y-1">
      <p class="font-semibold text-brand-primary"><i class="fa-solid fa-phone mr-1.5"></i>0905.507.857</p>
      <p><i class="fa-solid fa-location-dot mr-1.5 text-brand-accent"></i>175 Kiều Phụng, Hòa Xuân, Đà Nẵng</p>
    </div>
  </aside>

  <!-- ============================================================
       MAIN CONTENT (CHIỀU NGANG 98% MÀN HÌNH TRÊN MÁY TÍNH)
       ============================================================ -->
  <main id="trang-chu" class="flatsome-container py-3 sm:py-4 space-y-8 sm:space-y-10">

    <!-- ============================================================
         SECTION 2: 2 BANNER TỰ TRƯỢT CHUYÊN NGHIỆP (3 GIÂY)
         - Máy tính: Tỷ lệ 1920 x 1000 px
         - Điện thoại: Tỷ lệ 300 x 250 px
         - Nền đậm dễ đọc, chữ và hình nằm trọn bên trong, cách xa viền
         ============================================================ -->
    <section aria-label="Banner khuyến mãi dịch vụ">
      <div id="heroBanner" class="hero-banner-wrapper shadow-lg select-none">
        <div id="heroSlidesTrack" class="hero-slides-track">

          <!-- BANNER 1 -->
          <div class="hero-slide">
            <!-- Ảnh nền thực tế + lớp phủ tối đậm giúp chữ cực kỳ nổi bật -->
            <img
              src="https://lh3.googleusercontent.com/d/1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I=w1600"
              alt="Xe tải chở đồ Đà Nẵng"
              data-drive-id="1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I"
              data-fallback-text="XE CHUYEN TRO DA NANG"
              onerror="handleDriveImageError(this)"
              class="absolute inset-0 w-full h-full object-cover object-center"
            />
            <div class="absolute inset-0 bg-gradient-to-r from-[#051B38]/95 via-[#092C59]/88 to-[#051B38]/75"></div>

            <!-- Nội dung đặt gọn hoàn toàn bên trong và cách xa viền banner -->
            <div class="relative z-10 w-full h-full flex items-center px-6 py-5 sm:px-10 sm:py-8 md:px-16 lg:px-24">
              <div class="w-full grid grid-cols-1 md:grid-cols-12 items-center gap-4 md:gap-8">
                <div class="md:col-span-7 space-y-2 sm:space-y-3 md:space-y-5 text-white">
                  <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-amber-300">
                    xechuyentrodanang.com • Xe Tải Phú Tây
                  </p>
                  <h1 class="text-base sm:text-xl md:text-3xl lg:text-5xl font-extrabold leading-tight tracking-tight">
                    XE CHUYỂN TRỌ ĐÀ NẴNG <span class="text-amber-400">TRỌN GÓI GIÁ RẺ</span>
                  </h1>
                  <p class="text-[11px] sm:text-xs md:text-base lg:text-lg text-blue-100 leading-relaxed max-w-2xl">
                    Đội xe 500kg – 1 tấn – 1.5 tấn – 2 tấn sẵn sàng 24/7. Có mặt sau 15 phút, báo giá minh bạch, không phát sinh chi phí.
                  </p>
                  <div class="flex flex-wrap items-center gap-2 sm:gap-3 pt-1 md:pt-2">
                    <a href="#form-bao-gia" class="inline-flex items-center gap-1.5 px-3.5 py-2 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white font-bold text-[11px] sm:text-xs md:text-sm shadow-md transition">
                      <i class="fa-solid fa-paper-plane"></i>
                      <span>Nhận báo giá ngay</span>
                    </a>
                    <a href="#bang-gia" class="inline-flex items-center gap-1.5 px-3.5 py-2 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white font-semibold text-[11px] sm:text-xs md:text-sm transition">
                      <span>Xem bảng giá</span>
                    </a>
                  </div>
                </div>

                <!-- Khung ảnh minh họa sắc nét bên trong banner trên máy tính -->
                <div class="hidden md:flex md:col-span-5 justify-end">
                  <div class="w-full max-w-md aspect-[4/3] rounded-2xl overflow-hidden border-4 border-white/25 shadow-2xl bg-brand-dark">
                    <img
                      src="https://lh3.googleusercontent.com/d/1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I=w1000"
                      alt="Đội xe tải chở đồ Đà Nẵng"
                      data-drive-id="1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I"
                      data-fallback-text="THUE XE TAI DA NANG"
                      onerror="handleDriveImageError(this)"
                      class="w-full h-full object-cover"
                    />
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- BANNER 2 -->
          <div class="hero-slide">
            <img
              src="https://lh3.googleusercontent.com/d/1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0=w1600"
              alt="Chuyển trọ trọn gói A-Z Đà Nẵng"
              data-drive-id="1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0"
              data-fallback-text="CHUYEN TRO TRON GOI"
              onerror="handleDriveImageError(this)"
              class="absolute inset-0 w-full h-full object-cover object-center"
            />
            <div class="absolute inset-0 bg-gradient-to-r from-[#0B2545]/95 via-[#0F3868]/88 to-[#13293D]/78"></div>

            <!-- Nội dung đặt gọn hoàn toàn bên trong và cách xa viền banner -->
            <div class="relative z-10 w-full h-full flex items-center px-6 py-5 sm:px-10 sm:py-8 md:px-16 lg:px-24">
              <div class="w-full grid grid-cols-1 md:grid-cols-12 items-center gap-4 md:gap-8">
                <div class="md:col-span-7 space-y-2 sm:space-y-3 md:space-y-5 text-white">
                  <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-amber-300">
                    Ưu đãi sinh viên &amp; Gia đình tại Đà Nẵng
                  </p>
                  <h2 class="text-base sm:text-xl md:text-3xl lg:text-5xl font-extrabold leading-tight tracking-tight">
                    CHUYỂN TRỌ A-Z • <span class="text-amber-400">HỖ TRỢ BỐC XẾP</span>
                  </h2>
                  <p class="text-[11px] sm:text-xs md:text-base lg:text-lg text-blue-100 leading-relaxed max-w-2xl">
                    Đóng gói cẩn thận, tháo lắp giường tủ, máy giặt, điều hòa chuyên nghiệp. Giảm giá trực tiếp cho sinh viên chuyển phòng trọ.
                  </p>
                  <div class="flex flex-wrap items-center gap-2 sm:gap-3 pt-1 md:pt-2">
                    <a href="tel:0905507857" class="inline-flex items-center gap-1.5 px-3.5 py-2 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white font-bold text-[11px] sm:text-xs md:text-sm shadow-md transition">
                      <i class="fa-solid fa-phone-volume"></i>
                      <span>Đặt xe: 0905.507.857</span>
                    </a>
                    <a href="#dich-vu" class="inline-flex items-center gap-1.5 px-3.5 py-2 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white font-semibold text-[11px] sm:text-xs md:text-sm transition">
                      <span>Xem các dịch vụ</span>
                    </a>
                  </div>
                </div>

                <!-- Khung ảnh minh họa sắc nét bên trong banner trên máy tính -->
                <div class="hidden md:flex md:col-span-5 justify-end">
                  <div class="w-full max-w-md aspect-[4/3] rounded-2xl overflow-hidden border-4 border-white/25 shadow-2xl bg-brand-dark">
                    <img
                      src="https://lh3.googleusercontent.com/d/1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0=w1000"
                      alt="Dịch vụ chuyển trọ trọn gói Đà Nẵng"
                      data-drive-id="1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0"
                      data-fallback-text="CHUYEN TRO A-Z"
                      onerror="handleDriveImageError(this)"
                      class="w-full h-full object-cover"
                    />
                  </div>
                </div>
              </div>
            </div>
          </div>

        </div>

        <!-- Nút điều hướng banner -->
        <button
          id="bannerPrevBtn"
          type="button"
          aria-label="Banner trước"
          class="hidden sm:flex absolute left-3 top-1/2 -translate-y-1/2 z-20 w-9 h-9 md:w-11 md:h-11 rounded-full bg-black/35 hover:bg-black/60 text-white items-center justify-center transition"
        >
          <i class="fa-solid fa-chevron-left text-sm"></i>
        </button>
        <button
          id="bannerNextBtn"
          type="button"
          aria-label="Banner tiếp theo"
          class="hidden sm:flex absolute right-3 top-1/2 -translate-y-1/2 z-20 w-9 h-9 md:w-11 md:h-11 rounded-full bg-black/35 hover:bg-black/60 text-white items-center justify-center transition"
        >
          <i class="fa-solid fa-chevron-right text-sm"></i>
        </button>

        <!-- Chấm tròn chỉ báo slide -->
        <div class="absolute bottom-2.5 sm:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
          <button type="button" onclick="goToSlide(0)" id="dot0" aria-label="Slide 1" class="w-6 h-2 rounded-full bg-amber-400 transition-all"></button>
          <button type="button" onclick="goToSlide(1)" id="dot1" aria-label="Slide 2" class="w-2.5 h-2 rounded-full bg-white/50 hover:bg-white transition-all"></button>
        </div>
      </div>
    </section>

    <!-- ============================================================
         SECTION 3: DANH MỤC DỊCH VỤ GỌN ĐẸP TRÊN TRANG CHỦ
         - Tên danh mục nhỏ gọn, 1 hàng ngang trên máy tính, không xuống dòng tên danh mục
         ============================================================ -->
    <section aria-label="Danh mục dịch vụ nhanh" class="bg-white rounded-xl border border-gray-200 p-3 sm:p-4 shadow-sm">
      <div class="flex items-center gap-2 overflow-x-auto no-scrollbar lg:flex-wrap lg:justify-center">
        <button
          type="button"
          data-cat="all"
          onclick="filterServices('all')"
          class="cat-pill active-cat px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold whitespace-nowrap bg-brand-primary text-white transition"
        >
          Tất cả dịch vụ
        </button>
        <button
          type="button"
          data-cat="thue-xe-tai"
          onclick="filterServices('thue-xe-tai')"
          class="cat-pill px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold whitespace-nowrap bg-gray-100 text-gray-700 hover:bg-brand-light hover:text-brand-primary transition"
        >
          Thuê xe tải chở đồ
        </button>
        <button
          type="button"
          data-cat="chuyen-tro-tron-goi"
          onclick="filterServices('chuyen-tro-tron-goi')"
          class="cat-pill px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold whitespace-nowrap bg-gray-100 text-gray-700 hover:bg-brand-light hover:text-brand-primary transition"
        >
          Chuyển trọ trọn gói (A-Z)
        </button>
        <button
          type="button"
          data-cat="chuyen-tro-sinh-vien"
          onclick="filterServices('chuyen-tro-sinh-vien')"
          class="cat-pill px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold whitespace-nowrap bg-gray-100 text-gray-700 hover:bg-brand-light hover:text-brand-primary transition"
        >
          Chuyển phòng trọ sinh viên
        </button>
        <button
          type="button"
          data-cat="chuyen-nha-chung-cu"
          onclick="filterServices('chuyen-nha-chung-cu')"
          class="cat-pill px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold whitespace-nowrap bg-gray-100 text-gray-700 hover:bg-brand-light hover:text-brand-primary transition"
        >
          Chuyển nhà / Chung cư
        </button>
        <button
          type="button"
          data-cat="chuyen-van-phong"
          onclick="filterServices('chuyen-van-phong')"
          class="cat-pill px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold whitespace-nowrap bg-gray-100 text-gray-700 hover:bg-brand-light hover:text-brand-primary transition"
        >
          Chuyển văn phòng nhỏ
        </button>
        <button
          type="button"
          data-cat="boc-xep-thao-lap"
          onclick="filterServices('boc-xep-thao-lap')"
          class="cat-pill px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold whitespace-nowrap bg-gray-100 text-gray-700 hover:bg-brand-light hover:text-brand-primary transition"
        >
          Bốc xếp / Tháo lắp nội thất
        </button>
      </div>
    </section>

    <!-- ============================================================
         SECTION 4: DỊCH VỤ VẬN CHUYỂN (CHUẨN PRODUCT GRID FLATSOME)
         - 2 cột trên điện thoại, 4 cột trên máy tính
         - % giảm giá tròn nằm góc trái phía trên chuẩn Flatsome
         - Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn viền hay mất chữ
         ============================================================ -->
    <section id="dich-vu" class="scroll-mt-28">
      <div class="flatsome-section-title">
        <h2 class="text-base sm:text-lg md:text-xl font-extrabold uppercase text-brand-primary tracking-wide text-center px-2">
          Dịch vụ xe chuyển trọ &amp; Thuê xe tải Đà Nẵng
        </h2>
      </div>

      <div id="servicesGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-3 sm:gap-4">
        <!-- Dữ liệu sản phẩm dịch vụ được render động bằng JavaScript -->
      </div>

      <div id="emptySearchState" class="hidden text-center py-10 bg-white rounded-xl border border-gray-200 mt-4">
        <i class="fa-solid fa-magnifying-glass text-3xl text-gray-300 mb-2"></i>
        <p class="text-sm text-gray-600">Không tìm thấy dịch vụ phù hợp. Vui lòng thử từ khóa khác.</p>
        <button type="button" onclick="resetSearch()" class="mt-3 px-4 py-1.5 rounded-lg bg-brand-primary text-white text-xs font-semibold hover:bg-brand-dark transition">
          Xem tất cả dịch vụ
        </button>
      </div>
    </section>

    <!-- ============================================================
         SECTION 5: BẢNG GIÁ DỊCH VỤ (CHUẨN UX BUILDER TABS + TABLES)
         - Bảng giá thuê xe theo tải trọng (500kg, 1 tấn, 1.5 tấn, 2 tấn)
         - Bảng giá gói chuyển trọ trọn gói
         - Phụ phí (phí chờ, phí đi tỉnh, phí bưng bê lên lầu)
         ============================================================ -->
    <section id="bang-gia" class="scroll-mt-28 bg-white rounded-2xl border border-gray-200 p-4 sm:p-6 shadow-sm">
      <div class="flatsome-section-title">
        <h2 class="text-base sm:text-lg md:text-xl font-extrabold uppercase text-brand-primary tracking-wide text-center px-2">
          Bảng giá tham khảo minh bạch
        </h2>
      </div>

      <!-- Tabs chuyển bảng giá -->
      <div class="flex flex-wrap items-center justify-center gap-2 mb-5">
        <button
          type="button"
          id="priceTabBtn-tai-trong"
          onclick="switchPriceTab('tai-trong')"
          class="price-tab-btn px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold bg-brand-primary text-white transition"
        >
          Thuê xe theo tải trọng
        </button>
        <button
          type="button"
          id="priceTabBtn-tron-goi"
          onclick="switchPriceTab('tron-goi')"
          class="price-tab-btn px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold bg-gray-100 text-gray-700 hover:bg-brand-light hover:text-brand-primary transition"
        >
          Gói chuyển trọ trọn gói
        </button>
        <button
          type="button"
          id="priceTabBtn-phu-phi"
          onclick="switchPriceTab('phu-phi')"
          class="price-tab-btn px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold bg-gray-100 text-gray-700 hover:bg-brand-light hover:text-brand-primary transition"
        >
          Phụ phí (chờ, đi tỉnh, lên lầu)
        </button>
      </div>

      <!-- Tab 1: Bảng giá thuê xe theo tải trọng -->
      <div id="pricePanel-tai-trong" class="price-panel overflow-x-auto">
        <table class="w-full text-left border-collapse min-w-[560px]">
          <thead>
            <tr class="bg-brand-primary text-white text-xs sm:text-sm">
              <th class="py-3 px-3 rounded-tl-lg font-semibold">Loại xe / Tải trọng</th>
              <th class="py-3 px-3 font-semibold">Kích thước thùng (D×R×C)</th>
              <th class="py-3 px-3 font-semibold">Giá mở cửa (5km đầu)</th>
              <th class="py-3 px-3 font-semibold">Từ km thứ 6</th>
              <th class="py-3 px-3 rounded-tr-lg font-semibold text-center">Đặt xe</th>
            </tr>
          </thead>
          <tbody class="divide-y divide-gray-200 text-xs sm:text-sm text-gray-700">
            <tr class="hover:bg-blue-50/40">
              <td class="py-3 px-3 font-semibold text-brand-primary">Xe tải 500kg (Vào kiệt/hẻm)</td>
              <td class="py-3 px-3">2.1m × 1.3m × 1.3m</td>
              <td class="py-3 px-3 font-bold text-brand-sale">250.000₫</td>
              <td class="py-3 px-3">12.000₫ / km</td>
              <td class="py-3 px-3 text-center">
                <a href="#form-bao-gia" onclick="preselectService('Thuê xe tải 500kg chở đồ')" class="inline-block px-3 py-1.5 rounded bg-brand-accent hover:bg-brand-accentHover text-white text-xs font-semibold transition">Đặt ngay</a>
              </td>
            </tr>
            <tr class="hover:bg-blue-50/40 bg-gray-50/60">
              <td class="py-3 px-3 font-semibold text-brand-primary">Xe tải 1 tấn (Phòng trọ vừa)</td>
              <td class="py-3 px-3">3.0m × 1.6m × 1.6m</td>
              <td class="py-3 px-3 font-bold text-brand-sale">320.000₫</td>
              <td class="py-3 px-3">14.000₫ / km</td>
              <td class="py-3 px-3 text-center">
                <a href="#form-bao-gia" onclick="preselectService('Thuê xe tải 1 tấn chở đồ')" class="inline-block px-3 py-1.5 rounded bg-brand-accent hover:bg-brand-accentHover text-white text-xs font-semibold transition">Đặt ngay</a>
              </td>
            </tr>
            <tr class="hover:bg-blue-50/40">
              <td class="py-3 px-3 font-semibold text-brand-primary">Xe tải 1.5 tấn (Chung cư / Nhà nhỏ)</td>
              <td class="py-3 px-3">3.5m × 1.7m × 1.7m</td>
              <td class="py-3 px-3 font-bold text-brand-sale">390.000₫</td>
              <td class="py-3 px-3">16.000₫ / km</td>
              <td class="py-3 px-3 text-center">
                <a href="#form-bao-gia" onclick="preselectService('Thuê xe tải 1.5 tấn chở đồ')" class="inline-block px-3 py-1.5 rounded bg-brand-accent hover:bg-brand-accentHover text-white text-xs font-semibold transition">Đặt ngay</a>
              </td>
            </tr>
            <tr class="hover:bg-blue-50/40 bg-gray-50/60">
              <td class="py-3 px-3 font-semibold text-brand-primary">Xe tải 2 tấn (Nhà nguyên căn / Hàng lớn)</td>
              <td class="py-3 px-3">4.3m × 1.8m × 1.85m</td>
              <td class="py-3 px-3 font-bold text-brand-sale">550.000₫</td>
              <td class="py-3 px-3">18.000₫ / km</td>
              <td class="py-3 px-3 text-center">
                <a href="#form-bao-gia" onclick="preselectService('Thuê xe tải 2 tấn chở đồ')" class="inline-block px-3 py-1.5 rounded bg-brand-accent hover:bg-brand-accentHover text-white text-xs font-semibold transition">Đặt ngay</a>
              </td>
            </tr>
          </tbody>
        </table>
      </div>

      <!-- Tab 2: Bảng giá gói chuyển trọ trọn gói -->
      <div id="pricePanel-tron-goi" class="price-panel hidden overflow-x-auto">
        <table class="w-full text-left border-collapse min-w-[560px]">
          <thead>
            <tr class="bg-brand-primary text-white text-xs sm:text-sm">
              <th class="py-3 px-3 rounded-tl-lg font-semibold">Gói dịch vụ trọn gói</th>
              <th class="py-3 px-3 font-semibold">Bao gồm</th>
              <th class="py-3 px-3 font-semibold">Giá ưu đãi trọn gói</th>
              <th class="py-3 px-3 rounded-tr-lg font-semibold text-center">Nhận báo giá</th>
            </tr>
          </thead>
          <tbody class="divide-y divide-gray-200 text-xs sm:text-sm text-gray-700">
            <tr class="hover:bg-blue-50/40">
              <td class="py-3 px-3 font-semibold text-brand-primary">Chuyển phòng trọ sinh viên</td>
              <td class="py-3 px-3">Xe 500kg + Tài xế hỗ trợ bốc xếp nội thành Đà Nẵng</td>
              <td class="py-3 px-3 font-bold text-brand-sale">Từ 320.000₫</td>
              <td class="py-3 px-3 text-center">
                <a href="#form-bao-gia" onclick="preselectService('Chuyển phòng trọ sinh viên (Giá rẻ)')" class="inline-block px-3 py-1.5 rounded bg-brand-accent hover:bg-brand-accentHover text-white text-xs font-semibold transition">Đăng ký</a>
              </td>
            </tr>
            <tr class="hover:bg-blue-50/40 bg-gray-50/60">
              <td class="py-3 px-3 font-semibold text-brand-primary">Chuyển trọ trọn gói A-Z</td>
              <td class="py-3 px-3">Xe tải 1 tấn + 2 nhân viên đóng gói, khiêng vác &amp; sắp xếp</td>
              <td class="py-3 px-3 font-bold text-brand-sale">Từ 550.000₫</td>
              <td class="py-3 px-3 text-center">
                <a href="#form-bao-gia" onclick="preselectService('Chuyển trọ trọn gói (A-Z)')" class="inline-block px-3 py-1.5 rounded bg-brand-accent hover:bg-brand-accentHover text-white text-xs font-semibold transition">Đăng ký</a>
              </td>
            </tr>
            <tr class="hover:bg-blue-50/40">
              <td class="py-3 px-3 font-semibold text-brand-primary">Chuyển nhà / Căn hộ chung cư</td>
              <td class="py-3 px-3">Xe 1.5 - 2 tấn + 3 nhân viên tháo lắp giường tủ, bọc màng PE</td>
              <td class="py-3 px-3 font-bold text-brand-sale">Từ 1.250.000₫</td>
              <td class="py-3 px-3 text-center">
                <a href="#form-bao-gia" onclick="preselectService('Chuyển nhà / Căn hộ chung cư')" class="inline-block px-3 py-1.5 rounded bg-brand-accent hover:bg-brand-accentHover text-white text-xs font-semibold transition">Đăng ký</a>
              </td>
            </tr>
            <tr class="hover:bg-blue-50/40 bg-gray-50/60">
              <td class="py-3 px-3 font-semibold text-brand-primary">Chuyển văn phòng nhỏ / Cửa hàng</td>
              <td class="py-3 px-3">Xe tải + Đội tháo lắp bàn ghế, hồ sơ, máy tính an toàn</td>
              <td class="py-3 px-3 font-bold text-brand-sale">Từ 1.190.000₫</td>
              <td class="py-3 px-3 text-center">
                <a href="#form-bao-gia" onclick="preselectService('Chuyển văn phòng nhỏ')" class="inline-block px-3 py-1.5 rounded bg-brand-accent hover:bg-brand-accentHover text-white text-xs font-semibold transition">Đăng ký</a>
              </td>
            </tr>
          </tbody>
        </table>
      </div>

      <!-- Tab 3: Phụ phí -->
      <div id="pricePanel-phu-phi" class="price-panel hidden overflow-x-auto">
        <table class="w-full text-left border-collapse min-w-[520px]">
          <thead>
            <tr class="bg-brand-primary text-white text-xs sm:text-sm">
              <th class="py-3 px-3 rounded-tl-lg font-semibold">Loại phụ phí</th>
              <th class="py-3 px-3 font-semibold">Chi tiết áp dụng</th>
              <th class="py-3 px-3 rounded-tr-lg font-semibold">Mức phí tham khảo</th>
            </tr>
          </thead>
          <tbody class="divide-y divide-gray-200 text-xs sm:text-sm text-gray-700">
            <tr class="hover:bg-blue-50/40">
              <td class="py-3 px-3 font-semibold text-brand-primary">Phí chờ xe</td>
              <td class="py-3 px-3">Miễn phí 45 phút đầu bốc xếp. Tính phí từ giờ chờ tiếp theo</td>
              <td class="py-3 px-3 font-bold text-brand-sale">80.000₫ – 100.000₫ / giờ</td>
            </tr>
            <tr class="hover:bg-blue-50/40 bg-gray-50/60">
              <td class="py-3 px-3 font-semibold text-brand-primary">Phí bưng bê lên lầu / Kiệt hẻm sâu</td>
              <td class="py-3 px-3">Áp dụng khi cầu thang bộ không thang máy hoặc hẻm sâu trên 30m</td>
              <td class="py-3 px-3 font-bold text-brand-sale">50.000₫ – 100.000₫ / tầng</td>
            </tr>
            <tr class="hover:bg-blue-50/40">
              <td class="py-3 px-3 font-semibold text-brand-primary">Nhân công bốc xếp lẻ</td>
              <td class="py-3 px-3">Thuê thêm nhân viên hỗ trợ khiêng đồ nặng (tủ lạnh, máy giặt...)</td>
              <td class="py-3 px-3 font-bold text-brand-sale">150.000₫ – 200.000₫ / người</td>
            </tr>
            <tr class="hover:bg-blue-50/40 bg-gray-50/60">
              <td class="py-3 px-3 font-semibold text-brand-primary">Phí vận chuyển đi tỉnh</td>
              <td class="py-3 px-3">Tuyến Đà Nẵng ⇄ Hội An, Điện Bàn, Tam Kỳ, Huế, Quảng Ngãi</td>
              <td class="py-3 px-3 font-bold text-brand-sale">Giảm 15% giá km + phí cầu đường</td>
            </tr>
          </tbody>
        </table>
      </div>

      <p class="text-[11px] sm:text-xs text-gray-500 mt-3 text-center">
        * Lưu ý: Giá thực tế được báo trọn gói trước khi xe chạy qua Hotline/Zalo <a href="tel:0905507857" class="font-bold text-brand-primary hover:underline">0905.507.857</a> – Cam kết không phát sinh chi phí ngoài thỏa thuận.
      </p>
    </section>

    <!-- ============================================================
         SECTION 6: QUY TRÌNH ĐẶT XE & VẬN CHUYỂN (5 BƯỚC ĐƠN GIẢN)
         ============================================================ -->
    <section id="quy-trinh" class="scroll-mt-28">
      <div class="flatsome-section-title">
        <h2 class="text-base sm:text-lg md:text-xl font-extrabold uppercase text-brand-primary tracking-wide text-center px-2">
          Quy trình đặt xe &amp; Vận chuyển 5 bước
        </h2>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-3 sm:gap-4">
        <div class="bg-white rounded-xl border border-gray-200 p-4 flex flex-col items-center text-center shadow-sm">
          <div class="w-11 h-11 rounded-full bg-brand-primary text-white flex items-center justify-center font-extrabold text-sm mb-3">01</div>
          <h3 class="text-xs sm:text-sm font-bold text-gray-900 mb-1">Tiếp nhận yêu cầu</h3>
          <p class="text-xs text-gray-600 leading-relaxed">Khách hàng gọi/nhắn Zalo 0905.507.857 hoặc gửi form yêu cầu trực tiếp trên web.</p>
        </div>

        <div class="bg-white rounded-xl border border-gray-200 p-4 flex flex-col items-center text-center shadow-sm">
          <div class="w-11 h-11 rounded-full bg-brand-primary text-white flex items-center justify-center font-extrabold text-sm mb-3">02</div>
          <h3 class="text-xs sm:text-sm font-bold text-gray-900 mb-1">Tư vấn &amp; Báo giá</h3>
          <p class="text-xs text-gray-600 leading-relaxed">Đề xuất loại xe tải phù hợp nhất (500kg – 2 tấn) và báo giá trọn gói rõ ràng.</p>
        </div>

        <div class="bg-white rounded-xl border border-gray-200 p-4 flex flex-col items-center text-center shadow-sm">
          <div class="w-11 h-11 rounded-full bg-brand-primary text-white flex items-center justify-center font-extrabold text-sm mb-3">03</div>
          <h3 class="text-xs sm:text-sm font-bold text-gray-900 mb-1">Đóng gói &amp; Bốc xếp</h3>
          <p class="text-xs text-gray-600 leading-relaxed">Xe đến đúng giờ, hỗ trợ tháo lắp nội thất, bọc lót cẩn thận và sắp xếp lên xe.</p>
        </div>

        <div class="bg-white rounded-xl border border-gray-200 p-4 flex flex-col items-center text-center shadow-sm">
          <div class="w-11 h-11 rounded-full bg-brand-primary text-white flex items-center justify-center font-extrabold text-sm mb-3">04</div>
          <h3 class="text-xs sm:text-sm font-bold text-gray-900 mb-1">Vận chuyển an toàn</h3>
          <p class="text-xs text-gray-600 leading-relaxed">Tài xế rành đường Đà Nẵng, lái xe êm ái, bảo vệ nguyên vẹn 100% tài sản.</p>
        </div>

        <div class="bg-white rounded-xl border border-gray-200 p-4 flex flex-col items-center text-center shadow-sm sm:col-span-2 lg:col-span-1">
          <div class="w-11 h-11 rounded-full bg-brand-accent text-white flex items-center justify-center font-extrabold text-sm mb-3">05</div>
          <h3 class="text-xs sm:text-sm font-bold text-gray-900 mb-1">Nghiệm thu &amp; Thanh toán</h3>
          <p class="text-xs text-gray-600 leading-relaxed">Bàn giao đồ đạc tại nơi ở mới, khách kiểm tra hài lòng mới thanh toán.</p>
        </div>
      </div>
    </section>

    <!-- ============================================================
         SECTION 7: TIN TỨC & BÀI VIẾT TRÊN TRANG CHỦ
         - Sử dụng 3 hình ảnh thực tế từ Google Drive của bạn
         ============================================================ -->
    <section id="tin-tuc" class="scroll-mt-28">
      <div class="flatsome-section-title">
        <h2 class="text-base sm:text-lg md:text-xl font-extrabold uppercase text-brand-primary tracking-wide text-center px-2">
          Tin tức &amp; Kinh nghiệm chuyển trọ Đà Nẵng
        </h2>
      </div>

      <div id="newsGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
        <!-- Bài viết được render động bằng JavaScript -->
      </div>
    </section>

    <!-- ============================================================
         SECTION 8: FORM YÊU CẦU BÁO GIÁ + GOOGLE MAP + FANPAGE FACEBOOK
         - Hiển thị trực tiếp ngay trên trang chủ
         ============================================================ -->
    <section id="lien-he" class="scroll-mt-28 space-y-6">
      <div class="flatsome-section-title">
        <h2 class="text-base sm:text-lg md:text-xl font-extrabold uppercase text-brand-primary tracking-wide text-center px-2">
          Yêu cầu báo giá &amp; Kết nối với Xe Tải Phú Tây
        </h2>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-stretch">
        <!-- Cột trái (7/12): Form yêu cầu & Báo giá trực tuyến -->
        <div id="form-bao-gia" class="lg:col-span-7 bg-white rounded-2xl border border-gray-200 p-5 sm:p-6 shadow-sm flex flex-col justify-between">
          <div>
            <h3 class="text-base sm:text-lg font-bold text-brand-primary mb-1">
              <i class="fa-solid fa-file-signature mr-2 text-brand-accent"></i>Gửi yêu cầu đặt xe &amp; Báo giá nhanh
            </h3>
            <p class="text-xs sm:text-sm text-gray-600 mb-4">
              Điền thông tin chuyến đi bên dưới, nhân viên sẽ gọi lại báo giá chính xác chỉ sau 3 phút.
            </p>

            <form id="quoteForm" class="space-y-3.5">
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                <div>
                  <label for="customerName" class="block text-xs font-semibold text-gray-700 mb-1">Họ và tên *</label>
                  <input
                    id="customerName"
                    type="text"
                    required
                    placeholder="Ví dụ: Nguyễn Văn An"
                    class="w-full h-10 px-3 text-xs sm:text-sm rounded-lg border border-gray-300 focus:outline-none focus:border-brand-primary transition"
                  />
                </div>
                <div>
                  <label for="customerPhone" class="block text-xs font-semibold text-gray-700 mb-1">Số điện thoại / Zalo *</label>
                  <input
                    id="customerPhone"
                    type="tel"
                    required
                    placeholder="Ví dụ: 0905.xxx.xxx"
                    class="w-full h-10 px-3 text-xs sm:text-sm rounded-lg border border-gray-300 focus:outline-none focus:border-brand-primary transition"
                  />
                </div>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                <div>
                  <label for="pickupAddress" class="block text-xs font-semibold text-gray-700 mb-1">Địa chỉ chuyển đi *</label>
                  <input
                    id="pickupAddress"
                    type="text"
                    required
                    placeholder="Số nhà, đường, quận tại Đà Nẵng..."
                    class="w-full h-10 px-3 text-xs sm:text-sm rounded-lg border border-gray-300 focus:outline-none focus:border-brand-primary transition"
                  />
                </div>
                <div>
                  <label for="dropoffAddress" class="block text-xs font-semibold text-gray-700 mb-1">Địa chỉ chuyển đến *</label>
                  <input
                    id="dropoffAddress"
                    type="text"
                    required
                    placeholder="Nơi giao đồ / phòng trọ mới..."
                    class="w-full h-10 px-3 text-xs sm:text-sm rounded-lg border border-gray-300 focus:outline-none focus:border-brand-primary transition"
                  />
                </div>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                <div>
                  <label for="serviceType" class="block text-xs font-semibold text-gray-700 mb-1">Chọn dịch vụ cần báo giá</label>
                  <select
                    id="serviceType"
                    class="w-full h-10 px-3 text-xs sm:text-sm rounded-lg border border-gray-300 bg-white focus:outline-none focus:border-brand-primary transition"
                  >
                    <option value="Thuê xe tải chở đồ">Thuê xe tải chở đồ (500kg - 2 tấn)</option>
                    <option value="Chuyển trọ trọn gói (A-Z)">Chuyển trọ trọn gói (A-Z)</option>
                    <option value="Chuyển phòng trọ sinh viên (Giá rẻ)">Chuyển phòng trọ sinh viên (Giá rẻ)</option>
                    <option value="Chuyển nhà / Căn hộ chung cư">Chuyển nhà / Căn hộ chung cư</option>
                    <option value="Chuyển văn phòng nhỏ">Chuyển văn phòng nhỏ</option>
                    <option value="Dịch vụ bốc xếp / Tháo lắp nội thất">Dịch vụ bốc xếp / Tháo lắp nội thất</option>
                  </select>
                </div>
                <div>
                  <label for="moveDate" class="block text-xs font-semibold text-gray-700 mb-1">Ngày dự kiến chuyển</label>
                  <input
                    id="moveDate"
                    type="date"
                    class="w-full h-10 px-3 text-xs sm:text-sm rounded-lg border border-gray-300 focus:outline-none focus:border-brand-primary transition"
                  />
                </div>
              </div>

              <div>
                <label for="quoteNote" class="block text-xs font-semibold text-gray-700 mb-1">Ghi chú lượng đồ đạc (tủ lạnh, máy giặt, hẻm/lầu...)</label>
                <textarea
                  id="quoteNote"
                  rows="3"
                  placeholder="Mô tả sơ qua đồ đạc để báo giá chính xác nhất..."
                  class="w-full p-3 text-xs sm:text-sm rounded-lg border border-gray-300 focus:outline-none focus:border-brand-primary transition resize-none"
                ></textarea>
              </div>

              <div class="flex flex-wrap items-center gap-3 pt-1">
                <button
                  type="submit"
                  class="flex-1 sm:flex-none px-6 py-2.5 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-xs sm:text-sm font-bold shadow transition"
                >
                  <i class="fa-solid fa-paper-plane mr-1.5"></i>Gửi yêu cầu báo giá
                </button>
                <a
                  href="https://zalo.me/0905507857"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="flex-1 sm:flex-none text-center px-5 py-2.5 rounded-lg bg-[#0068FF] hover:bg-[#0055D4] text-white text-xs sm:text-sm font-bold shadow transition"
                >
                  <i class="fa-solid fa-comments mr-1.5"></i>Báo giá qua Zalo
                </a>
              </div>
            </form>
          </div>
        </div>

        <!-- Cột phải (5/12): Fanpage Facebook chính thức hiển thị ngay ngoài trang chủ -->
        <div class="lg:col-span-5 bg-white rounded-2xl border border-gray-200 p-4 sm:p-5 shadow-sm flex flex-col justify-between gap-4">
          <div>
            <div class="flex items-center justify-between mb-3">
              <h3 class="text-sm sm:text-base font-bold text-brand-primary">
                <i class="fa-brands fa-facebook mr-2 text-[#1877F2]"></i>Fanpage Xe Tải Phú Tây
              </h3>
              <a
                href="https://www.facebook.com/xetaiphutay"
                target="_blank"
                rel="noopener noreferrer"
                class="text-xs font-semibold text-[#1877F2] hover:underline"
              >
                Mở Facebook <i class="fa-solid fa-arrow-up-right-from-square text-[10px]"></i>
              </a>
            </div>

            <!-- Facebook Page Plugin Iframe -->
            <div class="w-full rounded-xl overflow-hidden border border-gray-200 bg-gray-50 flex justify-center">
              <iframe
                title="Fanpage Xe Tải Phú Tây Đà Nẵng"
                src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fxetaiphutay&tabs=timeline&width=420&height=340&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                class="w-full h-[320px] sm:h-[340px] border-0"
                scrolling="no"
                frameborder="0"
                allowfullscreen="true"
                allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
                loading="lazy"
              ></iframe>
            </div>
          </div>

          <!-- Thẻ thông tin Fanpage kèm nút truy cập trực tiếp (đảm bảo luôn đẹp ngay cả khi trình duyệt chặn iframe Facebook) -->
          <div class="flex items-center justify-between gap-3 p-3 rounded-xl bg-blue-50/70 border border-blue-100">
            <div class="flex items-center gap-2.5 min-w-0">
              <img
                src="https://lh3.googleusercontent.com/d/13MPnYMenW8ggCetWbnPLlNwIpvCrUtIP=w200"
                alt="Xe tải Phú Tây"
                data-drive-id="13MPnYMenW8ggCetWbnPLlNwIpvCrUtIP"
                data-fallback-text="PT"
                onerror="handleDriveImageError(this)"
                class="w-10 h-10 rounded-full object-contain bg-white border border-blue-200 p-0.5 shrink-0"
              />
              <div class="min-w-0">
                <p class="text-xs font-bold text-gray-900 truncate">Xe Tải Phú Tây – Đà Nẵng</p>
                <p class="text-[11px] text-gray-600 truncate">fb.com/xetaiphutay</p>
              </div>
            </div>
            <a
              href="https://www.facebook.com/xetaiphutay"
              target="_blank"
              rel="noopener noreferrer"
              class="px-3 py-1.5 rounded-lg bg-[#1877F2] hover:bg-[#1465CC] text-white text-xs font-semibold whitespace-nowrap shrink-0 transition"
            >
              Theo dõi
            </a>
          </div>
        </div>
      </div>

      <!-- BẢN ĐỒ GOOGLE MAP ĐƯA RA NGOÀI TRANG CHỦ -->
      <div class="bg-white rounded-2xl border border-gray-200 p-4 sm:p-5 shadow-sm">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-3">
          <div>
            <h3 class="text-sm sm:text-base font-bold text-brand-primary">
              <i class="fa-solid fa-map-location-dot mr-2 text-brand-accent"></i>Bản đồ địa chỉ bãi xe &amp; văn phòng
            </h3>
            <p class="text-xs text-gray-600 mt-0.5">
              175 Kiều Phụng, Phường Hòa Xuân, Quận Cẩm Lệ, TP. Đà Nẵng
            </p>
          </div>
          <a
            href="https://www.google.com/maps/search/?api=1&query=175+Ki%E1%BB%81u+Ph%E1%BB%A5ng,+H%C3%B2a+Xu%C3%A2n,+%C4%90%C3%A0+N%E1%BA%B5ng"
            target="_blank"
            rel="noopener noreferrer"
            class="inline-flex items-center justify-center gap-1.5 px-3.5 py-2 rounded-lg bg-brand-light text-brand-primary hover:bg-brand-primary hover:text-white text-xs font-semibold transition self-start sm:self-auto"
          >
            <i class="fa-solid fa-diamond-turn-right"></i>
            <span>Chỉ đường Google Maps</span>
          </a>
        </div>

        <div class="w-full h-[260px] sm:h-[340px] rounded-xl overflow-hidden border border-gray-200">
          <iframe
            title="Bản đồ 175 Kiều Phụng, Hòa Xuân, Đà Nẵng"
            src="https://maps.google.com/maps?q=175%20Ki%E1%BB%81u%20Ph%E1%BB%A5ng,%20H%C3%B2a%20Xu%C3%A2n,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
            class="w-full h-full border-0"
            loading="lazy"
            referrerpolicy="no-referrer-when-downgrade"
            allowfullscreen
          ></iframe>
        </div>
      </div>
    </section>

  </main>

  <!-- ============================================================
       SECTION 9: FOOTER CHUẨN FLATSOME
       ============================================================ -->
  <footer class="bg-brand-dark text-blue-100 mt-10 pt-10 pb-20 sm:pb-8">
    <div class="flatsome-container">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 pb-8 border-b border-white/15">
        <!-- Cột 1: Thông tin thương hiệu -->
        <div class="space-y-3">
          <div class="flex items-center gap-2.5">
            <img
              src="https://lh3.googleusercontent.com/d/13MPnYMenW8ggCetWbnPLlNwIpvCrUtIP=w300"
              alt="Logo Xe Chuyển Trọ Đà Nẵng"
              data-drive-id="13MPnYMenW8ggCetWbnPLlNwIpvCrUtIP"
              data-fallback-text="PHU TAY"
              onerror="handleDriveImageError(this)"
              class="h-10 w-auto object-contain bg-white rounded-lg p-1"
            />
            <div>
              <p class="text-sm font-extrabold text-white uppercase">Xe Chuyển Trọ Đà Nẵng</p>
              <p class="text-xs text-amber-300">xechuyentrodanang.com</p>
            </div>
          </div>
          <p class="text-xs leading-relaxed text-blue-100/90">
            Đơn vị vận tải Xe Tải Phú Tây chuyên cho thuê xe tải chở đồ, chuyển phòng trọ sinh viên, chuyển nhà trọn gói A-Z uy tín, tận tâm, giá rẻ hàng đầu tại Đà Nẵng.
          </p>
        </div>

        <!-- Cột 2: Liên hệ -->
        <div class="space-y-2.5 text-xs">
          <h4 class="text-sm font-bold text-white uppercase tracking-wide">Thông tin liên hệ</h4>
          <p class="flex items-start gap-2">
            <i class="fa-solid fa-location-dot text-amber-400 mt-0.5"></i>
            <span>175 Kiều Phụng, Hòa Xuân, Cẩm Lệ, Đà Nẵng</span>
          </p>
          <p class="flex items-center gap-2">
            <i class="fa-solid fa-phone text-amber-400"></i>
            <a href="tel:0905507857" class="font-bold text-white hover:text-amber-300">0905.507.857 (Hotline / Zalo)</a>
          </p>
          <p class="flex items-center gap-2">
            <i class="fa-solid fa-globe text-amber-400"></i>
            <span>xechuyentrodanang.com</span>
          </p>
          <p class="flex items-center gap-2">
            <i class="fa-brands fa-facebook text-amber-400"></i>
            <a href="https://www.facebook.com/xetaiphutay" target="_blank" rel="noopener noreferrer" class="hover:text-amber-300 underline">facebook.com/xetaiphutay</a>
          </p>
        </div>

        <!-- Cột 3: Dịch vụ chính -->
        <div class="space-y-2 text-xs">
          <h4 class="text-sm font-bold text-white uppercase tracking-wide">Danh mục dịch vụ</h4>
          <ul class="space-y-1.5">
            <li><a href="#dich-vu" onclick="filterServices('thue-xe-tai')" class="hover:text-amber-300 transition">• Thuê xe tải chở đồ 500kg – 2 tấn</a></li>
            <li><a href="#dich-vu" onclick="filterServices('chuyen-tro-tron-goi')" class="hover:text-amber-300 transition">• Chuyển trọ trọn gói (A-Z)</a></li>
            <li><a href="#dich-vu" onclick="filterServices('chuyen-tro-sinh-vien')" class="hover:text-amber-300 transition">• Chuyển phòng trọ sinh viên giá rẻ</a></li>
            <li><a href="#dich-vu" onclick="filterServices('chuyen-nha-chung-cu')" class="hover:text-amber-300 transition">• Chuyển nhà / Căn hộ chung cư</a></li>
            <li><a href="#dich-vu" onclick="filterServices('chuyen-van-phong')" class="hover:text-amber-300 transition">• Chuyển văn phòng nhỏ</a></li>
            <li><a href="#dich-vu" onclick="filterServices('boc-xep-thao-lap')" class="hover:text-amber-300 transition">• Dịch vụ bốc xếp / Tháo lắp nội thất</a></li>
          </ul>
        </div>

        <!-- Cột 4: Cam kết dịch vụ -->
        <div class="space-y-2 text-xs">
          <h4 class="text-sm font-bold text-white uppercase tracking-wide">Cam kết của chúng tôi</h4>
          <ul class="space-y-1.5">
            <li class="flex items-center gap-2"><i class="fa-solid fa-check text-amber-400"></i><span>Phục vụ 24/7 kể cả Chủ nhật &amp; ngày lễ</span></li>
            <li class="flex items-center gap-2"><i class="fa-solid fa-check text-amber-400"></i><span>Báo giá công khai, không phát sinh</span></li>
            <li class="flex items-center gap-2"><i class="fa-solid fa-check text-amber-400"></i><span>Hỗ trợ bốc xếp, tháo lắp chuyên nghiệp</span></li>
            <li class="flex items-center gap-2"><i class="fa-solid fa-check text-amber-400"></i><span>Đền bù 100% nếu xảy ra hư hỏng đồ đạc</span></li>
          </ul>
        </div>
      </div>

      <div class="pt-5 text-center text-[11px] sm:text-xs text-blue-200/80">
        © 2026 <strong class="text-white">xechuyentrodanang.com</strong> – Dịch vụ Xe Chuyển Trọ Đà Nẵng &amp; Xe Tải Phú Tây.
      </div>
    </div>
  </footer>

  <!-- ============================================================
       CÁC NÚT LIÊN HỆ NỔI BẬT (ZALO, FACEBOOK, HOTLINE)
       - Tương thích hoàn hảo trên máy tính và điện thoại
       ============================================================ -->
  <div class="fixed bottom-4 right-3 sm:bottom-6 sm:right-5 z-40 flex flex-col items-end gap-2.5">
    <!-- Nút Facebook -->
    <a
      href="https://www.facebook.com/xetaiphutay"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Facebook Xe Tải Phú Tây"
      class="group flex items-center gap-2 bg-[#1877F2] hover:bg-[#1465CC] text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2.5 transition"
    >
      <i class="fa-brands fa-facebook-messenger text-lg sm:text-base"></i>
      <span class="hidden sm:inline text-xs font-bold whitespace-nowrap">Facebook</span>
    </a>

    <!-- Nút Zalo -->
    <a
      href="https://zalo.me/0905507857"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Chat Zalo 0905.507.857"
      class="group flex items-center gap-2 bg-[#0068FF] hover:bg-[#0055D4] text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2.5 transition"
    >
      <span class="w-5 h-5 rounded-full bg-white text-[#0068FF] font-extrabold text-[10px] flex items-center justify-center leading-none">Zalo</span>
      <span class="hidden sm:inline text-xs font-bold whitespace-nowrap">Chat Zalo</span>
    </a>

    <!-- Nút Hotline nổi bật -->
    <a
      href="tel:0905507857"
      aria-label="Gọi Hotline 0905.507.857"
      class="pulse-hotline flex items-center gap-2 bg-brand-accent hover:bg-brand-accentHover text-white rounded-full shadow-xl px-3.5 py-2.5 transition"
    >
      <i class="fa-solid fa-phone-volume text-base"></i>
      <span class="text-xs font-extrabold whitespace-nowrap">0905.507.857</span>
    </a>
  </div>

  <!-- ============================================================
       DRAWER GIỎ DỊCH VỤ (DỰ TOÁN ĐẶT XE CHUẨN FLATSOME)
       ============================================================ -->
  <div id="cartOverlay" class="fixed inset-0 bg-black/50 z-50 hidden"></div>
  <aside id="cartDrawer" class="fixed top-0 right-0 bottom-0 w-80 sm:w-96 max-w-[92vw] bg-white z-50 transform translate-x-full transition-transform duration-300 shadow-2xl flex flex-col">
    <div class="flex items-center justify-between px-4 py-3.5 bg-brand-primary text-white">
      <h3 class="text-sm font-bold uppercase tracking-wide"><i class="fa-solid fa-cart-shopping mr-2"></i>Giỏ dịch vụ dự toán</h3>
      <button id="closeCartBtn" type="button" class="w-8 h-8 rounded-lg hover:bg-white/15 flex items-center justify-center">
        <i class="fa-solid fa-xmark text-lg"></i>
      </button>
    </div>

    <div id="cartItemsList" class="flex-1 overflow-y-auto p-4 space-y-3">
      <!-- Render danh sách dịch vụ đã chọn -->
    </div>

    <div class="p-4 border-t border-gray-200 bg-gray-50 space-y-3">
      <div class="flex items-center justify-between text-sm">
        <span class="font-semibold text-gray-700">Tạm tính:</span>
        <span id="cartTotalPrice" class="font-extrabold text-brand-sale text-base">0₫</span>
      </div>
      <button
        type="button"
        onclick="checkoutFromCart()"
        class="w-full py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white text-xs sm:text-sm font-bold shadow transition"
      >
        Gửi yêu cầu đặt các dịch vụ này
      </button>
    </div>
  </aside>

  <!-- ============================================================
       MODAL XEM CHI TIẾT DỊCH VỤ / BÀI VIẾT TIN TỨC
       ============================================================ -->
  <div id="detailModal" class="fixed inset-0 z-50 hidden items-center justify-center p-3 sm:p-4 bg-black/60">
    <div class="bg-white rounded-2xl max-w-xl w-full max-h-[88vh] overflow-y-auto shadow-2xl">
      <div class="sticky top-0 bg-white border-b border-gray-200 px-4 py-3 flex items-center justify-between z-10">
        <h3 id="detailModalTitle" class="text-sm sm:text-base font-bold text-brand-primary pr-3">Chi tiết</h3>
        <button type="button" onclick="closeDetailModal()" class="w-8 h-8 rounded-full bg-gray-100 hover:bg-gray-200 flex items-center justify-center text-gray-600 shrink-0">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <div id="detailModalBody" class="p-4 sm:p-5 space-y-3 text-xs sm:text-sm text-gray-700">
        <!-- Nội dung động -->
      </div>
    </div>
  </div>

  <!-- HỘP THÔNG BÁO TOAST (KHÔNG DÙNG ALERT) -->
  <div id="toastBox" class="fixed top-20 right-4 z-50 hidden max-w-xs sm:max-w-sm bg-gray-900 text-white text-xs sm:text-sm px-4 py-3 rounded-xl shadow-2xl flex items-center gap-2.5">
    <i class="fa-solid fa-circle-check text-emerald-400 text-base shrink-0"></i>
    <span id="toastMessage">Thao tác thành công!</span>
  </div>

  <!-- ============================================================
       JAVASCRIPT ĐIỀU KHIỂN TOÀN BỘ TÍNH NĂNG WEBSITE
       ============================================================ -->
  <script>
    /* ------------------------------------------------------------
       1. HÀM XỬ LÝ DỰ PHÒNG ẢNH GOOGLE DRIVE (LUÔN HIỂN THỊ ĐẸP)
       ------------------------------------------------------------ */
    function handleDriveImageError(img) {
      const step = parseInt(img.dataset.errStep || '0', 10);
      const id = img.dataset.driveId || '';
      const fallbackText = img.dataset.fallbackText || 'Xe Chuyen Tro Da Nang';

      if (step === 0 && id) {
        img.dataset.errStep = '1';
        img.src = `https://drive.google.com/thumbnail?id=${id}&sz=w1000`;
      } else if (step === 1) {
        img.dataset.errStep = '2';
        img.src = `https://placehold.co/800x600/0B4A8C/FFFFFF?text=${encodeURIComponent(fallbackText)}`;
      }
    }

    /* ------------------------------------------------------------
       2. DỮ LIỆU DỊCH VỤ (CHUẨN TÊN SẢN PHẨM NHỎ FLATSOME & ẢNH DRIVE)
       ------------------------------------------------------------ */
    const servicesData = [
      {
        id: 'srv-1',
        category: 'thue-xe-tai',
        categoryLabel: 'Thuê xe tải chở đồ',
        name: 'Thuê xe tải 500kg chở đồ nội thành Đà Nẵng',
        oldPrice: 300000,
        price: 250000,
        discount: 17,
        driveId: '1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I',
        desc: 'Xe tải nhỏ 500kg gọn nhẹ, dễ dàng di chuyển vào các kiệt hẻm Đà Nẵng. Phù hợp chở đồ phòng trọ sinh viên, tủ lạnh, máy giặt, hàng hóa nhẹ.'
      },
      {
        id: 'srv-2',
        category: 'chuyen-tro-tron-goi',
        categoryLabel: 'Chuyển trọ trọn gói (A-Z)',
        name: 'Chuyển trọ trọn gói (A-Z) tại Đà Nẵng',
        oldPrice: 650000,
        price: 550000,
        discount: 15,
        driveId: '1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0',
        desc: 'Dịch vụ trọn gói từ A-Z gồm xe tải phù hợp, nhân viên đóng gói thùng carton, khiêng vác lên xuống và sắp xếp gọn gàng tại phòng trọ mới.'
      },
      {
        id: 'srv-3',
        category: 'chuyen-tro-sinh-vien',
        categoryLabel: 'Chuyển phòng trọ sinh viên',
        name: 'Chuyển phòng trọ sinh viên (Giá rẻ)',
        oldPrice: 400000,
        price: 320000,
        discount: 20,
        driveId: '1wVJURAIBSqDqaTltm5w27VGSk_c0__Zt',
        desc: 'Gói ưu đãi đặc biệt dành cho học sinh, sinh viên các trường đại học tại Đà Nẵng. Tài xế vui vẻ hỗ trợ bưng bê tận tình, tiết kiệm tối đa.'
      },
      {
        id: 'srv-4',
        category: 'chuyen-nha-chung-cu',
        categoryLabel: 'Chuyển nhà / Chung cư',
        name: 'Chuyển nhà / Căn hộ chung cư trọn gói',
        oldPrice: 1500000,
        price: 1250000,
        discount: 17,
        driveId: '1hvF4nn-FpxdWRdYVaqrwEmZa6ZKeLY3n',
        desc: 'Chuyên chuyển nhà nguyên căn và căn hộ chung cư Đà Nẵng. Đội ngũ nhân viên chuyên nghiệp, bọc màng PE chống trầy xước nội thất cao cấp.'
      },
      {
        id: 'srv-5',
        category: 'chuyen-van-phong',
        categoryLabel: 'Chuyển văn phòng nhỏ',
        name: 'Chuyển văn phòng nhỏ, cửa hàng Đà Nẵng',
        oldPrice: 1400000,
        price: 1190000,
        discount: 15,
        driveId: '14bYOmXe7wOl4GHeUJvYHZzbIewwdfkeN',
        desc: 'Di dời văn phòng công ty nhỏ, shop kinh doanh nhanh gọn ngoài giờ hành chính. Phân loại hồ sơ, tháo lắp bàn ghế và thiết bị văn phòng an toàn.'
      },
      {
        id: 'srv-6',
        category: 'boc-xep-thao-lap',
        categoryLabel: 'Bốc xếp / Tháo lắp',
        name: 'Dịch vụ bốc xếp / Tháo lắp nội thất',
        oldPrice: 250000,
        price: 200000,
        discount: 20,
        driveId: '1WmhFO-N9owwlmwGlJu7yyVgqdJyw8k3D',
        desc: 'Cung cấp nhân công bốc xếp chuyên nghiệp và thợ tháo lắp giường, tủ quần áo gỗ, máy giặt, bình nóng lạnh nhanh chóng, đúng kỹ thuật.'
      },
      {
        id: 'srv-7',
        category: 'thue-xe-tai',
        categoryLabel: 'Thuê xe tải chở đồ',
        name: 'Thuê xe tải 1 tấn – 1.5 tấn chở đồ Đà Nẵng',
        oldPrice: 420000,
        price: 350000,
        discount: 17,
        driveId: '1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I',
        desc: 'Xe tải thùng kín 1 tấn đến 1.5 tấn rộng rãi, chở được nhiều đồ gia đình, nội thất, hàng hóa tránh mưa nắng tuyệt đối.'
      },
      {
        id: 'srv-8',
        category: 'thue-xe-tai',
        categoryLabel: 'Thuê xe tải chở đồ',
        name: 'Thuê xe tải 2 tấn chở hàng nội thành & đi tỉnh',
        oldPrice: 650000,
        price: 550000,
        discount: 15,
        driveId: '1hvF4nn-FpxdWRdYVaqrwEmZa6ZKeLY3n',
        desc: 'Xe tải 2 tấn thùng dài 4.3m chuyên chở đồ chuyển nhà lớn hoặc vận chuyển hàng từ Đà Nẵng đi Hội An, Tam Kỳ, Huế, Quảng Ngãi.'
      }
    ];

    /* ------------------------------------------------------------
       3. DỮ LIỆU TIN TỨC TRANG CHỦ (3 ẢNH DRIVE CỦA NGƯỜI DÙNG)
       ------------------------------------------------------------ */
    const newsData = [
      {
        id: 'news-1',
        date: '20/12/2026',
        title: 'Kinh nghiệm chuyển phòng trọ sinh viên Đà Nẵng tiết kiệm nhất',
        driveId: '1jYpAHLvOQwCXmjZDAGpvbT0TvMxIvr76',
        excerpt: 'Mẹo phân loại đồ đạc, chọn khung giờ tránh kẹt xe và chọn đúng tải trọng xe tải 500kg giúp sinh viên giảm đến 30% chi phí chuyển trọ.',
        content: 'Để chuyển phòng trọ nhanh gọn và tiết kiệm tại Đà Nẵng, bạn nên đóng gói trước quần áo vào bao tải dứa hoặc thùng carton gọn gàng. Đối với đồ điện tử như nồi cơm, quạt, laptop hãy bọc lớp vải mềm xung quanh. Liên hệ đặt xe tải Phú Tây (0905.507.857) trước 2-4 tiếng để được sắp xếp xe 500kg phù hợp và hưởng mức giá ưu đãi sinh viên.'
      },
      {
        id: 'news-2',
        date: '15/12/2026',
        title: 'Nên thuê xe tải 500kg, 1 tấn hay 1.5 tấn khi chuyển nhà?',
        driveId: '1ZxESJj2puuNI7S6QaaI9rb2q1Pep5d_0',
        excerpt: 'Hướng dẫn ước lượng khối lượng đồ đạc để chọn đúng kích thước thùng xe chỉ trong 1 chuyến duy nhất, không lo phát sinh thêm chuyến.',
        content: 'Phòng trọ 1-2 người không có giường tủ lớn chỉ cần xe tải 500kg (thùng dài 2.1m). Phòng trọ gia đình có thêm tủ lạnh, máy giặt, nệm và bàn học nên chọn xe 1 tấn (thùng dài 3m). Với căn hộ chung cư hoặc nhà nguyên căn đầy đủ nội thất, xe tải 1.5 tấn hoặc 2 tấn sẽ chở gọn trong 1 chuyến, tiết kiệm hơn rất nhiều so với đi 2 chuyến xe nhỏ.'
      },
      {
        id: 'news-3',
        date: '10/12/2026',
        title: 'Cách bọc lót tủ lạnh, máy giặt và đồ dễ vỡ an toàn khi di chuyển',
        driveId: '1ZE7jS4g09LBQeNh3lzlClqg_kW9xxaHt',
        excerpt: 'Quy trình ngắt điện, xả nước và cố định lồng giặt, cánh cửa tủ lạnh giúp thiết bị bền bỉ, không trầy xước trong suốt quãng đường vận chuyển.',
        content: 'Trước khi chuyển nhà ít nhất 4 tiếng, bạn cần rút điện tủ lạnh, dọn sạch thực phẩm và lau khô ngăn đá. Với máy giặt, hãy xả sạch nước trong ống dẫn và cố định dây điện gọn ra phía sau. Khi vận chuyển bằng dịch vụ chuyển trọ trọn gói A-Z của Xe Tải Phú Tây, đội ngũ nhân viên sẽ bọc màng PE và chèn xốp chống va đập hoàn toàn miễn phí.'
      }
    ];

    /* ------------------------------------------------------------
       4. QUẢN LÝ TRẠNG THÁI (LỌC, TÌM KIẾM, GIỎ DỊCH VỤ, SLIDER)
       ------------------------------------------------------------ */
    let currentCategory = 'all';
    let currentSearch = '';
    let cart = [];

    function formatVND(amount) {
      return amount.toLocaleString('vi-VN') + '₫';
    }

    function showToast(message) {
      const box = document.getElementById('toastBox');
      const msg = document.getElementById('toastMessage');
      msg.textContent = message;
      box.classList.remove('hidden');
      clearTimeout(window._toastTimer);
      window._toastTimer = setTimeout(() => {
        box.classList.add('hidden');
      }, 3000);
    }

    /* Render danh sách dịch vụ chuẩn Flatsome (2 cột mobile, 4 cột desktop) */
    function renderServices() {
      const grid = document.getElementById('servicesGrid');
      const emptyState = document.getElementById('emptySearchState');

      const filtered = servicesData.filter((item) => {
        const matchCat = currentCategory === 'all' || item.category === currentCategory;
        const keyword = currentSearch.trim().toLowerCase();
        const matchSearch =
          !keyword ||
          item.name.toLowerCase().includes(keyword) ||
          item.categoryLabel.toLowerCase().includes(keyword) ||
          item.desc.toLowerCase().includes(keyword);
        return matchCat && matchSearch;
      });

      if (filtered.length === 0) {
        grid.innerHTML = '';
        emptyState.classList.remove('hidden');
        return;
      }

      emptyState.classList.add('hidden');
      grid.innerHTML = filtered
        .map((item) => {
          return `
            <article class="flatsome-product-card bg-white rounded-xl border border-gray-200 overflow-hidden flex flex-col min-w-0">
              <!-- Hình ảnh + % giảm giá góc trái trên chuẩn Flatsome -->
              <div class="relative aspect-[4/3] w-full bg-gray-100 overflow-hidden cursor-pointer" onclick="openServiceDetail('${item.id}')">
                <span class="flatsome-sale-badge">-${item.discount}%</span>
                <img
                  src="https://lh3.googleusercontent.com/d/${item.driveId}=w800"
                  alt="${item.name}"
                  data-drive-id="${item.driveId}"
                  data-fallback-text="${item.categoryLabel}"
                  onerror="handleDriveImageError(this)"
                  loading="lazy"
                  class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                />
              </div>

              <!-- Nội dung thẻ sản phẩm chữ nhỏ chuẩn Flatsome, không tràn hay thiếu chữ -->
              <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col justify-between gap-2 min-w-0">
                <div class="space-y-1 min-w-0">
                  <p class="text-[10px] sm:text-[11px] uppercase tracking-wide text-gray-400 font-medium truncate">${item.categoryLabel}</p>
                  <h3
                    onclick="openServiceDetail('${item.id}')"
                    class="text-[12px] sm:text-[13px] font-medium text-gray-800 hover:text-brand-primary leading-snug cursor-pointer break-words"
                  >
                    ${item.name}
                  </h3>
                </div>

                <!-- Giá & Giảm giá kiểu Flatsome -->
                <div class="space-y-2 pt-1">
                  <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5">
                    <span class="text-[11px] text-gray-400 line-through">${formatVND(item.oldPrice)}</span>
                    <span class="text-[13px] sm:text-sm font-bold text-brand-sale">${formatVND(item.price)}</span>
                  </div>

                  <div class="flex items-center gap-1.5">
                    <button
                      type="button"
                      onclick="addToCart('${item.id}')"
                      class="flex-1 py-1.5 px-2 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-[11px] font-semibold transition text-center whitespace-nowrap"
                    >
                      Chọn dịch vụ
                    </button>
                    <button
                      type="button"
                      onclick="openServiceDetail('${item.id}')"
                      aria-label="Xem chi tiết ${item.name}"
                      class="px-2 py-1.5 rounded-lg border border-gray-200 hover:border-brand-primary text-gray-600 hover:text-brand-primary text-[11px] transition shrink-0"
                    >
                      <i class="fa-regular fa-eye"></i>
                    </button>
                  </div>
                </div>
              </div>
            </article>
          `;
        })
        .join('');
    }

    function filterServices(cat) {
      currentCategory = cat;
      document.querySelectorAll('.cat-pill').forEach((btn) => {
        if (btn.dataset.cat === cat) {
          btn.classList.remove('bg-gray-100', 'text-gray-700');
          btn.classList.add('bg-brand-primary', 'text-white');
        } else {
          btn.classList.remove('bg-brand-primary', 'text-white');
          btn.classList.add('bg-gray-100', 'text-gray-700');
        }
      });
      renderServices();
    }

    function resetSearch() {
      currentSearch = '';
      currentCategory = 'all';
      document.getElementById('searchInput').value = '';
      filterServices('all');
    }

    /* Render tin tức trang chủ */
    function renderNews() {
      const grid = document.getElementById('newsGrid');
      grid.innerHTML = newsData
        .map((post) => {
          return `
            <article class="bg-white rounded-xl border border-gray-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
              <div class="relative aspect-[16/10] bg-gray-100 overflow-hidden cursor-pointer" onclick="openNewsDetail('${post.id}')">
                <img
                  src="https://lh3.googleusercontent.com/d/${post.driveId}=w800"
                  alt="${post.title}"
                  data-drive-id="${post.driveId}"
                  data-fallback-text="TIN TUC CHUYEN TRO"
                  onerror="handleDriveImageError(this)"
                  loading="lazy"
                  class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                />
              </div>
              <div class="p-4 flex-1 flex flex-col justify-between gap-2.5">
                <div class="space-y-1.5">
                  <p class="text-[11px] text-gray-400 font-medium"><i class="fa-regular fa-calendar mr-1"></i>${post.date}</p>
                  <h3 onclick="openNewsDetail('${post.id}')" class="text-sm font-bold text-gray-900 hover:text-brand-primary leading-snug cursor-pointer">
                    ${post.title}
                  </h3>
                  <p class="text-xs text-gray-600 leading-relaxed line-clamp-3">
                    ${post.excerpt}
                  </p>
                </div>
                <button
                  type="button"
                  onclick="openNewsDetail('${post.id}')"
                  class="self-start text-xs font-bold text-brand-primary hover:text-brand-accent transition"
                >
                  Đọc chi tiết <i class="fa-solid fa-arrow-right ml-1 text-[10px]"></i>
                </button>
              </div>
            </article>
          `;
        })
        .join('');
    }

    /* ------------------------------------------------------------
       5. BẢNG GIÁ TABS
       ------------------------------------------------------------ */
    function switchPriceTab(tabKey) {
      document.querySelectorAll('.price-panel').forEach((panel) => panel.classList.add('hidden'));
      document.getElementById('pricePanel-' + tabKey).classList.remove('hidden');

      document.querySelectorAll('.price-tab-btn').forEach((btn) => {
        btn.classList.remove('bg-brand-primary', 'text-white');
        btn.classList.add('bg-gray-100', 'text-gray-700');
      });

      const activeBtn = document.getElementById('priceTabBtn-' + tabKey);
      activeBtn.classList.remove('bg-gray-100', 'text-gray-700');
      activeBtn.classList.add('bg-brand-primary', 'text-white');
    }

    function preselectService(serviceName) {
      const selectEl = document.getElementById('serviceType');
      const noteEl = document.getElementById('quoteNote');
      let matched = false;
      for (let i = 0; i < selectEl.options.length; i++) {
        if (serviceName.toLowerCase().includes(selectEl.options[i].value.toLowerCase().slice(0, 12))) {
          selectEl.selectedIndex = i;
          matched = true;
          break;
        }
      }
      if (!matched) {
        noteEl.value = `Cần báo giá: ${serviceName}`;
      } else {
        noteEl.value = `Quan tâm dịch vụ: ${serviceName}`;
      }
      showToast(`Đã chọn "${serviceName}" vào form báo giá`);
    }

    /* ------------------------------------------------------------
       6. GIỎ DỊCH VỤ (CART DRAWER)
       ------------------------------------------------------------ */
    function addToCart(serviceId) {
      const item = servicesData.find((s) => s.id === serviceId);
      if (!item) return;

      const existing = cart.find((c) => c.id === serviceId);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ ...item, qty: 1 });
      }

      updateCartUI();
      showToast(`Đã thêm "${item.name}" vào giỏ dự toán`);
    }

    function removeFromCart(serviceId) {
      cart = cart.filter((c) => c.id !== serviceId);
      updateCartUI();
    }

    function updateCartUI() {
      const badge = document.getElementById('cartCountBadge');
      const listEl = document.getElementById('cartItemsList');
      const totalEl = document.getElementById('cartTotalPrice');

      const totalQty = cart.reduce((sum, i) => sum + i.qty, 0);
      const totalMoney = cart.reduce((sum, i) => sum + i.price * i.qty, 0);

      badge.textContent = totalQty;
      totalEl.textContent = formatVND(totalMoney);

      if (cart.length === 0) {
        listEl.innerHTML = `
          <div class="text-center py-10 text-gray-500 text-xs space-y-2">
            <i class="fa-solid fa-truck-fast text-3xl text-gray-300"></i>
            <p>Chưa có dịch vụ nào trong giỏ dự toán.</p>
          </div>
        `;
        return;
      }

      listEl.innerHTML = cart
        .map(
          (item) => `
          <div class="flex items-center gap-3 p-2.5 rounded-xl border border-gray-200 bg-white">
            <img
              src="https://lh3.googleusercontent.com/d/${item.driveId}=w200"
              alt="${item.name}"
              data-drive-id="${item.driveId}"
              data-fallback-text="DV"
              onerror="handleDriveImageError(this)"
              class="w-14 h-12 rounded-lg object-cover shrink-0"
            />
            <div class="flex-1 min-w-0">
              <p class="text-xs font-semibold text-gray-800 leading-snug">${item.name}</p>
              <p class="text-xs font-bold text-brand-sale mt-0.5">${formatVND(item.price)} × ${item.qty}</p>
            </div>
            <button
              type="button"
              onclick="removeFromCart('${item.id}')"
              aria-label="Xóa"
              class="w-7 h-7 rounded-full hover:bg-red-50 text-gray-400 hover:text-red-500 flex items-center justify-center shrink-0"
            >
              <i class="fa-solid fa-trash-can text-xs"></i>
            </button>
          </div>
        `
        )
        .join('');
    }

    function openCartDrawer() {
      document.getElementById('cartOverlay').classList.remove('hidden');
      document.getElementById('cartDrawer').classList.remove('translate-x-full');
    }

    function closeCartDrawer() {
      document.getElementById('cartOverlay').classList.add('hidden');
      document.getElementById('cartDrawer').classList.add('translate-x-full');
    }

    function checkoutFromCart() {
      if (cart.length === 0) {
        showToast('Vui lòng chọn ít nhất 1 dịch vụ trước khi gửi yêu cầu');
        return;
      }
      const summary = cart.map((i) => `${i.name} (SL: ${i.qty})`).join('; ');
      document.getElementById('quoteNote').value = `Các dịch vụ đã chọn trong giỏ: ${summary}`;
      closeCartDrawer();
      document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth' });
      showToast('Đã điền danh sách dịch vụ vào form báo giá!');
    }

    /* ------------------------------------------------------------
       7. MODAL CHI TIẾT DỊCH VỤ & TIN TỨC
       ------------------------------------------------------------ */
    function openServiceDetail(serviceId) {
      const item = servicesData.find((s) => s.id === serviceId);
      if (!item) return;

      document.getElementById('detailModalTitle').textContent = item.name;
      document.getElementById('detailModalBody').innerHTML = `
        <div class="relative aspect-[16/10] rounded-xl overflow-hidden bg-gray-100">
          <span class="flatsome-sale-badge">-${item.discount}%</span>
          <img
            src="https://lh3.googleusercontent.com/d/${item.driveId}=w1000"
            alt="${item.name}"
            data-drive-id="${item.driveId}"
            data-fallback-text="${item.categoryLabel}"
            onerror="handleDriveImageError(this)"
            class="w-full h-full object-cover"
          />
        </div>
        <div class="flex items-baseline gap-2.5 pt-1">
          <span class="text-sm text-gray-400 line-through">${formatVND(item.oldPrice)}</span>
          <span class="text-xl font-extrabold text-brand-sale">${formatVND(item.price)}</span>
        </div>
        <p class="leading-relaxed text-gray-700">${item.desc}</p>
        <div class="bg-blue-50 rounded-xl p-3 text-xs text-brand-dark space-y-1">
          <p><i class="fa-solid fa-check-circle text-brand-primary mr-1.5"></i>Có mặt nhanh sau 15 phút khu vực Đà Nẵng</p>
          <p><i class="fa-solid fa-check-circle text-brand-primary mr-1.5"></i>Hotline / Zalo hỗ trợ trực tiếp: <strong>0905.507.857</strong></p>
        </div>
        <div class="flex flex-wrap gap-2 pt-2">
          <button type="button" onclick="addToCart('${item.id}'); closeDetailModal();" class="flex-1 py-2.5 rounded-lg bg-brand-primary hover:bg-brand-dark text-white font-bold text-xs sm:text-sm transition">
            Thêm vào giỏ dịch vụ
          </button>
          <a href="tel:0905507857" class="flex-1 text-center py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white font-bold text-xs sm:text-sm transition">
            Gọi đặt xe ngay
          </a>
        </div>
      `;

      const modal = document.getElementById('detailModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function openNewsDetail(newsId) {
      const post = newsData.find((n) => n.id === newsId);
      if (!post) return;

      document.getElementById('detailModalTitle').textContent = post.title;
      document.getElementById('detailModalBody').innerHTML = `
        <p class="text-xs text-gray-400"><i class="fa-regular fa-calendar mr-1"></i>Đăng ngày ${post.date} • Xe Chuyển Trọ Đà Nẵng</p>
        <div class="aspect-[16/10] rounded-xl overflow-hidden bg-gray-100">
          <img
            src="https://lh3.googleusercontent.com/d/${post.driveId}=w1000"
            alt="${post.title}"
            data-drive-id="${post.driveId}"
            data-fallback-text="TIN TUC"
            onerror="handleDriveImageError(this)"
            class="w-full h-full object-cover"
          />
        </div>
        <p class="font-semibold text-gray-800 leading-relaxed">${post.excerpt}</p>
        <p class="leading-relaxed text-gray-700">${post.content}</p>
        <div class="pt-2 border-t border-gray-200 flex items-center justify-between gap-2">
          <span class="text-xs text-gray-600">Cần tư vấn chuyển trọ nhanh?</span>
          <a href="tel:0905507857" class="px-4 py-2 rounded-lg bg-brand-accent text-white text-xs font-bold hover:bg-brand-accentHover transition">
            Gọi 0905.507.857
          </a>
        </div>
      `;

      const modal = document.getElementById('detailModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeDetailModal() {
      const modal = document.getElementById('detailModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    /* ------------------------------------------------------------
       8. BANNER TỰ ĐỘNG TRƯỢT 3 GIÂY (CHUẨN MƯỢT MÀ + HỖ TRỢ VUỐT)
       ------------------------------------------------------------ */
    let currentSlide = 0;
    const totalSlides = 2;
    let bannerTimer = null;

    function updateBannerUI() {
      const track = document.getElementById('heroSlidesTrack');
      track.style.transform = `translateX(-${currentSlide * 50}%)`;

      for (let i = 0; i < totalSlides; i++) {
        const dot = document.getElementById('dot' + i);
        if (i === currentSlide) {
          dot.className = 'w-6 h-2 rounded-full bg-amber-400 transition-all';
        } else {
          dot.className = 'w-2.5 h-2 rounded-full bg-white/50 hover:bg-white transition-all';
        }
      }
    }

    function goToSlide(index) {
      currentSlide = (index + totalSlides) % totalSlides;
      updateBannerUI();
      restartBannerAutoplay();
    }

    function nextSlide() {
      currentSlide = (currentSlide + 1) % totalSlides;
      updateBannerUI();
    }

    function prevSlide() {
      currentSlide = (currentSlide - 1 + totalSlides) % totalSlides;
      updateBannerUI();
    }

    function restartBannerAutoplay() {
      clearInterval(bannerTimer);
      bannerTimer = setInterval(nextSlide, 3000);
    }

    /* ------------------------------------------------------------
       9. MOBILE DRAWER & KHỞI TẠO SỰ KIỆN
       ------------------------------------------------------------ */
    function openMobileMenu() {
      document.getElementById('mobileDrawerOverlay').classList.remove('hidden');
      document.getElementById('mobileDrawer').classList.remove('-translate-x-full');
    }

    function closeMobileMenu() {
      document.getElementById('mobileDrawerOverlay').classList.add('hidden');
      document.getElementById('mobileDrawer').classList.add('-translate-x-full');
    }

    document.addEventListener('DOMContentLoaded', () => {
      renderServices();
      renderNews();
      updateCartUI();
      restartBannerAutoplay();

      // Sự kiện Menu Mobile
      document.getElementById('mobileMenuBtn').addEventListener('click', openMobileMenu);
      document.getElementById('closeMobileMenuBtn').addEventListener('click', closeMobileMenu);
      document.getElementById('mobileDrawerOverlay').addEventListener('click', closeMobileMenu);

      // Sự kiện Giỏ dịch vụ
      document.getElementById('openCartBtn').addEventListener('click', openCartDrawer);
      document.getElementById('closeCartBtn').addEventListener('click', closeCartDrawer);
      document.getElementById('cartOverlay').addEventListener('click', closeCartDrawer);

      // Đóng Modal khi bấm nền ngoài
      document.getElementById('detailModal').addEventListener('click', (e) => {
        if (e.target.id === 'detailModal') closeDetailModal();
      });

      // Sự kiện Banner
      document.getElementById('bannerNextBtn').addEventListener('click', () => goToSlide(currentSlide + 1));
      document.getElementById('bannerPrevBtn').addEventListener('click', () => goToSlide(currentSlide - 1));

      const heroBanner = document.getElementById('heroBanner');
      heroBanner.addEventListener('mouseenter', () => clearInterval(bannerTimer));
      heroBanner.addEventListener('mouseleave', restartBannerAutoplay);

      // Hỗ trợ vuốt cảm ứng banner trên điện thoại
      let touchStartX = 0;
      heroBanner.addEventListener('touchstart', (e) => {
        touchStartX = e.changedTouches[0].screenX;
        clearInterval(bannerTimer);
      }, { passive: true });

      heroBanner.addEventListener('touchend', (e) => {
        const touchEndX = e.changedTouches[0].screenX;
        if (touchEndX - touchStartX > 40) {
          goToSlide(currentSlide - 1);
        } else if (touchStartX - touchEndX > 40) {
          goToSlide(currentSlide + 1);
        } else {
          restartBannerAutoplay();
        }
      }, { passive: true });

      // Tìm kiếm trên header
      document.getElementById('headerSearchForm').addEventListener('submit', (e) => {
        e.preventDefault();
        currentSearch = document.getElementById('searchInput').value;
        renderServices();
        document.getElementById('dich-vu').scrollIntoView({ behavior: 'smooth' });
      });

      document.getElementById('searchInput').addEventListener('input', (e) => {
        currentSearch = e.target.value;
        renderServices();
      });

      // Xử lý Form yêu cầu báo giá
      document.getElementById('quoteForm').addEventListener('submit', (e) => {
        e.preventDefault();
        const name = document.getElementById('customerName').value.trim();
        const phone = document.getElementById('customerPhone').value.trim();
        const service = document.getElementById('serviceType').value;

        showToast(`Cảm ơn ${name}! Chúng tôi đã nhận yêu cầu "${service}" và sẽ gọi số ${phone} ngay.`);
        e.target.reset();
      });
    });
  </script>
</body>
</html>
