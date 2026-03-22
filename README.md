# AAA<!DOCTYPE html>
<html>
<head>
    <title>Delicious Bites</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <h1>🍴 Delicious Bites</h1>
    <nav>
        <a href="#home">Home</a>
        <a href="#menu">Menu</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<section id="home">
    <h2>Welcome to Our Restaurant</h2>
    <p>Fresh food, great taste 😋</p>
</section>

<section id="menu">
    <h2>Our Menu</h2>

    <div class="item">
        <img src="https://source.unsplash.com/300x200/?pizza">
        <h3>Pizza</h3>
        <p>₹199</p>
    </div>

    <div class="item">
        <img src="https://source.unsplash.com/300x200/?burger">
        <h3>Burger</h3>
        <p>₹149</p>
    </div>

    <div class="item">
        <img src="https://source.unsplash.com/300x200/?pasta">
        <h3>Pasta</h3>
        <p>₹179</p>
    </div>

</section>

<section id="contact">
    <h2>Contact Us</h2>
    <button onclick="orderNow()">Order Now</button>
</section>

<script src="script.js"></script>
</body>
</html>
body {
    margin: 0;
    font-family: Arial;
    background: linear-gradient(to right, #ff9966, #ff5e62);
    color: white;
    text-align: center;
}

header {
    background: black;
    padding: 15px;
}

nav a {
    color: yellow;
    margin: 10px;
    text-decoration: none;
    font-weight: bold;
}

section {
    padding: 40px;
}

.item {
    display: inline-block;
    margin: 20px;
    background: white;
    color: black;
    padding: 10px;
    border-radius: 10px;
}

.item img {
    width: 200px;
    height: 150px;
    border-radius: 10px;
}

button {
    padding: 10px 20px;
    background: yellow;
    border: none;
    font-size: 18px;
    cursor: pointer;
}
function orderNow() {
    alert("Thank you! Your order is placed 🍕");
}
