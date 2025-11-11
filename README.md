<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Khaled Nassir - Full Stack Developer & AI Innovator</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary: #6C63FF;
            --primary-dark: #5a52d5;
            --secondary: #00D4AA;
            --accent: #FF6B8B;
            --success: #4CAF50;
            --danger: #f44336;
            --warning: #FF9800;
            --info: #2196F3;
            --dark: #0A0A0A;
            --dark-light: #1A1A1A;
            --light: #FFFFFF;
            --gray: #8A8A8A;
            --gray-light: #E5E5E5;
            --transition: all 0.3s cubic-bezier(0.25, 0.46, 0.45, 0.94);
            --shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
            --border-radius: 12px;
            --glass: rgba(255, 255, 255, 0.05);
            --glass-border: rgba(255, 255, 255, 0.1);
        }

        [data-theme="light"] {
            --dark: #FFFFFF;
            --dark-light: #F5F5F7;
            --light: #121212;
            --gray: #666666;
            --gray-light: #333333;
            --glass: rgba(0, 0, 0, 0.03);
            --glass-border: rgba(0, 0, 0, 0.1);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
            scroll-padding-top: 80px;
        }

        body {
            font-family: 'Inter', sans-serif;
            background-color: var(--dark);
            color: var(--light);
            line-height: 1.6;
            overflow-x: hidden;
            transition: background-color 0.5s ease, color 0.5s ease;
        }

        h1, h2, h3, h4, h5 {
            font-family: 'Poppins', sans-serif;
            font-weight: 600;
            line-height: 1.2;
        }

        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        section {
            padding: 120px 0;
            position: relative;
            overflow: hidden;
        }

        .section-title {
            font-size: 2.8rem;
            margin-bottom: 20px;
            position: relative;
            display: inline-block;
        }

        .section-title::after {
            content: '';
            position: absolute;
            bottom: -10px;
            left: 0;
            width: 80px;
            height: 4px;
            background: linear-gradient(90deg, var(--primary), var(--secondary));
            border-radius: 2px;
        }

        .btn {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            padding: 14px 32px;
            background: var(--primary);
            color: var(--light);
            border: none;
            border-radius: var(--border-radius);
            font-weight: 500;
            cursor: pointer;
            transition: var(--transition);
            text-decoration: none;
            position: relative;
            overflow: hidden;
        }

        .btn::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.2), transparent);
            transition: left 0.5s;
        }

        .btn:hover::before {
            left: 100%;
        }

        .btn:hover {
            background: var(--primary-dark);
            transform: translateY(-3px);
            box-shadow: var(--shadow);
        }

        .btn-outline {
            background: transparent;
            border: 2px solid var(--primary);
            color: var(--primary);
        }

        .btn-outline:hover {
            background: var(--primary);
            color: var(--light);
        }

        .btn-secondary {
            background: var(--secondary);
        }

        .btn-secondary:hover {
            background: #00c19a;
        }

        .btn-whatsapp {
            background: #25D366;
        }

        .btn-whatsapp:hover {
            background: #128C7E;
        }

        .btn-facebook {
            background: #1877F2;
        }

        .btn-facebook:hover {
            background: #0E5E9E;
        }

        .btn-instagram {
            background: #E4405F;
        }

        .btn-instagram:hover {
            background: #C13584;
        }

        /* Skip to content */
        .skip-link {
            position: absolute;
            top: -40px;
            left: 0;
            background: var(--primary);
            color: white;
            padding: 8px;
            z-index: 10000;
            text-decoration: none;
            border-radius: 0 0 4px 0;
        }

        .skip-link:focus {
            top: 0;
        }

        /* Header */
        header {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            z-index: 1000;
            padding: 20px 0;
            transition: var(--transition);
            background: rgba(10, 10, 10, 0.8);
            backdrop-filter: blur(10px);
            border-bottom: 1px solid var(--glass-border);
        }

        [data-theme="light"] header {
            background: rgba(255, 255, 255, 0.8);
        }

        header.scrolled {
            padding: 15px 0;
            box-shadow: var(--shadow);
        }

        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 1.8rem;
            font-weight: 700;
            color: var(--light);
            text-decoration: none;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .logo span {
            color: var(--primary);
        }

        .logo-icon {
            width: 32px;
            height: 32px;
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            color: white;
        }

        .nav-links {
            display: flex;
            list-style: none;
        }

        .nav-links li {
            margin-left: 30px;
        }

        .nav-links a {
            color: var(--light);
            text-decoration: none;
            font-weight: 500;
            transition: var(--transition);
            position: relative;
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--primary);
            transition: var(--transition);
        }

        .nav-links a:hover {
            color: var(--primary);
        }

        .nav-links a:hover::after {
            width: 100%;
        }

        .header-controls {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .theme-toggle, .language-toggle {
            background: var(--glass);
            border: 1px solid var(--glass-border);
            color: var(--light);
            width: 44px;
            height: 44px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            transition: var(--transition);
        }

        .theme-toggle:hover, .language-toggle:hover {
            background: var(--primary);
            transform: rotate(15deg);
        }

        .language-toggle {
            width: auto;
            padding: 0 15px;
            border-radius: 22px;
            gap: 5px;
        }

        .lang-btn {
            background: transparent;
            border: none;
            color: var(--light);
            cursor: pointer;
            padding: 5px;
            opacity: 0.7;
            transition: var(--transition);
        }

        .lang-btn.active {
            opacity: 1;
            font-weight: 600;
            color: var(--primary);
        }

        .hamburger {
            display: none;
            cursor: pointer;
            background: var(--glass);
            border: 1px solid var(--glass-border);
            width: 44px;
            height: 44px;
            border-radius: 50%;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            transition: var(--transition);
        }

        .hamburger div {
            width: 20px;
            height: 2px;
            background: var(--light);
            margin: 3px 0;
            transition: var(--transition);
        }

        .hamburger:hover {
            background: var(--primary);
        }

        /* Data Stream Background */
        .data-stream {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -2;
            overflow: hidden;
            pointer-events: none;
        }

        .data-item {
            position: absolute;
            font-family: monospace;
            font-weight: bold;
            opacity: 0.1;
            animation: floatData 20s linear infinite;
        }

        .data-up {
            color: var(--success);
        }

        .data-down {
            color: var(--danger);
        }

        @keyframes floatData {
            0% {
                transform: translateY(100vh) rotate(0deg);
                opacity: 0;
            }
            10% {
                opacity: 0.1;
            }
            90% {
                opacity: 0.1;
            }
            100% {
                transform: translateY(-100px) rotate(360deg);
                opacity: 0;
            }
        }

        /* Video Background */
        .video-bg {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            object-fit: cover;
            z-index: -1;
            opacity: 0.15;
        }

        /* Hero Section */
        .hero {
            height: 100vh;
            display: flex;
            align-items: center;
            position: relative;
            overflow: hidden;
        }

        .hero-bg {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(135deg, #0A0A0A 0%, #1A1A1A 50%, #2A1E4F 100%);
            z-index: -2;
        }

        .hero-bg::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: 
                radial-gradient(circle at 20% 80%, rgba(108, 99, 255, 0.1) 0%, transparent 50%),
                radial-gradient(circle at 80% 20%, rgba(0, 212, 170, 0.1) 0%, transparent 50%),
                radial-gradient(circle at 40% 40%, rgba(255, 107, 139, 0.05) 0%, transparent 50%);
            z-index: -1;
        }

        .hero-content {
            max-width: 800px;
        }

        .hero h1 {
            font-size: 4rem;
            margin-bottom: 20px;
            opacity: 0;
            animation: fadeUp 1s ease forwards;
            background: linear-gradient(90deg, var(--light), var(--primary), var(--secondary));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .hero p {
            font-size: 1.3rem;
            margin-bottom: 30px;
            color: var(--gray);
            opacity: 0;
            animation: fadeUp 1s ease 0.3s forwards;
        }

        .hero-btns {
            opacity: 0;
            animation: fadeUp 1s ease 0.6s forwards;
            display: flex;
            gap: 15px;
            flex-wrap: wrap;
        }

        /* Particle Background */
        .particles {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -1;
        }

        .particle {
            position: absolute;
            background: var(--primary);
            border-radius: 50%;
            opacity: 0.3;
            animation: floatParticle 20s infinite linear;
        }

        @keyframes floatParticle {
            0% {
                transform: translateY(0) translateX(0) rotate(0deg);
                opacity: 0;
            }
            10% {
                opacity: 0.3;
            }
            90% {
                opacity: 0.3;
            }
            100% {
                transform: translateY(-100vh) translateX(100px) rotate(360deg);
                opacity: 0;
            }
        }

        /* About Section */
        .about {
            background: var(--dark-light);
            position: relative;
            overflow: hidden;
        }

        .about::before {
            content: '';
            position: absolute;
            top: -50%;
            right: -10%;
            width: 500px;
            height: 500px;
            background: radial-gradient(circle, var(--primary) 0%, transparent 70%);
            opacity: 0.05;
            border-radius: 50%;
        }

        .about-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 60px;
            align-items: center;
        }

        .about-text h3 {
            font-size: 1.8rem;
            margin-bottom: 20px;
        }

        .about-text p {
            margin-bottom: 20px;
            color: var(--gray);
        }

        .skills {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            margin-top: 20px;
        }

        .skill {
            background: var(--glass);
            color: var(--primary);
            padding: 8px 15px;
            border-radius: 30px;
            font-size: 0.9rem;
            border: 1px solid var(--glass-border);
            transition: var(--transition);
        }

        .skill:hover {
            transform: translateY(-3px);
            box-shadow: var(--shadow);
        }

        .skills-detailed {
            margin-top: 40px;
        }

        .skill-item {
            margin-bottom: 20px;
        }

        .skill-item span {
            display: block;
            margin-bottom: 8px;
            font-weight: 500;
        }

        .skill-bar {
            height: 8px;
            background: var(--glass);
            border-radius: 4px;
            overflow: hidden;
        }

        .skill-progress {
            height: 100%;
            background: linear-gradient(90deg, var(--primary), var(--secondary));
            border-radius: 4px;
            width: 0;
            transition: width 1.5s ease-in-out;
        }

        .about-visual {
            position: relative;
            border-radius: var(--border-radius);
            overflow: hidden;
            box-shadow: var(--shadow);
            height: 500px;
            background: var(--glass);
            border: 1px solid var(--glass-border);
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .floating-elements {
            position: relative;
            width: 100%;
            height: 100%;
        }

        .floating-element {
            position: absolute;
            border-radius: 12px;
            background: var(--glass);
            border: 1px solid var(--glass-border);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
            color: var(--primary);
            animation: float 6s ease-in-out infinite;
        }

        .floating-element:nth-child(1) {
            width: 80px;
            height: 80px;
            top: 20%;
            left: 20%;
            animation-delay: 0s;
        }

        .floating-element:nth-child(2) {
            width: 60px;
            height: 60px;
            top: 60%;
            left: 30%;
            animation-delay: 1s;
        }

        .floating-element:nth-child(3) {
            width: 100px;
            height: 100px;
            top: 40%;
            left: 60%;
            animation-delay: 2s;
        }

        .floating-element:nth-child(4) {
            width: 70px;
            height: 70px;
            top: 70%;
            left: 70%;
            animation-delay: 3s;
        }

        /* Projects Section */
        .projects-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
            gap: 30px;
            margin-top: 50px;
        }

        .project-card {
            background: var(--glass);
            border: 1px solid var(--glass-border);
            border-radius: var(--border-radius);
            overflow: hidden;
            transition: var(--transition);
            box-shadow: var(--shadow);
        }

        .project-card:hover {
            transform: translateY(-10px);
            border-color: var(--primary);
        }

        .project-img {
            height: 200px;
            overflow: hidden;
            position: relative;
        }

        .project-img img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: var(--transition);
        }

        .project-card:hover .project-img img {
            transform: scale(1.1);
        }

        .project-overlay {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.7);
            display: flex;
            justify-content: center;
            align-items: center;
            opacity: 0;
            transition: var(--transition);
        }

        .project-card:hover .project-overlay {
            opacity: 1;
        }

        .project-info {
            padding: 25px;
        }

        .project-info h3 {
            font-size: 1.3rem;
            margin-bottom: 10px;
        }

        .project-info p {
            color: var(--gray);
            margin-bottom: 15px;
        }

        .project-tags {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            margin-bottom: 15px;
        }

        .project-tag {
            background: rgba(255, 107, 139, 0.1);
            color: var(--accent);
            padding: 5px 10px;
            border-radius: 20px;
            font-size: 0.8rem;
        }

        .project-links {
            display: flex;
            gap: 10px;
        }

        /* Services Section */
        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 30px;
            margin-top: 50px;
        }

        .service-card {
            background: var(--glass);
            border: 1px solid var(--glass-border);
            border-radius: var(--border-radius);
            padding: 30px;
            text-align: center;
            transition: var(--transition);
            box-shadow: var(--shadow);
        }

        .service-card:hover {
            transform: translateY(-10px);
            border-color: var(--primary);
        }

        .service-icon {
            width: 70px;
            height: 70px;
            background: var(--glass);
            border: 1px solid var(--glass-border);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 20px;
            font-size: 1.8rem;
            color: var(--primary);
        }

        .service-card h3 {
            font-size: 1.3rem;
            margin-bottom: 15px;
        }

        .service-card p {
            color: var(--gray);
            margin-bottom: 20px;
        }

        .price {
            font-weight: 600;
            color: var(--primary);
            font-size: 1.1rem;
        }

        /* Education Section */
        .timeline {
            position: relative;
            max-width: 800px;
            margin: 50px auto 0;
        }

        .timeline::before {
            content: '';
            position: absolute;
            left: 50%;
            top: 0;
            bottom: 0;
            width: 2px;
            background: var(--primary);
            transform: translateX(-50%);
        }

        .timeline-item {
            display: flex;
            margin-bottom: 40px;
            position: relative;
        }

        .timeline-item:nth-child(odd) {
            flex-direction: row-reverse;
        }

        .timeline-item:nth-child(odd) .timeline-content {
            text-align: right;
            margin-right: 30px;
            margin-left: 0;
        }

        .timeline-date {
            position: absolute;
            left: 50%;
            transform: translateX(-50%);
            background: var(--primary);
            color: white;
            padding: 8px 15px;
            border-radius: 20px;
            font-weight: 600;
            z-index: 1;
        }

        .timeline-content {
            width: calc(50% - 40px);
            background: var(--glass);
            border: 1px solid var(--glass-border);
            padding: 25px;
            border-radius: var(--border-radius);
            margin-left: 30px;
            box-shadow: var(--shadow);
        }

        .timeline-content h3 {
            font-size: 1.3rem;
            margin-bottom: 10px;
        }

        .timeline-content span {
            color: var(--primary);
            font-weight: 500;
            display: block;
            margin-bottom: 10px;
        }

        /* Testimonials Section */
        .testimonials {
            background: var(--dark-light);
            position: relative;
            overflow: hidden;
        }

        .testimonials::before {
            content: '';
            position: absolute;
            bottom: -30%;
            left: -10%;
            width: 500px;
            height: 500px;
            background: radial-gradient(circle, var(--secondary) 0%, transparent 70%);
            opacity: 0.05;
            border-radius: 50%;
        }

        .testimonials-slider {
            margin-top: 50px;
            position: relative;
            overflow: hidden;
        }

        .testimonials-track {
            display: flex;
            transition: transform 0.5s ease;
        }

        .testimonial {
            min-width: 100%;
            background: var(--glass);
            border: 1px solid var(--glass-border);
            border-radius: var(--border-radius);
            padding: 30px;
            box-shadow: var(--shadow);
        }

        .testimonial p {
            font-style: italic;
            margin-bottom: 20px;
            color: var(--gray);
        }

        .testimonial-author {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .author-avatar {
            width: 50px;
            height: 50px;
            border-radius: 50%;
            background: var(--primary);
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-weight: bold;
        }

        .author-info h4 {
            font-size: 1.1rem;
            margin-bottom: 5px;
        }

        .author-info span {
            color: var(--gray);
            font-size: 0.9rem;
        }

        .testimonial-nav {
            display: flex;
            justify-content: center;
            gap: 10px;
            margin-top: 30px;
        }

        .testimonial-dot {
            width: 12px;
            height: 12px;
            border-radius: 50%;
            background: var(--glass);
            border: 1px solid var(--glass-border);
            cursor: pointer;
            transition: var(--transition);
        }

        .testimonial-dot.active {
            background: var(--primary);
            border-color: var(--primary);
        }

        /* Interactive Stats Section */
        .stats {
            background: var(--dark);
        }

        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 30px;
            margin-top: 50px;
        }

        .stat-card {
            background: var(--glass);
            border: 1px solid var(--glass-border);
            border-radius: var(--border-radius);
            padding: 30px;
            text-align: center;
            transition: var(--transition);
        }

        .stat-card:hover {
            transform: translateY(-5px);
            border-color: var(--primary);
        }

        .stat-icon {
            width: 60px;
            height: 60px;
            background: var(--glass);
            border: 1px solid var(--glass-border);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 20px;
            font-size: 1.5rem;
            color: var(--primary);
        }

        .stat-number {
            font-size: 2.5rem;
            font-weight: 700;
            margin-bottom: 10px;
            background: linear-gradient(90deg, var(--primary), var(--secondary));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .stat-label {
            color: var(--gray);
            font-weight: 500;
        }

        /* Gallery Section */
        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 20px;
            margin-top: 50px;
        }

        .gallery-item {
            border-radius: var(--border-radius);
            overflow: hidden;
            position: relative;
            height: 250px;
            cursor: pointer;
            background: var(--glass);
            border: 1px solid var(--glass-border);
            transition: var(--transition);
        }

        .gallery-item:hover {
            transform: translateY(-5px);
            border-color: var(--primary);
        }

        .gallery-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: var(--transition);
        }

        .gallery-item:hover img {
            transform: scale(1.1);
        }

        .gallery-overlay {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.7);
            display: flex;
            justify-content: center;
            align-items: center;
            opacity: 0;
            transition: var(--transition);
        }

        .gallery-item:hover .gallery-overlay {
            opacity: 1;
        }

        /* Blog Section */
        .blog {
            background: var(--dark-light);
        }

        .blog-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
            gap: 30px;
            margin-top: 50px;
        }

        .blog-card {
            background: var(--glass);
            border: 1px solid var(--glass-border);
            border-radius: var(--border-radius);
            overflow: hidden;
            transition: var(--transition);
            box-shadow: var(--shadow);
        }

        .blog-card:hover {
            transform: translateY(-10px);
            border-color: var(--primary);
        }

        .blog-img {
            height: 200px;
            overflow: hidden;
        }

        .blog-img img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: var(--transition);
        }

        .blog-card:hover .blog-img img {
            transform: scale(1.1);
        }

        .blog-content {
            padding: 25px;
        }

        .blog-date {
            color: var(--primary);
            font-size: 0.9rem;
            margin-bottom: 10px;
            display: block;
        }

        .blog-content h3 {
            font-size: 1.3rem;
            margin-bottom: 10px;
        }

        .blog-content p {
            color: var(--gray);
            margin-bottom: 15px;
        }

        .read-more {
            color: var(--primary);
            text-decoration: none;
            font-weight: 500;
            display: flex;
            align-items: center;
            gap: 5px;
            transition: var(--transition);
        }

        .read-more:hover {
            gap: 10px;
        }

        /* Contact Section */
        .contact-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 60px;
        }

        .contact-form {
            background: var(--glass);
            border: 1px solid var(--glass-border);
            padding: 40px;
            border-radius: var(--border-radius);
            box-shadow: var(--shadow);
        }

        .form-group {
            margin-bottom: 25px;
        }

        .form-group label {
            display: block;
            margin-bottom: 8px;
            font-weight: 500;
        }

        .form-control {
            width: 100%;
            padding: 14px 15px;
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid var(--glass-border);
            border-radius: var(--border-radius);
            color: var(--light);
            font-family: 'Inter', sans-serif;
            transition: var(--transition);
        }

        .form-control:focus {
            outline: none;
            border-color: var(--primary);
            box-shadow: 0 0 0 2px rgba(108, 99, 255, 0.2);
        }

        textarea.form-control {
            min-height: 150px;
            resize: vertical;
        }

        .contact-info h3 {
            font-size: 1.8rem;
            margin-bottom: 20px;
        }

        .contact-info p {
            color: var(--gray);
            margin-bottom: 30px;
        }

        .social-links {
            display: flex;
            gap: 15px;
            margin-bottom: 30px;
        }

        .social-link {
            display: flex;
            align-items: center;
            justify-content: center;
            width: 50px;
            height: 50px;
            background: var(--glass);
            border: 1px solid var(--glass-border);
            border-radius: 50%;
            color: var(--light);
            text-decoration: none;
            transition: var(--transition);
        }

        .social-link:hover {
            background: var(--primary);
            transform: translateY(-5px);
        }

        .social-link.whatsapp:hover {
            background: #25D366;
        }

        .social-link.facebook:hover {
            background: #1877F2;
        }

        .social-link.instagram:hover {
            background: #E4405F;
        }

        .contact-details {
            display: flex;
            flex-direction: column;
            gap: 15px;
        }

        .contact-detail {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .contact-detail i {
            width: 40px;
            height: 40px;
            background: var(--glass);
            border: 1px solid var(--glass-border);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--primary);
        }

        .copy-email {
            background: transparent;
            border: none;
            color: var(--primary);
            cursor: pointer;
            margin-left: 10px;
            transition: var(--transition);
        }

        .copy-email:hover {
            color: var(--secondary);
        }

        .messaging-buttons {
            display: flex;
            gap: 15px;
            margin-top: 20px;
            flex-wrap: wrap;
        }

        .quick-questions {
            margin-top: 30px;
        }

        .quick-questions h4 {
            margin-bottom: 15px;
        }

        .question-buttons {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
        }

        .question-btn {
            background: var(--glass);
            border: 1px solid var(--glass-border);
            color: var(--light);
            padding: 8px 15px;
            border-radius: 20px;
            cursor: pointer;
            transition: var(--transition);
            font-size: 0.9rem;
        }

        .question-btn:hover {
            background: var(--primary);
            transform: translateY(-2px);
        }

        /* AI Chat Widget */
        .chat-widget {
            position: fixed;
            bottom: 30px;
            right: 30px;
            width: 350px;
            height: 500px;
            background: var(--dark-light);
            border: 1px solid var(--glass-border);
            border-radius: var(--border-radius);
            box-shadow: var(--shadow);
            display: flex;
            flex-direction: column;
            z-index: 1000;
            transform: translateY(calc(100% + 30px));
            transition: transform 0.5s cubic-bezier(0.25, 0.46, 0.45, 0.94);
        }

        .chat-widget.active {
            transform: translateY(0);
        }

        .chat-header {
            padding: 20px;
            background: var(--glass);
            border-bottom: 1px solid var(--glass-border);
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-radius: var(--border-radius) var(--border-radius) 0 0;
        }

        .chat-header h3 {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .close-chat {
            background: transparent;
            border: none;
            color: var(--light);
            font-size: 1.5rem;
            cursor: pointer;
            transition: var(--transition);
        }

        .close-chat:hover {
            color: var(--accent);
        }

        .chat-messages {
            flex: 1;
            padding: 20px;
            overflow-y: auto;
            display: flex;
            flex-direction: column;
            gap: 15px;
        }

        .message {
            padding: 12px 16px;
            border-radius: 18px;
            max-width: 80%;
            line-height: 1.4;
        }

        .message.bot {
            background: var(--glass);
            border: 1px solid var(--glass-border);
            align-self: flex-start;
            border-bottom-left-radius: 5px;
        }

        .message.user {
            background: var(--primary);
            color: white;
            align-self: flex-end;
            border-bottom-right-radius: 5px;
        }

        .chat-input {
            padding: 20px;
            border-top: 1px solid var(--glass-border);
            display: flex;
            gap: 10px;
        }

        .chat-input input {
            flex: 1;
            padding: 12px 15px;
            background: var(--glass);
            border: 1px solid var(--glass-border);
            border-radius: 20px;
            color: var(--light);
            font-family: 'Inter', sans-serif;
        }

        .chat-input input:focus {
            outline: none;
            border-color: var(--primary);
        }

        .chat-input button {
            background: var(--primary);
            color: white;
            border: none;
            width: 44px;
            height: 44px;
            border-radius: 50%;
            cursor: pointer;
            transition: var(--transition);
        }

        .chat-input button:hover {
            background: var(--primary-dark);
        }

        .chat-toggle {
            position: fixed;
            bottom: 30px;
            right: 30px;
            width: 60px;
            height: 60px;
            background: var(--primary);
            color: white;
            border: none;
            border-radius: 50%;
            cursor: pointer;
            box-shadow: var(--shadow);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
            z-index: 999;
            transition: var(--transition);
        }

        .chat-toggle:hover {
            transform: scale(1.1);
        }

        /* Back to Top Button */
        .back-to-top {
            position: fixed;
            bottom: 30px;
            left: 30px;
            width: 50px;
            height: 50px;
            background: var(--primary);
            color: white;
            border: none;
            border-radius: 50%;
            cursor: pointer;
            box-shadow: var(--shadow);
            display: none;
            z-index: 999;
            transition: var(--transition);
        }

        .back-to-top:hover {
            background: var(--primary-dark);
            transform: translateY(-3px);
        }

        /* Footer */
        footer {
            background: var(--dark-light);
            padding: 70px 0 20px;
            border-top: 1px solid var(--glass-border);
        }

        .footer-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 40px;
        }

        .footer-links {
            display: flex;
            list-style: none;
        }

        .footer-links li {
            margin-left: 25px;
        }

        .footer-links a {
            color: var(--gray);
            text-decoration: none;
            transition: var(--transition);
        }

        .footer-links a:hover {
            color: var(--primary);
        }

        .social-share {
            display: flex;
            gap: 15px;
        }

        .share-btn {
            display: flex;
            align-items: center;
            justify-content: center;
            width: 40px;
            height: 40px;
            background: var(--glass);
            border: 1px solid var(--glass-border);
            border-radius: 50%;
            color: var(--light);
            text-decoration: none;
            transition: var(--transition);
        }

        .share-btn:hover {
            background: var(--primary);
            transform: translateY(-3px);
        }

        .copyright {
            text-align: center;
            padding-top: 30px;
            border-top: 1px solid var(--glass-border);
            color: var(--gray);
            font-size: 0.9rem;
        }

        /* Loading States */
        .loading {
            opacity: 0.7;
            pointer-events: none;
            position: relative;
        }

        .loading::after {
            content: '';
            position: absolute;
            top: 50%;
            left: 50%;
            width: 20px;
            height: 20px;
            border: 2px solid transparent;
            border-top: 2px solid var(--primary);
            border-radius: 50%;
            animation: spin 1s linear infinite;
        }

        @keyframes spin {
            0% { transform: translate(-50%, -50%) rotate(0deg); }
            100% { transform: translate(-50%, -50%) rotate(360deg); }
        }

        /* Animations */
        @keyframes fadeUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes float {
            0%, 100% { transform: translateY(0) rotate(0deg); }
            50% { transform: translateY(-20px) rotate(5deg); }
        }

        /* Scroll-triggered animations */
        .fade-in {
            opacity: 0;
            transform: translateY(30px);
            transition: opacity 0.8s ease, transform 0.8s ease;
        }

        .fade-in.visible {
            opacity: 1;
            transform: translateY(0);
        }

        /* Project Filter */
        .project-filters {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin: 30px 0;
            flex-wrap: wrap;
        }

        .filter-btn {
            background: var(--glass);
            border: 1px solid var(--glass-border);
            color: var(--light);
            padding: 8px 20px;
            border-radius: 20px;
            cursor: pointer;
            transition: var(--transition);
        }

        .filter-btn.active {
            background: var(--primary);
            border-color: var(--primary);
        }

        /* Cursor Follower */
        .cursor-follower {
            position: fixed;
            width: 20px;
            height: 20px;
            background: var(--primary);
            border-radius: 50%;
            pointer-events: none;
            z-index: 9999;
            mix-blend-mode: difference;
            transition: transform 0.1s ease;
        }

        /* Responsive */
        @media (max-width: 992px) {
            .about-content, .contact-content {
                grid-template-columns: 1fr;
            }

            .hero h1 {
                font-size: 3rem;
            }

            .floating-elements {
                display: none;
            }

            .timeline::before {
                left: 30px;
            }

            .timeline-item {
                flex-direction: row !important;
            }

            .timeline-date {
                left: 30px;
                transform: none;
            }

            .timeline-content {
                width: calc(100% - 80px);
                margin-left: 80px;
                text-align: left !important;
            }
        }

        @media (max-width: 768px) {
            .nav-links {
                position: fixed;
                top: 80px;
                right: -100%;
                width: 70%;
                height: calc(100vh - 80px);
                background: var(--dark-light);
                flex-direction: column;
                align-items: center;
                justify-content: flex-start;
                padding-top: 50px;
                transition: var(--transition);
                box-shadow: -5px 0 15px rgba(0, 0, 0, 0.1);
                border-left: 1px solid var(--glass-border);
            }

            .nav-links.active {
                right: 0;
            }

            .nav-links li {
                margin: 15px 0;
            }

            .hamburger {
                display: flex;
            }

            .hamburger.active div:nth-child(1) {
                transform: rotate(-45deg) translate(-5px, 6px);
            }

            .hamburger.active div:nth-child(2) {
                opacity: 0;
            }

            .hamburger.active div:nth-child(3) {
                transform: rotate(45deg) translate(-5px, -6px);
            }

            .hero h1 {
                font-size: 2.5rem;
            }

            .section-title {
                font-size: 2.2rem;
            }

            .footer-content {
                flex-direction: column;
                text-align: center;
                gap: 30px;
            }

            .footer-links {
                margin-top: 20px;
            }

            .footer-links li {
                margin: 0 10px;
            }

            .chat-widget {
                width: calc(100vw - 40px);
                right: 20px;
                bottom: 80px;
            }

            .services-grid {
                grid-template-columns: 1fr;
            }

            .stats-grid {
                grid-template-columns: repeat(2, 1fr);
            }

            .back-to-top {
                left: 20px;
                bottom: 20px;
            }
        }

        @media (max-width: 576px) {
            .hero h1 {
                font-size: 2rem;
            }

            .projects-grid, .blog-grid {
                grid-template-columns: 1fr;
            }

            .gallery-grid {
                grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
            }

            .hero-btns {
                flex-direction: column;
                align-items: flex-start;
            }

            .contact-form {
                padding: 25px;
            }

            .messaging-buttons {
                flex-direction: column;
            }

            .question-buttons {
                flex-direction: column;
            }

            .stats-grid {
                grid-template-columns: 1fr;
            }

            .project-filters {
                flex-direction: column;
                align-items: center;
            }
        }
    </style>
