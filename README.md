<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TPZOOMCAR - Premium Used Cars</title>
    
    <!-- Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="">
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&amp;display=swap" rel="stylesheet">
    
    <!-- Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <!-- ThreeJS: Essential for high-performance 3D 360 Car Cockpit Projection -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>

    <!-- Tailwind CSS with Apple Design Tokens -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        'apple-primary': '#0066cc',
                        'apple-primary-focus': '#0071e3',
                        'apple-primary-on-dark': '#2997ff',
                        'apple-ink': '#1d1d1f',
                        'apple-ink-muted-80': '#333333',
                        'apple-ink-muted-48': '#7a7a7a',
                        'apple-canvas': '#ffffff',
                        'apple-parchment': '#f5f5f7',
                        'apple-surface-pearl': '#fafafc',
                        'apple-tile-1': '#272729',
                        'apple-surface-black': '#000000',
                        'apple-hairline': '#e0e0e0',
                        'apple-divider': '#f0f0f0',
                        'apple-translucent': 'rgba(210, 210, 215, 0.64)'
                    },
                    fontFamily: {
                        'sf-display': ['-apple-system', 'BlinkMacSystemFont', 'SF Pro Display', 'Inter', 'sans-serif'],
                        'sf-text': ['-apple-system', 'BlinkMacSystemFont', 'SF Pro Text', 'Inter', 'sans-serif'],
                    },
                    fontSize: {
                        'hero': ['40px', { lineHeight: '1.1', letterSpacing: '-0.2px', fontWeight: '600' }],
                        'display-lg': ['36px', { lineHeight: '1.15', letterSpacing: '0', fontWeight: '600' }],
                        'display-md': ['30px', { lineHeight: '1.4', letterSpacing: '-0.3px', fontWeight: '600' }],
                        'lead': ['24px', { lineHeight: '1.14', letterSpacing: '0.15px', fontWeight: '400' }],
                        'tagline': ['19px', { lineHeight: '1.2', letterSpacing: '0.2px', fontWeight: '600' }],
                        'body-strong': ['16px', { lineHeight: '1.24', letterSpacing: '-0.3px', fontWeight: '600' }],
                        'body-apple': ['16px', { lineHeight: '1.45', letterSpacing: '-0.3px', fontWeight: '400' }],
                        'caption': ['14px', { lineHeight: '1.43', letterSpacing: '-0.2px', fontWeight: '400' }],
                        'fine-print': ['12px', { lineHeight: '1.0', letterSpacing: '-0.1px', fontWeight: '400' }],
                    },
                    dropShadow: {
                        'product': '3px 5px 30px rgba(0, 0, 0, 0.15)',
                    }
                }
            }
        }
    </script>
    
    <!-- CSS Styles -->
    <style>
        body {
            background-color: #f5f5f7;
            color: #1d1d1f;
            -webkit-font-smoothing: antialiased;
        }
        
        /* Interactive scaling active states */
        .btn-active:active { transform: scale(0.96); transition: transform 0.1s ease; }
        .btn-focus:focus { outline: 2px solid #0071e3; outline-offset: 2px; }
        
        /* Backdrop frosted glass blur specs */
        .glass-nav {
            background-color: rgba(255, 255, 255, 0.85);
            backdrop-filter: saturate(180%) blur(20px);
            -webkit-backdrop-filter: saturate(180%) blur(20px);
        }
        .glass-chip {
            background-color: rgba(255, 255, 255, 0.7);
            backdrop-filter: blur(10px);
            -webkit-backdrop-filter: blur(10px);
        }

        .no-scrollbar::-webkit-scrollbar { display: none; }
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
        
        .fade-in { animation: fadeIn 0.4s cubic-bezier(0.25, 1, 0.5, 1) forwards; }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }

        /* Atheros Flex Gallery Style & Key Animations - Made brighter and product-first */
        .ath-gallery-container {
            display: flex;
            gap: 16px;
            width: 100%;
            height: 480px;
            transition: all 0.6s cubic-bezier(0.25, 1, 0.5, 1);
        }

        .ath-gallery-item {
            position: relative;
            flex: 1;
            height: 100%;
            border-radius: 20px;
            overflow: hidden;
            cursor: pointer;
            transition: flex 0.6s cubic-bezier(0.25, 1, 0.5, 1), transform 0.3s ease, height 0.6s cubic-bezier(0.25, 1, 0.5, 1);
            background-color: #fafafc; /* Light Pearl background instead of Dark Ink */
            border: 1px solid #e0e0e0;
        }

        .ath-gallery-item.active {
            flex: 3.5;
            cursor: default;
        }

        .ath-gallery-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.6s cubic-bezier(0.25, 1, 0.5, 1);
            opacity: 0.95; /* Increased opacity to show vivid product details */
        }

        .ath-gallery-item.active img {
            opacity: 1.0;
        }

        .ath-gallery-item:hover img {
            transform: scale(1.02);
        }

        /* Fully updated gallery content layout */
        .ath-gallery-content {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            padding: 24px;
            background: linear-gradient(to top, rgba(0, 0, 0, 0.1) 0%, transparent 50%);
            color: #1d1d1f;
            transition: opacity 0.4s ease, transform 0.6s cubic-bezier(0.25, 1, 0.5, 1);
            display: flex;
            flex-direction: column;
            justify-content: flex-end;
            height: 100%;
            z-index: 2;
        }

        .ath-title-vertical {
            writing-mode: vertical-rl;
            text-orientation: mixed;
            transform: rotate(180deg);
            white-space: nowrap;
            letter-spacing: 2px;
            font-weight: 600;
            font-size: 16px;
            opacity: 0.9;
            transition: opacity 0.3s ease;
            color: #1d1d1f;
            background: rgba(255, 255, 255, 0.9);
            padding: 12px 6px;
            border-radius: 9999px;
            border: 1px solid rgba(0, 0, 0, 0.08);
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.03);
        }

        .ath-gallery-item.active .ath-title-vertical {
            display: none;
        }

        .ath-gallery-item:not(.active) .ath-active-content {
            display: none;
            opacity: 0;
        }

        .ath-gallery-item.active .ath-active-content {
            display: flex;
            opacity: 1;
            animation: fadeIn 0.4s cubic-bezier(0.25, 1, 0.5, 1) forwards;
        }

        /* Responsive portrait layout override on phones - vertical elegant stack with expand and shrink and 4:5 Aspect */
        @media (max-width: 768px) {
            .ath-gallery-container {
                flex-direction: column;
                height: auto;
                gap: 12px;
            }
            .ath-gallery-item {
                width: 100%;
                height: 55px; /* High-compression state for unselected categories on mobile */
                flex: none !important;
                border-radius: 12px;
                transition: height 0.5s cubic-bezier(0.25, 1, 0.5, 1);
            }
            .ath-gallery-item.active {
                height: auto;
                aspect-ratio: 4 / 5; /* Exact 4:5 True Proportion for Product Detail View on Mobile */
                flex: none !important;
            }
            .ath-title-vertical {
                writing-mode: horizontal-tb;
                transform: none;
                font-size: 13px;
                letter-spacing: 0.5px;
                opacity: 0.95;
                display: block !important;
                position: absolute;
                top: 14px;
                left: 14px;
                background: rgba(255, 255, 255, 0.9);
                backdrop-filter: blur(4px);
                border: 1px solid rgba(0, 0, 0, 0.08);
                color: #1d1d1f;
                padding: 4px 12px;
                border-radius: 9999px;
                z-index: 5;
            }
            .ath-gallery-item.active .ath-title-vertical {
                display: none !important;
            }
            .ath-gallery-content {
                padding: 16px;
                background: transparent;
            }
            .ath-gallery-item.active .ath-active-content {
                flex-direction: column;
                align-items: flex-start;
                justify-content: flex-end;
                width: 100%;
                display: flex;
            }
        }

        #viewer360 canvas {
            display: block;
            width: 100%;
            height: 100%;
        }
    </style>
</head>
<body class="font-sf-text selection:bg-apple-primary selection:text-white">

    <!-- Global Nav (Dark, ultra-thin with mobile language switcher) -->
    <nav class="bg-apple-surface-black text-white h-[44px] w-full flex items-center justify-between px-4 lg:px-24 text-[12px] tracking-[-0.12px] fixed top-0 z-50">
        
        <!-- Mobile Navigation Brand, Translation & Toggle -->
        <div class="md:hidden flex items-center justify-between w-full">
            <div class="flex items-center gap-2 cursor-pointer" onclick="navigateToPage('home')">
                <i class="fa-solid fa-car text-apple-primary-on-dark text-lg"></i>
                <span class="font-semibold text-[13px] tracking-tight">TPZOOMCAR</span>
            </div>
            
            <div class="flex items-center gap-1.5">
                <!-- Mobile Language Switcher Icon Button -->
                <button onclick="toggleLang()" class="text-white hover:text-apple-primary-on-dark flex items-center gap-1 text-[12px] font-semibold bg-apple-tile-1 px-3 py-1.5 rounded-full btn-active transition-colors mr-1">
                    <i class="fa-solid fa-globe text-xs"></i>
                    <span id="mobileNavLangText">TH</span>
                </button>
                <button onclick="toggleMobileMenu()" class="w-10 h-10 flex items-center justify-center text-white outline-none btn-active" aria-label="Toggle menu">
                    <i id="hamburgerIcon" class="fa-solid fa-bars text-lg"></i>
                </button>
            </div>
        </div>

        <!-- Desktop Navigation Brand Icon -->
        <div class="hidden md:flex items-center gap-6 opacity-80 hover:opacity-100 transition-opacity cursor-pointer" onclick="navigateToPage('home')">
            <i class="fa-solid fa-car text-lg"></i>
        </div>

        <div class="hidden md:flex items-center gap-8 opacity-80" id="global-nav-links">
            <a href="javascript:void(0)" onclick="navigateToPage('home')" class="hover:opacity-100 transition-opacity nav-tab-link active-nav text-apple-primary font-semibold" data-page-target="home" data-i18n="nav_home">Home</a>
            <a href="javascript:void(0)" onclick="navigateToPage('products')" class="hover:opacity-100 transition-opacity nav-tab-link text-white" data-page-target="products" data-i18n="nav_products">Products</a>
            <a href="javascript:void(0)" onclick="handleNavCompare()" class="hover:opacity-100 transition-opacity nav-tab-link text-white" data-i18n="nav_compare_page">Compare</a>
            <a href="javascript:void(0)" onclick="navigateToPage('finance')" class="hover:opacity-100 transition-opacity nav-tab-link text-white" data-page-target="finance" data-i18n="nav_finance">Finance</a>
            <a href="javascript:void(0)" onclick="navigateToPage('valuation')" class="hover:opacity-100 transition-opacity nav-tab-link text-white" data-page-target="valuation" data-i18n="nav_valuation">Valuation</a>
            <a href="javascript:void(0)" onclick="navigateToPage('contact')" class="hover:opacity-100 transition-opacity nav-tab-link text-white" data-page-target="contact" data-i18n="nav_contact">Contact</a>
        </div>
        <div class="hidden md:flex items-center gap-6 opacity-80">
            <button onclick="toggleLang()" id="langBtn" class="hover:text-apple-primary-on-dark transition-colors font-semibold">TH</button>
            <i class="fa-solid fa-magnifying-glass hover:opacity-100 transition-opacity cursor-pointer" onclick="navigateToPage('products')"></i>
            <i class="fa-solid fa-user hover:opacity-100 transition-opacity cursor-pointer"></i>
        </div>
    </nav>

    <!-- Mobile Fullscreen Menu Drawer showing all pages clearly -->
    <div id="mobileMenu" class="fixed inset-0 bg-apple-surface-black text-white z-45 pt-[60px] px-8 flex flex-col gap-6 transition-all duration-300 transform translate-x-full md:hidden">
        <div class="flex flex-col gap-6 text-[24px] font-sf-display tracking-tight mt-10">
            <a href="javascript:void(0)" onclick="navigateToMobilePage('home')" class="hover:text-apple-primary-on-dark border-b border-apple-tile-1 pb-3" data-i18n="nav_home">Home</a>
            <a href="javascript:void(0)" onclick="navigateToMobilePage('products')" class="hover:text-apple-primary-on-dark border-b border-apple-tile-1 pb-3" data-i18n="nav_products">Products</a>
            <a href="javascript:void(0)" onclick="handleMobileCompare()" class="hover:text-apple-primary-on-dark border-b border-apple-tile-1 pb-3" data-i18n="nav_compare_page">Compare</a>
            <a href="javascript:void(0)" onclick="navigateToMobilePage('finance')" class="hover:text-apple-primary-on-dark border-b border-apple-tile-1 pb-3" data-i18n="nav_finance">Finance</a>
            <a href="javascript:void(0)" onclick="navigateToMobilePage('valuation')" class="hover:text-apple-primary-on-dark border-b border-apple-tile-1 pb-3" data-i18n="nav_valuation">Valuation</a>
            <a href="javascript:void(0)" onclick="navigateToMobilePage('contact')" class="hover:text-apple-primary-on-dark pb-3" data-i18n="nav_contact">Contact</a>
        </div>
        <div class="mt-auto mb-10 flex justify-between items-center pt-6 border-t border-apple-tile-1">
            <button onclick="toggleLang(); toggleMobileMenu();" id="mobileLangBtn" class="bg-apple-tile-1 text-white py-2 px-6 rounded-full text-caption">EN / TH</button>
            <div class="flex gap-4 text-lg text-apple-ink-muted-48">
                <i class="fa-solid fa-magnifying-glass" onclick="navigateToMobilePage('products')"></i>
                <i class="fa-solid fa-user"></i>
            </div>
        </div>
    </div>

    <!-- Sub Nav (Frosted Glass) -->
    <div class="glass-nav h-[52px] w-full flex items-center justify-between px-4 lg:px-24 fixed top-[44px] z-40 border-b border-apple-divider">
        <div class="text-tagline font-sf-display tracking-tight flex items-center gap-2">
            <span>TPZOOMCAR</span>
            <span class="text-caption bg-apple-primary/10 text-apple-primary px-2.5 py-0.5 rounded-full font-normal">Premium</span>
        </div>
        <div class="flex items-center gap-4 text-caption">
            <span class="hidden md:inline text-apple-ink opacity-80 cursor-pointer" onclick="navigateToPage('home')" data-i18n="subnav_overview">Overview</span>
            <button onclick="navigateToPage('products')" class="bg-apple-primary text-white px-[16px] py-[6px] rounded-full text-caption btn-active btn-focus font-sf-text" data-i18n="btn_test_drive">Book Test Drive</button>
        </div>
    </div>

    <!-- Simulated SPA Views Pinned Under Sticky Header -->
    <main class="pt-[96px] min-h-screen flex flex-col justify-between">
        
        <!-- ================= PAGE 1: HOME VIEW ================= -->
        <div id="view-home" class="page-view fade-in">

            <!-- Hero Section -->
            <section class="bg-apple-canvas pt-12 pb-8 flex flex-col items-center text-center overflow-hidden">
                <h1 class="text-3xl md:text-[48px] font-sf-display text-apple-ink font-semibold tracking-tight leading-[1.1] mb-2" data-i18n="hero_title">TPZOOMCAR Pro.</h1>
                <p class="text-base md:text-[20px] text-apple-ink-muted-80 max-w-[600px] mb-6 leading-relaxed" data-i18n="hero_sub">Titanium condition. Unbelievable price</p>
                
                <div class="flex gap-3.5 mb-2">
                    <button onclick="navigateToPage('products')" class="bg-apple-primary text-white px-[20px] py-[9px] rounded-full text-caption btn-active btn-focus font-semibold" data-i18n="btn_view_inv">View Inventory</button>
                    <button onclick="openWarrantyInfo()" class="bg-transparent text-apple-primary border border-apple-primary px-[20px] py-[9px] rounded-full text-caption btn-active btn-focus hover:bg-apple-primary hover:bg-opacity-5 transition-colors">
                        <span data-i18n="btn_learn_more">Learn more</span> <i class="fa-solid fa-chevron-right text-xs ml-1"></i>
                    </button>
                </div>
            </section>

            <!-- LATEST 5 PRODUCTS SLIDER SHOWCASE -->
            <section class="bg-apple-canvas pb-16 pt-2 px-4 lg:px-24 overflow-hidden">
                <div class="max-w-[1440px] mx-auto">
                    <div class="flex justify-between items-end mb-6">
                        <div>
                            <span class="text-apple-primary font-semibold uppercase tracking-wider text-[11px] block mb-1" data-i18n="latest_arrivals_tag">JUST ARRIVED</span>
                            <h2 class="text-display-md text-apple-ink font-sf-display tracking-tight leading-tight" data-i18n="latest_arrivals_title">Explore Latest Listings</h2>
                        </div>
                        <div class="flex gap-2">
                            <button onclick="scrollLatestCars(-1)" class="w-10 h-10 rounded-full border border-apple-hairline flex items-center justify-center text-apple-ink hover:bg-apple-parchment transition-colors btn-active" aria-label="Previous listings">
                                <i class="fa-solid fa-chevron-left text-sm"></i>
                            </button>
                            <button onclick="scrollLatestCars(1)" class="w-10 h-10 rounded-full border border-apple-hairline flex items-center justify-center text-apple-ink hover:bg-apple-parchment transition-colors btn-active" aria-label="Next listings">
                                <i class="fa-solid fa-chevron-right text-sm"></i>
                            </button>
                        </div>
                    </div>

                    <!-- Side scroll list of latest 5 cars -->
                    <div id="latestCarsSlider" class="flex gap-6 overflow-x-auto snap-x snap-mandatory no-scrollbar pb-6 scroll-smooth">
                        <!-- Car Cards injected here dynamically -->
                    </div>
                </div>
            </section>

            <!-- LUXURY VEHICLE GALLERY (Atheros-style Flex-Grow Gallery with premium dynamic responsive banners) -->
            <section class="bg-apple-canvas pt-4 pb-12 px-4 lg:px-24">
                <div class="max-w-[1440px] mx-auto">
                    <!-- Gallery Header -->
                    <div class="flex justify-between items-end mb-8">
                        <div>
                            <span class="text-apple-primary font-semibold uppercase tracking-wider text-[11px] block mb-1" data-i18n="gallery_top_tag">CURATED COLLECTIONS</span>
                            <h2 class="text-display-md text-apple-ink font-sf-display tracking-tight leading-tight" data-i18n="gallery_top_title">Browse by Luxury Category</h2>
                        </div>
                        <!-- Slider controls -->
                        <div class="flex gap-2">
                            <button onclick="navigateGallery(-1)" class="w-10 h-10 rounded-full border border-apple-hairline flex items-center justify-center text-apple-ink hover:bg-apple-parchment transition-colors btn-active" aria-label="Previous category">
                                <i class="fa-solid fa-chevron-left text-sm"></i>
                            </button>
                            <button onclick="navigateGallery(1)" class="w-10 h-10 rounded-full border border-apple-hairline flex items-center justify-center text-apple-ink hover:bg-apple-parchment transition-colors btn-active" aria-label="Next category">
                                <i class="fa-solid fa-chevron-right text-sm"></i>
                            </button>
                        </div>
                    </div>

                    <!-- Flex Expanding Gallery Container -->
                    <div class="ath-gallery-container" id="athFlexGallery"></div>

                    <!-- Dots position indicator -->
                    <div class="flex justify-center gap-2 mt-4" id="athGalleryDots"></div>
                </div>
            </section>

            <!-- Quick Access Editorial Tiles -->
            <section class="bg-apple-parchment py-16 px-4 lg:px-24 overflow-hidden">
                <div class="max-w-[1440px] mx-auto">
                    <div class="flex justify-between items-end mb-8">
                        <div>
                            <span class="text-apple-primary font-semibold uppercase tracking-wider text-[11px] block mb-1" data-i18n="quick_services_tag">PREMIUM ECOSYSTEM</span>
                            <h2 class="text-display-md text-apple-ink font-sf-display tracking-tight leading-tight" data-i18n="quick_services_title">Explore Our Utilities</h2>
                        </div>
                        <!-- Scroll controls -->
                        <div class="flex gap-2">
                            <button onclick="scrollEditorial(-1)" class="w-10 h-10 rounded-full border border-apple-hairline flex items-center justify-center text-apple-ink hover:bg-apple-canvas transition-colors btn-active" aria-label="Previous service">
                                <i class="fa-solid fa-chevron-left text-sm"></i>
                            </button>
                            <button onclick="scrollEditorial(1)" class="w-10 h-10 rounded-full border border-apple-hairline flex items-center justify-center text-apple-ink hover:bg-apple-canvas transition-colors btn-active" aria-label="Next service">
                                <i class="fa-solid fa-chevron-right text-sm"></i>
                            </button>
                        </div>
                    </div>

                    <!-- Slide container -->
                    <div id="editorialScroll" class="flex gap-6 overflow-x-auto snap-x snap-mandatory no-scrollbar pb-6 scroll-smooth">
                        
                        <!-- CARD 1: Products Promotion -->
                        <div class="snap-start shrink-0 w-[85vw] md:w-[450px] lg:w-[500px] bg-apple-canvas rounded-[24px] p-8 md:p-12 border border-apple-hairline flex flex-col justify-between h-[450px] relative overflow-hidden group">
                            <div>
                                <h3 class="text-tagline text-apple-primary font-semibold mb-2" data-i18n="filter_title">Find your next car.</h3>
                                <h4 class="text-display-lg text-apple-ink font-sf-display tracking-tight leading-tight mb-4">Curated Collection. <br>Exquisite Quality.</h4>
                            </div>
                            <i class="fa-solid fa-car-side absolute bottom-8 right-8 text-8xl text-apple-ink/5 group-hover:translate-x-[-10px] transition-transform duration-500"></i>
                            <div class="mt-auto z-10">
                                <button onclick="navigateToPage('products')" class="bg-apple-ink text-white px-6 py-2.5 rounded-full text-caption btn-active">
                                    <span data-i18n="btn_view_inv">View Inventory</span>
                                </button>
                            </div>
                        </div>

                        <!-- CARD 2: Finance Calculator (Charcoal Canvas - Dark Mode) -->
                        <div class="snap-start shrink-0 w-[85vw] md:w-[450px] lg:w-[500px] bg-apple-tile-1 text-white rounded-[24px] p-8 md:p-12 flex flex-col justify-between h-[450px] relative overflow-hidden group">
                            <div>
                                <h3 class="text-tagline text-apple-primary-on-dark font-semibold mb-2" data-i18n="fin_sec_title">Estimated Finance Calculator</h3>
                                <h4 class="text-display-lg text-white font-sf-display tracking-tight leading-tight mb-4">Smart Financing. <br>Flexible Installments.</h4>
                            </div>
                            <i class="fa-solid fa-calculator absolute bottom-8 right-8 text-8xl text-white/5 group-hover:rotate-12 transition-transform duration-500"></i>
                            <div class="mt-auto">
                                <button onclick="navigateToPage('finance')" class="bg-apple-primary text-white px-6 py-2.5 rounded-full text-caption btn-active btn-focus">
                                    <span data-i18n="nav_finance">Finance</span>
                                </button>
                            </div>
                        </div>

                        <!-- CARD 3: Valuation/Trade-in Promotion -->
                        <div class="snap-start shrink-0 w-[85vw] md:w-[450px] lg:w-[500px] bg-apple-canvas rounded-[24px] p-8 md:p-12 border border-apple-hairline flex flex-col justify-between h-[450px] relative overflow-hidden group">
                            <div>
                                <h3 class="text-tagline text-apple-primary font-semibold mb-2" data-i18n="tradein_form_title">Trade-In Valuation</h3>
                                <h4 class="text-display-lg text-apple-ink font-sf-display tracking-tight leading-tight mb-4">Upgrade Seamlessly. <br>Top Market Values.</h4>
                            </div>
                            <i class="fa-solid fa-hand-holding-dollar absolute bottom-8 right-8 text-8xl text-apple-ink/5 group-hover:translate-y-[-10px] transition-transform duration-500"></i>
                            <div class="mt-auto z-10">
                                <button onclick="navigateToPage('valuation')" class="bg-apple-ink text-white px-6 py-2.5 rounded-full text-caption btn-active">
                                    <span data-i18n="btn_get_estimate">Get Trade-in Estimate</span>
                                </button>
                            </div>
                        </div>

                        <!-- CARD 4: Contact/Aftersales Promotion (Charcoal Canvas - Dark Mode) -->
                        <div class="snap-start shrink-0 w-[85vw] md:w-[450px] lg:w-[500px] bg-apple-tile-1 text-white rounded-[24px] p-8 md:p-12 flex flex-col justify-between h-[450px] relative overflow-hidden group">
                            <div>
                                <h3 class="text-tagline text-apple-primary-on-dark font-semibold mb-2" data-i18n="contact_card_title">Premium After-Sales</h3>
                                <h4 class="text-display-lg text-white font-sf-display tracking-tight leading-tight mb-4">Exceptional Service. <br>24/7 Roadside Assistance.</h4>
                            </div>
                            <i class="fa-solid fa-screwdriver-wrench absolute bottom-8 right-8 text-8xl text-white/5 group-hover:rotate-[-12deg] transition-transform duration-500"></i>
                            <div class="mt-auto">
                                <button onclick="navigateToPage('contact')" class="bg-apple-primary text-white px-6 py-2.5 rounded-full text-caption btn-active btn-focus">
                                    <span data-i18n="nav_contact">Contact</span>
                                </button>
                            </div>
                        </div>

                    </div>
                </div>
            </section>
        </div>

        <!-- ================= PAGE 2: PRODUCTS VIEW ================= -->
        <div id="view-products" class="page-view fade-in hidden">
            <!-- Search & Filter Section -->
            <section id="inventory" class="bg-apple-parchment py-[60px] px-4 lg:px-24 border-b border-apple-divider">
                <div class="max-w-[1440px] mx-auto flex flex-col md:flex-row gap-4 items-center justify-between">
                    <div>
                        <h2 class="text-display-md font-sf-display text-apple-ink" data-i18n="filter_title">Find your next car</h2>
                        <p class="text-caption text-apple-ink-muted-48 mt-1">Explore our titanium grade inspected collection of luxury pre-owned cars.</p>
                    </div>
                    
                    <div class="relative w-full md:w-[400px]">
                        <i class="fa-solid fa-magnifying-glass absolute left-5 top-1/2 transform -translate-y-1/2 text-apple-ink-muted-48"></i>
                        <input type="text" id="searchInput" placeholder="Search models, brands..." class="w-full h-[44px] bg-apple-canvas rounded-full pl-12 pr-5 text-body-apple text-apple-ink border border-apple-hairline focus:outline-none btn-focus transition-all" onkeyup="filterCars()">
                    </div>
                </div>

                <div class="max-w-[1440px] mx-auto mt-6 flex gap-3 overflow-x-auto no-scrollbar pb-2" id="filterChips">
                    <button onclick="setFilter('All')" class="filter-chip active bg-apple-ink text-white px-4 py-2 rounded-full text-caption whitespace-nowrap btn-active" data-i18n="filter_all">All Models</button>
                    <button onclick="setFilter('Sedan')" class="filter-chip bg-apple-canvas text-apple-ink border border-apple-hairline px-4 py-2 rounded-full text-caption whitespace-nowrap btn-active" data-i18n="filter_sedan">Sedan</button>
                    <button onclick="setFilter('Hatchback')" class="filter-chip bg-apple-canvas text-apple-ink border border-apple-hairline px-4 py-2 rounded-full text-caption whitespace-nowrap btn-active" data-i18n="filter_hatch">Hatchback</button>
                    <button onclick="setFilter('SUV')" class="filter-chip bg-apple-canvas text-apple-ink border border-apple-hairline px-4 py-2 rounded-full text-caption whitespace-nowrap btn-active" data-i18n="filter_suv">SUV</button>
                    <button onclick="setFilter('Electric')" class="filter-chip bg-apple-canvas text-apple-ink border border-apple-hairline px-4 py-2 rounded-full text-caption whitespace-nowrap btn-active" data-i18n="filter_ev">Electric</button>
                    <button onclick="setFilter('Van')" class="filter-chip bg-apple-canvas text-apple-ink border border-apple-hairline px-4 py-2 rounded-full text-caption whitespace-nowrap btn-active" data-i18n="filter_van">Van</button>
                    <button onclick="setFilter('Pickup')" class="filter-chip bg-apple-canvas text-apple-ink border border-apple-hairline px-4 py-2 rounded-full text-caption whitespace-nowrap btn-active" data-i18n="filter_pickup">Pickup</button>
                </div>
            </section>

            <!-- Product Grid -->
            <section class="bg-apple-canvas py-[80px] px-4 lg:px-24">
                <div class="max-w-[1440px] mx-auto grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6" id="carGrid"></div>
            </section>
        </div>

        <!-- ================= PAGE 3: FINANCE VIEW ================= -->
        <div id="view-finance" class="page-view fade-in hidden">
            <section id="finance" class="bg-apple-parchment py-[80px] px-4 lg:px-24">
                <div class="max-w-[850px] mx-auto">
                    <div class="text-center mb-12">
                        <h2 class="text-display-md font-sf-display text-apple-ink mb-3" data-i18n="fin_sec_title">Estimated Finance Calculator</h2>
                        <p class="text-body-apple text-apple-ink-muted-80 max-w-[550px] mx-auto" data-i18n="fin_sec_sub">Plan your purchase with our transparent financing tools. Adjust parameters to find a monthly payment that fits your lifestyle.</p>
                    </div>

                    <div class="bg-apple-canvas rounded-[24px] p-6 md:p-10 shadow-[0_10px_40px_rgba(0,0,0,0.04)] border border-apple-hairline">
                        
                        <!-- Custom Select Car Dropdown -->
                        <div class="mb-8 relative">
                            <label class="block text-body-strong font-semibold text-apple-ink mb-3">
                                <span class="block mb-1" data-i18n="form_lbl_brand">Car Brand &amp; Model</span>
                                <span class="text-caption font-normal text-apple-ink-muted-48">(Select a car to calculate the finance plan)</span>
                            </label>
                            
                            <div class="bg-apple-parchment p-4 rounded-[18px] flex items-center gap-4 cursor-pointer hover:bg-apple-divider transition-all border border-apple-hairline" id="customCarSelectBtn" onclick="toggleCustomCarDropdown(event)">
                                <img id="selectedCarImg" src="https://images.unsplash.com/photo-1605816988069-b11383b50719?q=80&amp;w=600&amp;auto=format&amp;fit=crop" class="w-16 h-16 sm:w-20 sm:h-20 object-cover rounded-lg bg-white" alt="Selected Car" onerror="this.src='https://images.unsplash.com/photo-1617788138017-80ad40651399?q=80&w=1200&auto=format&fit=crop'">
                                <div class="text-left flex-1 min-w-0">
                                    <h4 id="selectedCarName" class="text-body-strong font-semibold text-apple-ink truncate">Honda Civic e:HEV RS</h4>
                                    <p id="selectedCarMeta" class="text-caption text-apple-ink-muted-48 mt-0.5">2023 | 15,000 km</p>
                                    <p id="selectedCarPriceVal" class="text-body-strong text-apple-primary font-semibold mt-1">฿1,150,000</p>
                                </div>
                                <i class="fa-solid fa-chevron-down text-apple-ink-muted-48 text-sm mr-2"></i>
                            </div>

                            <!-- Floating Options overlay list of all cars -->
                            <div id="customCarDropdownList" class="hidden absolute left-0 right-0 mt-2 bg-white rounded-[18px] border border-apple-hairline shadow-2xl max-h-[350px] overflow-y-auto z-40 p-2 space-y-1">
                                <!-- Generated list through JavaScript dynamically -->
                            </div>
                        </div>

                        <!-- Bank Selection Section -->
                        <div class="mb-8">
                            <label class="block text-body-strong font-semibold text-apple-ink mb-3" data-i18n="select_bank_label">Select Partner Bank</label>
                            <div class="grid grid-cols-2 md:grid-cols-4 gap-3" id="bankPartnersGrid">
                                <!-- Bank Option cards injected here with accurate interest rates -->
                            </div>
                        </div>

                        <!-- Selected Car Status Banner -->
                        <div class="mb-8 p-4 bg-apple-surface-pearl border border-apple-divider rounded-[12px] flex items-center justify-between">
                            <div>
                                <span class="text-xs text-apple-ink-muted-48 uppercase block" data-i18n="selected_car_price_title">Selected Car Price</span>
                                <span id="selectedCarPriceLabel" class="text-lead font-bold text-apple-ink">฿0</span>
                            </div>
                            <div class="text-right">
                                <span class="text-xs text-apple-ink-muted-48 uppercase block" id="bankNameTitle">Krungsri Auto Rate</span>
                                <span id="selectedBankRateLabel" class="text-body-strong text-green-700 font-semibold">2.59% Flat Rate</span>
                            </div>
                        </div>

                        <!-- Down Payment Slider -->
                        <div class="mb-8">
                            <div class="flex justify-between items-end mb-3">
                                <label class="text-body-strong font-semibold text-apple-ink" data-i18n="fin_sec_down">Down Payment</label>
                                <span id="stdDownDisplay" class="text-lead font-sf-display text-apple-primary font-semibold">20%</span>
                            </div>
                            <input type="range" id="stdFinanceDown" min="0" max="50" step="5" value="20" class="w-full accent-apple-primary h-2 bg-apple-divider rounded-lg appearance-none cursor-pointer" oninput="calcStdFinance()">
                            <div class="flex justify-between text-caption text-apple-ink-muted-48 mt-2">
                                <span>0%</span>
                                <span>50%</span>
                            </div>
                        </div>

                        <!-- Term selection -->
                        <div class="mb-10">
                            <label class="block text-body-strong font-semibold text-apple-ink mb-4" data-i18n="fin_sec_term">Loan Term</label>
                            <div class="grid grid-cols-3 gap-3">
                                <button onclick="setStdTerm(48)" id="stdBtn48" class="py-3 rounded-[12px] border border-apple-primary bg-apple-primary text-white text-body-strong transition-colors btn-active">48 <span class="text-xs font-normal" data-i18n="fin_mo">mo.</span></button>
                                <button onclick="setStdTerm(60)" id="stdBtn60" class="py-3 rounded-[12px] border border-apple-hairline bg-apple-canvas text-apple-ink hover:bg-apple-surface-pearl text-body-strong transition-colors btn-active">60 <span class="text-xs font-normal" data-i18n="fin_mo">mo.</span></button>
                                <button onclick="setStdTerm(72)" id="stdBtn72" class="py-3 rounded-[12px] border border-apple-hairline bg-apple-canvas text-apple-ink hover:bg-apple-surface-pearl text-body-strong transition-colors btn-active">72 <span class="text-xs font-normal" data-i18n="fin_mo">mo.</span></button>
                            </div>
                        </div>

                        <!-- Estimated Output Card -->
                        <div class="bg-apple-surface-pearl rounded-[16px] p-6 flex flex-col md:flex-row justify-between items-center border border-apple-hairline">
                            <div class="text-center md:text-left mb-4 md:mb-0">
                                <div class="text-caption text-apple-ink-muted-80 font-semibold uppercase tracking-wider mb-1" data-i18n="fin_sec_est">Estimated Monthly Payment</div>
                                <div class="text-xs text-apple-ink-muted-48">*<span data-i18n="fin_sec_note">Based on flat interest rate</span></div>
                            </div>
                            <div class="text-display-md text-apple-ink font-sf-display font-bold" id="stdMonthlyPayment">฿0 /mo</div>
                        </div>

                        <div class="mt-8 flex justify-center">
                            <button onclick="openBookingFromFinance()" class="bg-apple-ink text-white px-8 py-3.5 rounded-full text-caption font-semibold btn-active flex items-center gap-2 shadow-md">
                                <i class="fa-solid fa-credit-card"></i> <span data-i18n="btn_book">Reserve &amp; Book Now (฿5,000)</span>
                            </button>
                        </div>
                    </div>

                    <!-- Documents for Financing Dark Card -->
                    <div class="bg-apple-surface-black text-white rounded-[24px] p-8 md:p-10 border border-apple-tile-1 text-left mt-10 shadow-xl">
                        <span class="text-[10px] font-bold text-apple-ink-muted-48 tracking-widest uppercase block mb-3" id="docUpdateDate">UPDATE 13/7/2026</span>
                        <p class="text-xs text-apple-hairline/80 mb-8 leading-relaxed" data-i18n="doc_disclosure">Please note that the calculations shown are preliminary. The final decision and approval of the loan amount must be based on thorough review by the relevant bank or financial institution.</p>
                        
                        <h3 class="text-tagline md:text-lead font-bold font-sf-display mb-6" data-i18n="doc_title">Documents for Financing</h3>
                        
                        <ul class="space-y-4 text-caption border-t border-apple-tile-1 pt-6">
                            <li class="flex items-start gap-4 border-b border-apple-tile-1/40 pb-4">
                                <span class="w-6 h-6 rounded-full bg-white text-apple-surface-black flex items-center justify-center font-bold shrink-0 text-xs">1</span>
                                <span class="text-body-apple font-light text-apple-hairline" data-i18n="doc_item_1">Original ID card</span>
                            </li>
                            <li class="flex items-start gap-4 border-b border-apple-tile-1/40 pb-4">
                                <span class="w-6 h-6 rounded-full bg-white text-apple-surface-black flex items-center justify-center font-bold shrink-0 text-xs">2</span>
                                <span class="text-body-apple font-light text-apple-hairline" data-i18n="doc_item_2">Copy of household registration</span>
                            </li>
                            <li class="flex items-start gap-4 border-b border-apple-tile-1/40 pb-4">
                                <span class="w-6 h-6 rounded-full bg-white text-apple-surface-black flex items-center justify-center font-bold shrink-0 text-xs">3</span>
                                <span class="text-body-apple font-light text-apple-hairline" data-i18n="doc_item_3">Salary certificate or latest payslip.</span>
                            </li>
                            <li class="flex items-start gap-4 pb-2">
                                <span class="w-6 h-6 rounded-full bg-white text-apple-surface-black flex items-center justify-center font-bold shrink-0 text-xs">4</span>
                                <span class="text-body-apple font-light text-apple-hairline" data-i18n="doc_item_4">Bank passbook showing transactions for the past 6 months.</span>
                            </li>
                        </ul>
                    </div>

                </div>
            </section>
        </div>

        <!-- ================= PAGE 4: VALUATION VIEW ================= -->
        <div id="view-valuation" class="page-view fade-in hidden">
            <section id="valuation" class="bg-apple-surface-black py-[120px] px-4 lg:px-24 text-white flex flex-col items-center text-center">
                <h2 class="text-display-md font-sf-display mb-3" data-i18n="tradein_title">Upgrade your drive. Trade-in your car.</h2>
                <p class="text-body-apple text-apple-ink-muted-48 mb-8 max-w-[600px]" data-i18n="tradein_sub">Get an instant estimated value for your current vehicle and apply it directly to your new TPZOOMCAR purchase seamlessly.</p>
                <button onclick="openTradeInModal()" class="bg-white text-apple-ink px-[28px] py-[12px] rounded-full text-body-strong btn-active btn-focus font-semibold hover:bg-gray-200 transition-colors">
                    <span data-i18n="btn_get_estimate">Get Trade-in Estimate</span>
                </button>
            </section>

            <!-- Premium Trade-in Benefits Grid -->
            <section class="bg-apple-canvas py-16 px-4 lg:px-24">
                <div class="max-w-[1200px] mx-auto grid grid-cols-1 md:grid-cols-3 gap-8 text-center">
                    <div class="p-6">
                        <div class="w-16 h-16 rounded-full bg-apple-parchment flex items-center justify-center text-apple-primary text-xl mx-auto mb-4">
                            <i class="fa-solid fa-clock"></i>
                        </div>
                        <h4 class="text-body-strong text-apple-ink mb-2">Fast 24H Valuation</h4>
                        <p class="text-caption text-apple-ink-muted-80">Our inspectors offer a reliable preliminary online offer in just one business day.</p>
                    </div>
                    <div class="p-6">
                        <div class="w-16 h-16 rounded-full bg-apple-parchment flex items-center justify-center text-apple-primary text-xl mx-auto mb-4">
                            <i class="fa-solid fa-money-bill-trend-up"></i>
                        </div>
                        <h4 class="text-body-strong text-apple-ink mb-2">Top Value Guarantee</h4>
                        <p class="text-caption text-apple-ink-muted-80">We offer competitive pricing matching the premium standard of your existing assets.</p>
                    </div>
                    <div class="p-6">
                        <div class="w-16 h-16 rounded-full bg-apple-parchment flex items-center justify-center text-apple-primary text-xl mx-auto mb-4">
                            <i class="fa-solid fa-file-circle-check"></i>
                        </div>
                        <h4 class="text-body-strong text-apple-ink mb-2">Hassle-Free Paperwork</h4>
                        <p class="text-caption text-apple-ink-muted-80">Our legal and finance departments take care of all document transitions securely.</p>
                    </div>
                </div>
            </section>
        </div>

        <!-- ================= PAGE 5: CONTACT VIEW ================= -->
        <div id="view-contact" class="page-view fade-in hidden">
            <section id="contact" class="bg-apple-canvas py-[80px] px-4 lg:px-24">
                <div class="max-w-[1200px] mx-auto">
                    <div class="text-center mb-16">
                        <h2 class="text-display-lg font-sf-display text-apple-ink mb-3" data-i18n="contact_title">Experience the TPZOOMCAR Standard.</h2>
                        <p class="text-lead text-apple-ink-muted-80" data-i18n="contact_sub">Premium quality, verified trust, and exceptional service.</p>
                    </div>

                    <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 lg:gap-20">
                        
                        <!-- Left: Corporate Profile & Trust -->
                        <div class="flex flex-col justify-center">
                            <div class="mb-10">
                                <h3 class="text-body-strong text-apple-primary uppercase tracking-widest mb-2 text-xs font-bold" data-i18n="corp_label">Corporate Profile</h3>
                                <h4 class="text-display-md font-sf-display text-apple-ink mb-4 leading-tight" data-i18n="corp_head">Redefining the pre-owned premium market.</h4>
                                <p class="text-body-apple text-apple-ink-muted-80 leading-relaxed" data-i18n="corp_desc">TPZOOMCAR stands at the forefront of the premium used car industry in Thailand. We meticulously curate, rigorously inspect, and beautifully restore every vehicle to a 'Titanium' condition. Our mission is to provide an uncompromised, transparent, and luxurious purchasing experience that rivals buying brand new.</p>
                            </div>

                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-6 mb-10">
                                <div class="bg-apple-parchment p-5 rounded-[16px] border border-apple-divider">
                                    <i class="fa-solid fa-shield-halved text-apple-primary text-2xl mb-3"></i>
                                    <h5 class="text-body-strong text-apple-ink mb-1" data-i18n="trust_1_title">Certified Guarantee</h5>
                                    <p class="text-caption text-apple-ink-muted-80" data-i18n="trust_1_desc">1-Year full mechanical warranty &amp; 7-day return policy.</p>
                                </div>
                                <div class="bg-apple-parchment p-5 rounded-[16px] border border-apple-divider">
                                    <i class="fa-solid fa-car-burst text-apple-primary text-2xl mb-3"></i>
                                    <h5 class="text-body-strong text-apple-ink mb-1" data-i18n="trust_2_title">Zero Accidents</h5>
                                    <p class="text-caption text-apple-ink-muted-80" data-i18n="trust_2_desc">Strict 200-point inspection guarantees pristine structural integrity.</p>
                                </div>
                            </div>

                            <div>
                                <h3 class="text-body-strong text-apple-ink mb-4 border-b border-apple-divider pb-2" data-i18n="aftersales_title">Premium After-Sales Services</h3>
                                <ul class="space-y-3">
                                    <li class="flex items-start gap-3 text-body-apple text-apple-ink-muted-80">
                                        <i class="fa-solid fa-wrench text-apple-primary mt-1"></i>
                                        <div><strong class="text-apple-ink block" data-i18n="as_1_title">Certified Repair Center</strong> <span class="text-caption" data-i18n="as_1_desc">State-of-the-art diagnostic tools and OEM parts.</span></div>
                                    </li>
                                    <li class="flex items-start gap-3 text-body-apple text-apple-ink-muted-80">
                                        <i class="fa-solid fa-spray-can text-apple-primary mt-1"></i>
                                        <div><strong class="text-apple-ink block" data-i18n="as_2_title">Premium Paint &amp; Body Shop</strong> <span class="text-caption" data-i18n="as_2_desc">Factory-grade paint matching and ceramic coating services.</span></div>
                                    </li>
                                </ul>
                            </div>
                        </div>

                        <!-- Right: Contact Card -->
                        <div class="bg-apple-surface-pearl rounded-[24px] p-8 border border-apple-hairline shadow-sm h-fit">
                            <h3 class="text-display-md font-sf-display text-apple-ink mb-6" data-i18n="contact_card_title">Contact Us</h3>
                            
                            <a href="tel:0891234567" class="flex items-center gap-4 bg-white p-4 rounded-[16px] border border-apple-hairline mb-4 hover:border-apple-primary transition-colors group cursor-pointer btn-active">
                                <div class="w-12 h-12 rounded-full bg-apple-primary/10 flex items-center justify-center text-apple-primary group-hover:bg-apple-primary group-hover:text-white transition-colors">
                                    <i class="fa-solid fa-phone text-xl"></i>
                                </div>
                                <div>
                                    <div class="text-caption text-apple-ink-muted-48 uppercase tracking-wider font-semibold" data-i18n="call_us">Call Us (24/7)</div>
                                    <div class="text-body-strong text-apple-ink font-mono text-lg">089-123-4567</div>
                                </div>
                            </a>

                            <div class="flex gap-3 mb-8">
                                <a href="#" class="flex-1 flex flex-col items-center justify-center gap-2 bg-white py-4 rounded-[16px] border border-apple-hairline hover:border-[#06C755] hover:text-[#06C755] transition-colors text-apple-ink btn-active">
                                    <i class="fa-brands fa-line text-3xl"></i>
                                    <span class="text-caption font-semibold">Line OA</span>
                                </a>
                                <a href="#" class="flex-1 flex flex-col items-center justify-center gap-2 bg-white py-4 rounded-[16px] border border-apple-hairline hover:border-[#1877F2] hover:text-[#1877F2] transition-colors text-apple-ink btn-active">
                                    <i class="fa-brands fa-facebook text-3xl"></i>
                                    <span class="text-caption font-semibold">Facebook</span>
                                </a>
                                <a href="#" class="flex-1 flex flex-col items-center justify-center gap-2 bg-white py-4 rounded-[16px] border border-apple-hairline hover:border-black hover:text-black transition-colors text-apple-ink btn-active">
                                    <i class="fa-brands fa-tiktok text-3xl"></i>
                                    <span class="text-caption font-semibold">TikTok</span>
                                </a>
                            </div>

                            <div class="mb-4">
                                <div class="text-body-strong font-semibold text-apple-ink flex items-center gap-2 mb-2">
                                    <i class="fa-solid fa-location-dot text-apple-primary"></i> <span data-i18n="hq_address_title">Headquarters</span>
                                </div>
                                <p class="text-caption text-apple-ink-muted-80 mb-4" data-i18n="hq_address">999 Ratchadaphisek Rd, Din Daeng, Bangkok 10400, Thailand</p>
                                
                                <!-- Map Embed Wrapper -->
                                <div class="w-full h-[200px] bg-apple-parchment rounded-[16px] border border-apple-hairline overflow-hidden relative grayscale hover:grayscale-0 transition-all duration-500">
                                    <iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3875.291350849303!2d100.5699413!3d13.7612711!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x30e29e8c46016147%3A0x6b485d4d39ba7b3d!2sRatchadaphisek%20Rd%2C%20Bangkok!5e0!3m2!1sen!2sth!4v1700000000000!5m2!1sen!2sth" width="100%" height="100%" style="border:0;" allowfullscreen="" loading="lazy" referrerpolicy="no-referrer-when-downgrade"></iframe>
                                </div>
                            </div>

                        </div>
                    </div>
                </div>
            </section>
        </div>

    </main>

    <!-- Vehicle Detail Modal -->
    <div id="carModal" class="fixed inset-0 z-[100] hidden flex items-center justify-center p-4 sm:p-6 bg-apple-ink bg-opacity-40 backdrop-blur-sm transition-opacity opacity-0">
        <div class="bg-apple-canvas w-full max-w-[1200px] max-h-[92vh] rounded-[18px] overflow-y-auto flex flex-col md:flex-row relative shadow-2xl transition-transform transform scale-95" id="modalContent">
            
            <!-- Floating Utilities -->
            <div class="absolute top-4 right-4 flex gap-2 z-30">
                <button onclick="copyShareLink()" class="w-[44px] h-[44px] glass-chip rounded-full flex items-center justify-center text-apple-ink hover:bg-gray-200 transition-colors btn-active" title="Copy Link">
                    <i class="fa-solid fa-arrow-up-from-bracket"></i>
                </button>
                <button onclick="toggleFavorite(this)" class="w-[44px] h-[44px] glass-chip rounded-full flex items-center justify-center text-apple-ink hover:text-red-500 transition-colors btn-active">
                    <i class="fa-regular fa-heart"></i>
                </button>
                <button onclick="closeModal()" class="w-[44px] h-[44px] glass-chip rounded-full flex items-center justify-center text-apple-ink hover:bg-gray-200 transition-colors btn-active">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>

            <!-- Image Carousel & 360 viewer Section -->
            <div class="w-full md:w-[55%] bg-apple-parchment relative flex flex-col min-h-[300px] md:min-h-[550px] overflow-hidden">
                <!-- Media Mode Selector -->
                <div class="absolute top-4 left-4 glass-chip rounded-full p-1 flex gap-1 z-20">
                    <button id="mediaTabGallery" onclick="toggleMediaMode('gallery')" class="px-4 py-1.5 rounded-full text-xs font-semibold bg-white text-apple-ink shadow-sm transition-all btn-active">Gallery</button>
                    <button id="mediaTab360" onclick="toggleMediaMode('360')" class="px-4 py-1.5 rounded-full text-xs font-semibold text-apple-ink hover:text-apple-primary-on-dark transition-all flex items-center gap-1.5 btn-active"><i class="fa-solid fa-panorama"></i> 360° Interior</button>
                </div>

                <!-- Live Immersive 360 Viewer Container -->
                <div id="viewer360" class="w-full h-full absolute inset-0 z-10 bg-black hidden select-none cursor-grab active:cursor-grabbing"></div>

                <!-- Standard Gallery Container -->
                <div id="galleryContainer" class="w-full h-full relative flex items-center justify-center overflow-hidden">
                    <img id="modalImg" src="https://images.unsplash.com/photo-1617788138017-80ad40651399?q=80&w=1200&auto=format&fit=crop" alt="Car" class="w-full h-full object-cover fade-in" onerror="this.src='https://images.unsplash.com/photo-1617788138017-80ad40651399?q=80&w=1200&auto=format&fit=crop'">
                    
                    <!-- Carousel Controls -->
                    <button id="galleryPrevBtn" onclick="prevSlide()" class="absolute left-4 top-1/2 -translate-y-1/2 w-[44px] h-[44px] glass-chip rounded-full flex items-center justify-center text-apple-ink btn-active z-10 hover:bg-white/80 transition-colors">
                        <i class="fa-solid fa-chevron-left"></i>
                    </button>
                    <button id="galleryNextBtn" onclick="nextSlide()" class="absolute right-4 top-1/2 -translate-y-1/2 w-[44px] h-[44px] glass-chip rounded-full flex items-center justify-center text-apple-ink btn-active z-10 hover:bg-white/80 transition-colors">
                        <i class="fa-solid fa-chevron-right"></i>
                    </button>
                </div>

                <!-- Floating 360 Interactivity Help Tip -->
                <div id="tip360" class="absolute bottom-6 left-1/2 -translate-x-1/2 glass-chip text-[11px] font-semibold text-apple-ink px-4 py-2 rounded-full z-20 flex items-center gap-2 pointer-events-none transition-opacity duration-500 opacity-0">
                    <i class="fa-solid fa-hand-pointer animate-pulse"></i> <span data-i18n="hint_360">Drag to explore interior</span>
                </div>

                <!-- Carousel Dots -->
                <div id="carouselDots" class="absolute bottom-6 left-0 w-full flex justify-center gap-2 z-10"></div>
            </div>

            <!-- Details & Calculator Section -->
            <div class="w-full md:w-[45%] p-8 lg:p-10 flex flex-col">
                <div class="flex items-center gap-2 mb-1">
                    <span class="text-caption font-semibold text-apple-primary uppercase tracking-wider" id="modalYear">2023</span>
                    <span class="bg-green-100 text-green-700 text-xs px-2.5 py-0.5 rounded-full font-semibold" data-i18n="badge_inspected"><i class="fa-solid fa-check-circle mr-1"></i>200-Point Inspected</span>
                </div>
                <h2 class="text-display-md font-sf-display text-apple-ink mb-2 leading-tight" id="modalTitle">Car Model</h2>
                <div class="text-lead text-apple-ink mb-6 font-semibold" id="modalPrice">฿0</div>

                <!-- Trust & Policy Badges -->
                <div class="flex flex-wrap gap-2.5 mb-6">
                    <div class="bg-blue-50/80 border border-blue-200 text-blue-700 px-3 py-1.5 rounded-[8px] text-[11px] font-semibold flex items-center gap-1.5">
                        <i class="fa-solid fa-shield-halved text-sm"></i> <span data-i18n="badge_warranty">1-Year Engine &amp; Gearbox Warranty</span>
                    </div>
                    <div class="bg-purple-50/80 border border-purple-200 text-purple-700 px-3 py-1.5 rounded-[8px] text-[11px] font-semibold flex items-center gap-1.5">
                        <i class="fa-solid fa-rotate-left text-sm"></i> <span data-i18n="badge_return">7-Day Money-Back Guarantee</span>
                    </div>
                </div>

                <!-- Specs details -->
                <div class="border-b border-apple-divider pb-6 mb-6">
                    <h3 class="text-body-strong text-apple-ink mb-4" data-i18n="spec_title_main">Vehicle Specifications &amp; History</h3>
                    <div class="grid grid-cols-2 gap-3">
                        <div class="bg-apple-parchment p-3 rounded-[11px] border border-apple-hairline/50">
                            <div class="text-[11px] text-apple-ink-muted-48 uppercase tracking-wider mb-1" data-i18n="spec_mileage">Mileage</div>
                            <div class="text-caption font-semibold text-apple-ink" id="modalMileage">0 km</div>
                        </div>
                        <div class="bg-apple-parchment p-3 rounded-[11px] border border-apple-hairline/50">
                            <div class="text-[11px] text-apple-ink-muted-48 uppercase tracking-wider mb-1" data-i18n="spec_engine">Engine &amp; CC</div>
                            <div class="text-caption font-semibold text-apple-ink" id="modalEngine">2.0L</div>
                        </div>
                        <div class="bg-apple-parchment p-3 rounded-[11px] border border-apple-hairline/50">
                            <div class="text-[11px] text-apple-ink-muted-48 uppercase tracking-wider mb-1" data-i18n="spec_color">Exterior</div>
                            <div class="text-caption font-semibold text-apple-ink" id="modalColor">White</div>
                        </div>
                        <div class="bg-apple-parchment p-3 rounded-[11px] border border-apple-hairline/50">
                            <div class="text-[11px] text-apple-ink-muted-48 uppercase tracking-wider mb-1" data-i18n="spec_interior">Interior</div>
                            <div class="text-caption font-semibold text-apple-ink" id="modalInterior">Black</div>
                        </div>
                        <div class="bg-apple-parchment p-3 rounded-[11px] border border-apple-hairline/50">
                            <div class="text-[11px] text-apple-ink-muted-48 uppercase tracking-wider mb-1" data-i18n="spec_trans">Transmission</div>
                            <div class="text-caption font-semibold text-apple-ink" id="modalTrans">Auto</div>
                        </div>
                        <div class="bg-apple-parchment p-3 rounded-[11px] border border-apple-hairline/50">
                            <div class="text-[11px] text-apple-ink-muted-48 uppercase tracking-wider mb-1" data-i18n="spec_fuel">Fuel Type</div>
                            <div class="text-caption font-semibold text-apple-ink" id="modalFuel">Petrol</div>
                        </div>
                        <div class="bg-apple-parchment p-3 rounded-[11px] border border-apple-hairline/50">
                            <div class="text-[11px] text-apple-ink-muted-48 uppercase tracking-wider mb-1" data-i18n="spec_drive">Drivetrain</div>
                            <div class="text-caption font-semibold text-apple-ink" id="modalDrive">FWD</div>
                        </div>
                        <div class="bg-apple-parchment p-3 rounded-[11px] border border-apple-hairline/50">
                            <div class="text-[11px] text-apple-ink-muted-48 uppercase tracking-wider mb-1" data-i18n="spec_seats">Seats</div>
                            <div class="text-caption font-semibold text-apple-ink" id="modalSeats">5 Seats</div>
                        </div>
                        <div class="bg-apple-parchment p-3 rounded-[11px] border border-apple-hairline/50">
                            <div class="text-[11px] text-apple-ink-muted-48 uppercase tracking-wider mb-1" data-i18n="spec_plate">License Plate</div>
                            <div class="text-caption font-semibold text-apple-ink" id="modalPlate">-</div>
                        </div>
                        <div class="bg-apple-parchment p-3 rounded-[11px] border border-apple-hairline/50 col-span-2">
                            <div class="text-[11px] text-apple-ink-muted-48 uppercase tracking-wider mb-1" data-i18n="spec_warranty">TPZOOMCAR Warranty Protection</div>
                            <div class="text-caption font-semibold text-green-700 flex items-center gap-1.5" id="modalWarranty">
                                <i class="fa-solid fa-shield-halved"></i> <span>1 Year / 20,000 km</span>
                            </div>
                        </div>
                        <div class="bg-apple-parchment p-3 rounded-[11px] border border-apple-hairline/50">
                            <div class="text-[11px] text-apple-ink-muted-48 uppercase tracking-wider mb-1" data-i18n="spec_chassis">Chassis Number</div>
                            <div class="text-caption font-mono font-semibold text-apple-ink text-xs" id="modalChassis">-</div>
                        </div>
                        <div class="bg-apple-parchment p-3 rounded-[11px] border border-apple-hairline/50">
                            <div class="text-[11px] text-apple-ink-muted-48 uppercase tracking-wider mb-1" data-i18n="spec_location">Showroom Location</div>
                            <div class="text-caption font-semibold text-apple-ink" id="modalLocation">Ratchada Branch</div>
                        </div>
                    </div>
                </div>

                <button onclick="openInspectionReport()" class="w-full bg-apple-surface-pearl text-apple-primary border border-apple-primary py-3 rounded-full text-caption btn-active mb-8 transition-all hover:bg-apple-primary hover:text-white font-semibold shadow-sm">
                    <i class="fa-regular fa-file-lines mr-1"></i> <span data-i18n="btn_inspection">View Full Inspection Report</span>
                </button>

                <hr class="border-apple-divider mb-8">

                <!-- Calculator inside modal -->
                <h3 class="text-body-strong text-apple-ink mb-4" data-i18n="calc_title">Estimated Finance Calculator</h3>
                
                <div class="mb-4">
                    <label class="text-caption text-apple-ink-muted-80 flex justify-between mb-2">
                        <span data-i18n="calc_down">Down Payment</span>
                        <span id="downValDisplay" class="font-semibold">20%</span>
                    </label>
                    <input type="range" id="downPayment" min="0" max="50" step="5" value="20" class="w-full accent-apple-primary" oninput="calculateLoan()">
                </div>

                <div class="mb-6">
                    <label class="text-caption text-apple-ink-muted-80 flex justify-between mb-2">
                        <span data-i18n="calc_term">Term (Months)</span>
                        <span id="termValDisplay" class="font-semibold">48</span>
                    </label>
                    <div class="flex gap-2">
                        <button onclick="setTerm(48)" id="btn48" class="flex-1 py-2 rounded-full border border-apple-primary bg-apple-primary text-white text-caption transition-colors">48</button>
                        <button onclick="setTerm(60)" id="btn60" class="flex-1 py-2 rounded-full border border-apple-hairline text-apple-ink text-caption transition-colors">60</button>
                        <button onclick="setTerm(72)" id="btn72" class="flex-1 py-2 rounded-full border border-apple-hairline text-apple-ink text-caption transition-colors">72</button>
                    </div>
                </div>

                <div class="bg-apple-surface-pearl p-4 rounded-[11px] flex justify-between items-center mb-8 border border-apple-hairline">
                    <span class="text-caption text-apple-ink" data-i18n="calc_est">Est. Monthly</span>
                    <span class="text-tagline text-apple-primary font-bold" id="monthlyPayment">฿0 /mo</span>
                </div>

                <div class="mt-auto">
                    <button onclick="openBookingForm()" class="w-full bg-apple-primary text-white py-[14px] rounded-full text-body-strong btn-active btn-focus mb-3 font-semibold shadow-md">
                        <span data-i18n="btn_book">Reserve &amp; Book Now (฿5,000)</span>
                    </button>
                    <p class="text-fine-print text-apple-ink-muted-48 text-center" data-i18n="book_desc">Fully refundable within 48 hours if you change your mind.</p>
                </div>
            </div>
        </div>
    </div>

    <!-- Inspection Report Modal -->
    <div id="inspectionModal" class="fixed inset-0 z-[110] hidden flex items-center justify-center p-4 sm:p-6 bg-apple-ink bg-opacity-50 backdrop-blur-md transition-opacity duration-300">
        <div class="bg-apple-canvas w-full max-w-[800px] max-h-[85vh] rounded-[18px] overflow-y-auto p-6 md:p-8 relative shadow-2xl">
            <button onclick="closeInspectionReport()" class="absolute top-4 right-4 w-[40px] h-[40px] bg-apple-parchment rounded-full flex items-center justify-center text-apple-ink hover:bg-gray-200 transition-colors btn-active">
                <i class="fa-solid fa-xmark"></i>
            </button>
            
            <div class="flex items-center gap-3 mb-4">
                <div class="w-12 h-12 rounded-full bg-green-100 flex items-center justify-center text-green-700 text-xl font-bold">
                    <i class="fa-solid fa-circle-check"></i>
                </div>
                <div>
                    <h3 class="text-tagline font-sf-display text-apple-ink" data-i18n="ins_rep_title">TPZOOMCAR 200-Point Certified Report</h3>
                    <p class="text-caption text-apple-ink-muted-48" data-i18n="ins_rep_sub">Every listing is strictly reviewed and serviced by our professional inspection labs.</p>
                </div>
            </div>

            <!-- Grade Card -->
            <div class="bg-green-50 border border-green-200 rounded-[11px] p-4 flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4 mb-6">
                <div>
                    <div class="text-[11px] uppercase text-green-800 font-bold tracking-wider" data-i18n="ins_overall_score">Overall Quality Rating</div>
                    <div class="text-display-md text-green-700 font-bold font-sf-display">98 / 100 <span class="text-lg font-normal text-green-600" data-i18n="ins_grade_a">(Grade A Gold Standard)</span></div>
                </div>
                <div class="text-caption text-green-800">
                    <i class="fa-solid fa-circle-check mr-1.5"></i> <span data-i18n="ins_stat_1">Engine, Hybrid System &amp; Transmission Inspected</span><br>
                    <i class="fa-solid fa-circle-check mr-1.5"></i> <span data-i18n="ins_stat_2">Zero Accidental Frame Damage Guaranteed</span><br>
                    <i class="fa-solid fa-circle-check mr-1.5"></i> <span data-i18n="ins_stat_3">Verified Non-Flooded/Water-Safe Status</span>
                </div>
            </div>

            <!-- Inspection Categories -->
            <div class="space-y-4">
                <div class="border border-apple-hairline rounded-[11px] overflow-hidden">
                    <div class="bg-apple-parchment px-4 py-3 font-semibold text-apple-ink flex justify-between items-center">
                        <span data-i18n="ins_cat_1">ECU Diagnostics &amp; Electronics Engine</span>
                        <span class="text-green-700 font-bold text-caption"><i class="fa-solid fa-circle-check"></i> 100% PASS</span>
                    </div>
                    <div class="p-4 text-caption text-apple-ink-muted-80 grid grid-cols-1 sm:grid-cols-2 gap-2">
                        <div class="flex items-center gap-2"><i class="fa-solid fa-check text-green-600"></i> <span data-i18n="ins_chk_1_1">Advanced OBD Scanner Test (ECU Log Clear)</span></div>
                        <div class="flex items-center gap-2"><i class="fa-solid fa-check text-green-600"></i> <span data-i18n="ins_chk_1_2">Engine Lubrication &amp; Fluid Viscosity Check</span></div>
                        <div class="flex items-center gap-2"><i class="fa-solid fa-check text-green-600"></i> <span data-i18n="ins_chk_1_3">Battery charging state &amp; electrical integrity</span></div>
                        <div class="flex items-center gap-2"><i class="fa-solid fa-check text-green-600"></i> <span data-i18n="ins_chk_1_4">12V Battery Health Diagnosis (Minimum 85% Life)</span></div>
                    </div>
                </div>
                <div class="border border-apple-hairline rounded-[11px] overflow-hidden">
                    <div class="bg-apple-parchment px-4 py-3 font-semibold text-apple-ink flex justify-between items-center">
                        <span data-i18n="ins_cat_2">Structure Body Frame &amp; Original Paintwork</span>
                        <span class="text-green-700 font-bold text-caption"><i class="fa-solid fa-circle-check"></i> 96% PASS</span>
                    </div>
                    <div class="p-4 text-caption text-apple-ink-muted-80 grid grid-cols-1 sm:grid-cols-2 gap-2">
                        <div class="flex items-center gap-2"><i class="fa-solid fa-check text-green-600"></i> <span data-i18n="ins_chk_2_1">Chassis Pillars Structural Spot Welds Checked</span></div>
                        <div class="flex items-center gap-2"><i class="fa-solid fa-check text-green-600"></i> <span data-i18n="ins_chk_2_2">Accident Structural Integrity &amp; Alignment Verifier</span></div>
                        <div class="flex items-center gap-2"><i class="fa-solid fa-check text-green-600"></i> <span data-i18n="ins_chk_2_3">Original Factory Paint Micro-micrometer Check</span></div>
                        <div class="flex items-center gap-2"><i class="fa-solid fa-check text-green-600"></i> <span data-i18n="ins_chk_2_4">Sealing Rubber Gaskets Waterproof Test</span></div>
                    </div>
                </div>
                <div class="border border-apple-hairline rounded-[11px] overflow-hidden">
                    <div class="bg-apple-parchment px-4 py-3 font-semibold text-apple-ink flex justify-between items-center">
                        <span data-i18n="ins_cat_3">Undercarriage, Suspension Systems &amp; Tires</span>
                        <span class="text-green-700 font-bold text-caption"><i class="fa-solid fa-circle-check"></i> 98% PASS</span>
                    </div>
                    <div class="p-4 text-caption text-apple-ink-muted-80 grid grid-cols-1 sm:grid-cols-2 gap-2">
                        <div class="flex items-center gap-2"><i class="fa-solid fa-check text-green-600"></i> <span data-i18n="ins_chk_3_1">Oil Dampers Leakage &amp; Rubber Bushings Status</span></div>
                        <div class="flex items-center gap-2"><i class="fa-solid fa-check text-green-600"></i> <span data-i18n="ins_chk_3_2">Brake Discs &amp; Friction Pads Depth Check</span></div>
                        <div class="flex items-center gap-2"><i class="fa-solid fa-check text-green-600"></i> <span data-i18n="ins_chk_3_3">Exhaust Line &amp; Catalyst Heatshield Sound Checks</span></div>
                        <div class="flex items-center gap-2"><i class="fa-solid fa-check text-green-600"></i> <span data-i18n="ins_chk_3_4">Tread Depth Check (Premium Tier Brands Only)</span></div>
                    </div>
                </div>
            </div>
            
            <div class="mt-6 flex justify-end">
                <button onclick="closeInspectionReport()" class="bg-apple-ink text-white px-6 py-2.5 rounded-full text-caption btn-active">
                    <span data-i18n="btn_done">Done</span>
                </button>
            </div>
        </div>
    </div>

    <!-- Booking / Reservation Modal -->
    <div id="bookingModal" class="fixed inset-0 z-[120] hidden flex items-center justify-center p-4 sm:p-6 bg-apple-ink bg-opacity-60 backdrop-blur-md transition-opacity duration-300">
        <div class="bg-apple-canvas w-full max-w-[600px] max-h-[90vh] rounded-[18px] overflow-y-auto p-6 md:p-8 relative shadow-2xl">
            <button id="bookingCloseBtn" onclick="closeBookingForm()" class="absolute top-4 right-4 w-[40px] h-[40px] bg-apple-parchment rounded-full flex items-center justify-center text-apple-ink hover:bg-gray-200 transition-colors btn-active">
                <i class="fa-solid fa-xmark"></i>
            </button>

            <!-- Step 1: Input Form -->
            <div id="bookingStep1">
                <div class="text-center mb-6">
                    <h3 class="text-tagline font-sf-display text-apple-ink" data-i18n="booking_head">Reserve &amp; Hold Your Vehicle</h3>
                    <p class="text-caption text-apple-ink-muted-48 mt-1" data-i18n="booking_sub">Enter details to hold this vehicle for 48 hours. Secure deposit of ฿5,000.</p>
                </div>

                <div class="bg-apple-parchment rounded-[11px] p-4 mb-6 flex items-center gap-4">
                    <img id="bookingCarImg" src="https://images.unsplash.com/photo-1617788138017-80ad40651399?q=80&w=1200&auto=format&fit=crop" alt="Reserve vehicle" class="w-20 h-16 object-cover rounded-md border border-apple-hairline bg-white">
                    <div>
                        <div class="text-caption font-bold text-apple-ink" id="bookingCarTitle">Honda Civic</div>
                        <div class="text-fine-print text-apple-ink-muted-48 flex gap-2">
                            <span id="bookingCarYear">2023</span> | <span id="bookingCarMileage">15,000 km</span>
                        </div>
                        <div class="text-caption text-apple-primary font-semibold mt-1" id="bookingCarPrice">฿1,150,000</div>
                    </div>
                </div>

                <form id="resForm" onsubmit="handleBookingSubmit(event)" class="space-y-4">
                    <div>
                        <label class="block text-caption font-semibold text-apple-ink mb-1.5" data-i18n="form_lbl_name">Customer Full Name</label>
                        <input type="text" id="custName" required="" placeholder="John Doe / นายทวีพงษ์" class="w-full bg-apple-canvas border border-apple-hairline rounded-[11px] px-4 py-3 text-caption focus:outline-none focus:border-apple-primary">
                    </div>
                    
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                        <div>
                            <label class="block text-caption font-semibold text-apple-ink mb-1.5" data-i18n="form_lbl_phone">Phone Number</label>
                            <input type="tel" id="custPhone" required="" placeholder="089-123-4567" class="w-full bg-apple-canvas border border-apple-hairline rounded-[11px] px-4 py-3 text-caption focus:outline-none focus:border-apple-primary">
                        </div>
                        <div>
                            <label class="block text-caption font-semibold text-apple-ink mb-1.5" data-i18n="form_lbl_email">Email Address</label>
                            <input type="email" id="custEmail" required="" placeholder="john@example.com" class="w-full bg-apple-canvas border border-apple-hairline rounded-[11px] px-4 py-3 text-caption focus:outline-none focus:border-apple-primary">
                        </div>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                        <div>
                            <label class="block text-caption font-semibold text-apple-ink mb-1.5" data-i18n="form_lbl_date">Preferred Showroom Visit Date</label>
                            <input type="date" id="custDate" required="" class="w-full bg-apple-canvas border border-apple-hairline rounded-[11px] px-4 py-3 text-caption focus:outline-none focus:border-apple-primary">
                        </div>
                        <div>
                            <label class="block text-caption font-semibold text-apple-ink mb-1.5" data-i18n="form_lbl_time">Visit Time Window</label>
                            <input type="time" id="custTime" required="" class="w-full bg-apple-canvas border border-apple-hairline rounded-[11px] px-4 py-3 text-caption focus:outline-none focus:border-apple-primary">
                        </div>
                    </div>

                    <div class="pt-2 border-t border-apple-divider">
                        <label class="block text-caption font-semibold text-apple-ink mb-2" data-i18n="form_lbl_payment">Secure Holding Payment Method</label>
                        <div class="grid grid-cols-2 gap-3">
                            <label class="border border-apple-primary bg-apple-primary/5 rounded-[11px] p-3 flex items-center justify-between cursor-pointer" id="payMethodQrLabel">
                                <span class="text-caption font-semibold text-apple-ink flex items-center gap-2">
                                    <i class="fa-solid fa-qrcode text-apple-primary"></i> PromptPay QR
                                </span>
                                <input type="radio" name="payMethod" value="promptpay" checked="" onclick="togglePaymentChoice('promptpay')" class="accent-apple-primary">
                            </label>
                            <label class="border border-apple-hairline rounded-[11px] p-3 flex items-center justify-between cursor-pointer animate-none" id="payMethodBankLabel">
                                <span class="text-caption font-semibold text-apple-ink flex items-center gap-2">
                                    <i class="fa-solid fa-building-columns text-gray-500"></i> Bank Transfer
                                </span>
                                <input type="radio" name="payMethod" value="bank" onclick="togglePaymentChoice('bank')" class="accent-apple-primary">
                            </label>
                        </div>
                    </div>

                    <div class="p-4 bg-apple-surface-pearl border border-apple-hairline rounded-[11px]" id="paymentDetailBox"></div>

                    <div class="pt-4 flex flex-col items-center">
                        <button type="submit" class="w-full bg-apple-primary text-white py-[14px] rounded-full text-body-strong font-semibold shadow-md btn-active">
                            <span data-i18n="btn_submit_booking">Secure Reservation (฿5,000)</span>
                        </button>
                        <p class="text-[11px] text-apple-ink-muted-48 mt-3 text-center" data-i18n="payment_secure_text">🔒 Secured SSL Encrypted. Holds vehicle immediately.</p>
                    </div>
                </form>
            </div>

            <!-- Step 2: Success Splash -->
            <div id="bookingStep2" class="hidden text-center py-6">
                <div class="w-16 h-16 bg-green-100 text-green-700 rounded-full flex items-center justify-center text-3xl mx-auto mb-4 animate-bounce">
                    <i class="fa-solid fa-circle-check"></i>
                </div>
                <h3 class="text-tagline font-sf-display text-green-700 font-bold mb-2" data-i18n="book_success_head">Hold Placed Successfully!</h3>
                <p class="text-body-apple text-apple-ink mb-6" data-i18n="book_success_sub">Your showroom holding slip is generated. Present this details during checkout.</p>

                <div class="bg-apple-parchment rounded-[11px] p-6 max-w-[420px] mx-auto text-left border border-apple-hairline mb-8 font-mono text-caption relative overflow-hidden">
                    <div class="absolute top-0 left-0 right-0 h-1.5 bg-apple-primary"></div>
                    <div class="flex justify-between items-center mb-4 border-b border-apple-hairline pb-2 font-sf-text">
                        <span class="font-bold text-apple-ink">TPZOOMCAR</span>
                        <span class="text-[11px] bg-green-100 text-green-700 px-2 py-0.5 rounded-full font-semibold">PAID (ชำระแล้ว)</span>
                    </div>
                    <div class="space-y-2 text-apple-ink-muted-80">
                        <div class="flex justify-between">
                            <span data-i18n="rec_booking_id">Holding Ref:</span>
                            <span class="font-bold text-apple-ink" id="recBookingId">TPZ-100234</span>
                        </div>
                        <div class="flex justify-between">
                            <span data-i18n="rec_car">Car Model:</span>
                            <span class="font-bold text-apple-ink truncate max-w-[200px]" id="recCar">Tesla Model 3</span>
                        </div>
                        <div class="flex justify-between">
                            <span data-i18n="rec_name">Customer Name:</span>
                            <span class="font-bold text-apple-ink" id="recName">John Doe</span>
                        </div>
                        <div class="flex justify-between">
                            <span data-i18n="rec_phone">Phone Number:</span>
                            <span id="recPhone" class="font-mono">089-xxx-xxxx</span>
                        </div>
                        <div class="flex justify-between">
                            <span data-i18n="rec_date_time">Showroom Visit:</span>
                            <span id="recDateTime" class="font-mono">2026-07-20 14:00</span>
                        </div>
                        <div class="flex justify-between border-t border-dashed border-apple-hairline pt-2 mt-2 font-sf-text">
                            <span class="font-semibold text-apple-ink" data-i18n="rec_amount">Reserved Deposit Price:</span>
                            <span class="font-bold text-apple-primary text-body-strong">฿5,000.00</span>
                        </div>
                    </div>
                    <div class="mt-4 pt-4 border-t border-apple-hairline flex flex-col items-center">
                        <div class="h-8 bg-apple-ink w-full max-w-[240px] flex items-center justify-around opacity-40 mb-1">
                            <span class="border-l border-apple-ink h-full w-1"></span>
                            <span class="border-l border-apple-ink h-full w-2"></span>
                            <span class="border-l border-apple-ink h-full w-0.5"></span>
                            <span class="border-l border-apple-ink h-full w-3"></span>
                            <span class="border-l border-apple-ink h-full w-1.5"></span>
                            <span class="border-l border-apple-ink h-full w-2.5"></span>
                        </div>
                        <span class="text-[10px] text-apple-ink-muted-48">*PRESENT ON ARRIVAL AT THE SHOWROOM*</span>
                    </div>
                </div>

                <div class="flex justify-center gap-3">
                    <button onclick="downloadReceipt()" class="bg-apple-surface-pearl text-apple-primary border border-apple-primary px-6 py-2.5 rounded-full text-caption font-semibold btn-active">
                        <i class="fa-solid fa-download mr-1.5"></i> <span data-i18n="btn_receipt_dl">Save Holding Receipt</span>
                    </button>
                    <button onclick="closeBookingForm()" class="bg-apple-primary text-white px-8 py-2.5 rounded-full text-caption font-semibold btn-active">
                        <span data-i18n="btn_done">Done</span>
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- Trade-In Modal Form -->
    <div id="tradeInModal" class="fixed inset-0 z-[130] hidden flex items-center justify-center p-4 sm:p-6 bg-apple-ink bg-opacity-60 backdrop-blur-md transition-opacity duration-300">
        <div class="bg-apple-canvas w-full max-w-[500px] max-h-[90vh] rounded-[18px] overflow-y-auto p-6 md:p-8 relative shadow-2xl">
            <button onclick="closeTradeInModal()" class="absolute top-4 right-4 w-[36px] h-[36px] bg-apple-parchment rounded-full flex items-center justify-center text-apple-ink hover:bg-gray-200 transition-colors btn-active">
                <i class="fa-solid fa-xmark"></i>
            </button>
            
            <div class="text-center mb-6 mt-2">
                <div class="w-14 h-14 bg-apple-primary/10 text-apple-primary rounded-full flex items-center justify-center text-2xl mx-auto mb-4">
                    <i class="fa-solid fa-hand-holding-dollar"></i>
                </div>
                <h3 class="text-tagline font-sf-display text-apple-ink" data-i18n="tradein_form_title">Trade-In Valuation</h3>
                <p class="text-caption text-apple-ink-muted-80 mt-1" data-i18n="tradein_form_sub">Submit your vehicle details for a preliminary estimate within 24 hours.</p>
            </div>

            <form onsubmit="submitTradeIn(event)" class="space-y-4">
                <div>
                    <label class="block text-caption font-semibold text-apple-ink mb-1.5" data-i18n="form_lbl_brand">Car Brand &amp; Model</label>
                    <input type="text" id="tradeBrand" required="" placeholder="e.g. Honda Civic" class="w-full bg-apple-surface-pearl border border-apple-hairline rounded-[11px] px-4 py-3 text-caption focus:outline-none focus:border-apple-primary">
                </div>
                <div class="grid grid-cols-2 gap-4">
                    <div>
                        <label class="block text-caption font-semibold text-apple-ink mb-1.5" data-i18n="form_lbl_year">Manufacturing Year</label>
                        <input type="number" id="tradeYear" required="" placeholder="e.g. 2018" class="w-full bg-apple-surface-pearl border border-apple-hairline rounded-[11px] px-4 py-3 text-caption focus:outline-none focus:border-apple-primary">
                    </div>
                    <div>
                        <label class="block text-caption font-semibold text-apple-ink mb-1.5" data-i18n="form_lbl_mile">Mileage (km)</label>
                        <input type="number" id="tradeMileage" required="" placeholder="e.g. 85000" class="w-full bg-apple-surface-pearl border border-apple-hairline rounded-[11px] px-4 py-3 text-caption focus:outline-none focus:border-apple-primary">
                    </div>
                </div>
                <div>
                    <label class="block text-caption font-semibold text-apple-ink mb-1.5" data-i18n="form_lbl_contact">Phone Number</label>
                    <input type="tel" id="tradePhone" required="" placeholder="08x-xxx-xxxx" class="w-full bg-apple-surface-pearl border border-apple-hairline rounded-[11px] px-4 py-3 text-caption focus:outline-none focus:border-apple-primary">
                </div>
                <div class="pt-4">
                    <button type="submit" class="w-full bg-apple-primary text-white py-[14px] rounded-full text-body-strong font-semibold shadow-md btn-active">
                        <span data-i18n="btn_req_val">Request Estimate</span>
                    </button>
                    <p class="text-[11px] text-apple-ink-muted-48 mt-3 text-center" data-i18n="tradein_note">By submitting, you agree to allow our team to contact you.</p>
                </div>
            </form>
        </div>
    </div>

    <!-- Custom Toast Message Element -->
    <div id="toastMessage" class="fixed bottom-6 left-1/2 transform -translate-x-1/2 bg-apple-ink text-white px-6 py-3 rounded-full text-caption font-semibold z-[200] flex items-center gap-2.5 shadow-xl transition-all duration-300 opacity-0 hidden">
        <i class="fa-solid fa-circle-info" id="toastIcon"></i>
        <span id="toastText"></span>
    </div>

    <!-- Info Submodals -->
    <div id="infoModal" class="fixed inset-0 z-[110] hidden flex items-center justify-center p-4 bg-apple-ink bg-opacity-50 backdrop-blur-md transition-opacity duration-300">
        <div class="bg-apple-canvas w-full max-w-[500px] rounded-[18px] p-6 relative shadow-2xl">
            <button onclick="document.getElementById('infoModal').classList.add('hidden')" class="absolute top-4 right-4 w-[40px] h-[40px] bg-apple-parchment rounded-full flex items-center justify-center text-apple-ink hover:bg-gray-200 transition-colors btn-active">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <h3 class="text-tagline font-sf-display text-apple-ink mb-3" data-i18n="info_warranty_title">Premium Protection Package</h3>
            <p class="text-caption text-apple-ink-muted-80 mb-4" data-i18n="info_warranty_body">Our standard TPZOOMCAR certified protection package extends a full 1-year / 20,000 km absolute warranty on all engine mechanics, standard gearboxes, ECU wiring, and electrical steering columns.</p>
            <button onclick="document.getElementById('infoModal').classList.add('hidden')" class="w-full bg-apple-primary text-white py-2.5 rounded-full text-caption font-semibold btn-active">
                <span data-i18n="btn_done">Done</span>
            </button>
        </div>
    </div>

    <!-- Compare Floating Bar -->
    <div id="compareBar" class="fixed bottom-0 left-0 w-full bg-apple-surface-pearl/90 backdrop-blur-md border-t border-apple-hairline p-4 transform translate-y-full transition-transform duration-300 z-40 shadow-[0_-10px_40px_rgba(0,0,0,0.1)]">
        <div class="max-w-[1440px] mx-auto flex flex-col md:flex-row items-center justify-between gap-4">
            <div class="flex items-center gap-3 w-full md:w-auto">
                <span class="text-body-strong font-semibold text-apple-ink whitespace-nowrap">
                    <span data-i18n="compare_bar_title">Compare</span> (<span id="compareCount">0</span>/3)
                </span>
                <div id="compareItems" class="flex flex-wrap gap-2"></div>
            </div>
            <div class="flex gap-3 w-full md:w-auto">
                <button onclick="clearCompare()" class="px-4 py-2 text-caption text-apple-ink-muted-80 hover:text-apple-ink transition-colors font-semibold" data-i18n="btn_clear_all">Clear All</button>
                <button onclick="openCompareModal()" class="flex-1 md:flex-none bg-apple-ink text-white px-6 py-2 rounded-full text-caption btn-active font-semibold shadow-md whitespace-nowrap" data-i18n="btn_compare_now">Compare Now</button>
            </div>
        </div>
    </div>

    <!-- Compare Modal -->
    <div id="compareModal" class="fixed inset-0 z-[130] hidden flex items-center justify-center p-4 sm:p-6 bg-apple-ink bg-opacity-60 backdrop-blur-md transition-opacity duration-300">
        <div class="bg-apple-canvas w-full max-w-[1000px] max-h-[90vh] rounded-[18px] flex flex-col relative shadow-2xl overflow-hidden">
            <div class="p-5 border-b border-apple-divider flex justify-between items-center bg-apple-parchment">
                <h3 class="text-tagline font-sf-display text-apple-ink" data-i18n="compare_modal_title">Vehicle Comparison</h3>
                <button onclick="closeCompareModal()" class="w-[36px] h-[36px] bg-white rounded-full flex items-center justify-center text-apple-ink hover:bg-gray-200 transition-colors btn-active shadow-sm">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>
            <div class="overflow-y-auto overflow-x-auto p-0" id="compareModalBody"></div>
        </div>
    </div>

    <!-- Footer Section -->
    <footer class="bg-apple-parchment py-16 px-4 lg:px-24 border-t border-apple-hairline mt-auto">
        <div class="max-w-[1440px] mx-auto flex flex-col md:flex-row justify-between items-center gap-6">
            <div class="flex items-center gap-3">
                <i class="fa-solid fa-car text-xl text-apple-ink-muted-80"></i>
                <span class="font-sf-display text-caption font-semibold text-apple-ink">TPZOOMCAR : Used Cars</span>
            </div>
            <div class="flex gap-6 text-xs text-apple-ink-muted-48">
                <span>© 2026 TPZOOMCAR Co., Ltd. All rights reserved.</span>
                <a href="javascript:void(0)" onclick="openWarrantyInfo()" class="hover:underline">Used cars details</a>
            </div>
        </div>
    </footer>

    <script>
        // Dictionary Definitions for Internationalization
        const i18n = {
            en: {
                nav_home: "Home", nav_products: "Products", nav_compare_page: "Compare", 
                nav_finance: "Finance", nav_valuation: "Valuation", nav_contact: "Contact",
                nav_sedan: "Sedans", nav_suv: "SUVs", nav_ev: "Electric", nav_support: "Support",
                subnav_overview: "Overview", subnav_compare: "Compare", btn_test_drive: "Book Test Drive",
                hero_title: "TPZOOMCAR Pro.", hero_sub: "Titanium condition. Unbelievable price.",
                btn_view_inv: "View Inventory", btn_learn_more: "Learn more",
                filter_title: "Find your next car.", filter_all: "All Models", filter_sedan: "Sedan", filter_suv: "SUV", filter_ev: "Electric",
                filter_hatch: "Hatchback", filter_van: "Van", filter_pickup: "Pickup",
                card_buy: "Reserve", card_view: "View details",
                badge_inspected: '<i class="fa-solid fa-check-circle mr-1"></i>200-Point Inspected',
                
                spec_title_main: "Vehicle Specifications & History",
                spec_mileage: "Mileage", spec_engine: "Engine & CC", spec_color: "Exterior", 
                spec_interior: "Interior", spec_trans: "Transmission", spec_fuel: "Fuel Type",
                spec_drive: "Drivetrain", spec_seats: "Seats", spec_plate: "License Plate",
                spec_warranty: "TPZOOMCAR Warranty Protection", spec_chassis: "Chassis Number",
                spec_location: "Showroom Location",
                
                btn_inspection: "View Full Inspection Report",
                calc_title: "Estimated Finance Calculator", calc_down: "Down Payment", calc_term: "Term (Months)", calc_est: "Est. Monthly",
                btn_book: "Reserve & Book Now (฿5,000)", book_desc: "Fully refundable within 48 hours if you change your mind.",
                type_Sedan: "Sedan", type_SUV: "SUV", type_Electric: "Electric", type_Premium: "Premium",
                type_Hatchback: "Hatchback", type_Van: "Van", type_Pickup: "Pickup",
                no_results: "No models found matching your criteria.",
                
                latest_arrivals_tag: "JUST ARRIVED",
                latest_arrivals_title: "Explore Latest Listings",
                quick_services_tag: "PREMIUM ECOSYSTEM",
                quick_services_title: "Explore Our Utilities",

                ins_rep_title: "TPZOOMCAR 200-Point Certified Report",
                ins_rep_sub: "Every listing is strictly reviewed and serviced by our professional inspection labs.",
                ins_overall_score: "Overall Quality Rating",
                ins_grade_a: "(Grade A Gold Standard)",
                ins_stat_1: "Engine, Hybrid System & Transmission Inspected",
                ins_stat_2: "Zero Accidental Frame Damage Guaranteed",
                ins_stat_3: "Verified Non-Flooded/Water-Safe Status",
                btn_done: "Done",
                ins_cat_1: "ECU Diagnostics & Electronics Engine",
                ins_chk_1_1: "Advanced OBD Scanner Test (ECU Log Clear)",
                ins_chk_1_2: "Engine Lubrication & Fluid Viscosity Check",
                ins_chk_1_3: "Battery charging state & electrical integrity",
                ins_chk_1_4: "12V Battery Health Diagnosis (Minimum 85% Life)",
                ins_cat_2: "Structure Body Frame & Original Paintwork",
                ins_chk_2_1: "Chassis Pillars Structural Spot Welds Checked",
                ins_chk_2_2: "Accident Structural Integrity & Alignment Verifier",
                ins_chk_2_3: "Original Factory Paint Micro-micrometer Check",
                ins_chk_2_4: "Sealing Rubber Gaskets Waterproof Test",
                ins_cat_3: "Undercarriage, Suspension Systems & Tires",
                ins_chk_3_1: "Oil Dampers Leakage & Rubber Bushings Status",
                ins_chk_3_2: "Brake Discs & Friction Pads Depth Check",
                ins_chk_3_3: "Exhaust Line & Catalyst Heatshield Sound Checks",
                ins_chk_3_4: "Tread Depth Check (Premium Tier Brands Only)",

                booking_head: "Reserve & Hold Your Vehicle",
                booking_sub: "Enter details to hold this vehicle for 48 hours. Secure deposit of ฿5,000.",
                form_lbl_name: "Customer Full Name",
                form_lbl_phone: "Phone Number",
                form_lbl_email: "Email Address",
                form_lbl_date: "Preferred Showroom Visit Date",
                form_lbl_time: "Visit Time Window",
                form_lbl_payment: "Secure Holding Payment Method",
                btn_submit_booking: "Secure Reservation (฿5,000)",
                payment_secure_text: "🔒 Secured SSL Encrypted. Holds vehicle immediately.",
                book_success_head: "Hold Placed Successfully!",
                book_success_sub: "Your showroom holding slip is generated. Present this details during checkout.",
                btn_receipt_dl: "Save Holding Receipt",
                rec_booking_id: "Holding Ref:",
                rec_car: "Car Model:",
                rec_name: "Customer Name:",
                rec_phone: "Phone Number:",
                rec_date_time: "Showroom Visit:",
                rec_amount: "Reserved Deposit Price:",

                copied: "Link copied to clipboard!",
                reserved_msg: "Successfully added to your wishlist!",
                unreserved_msg: "Removed from wishlist.",
                fill_form_err: "Please fill in all details.",
                saved_receipt_msg: "Receipt downloaded to device storage!",

                info_warranty_title: "Premium Protection Package",
                info_warranty_body: "Our standard TPZOOMCAR certified protection package extends a full 1-year / 20,000 km absolute warranty on all engine mechanics, standard gearboxes, ECU wiring, and electrical steering columns.",
                
                tradein_title: "Upgrade your drive. Trade-in your car.",
                tradein_sub: "Get an instant estimated value for your current vehicle and apply it directly to your new TPZOOMCAR purchase seamlessly.",
                btn_get_estimate: "Get Trade-in Estimate",
                badge_warranty: "1-Year Engine & Gearbox Warranty",
                badge_return: "7-Day Money-Back Guarantee",
                btn_compare: "Compare",
                compare_bar_title: "Compare",
                btn_clear_all: "Clear All",
                btn_compare_now: "Compare Now",
                compare_modal_title: "Vehicle Comparison",
                compare_added: "Added to comparison",
                compare_removed: "Removed from comparison",
                compare_max: "You can compare up to 3 vehicles only.",
                tradein_form_title: "Trade-In Valuation",
                tradein_form_sub: "Submit your vehicle details for a preliminary estimate within 24 hours.",
                form_lbl_brand: "Car Brand & Model",
                form_lbl_year: "Manufacturing Year",
                form_lbl_mile: "Mileage (km)",
                btn_req_val: "Request Estimate",
                tradein_note: "By submitting, you agree to allow our team to contact you.",
                tradein_success: "Your request has been received. Our team will contact you shortly!",

                fin_sec_title: "Estimated Finance Calculator",
                fin_sec_sub: "Plan your purchase with our transparent financing tools. Adjust parameters to find a monthly payment that fits your lifestyle.",
                fin_sec_price: "Vehicle Price (฿)",
                fin_sec_car: "Select Vehicle to Calculate Loan",
                fin_sec_down: "Down Payment",
                fin_sec_term: "Loan Term",
                fin_mo: "mo.",
                fin_sec_est: "Estimated Monthly Payment",
                fin_sec_note: "Based on flat interest rate",

                contact_title: "Experience the TPZOOMCAR Standard.",
                contact_sub: "Premium quality, verified trust, and exceptional service.",
                corp_label: "Corporate Profile",
                corp_head: "Redefining the pre-owned premium market.",
                corp_desc: "TPZOOMCAR stands at the forefront of the premium used car industry in Thailand.",
                trust_1_title: "Certified Guarantee",
                trust_1_desc: "1-Year full mechanical warranty & 7-day return policy.",
                trust_2_title: "Zero Accidents",
                trust_2_desc: "Strict 200-point inspection guarantees pristine structural integrity.",
                aftersales_title: "Premium After-Sales Services",
                as_1_title: "Certified Repair Center",
                as_1_desc: "State-of-the-art diagnostic tools and OEM parts.",
                as_2_title: "Premium Paint & Body Shop",
                as_2_desc: "Factory-grade paint matching and ceramic coating services.",
                contact_card_title: "Contact Us",
                call_us: "Call Us (24/7)",
                hq_address_title: "Headquarters",
                hq_address: "999 Ratchadaphisek Rd, Din Daeng, Bangkok 10400, Thailand",

                gallery_top_tag: "CURATED COLLECTIONS",
                gallery_top_title: "Browse by Luxury Category",
                gallery_btn_explore: "Explore Collection",
                
                hint_360: "Drag to explore interior",

                select_bank_label: "Select Partner Bank",
                selected_car_price_title: "Selected Car Price",
                doc_disclosure: "Please note that the calculations shown are preliminary. The final decision and approval of the loan amount must be based on thorough review by the relevant bank or financial institution.",
                doc_title: "Documents for Financing",
                doc_item_1: "Original ID card",
                doc_item_2: "Copy of household registration",
                doc_item_3: "Salary certificate or latest payslip.",
                doc_item_4: "Bank passbook showing transactions for the past 6 months."
            },
            th: {
                nav_home: "หน้าแรก", nav_products: "สินค้า", nav_compare_page: "เปรียบเทียบ", 
                nav_finance: "สินเชื่อ", nav_valuation: "ประเมินราคา", nav_contact: "ติดต่อ",
                nav_sedan: "รถเก๋ง", nav_suv: "รถครอบครัว", nav_ev: "รถไฟฟ้า", nav_support: "ติดต่อเรา",
                subnav_overview: "ภาพรวม", subnav_compare: "เปรียบเทียบ", btn_test_drive: "นัดทดลองขับ",
                hero_title: "TPZOOMCAR Pro.", hero_sub: "สภาพนางฟ้าคัดพิเศษ ในราคาที่คุณเอื้อมถึง",
                btn_view_inv: "ดูรถทั้งหมด", btn_learn_more: "ข้อมูลเพิ่มเติม",
                filter_title: "ค้นหารถที่ใช่สำหรับคุณ", filter_all: "รถทั้งหมด", filter_sedan: "รถเก๋ง", filter_suv: "รถครอบครัว", filter_ev: "รถไฟฟ้า",
                filter_hatch: "รถแฮทช์แบ็ก", filter_van: "รถตู้", filter_pickup: "รถกระบะ",
                card_buy: "จองสิทธิ์", card_view: "ดูรายละเอียด",
                badge_inspected: '<i class="fa-solid fa-check-circle mr-1"></i>ผ่านการตรวจ 200 จุด',
                
                spec_title_main: "ข้อมูลทางเทคนิคและประวัติรถ",
                spec_mileage: "เลขไมล์", spec_engine: "เครื่องยนต์และซีซี", spec_color: "สีตัวถังภายนอก", 
                spec_interior: "สีภายในห้องโดยสาร", spec_trans: "ระบบเกียร์", spec_fuel: "ประเภทน้ำมันเชื้อเพลิง",
                spec_drive: "ระบบขับเคลื่อน", spec_seats: "จำนวนที่นั่ง", spec_plate: "ป้ายทะเบียน",
                spec_warranty: "การรับประกันจาก TPZOOMCAR Protection", spec_chassis: "เลขตัวถังรถ (Chassis)",
                spec_location: "สาขาที่จัดแสดงรถ",
                
                btn_inspection: "ดูใบรายงานการตรวจสภาพรถ",
                calc_title: "ประเมินค่างวดเบื้องต้น", calc_down: "เงินดาวน์", calc_term: "ระยะเวลา (งวด)", calc_est: "ยอดผ่อนต่อเดือน",
                btn_book: "จองสิทธิ์และมัดจำออนไลน์ (฿5,000)", book_desc: "คืนเงินมัดจำเต็มจำนวน 100% ภายใน 48 ชั่วโมงหากเปลี่ยนใจ",
                type_Sedan: "รถเก๋ง", type_SUV: "รถครอบครัว", type_Electric: "รถไฟฟ้า", type_Premium: "พรีเมียม",
                type_Hatchback: "รถแฮทช์แบ็ก", type_Van: "รถตู้", type_Pickup: "รถกระบะ",
                no_results: "ไม่พบรถยนต์ที่ตรงกับเงื่อนไขการค้นหา",

                latest_arrivals_tag: "รถยนต์เข้าใหม่ล่าสุด",
                latest_arrivals_title: "เลือกชมรายการรถที่อัปเดตล่าสุด",
                quick_services_tag: "บริการและสิทธิประโยชน์พรีเมียม",
                quick_services_title: "ตอบโจทย์ทุกความต้องการเรื่องรถยนต์",

                ins_rep_title: "รายงานการรับรองการตรวจสภาพรถ 200 จุด",
                ins_rep_sub: "รถยนต์ทุกคันผ่านการตรวจประเมินอย่างเข้มข้นโดยวิศวกรผู้เชี่ยวชาญพร้อมเครื่องคอมพิวเตอร์วินิจฉัยละเอียด",
                ins_overall_score: "คะแนนสภาพรถโดยรวม",
                ins_grade_a: "(เกรด A มาตรฐานทองคำ)",
                ins_stat_1: "ตรวจระบบเครื่องยนต์ ระบบไฮบริด และระบบเกียร์สมบูรณ์",
                ins_stat_2: "รับประกันไม่มีโครงสร้างชนหนักหรือพริกคว่ำเด็ดขาด",
                ins_stat_3: "รับรองสภาพน้ำท่วม/จมน้ำ ปลอดภัย 100%",
                btn_done: "ปิด",
                ins_cat_1: "ระบบเครื่องยนต์และการวินิจฉัยไฟฟ้า",
                ins_chk_1_1: "ทดสอบการสแกนระบบ OBD และการทำงานของกล่อง ECU",
                ins_chk_1_2: "ตรวจสอบระดับของเหลวและความหนืดของน้ำมันเครื่อง",
                ins_chk_1_3: "ทดสอบระบบประจุไดชาร์จและไดสตาร์ท",
                ins_chk_1_4: "ค่าสถานะแบตเตอรี่ 12V เกิน 85% ตลอดอายุงาน",
                ins_cat_2: "โครงสร้างตัวถังและระบบสีภายนอก",
                ins_chk_2_1: "ตรวจสอบแนวรอยอาร์กและรอยเชื่อมจากโรงงานที่เสากลาง",
                ins_chk_2_2: "ตรวจสอบตำแหน่งการชนหรือดัดแปลงโครงสร้างอย่างรัดกุม",
                ins_chk_2_3: "วัดระดับชั้นสีหนาแน่นเทียบเท่ามาตรฐานเดิม",
                ins_chk_2_4: "ตรวจสอบยางขอบกระจกและขอบประตู ป้องกันน้ำเข้าสมบูรณ์",
                ins_cat_3: "ระบบช่วงล่าง โช้คอัพ และยาง",
                ins_chk_3_1: "ตรวจการรั่วซึมของโช้กอัพและอาการเสื่อมของบูชยาง",
                ins_chk_3_2: "ความหนาของจานเบรกและผ้าเบรกมาตรฐาน",
                ins_chk_3_3: "ท่อไอเสียและแผงกันความร้อนใต้ท้องรถไร้รอยผุ",
                ins_chk_3_4: "ยางรถยนต์แบรนด์แท้ (ดอกยางเหลือไม่ต่ำกว่า 70%)",

                booking_head: "จองสิทธิ์เพื่อล็อกรถยนต์ออนไลน์",
                booking_sub: "กรอกข้อมูลของคุณเพื่อจองคิวและล็อกรถคันนี้ไว้ 48 ชั่วโมง ชำระเงินมัดจำชั่วคราวเพียง ฿5,000",
                form_lbl_name: "ชื่อ - นามสกุล ของผู้จอง",
                form_lbl_phone: "เบอร์โทรศัพท์ติดต่อ",
                form_lbl_email: "อีเมลติดต่อ",
                form_lbl_date: "วันที่ต้องการเข้ามาดูรถและทำเอกสาร",
                form_lbl_time: "ช่วงเวลาที่ต้องการเข้าพบ",
                form_lbl_payment: "เลือกวิธีการชำระเงินจองสิทธิ์อย่างปลอดภัย",
                btn_submit_booking: "ยืนยันการชำระเงินจองและมัดจำ (฿5,000)",
                payment_secure_text: "🔒 การเชื่อมต่อปลอดภัย SSL ชำระเงินและล็อกรถทันที",
                book_success_head: "จองสิทธิ์สำเร็จและดำเนินการล็อกรถเรียบร้อย!",
                book_success_sub: "ระบบได้สร้างบัตรคิวจองแล้ว โปรดแสดงเอกสารนี้กับพนักงานเมื่อถึงสาขา",
                btn_receipt_dl: "บันทึกใบเสร็จมัดจำ",
                rec_booking_id: "เลขที่อ้างอิงการจอง:",
                rec_car: "รถยนต์รุ่นที่จอง:",
                rec_name: "ชื่อผู้จองสิทธิ์:",
                rec_phone: "เบอร์โทรศัพท์:",
                rec_date_time: "วันเวลาเข้าพบ:",
                rec_amount: "ยอดโอนเงินจองมัดจำ:",

                copied: "คัดลอกลิงก์ไปยังคลิปบอร์ดแล้ว!",
                reserved_msg: "เพิ่มคันนี้ในรายการโปรดแล้ว!",
                unreserved_msg: "ลบรถคันนี้ออกจากรายการโปรดแล้ว",
                fill_form_err: "โปรดระบุข้อมูลส่วนบุคคลให้ครบถ้วนในช่องป้อนข้อมูล",
                saved_receipt_msg: "บันทึกใบเสร็จลงยังอุปกรณ์เรียบร้อย!",

                info_warranty_title: "แพ็กเกจคุ้มครองดูแลลูกค้า",
                info_warranty_body: "มาตรฐานคุ้มครองจากศูนย์ TPZOOMCAR ประกันเครื่องและเกียร์สูงสุด 1 ปี หรือ 20,000 กม. ซ่อมบำรุงด้วยชิ้นส่วนอะไหล่แท้จากผู้ผลิตโดยตรง",

                tradein_title: "อัปเกรดรถใหม่ เทิร์นคันเก่าให้ได้ราคา",
                tradein_sub: "ประเมินราคารถยนต์คันเดิมของคุณอย่างรวดเร็ว และนำมาเป็นส่วนลดคันใหม่ที่ TPZOOMCAR ได้อย่างคุ้มค่าที่สุด",
                btn_get_estimate: "ประเมินราคารถของคุณ",
                badge_warranty: "รับประกันเครื่องยนต์และเกียร์ 1 ปีเต็ม",
                badge_return: "รับประกันคืนเงินภายใน 7 วัน",
                btn_compare: "เปรียบเทียบ",
                compare_bar_title: "เปรียบเทียบสเปก",
                btn_clear_all: "ล้างข้อมูล",
                btn_compare_now: "ดูเปรียบเทียบ",
                compare_modal_title: "เปรียบเทียบข้อมูลรถยนต์",
                compare_added: "เพิ่มลงในรายการเปรียบเทียบแล้ว",
                compare_removed: "นำออกจากรายการเปรียบเทียบ",
                compare_max: "สามารถเลือกเปรียบเทียบได้สูงสุด 3 คัน",
                tradein_form_title: "ฟอร์มประเมินราคารถเทิร์น",
                tradein_form_sub: "กรอกรายละเอียดรถของคุณ เพื่อรับการประเมินราคาเบื้องต้นภายใน 24 ชั่วโมง",
                form_lbl_brand: "ยี่ห้อและรุ่นรถ",
                form_lbl_year: "ปีที่ผลิต (ค.ศ.)",
                form_lbl_mile: "เลขไมล์โดยประมาณ (กม.)",
                btn_req_val: "ส่งข้อมูลประเมินราคา",
                tradein_note: "เมื่อกดยืนยัน ถือว่าท่านอนุญาตให้ทีมงานติดต่อกลับ",
                tradein_success: "ได้รับข้อมูลของคุณแล้ว ทีมงานจะติดต่อกลับโดยเร็วที่สุด!",

                fin_sec_title: "ประเมินค่างวดสินเชื่อเบื้องต้น",
                fin_sec_sub: "วางแผนการซื้อรถของคุณด้วยเครื่องมือคำนวณที่โปร่งใสของเรา ปรับค่างวดให้เหมาะสมกับไลฟ์สไตล์ของคุณ",
                fin_sec_price: "ราคารถยนต์ (฿)",
                fin_sec_car: "เลือกรุ่นรถเพื่อคำนวณเงินกู้สินเชื่อ",
                fin_sec_down: "เงินดาวน์",
                fin_sec_term: "ระยะเวลาผ่อน",
                fin_mo: "เดือน",
                fin_sec_est: "ยอดผ่อนต่อเดือนโดยประมาณ",
                fin_sec_note: "คำนวณจากอัตราดอกเบี้ยเบื้องต้นของธนาคาร",

                contact_title: "สัมผัสประสบการณ์ระดับ TPZOOMCAR",
                contact_sub: "คุณภาพพรีเมียม ความน่าเชื่อถือที่ตรวจสอบได้ และบริการที่เหนือระดับ",
                corp_label: "ข้อมูลองค์กร",
                corp_head: "ยกระดับมาตรฐานตลาดรถยนต์พรีเมียมมือสอง",
                corp_desc: "TPZOOMCAR เป็นผู้นำตลาดรถยนต์พรีเมียมมือสองในประเทศไทย",
                trust_1_title: "การันตีคุณภาพ",
                trust_1_desc: "รับประกันเครื่องยนต์และเกียร์ 1 ปีเต็ม พร้อมนโยบายคืนเงินใน 7 วัน",
                trust_2_title: "รับประกันไม่มีชนหนัก",
                trust_2_desc: "ผ่านการตรวจสอบ 200 จุด มั่นใจโครงสร้างตัวถังเดิมจากโรงงาน 100%",
                aftersales_title: "บริการหลังการขายแบบพรีเมียม",
                as_1_title: "ศูนย์บริการซ่อมบำรุงมาตรฐาน",
                as_1_desc: "เครื่องมือวินิจฉัยล้ำสมัย และใช้อะไหล่แท้ OEM สำหรับลูกค้าของเรา",
                as_2_title: "ศูนย์ทำสีและตัวถังพรีเมียม",
                as_2_desc: "ห้องพ่นสีมาตรฐานโรงงานเทียบเท่าศูนย์บริการ และบริการเคลือบแก้วเซรามิก",
                contact_card_title: "ติดต่อเรา",
                call_us: "โทรศัพท์ (ตลอด 24 ชม.)",
                hq_address_title: "สำนักงานใหญ่",
                hq_address: "999 ถนนรัชดาภิเษก เขตดินแดง กรุงเทพมหานคร 10400",

                gallery_top_tag: "คอลเลกชันรถยนต์หรูคัดพิเศษ",
                gallery_top_title: "เลือกชมรถตามประเภทไลฟ์สไตล์",
                gallery_btn_explore: "ดูรถประเภทนี้ทั้งหมด",
                
                hint_360: "ลากนิ้วหรือเมาส์เพื่อหมุนชมรอบห้องโดยสาร",

                select_bank_label: "เลือกธนาคารผู้จัดไฟแนนซ์",
                selected_car_price_title: "ราคารถยนต์ที่เลือก",
                doc_disclosure: "โปรดทราบว่าการคำนวณที่แสดงเป็นเพียงข้อมูลประเมินการเบื้องต้นเท่านั้น การพิจารณาอนุมัติวงเงินกู้ขั้นสุดท้ายและอัตราดอกเบี้ยที่แท้จริงจะขึ้นอยู่กับการพิจารณาและตรวจสอบประวัติเครดิตอย่างละเอียดของธนาคารหรือสถาบันการเงินที่เกี่ยวข้องโดยตรง",
                doc_title: "เอกสารที่ต้องใช้ในการจัดไฟแนนซ์",
                doc_item_1: "บัตรประชาชนตัวจริง (ต้องไม่หมดอายุ)",
                doc_item_2: "สำเนาทะเบียนบ้านหน้าปัจจุบัน",
                doc_item_3: "หนังสือรับรองเงินเดือน หรือสลิปเงินเดือนฉบับล่าสุด",
                doc_item_4: "สมุดบัญชีเงินฝากแสดงรายการย้อนหลัง 6 เดือนล่าสุด (Statement)"
            }
        };

        // Standard Dynamic State variables
        let currentLang = 'en';
        const PREMIUM_FALLBACK_IMAGE = 'https://images.unsplash.com/photo-1617788138017-80ad40651399?q=80&w=1200&auto=format&fit=crop';

        // Car model data pool
        const cars = [
            { 
                id: 1, brand: 'Honda', model: 'Civic e:HEV RS', year: 2023, price: 1150000, mileage: '15,000', type: 'Sedan', 
                specs: { 
                    engine: '2.0L Hybrid (1,993 cc)', 
                    color: 'Ignite Red Metallic', 
                    interior: 'Sport Black Leather with Red Stitching',
                    trans: 'e-CVT Automatic',
                    fuel: 'Hybrid / Petrol (เบนซิน-ไฮบริด)',
                    drive: 'FWD (ขับเคลื่อนล้อหน้า)',
                    seats: '5 Seats',
                    plate: '3ขข 4567 กรุงเทพฯ',
                    warranty: '1 Year / 20,000 km',
                    chassis: 'MRHFL17B3P41053X',
                    location: 'TPZOOMCAR Ratchada Branch (สาขารัชดา)'
                },
                images: [
                    'https://images.unsplash.com/photo-1605816988069-b11383b50719?q=80&w=1200&auto=format&fit=crop',
                    'https://images.unsplash.com/photo-1549317661-bd32c8ce0db2?q=80&w=1200&auto=format&fit=crop'
                ]
            },
            { 
                id: 2, brand: 'Tesla', model: 'Model 3 Long Range', year: 2022, price: 1690000, mileage: '22,000', type: 'Electric', 
                specs: { 
                    engine: 'Dual Motor Electric (346 HP)', 
                    color: 'Pearl White Multi-Coat', 
                    interior: 'Minimalist Premium Black Leather',
                    trans: '1-Speed Automatic',
                    fuel: '100% Electric (พลังงานไฟฟ้า 100%)',
                    drive: 'AWD (ขับเคลื่อน 4 ล้อตลอดเวลา)',
                    seats: '5 Seats',
                    plate: 'กพ 2228 กรุงเทพฯ',
                    warranty: 'Battery & Drive Unit 8 Years',
                    chassis: '5YJ3E1EBXNF122904',
                    location: 'TPZOOMCAR Srinakarin Branch (สาขาศรีนครินทร์)'
                },
                images: [
                    'https://images.unsplash.com/photo-1560958089-b8a1929cea89?q=80&w=1200&auto=format&fit=crop',
                    'https://images.unsplash.com/photo-1617704548623-340376564e68?q=80&w=1200&auto=format&fit=crop'
                ]
            },
            { 
                id: 3, brand: 'BMW', model: 'X3 xDrive20d M Sport', year: 2021, price: 2450000, mileage: '45,000', type: 'SUV', 
                specs: { 
                    engine: '2.0L Diesel TwinPower Turbo (190 HP)', 
                    color: 'Carbon Black Metallic', 
                    interior: 'Cognac Vernasca Leather with Contrast Stitching',
                    trans: '8-Speed Steptronic Automatic',
                    fuel: 'Diesel (ดีเซล)',
                    drive: 'xDrive AWD (ขับเคลื่อน 4 ล้ออัจฉริยะ)',
                    seats: '5 Seats',
                    plate: '9กศ 5431 กรุงเทพฯ',
                    warranty: '1 Year / 20,000 km',
                    chassis: 'WBATY71060L78401X',
                    location: 'TPZOOMCAR Ratchada Branch (สาขารัชดา)'
                },
                images: [
                    'https://images.unsplash.com/photo-1556189250-72ba954cfc2b?q=80&w=1200&auto=format&fit=crop'
                ]
            },
            { 
                id: 4, brand: 'Toyota', model: 'Camry 2.5 Premium Luxury', year: 2022, price: 1290000, mileage: '30,000', type: 'Sedan', 
                specs: { 
                    engine: '2.5L Dynamic Force Dual VVT-i (209 HP)', 
                    color: 'Attitude Black Mica', 
                    interior: 'Luxury Smooth Beige Leather',
                    trans: '8-Speed Automatic',
                    fuel: 'Petrol (เบนซิน)',
                    drive: 'FWD (ขับเคลื่อนล้อหน้า)',
                    seats: '5 Seats',
                    plate: '5ขต 1098 กรุงเทพฯ',
                    warranty: '1 Year / 20,000 km',
                    chassis: 'MHFK11FB6P502143Y',
                    location: 'TPZOOMCAR Srinakarin Branch (สาขาศรีนครินทร์)'
                },
                images: [
                    'https://images.unsplash.com/photo-1621007947382-d9c67ba5b9b7?q=80&w=1200&auto=format&fit=crop'
                ]
            },
            { 
                id: 5, brand: 'Mazda', model: 'Mazda 2 Hatchback Carbon', year: 2022, price: 590000, mileage: '18,000', type: 'Hatchback', 
                specs: { 
                    engine: '1.3L Skyactiv-G (93 HP)', 
                    color: 'Polymetal Gray', 
                    interior: 'Black Leather & Suede Sport Seats',
                    trans: '6-Speed Automatic',
                    fuel: 'Petrol (เบนซิน)',
                    drive: 'FWD (ขับเคลื่อนล้อหน้า)',
                    seats: '5 Seats',
                    plate: '8กม 1102 กรุงเทพฯ',
                    warranty: '1 Year / 20,000 km',
                    chassis: 'MM8DJ2HA6N053311X',
                    location: 'TPZOOMCAR Srinakarin Branch (สาขาศรีนครินทร์)'
                },
                images: [
                    'https://images.unsplash.com/photo-1618843479313-40f8afb4b4d8?q=80&w=1200&auto=format&fit=crop'
                ]
            },
            { 
                id: 6, brand: 'Toyota', model: 'Alphard 2.5 Executive', year: 2021, price: 3190000, mileage: '54,000', type: 'Van', 
                specs: { 
                    engine: '2.5L Hybrid Dual VVT-i', 
                    color: 'Black Premium Pearl', 
                    interior: 'Beige Premium Nappa Leather with Ottoman',
                    trans: 'E-CVT Automatic',
                    fuel: 'Hybrid / Petrol (เบนซิน-ไฮบริด)',
                    drive: 'AWD (ขับเคลื่อน 4 ล้อ)',
                    seats: '7 Seats',
                    plate: '7กง 9988 กรุงเทพฯ',
                    warranty: '1 Year / 20,000 km',
                    chassis: 'AHY30-11239048X',
                    location: 'TPZOOMCAR Ratchada Branch (สาขารัชดา)'
                },
                images: [
                    'https://images.unsplash.com/photo-1619550841016-2474f87ec9e8?q=80&w=1200&auto=format&fit=crop'
                ]
            },
            { 
                id: 7, brand: 'Toyota', model: 'Hilux Revo Rocco 2.8', year: 2023, price: 920000, mileage: '28,000', type: 'Pickup', 
                specs: { 
                    engine: '2.8L GD Efficient Boost (204 HP)', 
                    color: 'Oxide Bronze Metallic', 
                    interior: 'Premium Black Synthetic Leather with Rocco Badge',
                    trans: '6-Speed Sequential Shift Automatic',
                    fuel: 'Diesel (ดีเซล)',
                    drive: '4WD (ขับเคลื่อนสี่ล้อ)',
                    seats: '4 Seats (Double Cab)',
                    plate: '3ขด 8872 กรุงเทพฯ',
                    warranty: '1 Year / 20,000 km',
                    chassis: 'MHFK11FB6P502123A',
                    location: 'TPZOOMCAR Ratchada Branch (สาขารัชดา)'
                },
                images: [
                    'https://images.unsplash.com/photo-1533473359331-0135ef1b58bf?q=80&w=1200&auto=format&fit=crop'
                ]
            }
        ];

        // Major Partner Banks details
        const banksList = [
            { id: 'scb', shortName: 'SCB', fullNameEN: 'Siam Commercial Bank', fullNameTH: 'ธนาคารไทยพาณิชย์', color: '#4e2a84', icon: 'fa-building-columns', rate: 2.79 },
            { id: 'krungsri', shortName: 'Krungsri', fullNameEN: 'Krungsri Auto', fullNameTH: 'กรุงศรี ออโต้', color: '#fbc02d', icon: 'fa-car-side', rate: 2.59 },
            { id: 'kbank', shortName: 'KBANK', fullNameEN: 'Kasikornbank', fullNameTH: 'ธนาคารกสิกรไทย', color: '#138f2d', icon: 'fa-wallet', rate: 2.69 },
            { id: 'thanachart', shortName: 'ttb (Thanachart)', fullNameEN: 'ttb Thanachart', fullNameTH: 'ทีทีบี (ธนชาต)', color: '#0056b3', icon: 'fa-shield-halved', rate: 2.49 }
        ];

        // Curated Categories with Banner URLs
        const GALLERY_CATEGORIES = [
            {
                type: 'Sedan',
                img: 'https://diuqmgrafftughmanaid.supabase.co/storage/v1/object/public/Banner%20Ads/Banner-1.jpg',
                en: { title: 'Premium Sedan', tagline: 'Experience sleek efficiency and refined control.' },
                th: { title: 'รถเก๋งหรูพรีเมียม', tagline: 'สัมผัสความคล่องตัวที่เรียบหรู พร้อมความประหยัดเหนือระดับ' }
            },
            {
                type: 'Hatchback',
                img: 'https://diuqmgrafftughmanaid.supabase.co/storage/v1/object/public/Banner%20Ads/Banner-2.jpg',
                en: { title: 'Sport Hatchback', tagline: 'Compact agility tailored for dynamic city living.' },
                th: { title: 'แฮทช์แบ็กสปอร์ต', tagline: 'ความคล่องตัวสไตล์สปอร์ต ออกแบบมาเพื่อชีวิตเมืองที่คล่องแคล่ว' }
            },
            {
                type: 'SUV',
                img: 'https://diuqmgrafftughmanaid.supabase.co/storage/v1/object/public/Banner%20Ads/Banner-3.jpg',
                en: { title: 'Family SUV & MPV', tagline: 'Unmatched spaciousness for family road trips.' },
                th: { title: 'รถอเนกประสงค์หรู', tagline: 'ห้องโดยสารกว้างขวาง เหมาะสำหรับทุกการเดินทางของครอบครัว' }
            },
            {
                type: 'Van',
                img: 'https://diuqmgrafftughmanaid.supabase.co/storage/v1/object/public/Banner%20Ads/Banner-4.jpg',
                en: { title: 'VIP Class Van', tagline: 'First-class luxury, privacy and absolute comfort.' },
                th: { title: 'รถตู้ระดับผู้บริหาร', tagline: 'ความหรูหราระดับเฟิร์สคลาส ความเป็นส่วนตัวและความสบายสูงสุด' }
            },
            {
                type: 'Pickup',
                img: 'https://diuqmgrafftughmanaid.supabase.co/storage/v1/object/public/Banner%20Ads/Banner-5.jpg',
                en: { title: 'Premium Pickup', tagline: 'High-performance capability for any adventure.' },
                th: { title: 'รถกระบะพันธุ์แกร่ง', tagline: 'สมรรถนะพลังงานสูง ทนทาน พร้อมลุยไปกับคุณทุกเส้นทาง' }
            }
        ];

        // State parameters
        let currentFilter = 'All';
        let currentTerm = 48;
        let selectedCarPrice = 0;
        let activeImageIndex = 0;
        let activeCarImages = [];
        let currentSelectedCar = null;
        let activeGalleryIndex = 0;
        let compareList = [];

        let selectedBankId = 'krungsri';
        let selectedBankRate = 2.59;

        let scene360, camera360, renderer360, mesh360;
        let is360Running = false;
        let animationFrameId360 = null;

        // Global DOM bindings assigned inside onload
        let modal, insModal, bookModal;

        const formatter = new Intl.NumberFormat('th-TH');
    </script>

    <script>
        /* Virtual Page Navigation Core Router */
        function navigateToPage(pageId) {
            if (pageId === 'compare') {
                handleNavCompare();
                return;
            }

            // Hide all views
            document.querySelectorAll('.page-view').forEach(view => {
                view.classList.add('hidden');
            });
            
            // Show targeted view
            const activeView = document.getElementById(`view-${pageId}`);
            if (activeView) {
                activeView.classList.remove('hidden');
                activeView.classList.remove('fade-in');
                void activeView.offsetWidth; // Trigger reflow
                activeView.classList.add('fade-in');
            }

            // Sync Desktop Nav Links Highlights
            document.querySelectorAll('.nav-tab-link').forEach(link => {
                if (link.getAttribute('data-page-target') === pageId) {
                    link.classList.add('text-apple-primary', 'font-semibold');
                    link.classList.remove('text-white');
                } else {
                    link.classList.remove('text-apple-primary', 'font-semibold');
                    link.classList.add('text-white');
                }
            });

            // Trigger specific page actions
            if (pageId === 'finance') {
                initPremiumCustomSelector();
            }

            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        // Mobile Toggle Actions
        function toggleMobileMenu() {
            const menu = document.getElementById('mobileMenu');
            const icon = document.getElementById('hamburgerIcon');
            if (menu.classList.contains('translate-x-full')) {
                menu.classList.remove('translate-x-full');
                icon.className = "fa-solid fa-xmark text-lg";
                document.body.style.overflow = 'hidden';
            } else {
                menu.classList.add('translate-x-full');
                icon.className = "fa-solid fa-bars text-lg";
                document.body.style.overflow = 'auto';
            }
        }

        function navigateToMobilePage(pageId) {
            toggleMobileMenu();
            navigateToPage(pageId);
        }

        function handleMobileCompare() {
            toggleMobileMenu();
            handleNavCompare();
        }

        // Toggle Language Translation Core Engine
        function toggleLang() {
            currentLang = currentLang === 'en' ? 'th' : 'en';
            document.getElementById('langBtn').innerText = currentLang === 'en' ? 'TH' : 'EN';
            document.getElementById('mobileNavLangText').innerText = currentLang === 'en' ? 'TH' : 'EN';
            
            const mBtn = document.getElementById('mobileLangBtn');
            if (mBtn) mBtn.innerText = currentLang === 'en' ? 'EN / TH' : 'EN / TH';

            applyTranslations();
            renderGrid(getFilteredCars());
            renderAtherosGallery();
            renderLatestCarsSlider();
            
            if (!document.getElementById('view-finance').classList.contains('hidden')) {
                initPremiumCustomSelector();
            }
        }

        function applyTranslations() {
            const dict = i18n[currentLang];
            document.querySelectorAll('[data-i18n]').forEach(el => {
                const key = el.getAttribute('data-i18n');
                if (dict[key]) el.innerHTML = dict[key];
            });
            
            if (modal && !modal.classList.contains('hidden')) {
                calculateLoan();
            }
        }
    </script>

    <script>
        function getFilteredCars() {
            const query = document.getElementById('searchInput').value.toLowerCase();
            return cars.filter(car => {
                const matchSearch = car.brand.toLowerCase().includes(query) || car.model.toLowerCase().includes(query);
                const matchFilter = currentFilter === 'All' || car.type === currentFilter;
                return matchSearch && matchFilter;
            });
        }

        function filterCars() {
            renderGrid(getFilteredCars());
        }

        function setFilter(type) {
            currentFilter = type;
            document.querySelectorAll('.filter-chip').forEach(chip => {
                const chipText = chip.getAttribute('onclick');
                if (chipText && chipText.includes(type)) {
                    chip.classList.remove('bg-apple-canvas', 'text-apple-ink', 'border');
                    chip.classList.add('bg-apple-ink', 'text-white');
                } else {
                    chip.classList.remove('bg-apple-ink', 'text-white');
                    chip.classList.add('bg-apple-canvas', 'text-apple-ink', 'border', 'border-apple-hairline');
                }
            });
            filterCars();
        }

        function renderGrid(data) {
            const grid = document.getElementById('carGrid');
            if (!grid) return;
            grid.innerHTML = '';
            const dict = i18n[currentLang];

            if(data.length === 0) {
                grid.innerHTML = `<div class="col-span-full text-center text-apple-ink-muted-48 text-body-apple py-10">${dict.no_results}</div>`;
                return;
            }

            data.forEach(car => {
                const card = document.createElement('div');
                card.className = 'bg-apple-canvas rounded-[18px] border border-apple-hairline p-6 flex flex-col hover:shadow-lg transition-shadow cursor-pointer group relative';
                card.onclick = () => openModal(car);
                
                const localizedType = dict[`type_${car.type}`] || car.type;
                const isCompared = compareList.includes(car.id);
                const compareBtnClass = isCompared ? 'bg-apple-primary text-white' : 'bg-white/80 text-apple-ink hover:bg-apple-primary hover:text-white';
                const coverImage = (car.images && car.images[0]) ? car.images[0] : PREMIUM_FALLBACK_IMAGE;

                card.innerHTML = `
                    <div class="w-full aspect-[4/3] rounded-[8px] overflow-hidden mb-6 bg-apple-parchment flex items-center justify-center relative">
                        <button onclick="event.stopPropagation(); toggleCompare(${car.id})" class="absolute top-3 left-3 ${compareBtnClass} backdrop-blur-md p-2 rounded-full w-8 h-8 flex items-center justify-center transition-colors shadow-sm z-10 animate-none" title="${dict.btn_compare || 'Compare'}">
                            <i class="fa-solid fa-code-compare text-[10px]"></i>
                        </button>
                        <img src="${coverImage}" alt="${car.model}" class="w-full h-full object-cover mix-blend-multiply group-hover:scale-105 transition-transform duration-500 animate-none drop-shadow-product" loading="lazy" onerror="this.src='${PREMIUM_FALLBACK_IMAGE}'">
                        ${car.images.length > 1 ? `<div class="absolute bottom-2 right-2 bg-black/50 text-white text-[10px] px-2 py-1 rounded-full backdrop-blur-md font-sf-text"><i class="fa-regular fa-images mr-1"></i>${car.images.length}</div>` : ''}
                    </div>
                    <div class="text-caption font-semibold text-apple-primary mb-1 uppercase tracking-wider">${car.year}</div>
                    <h3 class="text-body-strong text-apple-ink mb-1 truncate">${car.brand} ${car.model}</h3>
                    <div class="text-body-apple text-apple-ink mb-4 font-semibold">฿${formatter.format(car.price)}</div>
                    
                    <div class="flex gap-2 text-fine-print text-apple-ink-muted-48 mb-6">
                        <span class="bg-apple-parchment px-2 py-1 rounded-md"><i class="fa-solid fa-gauge mr-1"></i>${car.mileage} km</span>
                        <span class="bg-apple-parchment px-2 py-1 rounded-md">${localizedType}</span>
                    </div>

                    <div class="mt-auto pt-4 border-t border-apple-divider flex justify-between items-center">
                        <span class="text-body-apple text-apple-primary group-hover:underline font-semibold">${dict.card_view}</span>
                        <button class="bg-apple-surface-pearl text-apple-ink-muted-80 border-[3px] border-apple-divider px-4 py-1.5 rounded-[11px] text-caption btn-active group-hover:border-apple-primary group-hover:text-apple-primary transition-colors font-semibold">
                            ${dict.card_buy}
                        </button>
                    </div>
                `;
                grid.appendChild(card);
            });
        }

        function renderLatestCarsSlider() {
            const slider = document.getElementById('latestCarsSlider');
            if (!slider) return;
            slider.innerHTML = '';
            
            const latestFive = [...cars].sort((a, b) => b.year - a.year).slice(0, 5);
            const dict = i18n[currentLang];

            latestFive.forEach(car => {
                const card = document.createElement('div');
                card.className = 'snap-start shrink-0 w-[80vw] sm:w-[320px] md:w-[350px] bg-apple-canvas rounded-[18px] border border-apple-hairline p-5 hover:shadow-lg transition-shadow cursor-pointer group relative';
                card.onclick = () => openModal(car);

                const localizedType = dict[`type_${car.type}`] || car.type;
                const coverImage = (car.images && car.images[0]) ? car.images[0] : PREMIUM_FALLBACK_IMAGE;

                card.innerHTML = `
                    <div class="w-full aspect-[4/3] rounded-[8px] overflow-hidden mb-4 bg-apple-parchment flex items-center justify-center relative">
                        <img src="${coverImage}" alt="${car.model}" class="w-full h-full object-cover mix-blend-multiply group-hover:scale-105 transition-transform duration-500 drop-shadow-product" loading="lazy" onerror="this.src='${PREMIUM_FALLBACK_IMAGE}'">
                    </div>
                    <div class="text-caption font-semibold text-apple-primary mb-0.5 uppercase tracking-wider">${car.year}</div>
                    <h3 class="text-body-strong text-apple-ink mb-1 truncate">${car.brand} ${car.model}</h3>
                    <div class="text-body-apple text-apple-ink mb-3 font-semibold">฿${formatter.format(car.price)}</div>
                    
                    <div class="flex gap-2 text-fine-print text-apple-ink-muted-48 mb-4">
                        <span class="bg-apple-parchment px-2 py-0.5 rounded-md"><i class="fa-solid fa-gauge mr-1"></i>${car.mileage} km</span>
                        <span class="bg-apple-parchment px-2 py-0.5 rounded-md">${localizedType}</span>
                    </div>

                    <div class="mt-auto pt-3 border-t border-apple-divider flex justify-between items-center">
                        <span class="text-caption text-apple-primary group-hover:underline font-semibold">${dict.card_view}</span>
                        <i class="fa-solid fa-arrow-right text-apple-primary transform group-hover:translate-x-1 transition-transform"></i>
                    </div>
                `;
                slider.appendChild(card);
            });
        }

        function scrollLatestCars(direction) {
            const container = document.getElementById('latestCarsSlider');
            if (container) {
                const scrollAmount = container.clientWidth * 0.8 * direction;
                container.scrollBy({ left: scrollAmount, behavior: 'smooth' });
            }
        }

        function scrollEditorial(direction) {
            const container = document.getElementById('editorialScroll');
            if (container) {
                const scrollAmount = container.clientWidth * 0.8 * direction;
                container.scrollBy({ left: scrollAmount, behavior: 'smooth' });
            }
        }
    </script>

    <script>
        function renderAtherosGallery() {
            const container = document.getElementById('athFlexGallery');
            const dotsContainer = document.getElementById('athGalleryDots');
            if (!container || !dotsContainer) return;

            container.innerHTML = '';
            dotsContainer.innerHTML = '';
            const dict = i18n[currentLang];

            GALLERY_CATEGORIES.forEach((cat, index) => {
                const locale = cat[currentLang];
                
                const item = document.createElement('div');
                item.className = `ath-gallery-item ${index === activeGalleryIndex ? 'active' : ''}`;
                item.setAttribute('onclick', `setGalleryActive(${index})`);
                
                item.innerHTML = `
                    <img src="${cat.img}" alt="${locale.title}" class="w-full h-full object-cover opacity-95 transition-transform duration-500 hover:scale-102" onerror="this.src='${PREMIUM_FALLBACK_IMAGE}'">
                    <div class="ath-gallery-content">
                        <span class="ath-title-vertical text-sf-display">${locale.title}</span>
                        
                        <div class="ath-active-content flex-col items-start w-full">
                            <div class="bg-white/90 backdrop-blur-lg border border-white/40 p-4 sm:p-5 rounded-[18px] shadow-[0_8px_30px_rgba(0,0,0,0.06)] w-full text-left">
                                <span class="text-[10px] text-apple-primary uppercase tracking-widest font-semibold block mb-1">${cat.type} Collection</span>
                                <h3 class="text-lg sm:text-xl font-bold text-apple-ink tracking-tight leading-none mb-1">${locale.title}</h3>
                                <p class="text-xs text-apple-ink-muted-80 max-w-[400px] mb-3 leading-normal">${locale.tagline}</p>
                                <button onclick="exploreCategoryDirect('${cat.type}', event)" class="bg-apple-primary text-white text-xs px-5 py-2 rounded-full btn-active font-semibold shadow-sm flex items-center gap-1.5 hover:bg-apple-primary-focus transition-colors">
                                    <span>${dict.gallery_btn_explore}</span> <i class="fa-solid fa-chevron-right text-[10px]"></i>
                                </button>
                            </div>
                        </div>
                    </div>
                `;
                container.appendChild(item);

                const dot = document.createElement('button');
                dot.className = `w-2 h-2 rounded-full transition-all duration-300 ${index === activeGalleryIndex ? 'bg-apple-primary w-6' : 'bg-apple-hairline hover:bg-apple-ink-muted-80'}`;
                dot.setAttribute('onclick', `setGalleryActive(${index})`);
                dot.setAttribute('aria-label', `Navigate to category ${index + 1}`);
                dotsContainer.appendChild(dot);
            });
        }

        function setGalleryActive(index) {
            activeGalleryIndex = index;
            renderAtherosGallery();
        }

        function navigateGallery(direction) {
            let nextIndex = activeGalleryIndex + direction;
            if (nextIndex < 0) nextIndex = GALLERY_CATEGORIES.length - 1;
            if (nextIndex >= GALLERY_CATEGORIES.length) nextIndex = 0;
            setGalleryActive(nextIndex);
        }

        function exploreCategoryDirect(categoryType, event) {
            if (event) event.stopPropagation();
            navigateToPage('products');
            setFilter(categoryType);
            
            const filterSec = document.getElementById('inventory');
            if (filterSec) {
                filterSec.scrollIntoView({ behavior: 'smooth' });
            }
        }
    </script>

    <script>
        function openModal(car) {
            currentSelectedCar = car;
            selectedCarPrice = car.price;
            activeCarImages = car.images;
            activeImageIndex = 0;
            
            updateCarouselUI();
            
            document.getElementById('modalYear').innerText = car.year;
            document.getElementById('modalTitle').innerText = `${car.brand} ${car.model}`;
            document.getElementById('modalPrice').innerText = `฿${formatter.format(car.price)}`;
            document.getElementById('modalMileage').innerText = `${car.mileage} km`;
            
            document.getElementById('modalEngine').innerText = car.specs.engine;
            document.getElementById('modalColor').innerText = car.specs.color;
            document.getElementById('modalInterior').innerText = car.specs.interior;
            document.getElementById('modalTrans').innerText = car.specs.trans;
            document.getElementById('modalFuel').innerText = car.specs.fuel;
            document.getElementById('modalDrive').innerText = car.specs.drive;
            document.getElementById('modalSeats').innerText = car.specs.seats;
            document.getElementById('modalPlate').innerText = car.specs.plate;
            document.getElementById('modalWarranty').querySelector('span').innerText = car.specs.warranty;
            document.getElementById('modalChassis').innerText = car.specs.chassis;
            document.getElementById('modalLocation').innerText = car.specs.location;
            
            toggleMediaMode('gallery');

            modal.classList.remove('hidden');
            void modal.offsetWidth; // trigger reflow
            modal.classList.remove('opacity-0');
            document.getElementById('modalContent').classList.remove('scale-95');
            
            document.getElementById('downPayment').value = 20;
            setTerm(48);
            
            document.body.style.overflow = 'hidden'; 
        }

        function closeModal() {
            modal.classList.add('opacity-0');
            document.getElementById('modalContent').classList.add('scale-95');
            stop360InteriorViewer();
            setTimeout(() => {
                modal.classList.add('hidden');
                document.body.style.overflow = 'auto';
            }, 300);
        }

        /* Procedural Car Cabin Equirectangular Panorama Generator */
        function generateProceduralInterior(car, canvas) {
            const ctx = canvas.getContext('2d');
            const w = canvas.width;
            const h = canvas.height;
            
            ctx.fillStyle = '#0d0e12';
            ctx.fillRect(0, 0, w, h);
            
            ctx.strokeStyle = 'rgba(255, 255, 255, 0.02)';
            ctx.lineWidth = 1;
            for(let y=0; y<h; y += h/12) {
                ctx.beginPath(); ctx.moveTo(0, y); ctx.lineTo(w, y); ctx.stroke();
            }
            for(let x=0; x<w; x += w/24) {
                ctx.beginPath(); ctx.moveTo(x, 0); ctx.lineTo(x, h); ctx.stroke();
            }
            
            let ambientColor = '#0066cc';
            if (car.brand === 'BMW') ambientColor = '#ff5500';
            if (car.brand === 'Tesla') ambientColor = '#00f0ff';
            if (car.brand === 'Toyota' && car.model.includes('Alphard')) ambientColor = '#9a33ff';
            if (car.brand === 'Toyota' && car.model.includes('Hilux')) ambientColor = '#10d060';
            if (car.brand === 'Mazda') ambientColor = '#e60020';
            
            const cx = w / 2;
            const cy = h / 2 - 40;
            
            // Windshield Outline
            ctx.strokeStyle = 'rgba(255, 255, 255, 0.12)';
            ctx.lineWidth = 3;
            ctx.beginPath();
            ctx.moveTo(cx - 320, cy - 110);
            ctx.lineTo(cx + 320, cy - 110);
            ctx.quadraticCurveTo(cx + 400, cy + 30, cx + 460, cy + 100);
            ctx.lineTo(cx - 460, cy + 100);
            ctx.quadraticCurveTo(cx - 400, cy + 30, cx - 320, cy - 110);
            ctx.stroke();
            
            let gradSky = ctx.createRadialGradient(cx, cy - 160, 40, cx, cy - 160, 360);
            gradSky.addColorStop(0, 'rgba(0, 100, 220, 0.12)');
            gradSky.addColorStop(1, 'rgba(0, 0, 0, 0)');
            ctx.fillStyle = gradSky;
            ctx.beginPath();
            ctx.arc(cx, cy - 50, 240, 0, Math.PI * 2);
            ctx.fill();
            
            ctx.fillStyle = 'rgba(255, 255, 255, 0.4)';
            for(let i=0; i<25; i++) {
                let sx = cx - 220 + (Math.sin(i) * 200);
                let sy = cy - 180 + (Math.cos(i) * 60);
                ctx.fillRect(sx, sy, 1.5, 1.5);
            }
            
            // Dashboard
            ctx.fillStyle = '#16181f';
            ctx.fillRect(cx - 520, cy + 100, 1040, 130);
            
            ctx.strokeStyle = ambientColor;
            ctx.shadowColor = ambientColor;
            ctx.shadowBlur = 12;
            ctx.lineWidth = 4;
            ctx.beginPath();
            ctx.moveTo(cx - 480, cy + 100);
            ctx.lineTo(cx + 480, cy + 100);
            ctx.stroke();
            ctx.shadowBlur = 0;
            
            // Right Hand Drive Steering Wheel
            const swx = cx + 210;
            const swy = cy + 145;
            
            ctx.strokeStyle = '#242732';
            ctx.lineWidth = 15;
            ctx.beginPath();
            ctx.moveTo(swx, swy);
            ctx.lineTo(swx - 20, swy + 80);
            ctx.stroke();
            
            ctx.strokeStyle = '#121318';
            ctx.lineWidth = 14;
            ctx.beginPath();
            ctx.arc(swx, swy, 68, 0, Math.PI * 2);
            ctx.stroke();
            
            ctx.strokeStyle = '#606470';
            ctx.lineWidth = 2.5;
            ctx.beginPath();
            ctx.arc(swx, swy, 59, 0, Math.PI * 2);
            ctx.stroke();
            
            ctx.fillStyle = '#1c1d24';
            ctx.beginPath();
            ctx.arc(swx, swy, 20, 0, Math.PI * 2);
            ctx.fill();
            
            ctx.strokeStyle = '#1c1d24';
            ctx.lineWidth = 12;
            ctx.beginPath();
            ctx.moveTo(swx - 62, swy); ctx.lineTo(swx + 62, swy);
            ctx.moveTo(swx, swy); ctx.lineTo(swx, swy + 58);
            ctx.stroke();
            
            // Center Screen Console
            ctx.fillStyle = '#06070a';
            ctx.fillRect(cx - 65, cy + 65, 130, 65);
            ctx.strokeStyle = '#323642';
            ctx.lineWidth = 2.5;
            ctx.strokeRect(cx - 65, cy + 65, 130, 65);
            
            ctx.fillStyle = 'rgba(255, 255, 255, 0.04)';
            ctx.fillRect(cx - 60, cy + 70, 120, 55);
            
            ctx.strokeStyle = ambientColor;
            ctx.lineWidth = 2.5;
            ctx.beginPath();
            ctx.moveTo(cx - 45, cy + 105);
            ctx.quadraticCurveTo(cx - 15, cy + 85, cx + 15, cy + 102);
            ctx.lineTo(cx + 40, cy + 88);
            ctx.stroke();
            
            ctx.fillStyle = '#ffffff';
            ctx.font = '8px monospace';
            ctx.fillText("10:45", cx - 52, cy + 81);
            ctx.fillStyle = ambientColor;
            ctx.fillText("MAP", cx + 24, cy + 81);
            
            // Seats Outline
            ctx.fillStyle = '#1b1d24';
            ctx.beginPath();
            ctx.moveTo(cx - 310, cy + 150);
            ctx.quadraticCurveTo(cx - 260, cy + 90, cx - 210, cy + 150);
            ctx.closePath();
            ctx.fill();
            ctx.strokeStyle = 'rgba(255, 255, 255, 0.08)';
            ctx.stroke();
            
            ctx.fillStyle = '#13141a';
            ctx.beginPath();
            ctx.arc(cx - 260, cy + 80, 20, 0, Math.PI * 2);
            ctx.fill();
            ctx.stroke();
            
            ctx.beginPath();
            ctx.arc(cx + 210, cy + 80, 20, 0, Math.PI * 2);
            ctx.fill();
            ctx.stroke();
            
            // Rear view
            ctx.fillStyle = '#0f1014';
            ctx.fillRect(0, cy + 90, 210, 180);
            ctx.fillRect(w - 210, cy + 90, 210, 180);
            ctx.strokeStyle = 'rgba(255, 255, 255, 0.04)';
            ctx.strokeRect(0, cy + 90, 210, 180);
            ctx.strokeRect(w - 210, cy + 90, 210, 180);
            
            // Sunroof
            ctx.fillStyle = '#050608';
            ctx.fillRect(cx - 180, 20, 360, 90);
            ctx.strokeStyle = 'rgba(255, 255, 255, 0.1)';
            ctx.strokeRect(cx - 180, 20, 360, 90);
            
            let gradSunroof = ctx.createLinearGradient(cx, 20, cx, 110);
            gradSunroof.addColorStop(0, 'rgba(0, 80, 180, 0.25)');
            gradSunroof.addColorStop(1, 'rgba(0, 0, 0, 0)');
            ctx.fillStyle = gradSunroof;
            ctx.fillRect(cx - 178, 22, 356, 86);
            
            ctx.fillStyle = 'rgba(255, 255, 255, 0.3)';
            ctx.beginPath();
            ctx.arc(cx - 50, 60, 1, 0, Math.PI*2);
            ctx.arc(cx + 80, 50, 1, 0, Math.PI*2);
            ctx.fill();
            
            ctx.fillStyle = 'rgba(255, 255, 255, 0.35)';
            ctx.font = '9px monospace';
            ctx.fillText(`${car.brand.toUpperCase()} PREMIUM COCKPIT 360°`, cx - 100, cy + 40);
        }

        function toggleMediaMode(mode) {
            const galleryContainer = document.getElementById('galleryContainer');
            const viewer360 = document.getElementById('viewer360');
            const tabGallery = document.getElementById('mediaTabGallery');
            const tab360 = document.getElementById('mediaTab360');
            const carouselDots = document.getElementById('carouselDots');
            const tip360 = document.getElementById('tip360');

            if (mode === '360') {
                galleryContainer.classList.add('hidden');
                viewer360.classList.remove('hidden');
                carouselDots.classList.add('hidden');
                
                tip360.classList.remove('opacity-0');
                tip360.classList.add('opacity-100');
                
                tabGallery.className = "px-4 py-1.5 rounded-full text-xs font-semibold text-apple-ink hover:text-apple-primary transition-all btn-active";
                tab360.className = "px-4 py-1.5 rounded-full text-xs font-semibold bg-white text-apple-ink shadow-sm transition-all btn-active";

                start360InteriorViewer();
            } else {
                galleryContainer.classList.remove('hidden');
                viewer360.classList.add('hidden');
                carouselDots.classList.remove('hidden');
                
                tip360.classList.add('opacity-0');
                tip360.classList.remove('opacity-100');

                tabGallery.className = "px-4 py-1.5 rounded-full text-xs font-semibold bg-white text-apple-ink shadow-sm transition-all btn-active";
                tab360.className = "px-4 py-1.5 rounded-full text-xs font-semibold text-apple-ink hover:text-apple-primary-on-dark transition-all flex items-center gap-1.5 btn-active";

                stop360InteriorViewer();
            }
        }

        function start360InteriorViewer() {
            if (!currentSelectedCar) return;
            
            const container = document.getElementById('viewer360');
            if (!container) return;

            container.innerHTML = '';
            stop360InteriorViewer();

            const pCanvas = document.createElement('canvas');
            pCanvas.width = 2048;
            pCanvas.height = 1024;
            generateProceduralInterior(currentSelectedCar, pCanvas);

            scene360 = new THREE.Scene();
            camera360 = new THREE.PerspectiveCamera(75, container.clientWidth / container.clientHeight, 1, 1100);
            camera360.target = new THREE.Vector3(0, 0, 0);

            const geometry = new THREE.SphereGeometry(500, 60, 40);
            geometry.scale(-1, 1, 1);

            const texture = new THREE.CanvasTexture(pCanvas);
            const material = new THREE.MeshBasicMaterial({ map: texture });
            
            mesh360 = new THREE.Mesh(geometry, material);
            scene360.add(mesh360);

            renderer360 = new THREE.WebGLRenderer({ antialias: true, alpha: false });
            renderer360.setPixelRatio(Math.min(window.devicePixelRatio, 2));
            renderer360.setSize(container.clientWidth, container.clientHeight);
            container.appendChild(renderer360.domElement);

            let isUserInteracting = false,
                onPointerDownMouseX = 0, onPointerDownMouseY = 0,
                lon = 180, onPointerDownLon = 0,
                lat = 0, onPointerDownLat = 0,
                phi = 0, theta = 0;

            container.addEventListener('pointerdown', onPointerDown);
            container.addEventListener('pointermove', onPointerMove);
            window.addEventListener('pointerup', onPointerUp);
            
            container.addEventListener('touchstart', onTouchStart, { passive: true });
            container.addEventListener('touchmove', onTouchMove, { passive: true });
            container.addEventListener('touchend', onTouchEnd);

            function onPointerDown(event) {
                isUserInteracting = true;
                onPointerDownMouseX = event.clientX;
                onPointerDownMouseY = event.clientY;
                onPointerDownLon = lon;
                onPointerDownLat = lat;
                
                const tip = document.getElementById('tip360');
                if (tip) tip.classList.add('opacity-0');
            }

            function onPointerMove(event) {
                if (isUserInteracting === true) {
                    lon = (onPointerDownMouseX - event.clientX) * 0.16 + onPointerDownLon;
                    lat = (event.clientY - onPointerDownMouseY) * 0.16 + onPointerDownLat;
                }
            }

            function onPointerUp() {
                isUserInteracting = false;
            }

            function onTouchStart(event) {
                if (event.touches.length === 1) {
                    isUserInteracting = true;
                    onPointerDownMouseX = event.touches[0].clientX;
                    onPointerDownMouseY = event.touches[0].clientY;
                    onPointerDownLon = lon;
                    onPointerDownLat = lat;
                    
                    const tip = document.getElementById('tip360');
                    if (tip) tip.classList.add('opacity-0');
                }
            }

            function onTouchMove(event) {
                if (isUserInteracting === true && event.touches.length === 1) {
                    lon = (onPointerDownMouseX - event.touches[0].clientX) * 0.16 + onPointerDownLon;
                    lat = (event.touches[0].clientY - event.touches[0].clientY) * 0.16 + onPointerDownLat;
                }
            }

            function onTouchEnd() {
                isUserInteracting = false;
            }

            const resizeObserver = new ResizeObserver(entries => {
                for (let entry of entries) {
                    if (renderer360 && camera360) {
                        const w = entry.contentRect.width;
                        const h = entry.contentRect.height;
                        if(w > 0 && h > 0) {
                            camera360.aspect = w / h;
                            camera360.updateProjectionMatrix();
                            renderer360.setSize(w, h);
                        }
                    }
                }
            });
            resizeObserver.observe(container);

            is360Running = true;
            
            function animate() {
                if (!is360Running) return;
                
                animationFrameId360 = requestAnimationFrame(animate);

                if (!isUserInteracting) {
                    lon += 0.04;
                }

                lat = Math.max(-85, Math.min(85, lat));
                
                phi = THREE.MathUtils.degToRad(90 - lat);
                theta = THREE.MathUtils.degToRad(lon);

                camera360.target.x = 500 * Math.sin(phi) * Math.cos(theta);
                camera360.target.y = 500 * Math.cos(phi);
                camera360.target.z = 500 * Math.sin(phi) * Math.sin(theta);

                camera360.lookAt(camera360.target);
                renderer360.render(scene360, camera360);
            }

            animate();
        }

        function stop360InteriorViewer() {
            is360Running = false;
            if (animationFrameId360) {
                cancelAnimationFrame(animationFrameId360);
                animationFrameId360 = null;
            }
        }

        function updateCarouselUI() {
            const mImg = document.getElementById('modalImg');
            mImg.classList.remove('fade-in');
            void mImg.offsetWidth;
            const targetImage = (activeCarImages && activeCarImages[activeImageIndex]) ? activeCarImages[activeImageIndex] : PREMIUM_FALLBACK_IMAGE;
            mImg.src = targetImage;
            mImg.classList.add('fade-in');

            const dotsC = document.getElementById('carouselDots');
            dotsC.innerHTML = '';
            activeCarImages.forEach((_, idx) => {
                const dot = document.createElement('div');
                dot.className = `w-2 h-2 rounded-full transition-all duration-300 ${idx === activeImageIndex ? 'bg-white w-4' : 'bg-white/50 cursor-pointer hover:bg-white/80'}`;
                if(idx !== activeImageIndex) dot.onclick = () => { activeImageIndex = idx; updateCarouselUI(); };
                dotsC.appendChild(dot);
            });
        }

        function nextSlide() {
            activeImageIndex = (activeImageIndex + 1) % activeCarImages.length;
            updateCarouselUI();
        }

        function prevSlide() {
            activeImageIndex = (activeImageIndex - 1 + activeCarImages.length) % activeCarImages.length;
            updateCarouselUI();
        }

        function toggleFavorite(btn) {
            const icon = btn.querySelector('i');
            const dict = i18n[currentLang];
            if(icon.classList.contains('fa-regular')) {
                icon.classList.replace('fa-regular', 'fa-solid');
                btn.classList.add('text-red-500');
                showToast(dict.reserved_msg, 'fa-solid fa-heart text-red-500');
            } else {
                icon.classList.replace('fa-solid', 'fa-regular');
                btn.classList.remove('text-red-500');
                showToast(dict.unreserved_msg, 'fa-regular fa-heart');
            }
        }

        function copyShareLink() {
            const dummyUrl = window.location.href + '#car-' + currentSelectedCar.id;
            const tempInput = document.createElement('input');
            tempInput.value = dummyUrl;
            document.body.appendChild(tempInput);
            tempInput.select();
            document.execCommand('copy');
            document.body.removeChild(tempInput);

            const dict = i18n[currentLang];
            showToast(dict.copied, 'fa-solid fa-link text-apple-primary-on-dark');
        }

        function showToast(text, iconClass) {
            const toast = document.getElementById('toastMessage');
            const icon = document.getElementById('toastIcon');
            const txt = document.getElementById('toastText');
            
            icon.className = iconClass || 'fa-solid fa-circle-info text-apple-primary-on-dark';
            txt.innerText = text;
            
            toast.classList.remove('hidden');
            void toast.offsetWidth;
            toast.classList.remove('opacity-0');
            
            setTimeout(() => {
                toast.classList.add('opacity-0');
                setTimeout(() => {
                    toast.classList.add('hidden');
                }, 300);
            }, 2500);
        }
    </script>

    <script>
        function setTerm(months) {
            currentTerm = months;
            [48, 60, 72].forEach(t => {
                const btn = document.getElementById(`btn${t}`);
                if(t === months) {
                    btn.className = "flex-1 py-2 rounded-full border border-apple-primary bg-apple-primary text-white text-caption transition-colors";
                } else {
                    btn.className = "flex-1 py-2 rounded-full border border-apple-hairline text-apple-ink text-caption transition-colors";
                }
            });
            document.getElementById('termValDisplay').innerText = `${months}`;
            calculateLoan();
        }

        function calculateLoan() {
            const downPct = document.getElementById('downPayment').value;
            document.getElementById('downValDisplay').innerText = `${downPct}%`;
            
            const downAmount = selectedCarPrice * (downPct / 100);
            const loanAmount = selectedCarPrice - downAmount;
            const interestRate = 0.0299;
            const totalInterest = loanAmount * interestRate * (currentTerm / 12);
            
            const totalToPay = loanAmount + totalInterest;
            const monthlyPayment = totalToPay / currentTerm;
            
            const suffix = currentLang === 'en' ? '/mo' : '/เดือน';
            document.getElementById('monthlyPayment').innerText = `฿${formatter.format(Math.round(monthlyPayment))} ${suffix}`;
        }

        function openInspectionReport() {
            insModal.classList.remove('hidden');
            document.body.style.overflow = 'hidden';
        }

        function closeInspectionReport() {
            insModal.classList.add('hidden');
            if (modal.classList.contains('hidden')) {
                document.body.style.overflow = 'auto';
            }
        }

        function openBookingForm() {
            if(!currentSelectedCar) return;
            setupBookingParameters(currentSelectedCar);
        }

        function openBookingFromFinance() {
            if (!currentSelectedCar) {
                currentSelectedCar = cars[0];
            }
            setupBookingParameters(currentSelectedCar);
        }

        function setupBookingParameters(carObj) {
            const targetImage = (carObj.images && carObj.images[0]) ? carObj.images[0] : PREMIUM_FALLBACK_IMAGE;
            document.getElementById('bookingCarImg').src = targetImage;
            document.getElementById('bookingCarTitle').innerText = `${carObj.brand} ${carObj.model}`;
            document.getElementById('bookingCarYear').innerText = carObj.year;
            document.getElementById('bookingCarMileage').innerText = `${carObj.mileage} km`;
            document.getElementById('bookingCarPrice').innerText = `฿${formatter.format(carObj.price)}`;

            document.getElementById('bookingStep1').classList.remove('hidden');
            document.getElementById('bookingStep2').classList.add('hidden');
            document.getElementById('bookingCloseBtn').classList.remove('hidden');

            const today = new Date();
            const tomorrow = new Date(today);
            tomorrow.setDate(today.getDate() + 1);
            document.getElementById('custDate').min = tomorrow.toISOString().split('T')[0];
            document.getElementById('custDate').value = tomorrow.toISOString().split('T')[0];
            document.getElementById('custTime').value = "10:00";

            document.getElementById('custName').value = "";
            document.getElementById('custPhone').value = "";
            document.getElementById('custEmail').value = "";

            togglePaymentChoice('promptpay');

            bookModal.classList.remove('hidden');
            document.body.style.overflow = 'hidden';
        }

        function closeBookingForm() {
            bookModal.classList.add('hidden');
            if (modal.classList.contains('hidden')) {
                document.body.style.overflow = 'auto';
            }
        }

        function togglePaymentChoice(method) {
            currentPayMethod = method;
            const payBox = document.getElementById('paymentDetailBox');
            
            const qrLbl = document.getElementById('payMethodQrLabel');
            const bankLbl = document.getElementById('payMethodBankLabel');

            if(method === 'promptpay') {
                qrLbl.className = "border border-apple-primary bg-apple-primary/5 rounded-[11px] p-3 flex items-center justify-between cursor-pointer";
                bankLbl.className = "border border-apple-hairline rounded-[11px] p-3 flex items-center justify-between cursor-pointer";
                
                payBox.innerHTML = `
                    <div class="flex flex-col items-center text-center animate-none">
                        <div class="bg-white p-3 rounded-xl border border-apple-hairline inline-block mb-3">
                            <img src="https://placehold.co/180x180/ffffff/000000?text=PROMPTPAY+QR+฿5,000" alt="Promptpay QR" class="w-36 h-36">
                        </div>
                        <div class="text-[11px] text-green-700 font-bold mb-1"><i class="fa-solid fa-circle-check"></i> TPZOOMCAR Official promptpay verified</div>
                        <div class="text-[11px] text-apple-ink-muted-80">Reference Code: TPZ-${Math.floor(100000 + Math.random() * 900000)}</div>
                    </div>
                `;
            } else {
                bankLbl.className = "border border-apple-primary bg-apple-primary/5 rounded-[11px] p-3 flex items-center justify-between cursor-pointer";
                qrLbl.className = "border border-apple-hairline rounded-[11px] p-3 flex items-center justify-between cursor-pointer";
                
                payBox.innerHTML = `
                    <div class="space-y-2 text-caption">
                        <div class="flex justify-between border-b border-apple-divider pb-1">
                            <span class="text-apple-ink-muted-48">Bank Name:</span>
                            <span class="font-bold text-apple-ink">Kasikorn Bank (ธนาคารกสิกรไทย)</span>
                        </div>
                        <div class="flex justify-between border-b border-apple-divider pb-1">
                            <span class="text-apple-ink-muted-48">Account Name:</span>
                            <span class="font-bold text-apple-ink">TPZOOMCAR Co., Ltd.</span>
                        </div>
                        <div class="flex justify-between">
                            <span class="text-apple-ink-muted-48">Account Number:</span>
                            <span class="font-bold text-apple-primary font-mono select-all">102-3-45678-9 <i class="fa-regular fa-copy ml-1 text-xs cursor-pointer"></i></span>
                        </div>
                    </div>
                `;
            }
        }

        function handleBookingSubmit(event) {
            event.preventDefault();

            const nameVal = document.getElementById('custName').value.trim();
            const phoneVal = document.getElementById('custPhone').value.trim();
            const emailVal = document.getElementById('custEmail').value.trim();
            const dateVal = document.getElementById('custDate').value;
            const timeVal = document.getElementById('custTime').value;

            if(!nameVal || !phoneVal || !emailVal) {
                const dict = i18n[currentLang];
                showToast(dict.fill_form_err, 'fa-solid fa-triangle-exclamation text-red-500');
                return;
            }

            const randomID = "TPZ-" + Math.floor(100000 + Math.random() * 900000);

            document.getElementById('recBookingId').innerText = randomID;
            document.getElementById('recCar').innerText = `${currentSelectedCar.brand} ${currentSelectedCar.model}`;
            document.getElementById('recName').innerText = nameVal;
            document.getElementById('recPhone').innerText = phoneVal;
            document.getElementById('recDateTime').innerText = `${dateVal} (${timeVal})`;

            document.getElementById('bookingStep1').classList.add('hidden');
            document.getElementById('bookingStep2').classList.remove('hidden');
            document.getElementById('bookingCloseBtn').classList.add('hidden');
        }

        function downloadReceipt() {
            const dict = i18n[currentLang];
            showToast(dict.saved_receipt_msg, 'fa-solid fa-circle-down text-green-600');
        }

        function openWarrantyInfo() {
            document.getElementById('infoModal').classList.remove('hidden');
        }

        function openTradeInModal() {
            document.getElementById('tradeBrand').value = '';
            document.getElementById('tradeYear').value = '';
            document.getElementById('tradeMileage').value = '';
            document.getElementById('tradePhone').value = '';
            document.getElementById('tradeInModal').classList.remove('hidden');
            document.body.style.overflow = 'hidden';
        }

        function closeTradeInModal() {
            document.getElementById('tradeInModal').classList.add('hidden');
            document.body.style.overflow = 'auto';
        }

        function submitTradeIn(event) {
            event.preventDefault();
            const dict = i18n[currentLang];
            showToast(dict.tradein_success, 'fa-solid fa-circle-check text-green-500');
            closeTradeInModal();
        }
    </script>

    <script>
        function toggleCompare(carId) {
            const dict = i18n[currentLang];
            const index = compareList.indexOf(carId);
            
            if (index > -1) {
                compareList.splice(index, 1);
                showToast(dict.compare_removed, 'fa-solid fa-code-compare');
            } else {
                if (compareList.length >= 3) {
                    showToast(dict.compare_max, 'fa-solid fa-triangle-exclamation text-yellow-500');
                    return;
                }
                compareList.push(carId);
                showToast(dict.compare_added, 'fa-solid fa-code-compare text-apple-primary');
            }
            
            updateCompareBarUI();
            renderGrid(getFilteredCars());
        }

        function clearCompare() {
            compareList = [];
            updateCompareBarUI();
            renderGrid(getFilteredCars());
        }

        function updateCompareBarUI() {
            const bar = document.getElementById('compareBar');
            const container = document.getElementById('compareItems');
            document.getElementById('compareCount').innerText = compareList.length;

            if (compareList.length > 0) {
                bar.classList.remove('translate-y-full');
                container.innerHTML = '';
                compareList.forEach(id => {
                    const car = cars.find(c => c.id === id);
                    if (car) {
                        container.innerHTML += `
                            <div class="flex items-center gap-1.5 bg-white pl-2 pr-1 py-1 rounded-full border border-apple-hairline text-caption animate-none">
                                <span class="truncate max-w-[80px] sm:max-w-[120px] text-[11px] font-semibold text-apple-ink">${car.brand} ${car.model}</span>
                                <div class="w-[20px] h-[20px] bg-apple-parchment rounded-full flex items-center justify-center cursor-pointer hover:bg-gray-200" onclick="toggleCompare(${car.id})">
                                    <i class="fa-solid fa-xmark text-[10px]"></i>
                                </div>
                            </div>
                        `;
                    }
                });
            } else {
                bar.classList.add('translate-y-full');
            }
        }

        function openCompareModal() {
            const modalBody = document.getElementById('compareModalBody');
            const dict = i18n[currentLang];
            const selectedCars = compareList.map(id => cars.find(c => c.id === id)).filter(Boolean);
            
            let html = `<table class="w-full text-left border-collapse text-caption min-w-[600px]">`;
            
            html += `<tr><th class="p-4 bg-apple-parchment border-b border-apple-divider text-apple-ink-muted-80 font-normal w-1/4">Feature</th>`;
            selectedCars.forEach(car => {
                const targetImage = (car.images && car.images[0]) ? car.images[0] : PREMIUM_FALLBACK_IMAGE;
                html += `
                    <th class="p-4 bg-apple-parchment border-b border-apple-divider border-l w-1/4">
                        <img src="${targetImage}" class="w-full h-[120px] object-cover rounded-lg mb-2 drop-shadow-product" onerror="this.src='${PREMIUM_FALLBACK_IMAGE}'">
                        <div class="font-semibold text-apple-primary">${car.year}</div>
                        <div class="text-body-strong font-sf-display text-apple-ink truncate">${car.brand} ${car.model}</div>
                        <div class="font-bold text-apple-ink mt-1">฿${formatter.format(car.price)}</div>
                    </th>
                `;
            });
            for(let i=selectedCars.length; i<3; i++) html += `<th class="p-4 bg-apple-parchment border-b border-apple-divider border-l w-1/4 bg-gray-50/50"></th>`;
            html += `</tr>`;

            const specsToCompare = [
                { key: 'mileage', label: dict.spec_mileage },
                { key: 'engine', label: dict.spec_engine },
                { key: 'trans', label: dict.spec_trans },
                { key: 'fuel', label: dict.spec_fuel },
                { key: 'color', label: dict.spec_color },
                { key: 'warranty', label: dict.spec_warranty }
            ];

            specsToCompare.forEach((spec, index) => {
                const bgClass = index % 2 === 0 ? 'bg-white' : 'bg-apple-surface-pearl';
                html += `<tr class="${bgClass} hover:bg-gray-50">`;
                html += `<td class="p-4 border-b border-apple-divider font-semibold text-apple-ink">${spec.label}</td>`;
                
                selectedCars.forEach(car => {
                    let val = spec.key === 'mileage' ? `${car.mileage} km` : car.specs[spec.key];
                    html += `<td class="p-4 border-b border-apple-divider border-l text-apple-ink-muted-80">${val}</td>`;
                });
                for(let i=selectedCars.length; i<3; i++) html += `<td class="p-4 border-b border-apple-divider border-l"></td>`;
                html += `</tr>`;
            });

            html += `</table>`;
            modalBody.innerHTML = html;

            document.getElementById('compareModal').classList.remove('hidden');
            document.body.style.overflow = 'hidden';
        }

        function closeCompareModal() {
            document.getElementById('compareModal').classList.add('hidden');
            if (modal.classList.contains('hidden')) {
                document.body.style.overflow = 'auto';
            }
        }

        function handleNavCompare() {
            if (compareList.length > 0) {
                openCompareModal();
            } else {
                const msg = currentLang === 'en' ? 'Please select at least 1 car to compare.' : 'กรุณาเลือกรถอย่างน้อย 1 คันเพื่อเปรียบเทียบ';
                showToast(msg, 'fa-solid fa-circle-info');
                navigateToPage('products');
            }
        }

        function initPremiumCustomSelector() {
            if (!currentSelectedCar) {
                currentSelectedCar = cars[0];
            }
            selectedCarPrice = currentSelectedCar.price;

            const targetImage = (currentSelectedCar.images && currentSelectedCar.images[0]) ? currentSelectedCar.images[0] : PREMIUM_FALLBACK_IMAGE;

            document.getElementById('selectedCarImg').src = targetImage;
            document.getElementById('selectedCarName').innerText = `${currentSelectedCar.brand} ${currentSelectedCar.model}`;
            document.getElementById('selectedCarMeta').innerText = `${currentSelectedCar.year} | ${currentSelectedCar.mileage} km`;
            document.getElementById('selectedCarPriceVal').innerText = `฿${formatter.format(currentSelectedCar.price)}`;
            document.getElementById('selectedCarPriceLabel').innerText = `฿${formatter.format(currentSelectedCar.price)}`;

            const listContainer = document.getElementById('customCarDropdownList');
            if (listContainer) {
                listContainer.innerHTML = '';
                cars.forEach(car => {
                    const isSelected = car.id === currentSelectedCar.id;
                    const item = document.createElement('div');
                    item.className = `flex items-center gap-3 p-3 rounded-[12px] cursor-pointer transition-colors ${isSelected ? 'bg-apple-primary/10 border-l-4 border-apple-primary' : 'hover:bg-apple-parchment'}`;
                    item.onclick = (e) => {
                        e.stopPropagation();
                        selectCustomCar(car.id);
                    };

                    const dropImage = (car.images && car.images[0]) ? car.images[0] : PREMIUM_FALLBACK_IMAGE;

                    item.innerHTML = `
                        <img src="${dropImage}" class="w-12 h-12 object-cover rounded-md bg-apple-parchment" onerror="this.src='${PREMIUM_FALLBACK_IMAGE}'">
                        <div class="flex-1 min-w-0">
                            <h5 class="text-caption font-bold text-apple-ink truncate">${car.brand} ${car.model}</h5>
                            <p class="text-[11px] text-apple-ink-muted-48">${car.year} | ${car.mileage} km</p>
                            <p class="text-xs font-semibold text-apple-primary">฿${formatter.format(car.price)}</p>
                        </div>
                    `;
                    listContainer.appendChild(item);
                });
            }

            renderBankPartnersGrid();
            calcStdFinance();
        }

        function toggleCustomCarDropdown(event) {
            if (event) event.stopPropagation();
            const dropdown = document.getElementById('customCarDropdownList');
            if (dropdown) {
                dropdown.classList.toggle('hidden');
            }
        }

        function selectCustomCar(carId) {
            const foundCar = cars.find(c => c.id === carId);
            if (foundCar) {
                currentSelectedCar = foundCar;
                initPremiumCustomSelector();
            }
            const dropdown = document.getElementById('customCarDropdownList');
            if (dropdown) {
                dropdown.classList.add('hidden');
            }
        }

        function renderBankPartnersGrid() {
            const container = document.getElementById('bankPartnersGrid');
            if (!container) return;
            container.innerHTML = '';

            banksList.forEach(bank => {
                const isSelected = bank.id === selectedBankId;
                const card = document.createElement('div');
                card.className = `p-4 rounded-[16px] border cursor-pointer text-center transition-all flex flex-col items-center justify-between min-h-[120px] btn-active ${isSelected ? 'border-apple-primary bg-apple-primary/5 shadow-sm' : 'border-apple-hairline bg-white hover:bg-apple-surface-pearl'}`;
                card.onclick = () => selectPartnerBank(bank.id);

                const displayName = currentLang === 'en' ? bank.shortName : bank.fullNameTH.split(' ')[0];

                card.innerHTML = `
                    <div class="w-10 h-10 rounded-full flex items-center justify-center text-white mb-2" style="background-color: ${bank.color}">
                        <i class="fa-solid ${bank.icon} text-sm"></i>
                    </div>
                    <div class="text-caption font-semibold text-apple-ink truncate w-full">${displayName}</div>
                    <div class="text-[12px] font-bold text-green-700 mt-1">${bank.rate.toFixed(2)}% Flat</div>
                `;
                container.appendChild(card);
            });

            updateBankBannerLabels();
        }

        function selectPartnerBank(bankId) {
            const bank = banksList.find(b => b.id === bankId);
            if (bank) {
                selectedBankId = bank.id;
                selectedBankRate = bank.rate;
                renderBankPartnersGrid();
                calcStdFinance();
            }
        }

        function updateBankBannerLabels() {
            const bank = banksList.find(b => b.id === selectedBankId);
            if (bank) {
                const bankName = currentLang === 'en' ? bank.fullNameEN : bank.fullNameTH;
                document.getElementById('bankNameTitle').innerText = `${bankName} Rate`;
                document.getElementById('selectedBankRateLabel').innerText = `${bank.rate.toFixed(2)}% Flat Rate`;
            }
        }

        let stdTerm = 48;
        
        function setStdTerm(months) {
            stdTerm = months;
            [48, 60, 72].forEach(t => {
                const btn = document.getElementById(`stdBtn${t}`);
                if (!btn) return;
                if(t === months) {
                    btn.className = "py-3 rounded-[12px] border border-apple-primary bg-apple-primary text-white text-body-strong transition-colors btn-active";
                } else {
                    btn.className = "py-3 rounded-[12px] border border-apple-hairline bg-apple-canvas text-apple-ink hover:bg-apple-surface-pearl text-body-strong transition-colors btn-active";
                }
            });
            calcStdFinance();
        }

        function calcStdFinance() {
            const downPct = document.getElementById('stdFinanceDown').value;
            document.getElementById('stdDownDisplay').innerText = `${downPct}%`;
            
            const downAmount = selectedCarPrice * (downPct / 100);
            const loanAmount = selectedCarPrice - downAmount;
            
            const flatInterest = selectedBankRate / 100;
            const totalInterest = loanAmount * flatInterest * (stdTerm / 12);
            
            const totalToPay = loanAmount + totalInterest;
            const monthlyPayment = totalToPay / stdTerm;
            
            const suffix = currentLang === 'en' ? '/mo' : '/เดือน';
            document.getElementById('stdMonthlyPayment').innerText = `฿${formatter.format(Math.round(monthlyPayment))} ${suffix}`;
        }

        // Initialize Web Application on Window Load
        window.onload = function () {
            // Assign global references dynamically on load
            modal = document.getElementById('carModal');
            insModal = document.getElementById('inspectionModal');
            bookModal = document.getElementById('bookingModal');

            renderGrid(cars);
            renderAtherosGallery();
            renderLatestCarsSlider();
            applyTranslations();
            initPremiumCustomSelector();

            // Background dismiss listeners
            modal.addEventListener('click', (e) => {
                if (e.target === modal) closeModal();
            });
            insModal.addEventListener('click', (e) => {
                if (e.target === insModal) closeInspectionReport();
            });
            bookModal.addEventListener('click', (e) => {
                if (e.target === bookModal) {
                    if (!document.getElementById('bookingStep1').classList.contains('hidden')) {
                        closeBookingForm();
                    }
                }
            });

            document.getElementById('tradeInModal').addEventListener('click', (e) => {
                if (e.target === document.getElementById('tradeInModal')) closeTradeInModal();
            });
            document.getElementById('compareModal').addEventListener('click', (e) => {
                if (e.target === document.getElementById('compareModal')) closeCompareModal();
            });

            // Close Custom Select Dropdown when clicking outside
            window.addEventListener('click', function(e) {
                const dropdown = document.getElementById('customCarDropdownList');
                const customSelectBtn = document.getElementById('customCarSelectBtn');
                if (dropdown && !dropdown.classList.contains('hidden') && !customSelectBtn.contains(e.target)) {
                    dropdown.classList.add('hidden');
                }
            });
        }
    </script>
</body>
</html>
