# Ex.05 Complex Problem: Restaurant Website
## Date: 30-11-2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:
home.html
```
<html>
    <head>
        <title>Café'd Royale</title>
        <meta charset="UTF-8">
        <link rel="stylesheet" href="home.css">
    </head>
    <body>
        <div class="brand">
            <div class="logo">
                <p class="crown">👑</p>
                <h1>C R</h1>
            </div>
            <div class="brand-name">
                <h1>Café'd Royale</h1>
                <p>The Art of Exquisite Fine Dining</p>
            </div>
        </div>

        <div class="nav">
            <a href="home.html">Home</a>
            <a href="menu.html">Menu</a>
            <a href="admin.html">Administration</a>
            <a href="contact.html">Contact</a>
        </div>

        <div class="hero">
           
            <p class="welcome">WELCOME TO</p>

            <h1>Café'd Royale</h1>

            <h2>The Art of Exquisite Fine Dining</h2>

            <p>Welcome to Café'd Royale, where elegance meets exceptional taste.</p>

            <p class="tagline"><i>Where taste meets royalty.</i></p>

            <p>Experience the finest food, crafted with passion and served with elegance.</p>
          
            <a class="menu-button" href="menu.html">Explore Our Menu</a>
        </div>

        <div class="highilights">

            <h2>Our Highlights</h2>

            <div class="cards">

                <div class="card">
                    <h3>♨</h3>
                    <h2>Authentic Italian Cuisine</h2>
                    <p>A journey through Italy, one dish at a time.</p>
                </div>

                <div class="card">
                    <h3>♛</h3>
                    <h2>Chef's Signature Dishes</h2>
                    <p>Crafted with passion by our master chefs.</p>
                </div>

                <div class="card">
                    <h3>✧</h3>
                    <h2>Premium Dining Experience</h2>
                    <p>Dine in elegance, savour the luxury.</p>
                </div>

            </div>


        </div>

       

        <footer>
            <p>© Deepak Sreeman S | 26003612</p>
        </footer>
    </body>
</html>
```
home.css
```
body {
    background-color: black;
    color: ivory;
    font-family: Arial;
    text-align: center;
    margin: 0;
}
.brand {
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 20px;
}

.logo {
    border-right: 2px solid gold;
    padding: 10px 25px;
}

.logo h1 {
    color: gold;
    font-family: Georgia;
    font-size: 40px;
    margin: 0;
    text-shadow: 0px 0px 15px gold;
}

.crown {
    color: gold;
    font-size: 25px;
    margin: 0;
}

.brand-name {
    padding: 20px;
}

.brand-name h1 {
    color: gold;
    font-family: Georgia;
    font-size: 35px;
    text-shadow: 0px 0px 10px gold;
}

.brand-name p {
    color: silver;
    letter-spacing: 3px;
}
/* NAVIGATION */

.nav {
    background-color: black;
    border-top: 1px solid gold;
    border-bottom: 1px solid gold;
    padding: 15px;
}

.nav a {
    color: gold;
    margin: 15px;
    padding: 10px;
    display: inline-block;
    text-decoration: none;
}

.nav a:hover {
    background-color: darkred;
    color: white;
    border-radius: 5px;
    box-shadow: 0px 0px 10px gold;
}
.hero {
  background-image: 
    linear-gradient(to bottom, rgba(0, 0, 0, 0.1), black), 
    url('/static/images/restaurant.jpg');
  background-size: cover;
  background-position: center;
}


.hero h1 {
    color: gold;
    font-family: Georgia;
    font-size: 60px;
    letter-spacing: 5px;
    text-shadow: 0px 0px 20px gold;
}

.hero h2 {
    color: silver;
    letter-spacing: 3px;
}

.welcome {
    color: goldenrod;
    letter-spacing: 5px;
}

.tagline {
    color: gold;
    font-size: 22px;
}
.menu-button {
    display: inline-block;
    color: gold;
    background-color: darkred;
    border: 1px solid gold;
    border-radius: 30px;
    padding: 12px 30px;
    margin: 20px;
    text-decoration: none;
    box-shadow: 0px 0px 10px goldenrod;
}

.menu-button:hover {
    color: white;
    background-color: black;
    box-shadow: 0px 0px 20px gold;
}

.highlights {
    padding: 30px;
}

.highlights > h2 {
    color: gold;
    font-family: Georgia;
    font-size: 35px;
    text-shadow: 0px 0px 10px goldenrod;
}


.cards {
    display: flex;
    justify-content: center;
    padding: 20px;
}

.card {
    background-color: black;
    border: 1px solid goldenrod;
    border-radius: 15px;
    padding: 25px;
    margin: 15px;
    width: 300px;
    box-shadow: 0px 0px 10px goldenrod;
}

.card h3 {
    color: gold;
    font-size: 35px;
}

.card h2 {
    color: goldenrod;
    font-family: Georgia;
}

.card p {
    color: silver;
    line-height: 1.6;
}
.card:hover {
    background-color: darkred;
    box-shadow: 0px 0px 20px gold;
}

footer {
    border-top: 1px solid gold;
    color: silver;
    text-align: center;
    margin-top: 30px;
}
```
menu.html
```
<html>
    <head>
        <title>Café'd Royale - Menu</title>
        <meta charset="UTF-8">
        <link rel="stylesheet" href="menu.css">
    </head>

    <body>

        <div class="header">
            <h1>♛ Café'd Royale ♛</h1>
            <p>THE ROYAL TASTE OF LUXURY!</p>
        </div>

        <div class="nav">
            <a href="home.html">Home</a>
            <a href="menu.html">Menu</a>
            <a href="admin.html">Administration</a>
            <a href="contact.html">Contact</a>
        </div>

        <div class="main" style="background-image: linear-gradient(to bottom, rgba(0,0,0,0.1), black), url('/static/images/restaurant.jpg.jpg'); background-size: cover; background-position: center;">
            <h2>OUR ROYAL MENU</h2>
            <p>Discover a taste crafted for royalty.</p>
        </div>


        <div class="menu-section">
            <h2>Starters</h2>

            <div class="menu-container">

                <div class="menu-item">
                    <img src="images/paneer.jpg">
                    <h3>Golden Crown Paneer</h3>
                    <p>Crispy paneer cubes with royal spices and creamy sauce.</p>
                    <h4>₹280</h4>
                </div>

                <div class="menu-item">
                    <img src="images/crispy_chicken.jpg" alt="Royal Crispy Chicken">
                    <h3>Royal Crispy Chicken</h3>
                    <p>Golden fried chicken with signature royal seasoning.</p>
                    <h4>₹340</h4>
                </div>

                <div class="menu-item">
                    <img src="images/truffle_cheese.jpg">
                    <h3>Truffle Cheese Balls</h3>
                    <p>Crispy cheese balls with rich cheese and aromatic flavours.</p>
                    <h4>₹260</h4>
                </div>

            </div>
        </div>


        <div class="menu-section">
            <h2>Main Course</h2>

            <div class="menu-container">

                <div class="menu-item">
                    <img src="images/butter_chicken.jpg">
                    <h3>Butter Chicken</h3>
                    <p>Classic creamy butter chicken served with rich spices.</p>
                    <h4>₹420</h4>
                </div>

                <div class="menu-item">
                    <img src="images/palace_veg_biriyani.jpg">
                    <h3>Palace Veg Biryani</h3>
                    <p>Fragrant basmati rice cooked with vegetables and spices.</p>
                    <h4>₹320</h4>
                </div>

                <div class="menu-item">
                    <img src="images/grilled_royal_steak.jpg">
                    <h3>Grilled Royale Steak</h3>
                    <p>Premium grilled steak with herbs and signature sauce.</p>
                    <h4>₹580</h4>
                </div>

            </div>
        </div>


        <div class="menu-section">
            <h2>Desserts</h2>

            <div class="menu-container">

                <div class="menu-item">
                    <img src="images/chocolate_cake.jpg">
                    <h3>Chocolate Cake</h3>
                    <p>Rich chocolate cake with smooth chocolate cream.</p>
                    <h4>₹240</h4>
                </div>

                <div class="menu-item">
                    <img src="images/golden_cheesecake.jpg">
                    <h3>Golden Cheesecake</h3>
                    <p>Premium cheesecake with a golden caramel finish.</p>
                    <h4>₹260</h4>
                </div>

                <div class="menu-item">
                    <img src="images/velvet_brownie.jpg">
                    <h3>Velvet Brownie</h3>
                    <p>Soft brownie served with a rich chocolate flavour.</p>
                    <h4>₹220</h4>
                </div>

            </div>
        </div>


        <div class="menu-section">
            <h2>Beverages</h2>

            <div class="menu-container">

                <div class="menu-item">
                    <img src="images/cold_coffee.jpg">
                    <h3>Cold Coffee</h3>
                    <p>Chilled creamy coffee with a smooth finish.</p>
                    <h4>₹180</h4>
                </div>

                <div class="menu-item">
                    <img src="images/royal_mocktail.jpg">
                    <h3>Royal Mocktail</h3>
                    <p>Refreshing fruity drink with a royal blend of flavours.</p>
                    <h4>₹200</h4>
                </div>

                <div class="menu-item">
                    <img src="images/hot_chocolate.jpg">
                    <h3>Hot Chocolate</h3>
                    <p>Warm chocolate drink topped with creamy goodness.</p>
                    <h4>₹190</h4>
                </div>

            </div>
        </div>


        <footer>
            <p>© Deepak Sreeman S | 26003612</p>
        <footer>

    </body>
</html>
```
admin.css
```
body {
    background-color: black;
    color: white;
    font-family: Arial;
    text-align: center;
    margin: 0;
}

.top {
    padding: 25px;
    background-color: #0a0a0a;
}

.top h1 {
    color: gold;
    font-size: 38px;
    text-shadow: 0 0 15px gold;
}

.top p {
    color: silver;
    letter-spacing: 3px;
}
.admin {
  background-size: cover;
  background-position: center;
}


.nav {
    background-color: #1a1a1a;
    padding: 15px;
    border-top: 1px solid gold;
    border-bottom: 1px solid gold;
}

.nav a {
    color: gold;
    text-decoration: none;
    margin: 20px;
    transition: 0.3s;
}

.nav a:hover {
    color: white;
    text-shadow: 0 0 10px gold;
}

.admin {
    padding: 40px 20px;
}

.admin h1 {
    color: gold;
    font-size: 35px;
    text-shadow: 0 0 12px gold;
}

.admin p {
    color: silver;
    font-size: 18px;
}

.admin-members {
    padding: 30px;
}

.admin-members > h1 {
    color: gold;
    margin-bottom: 35px;
}

.members {
    display: inline-block;
    background-color: #151515;
    border: 1px solid gold;
    border-radius: 15px;
    width: 260px;
    padding: 20px;
    margin: 15px;
    vertical-align: top;
    transition: 0.3s;
}

.members:hover {
    transform: scale(1.05);
    box-shadow: 0 0 20px gold;
}

.members img {
    width: 100%;
    height: 260px;
    object-fit: cover;
    border-radius: 10px;
}

.members h1 {
    color: gold;
    font-size: 22px;
}

.members p {
    color: silver;
    font-size: 17px;
}

.standards {
    padding: 35px;
    margin: 30px;
    background-color: #111;
    border-top: 1px solid gold;
    border-bottom: 1px solid gold;
}

.standards p {
    display: inline-block;
    color: gold;
    background-color: #1a1a1a;
    border: 1px solid #806b24;
    border-radius: 10px;
    padding: 20px;
    margin: 10px;
    transition: 0.3s;
}

.standards p:hover {
    box-shadow: 0 0 15px gold;
    color: white;
}
.standards h1{
    color:goldenrod;
    font-size: 25px;
}

.info {
    padding: 30px;
    margin: 30px;
    background-color: #151515;
    border: 1px solid gold;
    border-radius: 15px;
}

.info p {
    color: silver;
    font-size: 17px;
    line-height: 1.8;
}
.info h1{
    color: goldenrod;
    font-size: 25px;
}

footer {
    background-color: black;
    color: silver;
    text-align: center;
    border-top: 1px solid gold;
}
```
admin.html
```
<html>
    <head>
        <title>Café'd Royale - Admin</title>
        <meta charset="UTF-8">
        <link rel="stylesheet" href="admin.css">
    </head>
    
    <body>
        <div class="top">
            <h1>♛ Café'd Royale ♛</h1>
            <p>Behind the Excellence of Cafe'd Royale</p>
        </div>
        
        <div class="nav">
            <a href="home.html">Home</a>
            <a href="menu.html">Menu</a>
            <a href="admin.html">Administration</a>
            <a href="contact.html">Contact</a>
        </div>

        <div class="admin" class="hero" style="background-image: linear-gradient(to bottom, rgba(0,0,0,0.1), black), url('/static/images/restaurant.jpg.jpg'); background-size: cover; background-position: center;">
            <h1>OUR TEAM</h1>
            <p>Behind the Excellence of Cafe'd Royale</p>
        </div>

        <div class="admin-members">
            <h1>TEAM MEMBERS</h1>

            <div class="members">
                <img src="images/deepakdp.jpeg">
                <h1>DEEPAK SREEMAN</h1>
                <p>C.E.O</p>
            </div>

             <div class="members">
                <img src="images/dany.jpg">
                <h1>DAENERYS TARGARYEN</h1>
                <p>Operations Manager</p>
            </div>

            <div class="members">
                <img src="images/jon.jpg">
                <h1>JON SNOW</h1>
                <p>Head Chef</p>
            </div>

            <div class="members">
                <img src="images/rob_stark.jpg">
                <h1>ROB STARK</h1>
                <p>General Manager</p>
            </div>

            <div class="members">
                <img src="images/sansa_stark.jpg">
                <h1>SANSA STARK</h1>
                <p>Restaurant Manager</p>
            </div>

            <div class="members">
                <img src="images/jamie.jpg">
                <h1>JAMIE LANNISTER</h1>
                <p>Customer Support Manager</p>
            </div>

        </div>

        <div class="standards">
            <h1>Our Standards</h1>
            <p>Premium Quality Ingredients</p>
            <p>Customer Satisfaction</p>
            <p>Hygiene & Safety</p>
            <p>Royal Hospitality</p>
        </div>

        <div class="info">
            <h1>Restaurant Information</h1>
            <p>Opening hours : 11:00 AM - 11:00 PM</p>
            <p>Days : Monday - Sunday</p>
            <p>Restaurant type: Premium Fine Dining</p>
            <p>Service: Dine-in & takeaway</p>
        </div>

        <footer>
            <p>© Deepak Sreeman S | 26003612</p>
        </footer>

    </body>
</html>
```
admin.css
```
body {
    background-color: black;
    color: white;
    font-family: Arial;
    text-align: center;
    margin: 0;
}

.top {
    padding: 25px;
    background-color: #0a0a0a;
}

.top h1 {
    color: gold;
    font-size: 38px;
    text-shadow: 0 0 15px gold;
}

.top p {
    color: silver;
    letter-spacing: 3px;
}
.admin {
  background-size: cover;
  background-position: center;
}


.nav {
    background-color: #1a1a1a;
    padding: 15px;
    border-top: 1px solid gold;
    border-bottom: 1px solid gold;
}

.nav a {
    color: gold;
    text-decoration: none;
    margin: 20px;
    transition: 0.3s;
}

.nav a:hover {
    color: white;
    text-shadow: 0 0 10px gold;
}

.admin {
    padding: 40px 20px;
}

.admin h1 {
    color: gold;
    font-size: 35px;
    text-shadow: 0 0 12px gold;
}

.admin p {
    color: silver;
    font-size: 18px;
}

.admin-members {
    padding: 30px;
}

.admin-members > h1 {
    color: gold;
    margin-bottom: 35px;
}

.members {
    display: inline-block;
    background-color: #151515;
    border: 1px solid gold;
    border-radius: 15px;
    width: 260px;
    padding: 20px;
    margin: 15px;
    vertical-align: top;
    transition: 0.3s;
}

.members:hover {
    transform: scale(1.05);
    box-shadow: 0 0 20px gold;
}

.members img {
    width: 100%;
    height: 260px;
    object-fit: cover;
    border-radius: 10px;
}

.members h1 {
    color: gold;
    font-size: 22px;
}

.members p {
    color: silver;
    font-size: 17px;
}

.standards {
    padding: 35px;
    margin: 30px;
    background-color: #111;
    border-top: 1px solid gold;
    border-bottom: 1px solid gold;
}

.standards p {
    display: inline-block;
    color: gold;
    background-color: #1a1a1a;
    border: 1px solid #806b24;
    border-radius: 10px;
    padding: 20px;
    margin: 10px;
    transition: 0.3s;
}

.standards p:hover {
    box-shadow: 0 0 15px gold;
    color: white;
}
.standards h1{
    color:goldenrod;
    font-size: 25px;
}

.info {
    padding: 30px;
    margin: 30px;
    background-color: #151515;
    border: 1px solid gold;
    border-radius: 15px;
}

.info p {
    color: silver;
    font-size: 17px;
    line-height: 1.8;
}
.info h1{
    color: goldenrod;
    font-size: 25px;
}

footer {
    background-color: black;
    color: silver;
    text-align: center;
    border-top: 1px solid gold;
}
```
contact.html
```
<html>
    <head>
        <title>Café'd Royale - Contact Us</title>
        <meta charset="UTF-8">
        <link rel="stylesheet" href="contact.css">
    </head>

    <body>

        <div class="top">
            <h1>♛ Café'd Royale ♛</h1>
            <p>THE ROYAL TASTE OF LUXURY!</p>
        </div>

        <div class="nav">
            <a href="home.html">Home</a>
            <a href="menu.html">Menu</a>
            <a href="admin.html">Administration</a>
            <a href="contact.html">Contact</a>
        </div>

        <div class="contact-intro" class="hero" style="background-image: linear-gradient(to bottom, rgba(0,0,0,0.1), black), url('/static/images/restaurant.jpg.jpg'); background-size: cover; background-position: center;">
            <h1>CONTACT THE ROYAL TEAM</h1>
            <p>We'd love to hear from you. Your experience matters to us.</p>
        </div>

        <div class="contact-container">

            <div class="contact-card">
                <h2>📍 OUR LOCATION</h2>
                <p>25 Royal Avenue</p>
                <p>Chennai, Tamil Nadu, India</p>
            </div>

            <div class="contact-card">
                <h2>📞 CALL US</h2>
                <p>+91 98765 12345</p>
                <p>Available during restaurant hours</p>
            </div>

            <div class="contact-card">
                <h2>✉ EMAIL US</h2>
                <p>deepaksreeman@gmail.com</p>
                <p>We value your feedback</p>
            </div>

            <div class="contact-card">
                <h2>🕒 OPENING HOURS</h2>
                <p>Monday - Sunday</p>
                <p>11:00 AM - 11:00 PM</p>
            </div>

        </div>

        <div class="footer">
            <p>© Deepak Sreeman S | 26003612</p>
        </div>

    </body>
</html>
```
contact.css
```
body {
    background-color: black;
    color: white;
    font-family: Arial;
    text-align: center;
    margin: 0;
}
.top {
    padding: 25px;
    background-color: #0a0a0a;
}

.top h1 {
    color: gold;
    font-size: 38px;
    text-shadow: 0 0 15px gold;
}

.top p {
    color: silver;
    letter-spacing: 3px;
}

.nav {
    background-color: #1a1a1a;
    padding: 15px;
    border-top: 1px solid gold;
    border-bottom: 1px solid gold;
}

.nav a {
    color: gold;
    text-decoration: none;
    margin: 20px;
    transition: 0.3s;
}

.nav a:hover {
    color: white;
    text-shadow: 0 0 10px gold;
}

.contact-intro {
    padding: 40px 20px;
}

.contact-intro h1 {
    color: gold;
    font-size: 35px;
    text-shadow: 0 0 12px gold;
}

.contact-intro p {
    color: silver;
    font-size: 18px;
}

.contact-container {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 25px;
    padding: 30px;
}

.contact-card {
    background-color: #151515;
    border: 1px solid gold;
    border-radius: 15px;
    width: 240px;
    padding: 25px;
    transition: 0.3s;
}

.contact-card:hover {
    transform: scale(1.05);
    box-shadow: 0 0 20px gold;
}

.contact-card h2 {
    color: gold;
    font-size: 22px;
}

.contact-card p {
    color: silver;
    line-height: 1.6;
}

.footer {
    background-color: black;
    color: silver;
    text-align: center;
    border-top: 1px solid gold;
}
```
## OUTPUT:
![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)
![alt text](image-4.png)
![alt text](image-5.png)
![alt text](image-6.png)
![alt text](image-7.png)
![alt text](image-8.png)
![alt text](image-9.png)
![alt text](image-10.png)
## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
