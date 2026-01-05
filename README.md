# bismillah-broilers
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bismillah Broilers | Uganda's Premium Poultry Supply</title>
    <style>
        /* Modern Design Variables */
        :root {
            --primary: #1b4332; /* Deep Islamic Green */
            --accent: #d4a373;  /* Gold/Sand Accent */
            --light: #f8f9fa;
            --dark: #212529;
            --white: #ffffff;
        }

        * { box-sizing: border-box; }
        body {
            font-family: 'Poppins', sans-serif;
            margin: 0;
            padding: 0;
            background-color: var(--light);
            color: var(--dark);
            scroll-behavior: smooth;
        }

        /* Navigation */
        nav {
            background: var(--white);
            padding: 20px 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }
        nav .logo { font-size: 1.5rem; font-weight: bold; color: var(--primary); }
        nav .nav-links a { text-decoration: none; color: var(--dark); margin-left: 20px; font-weight: 500; }

        /* Hero Section (Broad & Long) */
        .hero {
            background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.6)), 
                        url('https://images.unsplash.com/photo-1516467508483-a7212febe31a?auto=format&fit=crop&q=80&w=2000');
            background-size: cover;
            background-position: center;
            height: 80vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            color: white;
            text-align: center;
            padding: 0 20px;
        }
        .hero h1 { font-size: 4rem; margin: 0; letter-spacing: 2px; }
        .hero p { font-size: 1.5rem; margin: 20px 0; max-width: 800px; }

        /* About Section */
        .section { padding: 80px 10%; text-align: center; }
        .about-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 50px; align-items: center; text-align: left; }
        
        /* Pricing Cards (Broad Layout) */
        .pricing-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 25px;
            margin-top: 40px;
        }
        .price-card {
            background: var(--white);
            padding: 40px;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.05);
            transition: transform 0.3s;
            border-bottom: 5px solid var(--primary);
        }
        .price-card:hover { transform: translateY(-10px); }
        .price-card h3 { font-size: 2rem; color: var(--primary); }
        .price-card .cost { font-size: 2.5rem; font-weight: bold; margin: 15px 0; color: var(--dark); }

        /* Extensive Gallery */
        .gallery-wide {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 10px;
            padding: 20px;
            background: #fff;
        }
        .gallery-wide img {
            width: 100%;
            height: 300px;
            object-fit: cover;
            filter: grayscale(20%);
            transition: 0.4s;
        }
        .gallery-wide img:hover { filter: grayscale(0%); transform: scale(1.02); }

        /* Call to Action Section */
        .cta-section {
            background: var(--primary);
            color: white;
            padding: 60px 10%;
            text-align: center;
        }
        .btn-large {
            background: var(--accent);
            color: var(--primary);
            padding: 20px 50px;
            font-size: 1.5rem;
            text-decoration: none;
            border-radius: 50px;
            font-weight: bold;
            display: inline-block;
            margin-top: 20px;
        }

        /* Footer */
        footer {
            background: #111;
            color: #999;
            padding: 60px 10%;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 40px;
            text-align: left;
        }
        footer h4 { color: white; margin-bottom: 20px; }
        footer p { font-size: 0.9rem; line-height: 1.8; }

        /* Mobile Responsive */
        @media (max-width: 768px) {
            .hero h1 { font-size: 2.5rem; }
            .about-grid { grid-template-columns: 1fr; }
            .gallery-wide { grid-template-columns: repeat(2, 1fr); }
        }
    </style>
</head>
<body>

<nav>
    <div class="logo">BISMILLAH BROILERS</div>
    <div class="nav-links">
        <a href="#about">About</a>
        <a href="#prices">Prices</a>
        <a href="#gallery">Gallery</a>
        <a href="#contact">Contact</a>
    </div>
</nav>

<section class="hero">
    <h1>Quality Broilers for Your Family</h1>
    <p>We provide the healthiest, organic-fed broiler chickens in Uganda. Fresh from the farm to your kitchen.</p>
    <a href="tel:0703146471" class="btn-large">Order Now: 0703146471</a>
</section>

