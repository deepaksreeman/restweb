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
        <title>Cafe'd Royale</title>
        <link rel="stylesheet" href="home.css">
    </head>
    <body>
        <div class="brand">
            <div class="logo">
                <p class="crown">C R</p>
            </div>
            <div class="brand-name">
                <h1>Cafe'd Royale</h1>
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

            <h1>Cafe'd Royale</h1>

            <h2>The Art of Exquisite Fine Dining</h2>

            <p>Welcome to Cafe'd Royale, where elegance meets exceptional taste.</p>

            <p class="tagline"><i>Where taste meets royalty.</i></p>

            <p>Experience the finest food, crafted with passion and served with elegance.</p>
          
            <a class="menu-button" href="menu.html">Explore Our Menu</a>
        </div>

        <div class="highilights">

            <h2>Our Highlights</h2>

            <div class="cards">

                <div class="card">
                    <h3>$</h3>
                    <h2>Authentic Italian Cuisine</h2>
                    <p>A journey through Italy, one dish at a time.</p>
                </div>

                <div class="card">
                    <h3>C R</h3>
                    <h2>Chef's Signature Dishes</h2>
                    <p>Crafted with passion by our master chefs.</p>
                </div>

                <div class="card">
                    <h3>$</h3>
                    <h2>Premium Dining Experience</h2>
                    <p>Dine in elegance, savour the luxury.</p>
                </div>
            </div>
        </div>

        <footer>
            <p>&copy; Deepak Sreeman S | 26003612</p>
        </footer>
    </body>
</html>
```
home.css
```
body{
    background-image: url(images/restaurant.jpg.jpg);
    background-color: black;
    color: gold;
    margin: 0;
    text-align: center;
}
.brand{
    background-color: black;
    padding: 20px;
}
.logo{
    color: goldenrod;
}
.logo h1{
    font-size: 35px;
    margin: 0;
}
.crown{
    font-size: 30px;
    margin: 0;
}
.brand-name h1{
    color: gold;
    font-size: 38px;
    margin: 5px;
    letter-spacing: 3px;
}
.brand-name p{
    color: tan;
}
.nav{
    border-bottom: 1px solid gold;
    border-top: 1px solid gold;
    background-color: darkred;
    padding: 18px;
}
.nav a{
    color: gold;
    text-decoration: none;
    margin: 20px;
    font-size: 17px;
}
.hero{
    font-size: medium;
    padding: 65px 20px;
    border-bottom: 2px solid goldenrod;
}
.welcome{
    letter-spacing: 5px;
}
.hero h1{
    color: gold;
    font-size: 50px;
}
.hero h2{
    color: khaki;
    font-style: italic;
}
.hero p{
    color: tan;
    font-size: 17px;
}
.tagline{
    color: gold;
}
.menu-button{
    border-radius: 4px;
    display: inline-block;
    background-color: goldenrod;
    color: black;
    padding: 12px 25px;
    margin: 20px;
    text-decoration: none;
    border: 1px solid gold;
}
.highilights{
    padding: 35px 15px;
}
.highilights h2{
    color: gold;
    font-size: 30px;
}
.cards{
    text-align: center;
    display: flex;
    justify-content: space-evenly;
    align-items: center;
    flex-wrap: wrap;
    gap: 20px;
}
.card{
    border-radius:15px ;
    background-color: black;
    border: 1px solid goldenrod;
    width: 260px;
    padding: 15px;
    margin: 12px;
}
.card h3{
    color: gold;
    font-size: 30px;
}
.card h2{
    font-size: 21px;
}
.card p{
    color: tan;
}
footer{
    background-color: black;
    color: goldenrod;
    padding: 15px;
    border-top: 1px solid goldenrod;
}
```
menu.html
```
<html>
    <head>
        <title>Café'd Royale - Menu</title>
        <link rel="stylesheet" href="menu.css">
    </head>

    <body>

        <div class="header">
            <h1> Cafe'd Royale </h1>
            <p>THE ROYAL TASTE OF LUXURY!</p>
        </div>

        <div class="nav">
            <a href="home.html">Home</a>
            <a href="menu.html">Menu</a>
            <a href="admin.html">Administration</a>
            <a href="contact.html">Contact</a>
        </div>

        <div class="main">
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
                    <h4>280</h4>
                </div>

                <div class="menu-item">
                    <img src="images/crispy_chicken.jpg" alt="Royal Crispy Chicken">
                    <h3>Royal Crispy Chicken</h3>
                    <p>Golden fried chicken with signature royal seasoning.</p>
                    <h4>340</h4>
                </div>

                <div class="menu-item">
                    <img src="images/truffle_cheese.jpg">
                    <h3>Truffle Cheese Balls</h3>
                    <p>Crispy cheese balls with rich cheese and aromatic flavours.</p>
                    <h4>260</h4>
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
                    <h4>420</h4>
                </div>

                <div class="menu-item">
                    <img src="images/palace_veg_biriyani.jpg">
                    <h3>Palace Veg Biryani</h3>
                    <p>Fragrant basmati rice cooked with vegetables and spices.</p>
                    <h4>320</h4>
                </div>

                <div class="menu-item">
                    <img src="images/grilled_royal_steak.jpg">
                    <h3>Grilled Royale Steak</h3>
                    <p>Premium grilled steak with herbs and signature sauce.</p>
                    <h4>580</h4>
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
                    <h4>240</h4>
                </div>

                <div class="menu-item">
                    <img src="images/golden_cheesecake.jpg">
                    <h3>Golden Cheesecake</h3>
                    <p>Premium cheesecake with a golden caramel finish.</p>
                    <h4>260</h4>
                </div>

                <div class="menu-item">
                    <img src="images/velvet_brownie.jpg">
                    <h3>Velvet Brownie</h3>
                    <p>Soft brownie served with a rich chocolate flavour.</p>
                    <h4>220</h4>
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
                    <h4>180</h4>
                </div>

                <div class="menu-item">
                    <img src="images/royal_mocktail.jpg">
                    <h3>Royal Mocktail</h3>
                    <p>Refreshing fruity drink with a royal blend of flavours.</p>
                    <h4>200</h4>
                </div>

                <div class="menu-item">
                    <img src="images/hot_chocolate.jpg">
                    <h3>Hot Chocolate</h3>
                    <p>Warm chocolate drink topped with creamy goodness.</p>
                    <h4>190</h4>
                </div>

            </div>
        </div>
        <footer>
            <p>&copy; Deepak Sreeman S | 26003612</p>
        <footer>

    </body>
