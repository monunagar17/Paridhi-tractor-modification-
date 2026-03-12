<think>
The user wants a modern, responsive website for a tractor modification shop called "Paridhi Tractor Modification".
The design needs to be bold, rural, and mechanical, using a color palette of Black, Red, and Metallic Silver.
I need to structure the HTML to include all the requested sections: Home, Products, Gallery, Services, About, and Contact.
I will use CSS for styling, focusing on the specific color scheme and "bold" typography.
I will include placeholders for images and icons (using FontAwesome for icons).
I need to ensure the layout is mobile-friendly (responsive).
I will add the specific "Extra Features" like the WhatsApp button and Instagram section.

Plan:
1.  **HTML Structure:** Create a single-page scrolling layout (or multi-page structure simulated in one file for ease of copy-pasting) with semantic tags (header, nav, sections, footer).
2.  **CSS Styling:**
    *   Define CSS variables for the color palette (Black: #1a1a1a, Red: #d32f2f, Silver: #c0c0c0).
    *   Use a bold, industrial font (like 'Oswald' or 'Roboto Condensed') from Google Fonts.
    *   Implement a sticky navigation bar.
    *   Style the Hero section with a dark overlay and bold text.
    *   Create a grid layout for products and gallery.
    *   Style the "Order Now" WhatsApp button to be prominent.
3.  **JavaScript:** Add simple functionality for the mobile menu toggle and smooth scrolling.
4.  **Content:** Fill in the text based on the prompt's business description and product list.

Let's write the code.

</think>Here is a complete, single-file solution containing the HTML, CSS, and basic JavaScript to create the **Paridhi Tractor Modification** website.

You can save this code as an `.html` file (e.g., `index.html`) and open it in any web browser.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Paridhi Tractor Modification | Power Your Style</title>
    <!-- Google Fonts for Bold, Mechanical Look -->
    <link href="https://fonts.googleapis.com/css2?family=Oswald:wght@400;700&family=Roboto:wght@400;700&display=swap" rel="stylesheet">
    <!-- Font Awesome for Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    
    <style>
        /* --- CSS VARIABLES & RESET --- */
        :root {
            --primary-red: #D32F2F;
            --dark-black: #121212;
            --metallic-silver: #C0C0C0;
            --light-grey: #f4f4f4;
            --text-color: #ffffff;
            --font-heading: 'Oswald', sans-serif;
            --font-body: 'Roboto', sans-serif;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: var(--font-body);
            background-color: var(--dark-black);
            color: var(--text-color);
            line-height: 1.6;
            overflow-x: hidden;
        }

        a { text-decoration: none; color: inherit; }
        ul { list-style: none; }

        /* --- TYPOGRAPHY --- */
        h1, h2, h3, h4 {
            font-family: var(--font-heading);
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .section-title {
            text-align: center;
            font-size: 2.5rem;
            margin-bottom: 3rem;
            color: var(--primary-red);
            text-shadow: 2px 2px 4px rgba(0,0,0,0.8);
            position: relative;
            display: inline-block;
            left: 50%;
            transform: translateX(-50%);
        }

        .section-title::after {
            content: '';
            display: block;
            width: 60%;
            height: 4px;
            background: var(--metallic-silver);
            margin: 10px auto 0;
        }

        /* --- NAVIGATION --- */
        header {
            background-color: rgba(0, 0, 0, 0.95);
            padding: 1rem 5%;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            border-bottom: 3px solid var(--primary-red);
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 1.8rem;
            font-weight: 700;
            color: var(--metallic-silver);
        }

        .logo span { color: var(--primary-red); }

        nav ul {
            display: flex;
            gap: 20px;
        }

        nav a {
            font-family: var(--font-heading);
            font-size: 1.1rem;
            transition: color 0.3s;
        }

        nav a:hover { color: var(--primary-red); }

        .mobile-menu-btn {
            display: none;
            font-size: 1.5rem;
            color: var(--metallic-silver);
            cursor: pointer;
        }

        /* --- HERO SECTION --- */
        .hero {
            height: 100vh;
            background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.8)), url('https://images.unsplash.com/photo-1595246140625-573b715d11dc?ixlib=rb-1.2.1&auto=format&fit=crop&w=1950&q=80'); /* Placeholder Image */
            background-size: cover;
            background-position: center;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 0 20px;
            margin-top: 60px;
        }

        .hero h1 {
            font-size: 4rem;
            margin-bottom: 1rem;
            text-shadow: 3px 3px 0px var(--primary-red);
        }

        .hero p {
            font-size: 1.5rem;
            color: var(--metallic-silver);
            margin-bottom: 2rem;
            max-width: 600px;
        }

        .cta-btn {
            background-color: var(--primary-red);
            color: white;
            padding: 15px 30px;
            font-family: var(--font-heading);
            font-size: 1.2rem;
            border: 2px solid var(--primary-red);
            transition: all 0.3s;
            text-transform: uppercase;
        }

        .cta-btn:hover {
            background-color: transparent;
            color: var(--primary-red);
        }

        /* --- ABOUT SECTION --- */
        .about {
            padding: 5rem 10%;
            background-color: #1a1a1a;
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            gap: 2rem;
        }

        .about-text { flex: 1; min-width: 300px; }
        .about-text h3 { color: var(--metallic-silver); margin-bottom: 1rem; font-size: 2rem; }
        .about-text p { margin-bottom: 1rem; color: #ccc; }
        
        .about-stats {
            display: flex;
            gap: 20px;
            margin-top: 20px;
        }
        .stat-box {
            background: #222;
            padding: 15px;
            border-left: 4px solid var(--primary-red);
        }
        .stat-box h4 { font-size: 1.5rem; color: var(--primary-red); }

        /* --- PRODUCTS SECTION --- */
        .products {
            padding: 5rem 5%;
            background-color: var(--dark-black);
        }

        .product-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
        }

        .product-card {
            background: #1e1e1e;
            border: 1px solid #333;
            transition: transform 0.3s, border-color 0.3s;
            position: relative;
            overflow: hidden;
        }

        .product-card:hover {
            transform: translateY(-5px);
            border-color: var(--primary-red);
        }

        .product-img {
            height: 200px;
            background-color: #333;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #555;
            font-size: 3rem;
        }
        
        /* Placeholder styling for images */
        .product-img i { font-size: 4rem; }

        .product-info {
            padding: 1.5rem;
            text-align: center;
        }

        .product-info h3 {
            color: var(--metallic-silver);
            margin-bottom: 0.5rem;
        }

        .product-info p {
            font-size: 0.9rem;
            color: #aaa;
        }

        /* --- GALLERY SECTION --- */
        .gallery {
            padding: 5rem 5%;
            background-color: #151515;
        }

        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 15px;
        }

        .gallery-item {
            height: 250px;
            background-color: #333;
            position: relative;
            overflow: hidden;
            border: 2px solid #333;
        }

        .gallery-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s;
        }

        .gallery-item:hover img { transform: scale(1.1); }

        .gallery-overlay {
            position: absolute;
            bottom: 0;
            left: 0;
            width: 100%;
            background: rgba(211, 47, 47, 0.8);
            padding: 10px;
            transform: translateY(100%);
            transition: transform 0.3s;
        }

        .gallery-item:hover .gallery-overlay { transform: translateY(0); }

        /* --- SERVICES SECTION --- */
        .services {
            padding: 5rem 5%;
            background: linear-gradient(rgba(0,0,0,0.8), rgba(0,0,0,0.8)), url('https://images.unsplash.com/photo-1530267981375-f0de93cdf5b8?ixlib=rb-1.2.1&auto=format&fit=crop&w=1950&q=80');
            background-attachment: fixed;
            background-size: cover;
        }

        .service-container {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 2rem;
        }

        .service-card {
            background: rgba(0,0,0,0.8);
            border: 2px solid var(--metallic-silver);
            padding: 2rem;
            width: 300px;
            text-align: center;
        }

        .service-card i {
            font-size: 3rem;
            color: var(--primary-red);
            margin-bottom: 1rem;
        }

        /* --- TESTIMONIALS --- */
        .testimonials {
            padding: 4rem 10%;
            background-color: var(--dark-black);
            text-align: center;
        }

        .testimonial-box {
            background: #222;
            padding: 2rem;
            margin: 1rem auto;
            max-width: 800px;
            border-radius: 5px;
            border-top: 3px solid var(--primary-red);
        }

        .testimonial-text { font-style: italic; font-size: 1.1rem; margin-bottom: 1rem; }
        .testimonial-author { color: var(--metallic-silver); font-weight: bold; }

        /* --- CONTACT SECTION --- */
        .contact {
            padding: 5rem 5%;
            background-color: #1a1a1a;
        }

        .contact-container {
            display: flex;
            flex-wrap: wrap;
            gap: 3rem;
        }

        .contact-info, .contact-form { flex: 1; min-width: 300px; }

        .contact-item {
            display: flex;
            align-items: center;
            margin-bottom: 1.5rem;
            font-size: 1.1rem;
        }

        .contact-item i {
            width: 40px;
            height: 40px;
            background: var(--primary-red);
            color: white;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 50%;
            margin-right: 15px;
        }

        .form-group { margin-bottom: 1rem; }
        
        input, textarea {
            width: 100%;
            padding: 12px;
            background: #333;
            border: 1px solid #444;
            color: white;
            font-family: var(--font-body);
        }

        input:focus, textarea:focus {
            outline: none;
            border-color: var(--primary-red);
        }

        /* --- FOOTER --- */
        footer {
            background-color: black;
            padding: 2rem 5%;
            text-align: center;
            border-top: 3px solid var(--primary-red);
        }

        .social-icons { margin-bottom: 1rem; }
        .social-icons a {
            color: var(--metallic-silver);
            font-size: 1.5rem;
            margin: 0 10px;
            transition: color 0.3s;
        }
        .social-icons a:hover { color: var(--primary-red); }

        /* --- WHATSAPP FLOATING BUTTON --- */
        .whatsapp-float {
            position: fixed;
            width: 60px;
            height: 60px;
            bottom: 40px;
            right: 40px;
            background-color: #25d366;
            color: #FFF;
            border-radius: 50px;
            text-align: center;
            font-size: 30px;
            box-shadow: 2px 2px 3px #999;
            z-index: 100;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: transform 0.3s;
        }

        .whatsapp-float:hover { transform: scale(1.1); }

        /* --- RESPONSIVE --- */
        @media (max-width: 768px) {
            .hero h1 { font-size: 2.5rem; }
            .mobile-menu-btn { display: block; }
            
            nav ul {
                display: none;
                flex-direction: column;
                position: absolute;
                top: 70px;
                left: 0;
                width: 100%;
                background: #111;
                text-align: center;
                padding: 20px 0;
            }

            nav ul.active { display: flex; }
            
            .section-title { font-size: 2rem; }
        }
    </style>
</head>
<body>

    <!-- Header -->
    <header>
        <div class="logo">PARIDHI <span>MODIFICATION</span></div>
        <div class="mobile-menu-btn" onclick="toggleMenu()">
            <i class="fas fa-bars"></i>
        </div>
        <nav>
            <ul id="nav-list">
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#products">Products</a></li>
                <li><a href="#gallery">Gallery</a></li>
                <li><a href="#services">Services</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>

    <!-- Hero Section -->
    