<section class="section" id="about">
    <div class="about-grid">
        <img src="https://images.unsplash.com/photo-1548550023-2bdb3c5beed7?auto=format&fit=crop&q=80&w=600" style="width:100%; border-radius:15px;" alt="Farm Image">
        <div>
            <h2 style="color: var(--primary); font-size: 2.5rem;">Why Choose Bismillah Broilers?</h2>
            <p>At Bismillah Broilers, we prioritize hygiene and quality. Our chickens are raised in a stress-free environment, ensuring the meat is tender, succulent, and highly nutritious.</p>
            <ul style="text-align: left; line-height: 2;">
                <li>✅ 100% Freshly Slaughtered or Live</li>
                <li>✅ Halal Certified Processing</li>
                <li>✅ Competitive Wholesale & Retail Prices</li>
                <li>✅ Reliable Delivery across Uganda</li>
            </ul>
        </div>
    </div>
</section>

<section class="section" id="prices" style="background: #ececec;">
    <h2 style="font-size: 2.5rem;">Our Transparent Pricing</h2>
    <p>Choose the size that fits your needs.</p>
    
    <div class="pricing-container">
        <div class="price-card">
            <h3>Large Size</h3>
            <p>Weight: 1.7 KG</p>
            <div class="cost">15,000 <span style="font-size: 1rem;">UGX</span></div>
            <p>Best for large family dinners and roasting.</p>
        </div>

        <div class="price-card">
            <h3>Medium Size</h3>
            <p>Weight: 1.4 KG</p>
            <div class="cost">14,000 <span style="font-size: 1rem;">UGX</span></div>
            <p>Perfect for stews and weekend BBQs.</p>
        </div>

        <div class="price-card">
            <h3>Standard Size</h3>
            <p>Weight: 1.3 KG</p>
            <div class="cost">13,000 <span style="font-size: 1rem;">UGX</span></div>
            <p>Ideal for quick meals and fried chicken.</p>
        </div>
    </div>
</section>

<section class="section" id="gallery">
    <h2 style="font-size: 2.5rem;">Our Broiler Gallery</h2>
    <p>Real photos from our farm and distribution center.</p>
</section>

<div class="gallery-wide">
    <img src="https://images.unsplash.com/photo-1604165092761-0570f7d636f3?auto=format&fit=crop&q=80&w=500" alt="Broiler 1">
    <img src="https://images.unsplash.com/photo-1594913785162-e678563359d9?auto=format&fit=crop&q=80&w=500" alt="Broiler 2">
    <img src="https://images.unsplash.com/photo-1516467508483-a7212febe31a?auto=format&fit=crop&q=80&w=500" alt="Broiler 3">
    <img src="https://images.unsplash.com/photo-1548550023-2bdb3c5beed7?auto=format&fit=crop&q=80&w=500" alt="Broiler 4">
    <img src="https://images.unsplash.com/photo-1589923188900-85dae523342b?auto=format&fit=crop&q=80&w=500" alt="Broiler 5">
    <img src="https://images.unsplash.com/photo-1598965402089-897ce52e8355?auto=format&fit=crop&q=80&w=500" alt="Broiler 6">
    <img src="https://images.unsplash.com/photo-1527759172729-623844f2ce62?auto=format&fit=crop&q=80&w=500" alt="Broiler 7">
    <img src="https://images.unsplash.com/photo-1518495973542-4542c06a5843?auto=format&fit=crop&q=80&w=500" alt="Broiler 8">
</div>

<section class="cta-section" id="contact">
    <h2>READY TO STOCK UP?</h2>
    <p>Join hundreds of satisfied customers. We deliver to homes, hotels, and restaurants.</p>
    <a href="tel:0703146471" class="btn-large">Call to Order: 0703146471</a>
    <p style="margin-top: 20px;">Or email us at: <a href="mailto:Mayanjakhuzaimah2@gmail.com" style="color: white;">Mayanjakhuzaimah2@gmail.com</a></p>
</section>

<footer>
    <div>
        <h4>BISMILLAH BROILERS</h4>
        <p>Your trusted partner in quality poultry in Uganda. We believe in transparency, quality, and fast service.</p>
    </div>
    <div>
        <h4>Quick Links</h4>
        <p><a href="#about">Our Story</a></p>
        <p><a href="#prices">Price Table</a></p>
        <p><a href="#gallery">Farm Photos</a></p>
    </div>
    <div>
        <h4>Contact Info</h4>
        <p>📍 Location: Kampala, Uganda</p>
        <p>📞 Phone: 0703146471</p>
        <p>📧 Email: Mayanjakhuzaimah2@gmail.com</p>
    </div>
</footer>

</body>
</html>