</head>
<body>
    <!-- Skip to content link for accessibility -->
    <a href="#main-content" class="skip-link">Skip to main content</a>

    <!-- Data Stream Background -->
    <div class="data-stream" id="dataStream"></div>

    <!-- Particle Background -->
    <div class="particles" id="particles"></div>

    <!-- Custom Cursor -->
    <div class="cursor-follower" id="cursorFollower"></div>

    <!-- Header -->
    <header id="header">
        <div class="container">
            <div class="header-content">
                <a href="#" class="logo">
                    <div class="logo-icon">K</div>
                    Khaled<span>.</span>
                </a>
                <ul class="nav-links">
                    <li><a href="#home">Home</a></li>
                    <li><a href="#about">About</a></li>
                    <li><a href="#services">Services</a></li>
                    <li><a href="#projects">Projects</a></li>
                    <li><a href="#stats">Stats</a></li>
                    <li><a href="#education">Education</a></li>
                    <li><a href="#testimonials">Testimonials</a></li>
                    <li><a href="#blog">Blog</a></li>
                    <li><a href="#contact">Contact</a></li>
                </ul>
                <div class="header-controls">
                    <div class="theme-toggle" id="themeToggle">
                        <i class="fas fa-moon"></i>
                    </div>
                    <div class="language-toggle">
                        <button class="lang-btn active">EN</button>
                        <button class="lang-btn">FR</button>
                    </div>
                    <div class="hamburger">
                        <div></div>
                        <div></div>
                        <div></div>
                    </div>
                </div>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section id="home" class="hero">
        <div class="hero-bg"></div>
        <video class="video-bg" autoplay muted loop>
            <source src="https://assets.mixkit.co/videos/preview/mixkit-abstract-digital-wireframe-flow-129-large.mp4" type="video/mp4">
        </video>
        <div class="container">
            <div class="hero-content">
                <h1>Khaled Nassir – Full Stack Developer & AI Innovator</h1>
                <p>Building the future with cutting-edge technology. Specializing in React, Node.js, D3.js, and AI integration to create transformative digital experiences.</p>
                <div class="hero-btns">
                    <a href="#projects" class="btn"><i class="fas fa-code"></i> View My Work</a>
                    <a href="#contact" class="btn btn-outline"><i class="fas fa-paper-plane"></i> Get In Touch</a>
                    <a href="#about" class="btn btn-secondary"><i class="fas fa-user"></i> Learn More</a>
                </div>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="about">
        <video class="video-bg" autoplay muted loop>
            <source src="https://assets.mixkit.co/videos/preview/mixkit-abstract-movement-of-particles-129-large.mp4" type="video/mp4">
        </video>
        <div class="container">
            <h2 class="section-title">About Me</h2>
            <div class="about-content">
                <div class="about-text">
                    <h3>Full Stack Developer & Tech Innovator</h3>
                    <p>I'm a passionate 21-year-old developer from Algeria with expertise in modern web technologies, AI integration, and data visualization. My journey in technology started with curiosity about how digital systems work and has evolved into a career focused on creating impactful digital solutions.</p>
                    <p>I specialize in building responsive web applications using React, Node.js, and modern JavaScript frameworks. My recent focus has been on data visualization with D3.js and integrating AI capabilities into web applications to create smarter, more intuitive user experiences.</p>
                    <p>I believe in continuous learning and staying at the forefront of technology trends. Currently, I'm exploring advanced AI implementations, real-time data processing, and cloud-native application development.</p>
                    
                    <div class="skills">
                        <span class="skill">React</span>
                        <span class="skill">Node.js</span>
                        <span class="skill">D3.js</span>
                        <span class="skill">JavaScript</span>
                        <span class="skill">TypeScript</span>
                        <span class="skill">Python</span>
                        <span class="skill">MongoDB</span>
                        <span class="skill">PostgreSQL</span>
                        <span class="skill">Express.js</span>
                        <span class="skill">REST APIs</span>
                        <span class="skill">GraphQL</span>
                        <span class="skill">AWS</span>
                        <span class="skill">Docker</span>
                        <span class="skill">Git</span>
                        <span class="skill">AI Integration</span>
                        <span class="skill">Data Visualization</span>
                    </div>

                    <div class="skills-detailed">
                        <div class="skill-item">
                            <span>React & Frontend Development</span>
                            <div class="skill-bar">
                                <div class="skill-progress" data-width="90%"></div>
                            </div>
                        </div>
                        <div class="skill-item">
                            <span>Node.js & Backend Development</span>
                            <div class="skill-bar">
                                <div class="skill-progress" data-width="85%"></div>
                            </div>
                        </div>
                        <div class="skill-item">
                            <span>D3.js & Data Visualization</span>
                            <div class="skill-bar">
                                <div class="skill-progress" data-width="80%"></div>
                            </div>
                        </div>
                        <div class="skill-item">
                            <span>API Design & Integration</span>
                            <div class="skill-bar">
                                <div class="skill-progress" data-width="88%"></div>
                            </div>
                        </div>
                        <div class="skill-item">
                            <span>AI & Machine Learning Integration</span>
                            <div class="skill-bar">
                                <div class="skill-progress" data-width="75%"></div>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="about-visual">
                    <div class="floating-elements">
                        <div class="floating-element">
                            <i class="fab fa-react"></i>
                        </div>
                        <div class="floating-element">
                            <i class="fab fa-node-js"></i>
                        </div>
                        <div class="floating-element">
                            <i class="fas fa-chart-line"></i>
                        </div>
                        <div class="floating-element">
                            <i class="fas fa-robot"></i>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section id="services">
        <video class="video-bg" autoplay muted loop>
            <source src="https://assets.mixkit.co/videos/preview/mixkit-geometric-motion-abstract-119-large.mp4" type="video/mp4">
        </video>
        <div class="container">
            <h2 class="section-title">Services</h2>
            <div class="services-grid">
                <div class="service-card fade-in">
                    <div class="service-icon">
                        <i class="fas fa-code"></i>
                    </div>
                    <h3>Web Development</h3>
                    <p>Custom web applications using React, Node.js, and modern frameworks with responsive design and optimal performance.</p>
                    <div class="price">Starting at $500</div>
                </div>
                <div class="service-card fade-in">
                    <div class="service-icon">
                        <i class="fas fa-chart-line"></i>
                    </div>
                    <h3>Data Visualization</h3>
                    <p>Interactive dashboards and data visualization with D3.js to transform complex data into actionable insights.</p>
                    <div class="price">Starting at $800</div>
                </div>
                <div class="service-card fade-in">
                    <div class="service-icon">
                        <i class="fas fa-robot"></i>
                    </div>
                    <h3>AI Integration</h3>
                    <p>AI-powered features and machine learning integration to enhance user experiences and automate processes.</p>
                    <div class="price">Starting at $1000</div>
                </div>
            </div>
        </div>
    </section>

    <!-- Projects Section -->
    <section id="projects">
        <video class="video-bg" autoplay muted loop>
            <source src="https://assets.mixkit.co/videos/preview/mixkit-abstract-digital-grid-129-large.mp4" type="video/mp4">
        </video>
        <div class="container">
            <h2 class="section-title">My Projects</h2>
            
            <!-- Project Filters -->
            <div class="project-filters">
                <button class="filter-btn active" data-filter="all">All Projects</button>
                <button class="filter-btn" data-filter="web">Web Development</button>
                <button class="filter-btn" data-filter="ai">AI Projects</button>
                <button class="filter-btn" data-filter="data">Data Visualization</button>
                <button class="filter-btn" data-filter="mobile">Mobile Apps</button>
            </div>
            
            <div class="projects-grid">
                <div class="project-card fade-in" data-category="web data">
                    <div class="project-img">
                        <img src="https://images.unsplash.com/photo-1551288049-bebda4e38f71?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=80" alt="Data Visualization Dashboard">
                        <div class="project-overlay">
                            <a href="#" class="btn">View Project</a>
                        </div>
                    </div>
                    <div class="project-info">
                        <h3>Interactive Data Dashboard</h3>
                        <p>Advanced data visualization platform built with D3.js and React, featuring real-time analytics and interactive charts for complex datasets.</p>
                        <div class="project-tags">
                            <span class="project-tag">D3.js</span>
                            <span class="project-tag">React</span>
                            <span class="project-tag">Node.js</span>
                            <span class="project-tag">WebSocket</span>
                        </div>
                        <div class="project-links">
                            <a href="#" class="btn btn-outline">Live Demo</a>
                            <a href="#" class="btn">GitHub</a>
                        </div>
                    </div>
                </div>
                
                <div class="project-card fade-in" data-category="web">
                    <div class="project-img">
                        <img src="https://images.unsplash.com/photo-1555066931-4365d14bab8c?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=80" alt="E-commerce Platform">
                        <div class="project-overlay">
                            <a href="#" class="btn">View Project</a>
                        </div>
                    </div>
                    <div class="project-info">
                        <h3>Full Stack E-commerce Platform</h3>
                        <p>Modern e-commerce solution with React frontend, Node.js backend, and MongoDB database. Features include payment processing, user authentication, and admin dashboard.</p>
                        <div class="project-tags">
                            <span class="project-tag">React</span>
                            <span class="project-tag">Node.js</span>
                            <span class="project-tag">MongoDB</span>
                            <span class="project-tag">Stripe API</span>
                        </div>
                        <div class="project-links">
                            <a href="#" class="btn btn-outline">Live Demo</a>
                            <a href="#" class="btn">GitHub</a>
                        </div>
                    </div>
                </div>
                
                <div class="project-card fade-in" data-category="ai web">
                    <div class="project-img">
                        <img src="https://images.unsplash.com/photo-1677442136019-21780ecad995?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=80" alt="AI-Powered Application">
                        <div class="project-overlay">
                            <a href="#" class="btn">View Project</a>
                        </div>
                    </div>
                    <div class="project-info">
                        <h3>AI Content Analysis Tool</h3>
                        <p>Web application that uses machine learning APIs to analyze and categorize content. Built with React, Python Flask, and integrated with multiple AI services.</p>
                        <div class="project-tags">
                            <span class="project-tag">Python</span>
                            <span class="project-tag">React</span>
                            <span class="project-tag">AI Integration</span>
                            <span class="project-tag">REST API</span>
                        </div>
                        <div class="project-links">
                            <a href="#" class="btn btn-outline">Live Demo</a>
                            <a href="#" class="btn">GitHub</a>
                        </div>
                    </div>
                </div>

                <div class="project-card fade-in" data-category="mobile">
                    <div class="project-img">
                        <img src="https://images.unsplash.com/photo-1512941937669-90a1b58e7e9c?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=80" alt="Mobile Fitness App">
                        <div class="project-overlay">
                            <a href="#" class="btn">View Project</a>
                        </div>
                    </div>
                    <div class="project-info">
                        <h3>Fitness Tracking Mobile App</h3>
                        <p>Cross-platform mobile application for fitness tracking with real-time workout analytics, progress tracking, and social features.</p>
                        <div class="project-tags">
                            <span class="project-tag">React Native</span>
                            <span class="project-tag">Firebase</span>
                            <span class="project-tag">Redux</span>
                            <span class="project-tag">Health APIs</span>
                        </div>
                        <div class="project-links">
                            <a href="#" class="btn btn-outline">Live Demo</a>
                            <a href="#" class="btn">GitHub</a>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Stats Section -->
    <section id="stats" class="stats">
        <video class="video-bg" autoplay muted loop>
            <source src="https://assets.mixkit.co/videos/preview/mixkit-abstract-flowing-digital-wire-129-large.mp4" type="video/mp4">
        </video>
        <div class="container">
            <h2 class="section-title">Achievements & Stats</h2>
            <div class="stats-grid">
                <div class="stat-card fade-in">
                    <div class="stat-icon">
                        <i class="fas fa-code"></i>
                    </div>
                    <div class="stat-number" data-target="50">0</div>
                    <div class="stat-label">Projects Completed</div>
                </div>
                <div class="stat-card fade-in">
                    <div class="stat-icon">
                        <i class="fas fa-users"></i>
                    </div>
                    <div class="stat-number" data-target="25">0</div>
                    <div class="stat-label">Happy Clients</div>
                </div>
                <div class="stat-card fade-in">
                    <div class="stat-icon">
                        <i class="fas fa-clock"></i>
                    </div>
                    <div class="stat-number" data-target="3">0</div>
                    <div class="stat-label">Years Experience</div>
                </div>
                <div class="stat-card fade-in">
                    <div class="stat-icon">
                        <i class="fas fa-award"></i>
                    </div>
                    <div class="stat-number" data-target="12">0</div>
                    <div class="stat-label">Certifications</div>
                </div>
            </div>
        </div>
    </section>

    <!-- Education Section -->
    <section id="education" class="education">
        <video class="video-bg" autoplay muted loop>
            <source src="https://assets.mixkit.co/videos/preview/mixkit-abstract-flowing-digital-wire-129-large.mp4" type="video/mp4">
        </video>
        <div class="container">
            <h2 class="section-title">Education & Certifications</h2>
            <div class="timeline">
                <div class="timeline-item">
                    <div class="timeline-date">2024</div>
                    <div class="timeline-content">
                        <h3>Advanced React Development</h3>
                        <span>Meta Certification</span>
                        <p>Advanced concepts in React, state management, and performance optimization for enterprise applications.</p>
                    </div>
                </div>
                <div class="timeline-item">
                    <div class="timeline-date">2023</div>
                    <div class="timeline-content">
                        <h3>Full Stack Web Development</h3>
                        <span>University of Algiers</span>
                        <p>Comprehensive full-stack development program focusing on modern web technologies, databases, and deployment strategies.</p>
                    </div>
                </div>
                <div class="timeline-item">
                    <div class="timeline-date">2022</div>
                    <div class="timeline-content">
                        <h3>Data Visualization with D3.js</h3>
                        <span>Online Certification</span>
                        <p>Mastered advanced data visualization techniques using D3.js to create interactive and responsive charts.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Testimonials Section -->
    <section id="testimonials" class="testimonials">
        <video class="video-bg" autoplay muted loop>
            <source src="https://assets.mixkit.co/videos/preview/mixkit-abstract-movement-of-particles-129-large.mp4" type="video/mp4">
        </video>
        <div class="container">
            <h2 class="section-title">Client Testimonials</h2>
            <div class="testimonials-slider">
                <div class="testimonials-track">
                    <div class="testimonial">
                        <p>"Khaled delivered an exceptional data visualization dashboard that transformed how we analyze our business metrics. His expertise in D3.js and React resulted in an intuitive and powerful tool that exceeded our expectations."</p>
                        <div class="testimonial-author">
                            <div class="author-avatar">AS</div>
                            <div class="author-info">
                                <h4>Ahmed Slimani</h4>
                                <span>CTO, DataSolutions Inc.</span>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="testimonial-nav">
                    <div class="testimonial-dot active"></div>
                    <div class="testimonial-dot"></div>
                    <div class="testimonial-dot"></div>
                </div>
            </div>
        </div>
    </section>

    <!-- Blog Section -->
    <section id="blog" class="blog">
        <video class="video-bg" autoplay muted loop>
            <source src="https://assets.mixkit.co/videos/preview/mixkit-abstract-geometric-shapes-129-large.mp4" type="video/mp4">
        </video>
        <div class="container">
            <h2 class="section-title">Tech Insights</h2>
            <div class="blog-grid">
                <article class="blog-card fade-in">
                    <div class="blog-img">
                        <img src="https://images.unsplash.com/photo-1551288049-bebda4e38f71?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=80" alt="Advanced D3.js Techniques">
                    </div>
                    <div class="blog-content">
                        <span class="blog-date">April 2, 2024</span>
                        <h3>Advanced Data Visualization with D3.js</h3>
                        <p>Exploring complex data visualization techniques using D3.js to create interactive and responsive charts for modern web applications.</p>
                        <a href="#" class="read-more">Read More <i class="fas fa-arrow-right"></i></a>
                    </div>
                </article>
                
                <article class="blog-card fade-in">
                    <div class="blog-img">
                        <img src="https://images.unsplash.com/photo-1677442136019-21780ecad995?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=80" alt="React Performance">
                    </div>
                    <div class="blog-content">
                        <span class="blog-date">March 28, 2024</span>
                        <h3>Optimizing React Applications for Performance</h3>
                        <p>Best practices and techniques for improving React application performance, including code splitting, memoization, and efficient state management.</p>
                        <a href="#" class="read-more">Read More <i class="fas fa-arrow-right"></i></a>
                    </div>
                </article>
                
                <article class="blog-card fade-in">
                    <div class="blog-img">
                        <img src="https://images.unsplash.com/photo-1555066931-4365d14bab8c?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=80" alt="Node.js APIs">
                    </div>
                    <div class="blog-content">
                        <span class="blog-date">March 15, 2024</span>
                        <h3>Building Scalable APIs with Node.js and Express</h3>
                        <p>Architecting robust and scalable RESTful APIs using Node.js, Express, and modern backend development patterns for enterprise applications.</p>
                        <a href="#" class="read-more">Read More <i class="fas fa-arrow-right"></i></a>
                    </div>
                </article>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact">
        <video class="video-bg" autoplay muted loop>
            <source src="https://assets.mixkit.co/videos/preview/mixkit-abstract-movement-of-particles-129-large.mp4" type="video/mp4">
        </video>
        <div class="container">
            <h2 class="section-title">Get In Touch</h2>
            <div class="contact-content">
                <div class="contact-form">
                    <form id="contactForm">
                        <div class="form-group">
                            <label for="name">Name</label>
                            <input type="text" id="name" class="form-control" placeholder="Your Name" required>
                        </div>
                        <div class="form-group">
                            <label for="email">Email</label>
                            <input type="email" id="email" class="form-control" placeholder="Your Email" required>
                        </div>
                        <div class="form-group">
                            <label for="message">Message</label>
                            <textarea id="message" class="form-control" placeholder="Your Message" required></textarea>
                        </div>
                        <button type="submit" class="btn"><i class="fas fa-paper-plane"></i> Send Message</button>
                    </form>
                </div>
                <div class="contact-info">
                    <h3>Let's Connect</h3>
                    <p>I'm always open to discussing new projects, creative ideas, or opportunities to be part of your vision. Feel free to reach out through any of the platforms below.</p>
                    
                    <div class="social-links">
                        <a href="https://www.facebook.com/khaled.naser.628138/" class="social-link facebook" target="_blank">
                            <i class="fab fa-facebook-f"></i>
                        </a>
                        <a href="#" class="social-link">
                            <i class="fab fa-github"></i>
                        </a>
                        <a href="#" class="social-link whatsapp" id="whatsappLink">
                            <i class="fab fa-whatsapp"></i>
                        </a>
                        <a href="#" class="social-link instagram">
                            <i class="fab fa-instagram"></i>
                        </a>
                        <a href="#" class="social-link">
                            <i class="fab fa-twitter"></i>
                        </a>
                    </div>

                    <div class="messaging-buttons">
                        <a href="https://wa.me/213658024721" class="btn btn-whatsapp" target="_blank" id="whatsappBtn">
                            <i class="fab fa-whatsapp"></i> WhatsApp Me
                        </a>
                        <a href="https://facebook.com/khaled.naser.628138" class="btn btn-facebook" target="_blank">
                            <i class="fab fa-facebook-f"></i> Facebook
                        </a>
                    </div>

                    <div class="quick-questions">
                        <h4>Quick Questions</h4>
                        <div class="question-buttons">
                            <button class="question-btn" data-question="How much do you charge for a website?">Pricing</button>
                            <button class="question-btn" data-question="What's your availability for new projects?">Availability</button>
                            <button class="question-btn" data-question="Can you work with my existing team?">Team Collaboration</button>
                            <button class="question-btn" data-question="Do you provide ongoing maintenance?">Maintenance</button>
                        </div>
                    </div>

                    <div class="contact-details">
                        <div class="contact-detail">
                            <i class="fas fa-envelope"></i>
                            <div>
                                <span>khaled.nassir@example.com</span>
                                <button class="copy-email" title="Copy email">
                                    <i class="fas fa-copy"></i>
                                </button>
                            </div>
                        </div>
                        <div class="contact-detail">
                            <i class="fas fa-map-marker-alt"></i>
                            <span>Algiers, Algeria</span>
                        </div>
                        <div class="contact-detail">
                            <i class="fas fa-phone"></i>
                            <span>+213 658 024 721</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <a href="#" class="logo">
                    <div class="logo-icon">K</div>
                    Khaled<span>.</span>
                </a>
                <ul class="footer-links">
                    <li><a href="#home">Home</a></li>
                    <li><a href="#about">About</a></li>
                    <li><a href="#services">Services</a></li>
                    <li><a href="#projects">Projects</a></li>
                    <li><a href="#contact">Contact</a></li>
                </ul>
                <div class="social-share">
                    <a href="https://www.facebook.com/khaled.naser.628138/" class="share-btn" target="_blank">
                        <i class="fab fa-facebook-f"></i>
                    </a>
                    <a href="#" class="share-btn">
                        <i class="fab fa-twitter"></i>
                    </a>
                    <a href="#" class="share-btn">
                        <i class="fab fa-linkedin-in"></i>
                    </a>
                    <a href="https://wa.me/213658024721" class="share-btn" target="_blank">
                        <i class="fab fa-whatsapp"></i>
                    </a>
                </div>
            </div>
            <div class="copyright">
                <p>&copy; 2024 Khaled Nassir. All Rights Reserved. | Full Stack Developer & AI Enthusiast</p>
            </div>
        </div>
    </footer>

    <!-- Back to Top Button -->
    <button class="back-to-top" id="backToTop">
        <i class="fas fa-chevron-up"></i>
    </button>

    <!-- AI Chat Widget -->
    <button class="chat-toggle" id="chatToggle">
        <i class="fas fa-robot"></i>
    </button>

    <div class="chat-widget" id="chatWidget">
        <div class="chat-header">
            <h3><i class="fas fa-robot"></i> AI Assistant</h3>
            <button class="close-chat" id="closeChat">×</button>
        </div>
        <div class="chat-messages" id="chatMessages">
            <div class="message bot">
                Hello! I'm Khaled's AI assistant. How can I help you today?
            </div>
        </div>
        <div class="chat-input">
            <input type="text" id="chatInput" placeholder="Type your message...">
            <button id="sendMessage"><i class="fas fa-paper-plane"></i></button>
        </div>
    </div>

    <script>
        // Main content ID for skip link
        document.getElementById('main-content');

        // Data Stream Background
        function createDataStream() {
            const dataStream = document.getElementById('dataStream');
            const symbols = ['▲', '▼', '●', '■', '◆', '★', '⧫', '⬤', '⬥'];
            
            for (let i = 0; i < 50; i++) {
                const dataItem = document.createElement('div');
                dataItem.classList.add('data-item');
                
                // Randomly assign up or down class
                if (Math.random() > 0.5) {
                    dataItem.classList.add('data-up');
                } else {
                    dataItem.classList.add('data-down');
                }
                
                // Random symbol
                dataItem.textContent = symbols[Math.floor(Math.random() * symbols.length)];
                
                // Random position and animation delay
                dataItem.style.left = `${Math.random() * 100}%`;
                dataItem.style.fontSize = `${Math.random() * 20 + 10}px`;
                dataItem.style.animationDelay = `${Math.random() * 20}s`;
                
                dataStream.appendChild(dataItem);
            }
        }

        // Particle Background
        function createParticles() {
            const particles = document.getElementById('particles');
            
            for (let i = 0; i < 30; i++) {
                const particle = document.createElement('div');
                particle.classList.add('particle');
                
                // Random size
                const size = Math.random() * 10 + 5;
                particle.style.width = `${size}px`;
                particle.style.height = `${size}px`;
                
                // Random position
                particle.style.left = `${Math.random() * 100}%`;
                particle.style.top = `${Math.random() * 100}%`;
                
                // Random animation delay and duration
                particle.style.animationDelay = `${Math.random() * 20}s`;
                particle.style.animationDuration = `${Math.random() * 10 + 10}s`;
                
                particles.appendChild(particle);
            }
        }

        // Custom Cursor
        function initCustomCursor() {
            const cursor = document.getElementById('cursorFollower');
            
            document.addEventListener('mousemove', (e) => {
                cursor.style.left = e.clientX + 'px';
                cursor.style.top = e.clientY + 'px';
            });
            
            // Add hover effects
            const hoverElements = document.querySelectorAll('a, button, .project-card, .service-card');
            hoverElements.forEach(el => {
                el.addEventListener('mouseenter', () => {
                    cursor.style.transform = 'scale(1.5)';
                    cursor.style.background = 'var(--accent)';
                });
                el.addEventListener('mouseleave', () => {
                    cursor.style.transform = 'scale(1)';
                    cursor.style.background = 'var(--primary)';
                });
            });
        }

        // Header scroll effect
        window.addEventListener('scroll', function() {
            const header = document.getElementById('header');
            if (window.scrollY > 50) {
                header.classList.add('scrolled');
            } else {
                header.classList.remove('scrolled');
            }
            
            // Show/hide back to top button
            const backToTop = document.getElementById('backToTop');
            if (window.scrollY > 500) {
                backToTop.style.display = 'block';
            } else {
                backToTop.style.display = 'none';
            }
        });

        // Mobile menu toggle
        const hamburger = document.querySelector('.hamburger');
        const navLinks = document.querySelector('.nav-links');

        hamburger.addEventListener('click', function() {
            hamburger.classList.toggle('active');
            navLinks.classList.toggle('active');
        });

        // Smooth scrolling for navigation links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                
                const targetId = this.getAttribute('href');
                if(targetId === '#') return;
                
                const targetElement = document.querySelector(targetId);
                if(targetElement) {
                    window.scrollTo({
                        top: targetElement.offsetTop - 80,
                        behavior: 'smooth'
                    });
                    
                    // Close mobile menu if open
                    hamburger.classList.remove('active');
                    navLinks.classList.remove('active');
                }
            });
        });

        // Back to top functionality
        document.getElementById('backToTop').addEventListener('click', () => {
            window.scrollTo({ top: 0, behavior: 'smooth' });
        });

        // Theme toggle
        const themeToggle = document.getElementById('themeToggle');
        const themeIcon = themeToggle.querySelector('i');

        themeToggle.addEventListener('click', function() {
            if (document.body.getAttribute('data-theme') === 'light') {
                document.body.removeAttribute('data-theme');
                themeIcon.classList.remove('fa-sun');
                themeIcon.classList.add('fa-moon');
                localStorage.setItem('theme', 'dark');
            } else {
                document.body.setAttribute('data-theme', 'light');
                themeIcon.classList.remove('fa-moon');
                themeIcon.classList.add('fa-sun');
                localStorage.setItem('theme', 'light');
            }
        });

        // Load saved theme
        const savedTheme = localStorage.getItem('theme');
        if (savedTheme === 'light') {
            document.body.setAttribute('data-theme', 'light');
            themeIcon.classList.remove('fa-moon');
            themeIcon.classList.add('fa-sun');
        }

        // Language toggle
        const langButtons = document.querySelectorAll('.lang-btn');
        langButtons.forEach(btn => {
            btn.addEventListener('click', function() {
                langButtons.forEach(b => b.classList.remove('active'));
                this.classList.add('active');
                
                // Show language change message
                const language = this.textContent;
                showNotification(`Language changed to ${language === 'EN' ? 'English' : 'French'}`);
            });
        });

        // Skills animation
        const skillProgresses = document.querySelectorAll('.skill-progress');
        const observerOptions = {
            threshold: 0.5,
            rootMargin: '0px 0px -100px 0px'
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    const width = entry.target.getAttribute('data-width');
                    entry.target.style.width = width;
                    observer.unobserve(entry.target);
                }
            });
        }, observerOptions);

        skillProgresses.forEach(progress => {
            observer.observe(progress);
        });

        // Scroll-triggered animations
        const fadeElements = document.querySelectorAll('.fade-in');
        const fadeObserver = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('visible');
                }
            });
        }, observerOptions);

        fadeElements.forEach(element => {
            fadeObserver.observe(element);
        });

        // Project filtering
        const filterButtons = document.querySelectorAll('.filter-btn');
        const projectCards = document.querySelectorAll('.project-card');

        filterButtons.forEach(button => {
            button.addEventListener('click', () => {
                // Remove active class from all buttons
                filterButtons.forEach(btn => btn.classList.remove('active'));
                // Add active class to clicked button
                button.classList.add('active');
                
                const filterValue = button.getAttribute('data-filter');
                
                projectCards.forEach(card => {
                    if (filterValue === 'all' || card.getAttribute('data-category').includes(filterValue)) {
                        card.style.display = 'block';
                        setTimeout(() => {
                            card.style.opacity = '1';
                            card.style.transform = 'translateY(0)';
                        }, 100);
                    } else {
                        card.style.opacity = '0';
                        card.style.transform = 'translateY(20px)';
                        setTimeout(() => {
                            card.style.display = 'none';
                        }, 300);
                    }
                });
            });
        });

        // Animated stats counter
        function animateStats() {
            const statNumbers = document.querySelectorAll('.stat-number');
            
            statNumbers.forEach(stat => {
                const target = parseInt(stat.getAttribute('data-target'));
                const duration = 2000; // 2 seconds
                const step = target / (duration / 16); // 60fps
                let current = 0;
                
                const timer = setInterval(() => {
                    current += step;
                    if (current >= target) {
                        current = target;
                        clearInterval(timer);
                    }
                    stat.textContent = Math.floor(current);
                }, 16);
            });
        }

        // Observe stats section for animation
        const statsObserver = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    animateStats();
                    statsObserver.unobserve(entry.target);
                }
            });
        }, observerOptions);

        const statsSection = document.getElementById('stats');
        if (statsSection) {
            statsObserver.observe(statsSection);
        }

        // Testimonials slider
        const testimonialDots = document.querySelectorAll('.testimonial-dot');
        let currentTestimonial = 0;
        
        testimonialDots.forEach((dot, index) => {
            dot.addEventListener('click', () => {
                testimonialDots.forEach(d => d.classList.remove('active'));
                dot.classList.add('active');
                currentTestimonial = index;
                
                // In a real implementation, you would update the testimonial content here
                updateTestimonial(index);
            });
        });

        // Auto-rotate testimonials
        setInterval(() => {
            currentTestimonial = (currentTestimonial + 1) % testimonialDots.length;
            testimonialDots.forEach((d, i) => {
                d.classList.toggle('active', i === currentTestimonial);
            });
            updateTestimonial(currentTestimonial);
        }, 5000);

        function updateTestimonial(index) {
            // This would update the testimonial content in a real implementation
            console.log(`Showing testimonial ${index + 1}`);
        }

        // Contact form submission with automation
        const contactForm = document.getElementById('contactForm');
        contactForm.addEventListener('submit', async function(e) {
            e.preventDefault();
            
            // Form validation
            const name = document.getElementById('name').value;
            const email = document.getElementById('email').value;
            const message = document.getElementById('message').value;
            
            if (!name || !email || !message) {
                showNotification('Please fill in all fields', 'error');
                return;
            }
            
            // Simulate form submission
            const submitBtn = this.querySelector('button[type="submit"]');
            const originalText = submitBtn.innerHTML;
            
            submitBtn.innerHTML = '<i class="fas fa-spinner loading"></i> Sending...';
            submitBtn.disabled = true;
            
            // Simulate API call
            setTimeout(() => {
                showNotification('Message sent successfully! I will reply within 24 hours.');
                contactForm.reset();
                submitBtn.innerHTML = originalText;
                submitBtn.disabled = false;
                
                // Auto-open WhatsApp with pre-filled message
                const whatsappMessage = `Hi Khaled, I just contacted you through your website. My name is ${name}. Can we discuss my project?`;
                const encodedMessage = encodeURIComponent(whatsappMessage);
                window.open(`https://wa.me/213658024721?text=${encodedMessage}`, '_blank');
            }, 2000);
        });

        // Copy email to clipboard
        const copyEmailBtn = document.querySelector('.copy-email');
        copyEmailBtn.addEventListener('click', function() {
            const email = 'khaled.nassir@example.com';
            navigator.clipboard.writeText(email).then(() => {
                const originalIcon = this.innerHTML;
                this.innerHTML = '<i class="fas fa-check"></i>';
                showNotification('Email copied to clipboard!');
                setTimeout(() => {
                    this.innerHTML = originalIcon;
                }, 2000);
            });
        });

        // Quick question buttons
        const questionButtons = document.querySelectorAll('.question-btn');
        questionButtons.forEach(btn => {
            btn.addEventListener('click', function() {
                const question = this.getAttribute('data-question');
                const whatsappMessage = `Hi Khaled, I have a question: ${question}`;
                const encodedMessage = encodeURIComponent(whatsappMessage);
                window.open(`https://wa.me/213658024721?text=${encodedMessage}`, '_blank');
            });
        });

        // WhatsApp automation
        const whatsappBtn = document.getElementById('whatsappBtn');
        const whatsappLink = document.getElementById('whatsappLink');
        
        function openWhatsAppWithMessage(message = '') {
            const defaultMessage = message || "Hi Khaled, I'm interested in your services. Can we discuss?";
            const encodedMessage = encodeURIComponent(defaultMessage);
            window.open(`https://wa.me/213658024721?text=${encodedMessage}`, '_blank');
        }
        
        whatsappBtn.addEventListener('click', (e) => {
            e.preventDefault();
            openWhatsAppWithMessage();
        });
        
        whatsappLink.addEventListener('click', (e) => {
            e.preventDefault();
            openWhatsAppWithMessage();
        });

        // AI Chat Widget
        const chatToggle = document.getElementById('chatToggle');
        const chatWidget = document.getElementById('chatWidget');
        const closeChat = document.getElementById('closeChat');
        const chatInput = document.getElementById('chatInput');
        const sendMessage = document.getElementById('sendMessage');
        const chatMessages = document.getElementById('chatMessages');

        chatToggle.addEventListener('click', function() {
            chatWidget.classList.add('active');
        });

        closeChat.addEventListener('click', function() {
            chatWidget.classList.remove('active');
        });

        function addMessage(text, isUser = false) {
            const messageDiv = document.createElement('div');
            messageDiv.classList.add('message');
            messageDiv.classList.add(isUser ? 'user' : 'bot');
            messageDiv.textContent = text;
            chatMessages.appendChild(messageDiv);
            chatMessages.scrollTop = chatMessages.scrollHeight;
        }

        function getBotResponse(message) {
            const responses = {
                'hello': "Hello! I'm Khaled's AI assistant. How can I help you today?",
                'hi': "Hi there! How can I assist you with Khaled's services?",
                'services': "Khaled offers web development, data visualization, and AI integration services. Would you like details on any specific service?",
                'price': "Project pricing starts at $500 for basic websites. Would you like to discuss your specific project requirements?",
                'contact': "You can contact Khaled directly via WhatsApp at +213 658 024 721 or through the contact form on this site.",
                'availability': "Khaled is currently available for new projects. The typical timeline is 2-4 weeks depending on project complexity.",
                'default': "I'm Khaled's AI assistant. You can ask me about services, pricing, availability, or how to contact him directly."
            };
            
            const lowerMessage = message.toLowerCase();
            
            if (lowerMessage.includes('service') || lowerMessage.includes('what do you offer')) {
                return responses['services'];
            } else if (lowerMessage.includes('price') || lowerMessage.includes('cost') || lowerMessage.includes('how much')) {
                return responses['price'];
            } else if (lowerMessage.includes('contact') || lowerMessage.includes('phone') || lowerMessage.includes('email')) {
                return responses['contact'];
            } else if (lowerMessage.includes('available') || lowerMessage.includes('timeline') || lowerMessage.includes('when')) {
                return responses['availability'];
            } else if (lowerMessage.includes('hello') || lowerMessage.includes('hi')) {
                return responses['hello'];
            } else {
                return responses['default'];
            }
        }

        sendMessage.addEventListener('click', function() {
            const message = chatInput.value.trim();
            if (message) {
                addMessage(message, true);
                chatInput.value = '';
                
                setTimeout(() => {
                    addMessage(getBotResponse(message));
                }, 1000);
            }
        });

        chatInput.addEventListener('keypress', function(e) {
            if (e.key === 'Enter') {
                sendMessage.click();
            }
        });

        // Auto-open chat after 10 seconds
        setTimeout(() => {
            if (!chatWidget.classList.contains('active')) {
                addMessage("Hi! I'm Khaled's AI assistant. I can help answer questions about services, pricing, and availability. How can I help you?");
                chatWidget.classList.add('active');
            }
        }, 10000);

        // Social sharing
        const shareButtons = document.querySelectorAll('.share-btn');
        shareButtons.forEach(btn => {
            btn.addEventListener('click', function(e) {
                e.preventDefault();
                const platform = this.querySelector('i').classList[1];
                let shareUrl = '';
                
                switch(platform) {
                    case 'fa-facebook-f':
                        shareUrl = `https://www.facebook.com/sharer/sharer.php?u=${encodeURIComponent(window.location.href)}`;
                        break;
                    case 'fa-twitter':
                        shareUrl = `https://twitter.com/intent/tweet?url=${encodeURIComponent(window.location.href)}&text=${encodeURIComponent("Check out Khaled Nassir's amazing portfolio!")}`;
                        break;
                    case 'fa-linkedin-in':
                        shareUrl = `https://www.linkedin.com/sharing/share-offsite/?url=${encodeURIComponent(window.location.href)}`;
                        break;
                    case 'fa-whatsapp':
                        shareUrl = `https://wa.me/?text=${encodeURIComponent("Check out Khaled Nassir's portfolio: " + window.location.href)}`;
                        break;
                }
                
                if (shareUrl) {
                    window.open(shareUrl, '_blank', 'width=600,height=400');
                }
            });
        });

        // Notification system
        function showNotification(message, type = 'success') {
            // Create notification element
            const notification = document.createElement('div');
            notification.style.cssText = `
                position: fixed;
                top: 100px;
                right: 20px;
                background: ${type === 'error' ? 'var(--danger)' : 'var(--success)'};
                color: white;
                padding: 15px 20px;
                border-radius: var(--border-radius);
                box-shadow: var(--shadow);
                z-index: 10000;
                transform: translateX(100%);
                transition: transform 0.3s ease;
                max-width: 300px;
            `;
            notification.textContent = message;
            
            document.body.appendChild(notification);
            
            // Animate in
            setTimeout(() => {
                notification.style.transform = 'translateX(0)';
            }, 100);
            
            // Remove after 5 seconds
            setTimeout(() => {
                notification.style.transform = 'translateX(100%)';
                setTimeout(() => {
                    document.body.removeChild(notification);
                }, 300);
            }, 5000);
        }

        // Keyboard navigation
        document.addEventListener('keydown', function(e) {
            // Skip to main content with Tab key
            if (e.key === 'Tab') {
                document.querySelector('.skip-link').style.display = 'block';
            }
            
            // Close modals with Escape key
            if (e.key === 'Escape') {
                chatWidget.classList.remove('active');
                hamburger.classList.remove('active');
                navLinks.classList.remove('active');
            }
        });

        // Micro-interactions for buttons
        const buttons = document.querySelectorAll('.btn, .social-link, .share-btn, .question-btn, .filter-btn');
        buttons.forEach(button => {
            button.addEventListener('mousedown', function() {
                this.style.transform = 'scale(0.95)';
            });
            
            button.addEventListener('mouseup', function() {
                this.style.transform = '';
            });
            
            button.addEventListener('mouseleave', function() {
                this.style.transform = '';
            });
        });

        // Visitor counter (local storage)
        function updateVisitorCount() {
            let count = localStorage.getItem('visitorCount') || 0;
            count = parseInt(count) + 1;
            localStorage.setItem('visitorCount', count);
            console.log(`Visitor count: ${count}`);
        }

        // Online status detection
        window.addEventListener('online', () => {
            showNotification('You are back online!');
        });

        window.addEventListener('offline', () => {
            showNotification('You are currently offline', 'error');
        });

        // Initialize everything when page loads
        window.addEventListener('DOMContentLoaded', () => {
            createDataStream();
            createParticles();
            initCustomCursor();
            updateVisitorCount();
            showNotification('Welcome to my portfolio! Feel free to explore.');
        });
    </script>
</body>
</html>