</html>
```
menu.css
```
body{
    background-image: url(images/restaurant.jpg.jpg);
    color: white;
    text-align: center;
    margin: 0;
}
.header{
    background-color: black;
    padding: 25px;
}
.header h1{
    color: gold;
    letter-spacing: 5px;
}
.header p{
    color: silver;
    letter-spacing: 3px;
}
.nav{
    background-color: darkred;
    padding: 15px;
    border-top: 1px solid gold;
    border-bottom: 1px solid gold;
}
.nav a{
    color: gold;
    text-decoration: none;
    margin: 20px;
}
.main{
    padding: 30px;
}
.main h2{
    color: gold;
    letter-spacing: 4px;
}
.menu-section{
    border-top:1px solid gold;
    border-bottom: 1px solid gold;
    padding: 30px;
    text-align: center;
}
.menu-section h2{
    color: gold;
    font-size: 32px;
    margin-bottom: 30px;
}
.menu-container{
    text-align: center;
    display: flex;
    justify-content: space-evenly;
    flex-wrap: nowrap;
    gap: 10px;
    margin: 20px 10px;
    padding: 10px;
}
.menu-item{
    border-radius: 15px;
    background-color: black;
    border: 1px solid goldenrod;
    padding: 20px;
    width: 250px;
    margin: 12px;
}
.menu-item h3{
    color: white;
    font-size: 22px;
}
.menu-item p{
    color: silver;
}
.menu-item h4{
    color: gold;
    font-size: 20px;
}
.menu-item img{
    width: 100%;
    height: 180px;
    display: block;
    margin: auto;
}
footer{
    background-color: black;
    color: goldenrod;
    text-align: center;
    padding: 15px;
    border-top: 1px solid gold;
}
```
admin.html
```
<html>
    <head>
        <title>Cafe'd Royale - Admin</title>
        <link rel="stylesheet" href="admin.css">
    </head>
    
    <body>
        <div class="top">
            <h1>Cafe'd Royale</h1>
            <p>Behind the Excellence of Cafe'd Royale</p>
        </div>
        
        <div class="nav">
            <a href="home.html">Home</a>
            <a href="menu.html">Menu</a>
            <a href="admin.html">Administration</a>
            <a href="contact.html">Contact</a>
        </div>

        <div class="admin">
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
            <p>&copy; Deepak Sreeman S | 26003612</p>
        </footer>

    </body>
