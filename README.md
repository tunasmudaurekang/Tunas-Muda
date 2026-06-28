<!DOCTYPE html>
<html lang="id" data-theme="light">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Website Resmi Kelompok Tani Tunas Muda - Media Informasi dan Pelaporan kepada Kementerian Pertanian Republik Indonesia">
    <meta name="keywords" content="kelompok tani, tunas muda, pertanian, kementerian pertanian, pertanian modern, ulumanda, mamuju, sulawesi barat">
    <meta name="author" content="Kelompok Tani Tunas Muda">
    <meta name="robots" content="index, follow">

    <meta property="og:title" content="Kelompok Tani Tunas Muda">
    <meta property="og:description" content="Bersama Membangun Pertanian Modern, Mandiri, dan Berkelanjutan">
    <meta property="og:type" content="website">
    <meta property="og:image" content="https://z-cdn-media.chatglm.cn/files/dd5cad4e-3999-4350-8106-887e74fdf99b.jpeg?auth_key=1882580480-6c929be3d94242d6890df0d9ed92c321-0-356d5a41b55f9c2a2538dcdc17a279f9">

    <title>Kelompok Tani Tunas Muda — Pertanian Modern & Berkelanjutan</title>

    <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>🌾</text></svg>">

    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800;900&display=swap" rel="stylesheet">
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" rel="stylesheet">
    <link href="https://unpkg.com/aos@2.3.1/dist/aos.css" rel="stylesheet">
    <link href="https://cdn.jsdelivr.net/npm/swiper@11/swiper-bundle.min.css" rel="stylesheet">
    <link href="https://cdn.jsdelivr.net/npm/glightbox@3.3.0/dist/css/glightbox.min.css" rel="stylesheet">

    <style>
        :root {
            --primary: #1B5E20;
            --primary-light: #2E7D32;
            --secondary: #43A047;
            --secondary-light: #66BB6A;
            --accent-gold: #D4A017;
            --accent-gold-light: #F2C94C;
            --white: #FFFFFF;
            --gray-50: #FAFAFA;
            --gray-100: #F5F5F5;
            --gray-200: #EEEEEE;
            --gray-300: #E0E0E0;
            --gray-400: #BDBDBD;
            --gray-500: #9E9E9E;
            --gray-600: #757575;
            --gray-700: #616161;
            --gray-800: #424242;
            --gray-900: #212121;
            --bg-body: #FAFAFA;
            --bg-card: #FFFFFF;
            --bg-section: #FFFFFF;
            --bg-section-alt: #F5F5F5;
            --text-primary: #212121;
            --text-secondary: #616161;
            --text-muted: #9E9E9E;
            --border-color: #E0E0E0;
            --shadow-sm: 0 1px 3px rgba(0,0,0,0.08);
            --shadow-md: 0 4px 12px rgba(0,0,0,0.1);
            --shadow-lg: 0 8px 30px rgba(0,0,0,0.12);
            --shadow-xl: 0 20px 60px rgba(0,0,0,0.15);
            --glass-bg: rgba(255,255,255,0.85);
            --glass-border: rgba(255,255,255,0.3);
            --navbar-bg: transparent;
            --navbar-scrolled: rgba(27,94,32,0.97);
            --gradient-primary: linear-gradient(135deg, #1B5E20 0%, #43A047 100%);
            --gradient-hero: linear-gradient(135deg, rgba(27,94,32,0.92) 0%, rgba(67,160,71,0.85) 100%);
            --gradient-gold: linear-gradient(135deg, #D4A017 0%, #F2C94C 100%);
            --radius-sm: 8px;
            --radius-md: 12px;
            --radius-lg: 16px;
            --radius-xl: 24px;
            --transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }
        [data-theme="dark"] {
            --bg-body: #0F1A12;
            --bg-card: #1A2E1E;
            --bg-section: #152418;
            --bg-section-alt: #0F1A12;
            --text-primary: #E8F5E9;
            --text-secondary: #A5D6A7;
            --text-muted: #66BB6A;
            --border-color: #2E7D32;
            --shadow-sm: 0 1px 3px rgba(0,0,0,0.3);
            --shadow-md: 0 4px 12px rgba(0,0,0,0.4);
            --shadow-lg: 0 8px 30px rgba(0,0,0,0.5);
            --glass-bg: rgba(26,46,30,0.9);
            --glass-border: rgba(67,160,71,0.2);
            --gray-100: #1A2E1E;
            --gray-200: #2E4A34;
        }
        ::-webkit-scrollbar { width: 8px; }
        ::-webkit-scrollbar-track { background: var(--bg-body); }
        ::-webkit-scrollbar-thumb { background: var(--secondary); border-radius: 4px; }
        ::-webkit-scrollbar-thumb:hover { background: var(--primary); }
        * { margin: 0; padding: 0; box-sizing: border-box; }
        html { scroll-behavior: smooth; }
        body {
            font-family: 'Poppins', sans-serif;
            background: var(--bg-body);
            color: var(--text-primary);
            overflow-x: hidden;
            transition: background 0.3s, color 0.3s;
        }
        a { text-decoration: none; color: inherit; transition: var(--transition); }
        img { max-width: 100%; height: auto; }
        .page-section { display: none; }
        .page-section.active { display: block; }

        #loading-screen {
            position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            background: var(--gradient-primary);
            display: flex; flex-direction: column;
            align-items: center; justify-content: center;
            z-index: 99999; transition: opacity 0.5s, visibility 0.5s;
        }
        #loading-screen.hidden { opacity: 0; visibility: hidden; }
        .loader-icon { font-size: 60px; color: var(--white); margin-bottom: 20px; animation: loaderBounce 1s ease-in-out infinite; }
        @keyframes loaderBounce { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-20px); } }
        .loader-text { color: var(--white); font-size: 18px; font-weight: 500; letter-spacing: 2px; }
        .loader-bar { width: 200px; height: 3px; background: rgba(255,255,255,0.3); border-radius: 3px; margin-top: 20px; overflow: hidden; }
        .loader-bar-fill { height: 100%; width: 0; background: var(--accent-gold-light); border-radius: 3px; animation: loaderFill 1.5s ease forwards; }
        @keyframes loaderFill { to { width: 100%; } }

        #scroll-progress { position: fixed; top: 0; left: 0; height: 3px; background: var(--gradient-gold); z-index: 10001; width: 0; transition: width 0.1s; }

        .navbar-custom {
            position: fixed; top: 0; left: 0; width: 100%;
            padding: 16px 0; z-index: 10000;
            background: var(--navbar-bg); transition: var(--transition); backdrop-filter: blur(0px);
        }
        .navbar-custom.scrolled { background: var(--navbar-scrolled); padding: 10px 0; backdrop-filter: blur(20px); box-shadow: 0 4px 30px rgba(0,0,0,0.15); }
        .navbar-brand-custom { font-size: 20px; font-weight: 700; color: var(--white) !important; display: flex; align-items: center; gap: 10px; }
        .navbar-brand-custom .brand-icon { width: 40px; height: 40px; background: var(--gradient-gold); border-radius: 10px; display: flex; align-items: center; justify-content: center; font-size: 20px; }
        .nav-link-custom { color: rgba(255,255,255,0.85) !important; font-weight: 500; font-size: 14px; padding: 8px 16px !important; border-radius: var(--radius-sm); position: relative; transition: var(--transition); }
        .nav-link-custom:hover, .nav-link-custom.active { color: var(--white) !important; background: rgba(255,255,255,0.15); }
        .nav-link-custom.active::after { content: ''; position: absolute; bottom: 2px; left: 50%; transform: translateX(-50%); width: 20px; height: 2px; background: var(--accent-gold-light); border-radius: 2px; }
        .navbar-toggler-custom { border: 1px solid rgba(255,255,255,0.3) !important; padding: 6px 10px; border-radius: var(--radius-sm); }
        .navbar-toggler-custom .fa-bars { color: var(--white); font-size: 18px; }
        .nav-extra-btns { display: flex; align-items: center; gap: 8px; }
        .btn-dark-mode { width: 38px; height: 38px; border-radius: 50%; border: 1px solid rgba(255,255,255,0.3); background: transparent; color: var(--white); display: flex; align-items: center; justify-content: center; cursor: pointer; transition: var(--transition); font-size: 14px; }
        .btn-dark-mode:hover { background: rgba(255,255,255,0.15); border-color: rgba(255,255,255,0.5); }

        .hero-section { position: relative; min-height: 100vh; display: flex; align-items: center; overflow: hidden; }
        .hero-bg { position: absolute; top: 0; left: 0; width: 100%; height: 100%; background: url('https://picsum.photos/seed/sawah-sulawesi/1920/1080') center/cover no-repeat; }
        .hero-bg::after { content: ''; position: absolute; top: 0; left: 0; width: 100%; height: 100%; background: var(--gradient-hero); }
        .hero-particles { position: absolute; top: 0; left: 0; width: 100%; height: 100%; overflow: hidden; z-index: 1; }
        .particle { position: absolute; background: rgba(255,255,255,0.1); border-radius: 50%; animation: particleFloat linear infinite; }
        @keyframes particleFloat { 0% { transform: translateY(100vh) rotate(0deg); opacity: 0; } 10% { opacity: 1; } 90% { opacity: 1; } 100% { transform: translateY(-10vh) rotate(720deg); opacity: 0; } }
        .hero-content { position: relative; z-index: 2; }
        .hero-badge { display: inline-flex; align-items: center; gap: 8px; background: rgba(255,255,255,0.15); backdrop-filter: blur(10px); border: 1px solid rgba(255,255,255,0.2); border-radius: 50px; padding: 8px 20px; color: var(--accent-gold-light); font-size: 13px; font-weight: 500; margin-bottom: 24px; }
        .hero-title { font-size: clamp(2rem, 5vw, 3.5rem); font-weight: 800; color: var(--white); line-height: 1.15; margin-bottom: 20px; }
        .hero-title .typed-text { color: var(--accent-gold-light); }
        .hero-subtitle { font-size: clamp(1rem, 2vw, 1.2rem); color: rgba(255,255,255,0.85); font-weight: 300; line-height: 1.7; margin-bottom: 36px; max-width: 600px; }
        .hero-btns { display: flex; gap: 14px; flex-wrap: wrap; }
        .btn-primary-custom { background: var(--gradient-gold); color: var(--gray-900); font-weight: 600; font-size: 14px; padding: 14px 32px; border-radius: 50px; border: none; cursor: pointer; transition: var(--transition); position: relative; overflow: hidden; display: inline-flex; align-items: center; gap: 8px; }
        .btn-primary-custom:hover { transform: translateY(-2px); box-shadow: 0 8px 25px rgba(212,160,23,0.4); color: var(--gray-900); }
        .btn-outline-custom { background: transparent; color: var(--white); font-weight: 500; font-size: 14px; padding: 14px 32px; border-radius: 50px; border: 2px solid rgba(255,255,255,0.4); cursor: pointer; transition: var(--transition); display: inline-flex; align-items: center; gap: 8px; }
        .btn-outline-custom:hover { background: rgba(255,255,255,0.15); border-color: var(--white); color: var(--white); }
        .hero-stats-mini { display: flex; gap: 40px; margin-top: 50px; padding-top: 30px; border-top: 1px solid rgba(255,255,255,0.15); }
        .hero-stat-item { text-align: left; }
        .hero-stat-num { font-size: 28px; font-weight: 800; color: var(--accent-gold-light); line-height: 1; }
        .hero-stat-label { font-size: 12px; color: rgba(255,255,255,0.7); margin-top: 4px; }
        .hero-image-col { position: relative; z-index: 2; display: none; }
        @media(min-width:992px) { .hero-image-col { display: block; } }
        .hero-image-wrapper { position: relative; border-radius: var(--radius-xl); overflow: hidden; box-shadow: var(--shadow-xl); animation: heroImageFloat 6s ease-in-out infinite; }
        @keyframes heroImageFloat { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-15px); } }
        .hero-image-wrapper img { width: 100%; height: 400px; object-fit: cover; }
        .hero-image-badge { position: absolute; bottom: 20px; left: 20px; right: 20px; background: var(--glass-bg); backdrop-filter: blur(20px); border: 1px solid var(--glass-border); border-radius: var(--radius-md); padding: 16px 20px; display: flex; align-items: center; gap: 12px; }
        .hero-image-badge i { width: 40px; height: 40px; background: var(--gradient-primary); border-radius: 10px; display: flex; align-items: center; justify-content: center; color: var(--white); font-size: 16px; }
        .hero-image-badge-text { font-size: 12px; color: var(--text-secondary); }
        .hero-image-badge-title { font-size: 14px; font-weight: 600; color: var(--text-primary); }

        .section-padding { padding: 80px 0; }
        @media(min-width:768px) { .section-padding { padding: 100px 0; } }
        .section-label { display: inline-flex; align-items: center; gap: 8px; font-size: 13px; font-weight: 600; color: var(--secondary); text-transform: uppercase; letter-spacing: 2px; margin-bottom: 12px; }
        .section-label i { font-size: 10px; }
        .section-title { font-size: clamp(1.5rem, 3vw, 2.2rem); font-weight: 700; color: var(--text-primary); line-height: 1.3; margin-bottom: 16px; }
        .section-desc { font-size: 15px; color: var(--text-secondary); line-height: 1.7; max-width: 600px; }
        .bg-section { background: var(--bg-section); }
        .bg-section-alt { background: var(--bg-section-alt); }

        .card-custom { background: var(--bg-card); border: 1px solid var(--border-color); border-radius: var(--radius-lg); overflow: hidden; transition: var(--transition); height: 100%; }
        .card-custom:hover { transform: translateY(-5px); box-shadow: var(--shadow-lg); border-color: var(--secondary); }
        .card-custom-img { width: 100%; height: 220px; object-fit: cover; transition: transform 0.5s; }
        .card-custom:hover .card-custom-img { transform: scale(1.05); }
        .card-custom-body { padding: 24px; }
        .card-custom-category { display: inline-block; font-size: 11px; font-weight: 600; color: var(--secondary); background: rgba(67,160,71,0.1); padding: 4px 12px; border-radius: 50px; text-transform: uppercase; letter-spacing: 1px; margin-bottom: 12px; }
        .card-custom-title { font-size: 17px; font-weight: 600; color: var(--text-primary); margin-bottom: 8px; line-height: 1.4; }
        .card-custom-meta { display: flex; align-items: center; gap: 14px; font-size: 12px; color: var(--text-muted); margin-bottom: 12px; flex-wrap: wrap; }
        .card-custom-meta i { color: var(--secondary); margin-right: 4px; }
        .card-custom-text { font-size: 13px; color: var(--text-secondary); line-height: 1.7; margin-bottom: 16px; }
        .card-custom-link { font-size: 13px; font-weight: 600; color: var(--primary); display: inline-flex; align-items: center; gap: 6px; }
        .card-custom-link:hover { color: var(--secondary); gap: 10px; }

        .visi-card { background: var(--gradient-primary); border-radius: var(--radius-lg); padding: 40px; color: var(--white); position: relative; overflow: hidden; }
        .visi-card::before { content: ''; position: absolute; top: -50px; right: -50px; width: 200px; height: 200px; border-radius: 50%; background: rgba(255,255,255,0.05); }
        .visi-card-icon { width: 56px; height: 56px; background: rgba(255,255,255,0.15); border-radius: var(--radius-md); display: flex; align-items: center; justify-content: center; font-size: 24px; margin-bottom: 20px; }
        .visi-card h4 { font-size: 20px; font-weight: 700; margin-bottom: 12px; }
        .visi-card p { font-size: 14px; line-height: 1.8; opacity: 0.9; }
        .misi-item { display: flex; gap: 14px; padding: 16px 0; border-bottom: 1px solid var(--border-color); }
        .misi-item:last-child { border-bottom: none; }
        .misi-num { width: 32px; height: 32px; min-width: 32px; background: var(--gradient-primary); border-radius: 50%; display: flex; align-items: center; justify-content: center; color: var(--white); font-size: 13px; font-weight: 700; }
        .misi-text { font-size: 14px; color: var(--text-secondary); line-height: 1.7; }

        .stats-section { background: var(--gradient-primary); position: relative; overflow: hidden; }
        .stats-section::before { content: ''; position: absolute; top: 0; left: 0; width: 100%; height: 100%; background: url('https://picsum.photos/seed/pattern-agri2/1920/400') center/cover; opacity: 0.1; }
        .stat-item { text-align: center; padding: 20px; position: relative; z-index: 1; }
        .stat-icon { width: 60px; height: 60px; margin: 0 auto 16px; background: rgba(255,255,255,0.15); border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 24px; color: var(--accent-gold-light); }
        .stat-number { font-size: clamp(2rem, 4vw, 2.8rem); font-weight: 800; color: var(--white); line-height: 1; }
        .stat-number span { color: var(--accent-gold-light); }
        .stat-label { font-size: 13px; color: rgba(255,255,255,0.7); margin-top: 8px; font-weight: 400; }

        .gallery-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; }
        @media(max-width:768px) { .gallery-grid { grid-template-columns: repeat(2, 1fr); } }
        .gallery-item { position: relative; border-radius: var(--radius-md); overflow: hidden; cursor: pointer; aspect-ratio: 1; }
        .gallery-item img { width: 100%; height: 100%; object-fit: cover; transition: transform 0.5s; }
        .gallery-item:hover img { transform: scale(1.1); }
        .gallery-overlay { position: absolute; top: 0; left: 0; width: 100%; height: 100%; background: linear-gradient(to top, rgba(27,94,32,0.8) 0%, transparent 60%); display: flex; align-items: flex-end; padding: 20px; opacity: 0; transition: var(--transition); }
        .gallery-item:hover .gallery-overlay { opacity: 1; }
        .gallery-overlay-text { color: var(--white); font-size: 13px; font-weight: 500; }
        .gallery-overlay i { position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); font-size: 24px; color: var(--white); opacity: 0; transition: var(--transition); }
        .gallery-item:hover .gallery-overlay i { opacity: 1; }

        .cta-section { background: var(--gradient-primary); position: relative; overflow: hidden; padding: 80px 0; }
        .cta-section::before { content: ''; position: absolute; top: -100px; right: -100px; width: 400px; height: 400px; border-radius: 50%; background: rgba(255,255,255,0.05); }
        .cta-section::after { content: ''; position: absolute; bottom: -80px; left: -80px; width: 300px; height: 300px; border-radius: 50%; background: rgba(255,255,255,0.03); }

        .swiper-testimonial { padding: 20px 0 50px; }
        .testimonial-card { background: var(--bg-card); border: 1px solid var(--border-color); border-radius: var(--radius-lg); padding: 32px; transition: var(--transition); }
        .testimonial-card:hover { box-shadow: var(--shadow-md); }
        .testimonial-stars { color: var(--accent-gold); font-size: 14px; margin-bottom: 16px; }
        .testimonial-text { font-size: 14px; color: var(--text-secondary); line-height: 1.8; margin-bottom: 20px; font-style: italic; }
        .testimonial-author { display: flex; align-items: center; gap: 14px; }
        .testimonial-avatar { width: 48px; height: 48px; border-radius: 50%; object-fit: cover; border: 2px solid var(--secondary); }
        .testimonial-name { font-size: 14px; font-weight: 600; color: var(--text-primary); }
        .testimonial-role { font-size: 12px; color: var(--text-muted); }
        .swiper-pagination-bullet-active { background: var(--primary) !important; }

        .faq-accordion .accordion-item { background: var(--bg-card); border: 1px solid var(--border-color); border-radius: var(--radius-md) !important; margin-bottom: 12px; overflow: hidden; }
        .faq-accordion .accordion-button { font-size: 15px; font-weight: 600; color: var(--text-primary); background: transparent; padding: 18px 24px; box-shadow: none !important; }
        .faq-accordion .accordion-button:not(.collapsed) { color: var(--primary); background: rgba(67,160,71,0.05); }
        .faq-accordion .accordion-button::after { background-image: url("data:image/svg+xml,%3csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16' fill='%2343A047'%3e%3cpath fill-rule='evenodd' d='M1.646 4.646a.5.5 0 0 1 .708 0L8 10.293l5.646-5.647a.5.5 0 0 1 .708.708l-6 6a.5.5 0 0 1-.708 0l-6-6a.5.5 0 0 1 0-.708z'/%3e%3c/svg%3e"); }
        .faq-accordion .accordion-body { font-size: 14px; color: var(--text-secondary); line-height: 1.8; padding: 0 24px 18px; }

        .newsletter-section { background: var(--bg-section-alt); }
        .newsletter-card { background: var(--bg-card); border: 1px solid var(--border-color); border-radius: var(--radius-xl); padding: 48px; position: relative; overflow: hidden; }
        .newsletter-card::before { content: ''; position: absolute; top: 0; left: 0; width: 100%; height: 4px; background: var(--gradient-primary); }
        .newsletter-input-group { display: flex; gap: 12px; max-width: 500px; }
        @media(max-width:576px) { .newsletter-input-group { flex-direction: column; } }
        .newsletter-input { flex: 1; padding: 14px 20px; border: 1px solid var(--border-color); border-radius: 50px; font-size: 14px; font-family: 'Poppins', sans-serif; background: var(--bg-body); color: var(--text-primary); outline: none; transition: var(--transition); }
        .newsletter-input:focus { border-color: var(--secondary); }
        .btn-newsletter { background: var(--gradient-primary); color: var(--white); font-weight: 600; font-size: 14px; padding: 14px 28px; border-radius: 50px; border: none; cursor: pointer; transition: var(--transition); white-space: nowrap; font-family: 'Poppins', sans-serif; }
        .btn-newsletter:hover { transform: translateY(-2px); box-shadow: 0 8px 20px rgba(27,94,32,0.3); color: var(--white); }

        .page-banner { position: relative; padding: 160px 0 80px; background: var(--gradient-hero); overflow: hidden; }
        .page-banner::before { content: ''; position: absolute; top: 0; left: 0; width: 100%; height: 100%; background: url('https://picsum.photos/seed/banner-sulawesi/1920/600') center/cover; opacity: 0.15; }
        .page-banner-title { font-size: clamp(1.8rem, 4vw, 2.8rem); font-weight: 800; color: var(--white); margin-bottom: 8px; }
        .page-banner-breadcrumb { display: flex; align-items: center; gap: 8px; font-size: 14px; color: rgba(255,255,255,0.7); }
        .page-banner-breadcrumb a { color: rgba(255,255,255,0.7); }
        .page-banner-breadcrumb a:hover { color: var(--accent-gold-light); }
        .page-banner-breadcrumb .current { color: var(--accent-gold-light); }

        .sejarah-text { font-size: 15px; color: var(--text-secondary); line-height: 1.9; }
        .profil-table { width: 100%; border-collapse: separate; border-spacing: 0; }
        .profil-table tr { border-bottom: 1px solid var(--border-color); }
        .profil-table td { padding: 14px 16px; font-size: 14px; vertical-align: top; }
        .profil-table td:first-child { font-weight: 600; color: var(--text-primary); width: 220px; white-space: nowrap; }
        .profil-table td:last-child { color: var(--text-secondary); }

        .struktur-card { background: var(--bg-card); border: 1px solid var(--border-color); border-radius: var(--radius-lg); padding: 32px 20px; text-align: center; transition: var(--transition); }
        .struktur-card:hover { transform: translateY(-5px); box-shadow: var(--shadow-lg); border-color: var(--secondary); }
        .struktur-avatar { width: 110px; height: 110px; border-radius: 50%; object-fit: cover; margin: 0 auto 16px; border: 3px solid var(--secondary); padding: 3px; background: var(--bg-card); }
        .struktur-name { font-size: 15px; font-weight: 700; color: var(--text-primary); line-height: 1.3; }
        .struktur-role { font-size: 12px; color: var(--secondary); font-weight: 600; margin-top: 4px; }
        .struktur-npwp { font-size: 10px; color: var(--text-muted); margin-top: 6px; word-break: break-all; }

        .sambutan-card { background: var(--bg-card); border: 1px solid var(--border-color); border-radius: var(--radius-lg); padding: 40px; position: relative; }
        .sambutan-card::before { content: '\201C'; position: absolute; top: 16px; left: 24px; font-size: 72px; color: var(--secondary); opacity: 0.2; font-family: Georgia, serif; line-height: 1; }
        .sambutan-text { font-size: 15px; color: var(--text-secondary); line-height: 1.9; font-style: italic; }

        .filter-btns { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 30px; }
        .filter-btn { padding: 8px 20px; border-radius: 50px; border: 1px solid var(--border-color); background: var(--bg-card); color: var(--text-secondary); font-size: 13px; font-weight: 500; cursor: pointer; transition: var(--transition); font-family: 'Poppins', sans-serif; }
        .filter-btn:hover, .filter-btn.active { background: var(--gradient-primary); color: var(--white); border-color: var(--primary); }
        .search-box { position: relative; max-width: 350px; }
        .search-box input { width: 100%; padding: 12px 20px 12px 44px; border: 1px solid var(--border-color); border-radius: 50px; font-size: 14px; font-family: 'Poppins', sans-serif; background: var(--bg-card); color: var(--text-primary); outline: none; transition: var(--transition); }
        .search-box input:focus { border-color: var(--secondary); }
        .search-box i { position: absolute; left: 18px; top: 50%; transform: translateY(-50%); color: var(--text-muted); font-size: 14px; }

        .masonry-grid { columns: 4; column-gap: 16px; }
        @media(max-width:1200px) { .masonry-grid { columns: 3; } }
        @media(max-width:768px) { .masonry-grid { columns: 2; } }
        @media(max-width:480px) { .masonry-grid { columns: 1; } }
        .masonry-item { break-inside: avoid; margin-bottom: 16px; border-radius: var(--radius-md); overflow: hidden; position: relative; cursor: pointer; }
        .masonry-item img { width: 100%; display: block; transition: transform 0.5s; }
        .masonry-item:hover img { transform: scale(1.08); }
        .masonry-overlay { position: absolute; inset: 0; background: linear-gradient(to top, rgba(27,94,32,0.85) 0%, transparent 50%); display: flex; flex-direction: column; justify-content: flex-end; padding: 20px; opacity: 0; transition: var(--transition); }
        .masonry-item:hover .masonry-overlay { opacity: 1; }
        .masonry-overlay h6 { color: var(--white); font-size: 14px; font-weight: 600; }
        .masonry-overlay p { color: rgba(255,255,255,0.7); font-size: 12px; }
        .masonry-overlay .zoom-icon { position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); width: 44px; height: 44px; background: rgba(255,255,255,0.2); backdrop-filter: blur(10px); border-radius: 50%; display: flex; align-items: center; justify-content: center; color: var(--white); font-size: 18px; }

        .contact-info-card { background: var(--bg-card); border: 1px solid var(--border-color); border-radius: var(--radius-lg); padding: 24px; display: flex; align-items: flex-start; gap: 16px; transition: var(--transition); }
        .contact-info-card:hover { transform: translateY(-3px); box-shadow: var(--shadow-md); }
        .contact-info-icon { width: 48px; height: 48px; min-width: 48px; background: rgba(67,160,71,0.1); border-radius: var(--radius-md); display: flex; align-items: center; justify-content: center; color: var(--secondary); font-size: 18px; }
        .contact-info-label { font-size: 12px; color: var(--text-muted); margin-bottom: 4px; }
        .contact-info-value { font-size: 14px; font-weight: 600; color: var(--text-primary); }
        .form-control-custom { width: 100%; padding: 14px 20px; border: 1px solid var(--border-color); border-radius: var(--radius-md); font-size: 14px; font-family: 'Poppins', sans-serif; background: var(--bg-body); color: var(--text-primary); outline: none; transition: var(--transition); }
        .form-control-custom:focus { border-color: var(--secondary); box-shadow: 0 0 0 3px rgba(67,160,71,0.1); }
        .form-control-custom.is-invalid { border-color: #dc3545; }
        .invalid-feedback { font-size: 12px; color: #dc3545; margin-top: 4px; display: none; }
        .is-invalid ~ .invalid-feedback { display: block; }
        textarea.form-control-custom { resize: vertical; min-height: 120px; }

        .footer { background: #0D1B10; color: rgba(255,255,255,0.7); padding: 60px 0 0; }
        .footer-brand { font-size: 20px; font-weight: 700; color: var(--white); display: flex; align-items: center; gap: 10px; margin-bottom: 16px; }
        .footer-brand .brand-icon { width: 40px; height: 40px; background: var(--gradient-gold); border-radius: 10px; display: flex; align-items: center; justify-content: center; font-size: 20px; }
        .footer-desc { font-size: 13px; line-height: 1.8; margin-bottom: 20px; }
        .footer-social { display: flex; gap: 10px; }
        .footer-social a { width: 38px; height: 38px; border-radius: 50%; border: 1px solid rgba(255,255,255,0.15); display: flex; align-items: center; justify-content: center; color: rgba(255,255,255,0.7); font-size: 14px; transition: var(--transition); }
        .footer-social a:hover { background: var(--secondary); border-color: var(--secondary); color: var(--white); }
        .footer-title { font-size: 16px; font-weight: 600; color: var(--white); margin-bottom: 20px; }
        .footer-links { list-style: none; padding: 0; }
        .footer-links li { margin-bottom: 10px; }
        .footer-links a { font-size: 13px; color: rgba(255,255,255,0.6); display: flex; align-items: center; gap: 8px; }
        .footer-links a:hover { color: var(--accent-gold-light); padding-left: 4px; }
        .footer-contact-item { display: flex; gap: 12px; margin-bottom: 14px; font-size: 13px; }
        .footer-contact-item i { color: var(--secondary); margin-top: 3px; min-width: 16px; }
        .footer-bottom { border-top: 1px solid rgba(255,255,255,0.08); padding: 20px 0; margin-top: 40px; text-align: center; font-size: 13px; }

        .wa-float { position: fixed; bottom: 24px; right: 24px; z-index: 9998; width: 56px; height: 56px; border-radius: 50%; background: #25D366; color: var(--white); font-size: 26px; display: flex; align-items: center; justify-content: center; box-shadow: 0 4px 20px rgba(37,211,102,0.4); transition: var(--transition); cursor: pointer; }
        .wa-float:hover { transform: scale(1.1); box-shadow: 0 6px 30px rgba(37,211,102,0.5); }
        .back-to-top { position: fixed; bottom: 90px; right: 24px; z-index: 9998; width: 44px; height: 44px; border-radius: 50%; background: var(--gradient-primary); color: var(--white); font-size: 16px; display: flex; align-items: center; justify-content: center; cursor: pointer; opacity: 0; visibility: hidden; transition: var(--transition); border: none; }
        .back-to-top.visible { opacity: 1; visibility: visible; }
        .back-to-top:hover { transform: translateY(-3px); box-shadow: var(--shadow-md); }

        .gslide-description { font-family: 'Poppins', sans-serif !important; }

        @media(max-width: 991px) {
            .navbar-collapse { background: var(--navbar-scrolled); border-radius: var(--radius-md); padding: 16px; margin-top: 12px; backdrop-filter: blur(20px); }
            .hero-stats-mini { gap: 24px; }
            .hero-stat-num { font-size: 22px; }
            .newsletter-card { padding: 32px 24px; }
        }
        @media(max-width: 576px) {
            .hero-stats-mini { flex-direction: column; gap: 16px; }
            .hero-stats-mini .hero-stat-item { text-align: left; }
            .section-padding { padding: 60px 0; }
            .profil-table td:first-child { width: 160px; white-space: normal; }
        }

        .toast-custom { position: fixed; top: 100px; right: 24px; z-index: 10002; background: var(--bg-card); border: 1px solid var(--border-color); border-left: 4px solid var(--secondary); border-radius: var(--radius-md); padding: 16px 24px; box-shadow: var(--shadow-lg); transform: translateX(120%); transition: transform 0.4s; max-width: 350px; }
        .toast-custom.show { transform: translateX(0); }
        .toast-custom-title { font-size: 14px; font-weight: 600; color: var(--text-primary); }
        .toast-custom-msg { font-size: 13px; color: var(--text-secondary); margin-top: 4px; }
        .no-results { text-align: center; padding: 60px 20px; color: var(--text-muted); display: none; }
        .no-results i { font-size: 48px; margin-bottom: 16px; display: block; }
    </style>
</head>
<body>

    <div id="loading-screen">
        <div class="loader-icon">🌾</div>
        <div class="loader-text">TUNAS MUDA</div>
        <div class="loader-bar"><div class="loader-bar-fill"></div></div>
    </div>

    <div id="scroll-progress"></div>

    <nav class="navbar-custom" id="navbar">
        <div class="container">
            <div class="d-flex align-items-center justify-content-between">
                <a href="#" class="navbar-brand-custom" onclick="navigateTo('beranda')">
                    <span class="brand-icon">🌾</span>
                    <span>Tunas Muda</span>
                </a>
                <button class="navbar-toggler navbar-toggler-custom d-lg-none" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
                    <i class="fas fa-bars"></i>
                </button>
                <div class="collapse navbar-collapse" id="navbarNav">
                    <ul class="navbar-nav mx-auto">
                        <li class="nav-item"><a class="nav-link nav-link-custom active" href="#" data-page="beranda" onclick="navigateTo('beranda')">Beranda</a></li>
                        <li class="nav-item"><a class="nav-link nav-link-custom" href="#" data-page="profil" onclick="navigateTo('profil')">Profil Kelompok</a></li>
                        <li class="nav-item"><a class="nav-link nav-link-custom" href="#" data-page="kegiatan" onclick="navigateTo('kegiatan')">Kegiatan Kelompok</a></li>
                        <li class="nav-item"><a class="nav-link nav-link-custom" href="#" data-page="galeri" onclick="navigateTo('galeri')">Galeri Kelompok</a></li>
                        <li class="nav-item"><a class="nav-link nav-link-custom" href="#" data-page="kontak" onclick="navigateTo('kontak')">Kontak</a></li>
                    </ul>
                    <div class="nav-extra-btns">
                        <button class="btn-dark-mode" onclick="toggleDarkMode()" title="Dark Mode" aria-label="Toggle Dark Mode">
                            <i class="fas fa-moon" id="dark-mode-icon"></i>
                        </button>
                    </div>
                </div>
            </div>
        </div>
    </nav>

    <!-- ==========================================
         PAGE: BERANDA
         ========================================== -->
    <div id="page-beranda" class="page-section active">
        <section class="hero-section">
            <div class="hero-bg"></div>
            <div class="hero-particles" id="hero-particles"></div>
            <div class="container">
                <div class="row align-items-center">
                    <div class="col-lg-7 hero-content" data-aos="fade-right" data-aos-duration="1000">
                        <div class="hero-badge"><i class="fas fa-seedling"></i> Kelompok Tani Resmi Terdaftar</div>
                        <h1 class="hero-title">Selamat Datang di Website<br><span class="typed-text" id="typed-text"></span></h1>
                        <p class="hero-subtitle">Bersama Membangun Pertanian Modern, Mandiri, dan Berkelanjutan. Didukung oleh Kementerian Pertanian Republik Indonesia.</p>
                        <div class="hero-btns">
                            <button class="btn-primary-custom" onclick="navigateTo('profil')"><i class="fas fa-users"></i> Lihat Profil</button>
                            <button class="btn-outline-custom" onclick="navigateTo('kegiatan')"><i class="fas fa-calendar-alt"></i> Kegiatan Kami</button>
                        </div>
                        <div class="hero-stats-mini">
                            <div class="hero-stat-item"><div class="hero-stat-num">25</div><div class="hero-stat-label">Anggota Aktif</div></div>
                            <div class="hero-stat-item"><div class="hero-stat-num">30</div><div class="hero-stat-label">Hektar Lahan</div></div>
                            <div class="hero-stat-item"><div class="hero-stat-num">7</div><div class="hero-stat-label">Tahun Berdiri</div></div>
                        </div>
                    </div>
                    <div class="foto komoditas nilam.jpg" data-aos="fade-left" data-aos-duration="1000" data-aos-delay="300">
                        <div class="hero-image-wrapper">
                            <img src="foto komoditas nilam.jpg" alt="Petani Tunas Muda" loading="lazy">
                            <div class="foto komoditas nilam.jpg">
                                <i class="fas fa-award"></i>
                                <div><div class="foto komoditas nilam.jpg">Penghargaan kelompok</div><div class="foto komoditas nilam.jpg">Kelompok Tani Terbaik 2024</div></div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- TENTANG KAMI — FOTO ASLI SAWAH BERTINGKAT -->
        <section class="section-padding bg-section">
            <div class="container">
                <div class="row align-items-center g-5">
                    <div class="col-lg-6" data-aos="fade-right">
                        <div style="border-radius:var(--radius-xl);overflow:hidden;position:relative;">
                            <img src="https://z-cdn-media.chatglm.cn/files/dd5cad4e-3999-4350-8106-887e74fdf99b.jpeg?auth_key=1882580480-6c929be3d94242d6890df0d9ed92c321-0-356d5a41b55f9c2a2538dcdc17a279f9" alt="Sawah Kelompok Tani Tunas Muda" style="width:100%;height:400px;object-fit:cover;" loading="lazy">
                            <div style="position:absolute;bottom:20px;right:20px;background:var(--gradient-primary);color:var(--white);padding:16px 24px;border-radius:var(--radius-md);text-align:center;">
                                <div style="font-size:28px;font-weight:800;line-height:1;">7+</div>
                                <div style="font-size:12px;opacity:0.8;">Tahun Pengalaman</div>
                            </div>
                        </div>
                    </div>
                    <div class="col-lg-6" data-aos="fade-left">
                        <div class="section-label"><i class="fas fa-circle"></i> Tentang Kami</div>
                        <h2 class="section-title">Kelompok Tani Tunas Muda</h2>
                        <p class="section-desc" style="margin-bottom:20px;">Kelompok Tani Tunas Muda merupakan organisasi petani yang berlokasi di Jalan Poros Salutambung – Urekang, Dusun Batannato, Desa Popenga, Kecamatan Ulumanda. Kami berkomitmen untuk meningkatkan kesejahteraan petani melalui penerapan teknologi pertanian modern dan berkelanjutan.</p>
                        <p class="section-desc" style="margin-bottom:24px;">Dengan dukungan pembinaan dari Kementerian Pertanian RI, kami terus berkembang menjadi kelompok tani yang produktif, inovatif, dan menjadi contoh bagi kelompok tani lainnya di wilayah Ulumanda dan sekitarnya.</p>
                        <button class="btn-primary-custom" onclick="navigateTo('profil')">Selengkapnya <i class="fas fa-arrow-right"></i></button>
                    </div>
                </div>
            </div>
        </section>

        <section class="section-padding bg-section-alt">
            <div class="container">
                <div class="text-center mb-5" data-aos="fade-up">
                    <div class="section-label justify-content-center"><i class="fas fa-circle"></i> Visi & Misi</div>
                    <h2 class="section-title">Arah & Tujuan Kami</h2>
                </div>
                <div class="row g-4">
                    <div class="col-lg-5" data-aos="fade-right">
                        <div class="visi-card h-100">
                            <div class="visi-card-icon"><i class="fas fa-eye"></i></div>
                            <h4>Visi</h4>
                            <p>Menjadi kelompok tani unggulan yang mandiri, berdaya saing tinggi, dan berwawasan lingkungan dalam mendukung ketahanan pangan nasional.</p>
                        </div>
                    </div>
                    <div class="col-lg-7" data-aos="fade-left">
                        <div class="card-custom" style="padding:32px;">
                            <h5 style="font-size:18px;font-weight:700;color:var(--text-primary);margin-bottom:20px;display:flex;align-items:center;gap:10px;">
                                <span style="width:36px;height:36px;background:rgba(67,160,71,0.1);border-radius:8px;display:flex;align-items:center;justify-content:center;color:var(--secondary);font-size:16px;"><i class="fas fa-bullseye"></i></span> Misi
                            </h5>
                            <div class="misi-item"><div class="misi-num">1</div><div class="misi-text">Meningkatkan kapasitas dan kompetensi anggota melalui pelatihan pertanian berkelanjutan.</div></div>
                            <div class="misi-item"><div class="misi-num">2</div><div class="misi-text">Menerapkan teknologi pertanian modern yang ramah lingkungan dan efisien.</div></div>
                            <div class="misi-item"><div class="misi-num">3</div><div class="misi-text">Membangun jaringan kemitraan dengan pemerintah, swasta, dan lembaga pendidikan.</div></div>
                            <div class="misi-item"><div class="misi-num">4</div><div class="misi-text">Meningkatkan akses pasar dan nilai tambah produk pertanian anggota.</div></div>
                            <div class="misi-item"><div class="misi-num">5</div><div class="misi-text">Mendukung program ketahanan pangan nasional sesuai arahan Kementerian Pertanian RI.</div></div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <section class="stats-section section-padding">
            <div class="container position-relative" style="z-index:1;">
                <div class="row">
                    <div class="col-6 col-md-3" data-aos="fade-up" data-aos-delay="0"><div class="stat-item"><div class="stat-icon"><i class="fas fa-users"></i></div><div class="stat-number"><span class="counter" data-target="25">0</span><span>+</span></div><div class="stat-label">Anggota Aktif</div></div></div>
                    <div class="col-6 col-md-3" data-aos="fade-up" data-aos-delay="100"><div class="stat-item"><div class="stat-icon"><i class="fas fa-map"></i></div><div class="stat-number"><span class="counter" data-target="30">0</span><span> Ha</span></div><div class="stat-label">Luas Lahan</div></div></div>
                    <div class="col-6 col-md-3" data-aos="fade-up" data-aos-delay="200"><div class="stat-item"><div class="stat-icon"><i class="fas fa-clipboard-list"></i></div><div class="stat-number"><span class="counter" data-target="30">0</span><span>+</span></div><div class="stat-label">Program Kegiatan</div></div></div>
                    <div class="col-6 col-md-3" data-aos="fade-up" data-aos-delay="300"><div class="stat-item"><div class="stat-icon"><i class="fas fa-trophy"></i></div><div class="stat-number"><span class="counter" data-target="7">0</span><span> Th</span></div><div class="stat-label">Tahun Berdiri</div></div></div>
                </div>
            </div>
        </section>

        <section class="section-padding bg-section">
            <div class="container">
                <div class="d-flex flex-wrap justify-content-between align-items-end mb-5">
                    <div data-aos="fade-up"><div class="section-label"><i class="fas fa-circle"></i> Kegiatan Terbaru</div><h2 class="section-title">Aktivitas Terkini</h2></div>
                    <a href="#" class="card-custom-link" onclick="navigateTo('kegiatan')" data-aos="fade-up" data-aos-delay="100">Lihat Semua <i class="fas fa-arrow-right"></i></a>
                </div>
                <div class="row g-4">
                    <div class="col-md-6 col-lg-4" data-aos="fade-up"><div class="card-custom"><div style="overflow:hidden;"><img src="https://picsum.photos/seed/kegiatan-panen-sul/600/400" alt="Panen Raya" class="card-custom-img" loading="lazy"></div><div class="card-custom-body"><div class="card-custom-category">Panen</div><h5 class="card-custom-title">Panen Raya Padi Musim Tanam 2024</h5><div class="card-custom-meta"><span><i class="fas fa-calendar"></i> 15 Des 2024</span><span><i class="fas fa-map-marker-alt"></i> Lahan Dusun Batannato</span></div><p class="card-custom-text">Panen raya berhasil mencapai hasil 6.5 ton/ha, meningkat 15% dari musim sebelumnya.</p><a href="#" class="card-custom-link" onclick="showToast('Informasi','Detail kegiatan akan segera tersedia.');return false;">Baca Selengkapnya <i class="fas fa-arrow-right"></i></a></div></div></div>
                    <div class="col-md-6 col-lg-4" data-aos="fade-up" data-aos-delay="100"><div class="card-custom"><div style="overflow:hidden;"><img src="https://picsum.photos/seed/kegiatan-pelatihan-sul/600/400" alt="Pelatihan" class="card-custom-img" loading="lazy"></div><div class="card-custom-body"><div class="card-custom-category">Pelatihan</div><h5 class="card-custom-title">Pelatihan Penggunaan Drone Pertanian</h5><div class="card-custom-meta"><span><i class="fas fa-calendar"></i> 08 Des 2024</span><span><i class="fas fa-map-marker-alt"></i> Balai Desa Popenga</span></div><p class="card-custom-text">Anggota dilatih menggunakan drone untuk pemetaan lahan dan penyemprotan pestisida.</p><a href="#" class="card-custom-link" onclick="showToast('Informasi','Detail kegiatan akan segera tersedia.');return false;">Baca Selengkapnya <i class="fas fa-arrow-right"></i></a></div></div></div>
                    <div class="col-md-6 col-lg-4" data-aos="fade-up" data-aos-delay="200"><div class="card-custom"><div style="overflow:hidden;"><img src="https://picsum.photos/seed/kegiatan-penyuluhan-sul/600/400" alt="Penyuluhan" class="card-custom-img" loading="lazy"></div><div class="card-custom-body"><div class="card-custom-category">Penyuluhan</div><h5 class="card-custom-title">Sosialisasi Program UPSUS Padi</h5><div class="card-custom-meta"><span><i class="fas fa-calendar"></i> 01 Des 2024</span><span><i class="fas fa-map-marker-alt"></i> Aula Kelompok Tani</span></div><p class="card-custom-text">Penyuluhan dari Dinas Pertanian mengenai program Upsus Padi.</p><a href="#" class="card-custom-link" onclick="showToast('Informasi','Detail kegiatan akan segera tersedia.');return false;">Baca Selengkapnya <i class="fas fa-arrow-right"></i></a></div></div></div>
                </div>
            </div>
        </section>

        <section class="section-padding bg-section-alt">
            <div class="container">
                <div class="d-flex flex-wrap justify-content-between align-items-end mb-5">
                    <div data-aos="fade-up"><div class="section-label"><i class="fas fa-circle"></i> Galeri</div><h2 class="section-title">Dokumentasi Kegiatan</h2></div>
                    <a href="#" class="card-custom-link" onclick="navigateTo('galeri')" data-aos="fade-up" data-aos-delay="100">Lihat Semua <i class="fas fa-arrow-right"></i></a>
                </div>
                <div class="gallery-grid" data-aos="fade-up" data-aos-delay="100">
                    <div class="gallery-item"><a href="https://picsum.photos/seed/gal-sul-1/1200/800" class="glightbox" data-gallery="preview"><img src="https://picsum.photos/seed/gal-sul-1/600/600" alt="Galeri 1" loading="lazy"><div class="gallery-overlay"><i class="fas fa-expand"></i><span class="gallery-overlay-text">Panen Raya 2024</span></div></a></div>
                    <div class="gallery-item"><a href="https://picsum.photos/seed/gal-sul-2/1200/800" class="glightbox" data-gallery="preview"><img src="https://picsum.photos/seed/gal-sul-2/600/600" alt="Galeri 2" loading="lazy"><div class="gallery-overlay"><i class="fas fa-expand"></i><span class="gallery-overlay-text">Pelatihan Drone</span></div></a></div>
                    <div class="gallery-item"><a href="https://picsum.photos/seed/gal-sul-3/1200/800" class="glightbox" data-gallery="preview"><img src="https://picsum.photos/seed/gal-sul-3/600/600" alt="Galeri 3" loading="lazy"><div class="gallery-overlay"><i class="fas fa-expand"></i><span class="gallery-overlay-text">Pertemuan Anggota</span></div></a></div>
                    <div class="gallery-item"><a href="https://picsum.photos/seed/gal-sul-4/1200/800" class="glightbox" data-gallery="preview"><img src="https://picsum.photos/seed/gal-sul-4/600/600" alt="Galeri 4" loading="lazy"><div class="gallery-overlay"><i class="fas fa-expand"></i><span class="gallery-overlay-text">Sawah di Batannato</span></div></a></div>
                    <div class="gallery-item"><a href="https://picsum.photos/seed/gal-sul-5/1200/800" class="glightbox" data-gallery="preview"><img src="https://picsum.photos/seed/gal-sul-5/600/600" alt="Galeri 5" loading="lazy"><div class="gallery-overlay"><i class="fas fa-expand"></i><span class="gallery-overlay-text">Pembibitan Padi</span></div></a></div>
                    <div class="gallery-item"><a href="https://picsum.photos/seed/gal-sul-6/1200/800" class="glightbox" data-gallery="preview"><img src="https://picsum.photos/seed/gal-sul-6/600/600" alt="Galeri 6" loading="lazy"><div class="gallery-overlay"><i class="fas fa-expand"></i><span class="gallery-overlay-text">Gotong Royong</span></div></a></div>
                </div>
            </div>
        </section>

        <section class="section-padding bg-section">
            <div class="container">
                <div class="text-center mb-5" data-aos="fade-up"><div class="section-label justify-content-center"><i class="fas fa-circle"></i> Testimoni</div><h2 class="section-title">Apa Kata Mereka?</h2></div>
                <div class="swiper swiper-testimonial" data-aos="fade-up" data-aos-delay="100">
                    <div class="swiper-wrapper">
                        <div class="swiper-slide"><div class="testimonial-card"><div class="testimonial-stars"><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i></div><p class="testimonial-text">"Bergabung dengan Kelompok Tani Tunas Muda adalah keputusan terbaik saya. Hasil panen meningkat signifikan setelah mengikuti pelatihan."</p><div class="testimonial-author"><img src="https://picsum.photos/seed/person-sul-1/100/100" alt="Testimoni" class="testimonial-avatar" loading="lazy"><div><div class="testimonial-name">Ahmad Suryana</div><div class="testimonial-role">Anggota Sejak 2020</div></div></div></div></div>
                        <div class="swiper-slide"><div class="testimonial-card"><div class="testimonial-stars"><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i></div><p class="testimonial-text">"Pendampingan dari kelompok sangat membantu. Dari teknologi tanam hingga pemasaran, semuanya terstruktur dan profesional."</p><div class="testimonial-author"><img src="https://picsum.photos/seed/person-sul-2/100/100" alt="Testimoni" class="testimonial-avatar" loading="lazy"><div><div class="testimonial-name">Siti Nurhaliza</div><div class="testimonial-role">Ketua Sub Kelompok B</div></div></div></div></div>
                        <div class="swiper-slide"><div class="testimonial-card"><div class="testimonial-stars"><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star-half-alt"></i></div><p class="testimonial-text">"Kelompok Tani Tunas Muda menjadi contoh bagi kelompok tani lain di Kecamatan Ulumanda. Komitmen mereka terhadap inovasi sangat luar biasa."</p><div class="testimonial-author"><img src="https://picsum.photos/seed/person-sul-3/100/100" alt="Testimoni" class="testimonial-avatar" loading="lazy"><div><div class="testimonial-name">Ir. Bambang Widodo</div><div class="testimonial-role">PPL Dinas Pertanian</div></div></div></div></div>
                    </div>
                    <div class="swiper-pagination"></div>
                </div>
            </div>
        </section>

        <section class="section-padding bg-section-alt">
            <div class="container">
                <div class="row g-5">
                    <div class="col-lg-5" data-aos="fade-right"><div class="section-label"><i class="fas fa-circle"></i> FAQ</div><h2 class="section-title">Pertanyaan Umum</h2><p class="section-desc">Temukan jawaban atas pertanyaan yang sering diajukan tentang Kelompok Tani Tunas Muda.</p></div>
                    <div class="col-lg-7" data-aos="fade-left">
                        <div class="accordion faq-accordion" id="faqAccordion">
                            <div class="accordion-item"><h2 class="accordion-header"><button class="accordion-button" type="button" data-bs-toggle="collapse" data-bs-target="#faq1">Bagaimana cara bergabung dengan Kelompok Tani Tunas Muda?</button></h2><div id="faq1" class="accordion-collapse collapse show" data-bs-parent="#faqAccordion"><div class="accordion-body">Anda dapat menghubungi sekretariat kelompok atau datang langsung ke pertemuan rutin di Dusun Batannato, Desa Popenga, Kecamatan Ulumanda.</div></div></div>
                            <div class="accordion-item"><h2 class="accordion-header"><button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#faq2">Apa saja program yang ditawarkan?</button></h2><div id="faq2" class="accordion-collapse collapse" data-bs-parent="#faqAccordion"><div class="accordion-body">Kami menawarkan program pelatihan pertanian modern, pendampingan teknis, akses pupuk dan benih bersubsidi, pemasaran hasil panen, serta program simpan pinjam koperasi anggota.</div></div></div>
                            <div class="accordion-item"><h2 class="accordion-header"><button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#faq3">Apakah kelompok ini sudah terdaftar resmi?</button></h2><div id="faq3" class="accordion-collapse collapse" data-bs-parent="#faqAccordion"><div class="accordion-body">Ya, Kelompok Tani Tunas Muda sudah terdaftar resmi dan memiliki NPWP Kelompok (1000 0000 1000 6716) serta rekening kelompok di BRI dengan nomor 0047-01-019887-53-4.</div></div></div>
                            <div class="accordion-item"><h2 class="accordion-header"><button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#faq4">Bagaimana mekanisme pembinaan dari Kementerian Pertanian?</button></h2><div id="faq4" class="accordion-collapse collapse" data-bs-parent="#faqAccordion"><div class="accordion-body">Pembinaan dilakukan melalui PPL yang ditugaskan secara berkala, program UPSUS, bantuan sarana produksi, serta pendampingan melalui program ketahanan pangan di wilayah Kecamatan Ulumanda.</div></div></div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <section class="cta-section">
            <div class="container text-center position-relative" style="z-index:1;">
                <h2 style="font-size:clamp(1.5rem,3vw,2.4rem);font-weight:800;color:var(--white);margin-bottom:16px;" data-aos="fade-up">Bersama Membangun Pertanian Indonesia</h2>
                <p style="font-size:16px;color:rgba(255,255,255,0.8);max-width:600px;margin:0 auto 32px;" data-aos="fade-up" data-aos-delay="100">Mari bergabung dan jadilah bagian dari perubahan pertanian yang lebih modern, produktif, dan berkelanjutan.</p>
                <button class="btn-primary-custom" onclick="navigateTo('kontak')" data-aos="fade-up" data-aos-delay="200"><i class="fas fa-envelope"></i> Hubungi Kami</button>
            </div>
        </section>

        <section class="newsletter-section section-padding">
            <div class="container">
                <div class="newsletter-card text-center" data-aos="fade-up">
                    <div class="section-label justify-content-center"><i class="fas fa-circle"></i> Newsletter</div>
                    <h3 class="section-title">Tetap Update Informasi Pertanian</h3>
                    <p class="section-desc" style="margin:0 auto 28px;text-align:center;">Dapatkan berita, tips pertanian, dan jadwal kegiatan terbaru langsung ke email Anda.</p>
                    <form class="newsletter-input-group" style="margin:0 auto;" onsubmit="return handleNewsletter(event)">
                        <input type="email" class="newsletter-input" placeholder="Masukkan alamat email Anda" required>
                        <button type="submit" class="btn-newsletter">Berlangganan</button>
                    </form>
                </div>
            </div>
        </section>
    </div>

    <!-- ==========================================
         PAGE: PROFIL
         ========================================== -->
    <div id="page-profil" class="page-section">
        <div class="page-banner">
            <div class="container position-relative" style="z-index:1;">
                <h1 class="page-banner-title" data-aos="fade-up">Profil Kelompok</h1>
                <div class="page-banner-breadcrumb" data-aos="fade-up" data-aos-delay="100">
                    <a href="#" onclick="navigateTo('beranda')">Beranda</a><i class="fas fa-chevron-right" style="font-size:10px;"></i><span class="current">Profil Kelompok</span>
                </div>
            </div>
        </div>

        <!-- SEJARAH — FOTO ASLI SAWAH BERTINGKAT -->
        <section class="section-padding bg-section">
            <div class="container">
                <div class="row g-5 align-items-center">
                    <div class="col-lg-6" data-aos="fade-right">
                        <div class="section-label"><i class="fas fa-circle"></i> Sejarah</div>
                        <h2 class="section-title">Sejarah Berdirinya Kelompok Tani Tunas Muda</h2>
                        <p class="sejarah-text">Kelompok Tani Tunas Muda didirikan oleh sekelompok petani muda di Dusun Batannato, Desa Popenga, Kecamatan Ulumanda. Berawal dari sejumlah kecil anggota pendiri yang memiliki semangat untuk memajukan pertanian di wilayahnya.</p>
                        <p class="sejarah-text">Seiring berjalannya waktu, dengan dukungan dari pemerintah daerah dan Kementerian Pertanian RI, kelompok ini terus berkembang. Kelompok Tani Tunas Muda kini telah memiliki identitas resmi lengkap termasuk NPWP kelompok dan rekening operasional di Bank BRI.</p>
                        <p class="sejarah-text">Hingga saat ini, Kelompok Tani Tunas Muda telah memiliki 25 anggota aktif dengan total lahan garapan seluas 30 hektar yang dikelola secara intensif dan modern di sepanjang kawasan Jalan Poros Salutambung – Urekang.</p>
                    </div>
                    <div class="col-lg-6" data-aos="fade-left">
                        <div style="border-radius:var(--radius-xl);overflow:hidden;">
                            <img src="https://z-cdn-media.chatglm.cn/files/dd5cad4e-3999-4350-8106-887e74fdf99b.jpeg?auth_key=1882580480-6c929be3d94242d6890df0d9ed92c321-0-356d5a41b55f9c2a2538dcdc17a279f9" alt="Sejarah Kelompok Tani Tunas Muda" style="width:100%;height:420px;object-fit:cover;" loading="lazy">
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <section class="section-padding bg-section-alt">
            <div class="container">
                <div class="row g-4 align-items-center">
                    <div class="col-md-4 text-center" data-aos="fade-right">
                        <img src="https://z-cdn-media.chatglm.cn/files/99dd4c33-81dd-4628-8f7a-e1c15c15e7ae.jpg?auth_key=1882577910-4518022f502c410a85a1a6938e691478-0-c516a71e375d09d68727b6ae13466b36" alt="Jaslan, S.Pd" style="width:200px;height:200px;border-radius:50%;object-fit:cover;border:4px solid var(--secondary);padding:4px;background:var(--bg-card);" loading="lazy">
                        <h4 style="margin-top:16px;font-weight:700;">Jaslan, S.Pd</h4>
                        <p style="color:var(--secondary);font-size:13px;font-weight:600;">Ketua Kelompok Tani Tunas Muda</p>
                        <p style="color:var(--text-muted);font-size:11px;">NPWP: 7605040509930002</p>
                    </div>
                    <div class="col-md-8" data-aos="fade-left">
                        <div class="sambutan-card">
                            <p class="sambutan-text">Assalamualaikum Warahmatullahi Wabarakatuh. Selamat datang di website resmi Kelompok Tani Tunas Muda. Saya Jaslan, S.Pd, mengucapkan terima kasih atas kepercayaan seluruh anggota yang telah mempercayakan saya untuk memimpin kelompok ini.</p>
                            <p class="sambutan-text" style="margin-top:16px;">Visi kami adalah menjadikan Kelompok Tani Tunas Muda sebagai kelompok tani yang mandiri, berdaya saing, dan menjadi teladan bagi kelompok tani lainnya di Kecamatan Ulumanda dan sekitarnya. Kami berkomitmen untuk terus berinovasi dan mengadopsi teknologi pertanian modern demi kesejahteraan bersama.</p>
                            <p class="sambutan-text" style="margin-top:16px;">Website ini merupakan salah satu upaya kami dalam meningkatkan transparansi dan akuntabilitas pengelolaan kelompok tani, sekaligus menjadi media informasi bagi masyarakat luas dan instansi terkait termasuk Kementerian Pertanian RI.</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <section class="section-padding bg-section">
            <div class="container">
                <div class="text-center mb-5" data-aos="fade-up"><div class="section-label justify-content-center"><i class="fas fa-circle"></i> Data Kelompok</div><h2 class="section-title">Informasi Resmi</h2></div>
                <div class="row justify-content-center" data-aos="fade-up" data-aos-delay="100">
                    <div class="col-lg-9">
                        <div class="card-custom" style="padding:32px;">
                            <table class="profil-table">
                                <tr><td><i class="fas fa-tag me-2" style="color:var(--secondary);"></i> Nama Kelompok Tani</td><td><strong>TUNAS MUDA</strong></td></tr>
                                <tr><td><i class="fas fa-university me-2" style="color:var(--secondary);"></i> No. Rekening Kelompok</td><td>0047-01-019887-53-4 <span style="display:inline-block;background:rgba(67,160,71,0.1);color:var(--secondary);font-size:11px;font-weight:600;padding:2px 10px;border-radius:50px;margin-left:8px;">BRI</span></td></tr>
                                <tr><td><i class="fas fa-map-marker-alt me-2" style="color:var(--secondary);"></i> Alamat Kelompok</td><td>Jalan Poros Salutambung – Urekang, Dusun Batannato, Desa Popenga, Kecamatan Ulumanda</td></tr>
                                <tr><td><i class="fas fa-file-invoice me-2" style="color:var(--secondary);"></i> No. NPWP Kelompok</td><td><code style="background:var(--bg-section-alt);padding:4px 12px;border-radius:6px;font-size:14px;letter-spacing:1px;">1000 0000 1000 6716</code></td></tr>
                                <tr><td><i class="fas fa-user-tie me-2" style="color:var(--secondary);"></i> No. NPWP Ketua</td><td><code style="background:var(--bg-section-alt);padding:4px 12px;border-radius:6px;font-size:14px;letter-spacing:1px;">7605040509930002</code></td></tr>
                                <tr><td><i class="fas fa-user-shield me-2" style="color:var(--secondary);"></i> No. NPWP Bendahara</td><td><code style="background:var(--bg-section-alt);padding:4px 12px;border-radius:6px;font-size:14px;letter-spacing:1px;">7605051201850001</code></td></tr>
                                <tr><td><i class="fas fa-users me-2" style="color:var(--secondary);"></i> Jumlah Anggota</td><td>25 orang (aktif)</td></tr>
                                <tr><td><i class="fas fa-leaf me-2" style="color:var(--secondary);"></i> Komoditas Utama</td><td>Padi, Kakao, Kopi, Nilam, Jagung, dan Alpokat </td></tr>
                                <tr><td><i class="fas fa-expand me-2" style="color:var(--secondary);"></i> Luas Lahan</td><td>30 Hektar</td></tr>
                                <tr><td><i class="fas fa-calendar me-2" style="color:var(--secondary);"></i> Tahun Berdiri</td><td>7 Tahun Berdiri</td></tr>
                                <tr><td><i class="fas fa-building me-2" style="color:var(--secondary);"></i> Pembina</td><td>Kementerian Pertanian Republik Indonesia</td></tr>
                            </table>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <section class="section-padding bg-section-alt">
            <div class="container">
                <div class="text-center mb-5" data-aos="fade-up">
                    <div class="section-label justify-content-center"><i class="fas fa-circle"></i> Struktur Organisasi</div>
                    <h2 class="section-title">Pengurus Kelompok Tani Tunas Muda</h2>
                </div>
                <div class="row g-4 justify-content-center">
                    <div class="col-6 col-md-4 col-lg-2" data-aos="fade-up" data-aos-delay="0"><div class="struktur-card"><img src="https://z-cdn-media.chatglm.cn/files/99dd4c33-81dd-4628-8f7a-e1c15c15e7ae.jpg?auth_key=1882577910-4518022f502c410a85a1a6938e691478-0-c516a71e375d09d68727b6ae13466b36" alt="Jaslan, S.Pd" class="struktur-avatar" loading="lazy"><div class="struktur-name">Jaslan, S.Pd</div><div class="struktur-role">Ketua</div><div class="struktur-npwp">NPWP: 7605040509930002</div></div></div>
                    <div class="col-6 col-md-4 col-lg-2" data-aos="fade-up" data-aos-delay="50"><div class="struktur-card"><img src="wakil-ketua-irdawati.png" alt="Irdawati" class="struktur-avatar" loading="lazy"><div class="struktur-name">Irdawati</div><div class="struktur-role">Wakil Ketua</div></div></div>
                    <div class="col-6 col-md-4 col-lg-2" data-aos="fade-up" data-aos-delay="100"><div class="struktur-card"><img src="https://z-cdn-media.chatglm.cn/files/3955b341-56d6-4065-8cfc-8169cb9f7613.png?auth_key=1882577910-1c19da5ab81640f382a59a2bc9ed53a8-0-41a4aa1daceac135f546475132fb697e" alt="Iwan Syaputra" class="struktur-avatar" loading="lazy"><div class="struktur-name">Iwan Syaputra</div><div class="struktur-role">Sekretaris</div></div></div>
                    <div class="col-6 col-md-4 col-lg-2" data-aos="fade-up" data-aos-delay="150"><div class="struktur-card"><img src="https://z-cdn-media.chatglm.cn/files/c9f3c89c-97d6-469f-964c-0a3b063afe07.png?auth_key=1882577910-862c356639fb47cc8b072fe8b0ff9b84-0-543d5fac2ebde923146f65b2e032acb8" alt="Hasnur" class="struktur-avatar" loading="lazy"><div class="struktur-name">Hasnur</div><div class="struktur-role">Bendahara</div><div class="struktur-npwp">NPWP: 7605051201850001</div></div></div>
                    <div class="col-6 col-md-4 col-lg-2" data-aos="fade-up" data-aos-delay="200"><div class="struktur-card"><img src="https://z-cdn-media.chatglm.cn/files/69ac6477-6a11-4de9-ab83-d0129884b4f0.png?auth_key=1882577910-4d2c9ad6a9d94290bbbee21cb66d9ba5-0-81ae96ccf58518a11809e9b14226e31b" alt="Fahrul" class="struktur-avatar" loading="lazy"><div class="struktur-name">Fahrul</div><div class="struktur-role">Koordinator Lapangan</div></div></div>
                    <div class="col-6 col-md-4 col-lg-2" data-aos="fade-up" data-aos-delay="250"><div class="struktur-card"><img src="https://z-cdn-media.chatglm.cn/files/4c3bebc6-c75e-42c9-9e1d-3341fa91e45a.png?auth_key=1882577910-9d2ea016548641178249f01504ce799a-0-88221d915672ca337e9cac607494423b" alt="Wahab" class="struktur-avatar" loading="lazy"><div class="struktur-name">Wahab</div><div class="struktur-role">Humas</div></div></div>
                </div>
            </div>
        </section>

        <section class="section-padding bg-section">
            <div class="container">
                <div class="text-center mb-5" data-aos="fade-up"><div class="section-label justify-content-center"><i class="fas fa-circle"></i> Lokasi</div><h2 class="section-title">Peta Lokasi Kelompok</h2><p class="section-desc" style="margin:0 auto;">Dusun Batannato, Desa Popenga, Kecamatan Ulumanda</p></div>
                <div data-aos="fade-up" data-aos-delay="100">
                    <div style="border-radius:var(--radius-lg);overflow:hidden;border:1px solid var(--border-color);">
                        <iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d127742.0!2d118.9!3d-1.65!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x2c7e23f1e4c3c3c3%3A0x301e8f1fc28b8d0!2sUlumanda%2C%20Mamuju%20Regency%2C%20West%20Sulawesi!5e0!3m2!1sid!2sid!4v1700000000000!5m2!1sid!2sid" width="100%" height="400" style="border:0;" allowfullscreen="" loading="lazy" referrerpolicy="no-referrer-when-downgrade"></iframe>
                    </div>
                </div>
            </div>
        </section>
    </div>

    <!-- ==========================================
         PAGE: KEGIATAN
         ========================================== -->
    <div id="page-kegiatan" class="page-section">
        <div class="page-banner">
            <div class="container position-relative" style="z-index:1;">
                <h1 class="page-banner-title" data-aos="fade-up">Kegiatan Kelompok</h1>
                <div class="page-banner-breadcrumb" data-aos="fade-up" data-aos-delay="100"><a href="#" onclick="navigateTo('beranda')">Beranda</a><i class="fas fa-chevron-right" style="font-size:10px;"></i><span class="current">Kegiatan Kelompok</span></div>
            </div>
        </div>
        <section class="section-padding bg-section">
            <div class="container">
                <div class="d-flex flex-wrap justify-content-between align-items-center gap-3 mb-4" data-aos="fade-up">
                    <div class="filter-btns" id="kegiatan-filters">
                        <button class="filter-btn active" data-filter="semua">Semua</button>
                        <button class="filter-btn" data-filter="pelatihan">Pelatihan</button>
                        <button class="filter-btn" data-filter="panen">Panen</button>
                        <button class="filter-btn" data-filter="gotong-royong">Gotong Royong</button>
                        <button class="filter-btn" data-filter="penyuluhan">Penyuluhan</button>
                        <button class="filter-btn" data-filter="rapat">Rapat</button>
                    </div>
                    <div class="search-box"><i class="fas fa-search"></i><input type="text" id="kegiatan-search" placeholder="Cari kegiatan..." oninput="filterKegiatan()"></div>
                </div>
                <div class="no-results" id="kegiatan-no-results"><i class="fas fa-search"></i><p>Tidak ada kegiatan yang ditemukan.</p></div>
                <div class="row g-4" id="kegiatan-grid"></div>
            </div>
        </section>
    </div>

    <!-- ==========================================
         PAGE: GALERI
         ========================================== -->
    <div id="page-galeri" class="page-section">
        <div class="page-banner">
            <div class="container position-relative" style="z-index:1;">
                <h1 class="page-banner-title" data-aos="fade-up">Galeri Kelompok</h1>
                <div class="page-banner-breadcrumb" data-aos="fade-up" data-aos-delay="100"><a href="#" onclick="navigateTo('beranda')">Beranda</a><i class="fas fa-chevron-right" style="font-size:10px;"></i><span class="current">Galeri Kelompok</span></div>
            </div>
        </div>
        <section class="section-padding bg-section">
            <div class="container">
                <div class="filter-btns mb-4" id="galeri-filters" data-aos="fade-up">
                    <button class="filter-btn active" data-filter="semua">Semua</button>
                    <button class="filter-btn" data-filter="panen">Panen</button>
                    <button class="filter-btn" data-filter="pelatihan">Pelatihan</button>
                    <button class="filter-btn" data-filter="pertemuan">Pertemuan</button>
                    <button class="filter-btn" data-filter="sawah">Sawah</button>
                    <button class="filter-btn" data-filter="bibit">Bibit</button>
                </div>
                <div class="no-results" id="galeri-no-results"><i class="fas fa-images"></i><p>Tidak ada foto dalam kategori ini.</p></div>
                <div class="masonry-grid" id="galeri-grid" data-aos="fade-up" data-aos-delay="100"></div>
            </div>
        </section>
    </div>

    <!-- ==========================================
         PAGE: KONTAK
         ========================================== -->
    <div id="page-kontak" class="page-section">
        <div class="page-banner">
            <div class="container position-relative" style="z-index:1;">
                <h1 class="page-banner-title" data-aos="fade-up">Hubungi Kami</h1>
                <div class="page-banner-breadcrumb" data-aos="fade-up" data-aos-delay="100"><a href="#" onclick="navigateTo('beranda')">Beranda</a><i class="fas fa-chevron-right" style="font-size:10px;"></i><span class="current">Kontak</span></div>
            </div>
        </div>
        <section class="section-padding bg-section">
            <div class="container">
                <div class="row g-5">
                    <div class="col-lg-5" data-aos="fade-right">
                        <div class="section-label"><i class="fas fa-circle"></i> Kontak</div>
                        <h2 class="section-title">Informasi Kontak</h2>
                        <p class="section-desc" style="margin-bottom:32px;">Silakan hubungi kami melalui informasi di bawah ini atau kirim pesan melalui formulir.</p>
                        <div class="d-flex flex-column gap-3">
                            <div class="contact-info-card"><div class="contact-info-icon"><i class="fas fa-map-marker-alt"></i></div><div><div class="contact-info-label">Alamat</div><div class="contact-info-value">Jl. Poros Salutambung – Urekang, Dusun Batannato, Desa Popenga, Kec. Ulumanda</div></div></div>
                            <div class="contact-info-card"><div class="contact-info-icon"><i class="fas fa-university"></i></div><div><div class="contact-info-label">Rekening Kelompok (BRI)</div><div class="contact-info-value">0047-01-019887-53-4</div></div></div>
                            <div class="contact-info-card"><div class="contact-info-icon"><i class="fab fa-whatsapp"></i></div><div><div class="contact-info-label">WhatsApp</div><div class="contact-info-value">Hubungi via WhatsApp</div></div></div>
                            <div class="contact-info-card"><div class="contact-info-icon"><i class="fas fa-file-invoice"></i></div><div><div class="contact-info-label">NPWP Kelompok</div><div class="contact-info-value">1000 0000 1000 6716</div></div></div>
                            <div class="contact-info-card"><div class="contact-info-icon"><i class="fas fa-clock"></i></div><div><div class="contact-info-label">Jam Operasional</div><div class="contact-info-value">Senin - Sabtu, 08:00 - 16:00 WITA</div></div></div>
                        </div>
                    </div>
                    <div class="col-lg-7" data-aos="fade-left">
                        <div class="card-custom" style="padding:32px;">
                            <h4 style="font-size:18px;font-weight:700;margin-bottom:24px;display:flex;align-items:center;gap:10px;"><i class="fas fa-paper-plane" style="color:var(--secondary);"></i> Kirim Pesan</h4>
                            <form id="contact-form" onsubmit="return handleContact(event)">
                                <div class="row g-3">
                                    <div class="col-md-6"><label class="form-label" style="font-size:13px;font-weight:500;color:var(--text-primary);">Nama Lengkap *</label><input type="text" class="form-control-custom" id="c-name" placeholder="Masukkan nama Anda"><div class="invalid-feedback">Nama wajib diisi.</div></div>
                                    <div class="col-md-6"><label class="form-label" style="font-size:13px;font-weight:500;color:var(--text-primary);">Email *</label><input type="email" class="form-control-custom" id="c-email" placeholder="email@contoh.com"><div class="invalid-feedback">Email tidak valid.</div></div>
                                    <div class="col-md-6"><label class="form-label" style="font-size:13px;font-weight:500;color:var(--text-primary);">Nomor HP *</label><input type="tel" class="form-control-custom" id="c-phone" placeholder="08xxxxxxxxxx"><div class="invalid-feedback">Nomor HP wajib diisi.</div></div>
                                    <div class="col-md-6"><label class="form-label" style="font-size:13px;font-weight:500;color:var(--text-primary);">Subjek *</label><input type="text" class="form-control-custom" id="c-subject" placeholder="Subjek pesan"><div class="invalid-feedback">Subjek wajib diisi.</div></div>
                                    <div class="col-12"><label class="form-label" style="font-size:13px;font-weight:500;color:var(--text-primary);">Pesan *</label><textarea class="form-control-custom" id="c-message" placeholder="Tulis pesan Anda..." rows="5"></textarea><div class="invalid-feedback">Pesan wajib diisi.</div></div>
                                    <div class="col-12"><button type="submit" class="btn-primary-custom" style="width:100%;justify-content:center;"><i class="fas fa-paper-plane"></i> Kirim Pesan</button></div>
                                </div>
                            </form>
                        </div>
                    </div>
                </div>
                <div class="mt-5" data-aos="fade-up"><div style="border-radius:var(--radius-lg);overflow:hidden;border:1px solid var(--border-color);"><iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d127742.0!2d118.9!3d-1.65!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x2c7e23f1e4c3c3c3%3A0x301e8f1fc28b8d0!2sUlumanda%2C%20Mamuju%20Regency%2C%20West%20Sulawesi!5e0!3m2!1sid!2sid!4v1700000000000!5m2!1sid!2sid" width="100%" height="400" style="border:0;" allowfullscreen="" loading="lazy" referrerpolicy="no-referrer-when-downgrade"></iframe></div></div>
            </div>
        </section>
    </div>

    <!-- ==========================================
         FOOTER
         ========================================== -->
    <footer class="footer" id="site-footer">
        <div class="container">
            <div class="row g-4">
                <div class="col-lg-4 col-md-6">
                    <div class="footer-brand"><span class="brand-icon">🌾</span><span>Tunas Muda</span></div>
                    <p class="footer-desc">Kelompok Tani Tunas Muda — Bersama membangun pertanian modern, mandiri, dan berkelanjutan di Dusun Batannato, Desa Popenga, Kecamatan Ulumanda.</p>
                    <div class="footer-social">
                        <a href="#" title="Facebook"><i class="fab fa-facebook-f"></i></a>
                        <a href="#" title="Instagram"><i class="fab fa-instagram"></i></a>
                        <a href="#" title="YouTube"><i class="fab fa-youtube"></i></a>
                        <a href="#" title="TikTok"><i class="fab fa-tiktok"></i></a>
                    </div>
                </div>
                <div class="col-lg-2 col-md-6">
                    <h5 class="footer-title">Navigasi</h5>
                    <ul class="footer-links">
                        <li><a href="#" onclick="navigateTo('beranda')"><i class="fas fa-chevron-right" style="font-size:10px;"></i> Beranda</a></li>
                        <li><a href="#" onclick="navigateTo('profil')"><i class="fas fa-chevron-right" style="font-size:10px;"></i> Profil</a></li>
                        <li><a href="#" onclick="navigateTo('kegiatan')"><i class="fas fa-chevron-right" style="font-size:10px;"></i> Kegiatan</a></li>
                        <li><a href="#" onclick="navigateTo('galeri')"><i class="fas fa-chevron-right" style="font-size:10px;"></i> Galeri</a></li>
                        <li><a href="#" onclick="navigateTo('kontak')"><i class="fas fa-chevron-right" style="font-size:10px;"></i> Kontak</a></li>
                    </ul>
                </div>
                <div class="col-lg-3 col-md-6">
                    <h5 class="footer-title">Kontak & Data</h5>
                    <div class="footer-contact-item"><i class="fas fa-map-marker-alt"></i><span>Jl. Poros Salutambung – Urekang, Dusun Batannato, Desa Popenga, Kec. Ulumanda</span></div>
                    <div class="footer-contact-item"><i class="fas fa-university"></i><span>BRI: 0047-01-019887-53-4</span></div>
                    <div class="footer-contact-item"><i class="fas fa-file-invoice"></i><span>NPWP: 1000 0000 1000 6716</span></div>
                </div>
                <div class="col-lg-3 col-md-6">
                    <h5 class="footer-title">Dibina Oleh</h5>
                    <div style="background:rgba(255,255,255,0.05);border:1px solid rgba(255,255,255,0.1);border-radius:var(--radius-md);padding:20px;margin-bottom:16px;"><div style="font-size:14px;font-weight:600;color:var(--white);margin-bottom:4px;">Kementerian Pertanian</div><div style="font-size:12px;opacity:0.6;">Republik Indonesia</div></div>
                    <div style="background:rgba(255,255,255,0.05);border:1px solid rgba(255,255,255,0.1);border-radius:var(--radius-md);padding:20px;"><div style="font-size:14px;font-weight:600;color:var(--white);margin-bottom:4px;">Kecamatan Ulumanda</div><div style="font-size:12px;opacity:0.6;">Kabupaten Mamuju, Sulawesi Barat</div></div>
                </div>
            </div>
            <div class="footer-bottom"><p>&copy; 2024 Kelompok Tani Tunas Muda. Seluruh Hak Cipta Dilindungi.</p></div>
        </div>
    </footer>

    <a href="https://wa.me/" target="_blank" class="wa-float" title="Chat WhatsApp" aria-label="Chat via WhatsApp"><i class="fab fa-whatsapp"></i></a>
    <button class="back-to-top" id="back-to-top" onclick="window.scrollTo({top:0,behavior:'smooth'})" title="Kembali ke Atas" aria-label="Back to Top"><i class="fas fa-chevron-up"></i></button>

    <div class="toast-custom" id="toast-notification">
        <div class="toast-custom-title" id="toast-title">Berhasil!</div>
        <div class="toast-custom-msg" id="toast-msg">Pesan berhasil dikirim.</div>
    </div>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
    <script src="https://unpkg.com/aos@2.3.1/dist/aos.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/swiper@11/swiper-bundle.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/glightbox@3.3.0/dist/js/glightbox.min.js"></script>

    <script>
    const kegiatanData = [
        { title: "Panen Raya Padi Musim Tanam 2024", date: "15 Des 2024", lokasi: "Lahan Dusun Batannato", kategori: "panen", img:"panen padi", desc: "Panen raya berhasil mencapai 6.5 ton/ha dengan teknologi Jajar Legowo." },
        { title: "Pelatihan Drone Pertanian", date: "08 Des 2024", lokasi: "Balai Desa Popenga", kategori: "pelatihan", img: "kegsul-2", desc: "Pelatihan penggunaan drone untuk pemetaan dan penyemprotan pertanian." },
        { title: "Sosialisasi Program UPSUS Padi", date: "01 Des 2024", lokasi: "Aula Kelompok Tani", kategori: "penyuluhan", img: "kegsul-3", desc: "Penyuluhan program Upsus Padi dari Dinas Pertanian." },
        { title: "Gotong Royong Perbaikan Saluran Irigasi", date: "24 Nov 2024", lokasi: "Saluran Irigasi Batannato", kategori: "gotong-royong", img: "kegsul-4", desc: "Perbaikan saluran irigasi bersama seluruh anggota kelompok." },
        { title: "Rapat Koordinasi Akhir Tahun", date: "18 Nov 2024", lokasi: "Aula Kelompok Tani", kategori: "rapat", img: "kegsul-5", desc: "Rapat evaluasi kegiatan tahun 2024 dan perencanaan 2025." },
        { title: "Pelatihan Pembuatan Kompos Organik", date: "10 Nov 2024", lokasi: "Lahan Demo Popenga", kategori: "pelatihan", img: "kegsul-6", desc: "Pelatihan pembuatan kompos dari sisa tanaman padi." },
        { title: "Panen Jagung Hibrida", date: "02 Nov 2024", lokasi: "Lahan Poros Salutambung", kategori: "panen", img: "kegsul-7", desc: "Panen jagung hibrida pertama dengan hasil memuaskan." },
        { title: "Penyuluhan Pengendalian Hama TERPADU", date: "25 Okt 2024", lokasi: "Balai Desa Popenga", kategori: "penyuluhan", img: "kegsul-8", desc: "Edukasi pengendalian hama terpadu (PHT) secara ramah lingkungan." },
        { title: "Gotong Royong Bersih Desa", date: "18 Okt 2024", lokasi: "Dusun Batannato", kategori: "gotong-royong", img: "kegsul-9", desc: "Kegiatan bersih desa dalam rangka kebersihan lingkungan." },
        { title: "Rapat Pembahasan Rencana Tanam", date: "10 Okt 2024", lokasi: "Aula Kelompok Tani", kategori: "rapat", img: "kegsul-10", desc: "Pembahasan rencana tanam musim hujan 2024/2025." },
        { title: "Pelatihan Pengolahan Hasil Pertanian", date: "02 Okt 2024", lokasi: "UMKM Desa Popenga", kategori: "pelatihan", img: "kegsul-11", desc: "Pelatihan pembuatan keripik singkong dan olahan jagung." },
        { title: "Panen Kedelai Musim Kemarau", date: "25 Sep 2024", lokasi: "Lahan Urekang", kategori: "panen", img: "kegsul-12", desc: "Panen kedelai dengan hasil 2.1 ton/ha melampaui target." }
    ];

    const galeriData = [
        { title: "Panen Raya Padi 2024", cat: "panen", img: "panen padi", h: 350 },
        { title: "Sawah Menghijau di Batannato", cat: "sawah", img: "galsul-11", h: 280 },
        { title: "Pelatihan Drone", cat: "pelatihan", img: "galsul-12", h: 400 },
        { title: "Pertemuan Bulanan", cat: "pertemuan", img: "galsul-13", h: 300 },
        { title: "Pembibitan Padi", cat: "bibit", img: "galsul-14", h: 380 },
        { title: "Panen Jagung", cat: "panen", img: "galsul-15", h: 320 },
        { title: "Sawah Sore Hari", cat: "sawah", img: "galsul-16", h: 420 },
        { title: "Workshop Kompos", cat: "pelatihan", img: "galsul-17", h: 290 },
        { title: "Rapat Koordinasi", cat: "pertemuan", img: "galsul-18", h: 350 },
        { title: "Bibit Padi Unggul", cat: "bibit", img: "galsul-19", h: 310 },
        { title: "Proses Panen", cat: "panen", img: "galsul-20", h: 370 },
        { title: "Pemandangan Sawah Ulumanda", cat: "sawah", img: "galsul-21", h: 300 },
        { title: "Pelatihan Olahan Hasil", cat: "pelatihan", img: "galsul-22", h: 360 },
        { title: "Diskusi Kelompok", cat: "pertemuan", img: "galsul-23", h: 280 },
        { title: "Persemaian Bibit", cat: "bibit", img: "galsul-24", h: 400 },
        { title: "Gabah Hasil Panen", cat: "panen", img: "galsul-25", h: 330 },
        { title: "Sawah di Popenga", cat: "sawah", img: "galsul-26", h: 380 },
        { title: "Praktik Lapangan", cat: "pelatihan", img: "galsul-27", h: 300 },
        { title: "Penyerahan Penghargaan", cat: "pertemuan", img: "galsul-28", h: 350 },
        { title: "Bibit Jagung", cat: "bibit", img: "galsul-29", h: 290 },
        { title: "Momen Panen Bersama", cat: "panen", img: "galsul-30", h: 360 },
        { title: "Irigasi Sawah", cat: "sawah", img: "galsul-31", h: 320 },
        { title: "Simulasi Drone", cat: "pelatihan", img: "galsul-32", h: 400 },
        { title: "Foto Bersama Anggota", cat: "pertemuan", img: "galsul-33", h: 340 }
    ];

    document.addEventListener('DOMContentLoaded', () => {
        setTimeout(() => { document.getElementById('loading-screen').classList.add('hidden'); }, 1800);
        AOS.init({ once: true, duration: 700, easing: 'ease-out-cubic' });
        new Swiper('.swiper-testimonial', { slidesPerView: 1, spaceBetween: 24, pagination: { el: '.swiper-pagination', clickable: true }, autoplay: { delay: 5000, disableOnInteraction: false }, breakpoints: { 768: { slidesPerView: 2 }, 1024: { slidesPerView: 3 } } });
        GLightbox({ selector: '.glightbox' });
        renderKegiatan('semua');
        renderGaleri('semua');
        createParticles();
        typeText('Kelompok Tani Tunas Muda', document.getElementById('typed-text'), 80);
        window.addEventListener('scroll', handleScroll);
        document.getElementById('kegiatan-filters').addEventListener('click', (e) => {
            if (e.target.classList.contains('filter-btn')) {
                document.querySelectorAll('#kegiatan-filters .filter-btn').forEach(b => b.classList.remove('active'));
                e.target.classList.add('active');
                renderKegiatan(e.target.dataset.filter, document.getElementById('kegiatan-search').value);
            }
        });
        document.getElementById('galeri-filters').addEventListener('click', (e) => {
            if (e.target.classList.contains('filter-btn')) {
                document.querySelectorAll('#galeri-filters .filter-btn').forEach(b => b.classList.remove('active'));
                e.target.classList.add('active');
                renderGaleri(e.target.dataset.filter);
            }
        });
        if (localStorage.getItem('darkMode') === 'true') { document.documentElement.setAttribute('data-theme', 'dark'); document.getElementById('dark-mode-icon').className = 'fas fa-sun'; }
    });

    function navigateTo(page) {
        document.querySelectorAll('.page-section').forEach(p => p.classList.remove('active'));
        document.getElementById('page-' + page).classList.add('active');
        document.querySelectorAll('.nav-link-custom').forEach(l => l.classList.remove('active'));
        document.querySelector(`.nav-link-custom[data-page="${page}"]`).classList.add('active');
        const nc = document.getElementById('navbarNav');
        const bc = bootstrap.Collapse.getInstance(nc);
        if (bc) bc.hide();
        window.scrollTo({ top: 0, behavior: 'smooth' });
        setTimeout(() => AOS.refresh(), 100);
        if (page === 'beranda') setTimeout(observeCounters, 500);
        return false;
    }

    function handleScroll() {
        const nb = document.getElementById('navbar'), sp = document.getElementById('scroll-progress'), bt = document.getElementById('back-to-top');
        const st = window.scrollY, dh = document.documentElement.scrollHeight - window.innerHeight;
        if (st > 50) nb.classList.add('scrolled'); else nb.classList.remove('scrolled');
        sp.style.width = (st / dh * 100) + '%';
        if (st > 400) bt.classList.add('visible'); else bt.classList.remove('visible');
        observeCounters();
    }

    let countersObserved = false;
    function observeCounters() {
        if (countersObserved) return;
        const c = document.querySelectorAll('.counter');
        if (!c.length) return;
        const r = c[0].getBoundingClientRect();
        if (r.top < window.innerHeight && r.bottom > 0) {
            countersObserved = true;
            c.forEach(el => { const t = +el.dataset.target, s = t / 125; let cur = 0; const ti = setInterval(() => { cur += s; if (cur >= t) { cur = t; clearInterval(ti); } el.textContent = Math.floor(cur); }, 16); });
        }
    }

    function typeText(text, el, speed) { let i = 0; el.textContent = ''; function t() { if (i < text.length) { el.textContent += text.charAt(i); i++; setTimeout(t, speed); } } setTimeout(t, 2000); }

    function createParticles() {
        const c = document.getElementById('hero-particles'); if (!c) return;
        for (let i = 0; i < 20; i++) { const p = document.createElement('div'); p.className = 'particle'; const s = Math.random() * 6 + 2; p.style.width = s + 'px'; p.style.height = s + 'px'; p.style.left = Math.random() * 100 + '%'; p.style.animationDuration = (Math.random() * 10 + 10) + 's'; p.style.animationDelay = (Math.random() * 5) + 's'; c.appendChild(p); }
    }

    function renderKegiatan(filter, search = '') {
        const grid = document.getElementById('kegiatan-grid'), nr = document.getElementById('kegiatan-no-results');
        let f = filter === 'semua' ? kegiatanData : kegiatanData.filter(k => k.kategori === filter);
        if (search) { const s = search.toLowerCase(); f = f.filter(k => k.title.toLowerCase().includes(s) || k.desc.toLowerCase().includes(s) || k.lokasi.toLowerCase().includes(s)); }
        if (!f.length) { grid.innerHTML = ''; nr.style.display = 'block'; return; }
        nr.style.display = 'none';
        grid.innerHTML = f.map((k, i) => `<div class="col-md-6 col-lg-4" data-aos="fade-up" data-aos-delay="${(i%6)*50}"><div class="card-custom"><div style="overflow:hidden;"><img src="https://picsum.photos/seed/${k.img}/600/400" alt="${k.title}" class="card-custom-img" loading="lazy"></div><div class="card-custom-body"><div class="card-custom-category">${k.kategori.replace('-',' ')}</div><h5 class="card-custom-title">${k.title}</h5><div class="card-custom-meta"><span><i class="fas fa-calendar"></i> ${k.date}</span><span><i class="fas fa-map-marker-alt"></i> ${k.lokasi}</span></div><p class="card-custom-text">${k.desc}</p><a href="#" class="card-custom-link" onclick="showToast('Informasi','Detail kegiatan akan segera tersedia.');return false;">Baca Selengkapnya <i class="fas fa-arrow-right"></i></a></div></div></div>`).join('');
        AOS.refresh();
    }

    function filterKegiatan() { renderKegiatan(document.querySelector('#kegiatan-filters .filter-btn.active').dataset.filter, document.getElementById('kegiatan-search').value); }

    function renderGaleri(filter) {
        const grid = document.getElementById('galeri-grid'), nr = document.getElementById('galeri-no-results');
        let f = filter === 'semua' ? galeriData : galeriData.filter(g => g.cat === filter);
        if (!f.length) { grid.innerHTML = ''; nr.style.display = 'block'; return; }
        nr.style.display = 'none';
        grid.innerHTML = f.map(g => `<div class="masonry-item"><a href="https://picsum.photos/seed/${g.img}/1200/800" class="glightbox" data-gallery="galeri-full"><img src="https://picsum.photos/seed/${g.img}/600/${g.h}" alt="${g.title}" loading="lazy"><div class="masonry-overlay"><div class="zoom-icon"><i class="fas fa-expand"></i></div><h6>${g.title}</h6><p>${g.cat.charAt(0).toUpperCase()+g.cat.slice(1)}</p></div></a></div>`).join('');
        setTimeout(() => { GLightbox({ selector: '#galeri-grid .glightbox' }); }, 100);
    }

    function toggleDarkMode() {
        const h = document.documentElement, i = document.getElementById('dark-mode-icon');
        if (h.getAttribute('data-theme') === 'dark') { h.setAttribute('data-theme', 'light'); i.className = 'fas fa-moon'; localStorage.setItem('darkMode', 'false'); }
        else { h.setAttribute('data-theme', 'dark'); i.className = 'fas fa-sun'; localStorage.setItem('darkMode', 'true'); }
    }

    function showToast(title, msg) { const t = document.getElementById('toast-notification'); document.getElementById('toast-title').textContent = title; document.getElementById('toast-msg').textContent = msg; t.classList.add('show'); setTimeout(() => t.classList.remove('show'), 3500); }
    function handleNewsletter(e) { e.preventDefault(); showToast('Berhasil!', 'Anda telah berlangganan newsletter kami.'); e.target.reset(); return false; }

    function handleContact(e) {
        e.preventDefault(); let v = true;
        [{ id: 'c-name', c: x => x.trim().length > 0 }, { id: 'c-email', c: x => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(x) }, { id: 'c-phone', c: x => x.trim().length >= 8 }, { id: 'c-subject', c: x => x.trim().length > 0 }, { id: 'c-message', c: x => x.trim().length > 0 }].forEach(f => { const el = document.getElementById(f.id); if (!f.c(el.value)) { el.classList.add('is-invalid'); v = false; } else { el.classList.remove('is-invalid'); } });
        if (v) { showToast('Pesan Terkirim!', 'Terima kasih, kami akan segera merespons pesan Anda.'); document.getElementById('contact-form').reset(); }
        return false;
    }

    document.addEventListener('input', (e) => { if (e.target.classList.contains('form-control-custom')) e.target.classList.remove('is-invalid'); });
    </script>
</body>
</html># Tunas-Muda
website kelompok tani ini untuk memudahkan anggota kelompok serta dinas terkait untuk memantau dan mencari informasi seputar kelompok tani tunas muda
