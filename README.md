<!DOCTYPE html>
<html>
<head>
<title>Food Distributor Agency</title>

<style>
body{
font-family: Arial;
margin:0;
background:#f4f4f4;
}

/* Header */
header{
background:#ff5722;
color:white;
padding:15px;
text-align:center;
}

nav{
background:#333;
padding:10px;
text-align:center;
}

nav a{
color:white;
margin:15px;
text-decoration:none;
font-size:18px;
}

nav a:hover{
color:orange;
}

/* Section */
section{
padding:20px;
}

/* Products */
.product{
background:white;
padding:15px;
margin:15px;
border-radius:10px;
box-shadow:0 0 10px gray;
display:inline-block;
width:250px;
text-align:center;
}

button{
background:#ff5722;
color:white;
border:none;
padding:10px;
border-radius:5px;
cursor:pointer;
}

button:hover{
background:#e64a19;
}

/* Cart */
#cart{
background:white;
padding:20px;
border-radius:10px;
}

/* Footer */
footer{
background:#333;
color:white;
text-align:center;
padding:15px;
}
</style>
</head>

<body>

<header>
<h1>FreshBite Food Distributor</h1>
<p>Snacks | Cold Drinks | Beverages</p>
</header>

<nav>
<a href="#products">Products</a>
<a href="#cart">Order</a>
<a href="#about">About Us</a>
<a href="#contact">Contact</a>
</nav>

<!-- PRODUCTS -->
<section id="products">
<h2>Our Products</h2>

<div class="product">
<h3>Lays Chips</h3>
<p>Brand: Lays</p>
<p>Flavours: Classic, Cream & Onion</p>
<p>₹20</p>
<button onclick="addToCart('Lays Chips',20)">Add to Cart</button>
</div>

<div class="product">
<h3>Kurkure</h3>
<p>Brand: Kurkure</p>
<p>Flavours: Masala, Chilli Chatka</p>
<p>₹15</p>
<button onclick="addToCart('Kurkure',15)">Add to Cart</button>
</div>

<div class="product">
<h3>Coca Cola</h3>
<p>Brand: Coca Cola</p>
<p>Flavours: Original</p>
<p>₹40</p>
<button onclick="addToCart('Coca Cola',40)">Add to Cart</button>
</div>

<div class="product">
<h3>Pepsi</h3>
<p>Brand: Pepsi</p>
<p>Flavours: Regular, Diet</p>
<p>₹40</p>
<button onclick="addToCart('Pepsi',40)">Add to Cart</button>
</div>

<div class="product">
<h3>Frooti</h3>
<p>Brand: Parle</p>
<p>Flavour: Mango</p>
<p>₹30</p>
<button onclick="addToCart('Frooti',30)">Add to Cart</button>
</div>

</section>

<!-- CART + PAYMENT -->
<section id="cart">
<h2>Your Order</h2>
<ul id="cartItems"></ul>
<h3>Total: ₹ <span id="total">0</span></h3>

<h3>Online Payment (Demo)</h3>
<input type="text" placeholder="Enter
