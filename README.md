<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Analisa Jewelry Limited</title>
    <style>
        :root { --gold: #D4AF37; --dark: #1a1a1a; --light: #f9f9f9; }
        body { font-family: 'Times New Roman', serif; margin: 0; background: var(--light); color: var(--dark); scroll-behavior: smooth; }
        
        /* Nav & Cart Style */
        nav { background: white; padding: 1rem; text-align: center; border-bottom: 2px solid var(--gold); position: sticky; top: 0; z-index: 100; }
        .cart-status { background: var(--gold); color: white; padding: 5px 15px; border-radius: 20px; font-size: 0.8rem; margin-top: 10px; display: inline-block; }
        
        /* Layout */
        .hero { background: var(--dark); color: white; padding: 60px 20px; text-align: center; }
        .gallery { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 20px; padding: 40px 20px; max-width: 1100px; margin: auto; }
        .item-card { background: white; border: 1px solid #eee; text-align: center; padding: 20px; transition: 0.3s; }
        .item-card:hover { border-color: var(--gold); box-shadow: 0 5px 15px rgba(0,0,0,0.1); }
        .placeholder-img { background: #e0e0e0; height: 180px; display: flex; align-items: center; justify-content: center; margin-bottom: 15px; color: #888; font-style: italic; }

        /* Buttons & Forms */
        .btn { display: inline-block; background: var(--gold); color: white; padding: 12px 20px; text-decoration: none; text-transform: uppercase; font-size: 0.75rem; letter-spacing: 1px; border: none; cursor: pointer; margin-top: 10px; width: 100%; }
        .contact-section { background: #fff; padding: 40px 20px; max-width: 500px; margin: 40px auto; border: 1px solid var(--gold); }
        input, textarea { width: 100%; padding: 12px; margin: 8px 0; border: 1px solid #ccc; box-sizing: border-box; }
        footer { background: var(--dark); color: #888; text-align: center; padding: 30px; font-size: 0.8rem; }
    </style>
</head>
<body>

<nav>
    <div style="font-size: 1.8rem; letter-spacing: 3px; font-weight: bold;">ANALISA JEWELRY</div>
    <div id="cart-counter" class="cart-status">Your Collection: 0 items</div>
</nav>

<section class="hero">
    <h1>Timeless Elegance</h1>
    <p>Handcrafted Masterpieces for Analisa Jewelry Limited</p>
</section>

<div class="gallery">
    <div class="item-card">
        <div class="placeholder-img">Diamond Image</div>
        <h3 class="product-name">The Eternal Solitaire</h3>
        <p>18k White Gold</p>
        <button class="btn" onclick="addToCart('The Eternal Solitaire')">Add to Collection</button>
    </div>

    <div class="item-card">
        <div class="placeholder-img">Gold Link Image</div>
        <h3 class="product-name">Analisa Signature</h3>
        <p>24k Pure Gold</p>
        <button class="btn" onclick="addToCart('Analisa Signature')">Add to Collection</button>
    </div>

    <div class="item-card">
        <div class="placeholder-img">Sapphire Image</div>
        <h3 class="product-name">Midnight Earrings</h3>
        <p>Platinum & Sapphire</p>
        <button class="btn" onclick="addToCart('Midnight Earrings')">Add to Collection</button>
    </div>
</div>

<section class="contact-section" id="contact">
    <h2 style="text-align:center">Inquiry Form</h2>
    <form id="inquiryForm">
        <input type="text" placeholder="Your Name" required>
        <input type="email" placeholder="Your Email" required>
        <textarea id="cart-items-input" readonly placeholder="Selected items will appear here..." style="background: #f9f9f9;"></textarea>
        <button type="submit" class="btn">Send Inquiry</button>
    </form>
</section>

<footer>&copy; 2026 Analisa Jewelry Limited</footer>

<script>
    let cart = [];

    function addToCart(itemName) {
        cart.push(itemName);
        updateUI();
        // Visual feedback
        alert(itemName + " added to your collection!");
    }

    function updateUI() {
        // Update the counter in the nav
        document.getElementById('cart-counter').innerText = "Your Collection:
