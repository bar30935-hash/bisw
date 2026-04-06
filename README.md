<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Diamond DJ T-Shirts</title>

<style>
body {font-family: Arial; margin:0; background:#f5f5f5;}
header {background:#000; color:#fff; padding:15px; text-align:center;}
.container {padding:20px;}

.product {
  background:#fff;
  padding:15px;
  margin:10px;
  display:inline-block;
  width:220px;
  text-align:center;
  border-radius:10px;
  box-shadow:0 0 10px rgba(0,0,0,0.1);
}

.product img {
  width:100%;
  border-radius:10px;
}

button {
  background:#25D366;
  color:#fff;
  padding:10px;
  border:none;
  cursor:pointer;
  border-radius:5px;
}

.admin {
  background:#fff;
  padding:20px;
  margin-top:20px;
  border-radius:10px;
}

input {
  width:100%;
  padding:10px;
  margin:5px 0;
}
</style>
</head>

<body>

<header>
<h1>Diamond DJ T-Shirts 👕</h1>
<p>Order via WhatsApp</p>
</header>

<div class="container">

<!-- PRODUCTS -->
<div id="productList">

<div class="product">
<img src="https://via.placeholder.com/200">
<h3>Black T-Shirt</h3>
<p>₹299</p>
<button onclick="orderNow('Black T-Shirt',299)">Order</button>
</div>

<div class="product">
<img src="https://via.placeholder.com/200">
<h3>White T-Shirt</h3>
<p>₹249</p>
<button onclick="orderNow('White T-Shirt',249)">Order</button>
</div>

</div>

<!-- ADMIN PANEL -->
<div class="admin">
<h2>Add Product</h2>

<input type="text" id="name" placeholder="Product Name">
<input type="text" id="price" placeholder="Price">
<input type="text" id="image" placeholder="Image URL">

<button onclick="addProduct()">Add Product</button>
</div>

</div>

<script>
function orderNow(name, price){
  let phone = "91XXXXXXXXXX"; // YOUR NUMBER
  let msg = `I want to order ${name} - ₹${price}`;
  window.open(`https://wa.me/${phone}?text=${encodeURIComponent(msg)}`);
}

function addProduct(){
  let name = document.getElementById("name").value;
  let price = document.getElementById("price").value;
  let image = document.getElementById("image").value;

  let productHTML = `
  <div class="product">
    <img src="${image}">
    <h3>${name}</h3>
    <p>₹${price}</p>
    <button onclick="orderNow('${name}',${price})">Order</button>
  </div>
  `;

  document.getElementById("productList").innerHTML += productHTML;
}
</script>

</body>
</html>
