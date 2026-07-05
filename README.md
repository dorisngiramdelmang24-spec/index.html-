<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Squishy Dreams Shop</title>

<style>
body {
  font-family: Arial;
  background: #ffe6f2;
  margin: 0;
}

header {
  background: hotpink;
  color: white;
  padding: 15px;
  text-align: center;
  font-size: 24px;
}

.topbar {
  display: flex;
  justify-content: center;
  gap: 10px;
  padding: 10px;
}

input {
  padding: 8px;
  border-radius: 8px;
  border: none;
  width: 200px;
}

.container {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
}

.product {
  background: white;
  width: 200px;
  margin: 10px;
  border-radius: 12px;
  padding: 10px;
  text-align: center;
  box-shadow: 0 2px 8px rgba(0,0,0,0.2);
}

.product img {
  width: 100%;
  border-radius: 10px;
}

button {
  background: hotpink;
  color: white;
  border: none;
  padding: 8px;
  margin-top: 5px;
  border-radius: 8px;
  cursor: pointer;
}

.soldout {
  background: gray;
  cursor: not-allowed;
}

.cart {
  position: fixed;
  right: 10px;
  top: 80px;
  background: white;
  padding: 10px;
  width: 220px;
  border-radius: 10px;
  box-shadow: 0 0 10px rgba(0,0,0,0.3);
}

.checkout {
  position: fixed;
  right: 10px;
  bottom: 10px;
  background: hotpink;
  color: white;
  padding: 10px;
  border-radius: 10px;
  cursor: pointer;
}
</style>
</head>

<body>

<header>💗 Squishy Dreams Shop 💗</header>

<div class="topbar">
  🔎 <input type="text" id="search" placeholder="Search squishies..." onkeyup="searchItems()">
</div>

<div class="container" id="shop">

  <div class="product" data-name="pink bear squishy" data-price="3">
    <img src="https://i.imgur.com/8Km9tLL.png">
    <h3>Pink Bear Squishy</h3>
    <p>$3</p>
    <button onclick="addToCart('Pink Bear Squishy', 3)">Add to Cart</button>
    <button class="soldout" disabled>Sold Out</button>
  </div>

  <div class="product" data-name="ice cream squishy" data-price="4">
    <img src="https://i.imgur.com/5cX1Q9X.png">
    <h3>Ice Cream Squishy</h3>
    <p>$4</p>
    <button onclick="addToCart('Ice Cream Squishy', 4)">Add to Cart</button>
  </div>

  <div class="product" data-name="galaxy squishy" data-price="5">
    <img src="https://i.imgur.com/3XjKQZf.png">
    <h3>Galaxy Squishy</h3>
    <p>$5</p>
    <button onclick="addToCart('Galaxy Squishy', 5)">Add to Cart</button>
    <button class="soldout" disabled>Sold Out</button>
  </div>

</div>

<div class="cart">
  <h3>🛒 Cart</h3>
  <ul id="cartList"></ul>
  <p><b>Total: $<span id="total">0</span></b></p>
</div>

<div class="checkout" onclick="checkout()">
💳 Checkout
</div>

<script>
let cart = [];
let total = 0;

function addToCart(name, price) {
  cart.push({name, price});
  total += price;
  updateCart();
}

function updateCart() {
  let list = document.getElementById("cartList");
  list.innerHTML = "";

  cart.forEach((item, index) => {
    let li = document.createElement("li");
    li.textContent = item.name + " ($" + item.price + ")";

    li.onclick = function() {
      total -= item.price;
      cart.splice(index, 1);
      updateCart();
    };

    list.appendChild(li);
  });

  document.getElementById("total").textContent = total;
}

function searchItems() {
  let input = document.getElementById("search").value.toLowerCase();
  let products = document.getElementsByClassName("product");

  for (let p of products) {
    let name = p.getAttribute("data-name");
    p.style.display = name.includes(input) ? "block" : "none";
  }
}

function checkout() {
  if (cart.length === 0) {
    alert("Your cart is empty!");
    return;
  }

  let msg = "🧾 Order Summary:\n\n";
  cart.forEach(i => {
    msg += i.name + " - $" + i.price + "\n";
  });

  msg += "\nTotal: $" + total;
  alert(msg);

  cart = [];
  total = 0;
  updateCart();
}
</script>

</body>
</html>
