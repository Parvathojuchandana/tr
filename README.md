<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Fast Food Restaurant</title>
    <link rel="stylesheet" href="code.css">
    <!-- <link href="https://fonts.googleapis.com/css2?family=Allura&family=Great+Vibes&family=Montserrat:wght@400;600;700&family=Open+Sans:wght@300;400;600&display=swap" rel="stylesheet"> -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
</head>
<body>

    <header class="header">
        <div class="container">
            <div class="logo">Fean</div>
            <nav class="navbar">
                <ul>
                    <li><a href="#">HOME</a></li>
                    <li><a href="#">MENU</a></li>
                    <li><a href="#">ABOUT</a></li>
                    <li><a href="#">BOOK TABLE</a></li>
                </ul>
            </nav>
            <div class="header-icons">
                <i class="fas fa-search"></i>
                <i class="fas fa-shopping-cart"></i>
                <button class="header-btn">ORDER NOW</button>
            </div>
        </div>
    </header>

    <div>
        <section class="hero-section">
            <div class="container hero-content">
                <div class="hero-text">
                    <h1>Fast Food Restaurant</h1>
                    <p>
                        Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam.
                    </p>
                    <button class="hero-btn">
                        <span>ORDER NOW</span>
                        <i class="fas fa-arrow-right"></i>
                    </button>
                </div>
                <div class="hero-image">
                    </div>
            </div>
        </section>

        <section class="offers-section">
            <div class="container offers-grid">
                <div class="offer-card">
                    <img src="./main.jpeg" alt="Tasty Thursday Offer" class="offer-img">
                    <div class="offer-details">
                        <h4>Tasty Thursday</h4>
                        <p>20% OFF</p>
                        <button class="offer-btn">ORDER NOW</button>
                    </div>
                </div>
                <div class="offer-card">
                    <img src="./WhatsApp Image 2025-08-11 at 8.31.42 AM.jpeg" alt="Pizza Days Offer" class="offer-img">
                    <div class="offer-details">
                        <h4>Pizza Days</h4>
                        <p>15% OFF</p>
                        <button class="offer-btn">ORDER NOW</button>
                    </div>
                </div>
            </div>
        </section>

        <section class="menu-section">
            <div class="container">
                <h2 class="menu-title">Our Menu</h2>
                <div class="menu-categories">
                    <span class="active">Burger</span>
                    <span>Pizza</span>
                    <span>Pasta</span>
                    <span>Fries</span>
                </div>
                <div class="menu-items">
                    <div class="menu-item-card"></div>
                    <div class="menu-item-card"></div>
                    <div class="menu-item-card"></div>
                </div>
            </div>
        </section>
    </div>
    <section class="hero-section">
        <div class="container">
            <div class="hero-content">
                <div class="hero-image">
                    <img src="./WhatsApp Image 2025-08-11 at 8.32.52 AM.jpeg" alt="Burger">
                </div>
                <div class="hero-text">
                    <h2>We Are Feane</h2>
                    <p>There are many variations of passages of Lorem Ipsum available, but the majority have suffered alteration in some form, by injected humour, or randomised words which don't look even slightly believable. If you are going to use a passage of Lorem Ipsum, you need to be sure there isn't anything embarrassing hidden in the middle of text.</p>
                    <a href="#" class="btn-order">Order Now</a>
                </div>
            </div>
        </div>
    </section>

    <section class="book-table-section">
        <div class="container">
            <h2>Book A Table</h2>
            <div class="booking-content">
                <div class="booking-form">
                    <form action="#">
                        <input type="text" placeholder="Your Name">
                        <input type="text" placeholder="Phone Number">
                        <input type="email" placeholder="Your Email">
                        <select>
                            <option>How many persons?</option>
                        </select>
                        <input type="date">
                        <button type="submit" class="btn-book">Book Now</button>
                    </form>
                </div>
                <div class="booking-map">
                    <iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3153.210609367466!2d144.96305761531776!3d-37.81734267975109!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x6ad642b58d9e7b27%3A0x5045675218d2d60!2sMelbourne%20VIC%2C%20Australia!5e0!3m2!1sen!2sin!4v1628766157813!5m2!1sen!2sin" width="600" height="450" style="border:0;" allowfullscreen="" loading="lazy"></iframe>
                </div>
            </div>
        </div>
    </section>

    <section class="customer-reviews-section">
        <div class="container">
            <h2>What Says Our Customers</h2>
            <div class="reviews-slider">
                <div class="review-card">
                    <div class="review-text">
                        <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam.</p>
                    </div>
                    <div class="review-author">
                        <div class="author-image">
                            <img src="./WhatsApp Image 2025-08-11 at 8.38.06 AM.jpeg" alt="User">
                        </div>
                        <div class="author-info">
                            <h5>Moina Mitchell</h5>
                            <span>magna aliqua</span>
                        </div>
                    </div>
                </div>
                </div>
        </div>
    </section>

    <footer class="main-footer">
        <div class="container">
            <div class="footer-grid">
                <div class="footer-item">
                    <h5>Contact Us</h5>
                    <p><i class="fa fa-map-marker"></i> Location</p>
                    <p><i class="fa fa-phone"></i> Call: +01 1234567890</p>
                    <p><i class="fa fa-envelope"></i> demo@gmail.com</p>
                </div>
                <div class="footer-item">
                    <h5>Feane</h5>
                    <p>Necessary, making this the first true generator on the Internet. It uses a dictionary of over 200 Latin words, combined with a handful of model sentence structures, to generate Lorem Ipsum which looks reasonable.</p>
                    <div class="social-links">
                        <a href="#"><i class="fab fa-facebook"></i></a>
                        <a href="#"><i class="fab fa-twitter"></i></a>
                        <a href="#"><i class="fab fa-linkedin"></i></a>
                        <a href="#"><i class="fab fa-instagram"></i></a>
                    </div>
                </div>
                <div class="footer-item">
                    <h5>Opening Hours</h5>
                    <p>Everyday</p>
                    <p>10.00 Am -10.00 Pm</p>
                </div>
            </div>
        </div>
        <div class="footer-bottom">
            <p>&copy; 2025 All Rights Reserved By Free Html Templates</p>
            <p>Distributed By Themewagon</p>
        </div>
    </footer>

</body>
</html>
</body>
</html>
