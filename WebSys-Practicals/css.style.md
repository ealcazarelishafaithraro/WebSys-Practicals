<!DOCTYPE html>

<html lang ="en">

<head>

<link rel ="stylesheet" href="style.css" />

<title>PIZZA BY THE SLICE</title>



<style>

&#x09;h1 

&#x09;  {

&#x09;   color: black;

&#x09;   font-size: 60px

&#x09;  }

&#x09;   p 

&#x09;  {

&#x09;   color: black;

&#x09;   font-size: 20px

&#x09;  }

&#x09;h2, h3, h4, h5, h6, h7

&#x09;  {

&#x09;   color: black;

&#x09;   font-size: 40px

&#x09;  }



</style>

</head>



<body>

<h1>PIZZA BY THE SLICE</h1>

<p>Thank you for visiting our store. Kindly fill out the order form for your order to be processed and delivered</p>

<h2>Personal Details</h2>

.dropdown {

position: relative;

}



<h3>Crust Type</h3>

.dropdown-content {

display: none;

position: absolute;

min-width: 130px;

padding: 12px 16px

}



.dropdown:hover .dropdown-content{

display: block;

}

<div class="dropdown">Pizza Crust Type

<div class="dropdown-content">Thin, Thick, Stuffed, Glutten-Free</div>



.dropdown:hover .dropdown-content{

display: block;

}

<div class="dropdown">Pizza Sauce

<div class="dropdown-content">Tomato, White Garlic, Pesto, Barbeque</div>



<label class="container">Cheese

<input type="checkbox" checked="checked">

<span class="checkmark></span>

</label>



<h4>Toppings</h4>

<label class="container">Pepperoni

<input type="checkbox" checked="checked">

<span class="checkmark></span>

</label>



<label class="container">Mushrooms

<input type="checkbox" checked="checked">

<span class="checkmark></span>

</label>



<label class="container">Onions

<input type="checkbox" checked="checked">

<span class="checkmark></span>

</label>



<label class="container">Bell Pepper

<input type="checkbox" checked="checked">

<span class="checkmark></span>

</label>



<label class="container">Olives

<input type="checkbox" checked="checked">

<span class="checkmark></span>

</label>



<label class="container">Bacon

<input type="checkbox" checked="checked">

<span class="checkmark></span>

</label>



<label class="container">Pineapple

<input type="checkbox" checked="checked">

<span class="checkmark></span>

</label>



<h5>Delivery Method</h5>



<label class="container">Home Delivery

<input type="radio" checked="checked">

<span class="checkmark></span>

</label>





<label class="container">Store Pickup

<input type="radio" checked="checked">

<span class="checkmark></span>

</label>



<from action="/action\_page.php">

<label for="address">Deliver your pizza to:</label>

<input type="text" id=address address="address"><br><br>



<h6>Payment Method</h6>

.dropdown-content {

display: none;

position: absolute;

min-width: 130px;

padding: 12px 16px

}



.dropdown:hover .dropdown-content{

display: block;

}

<div class="dropdown">--Choose Payment Method--

<div class="dropdown-content">Gcash, Credit Card, Cash on Delivery</div>

<p>Card Number (Required for Credit Card)</p>

<from action="/action\_page.php">

<label for="ccard">1234567890123456</label>

<input type="text" id=ccard ccard="card number"><br><br>



<h7>Order Summary</h7>

<table>

<tr>

<th>Size</th>

<th>Base Price</th>

<th>Extra Topping</th>

</tr>



<tr>

<td>Small</td>

<td>199</td>

<td>+20</td>

</tr>



<tr>

<td>Medium</td>

<td>299</td>

<td>+25</td>

</tr>



<tr>

<td>Large</td>

<td>399</td>

<td>+30</td>

</tr>



<tr>

<td>Extra Large</td>

<td>499</td>

<td>+35</td>

</tr>

</table>



<button type="button">Place Order</button>



<button type="button">Start Over</button>

</body>

</html>

