<!DOCTYPE html>
<html>
<head>        
    <title>Christ Restoration Embassy Kitengela C.R.E</title>
    <style>
        /* General styling */
        h2 {
            font-size: 24px;
            margin-top: 0;    
        }
        p {
            font-size: 19px;     
            line-height: 1.6;    
        }

        /* HERO BANNER WITH BACKGROUND IMAGE AND BORDERS */
        .hero-banner {
            background-image: linear-gradient(rgba(0, 0, 0, 0.6), #00000070), url('c.r.e/654476451_2862449723963529_8345165025941055440_n.jpg');
            background-size: cover;
            background-position: center;
            border: 6px solid #f1db0c; 
            border-radius: 15px;       
            min-height: 470px;
            padding: 30px;             
            color: white;              
            overflow: hidden; 
        }

        /* Styled First Image on top of the background */
        .first-church-img {
            height: 150px;
            width: 150px;
            border-radius: 20px;
            border: 3px solid white;   
            float: left;        
            margin-right: 20px;
            margin-bottom: 15px;
        }

        /* Styling for all banner links to make them look like buttons */
        .banner-link {
            display: inline-block;
            background-color: hwb(175 4% 3%); 
            color: white;
            text-decoration: none;
            padding: 10px 20px;
            border-radius: 5px;
            font-weight: bold;
            margin-right: 10px;
            margin-top: 10px;
        }

        .banner-link:hover {
            background-color: hwb(175 4% 2%);
        }

        .banner-link.call-btn {
            background-color: hwb(175 4% 3%); 
        }

        .banner-link.call-btn:hover {
            background-color: hwb(175 2% 5% / 0.829); 
        }

        /* Column grid container for the bottom images */
        .banner-gallery-grid {
            display: flex;          /* Sets up a side-by-side layout */
            gap: 20px;              /* Even gap between your columns */
            margin-top: 40px;       /* Pushes the row safely below the top content */
        }

        /* Individual item layout for columns */
        .gallery-column {
            flex: 1;                /* Forces columns to share space equally */
            display: flex;
            flex-direction: column; /* Allows you to easily stack text under images if needed */
        }

        /* 1. Tell the image how to handle the animation smooth transition */
.gallery-column img {
    width: 100%;            
    max-width: 250px;       
    height: 300px; 
    object-fit: cover;      
    border-radius: 0px; 
    border: 3px solid hwb(56 2% 5%);
    
    
    transform-origin: top center;
    
    transition: transform 0.2s ease-out; 
}

.gallery-column img:hover {
    animation: swing-motion 0.8s ease-in-out infinite alternate;
    cursor: pointer;
}


@keyframes swing-motion {
    0% {
        transform: rotate(5deg); 
    }
    100% {
        transform: rotate(-5deg); }
}
 
        /* Styles for the second image section */
        .second-church-img {
            float: left;         
            width: 450px;        
            height: auto;        
            border-radius: 15px; 
            margin-right: 25px;  
            margin-bottom: 20px;
        }

        /* Clears floats properly */
        .clear-float {
            clear: both;
        }

    </style>
</head>
<body>

    <h1>Christ Restoration Embassy Kitengela</h1> 
    <hr>

    <!-- First Image Section transformed into a Hero Banner -->
    <div class="hero-banner">
        
        <!-- Top Section Content -->
        <div>
            <a href="https://www.facebook.com/photo/?fbid=756261274161251&set=a.108827078904677" target="_blank">
                <img class="first-church-img" src="c.r.e/life transforming.jpg" alt="Life Transforming">
            </a>
            
            <h2>Christ Restoration Embassy Kitengela</h2>
            <p>Welcome to our official church website. Connect with our spiritual family online.</p>
            
            <a class="banner-link" href="https://www.facebook.com/CREKitengela" target="_blank" title="open facebook">
                Facebook Page
            </a> 
            <a class="banner-link" href="mailto:info.restoration.ke@gmail.com" title="send email" target="_blank">
                Email Us
            </a>
            <a class="banner-link call-btn" href="tel:+254722871281" title="Call Us Now">
                Call Us Now
            </a>
        </div>

        <!-- This breaks the layout float, pushing the gallery completely underneath the header row -->
        <div class="clear-float"></div>
        
        
        <div class="banner-gallery-grid">
            
            <!-- Column 1  -->
            <div class="gallery-column">
                <a href="https://www.facebook.com/profile.php?id=100064814075716&__tn__=%3C" target="_blank">
                    <img src="c.r.e/New folder/keren.jpg" alt="pastor Alex" title="Pastors">
                   
                </a>
               <p class="username" >Pastor  Alex & pastor Keren</p>

            </div>

            <!-- Column 2  -->
            <div class="gallery-column">
                <a href="https://www.facebook.com/profile.php?id=100064814075716&__tn__=%3C" target="_blank">
                    <img src="c.r.e/New folder/pastor alex.jpg" alt="pastor Alex" title="Pastors Alex">                   
                </a>
            <p class="username">pastor Alex </p>

            </div>

            <!-- Column 3  -->
            <div class="gallery-column">

                    <img src="c.r.e/New folder/pastor.jpg" alt="pastor" title="Pastors">
                    <p class="username">pastor Alex in worship</p>

            </div>

        </div>
        
    </div>

    <hr style="margin-top: 30px; margin-bottom: 30px;">

    <!-- Second Image Section -->
    <div>
        <img class="second-church-img" src="c.r.e/654809850_2862452083963293_5404103150086543061_n.jpg" alt="CRE Workers">
         
        <h2>Beloved Church Workers (C.R.E Family)</h2> 
        <p>
            It is with great joy and gratitude that we welcome you to this Church. 
            We are truly excited to see all of you in church—not just as workers, but as members 
            of one spiritual C.R.E family, called to serve together in harmony.
        </p>
    </div>

    <div class="clear-float"></div>

</body>
</html>