</html>
```
admin.css
```
body{
    background-image: url(images/restaurant.jpg.jpg);
    color: white;
    text-align: center;
    margin: 0;
}
.top {
    background-color: black;
    padding: 25px;
}
.top h1 {
    color: gold;
    font-size: 38px;
}
.top p {
    color: silver;
    letter-spacing: 3px;
}
.admin {
    text-align: center;
    padding: 40px 20px;
}
.admin h1 {
    text-align: center;
    color: gold;
    font-size: 35px;
}
.admin p {
    color: silver;
    font-size: 18px;
}
.nav{
    background-color: darkred;
    padding: 15px;
    border-top: 1px solid gold;
    border-bottom: 1px solid gold;
}
.nav a{
    color: gold;
    text-decoration: none;
    margin: 20px;
}
.admin-members {
    display: flex;
    justify-content: space-evenly;
    align-items: center;
    flex-wrap: wrap;
    gap: 20px;
}
.admin-members h1 {
    text-align: center;
    color: gold;
    margin-bottom: 35px;
}
.members{
    border-radius: 12px;
    background-color: black;
    border: 1px solid goldenrod;
    width: 260px;
    padding: 20px;
    margin: 15px;
}
.members img{
    width: 100%;
    height: 260px;
}
.members h1{
    color: gold;
    font-size: 22px;
}
.members p{
    color: silver;
    font-size: 17px;
}
.standards{
    padding: 35px;
    margin: 30px;
    border-top: 1px solid gold;
    border-bottom: 1px solid gold;
}
.standards p{
    border-radius: 5px;
    color: gold;
    background-color: #332719;
    border: 1px solid goldenrod;
    padding: 20px;
    margin: 10px;
}

.standards h1{
    color: goldenrod;
    font-size: 40px;
}
.info {
    padding: 30px;
    margin: 30px;
    background-color: #332719;
    border: 1px solid gold;
}
.info p{
    color: silver;
    font-size: 17px;
}
.info h1{
    color: goldenrod;
    font-size: 25px;
}
footer{
    background-color: black;
    color: goldenrod;
    text-align: center;
    padding: 15px;
    border-top: 1px solid gold;
}
```
contact.html
```
<html>
    <head>
        <title>Cafe'd Royale - Contact Us</title>
        <link rel="stylesheet" href="contact.css">
    </head>

    <body>

        <div class="top">
            <h1> Cafe'd Royale </h1>
            <p>THE ROYAL TASTE OF LUXURY!</p>
        </div>

        <div class="nav">
            <a href="home.html">Home</a>
            <a href="menu.html">Menu</a>
            <a href="admin.html">Administration</a>
            <a href="contact.html">Contact</a>
        </div>

        <div class="contact-intro">
            <h1>CONTACT THE ROYAL TEAM</h1>
            <p>We'd love to hear from you. Your experience matters to us.</p>
        </div>

        <div class="contact-container">
            <div class="contact-card">
                <h2>OUR LOCATION</h2>
                <p>25 Royal Avenue</p>
                <p>Chennai, Tamil Nadu, India</p>
            </div>

            <div class="contact-card">
                <h2>CALL US</h2>
                <p>+91 98765 12345</p>
                <p>Available during restaurant hours</p>
            </div>

            <div class="contact-card">
                <h2>EMAIL US</h2>
                <p>deepaksreeman@gmail.com</p>
                <p>We value your feedback</p>
            </div>

            <div class="contact-card">
                <h2>OPENING HOURS</h2>
                <p>Monday - Sunday</p>
                <p>11:00 AM - 11:00 PM</p>
            </div>

        </div>

        <div class="footer">
            <p>&copy; Deepak Sreeman S | 26003612</p>
        </div>

    </body>
</html>
```
contact.css
```
body{
    background-image: url(images/restaurant.jpg.jpg);
    color: white;
    text-align: center;
    margin: 0;
}
.top{
    padding: 25px;
    background-color: black;
}
.top h1{
    color: gold;
    font-size: 38px;
}
.top p{
    color: silver;
    letter-spacing: 3px;
}
.nav{
    background-color: darkred;
    padding: 15px;
    border-top: 1px solid gold;
    border-bottom: 1px solid gold;
}
.nav a{
    color: gold;
    margin: 20px;
}
.contact-intro{
    padding: 40px 20px;
}
.contact-intro h1{
    color: gold;
    font-size: 35px;
}
.contact-intro p{
    color: silver;
    font-size: 18px;
}
.contact-container{
    padding: 30px;
    text-align: center;
    display: flex;
    justify-content: space-evenly;
    flex-wrap: nowrap;
    gap: 10px;
    margin: 20px 10px;
}
.contact-card{
    border-radius: 15px;
    display: flex;
    flex-direction: row;
    background-color: #aa600b;
    border: 1px solid goldenrod;
}
.contact-card h2{
    color: gold;
    font-size: 22px;
}
.contact-card p{
    color: silver;
}
.footer{
    background-color: black;
    color: goldenrod;
    text-align: center;
    padding: 15px;
    border-top: 1px solid gold;
}
```
## OUTPUT:
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)
![alt text](image-5.png)
![alt text](image-6.png)
![alt text](image-7.png)
![alt text](image-8.png)
![alt text](image-9.png)
![alt text](image-10.png)
![alt text](image-21.png)

## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
