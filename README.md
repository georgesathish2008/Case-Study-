# Ex02 Commercial Website
## Date: 01/08/2026

## AIM
To create a commercial website using CSS Flexbox.

## ALGORITHM
### STEP 1
Create an HTML file (index.html)

### STEP 2
Create a CSS file (style.css)

### STEP 3
Include a navigation bar with links to different sections.

### STEP 4
Add structured sections for Homepage, Products / Services, About Us, Contact Details and User Account.

### STEP 5
Include social media links at the footer with copyright information.

### STEP 6
Define global styles for fonts, colors, and layout.

### STEP 7
Style the header, navigation bar, and sections.

### STEP 8
Use Flexbox for layout design.

### STEP 9
Add hover effects and transitions for interactivity.

### STEP 10
Add Images and Media.

### STEP 11
Use optimized images for a professional look.

### STEP 12
Open the HTML file in a browser to check layout and functionality.

### STEP 13
Fix styling issues and refine content placement.

### STEP 14
Deploy the website.

### STEP 15
Upload to GitHub Pages for free hosting.

## PROGRAM

```
#index.html  
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TechStore</title>

    <!-- CSS -->
    <link rel="stylesheet" href="styles.css">
</head>

<body>

    <!-- Header -->
    <header>

        <h1>TechStore</h1>

        <nav>
            <a href="#home">Home</a>
            <a href="#products">Products</a>
            <a href="#about">About</a>
            <a href="#contact">Contact</a>
            <a href="#account">Account</a>
        </nav>

    </header>

    <!-- Hero Section -->
    <section id="home" class="hero">

        <div class="hero-text">

            <h2><h2>Experience Next-Generation Technology</h2></h2>

            <p>
                <p>
    Shop the latest gaming devices, powerful laptops and premium audio products
    with exciting offers and fast delivery.
</p>
            </p>

            <button>Explore Products</button>

        </div>

        <div class="hero-image">

            <img src="https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?w=700"
                alt="Electronics">

        </div>

    </section>

    <!-- Products -->

    <section id="products">

        <h2>Featured Products</h2>

        <div class="product-container">

            <div class="card">

                <img src="https://images.unsplash.com/photo-1496181133206-80ce9b88a853?w=600"
                    alt="Laptop">

                <h3>Gaming Laptop</h3>

                <p>
                    High performance laptop for professionals,
                    gamers and students.
                </p>

                <h4>₹89,999</h4>

                <button>Buy Now</button>

            </div>

           <div class="card">

        <img src="https://images.unsplash.com/photo-1621259182978-fbf93132d53d?w=600"
            alt="PS5">

        <h3>PlayStation 5</h3>

        <p>
            Experience lightning-fast loading, stunning graphics
            and immersive gameplay.
        </p>

       <h4>₹54,990</h4>

        <button>Buy Now</button>  

       </div>

            <div class="card">

        <img src="https://images.unsplash.com/photo-1545454675-3531b543be5d?w=600"
            alt="Bluetooth Speaker">

        <h3>Bluetooth Speaker</h3>

        <p>
            Rich bass, crystal-clear sound and long-lasting battery
            for music lovers.
        </p>

        <h4>₹4,999</h4>

        <button>Buy Now</button>

    </div>
        </div>

    </section>

    <!-- About -->

    <section id="about">

        <h2>About TechStore</h2>

        <div class="about">

            <img src="https://images.unsplash.com/photo-1522202176988-66273c2fd55f?w=700"
                alt="About Us">

            <div>

                <p>

                    TechStore is your trusted destination for premium
                    electronic gadgets. We provide genuine products,
                    affordable pricing, fast delivery and dedicated
                    customer support. Our goal is to make technology
                    accessible for everyone with a hassle-free shopping
                    experience.

                </p>

            </div>

        </div>

    </section>

    <!-- Contact -->

    <section id="contact">

        <h2>Contact Us</h2>

        <div class="contact-box">

            <p>📧 support@techstore.com</p>

            <p>📞 +91 9080439611</p>

            <p>📍 Chennai, Tamil Nadu</p>

            <p>🕒 Mon - Sat : 9.00 AM - 8.00 PM</p>

        </div>

    </section>

    <!-- Login -->

    <section id="account">

        <h2>User Login</h2>

        <div class="account-box">

            <input type="text" placeholder="Username">

            <input type="password" placeholder="Password">

            <button>Login</button>

        </div>

    </section>

    <!-- Footer -->

    <footer>

        <div class="social">

            <a href="#">Facebook</a>

            <a href="#">Instagram</a>

            <a href="#">Twitter</a>

            <a href="#">LinkedIn</a>

        </div>

        <p>© 2026 TechStore | All Rights Reserved</p>

    </footer>

</body>

</html>

#style.css

/* Google Font */
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap');

/* Reset */
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Poppins',sans-serif;
    scroll-behavior:smooth;
}

/* Body */
body{
    background:linear-gradient(135deg,#ffe5f7,#f5e8ff,#ffeef9);
    color:#333;
}

/* Header */
header{
    background:linear-gradient(90deg,#ff4fa3,#8b5cf6);
    color:white;
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding:18px 8%;
    position:sticky;
    top:0;
    z-index:1000;
    box-shadow:0 5px 15px rgba(0,0,0,.2);
}

header h1{
    font-size:30px;
}

/* Navigation */

nav a{
    color:white;
    text-decoration:none;
    margin-left:25px;
    font-weight:600;
    transition:.3s;
}

nav a:hover{
    color:#ffe76d;
}

/* Hero */

.hero{
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding:70px 8%;
    background:linear-gradient(135deg,#ffd6ec,#f2ddff);
    gap:40px;
}

.hero-text{
    flex:1;
}

.hero-text h2{
    font-size:45px;
    color:#8b3dff;
    margin-bottom:20px;
}

.hero-text p{
    font-size:18px;
    line-height:1.8;
    margin-bottom:30px;
}

.hero-image{
    flex:1;
    text-align:center;
}

.hero-image img{
    width:100%;
    max-width:450px;
    border-radius:20px;
    box-shadow:0 15px 30px rgba(0,0,0,.2);
}

/* Button */

button{
    background:linear-gradient(90deg,#ff4fa3,#8b5cf6);
    color:white;
    border:none;
    padding:13px 30px;
    border-radius:30px;
    font-size:16px;
    cursor:pointer;
    transition:.3s;
}

button:hover{
    transform:translateY(-4px);
    background:linear-gradient(90deg,#8b5cf6,#ff4fa3);
}

/* Sections */

section{
    padding:70px 8%;
}

section h2{
    text-align:center;
    color:#8b3dff;
    font-size:35px;
    margin-bottom:40px;
}

/* Products */

.product-container{
    display:flex;
    justify-content:center;
    flex-wrap:wrap;
    gap:30px;
}

/* Cards */

.card{
    width:320px;
    background:white;
    border-radius:20px;
    overflow:hidden;
    box-shadow:0 10px 25px rgba(155,89,182,.25);
    transition:.4s;
    text-align:center;
}

.card:hover{
    transform:translateY(-10px);
    box-shadow:0 18px 35px rgba(255,79,163,.35);
}

.card img{
    width:100%;
    height:220px;
    object-fit:cover;
}

.card h3{
    margin:15px 0;
    color:#8b3dff;
}

.card p{
    padding:0 20px;
    line-height:1.6;
}

.card h4{
    color:#ff2f92;
    margin:20px 0;
}

/* About */

.about{
    display:flex;
    align-items:center;
    gap:40px;
    flex-wrap:wrap;
}

.about img{
    width:450px;
    max-width:100%;
    border-radius:20px;
    box-shadow:0 10px 20px rgba(0,0,0,.2);
}

.about p{
    line-height:1.8;
    font-size:17px;
}

/* Contact */

.contact-box{
    background:white;
    width:450px;
    max-width:100%;
    margin:auto;
    padding:30px;
    border-radius:20px;
    text-align:center;
    box-shadow:0 10px 25px rgba(155,89,182,.25);
}

.contact-box p{
    margin:15px 0;
    font-size:18px;
}

/* Login */

.account-box{
    background:white;
    width:400px;
    margin:auto;
    padding:30px;
    border-radius:20px;
    box-shadow:0 10px 25px rgba(155,89,182,.25);
    display:flex;
    flex-direction:column;
    gap:20px;
}

.account-box input{
    padding:12px;
    border:2px solid #d7b7ff;
    border-radius:10px;
    outline:none;
    font-size:16px;
}

.account-box input:focus{
    border-color:#8b5cf6;
}

/* Footer */

footer{
    background:linear-gradient(90deg,#8b5cf6,#ff4fa3);
    color:white;
    text-align:center;
    padding:25px;
}

.social{
    margin-bottom:15px;
}

.social a{
    color:white;
    text-decoration:none;
    margin:0 12px;
    font-weight:600;
    transition:.3s;
}

.social a:hover{
    color:#ffe76d;
}

/* Responsive */

@media(max-width:768px){

.hero{
    flex-direction:column;
    text-align:center;
}

.about{
    flex-direction:column;
    text-align:center;
}

header{
    flex-direction:column;
}

nav{
    margin-top:15px;
}

nav a{
    display:inline-block;
    margin:8px;
}

.hero-text h2{
    font-size:34px;
}

}
```
## OUTPUT
![techstore](image.png)
![products](image-1.png)
![about](image-2.png)
![contact](image-3.png)
![user login](image-4.png)
## RESULT
The program for creating commercial website using CSS Flexbox is executed successfully.
