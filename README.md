<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BlackCrowWear Store</title>
<link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap" rel="stylesheet">
<style>
* { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Roboto', sans-serif; }
body { background-color: #f5f5f5; color: #333; }
header { background-color: #111; color: white; padding: 20px; text-align: center; }
header h1 { font-size: 2.5em; margin-bottom: 10px; }
nav a { color: white; margin: 0 15px; text-decoration: none; font-weight: bold; }
nav a:hover { text-decoration: underline; }
.hero { display: flex; justify-content: center; align-items: center; padding: 80px 20px; background: url('https://images.unsplash.com/photo-1512436991641-6745cdb1723f') center/cover no-repeat; color: white; text-shadow: 2px 2px 6px rgba(0,0,0,0.6); }
.hero h2 { font-size: 3em; margin-bottom: 20px; }
.products { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 20px; padding: 50px 20px; }
.product { background: white; border-radius: 10px; overflow: hidden; box-shadow: 0 4px 8px rgba(0,0,0,0.1); transition: transform 0.2s; }
.product:hover { transform: translateY(-5px); }
.product img { width: 100%; height: 250px; object-fit: cover; }
.product-info { padding: 15px; }
.product-info h3 { margin-bottom: 10px; font-size: 1.2em; }
.product-info p { color: #666; font-size: 0.9em; margin-bottom: 10px; }
.product-info .price { font-weight: bold; margin-bottom: 10px; }
.product-info button { background-color: #111; color: white; border: none; padding: 10px 15px; cursor: pointer; border-radius: 5px; }
.product-info button:hover { background-color: #333; }
footer { text-align: center; padding: 30px 20px; background-color: #111; color: white; }
</style>
</head>
<body>

<header>
<h1>BlackCrowWear</h1>
<nav>
<a href="#products">Products</a>
<a href="#about">About</a>
<a href="#contact">Contact</a>
</nav>
</header>

<section class="hero">
<div>
<h2>Professional Designs for Every Surface</h2>
<p>T-Shirts, Mockups, Laptops & More – Crafted with 30 Years of Expertise</p>
</div>
</section>

<section id="products" class="products" ></section>

<section id="about" style="padding: 50px 20px; text-align:center;">
<h2>About BlackCrowWear</h2>
<p>With 30 years of experience, BlackCrowWear delivers professional and creative designs for t-shirts, mockups, laptops, and more. Our mission is to make your products look unique, stylish, and ready to impress.</p>
</section>

<section id="contact" style="padding:50px 20px; text-align:center;">
<h2>Contact Us</h2>
<p>Email: hello@blackcrowwear.com | Phone: +123 456 7890</p>
</section>

<footer>
&copy; 2026 BlackCrowWear. All rights reserved.
</footer>

<script>
// Array of products
const products = [
  {name: 'Custom T-Shirt', price: '$25', img:'https://images.unsplash.com/photo-1589927986089-35812386bb84'},
  {name: 'Laptop Mockup', price: '$40', img:'https://images.unsplash.com/photo-1616627564646-85d1fc780fef'},
  {name: 'Poster Design', price: '$15', img:'https://images.unsplash.com/photo-1606813902864-f4c6d02f4db9'},
];

const productContainer = document.querySelector('.products');

products.forEach(product => {
  const div = document.createElement('div');
  div.className = 'product';
  div.innerHTML = `
    <img src='${product.img}' alt='${product.name}'>
    <div class='product-info'>
      <h3>${product.name}</h3>
      <p class='price'>${product.price}</p>
      <button onclick="buy('${product.name}', '${product.price}')">Buy Now</button>
    </div>
  `;
  productContainer.appendChild(div);
});

function buy(name, price){
  alert(`You selected ${name} for ${price}. Checkout integration coming soon!`);
}
</script>

</body>
</html>
