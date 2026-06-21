# Rabab-store
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Zone Sport - Premium Sports</title>
    <link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Inter:wght@300;400;500;600;700;800;900&family=Oswald:wght@400;500;600;700&display=swap" rel="stylesheet">
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }

        :root {
            --lime: #7ed321;
            --lime-hover: #8ee830;
            --dark: #0a0a0a;
            --darker: #050505;
            --card-bg: #111111;
            --card-hover: #1a1a1a;
            --border: #222222;
            --border-light: #333333;
            --text: #ffffff;
            --text-muted: #999999;
            --text-dim: #666666;
            --red: #e74c3c;
            --red-hover: #c0392b;
        }

        html { scroll-behavior: smooth; }

        body {
            font-family: 'Inter', sans-serif;
            background: var(--dark);
            color: var(--text);
            overflow-x: hidden;
            line-height: 1.6;
        }

        ::-webkit-scrollbar { width: 6px; }
        ::-webkit-scrollbar-track { background: var(--dark); }
        ::-webkit-scrollbar-thumb { background: var(--border-light); border-radius: 3px; }
        ::-webkit-scrollbar-thumb:hover { background: var(--lime); }

        /* ============ TOP NAVBAR ============ */
        .top-nav {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            height: 60px;
            background: rgba(10,10,10,0.95);
            backdrop-filter: blur(20px);
            border-bottom: 1px solid var(--border);
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 0 40px;
            z-index: 1000;
        }

        .nav-left {
            display: flex;
            align-items: center;
            gap: 40px;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 12px;
            cursor: pointer;
        }

        .logo-icon {
            width: 38px;
            height: 38px;
            background: var(--lime);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-family: 'Bebas Neue', sans-serif;
            font-size: 22px;
            color: var(--dark);
            font-weight: 700;
            letter-spacing: 1px;
        }

        .logo-text {
            font-family: 'Bebas Neue', sans-serif;
            font-size: 26px;
            letter-spacing: 3px;
            color: var(--text);
        }

        .nav-links {
            display: flex;
            gap: 32px;
        }

        .nav-links a {
            color: var(--text-muted);
            text-decoration: none;
            font-size: 13px;
            font-weight: 500;
            letter-spacing: 1.5px;
            text-transform: uppercase;
            transition: color 0.3s;
            position: relative;
            cursor: pointer;
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -4px;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--lime);
            transition: width 0.3s;
        }

        .nav-links a:hover,
        .nav-links a.active {
            color: var(--text);
        }

        .nav-links a:hover::after,
        .nav-links a.active::after {
            width: 100%;
        }

        .nav-right {
            display: flex;
            align-items: center;
            gap: 24px;
        }

        .nav-icon-btn {
            width: 40px;
            height: 40px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--text-muted);
            cursor: pointer;
            transition: all 0.3s;
            border-radius: 50%;
            font-size: 18px;
            position: relative;
            background: transparent;
            border: none;
        }

        .nav-icon-btn:hover {
            color: var(--lime);
            background: rgba(126,211,33,0.1);
        }

        .cart-badge {
            position: absolute;
            top: 2px;
            right: 2px;
            width: 16px;
            height: 16px;
            background: var(--lime);
            border-radius: 50%;
            font-size: 9px;
            font-weight: 800;
            color: var(--dark);
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .admin-btn {
            padding: 8px 20px;
            border: 1.5px solid var(--border-light);
            background: transparent;
            color: var(--text-muted);
            font-size: 11px;
            font-weight: 600;
            letter-spacing: 2px;
            text-transform: uppercase;
            cursor: pointer;
            transition: all 0.3s;
            border-radius: 4px;
        }

        .admin-btn:hover {
            border-color: var(--lime);
            color: var(--lime);
            background: rgba(126,211,33,0.08);
        }

        /* ============ HERO SECTION ============ */
        .hero-section {
            position: relative;
            height: 100vh;
            min-height: 800px;
            background: var(--darker);
            display: flex;
            align-items: center;
            overflow: hidden;
            padding-top: 60px;
        }

        .hero-slide {
            position: absolute;
            top: 60px;
            left: 0;
            width: 100%;
            height: calc(100vh - 60px);
            display: flex;
            align-items: center;
            opacity: 0;
            transition: opacity 0.8s ease-in-out;
            padding: 0 80px;
        }

        .hero-slide.active { opacity: 1; }

        .hero-bg {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            object-fit: cover;
            opacity: 0.25;
            filter: blur(2px);
        }

        .hero-overlay {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, rgba(5,5,5,0.95) 0%, rgba(5,5,5,0.7) 50%, rgba(5,5,5,0.3) 100%);
        }

        .hero-content {
            position: relative;
            z-index: 3;
            max-width: 600px;
        }

        .hero-tag {
            display: inline-block;
            padding: 6px 16px;
            background: var(--lime);
            color: var(--dark);
            font-size: 11px;
            font-weight: 800;
            letter-spacing: 3px;
            text-transform: uppercase;
            margin-bottom: 24px;
            border-radius: 2px;
        }

        .hero-title {
            font-family: 'Bebas Neue', sans-serif;
            font-size: 90px;
            line-height: 0.9;
            margin-bottom: 24px;
            letter-spacing: 3px;
        }

        .hero-title .highlight { color: var(--lime); }

        .hero-desc {
            font-size: 16px;
            color: var(--text-muted);
            line-height: 1.8;
            margin-bottom: 40px;
            max-width: 450px;
        }

        .hero-buttons { display: flex; gap: 16px; }

        .btn {
            padding: 16px 36px;
            font-size: 12px;
            font-weight: 700;
            letter-spacing: 2.5px;
            text-transform: uppercase;
            text-decoration: none;
            border: none;
            cursor: pointer;
            transition: all 0.3s;
            border-radius: 2px;
            display: inline-flex;
            align-items: center;
            gap: 10px;
        }

        .btn-lime {
            background: var(--lime);
            color: var(--dark);
        }

        .btn-lime:hover {
            background: var(--lime-hover);
            transform: translateY(-2px);
            box-shadow: 0 10px 40px rgba(126,211,33,0.3);
        }

        .btn-outline {
            background: transparent;
            color: var(--text);
            border: 2px solid var(--border-light);
        }

        .btn-outline:hover {
            border-color: var(--lime);
            color: var(--lime);
        }

        .hero-image {
            position: absolute;
            right: 80px;
            top: 50%;
            transform: translateY(-50%);
            z-index: 2;
        }

        .hero-image img {
            max-width: 550px;
            max-height: 550px;
            object-fit: contain;
            filter: drop-shadow(0 30px 80px rgba(0,0,0,0.6));
            animation: float 6s ease-in-out infinite;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-20px); }
        }

        .slide-controls {
            position: absolute;
            bottom: 50px;
            left: 80px;
            z-index: 10;
            display: flex;
            align-items: center;
            gap: 30px;
        }

        .slide-dots {
            display: flex;
            gap: 12px;
        }

        .slide-dot {
            width: 40px;
            height: 3px;
            background: var(--border-light);
            cursor: pointer;
            transition: all 0.3s;
            border: none;
            border-radius: 2px;
        }

        .slide-dot.active {
            background: var(--lime);
            width: 60px;
        }

        .slide-timer-bar {
            position: absolute;
            bottom: 0;
            left: 0;
            height: 3px;
            background: var(--lime);
            z-index: 10;
            transition: width 0.1s linear;
        }

        .slide-counter {
            font-size: 13px;
            color: var(--text-dim);
            font-weight: 600;
            letter-spacing: 2px;
        }

        .slide-counter span { color: var(--lime); }

        /* ============ SECTION HEADERS ============ */
        .section-header {
            display: flex;
            align-items: flex-end;
            justify-content: space-between;
            margin-bottom: 50px;
        }

        .section-title-group {
            display: flex;
            align-items: flex-start;
            gap: 20px;
        }

        .section-label {
            writing-mode: vertical-rl;
            text-orientation: mixed;
            transform: rotate(180deg);
            font-size: 10px;
            font-weight: 700;
            letter-spacing: 4px;
            text-transform: uppercase;
            color: var(--lime);
            white-space: nowrap;
            padding-bottom: 5px;
        }

        .section-title {
            font-family: 'Bebas Neue', sans-serif;
            font-size: 52px;
            line-height: 1;
            letter-spacing: 3px;
        }

        .section-subtitle {
            font-size: 14px;
            color: var(--text-muted);
            margin-top: 8px;
        }

        .view-all {
            color: var(--text-muted);
            text-decoration: none;
            font-size: 13px;
            font-weight: 600;
            letter-spacing: 1.5px;
            text-transform: uppercase;
            display: flex;
            align-items: center;
            gap: 8px;
            transition: color 0.3s;
            cursor: pointer;
            background: none;
            border: none;
        }

        .view-all:hover { color: var(--lime); }

        /* ============ CATEGORIES ============ */
        .categories-section {
            padding: 100px 80px;
            background: var(--dark);
        }

        .categories-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 24px;
        }

        .category-card {
            position: relative;
            height: 420px;
            border-radius: 4px;
            overflow: hidden;
            cursor: pointer;
            transition: all 0.4s;
            border: 1px solid var(--border);
        }

        .category-card:hover {
            transform: translateY(-8px);
            border-color: var(--lime);
            box-shadow: 0 20px 60px rgba(0,0,0,0.4);
        }

        .category-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(to top, rgba(0,0,0,0.9) 0%, rgba(0,0,0,0.4) 50%, rgba(0,0,0,0.1) 100%);
            z-index: 1;
            transition: all 0.4s;
        }

        .category-card:hover::before {
            background: linear-gradient(to top, rgba(0,0,0,0.95) 0%, rgba(0,0,0,0.5) 50%, rgba(0,0,0,0.2) 100%);
        }

        .category-bg {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            object-fit: cover;
            z-index: 0;
            transition: transform 0.6s;
        }

        .category-card:hover .category-bg {
            transform: scale(1.08);
        }

        .category-content {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            padding: 35px;
            z-index: 2;
        }

        .category-tag {
            display: inline-block;
            padding: 4px 12px;
            background: var(--lime);
            color: var(--dark);
            font-size: 10px;
            font-weight: 800;
            letter-spacing: 2px;
            text-transform: uppercase;
            margin-bottom: 16px;
            border-radius: 2px;
        }

        .category-title {
            font-family: 'Bebas Neue', sans-serif;
            font-size: 36px;
            color: white;
            margin-bottom: 10px;
            letter-spacing: 2px;
        }

        .category-desc {
            font-size: 14px;
            color: var(--text-muted);
            margin-bottom: 20px;
            line-height: 1.5;
        }

        .category-btn {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            padding: 12px 24px;
            border: 1.5px solid rgba(255,255,255,0.3);
            background: transparent;
            color: white;
            font-size: 11px;
            font-weight: 700;
            letter-spacing: 2px;
            text-transform: uppercase;
            cursor: pointer;
            transition: all 0.3s;
            border-radius: 2px;
        }

        .category-btn:hover {
            background: white;
            color: var(--dark);
            border-color: white;
        }

        .category-count {
            position: absolute;
            top: 20px;
            right: 20px;
            background: rgba(0,0,0,0.6);
            backdrop-filter: blur(10px);
            color: white;
            padding: 8px 16px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: 600;
            z-index: 2;
            border: 1px solid var(--border);
        }

        /* ============ SALE SECTION ============ */
        .sale-section {
            padding: 100px 80px;
            background: var(--darker);
            display: none;
        }

        .sale-section.active { display: block; }

        .sale-badge {
            display: inline-block;
            background: var(--red);
            color: white;
            padding: 4px 12px;
            border-radius: 2px;
            font-size: 11px;
            font-weight: 800;
            letter-spacing: 2px;
            margin-left: 15px;
            vertical-align: middle;
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.7; }
        }

        .sale-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 24px;
        }

        .sale-card {
            background: var(--card-bg);
            border-radius: 4px;
            overflow: hidden;
            transition: all 0.3s;
            border: 1px solid var(--border);
            position: relative;
        }

        .sale-card:hover {
            transform: translateY(-6px);
            border-color: var(--border-light);
            box-shadow: 0 15px 50px rgba(0,0,0,0.3);
        }

        .sale-tag {
            position: absolute;
            top: 16px;
            left: 16px;
            background: var(--red);
            color: white;
            padding: 6px 14px;
            border-radius: 2px;
            font-size: 11px;
            font-weight: 800;
            letter-spacing: 1px;
            z-index: 2;
        }

        .sale-img-wrap {
            position: relative;
            overflow: hidden;
            background: #1a1a1a;
        }

        .sale-img {
            width: 100%;
            height: 300px;
            object-fit: cover;
            transition: transform 0.5s;
        }

        .sale-card:hover .sale-img {
            transform: scale(1.08);
        }

        .sale-info { padding: 24px; }

        .sale-category {
            font-size: 11px;
            font-weight: 700;
            letter-spacing: 2px;
            text-transform: uppercase;
            color: var(--lime);
            margin-bottom: 8px;
        }

        .sale-name {
            font-size: 16px;
            font-weight: 600;
            margin-bottom: 12px;
            line-height: 1.4;
        }

        .sale-price-row {
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .sale-price {
            font-size: 22px;
            font-weight: 800;
            color: var(--lime);
        }

        .sale-old-price {
            font-size: 14px;
            color: var(--text-dim);
            text-decoration: line-through;
        }

        .sale-save {
            font-size: 11px;
            color: var(--red);
            font-weight: 700;
            letter-spacing: 1px;
            margin-left: auto;
        }

        /* ============ TRENDING ============ */
        .trending-section {
            padding: 100px 80px;
            background: var(--dark);
        }

        .trending-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 24px;
        }

        .product-card {
            background: var(--card-bg);
            border-radius: 4px;
            overflow: hidden;
            transition: all 0.3s;
            border: 1px solid var(--border);
            cursor: pointer;
        }

        .product-card:hover {
            transform: translateY(-6px);
            border-color: var(--border-light);
            box-shadow: 0 15px 50px rgba(0,0,0,0.3);
        }

        .product-img-wrap {
            position: relative;
            overflow: hidden;
            background: #1a1a1a;
        }

        .product-img {
            width: 100%;
            height: 300px;
            object-fit: cover;
            transition: transform 0.5s;
        }

        .product-card:hover .product-img {
            transform: scale(1.08);
        }

        .product-quick {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            padding: 16px;
            background: linear-gradient(to top, rgba(0,0,0,0.9), transparent);
            transform: translateY(100%);
            transition: transform 0.3s;
        }

        .product-card:hover .product-quick {
            transform: translateY(0);
        }

        .quick-btn {
            width: 100%;
            padding: 12px;
            background: var(--lime);
            color: var(--dark);
            border: none;
            font-size: 11px;
            font-weight: 800;
            letter-spacing: 2px;
            text-transform: uppercase;
            cursor: pointer;
            border-radius: 2px;
            transition: all 0.3s;
        }

        .quick-btn:hover {
            background: var(--lime-hover);
        }

        .product-info { padding: 24px; }

        .product-category {
            font-size: 11px;
            font-weight: 700;
            letter-spacing: 2px;
            text-transform: uppercase;
            color: var(--lime);
            margin-bottom: 8px;
        }

        .product-name {
            font-size: 15px;
            font-weight: 600;
            margin-bottom: 10px;
            line-height: 1.4;
        }

        .product-price {
            font-size: 18px;
            font-weight: 800;
            color: var(--text);
        }

        /* ============ FEATURES BAR ============ */
        .features-bar {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 0;
            background: var(--darker);
            border-top: 1px solid var(--border);
            border-bottom: 1px solid var(--border);
        }

        .feature-item {
            display: flex;
            align-items: center;
            gap: 20px;
            padding: 50px 40px;
            border-right: 1px solid var(--border);
        }

        .feature-item:last-child { border-right: none; }

        .feature-icon {
            width: 50px;
            height: 50px;
            border: 2px solid var(--lime);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 18px;
            font-weight: 800;
            color: var(--lime);
            flex-shrink: 0;
        }

        .feature-text h4 {
            font-size: 13px;
            font-weight: 700;
            letter-spacing: 1.5px;
            text-transform: uppercase;
            margin-bottom: 4px;
        }

        .feature-text p {
            font-size: 13px;
            color: var(--text-muted);
        }

        /* ============ FOOTER ============ */
        .footer {
            background: var(--darker);
            padding: 80px 80px 40px;
        }

        .footer-top {
            display: grid;
            grid-template-columns: 1.5fr 1fr 1fr 1fr;
            gap: 60px;
            margin-bottom: 60px;
        }

        .footer-brand { max-width: 320px; }

        .footer-logo {
            display: flex;
            align-items: center;
            gap: 12px;
            margin-bottom: 20px;
        }

        .footer-logo-icon {
            width: 42px;
            height: 42px;
            background: var(--lime);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-family: 'Bebas Neue', sans-serif;
            font-size: 24px;
            color: var(--dark);
            font-weight: 700;
        }

        .footer-logo-text {
            font-family: 'Bebas Neue', sans-serif;
            font-size: 30px;
            letter-spacing: 3px;
        }

        .footer-desc {
            font-size: 14px;
            color: var(--text-muted);
            line-height: 1.8;
            margin-bottom: 24px;
        }

        .footer-social {
            display: flex;
            gap: 16px;
        }

        .footer-social a {
            width: 40px;
            height: 40px;
            border: 1px solid var(--border-light);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--text-muted);
            font-size: 14px;
            transition: all 0.3s;
            text-decoration: none;
        }

        .footer-social a:hover {
            border-color: var(--lime);
            color: var(--lime);
            background: rgba(126,211,33,0.08);
        }

        .footer-col h4 {
            font-size: 13px;
            font-weight: 700;
            letter-spacing: 2px;
            text-transform: uppercase;
            margin-bottom: 24px;
            color: var(--text);
        }

        .footer-col ul { list-style: none; }
        .footer-col li { margin-bottom: 14px; }

        .footer-col a {
            color: var(--text-muted);
            text-decoration: none;
            font-size: 14px;
            transition: color 0.3s;
        }

        .footer-col a:hover { color: var(--lime); }

        .footer-contact h4 {
            font-size: 13px;
            font-weight: 700;
            letter-spacing: 2px;
            text-transform: uppercase;
            margin-bottom: 20px;
        }

        .contact-number {
            font-family: 'Bebas Neue', sans-serif;
            font-size: 36px;
            color: var(--lime);
            letter-spacing: 2px;
            line-height: 1;
        }

        .contact-label {
            font-size: 11px;
            color: var(--text-dim);
            text-transform: uppercase;
            letter-spacing: 1.5px;
            margin-top: 8px;
        }

        .footer-bottom {
            border-top: 1px solid var(--border);
            padding-top: 30px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .footer-bottom p {
            font-size: 12px;
            color: var(--text-dim);
        }

        .footer-payment {
            display: flex;
            gap: 12px;
        }

        .payment-icon {
            width: 40px;
            height: 26px;
            background: var(--card-bg);
            border: 1px solid var(--border);
            border-radius: 4px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 10px;
            color: var(--text-muted);
            font-weight: 600;
        }

        /* ============ ADMIN PANEL ============ */
        .admin-panel {
            position: fixed;
            top: 60px;
            left: 0;
            width: 100%;
            height: calc(100vh - 60px);
            background: var(--darker);
            z-index: 999;
            padding: 40px 80px;
            overflow-y: auto;
            display: none;
        }

        .admin-panel.active { display: block; }

        .admin-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 40px;
            padding-bottom: 20px;
            border-bottom: 1px solid var(--border);
        }

        .admin-title {
            font-family: 'Bebas Neue', sans-serif;
            font-size: 42px;
            letter-spacing: 3px;
        }

        .admin-title span { color: var(--lime); }

        .close-admin {
            background: transparent;
            border: 1.5px solid var(--border-light);
            color: var(--text-muted);
            padding: 12px 28px;
            font-size: 11px;
            font-weight: 700;
            letter-spacing: 2px;
            text-transform: uppercase;
            cursor: pointer;
            transition: all 0.3s;
            border-radius: 2px;
        }

        .close-admin:hover {
            border-color: var(--lime);
            color: var(--lime);
        }

        .admin-tabs {
            display: flex;
            gap: 0;
            margin-bottom: 40px;
            border-bottom: 1px solid var(--border);
        }

        .admin-tab {
            padding: 16px 32px;
            background: transparent;
            border: none;
            border-bottom: 3px solid transparent;
            color: var(--text-muted);
            font-size: 13px;
            font-weight: 700;
            letter-spacing: 1.5px;
            text-transform: uppercase;
            cursor: pointer;
            transition: all 0.3s;
        }

        .admin-tab.active {
            color: var(--lime);
            border-bottom-color: var(--lime);
        }

        .admin-tab:hover { color: var(--text); }

        .admin-tab-content { display: none; }
        .admin-tab-content.active { display: block; }

        .admin-form {
            background: var(--card-bg);
            border-radius: 4px;
            padding: 40px;
            max-width: 650px;
            margin-bottom: 40px;
            border: 1px solid var(--border);
        }

        .form-group { margin-bottom: 24px; }

        .form-group label {
            display: block;
            font-size: 11px;
            font-weight: 700;
            letter-spacing: 2px;
            text-transform: uppercase;
            color: var(--text-muted);
            margin-bottom: 10px;
        }

        .form-group input,
        .form-group select {
            width: 100%;
            padding: 14px 18px;
            background: var(--dark);
            border: 1.5px solid var(--border);
            border-radius: 4px;
            color: var(--text);
            font-size: 14px;
            font-family: 'Inter', sans-serif;
            outline: none;
            transition: all 0.3s;
        }

        .form-group input:focus,
        .form-group select:focus {
            border-color: var(--lime);
        }

        .form-row {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 24px;
        }

        .form-group input::placeholder { color: #555; }

        .admin-table-wrap {
            background: var(--card-bg);
            border-radius: 4px;
            border: 1px solid var(--border);
            overflow: hidden;
        }

        .admin-table {
            width: 100%;
            border-collapse: collapse;
        }

        .admin-table th {
            text-align: left;
            padding: 18px 20px;
            font-size: 11px;
            font-weight: 700;
            letter-spacing: 1.5px;
            text-transform: uppercase;
            color: var(--text-muted);
            border-bottom: 2px solid var(--border);
            background: var(--dark);
        }

        .admin-table td {
            padding: 18px 20px;
            border-bottom: 1px solid var(--border);
            font-size: 14px;
            vertical-align: middle;
        }

        .admin-table tr:hover td { background: rgba(126,211,33,0.03); }

        .table-img {
            width: 56px;
            height: 56px;
            border-radius: 4px;
            object-fit: cover;
            border: 1px solid var(--border);
        }

        .table-name { font-weight: 600; }
        .table-cat { color: var(--lime); font-size: 12px; font-weight: 600; }
        .table-old { text-decoration: line-through; color: var(--text-dim); }
        .table-new { color: var(--lime); font-weight: 800; font-size: 16px; }
        .table-discount { color: var(--red); font-weight: 700; }

        .btn-remove {
            background: transparent;
            border: 1.5px solid var(--red);
            color: var(--red);
            padding: 8px 18px;
            font-size: 10px;
            font-weight: 700;
            letter-spacing: 1.5px;
            text-transform: uppercase;
            cursor: pointer;
            border-radius: 2px;
            transition: all 0.3s;
        }

        .btn-remove:hover {
            background: var(--red);
            color: white;
        }

        .empty-state {
            text-align: center;
            padding: 80px 40px;
            color: var(--text-dim);
        }

        .empty-state-icon {
            font-size: 56px;
            margin-bottom: 20px;
            opacity: 0.5;
        }

        .empty-state h3 {
            font-size: 20px;
            margin-bottom: 10px;
            color: var(--text-muted);
        }

        /* ============ TOAST ============ */
        .toast {
            position: fixed;
            bottom: 30px;
            right: 30px;
            background: var(--lime);
            color: var(--dark);
            padding: 16px 28px;
            border-radius: 4px;
            font-weight: 700;
            font-size: 14px;
            z-index: 3000;
            transform: translateY(100px);
            opacity: 0;
            transition: all 0.4s;
            box-shadow: 0 10px 40px rgba(126,211,33,0.3);
        }

        .toast.show {
            transform: translateY(0);
            opacity: 1;
        }

        /* ============ PAGE SECTIONS ============ */
        .page-section {
            display: none;
        }

        .page-section.active {
            display: block;
        }

        /* ============ RESPONSIVE ============ */
        @media (max-width: 1200px) {
            .sale-grid, .trending-grid { grid-template-columns: repeat(3, 1fr); }
            .categories-grid { grid-template-columns: repeat(2, 1fr); }
            .footer-top { grid-template-columns: repeat(2, 1fr); }
        }

        @media (max-width: 900px) {
            .top-nav { padding: 0 20px; }
            .nav-links { display: none; }
            .hero-slide { padding: 0 30px; }
            .hero-title { font-size: 55px; }
            .hero-image { display: none; }
            .categories-section, .trending-section, .sale-section, .footer { padding: 60px 30px; }
            .categories-grid, .sale-grid, .trending-grid { grid-template-columns: repeat(2, 1fr); }
            .features-bar { grid-template-columns: repeat(2, 1fr); }
            .feature-item { border-right: none; border-bottom: 1px solid var(--border); }
            .footer-top { grid-template-columns: 1fr; gap: 40px; }
            .admin-panel { padding: 30px; }
        }

        @media (max-width: 600px) {
            .hero-title { font-size: 40px; }
            .categories-grid, .sale-grid, .trending-grid { grid-template-columns: 1fr; }
            .features-bar { grid-template-columns: 1fr; }
            .form-row { grid-template-columns: 1fr; }
        }
    </style>
</head>
<body>

    <!-- ============ TOP NAVBAR ============ -->
    <nav class="top-nav">
        <div class="nav-left">
            <div class="logo" onclick="showPage('home')">
                <div class="logo-icon">Z</div>
                <span class="logo-text">ZONE SPORT</span>
            </div>
            <div class="nav-links">
                <a onclick="showPage('home')" class="active" id="nav-home">Home</a>
                <a onclick="showPage('new')" id="nav-new">New Arrivals</a>
                <a onclick="showPage('sale')" id="nav-sale">Sale</a>
                <a onclick="showPage('products')" id="nav-products">All Products</a>
                <a onclick="showPage('contact')" id="nav-contact">Contact</a>
            </div>
        </div>
        <div class="nav-right">
            <button class="nav-icon-btn" title="Wishlist">&#9825;</button>
            <button class="nav-icon-btn cart-btn" title="Cart">
                <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M6 2L3 6v14a2 2 0 002 2h14a2 2 0 002-2V6l-3-4z"/><line x1="3" y1="6" x2="21" y2="6"/><path d="M16 10a4 4 0 01-8 0"/></svg>
                <span class="cart-badge" id="cartCount">0</span>
            </button>
            <button class="nav-icon-btn" title="Search">
                <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/></svg>
            </button>
            <button class="admin-btn" onclick="toggleAdmin()">Admin</button>
        </div>
    </nav>

    <!-- ============ ADMIN PANEL ============ -->
    <div class="admin-panel" id="adminPanel">
        <div class="admin-header">
            <h2 class="admin-title">ZONE <span>SPORT</span> ADMIN</h2>
            <button class="close-admin" onclick="toggleAdmin()">Close Panel</button>
        </div>

        <div class="admin-tabs">
            <button class="admin-tab active" onclick="switchAdminTab('manage')">Manage Sale Items</button>
            <button class="admin-tab" onclick="switchAdminTab('add')">Add Sale Item</button>
        </div>

        <!-- Add Tab -->
        <div class="admin-tab-content" id="tab-add">
            <div class="admin-form">
                <h3 style="margin-bottom: 30px; font-size: 20px; font-weight: 700;">Add New Sale Item</h3>
                <div class="form-group">
                    <label>Product Name</label>
                    <input type="text" id="saleName" placeholder="e.g. Zone Pro Running Shoes">
                </div>
                <div class="form-row">
                    <div class="form-group">
                        <label>Original Price ($)</label>
                        <input type="number" id="saleOriginalPrice" placeholder="199">
                    </div>
                    <div class="form-group">
                        <label>Sale Price ($)</label>
                        <input type="number" id="salePrice" placeholder="129">
                    </div>
                </div>
                <div class="form-group">
                    <label>Image URL</label>
                    <input type="text" id="saleImage" placeholder="https://images.unsplash.com/...">
                </div>
                <div class="form-group">
                    <label>Category</label>
                    <select id="saleCategory">
                        <option>Shoes</option>
                        <option>Clothes</option>
                        <option>Accessories</option>
                        <option>Body Building</option>
                    </select>
                </div>
                <button class="btn btn-lime" onclick="addSaleItem()" style="width: 100%;">Add to Sale</button>
            </div>
        </div>

        <!-- Manage Tab -->
        <div class="admin-tab-content active" id="tab-manage">
            <h3 style="margin-bottom: 10px; font-size: 20px; font-weight: 700;">Current Sale Items</h3>
            <p style="color: var(--text-muted); font-size: 14px; margin-bottom: 30px;">Manage your active sale products. Changes appear instantly on the Sale page.</p>
            <div id="saleTableWrap">
                <table class="admin-table">
                    <thead>
                        <tr>
                            <th>Product</th>
                            <th>Details</th>
                            <th>Original</th>
                            <th>Sale Price</th>
                            <th>Discount</th>
                            <th>Actions</th>
                        </tr>
                    </thead>
                    <tbody id="saleTableBody"></tbody>
                </table>
            </div>
        </div>
    </div>

    <!-- ============ MAIN CONTENT ============ -->
    <div class="main" id="mainContent">

        <!-- ============ HERO SLIDER ============ -->
        <section class="hero-section" id="home">
            <!-- Slide 1 -->
            <div class="hero-slide active" data-slide="0">
                <img class="hero-bg" src="https://images.unsplash.com/photo-1517836357463-d25dfeac3438?w=1920&h=1080&fit=crop" alt="">
                <div class="hero-overlay"></div>
                <div class="hero-content">
                    <span class="hero-tag">New Collection</span>
                    <h1 class="hero-title">IMPOSSIBLE IS<br><span class="highlight">NOTHING</span></h1>
                    <p class="hero-desc">Discover premium sport accessories designed for champions. Engineered for performance, built for style.</p>
                    <div class="hero-buttons">
                        <button class="btn btn-lime" onclick="showPage('new')">Shop New Arrivals</button>
                        <button class="btn btn-outline" onclick="showPage('sale')">Sale Items</button>
                    </div>
                </div>
                <div class="hero-image">
                    <img src="https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=600&h=600&fit=crop" alt="Watch">
                </div>
            </div>

            <!-- Slide 2 -->
            <div class="hero-slide" data-slide="1">
                <img class="hero-bg" src="https://images.unsplash.com/photo-1556906781-9a412961c28c?w=1920&h=1080&fit=crop" alt="">
                <div class="hero-overlay"></div>
                <div class="hero-content">
                    <span class="hero-tag">Best Sellers</span>
                    <h1 class="hero-title">STEP UP<br><span class="highlight">YOUR GAME</span></h1>
                    <p class="hero-desc">Running, basketball, training and lifestyle sneakers. Find the perfect pair for every sport.</p>
                    <div class="hero-buttons">
                        <button class="btn btn-lime" onclick="showPage('products')">Explore Shoes</button>
                        <button class="btn btn-outline" onclick="showPage('sale')">Sale Items</button>
                    </div>
                </div>
                <div class="hero-image">
                    <img src="https://images.unsplash.com/photo-1542291026-7eec264c27ff?w=600&h=600&fit=crop" alt="Shoes">
                </div>
            </div>

            <!-- Slide 3 -->
            <div class="hero-slide" data-slide="2">
                <img class="hero-bg" src="https://images.unsplash.com/photo-1534438327276-14e5300c3a48?w=1920&h=1080&fit=crop" alt="">
                <div class="hero-overlay"></div>
                <div class="hero-content">
                    <span class="hero-tag">Performance</span>
                    <h1 class="hero-title">GEAR THAT<br><span class="highlight">PERFORMS</span></h1>
                    <p class="hero-desc">Jerseys, shorts, jackets, hoodies and activewear. Premium quality fabrics that move with you.</p>
                    <div class="hero-buttons">
                        <button class="btn btn-lime" onclick="showPage('products')">Explore Clothes</button>
                        <button class="btn btn-outline" onclick="showPage('sale')">Sale Items</button>
                    </div>
                </div>
                <div class="hero-image">
                    <img src="https://images.unsplash.com/photo-1518459031867-a89b944bffe4?w=600&h=600&fit=crop" alt="Clothes">
                </div>
            </div>

            <!-- Slide 4 -->
            <div class="hero-slide" data-slide="3">
                <img class="hero-bg" src="https://images.unsplash.com/photo-1571019614242-c5c5dee9f50b?w=1920&h=1080&fit=crop" alt="">
                <div class="hero-overlay"></div>
                <div class="hero-content">
                    <span class="hero-tag">Strength</span>
                    <h1 class="hero-title">BUILD YOUR<br><span class="highlight">STRENGTH</span></h1>
                    <p class="hero-desc">Dumbbells, resistance bands, supplements and gear. Everything you need to push your limits.</p>
                    <div class="hero-buttons">
                        <button class="btn btn-lime" onclick="showPage('products')">Explore Tools</button>
                        <button class="btn btn-outline" onclick="showPage('sale')">Sale Items</button>
                    </div>
                </div>
                <div class="hero-image">
                    <img src="https://images.unsplash.com/photo-1583454110551-21f2fa2afe61?w=600&h=600&fit=crop" alt="Gym">
                </div>
            </div>

            <div class="slide-controls">
                <div class="slide-dots">
                    <button class="slide-dot active" data-slide="0"></button>
                    <button class="slide-dot" data-slide="1"></button>
                    <button class="slide-dot" data-slide="2"></button>
                    <button class="slide-dot" data-slide="3"></button>
                </div>
                <div class="slide-counter"><span id="currentSlideNum">01</span> / 04</div>
            </div>
            <div class="slide-timer-bar" id="slideTimer"></div>
        </section>

        <!-- ============ CATEGORIES ============ -->
        <section class="categories-section" id="products">
            <div class="section-header">
                <div class="section-title-group">
                    <span class="section-label">Browse</span>
                    <div>
                        <h2 class="section-title">SHOP BY CATEGORY</h2>
                        <p class="section-subtitle">Find your perfect gear</p>
                    </div>
                </div>
                <button class="view-all" onclick="showPage('sale')">View All &rarr;</button>
            </div>
            <div class="categories-grid">
                <div class="category-card">
                    <img class="category-bg" src="https://images.unsplash.com/photo-1542291026-7eec264c27ff?w=800&h=600&fit=crop" alt="Shoes">
                    <div class="category-content">
                        <span class="category-tag">Collection</span>
                        <h3 class="category-title">SHOES</h3>
                        <p class="category-desc">Running, basketball, training and lifestyle sneakers</p>
                        <button class="category-btn" onclick="showPage('products')">Explore &rarr;</button>
                    </div>
                    <span class="category-count">0 Items</span>
                </div>
                <div class="category-card">
                    <img class="category-bg" src="https://images.unsplash.com/photo-1518459031867-a89b944bffe4?w=800&h=600&fit=crop" alt="Clothes">
                    <div class="category-content">
                        <span class="category-tag">Collection</span>
                        <h3 class="category-title">CLOTHES</h3>
                        <p class="category-desc">Jerseys, shorts, jackets, hoodies and activewear</p>
                        <button class="category-btn" onclick="showPage('products')">Explore &rarr;</button>
                    </div>
                    <span class="category-count">0 Items</span>
                </div>
                <div class="category-card">
                    <img class="category-bg" src="https://images.unsplash.com/photo-1534438327276-14e5300c3a48?w=800&h=600&fit=crop" alt="Body Building">
                    <div class="category-content">
                        <span class="category-tag">Collection</span>
                        <h3 class="category-title">BODY BUILDING</h3>
                        <p class="category-desc">Dumbbells, resistance bands, supplements and gear</p>
                        <button class="category-btn" onclick="showPage('products')">Explore &rarr;</button>
                    </div>
                    <span class="category-count">0 Items</span>
                </div>
            </div>
        </section>

        <!-- ============ TRENDING ============ -->
        <section class="trending-section" id="new">
            <div class="section-header">
                <div class="section-title-group">
                    <span class="section-label">New In</span>
                    <div>
                        <h2 class="section-title">TRENDING NOW</h2>
                        <p class="section-subtitle">The hottest drops this season</p>
                    </div>
                </div>
                <button class="view-all" onclick="showPage('new')">View All &rarr;</button>
            </div>
            <div class="trending-grid">
                <div class="product-card">
                    <div class="product-img-wrap">
                        <img class="product-img" src="https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=400&h=400&fit=crop" alt="">
                        <div class="product-quick">
                            <button class="quick-btn" onclick="addToCart()">Add to Cart</button>
                        </div>
                    </div>
                    <div class="product-info">
                        <p class="product-category">Accessories</p>
                        <h3 class="product-name">Zone Pro Smart Watch</h3>
                        <p class="product-price">$199.00</p>
                    </div>
                </div>
                <div class="product-card">
                    <div class="product-img-wrap">
                        <img class="product-img" src="https://images.unsplash.com/photo-1572635196237-14b3f281503f?w=400&h=400&fit=crop" alt="">
                        <div class="product-quick">
                            <button class="quick-btn" onclick="addToCart()">Add to Cart</button>
                        </div>
                    </div>
                    <div class="product-info">
                        <p class="product-category">Accessories</p>
                        <h3 class="product-name">Sport Polarized Shades</h3>
                        <p class="product-price">$89.00</p>
                    </div>
                </div>
                <div class="product-card">
                    <div class="product-img-wrap">
                        <img class="product-img" src="https://images.unsplash.com/photo-1553062407-98eeb64c6a62?w=400&h=400&fit=crop" alt="">
                        <div class="product-quick">
                            <button class="quick-btn" onclick="addToCart()">Add to Cart</button>
                        </div>
                    </div>
                    <div class="product-info">
                        <p class="product-category">Bags</p>
                        <h3 class="product-name">Training Backpack</h3>
                        <p class="product-price">$129.00</p>
                    </div>
                </div>
                <div class="product-card">
                    <div class="product-img-wrap">
                        <img class="product-img" src="https://images.unsplash.com/photo-1583394838336-acd977736f90?w=400&h=400&fit=crop" alt="">
                        <div class="product-quick">
                            <button class="quick-btn" onclick="addToCart()">Add to Cart</button>
                        </div>
                    </div>
                    <div class="product-info">
                        <p class="product-category">Audio</p>
                        <h3 class="product-name">Zone Wireless Earbuds</h3>
                        <p class="product-price">$149.00</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- ============ SALE SECTION ============ -->
        <section class="sale-section" id="sale">
            <div class="section-header">
                <div class="section-title-group">
                    <span class="section-label">Hot Deals</span>
                    <div>
                        <h2 class="section-title">SALE ITEMS <span class="sale-badge">LIVE</span></h2>
                        <p class="section-subtitle">Limited time offers — grab them before they are gone</p>
                    </div>
                </div>
                <button class="view-all" onclick="showPage('sale')">View All &rarr;</button>
            </div>
            <div class="sale-grid" id="saleGrid"></div>
        </section>

        <!-- ============ FEATURES BAR ============ -->
        <section class="features-bar">
            <div class="feature-item">
                <div class="feature-icon">FS</div>
                <div class="feature-text">
                    <h4>Free Shipping</h4>
                    <p>On orders over $50</p>
                </div>
            </div>
            <div class="feature-item">
                <div class="feature-icon">ER</div>
                <div class="feature-text">
                    <h4>Easy Returns</h4>
                    <p>30-day return policy</p>
                </div>
            </div>
            <div class="feature-item">
                <div class="feature-icon">SP</div>
                <div class="feature-text">
                    <h4>Secure Payment</h4>
                    <p>100% secure checkout</p>
                </div>
            </div>
            <div class="feature-item">
                <div class="feature-icon">24</div>
                <div class="feature-text">
                    <h4>24/7 Support</h4>
                    <p>Call or WhatsApp anytime</p>
                </div>
            </div>
        </section>

        <!-- ============ FOOTER ============ -->
        <footer class="footer" id="contact">
            <div class="footer-top">
                <div class="footer-brand">
                    <div class="footer-logo">
                        <div class="footer-logo-icon">Z</div>
                        <span class="footer-logo-text">ZONE SPORT</span>
                    </div>
                    <p class="footer-desc">Premium sport accessories for athletes and everyday champions. Quality gear that performs as hard as you do.</p>
                    <div class="footer-social">
                        <a href="#" title="Facebook">FB</a>
                        <a href="#" title="Instagram">IG</a>
                        <a href="#" title="Twitter">TW</a>
                        <a href="#" title="WhatsApp">WA</a>
                    </div>
                </div>
                <div class="footer-col">
                    <h4>Shop</h4>
                    <ul>
                        <li><a href="#" onclick="showPage('new')">New Arrivals</a></li>
                        <li><a href="#" onclick="showPage('sale')">Sale Items</a></li>
                        <li><a href="#" onclick="showPage('products')">Men Collection</a></li>
                        <li><a href="#" onclick="showPage('products')">Women Collection</a></li>
                        <li><a href="#" onclick="showPage('products')">Kids</a></li>
                    </ul>
                </div>
                <div class="footer-col">
                    <h4>Help</h4>
                    <ul>
                        <li><a href="#">Shipping Info</a></li>
                        <li><a href="#">Returns</a></li>
                        <li><a href="#">Size Guide</a></li>
                        <li><a href="#">FAQ</a></li>
                    </ul>
                </div>
                <div class="footer-col">
                    <h4>Contact Us</h4>
                    <div class="contact-number">79037690</div>
                    <p class="contact-label">Call or WhatsApp</p>
                    <div class="contact-number" style="margin-top: 16px;">81 800 995</div>
                    <p class="contact-label">Alternative Number</p>
                </div>
            </div>
            <div class="footer-bottom">
                <p> Zone Sport. All rights reserved.</p>
                <div class="footer-payment">
                    <div class="payment-icon">VISA</div>
                    <div class="payment-icon">MC</div>
                    <div class="payment-icon">AMEX</div>
                    <div class="payment-icon">PP</div>
                </div>
            </div>
        </footer>
    </div>

    <!-- Toast -->
    <div class="toast" id="toast"></div>

    <script>
        // ============ SALE DATA ============
        let saleItems = [
            { id: 1, name: "Zone Pro Running Shoes", category: "Shoes", originalPrice: 199, salePrice: 129, image: "https://images.unsplash.com/photo-1542291026-7eec264c27ff?w=400&h=400&fit=crop" },
            { id: 2, name: "Training Compression Shirt", category: "Clothes", originalPrice: 89, salePrice: 49, image: "https://images.unsplash.com/photo-1518459031867-a89b944bffe4?w=400&h=400&fit=crop" },
            { id: 3, name: "Resistance Band Set", category: "Body Building", originalPrice: 45, salePrice: 29, image: "https://images.unsplash.com/photo-1534438327276-14e5300c3a48?w=400&h=400&fit=crop" },
            { id: 4, name: "Sport Wireless Earbuds", category: "Accessories", originalPrice: 149, salePrice: 99, image: "https://images.unsplash.com/photo-1583394838336-acd977736f90?w=400&h=400&fit=crop" },
            { id: 5, name: "Zone Gym Duffel Bag", category: "Bags", originalPrice: 79, salePrice: 55, image: "https://images.unsplash.com/photo-1553062407-98eeb64c6a62?w=400&h=400&fit=crop" },
            { id: 6, name: "Pro Fitness Gloves", category: "Accessories", originalPrice: 35, salePrice: 22, image: "https://images.unsplash.com/photo-1583454110551-21f2fa2afe61?w=400&h=400&fit=crop" },
            { id: 7, name: "Basketball High-Tops", category: "Shoes", originalPrice: 159, salePrice: 109, image: "https://images.unsplash.com/photo-1606107557195-0e29a4b5b4aa?w=400&h=400&fit=crop" },
            { id: 8, name: "Yoga Mat Premium", category: "Body Building", originalPrice: 65, salePrice: 42, image: "https://images.unsplash.com/photo-1601925260368-ae2f83cf8b7f?w=400&h=400&fit=crop" }
        ];

        let cartCount = 0;

        // ============ PAGE NAVIGATION ============
        function showPage(page) {
            const allSections = document.querySelectorAll('.hero-section, .categories-section, .trending-section, .sale-section, .features-bar, .footer');
            allSections.forEach(s => s.style.display = 'none');
            document.querySelectorAll('.nav-links a').forEach(a => a.classList.remove('active'));

            const nav = document.getElementById('nav-' + page);
            if (nav) nav.classList.add('active');

            if (page === 'home') {
                document.querySelector('.hero-section').style.display = 'flex';
                document.querySelector('.categories-section').style.display = 'block';
                document.querySelector('.trending-section').style.display = 'block';
                document.querySelector('.features-bar').style.display = 'grid';
                document.querySelector('.footer').style.display = 'block';
            } else if (page === 'new') {
                document.querySelector('.trending-section').style.display = 'block';
                document.querySelector('.features-bar').style.display = 'grid';
                document.querySelector('.footer').style.display = 'block';
            } else if (page === 'sale') {
                document.querySelector('.sale-section').style.display = 'block';
                document.querySelector('.features-bar').style.display = 'grid';
                document.querySelector('.footer').style.display = 'block';
                renderSaleGrid();
            } else if (page === 'products') {
                document.querySelector('.categories-section').style.display = 'block';
                document.querySelector('.trending-section').style.display = 'block';
                document.querySelector('.features-bar').style.display = 'grid';
                document.querySelector('.footer').style.display = 'block';
            } else if (page === 'contact') {
                document.querySelector('.footer').style.display = 'block';
            }

            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        // ============ CART ============
        function addToCart() {
            cartCount++;
            document.getElementById('cartCount').textContent = cartCount;
            showToast('Added to cart!');
        }

        // ============ ADMIN ============
        function toggleAdmin() {
            const panel = document.getElementById('adminPanel');
            panel.classList.toggle('active');
            if (panel.classList.contains('active')) renderSaleTable();
        }

        function switchAdminTab(tab) {
            document.querySelectorAll('.admin-tab').forEach(t => t.classList.remove('active'));
            document.querySelectorAll('.admin-tab-content').forEach(c => c.classList.remove('active'));
            event.target.classList.add('active');
            document.getElementById('tab-' + tab).classList.add('active');
            if (tab === 'manage') renderSaleTable();
        }

        function addSaleItem() {
            const name = document.getElementById('saleName').value.trim();
            const originalPrice = parseFloat(document.getElementById('saleOriginalPrice').value);
            const salePrice = parseFloat(document.getElementById('salePrice').value);
            const image = document.getElementById('saleImage').value.trim() || "https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=400&h=400&fit=crop";
            const category = document.getElementById('saleCategory').value;

            if (!name || !originalPrice || !salePrice) {
                showToast('Please fill in all required fields!');
                return;
            }
            if (salePrice >= originalPrice) {
                showToast('Sale price must be lower than original!');
                return;
            }

            saleItems.push({ id: Date.now(), name, category, originalPrice, salePrice, image });

            document.getElementById('saleName').value = '';
            document.getElementById('saleOriginalPrice').value = '';
            document.getElementById('salePrice').value = '';
            document.getElementById('saleImage').value = '';

            showToast('Sale item added successfully!');
            switchAdminTab('manage');
            renderSaleTable();
        }

        function deleteSaleItem(id) {
            saleItems = saleItems.filter(item => item.id !== id);
            renderSaleTable();
            renderSaleGrid();
            showToast('Item removed from sale!');
        }

        // ============ RENDER SALE GRID ============
        function renderSaleGrid() {
            const grid = document.getElementById('saleGrid');
            if (saleItems.length === 0) {
                grid.innerHTML = '<div class="empty-state" style="grid-column: 1/-1;"><div class="empty-state-icon">&#128722;</div><h3>No sale items yet</h3><p>Check back soon for amazing deals!</p></div>';
                return;
            }
            grid.innerHTML = saleItems.map(item => {
                const discount = Math.round(((item.originalPrice - item.salePrice) / item.originalPrice) * 100);
                return `
                    <div class="sale-card">
                        <div class="sale-img-wrap">
                            <span class="sale-tag">-${discount}%</span>
                            <img class="sale-img" src="${item.image}" alt="${item.name}">
                        </div>
                        <div class="sale-info">
                            <p class="sale-category">${item.category}</p>
                            <h3 class="sale-name">${item.name}</h3>
                            <div class="sale-price-row">
                                <span class="sale-price">$${item.salePrice.toFixed(2)}</span>
                                <span class="sale-old-price">$${item.originalPrice.toFixed(2)}</span>
                                <span class="sale-save">Save $${(item.originalPrice - item.salePrice).toFixed(2)}</span>
                            </div>
                        </div>
                    </div>`;
            }).join('');
        }

        // ============ RENDER SALE TABLE ============
        function renderSaleTable() {
            const tbody = document.getElementById('saleTableBody');
            if (saleItems.length === 0) {
                tbody.innerHTML = '<tr><td colspan="6" class="empty-state"><div class="empty-state-icon">&#128722;</div><h3>No sale items yet</h3><p>Add items using the "Add Sale Item" tab</p></td></tr>';
                return;
            }
            tbody.innerHTML = saleItems.map(item => {
                const discount = Math.round(((item.originalPrice - item.salePrice) / item.originalPrice) * 100);
                return `
                    <tr>
                        <td><img class="table-img" src="${item.image}" alt=""></td>
                        <td><div class="table-name">${item.name}</div><div class="table-cat">${item.category}</div></td>
                        <td class="table-old">$${item.originalPrice.toFixed(2)}</td>
                        <td class="table-new">$${item.salePrice.toFixed(2)}</td>
                        <td class="table-discount">-${discount}%</td>
                        <td><button class="btn-remove" onclick="deleteSaleItem(${item.id})">Remove</button></td>
                    </tr>`;
            }).join('');
        }

        // ============ TOAST ============
        function showToast(msg) {
            const toast = document.getElementById('toast');
            toast.textContent = msg;
            toast.classList.add('show');
            setTimeout(() => toast.classList.remove('show'), 3000);
        }

        // ============ HERO SLIDER (1 MINUTE) ============
        const slides = document.querySelectorAll('.hero-slide');
        const dots = document.querySelectorAll('.slide-dot');
        const timerBar = document.getElementById('slideTimer');
        const counter = document.getElementById('currentSlideNum');
        let currentSlide = 0;
        const INTERVAL = 60000;
        let progress = 0;
        let t1, t2;

        function showSlide(i) {
            slides.forEach((s, idx) => s.classList.toggle('active', idx === i));
            dots.forEach((d, idx) => d.classList.toggle('active', idx === i));
            currentSlide = i;
            counter.textContent = String(i + 1).padStart(2, '0');
            resetProgress();
        }

        function nextSlide() {
            showSlide((currentSlide + 1) % slides.length);
        }

        function resetProgress() {
            progress = 0;
            timerBar.style.width = '0%';
        }

        function startProgress() {
            const step = 100 / (INTERVAL / 100);
            t2 = setInterval(() => {
                progress += step;
                if (progress >= 100) progress = 100;
                timerBar.style.width = progress + '%';
            }, 100);
        }

        function startSlider() {
            resetProgress();
            startProgress();
            t1 = setInterval(nextSlide, INTERVAL);
        }

        dots.forEach((dot, i) => {
            dot.addEventListener('click', () => {
                clearInterval(t1);
                clearInterval(t2);
                showSlide(i);
                startSlider();
            });
        });

        startSlider();

        // ============ INITIAL RENDERS ============
        renderSaleGrid();
        renderSaleTable();
    </script>

</body>
</html>
