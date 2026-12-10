# Ex.05 Restaurant Website
# Date:16.11.26
# AIM:
To develop a static Restaurant website to display the food items and services provided by them.

# DESIGN STEPS:
## Step 1:
Requirement collection.

## Step 2:
Creating the layout using HTML and CSS.

## Step 3:
Updating the sample content.

## Step 4:
Choose the appropriate style and color scheme.

## Step 5:
Validate the layout in various browsers.

## Step 6:
Validate the HTML code.

## Step 7:
Publish the website in the given URL.

# PROGRAM:
```
menu.html
<html>
    <head>
        <title>MY RESORT</title>
        <style>
            body{
               background-image: url(b2.jpg);
               background-repeat: no-repeat;
               background-size: cover;
            
            }
            .row {
                  display: flex;       
                  flex-wrap: wrap;     
                  gap: 20px;           
                  justify-content: center;
                }

            .item {
                    height: auto;
                    width: 240px;        
                    display: flex;
                    flex-direction: column;
                    align-items: center;
                    border-radius: 20px;
                    border: 3px solid goldenrod;
                    padding: 12px;
                    text-align: center;
                    background-image: url(doodle.jpeg);     
                  }

            .item img {
                     width: 100%;
                     height: 135px;
                     object-fit: cover;   
                     border-radius: 12px;
                    }
            .item.veg{
               background: #087329;
            }
            .top{
            background-color: #e95252;
            border-radius: 14px;
            padding: 12px 0;
            margin-bottom: 25px;
            border: solid;
            border-color: goldenrod;
            list-style: none;
            display: flex;
            justify-content: center;
            gap: 50px;
            }
            .top h2{
               color: rgb(238, 255, 0);
               font-size: 27px;
               margin: 5px;
            }
            .link{
               display: flex;
               flex-wrap: wrap;
               gap: 20px;

            }
            .link a {
               color: #FFFFFF;
            text-decoration: none;
            font-size: 20px;
            font-weight: 500;
            transition: color 0.3s;
            }
            .item h1 {
               width: 100%;
               color: rgb(226, 43, 43);
               background-color: antiquewhite;
               border-radius: 25px;
               padding: 9px 4px;
               font-size: 19px;
               margin: 2px 0 10px;
            }
            .main{
               position: relative;
            background-image: linear-gradient(rgba(0, 0, 0, 0.45), rgba(0, 0, 0, 0.45)), 
                              url(m3.jpg);
            background-size: cover;
            background-position: center;
            border-radius: 16px;
            padding: 35px 30px;
            color: #FFFFFF;
            margin-bottom: 25px;
               
            }
            .title {
               font-family: 'Georgia', 'Times New Roman', serif;
               font-size: 26px;
               font-weight: bold;
               letter-spacing: 2px;
               text-transform: uppercase;
               color: #f9f9f9;
               margin: 40px 25px 20px 25px;
               padding: 10px 18px;
               border-radius: 6px;
               display: flex;
               align-items: center;
               gap: 12px;
               background-image: url(images2\ d.jpg);
               box-shadow: 0 2px 5px rgba(0, 0, 0, 0.05);
  
            }


             .title::before{
               content: "";
               display: inline-block;
               width: 14px;
               height: 14px;
               border-radius: 50%;
            }


             .title.non-veg {
               border-left: 6px solid #ebe8e7;
            }
             .title.non-veg::before{
               background-color: #c95127;
            }


             .title.veg {
               border-left: 6px solid #2e7d32;
            }
             .title.veg::before {
               background-color: #2e7d32;
            }


             .title.snacks {
               border-left: 6px solid #d9822b;
            }
             .title.snacks::before {
               background-color: #d9822b;
            } 
            .logo-text {
            font-family: Georgia, 'Times New Roman', serif;
            font-size: 32px;
            letter-spacing: 6px;
            color: #f0f8f5;
            font-weight: normal;
            align-items: center;
            display: inline-flex;
            align-items: center;
            gap: 15px;
             }  
                
         </style>
    </head>
    <body>
      <header>
         <div class="logo-container">
            <span class="logo-text">SUMATHI RESTAURANT</span>
        </div>
      </header>
      <nav class="top">
         <div class = "link">
            <a href="index.html">HOME</a>
            <a href="#menu">MENU</a>
            <a href="#OFFERS">OFFERS</a>
            <a href="#contact">CONTACT</a>
            <a href="#feedback">FEEDBACK</a>
         </div>
      </nav>
        <h1 class="main">MENU LIST</h1>
        <h2 class="title">NON-VEG</h2>
      <div class="row">
           <div class="item">
               <h1>BIRIYANI</h1>
               <img src="C:\Users\acer\Downloads\R1.jpg">
               <p>₹250</p>

            </div>
           
            <div class="item">
               <h1>CHICKEN 65</h1>
               <img src="C:\Users\acer\Downloads\NON2.webp">
               <p>₹150</p>

            </div>
            <div class="item">
                  <h1>FISH WITH RICE</h1>
                 <img src="C:\Users\acer\Downloads\NON3.jpg">
                <p>₹180</p>
            
            </div>
            <div class="item">
               <h1>MUTTON BRIYANI</h1>
               <img src="C:\Users\acer\Downloads\NON4.jpg">
               <p>₹350</p>

            </div>
           
            <div class="item">
               <h1>PRAWN BIRIYANI</h1>
               <img src="C:\Users\acer\Downloads\NON5.jpg">
               <p>₹300</p>

            </div>
            
      </div>
        
        <h2 class="title">VEG</h2>
      <div class="row">
            <div class="item">
               <h1>VEG-BIRIYANI</h1>
               <img src="C:\Users\acer\Downloads\VEG3.jpg">
               <p>₹180</p>

            </div>
           
            <div class="item">
               <h1>VEG-FRIED RICE</h1>
               <img src="C:\Users\acer\Downloads\VEG1.jpg">
               <p>₹150</p>

            </div>
            <div class="item">
                  <h1>SAMBAR RICE</h1>
                 <img src="C:\Users\acer\Downloads\VEG2.jpg">
                <p>₹100</p>
            
            </div>
            <div class="item">
               <h1>CURD RICE</h1>
               <img src="C:\Users\acer\Downloads\VEG4.jpg">
               <p>₹80</p>

            </div>
           
            <div class="item">
               <h1>PANEER BIRIYANI</h1>
               <img src="C:\Users\acer\Downloads\VEG 5.jpg">
               <p>₹180</p>

            </div>
      </div>
            <h2 class="title">SNACKS</h2>
      <div class="row">
            <div class="item">
               <h1>ICE CREAMS</h1>
               <img src="C:\Users\acer\Downloads\SN1.jpg">
               <p>₹90</p>

            </div>
           
            <div class="item">
               <h1>SAMOSA</h1>
               <img src="C:\Users\acer\Downloads\SN2.jpg">
               <p>₹50</p>

            </div>
            <div class="item">
                  <h1>PANI PURI</h1>
                 <img src="C:\Users\acer\Downloads\SN3.jpg">
                <p>₹50</p>
            
            </div>
            <div class="item">
               <h1>PIZZA</h1>
               <img src="C:\Users\acer\Downloads\SN4.jpg">
               <p>₹120</p>

            </div>
           
            <div class="item">
               <h1>BURGER AND FRIES</h1>
               <img src="C:\Users\acer\Downloads\SN5.jpg">
               <p>₹150</p>

            </div>
            
            
      </div>
    </body>
</html>
```
```
index.html
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Little Lemon</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
           background-image: url(b2.jpg);
           background-repeat: no-repeat;
           background-size: cover;
        }


        .logo-container {
            display: inline-flex;
            align-items: center;
            gap: 15px;
        }

        .logo-text {
            font-family: Georgia, 'Times New Roman', serif;
            font-size: 32px;
            letter-spacing: 6px;
            color: #ffffff;
            font-weight: normal;
        }

        /* Navigation Bar */
        nav {
            background-color: #e95252;
            border-radius: 14px;
            padding: 12px 0;
            margin-bottom: 25px;
            border: solid;
            border-color: goldenrod;
        }

        nav ul {
            list-style: none;
            display: flex;
            justify-content: center;
            gap: 50px;
        }

        nav a {
            color: #FFFFFF;
            text-decoration: none;
            font-size: 20px;
            font-weight: 500;
            transition: color 0.3s;
        }

        nav a:hover {
            color: #F4CE14;
        }

        /* Promotional Hero Banner */
        .hero-banner {
            position: relative;
            background-image: linear-gradient(rgba(0, 0, 0, 0.45), rgba(0, 0, 0, 0.45)), 
                              url(images2\ d.jpg);
            background-size: cover;
            background-position: center;
            border-radius: 16px;
            padding: 35px 30px;
            color: #FFFFFF;
            margin-bottom: 25px;
        }

        .hero-banner h1 {
            font-size: 36px;
            margin-bottom: 18px;
        }

        .hero-banner p {
            font-size: 15px;
            line-height: 1.5;
            max-width: 85%;
        }

        /* 3-Column Feature Cards */
        .features {
            display: flex;
            gap: 25px;
            margin-bottom: 35px;
        }

        .card {
            flex: 1;
            background-color: #F4E5D6;
            border-radius: 16px;
            padding: 22px;
            display: flex;
            flex-direction: column;
        }

        .card h2 {
            font-size: 24px;
            color: #222222;
            margin-bottom: 15px;
        }

        .card img {
            width: 100%;
            height: 180px;
            object-fit: cover;
            border-radius: 4px;
            margin-bottom: 15px;
        }

        .card p {
            font-size: 14px;
            line-height: 1.5;
            color: #333333;
            margin-bottom: 18px;
        }

        .card a {
            color: #1A5276;
            font-size: 14px;
            text-decoration: underline;
            margin-top: auto;
        }

        .hours-list {
            list-style: none;
            font-size: 14px;
            line-height: 1.6;
            padding-left: 25px;
            color: #333333;
        }

    </style>
</head>
<body>

    <!-- Brand Header -->
    <header>
        <div class="logo-container">
            <span class="logo-text">SUMATHI RESTAURANT</span>
        </div>
    </header>

    
    <nav>
        <ul>
            <li><a href="index.html">Home</a></li>
            <li><a href="menu.html">Menu</a></li>
            <li><a href="#book">Administration</a></li>
            <li><a href="#hours">Contact Us</a></li>
        </ul>
    </nav>

   
    <main>
        <section class="hero-banner">
            <h1>30% Off This Weekend</h1>
            <p>
               Craving something delicious? Enjoy 30% off our entire Non-Veg and Veg menu all week! Valid on all biriyanis, starters, and rice meals—order now before the offer ends.
            </p>
        </section>

        
        <section class="features">
           
            <article class="card">
                <h2>Our New Menu</h2>
                <img src=https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQFamYYIR8MBhZznrz4-2CND9XOym9VdHWglCQ2r1Wy7A&s=10>
                <p>
                    Craving something delicious?Discover our freshly crafted menu featuring authentic Non-Veg and Veg favorites. Indulge in aromatic Chicken, Mutton, and Prawn Biriyanis, crispy Chicken 65, spicy Fish with Rice, and wholesome South Indian rice meals—all available at 30% off this week!
                </p>
                <a href="menu.html">See our new menu</a>
            </article>

          
            <article class="card" id="book">
                <h2>Book a table</h2>
                <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTh_pRAPfZi-jGNJ1YsbBhNq3vQQWgatHh8BIEiH64nFA&s=10">
                <p>
                    Reserve your spot ahead of time for a relaxed dining experience with family and friends. Whether you are planning a quick lunch break or a weekend feast, booking early guarantees your seat during peak hours.
                </p>
                <a href="#book">Book your table now</a>
            </article>

            
            <article class="card" id="hours">
                <h2>Opening Hours</h2>
                <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTrgN1PQcl3w0nOJybvtSuPKesnAKtlycslJj-Ka3yDDg&s=10">
                <p>
                    Open every day from 8:30 AM to 10:30 PM for lunch, evening snacks, and dinner. Stop by any day this week to enjoy freshly prepared dishes and the 30% off offer.
                </p>
                <ul class="hours-list">
                    <li>MON - SAT: 8.30 AM - 10.30 PM</li>
                    <li>SUN: 9AM - 11PM</li>
                </ul>
            </article>
        </section>
    </main>

</body>
</html>
```

# OUTPUT:
![alt text](<Screenshot 2026-12-07 204649.png>)
![alt text](menu1.png)
![alt text](menu2.png)

# RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
