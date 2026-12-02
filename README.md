
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>WEB DESIGNER CREATOR | Pritpal Singh</title>

<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">

<style>
*{margin:0;padding:0;box-sizing:border-box;scroll-behavior:smooth}
body{font-family:Inter,Arial;background:#080d1b;color:white}
:root{--blue:#568aff;--purple:#a36aff;--muted:#aab4cc}

header{
position:sticky;top:0;z-index:100;
background:#0d1428;
padding:20px 6%;
display:flex;justify-content:space-between;align-items:center;
border-bottom:1px solid #ffffff18;
}
.logo{font-weight:900;font-size:20px}
.logo span{color:#70a0ff}

nav{display:flex;gap:20px;align-items:center}
nav a{color:#cbd3e8;text-decoration:none;font-size:13px}
nav a:hover{color:#70a0ff}
.menu-btn{display:none}

section{padding:85px 7%;scroll-margin-top:75px}
.tag{color:#85aaff;letter-spacing:3px;font-size:12px;font-weight:800}
h1{font-size:55px;line-height:1.15;margin:20px 0}
h2{font-size:35px;margin:15px 0}
h3{color:#9bb8ff;margin:15px 0}
.gradient{
background:linear-gradient(90deg,#62a1ff,#c07aff);
background-clip:text;color:transparent;
}
p{color:var(--muted);line-height:1.9}
.hero{
min-height:600px;
display:grid;grid-template-columns:1.1fr .9fr;
align-items:center;gap:45px;
background:radial-gradient(circle at 80% 30%,#283d78 0%,#080d1b 50%);
}
.hero img{width:100%;border-radius:22px}
.btn{
display:inline-block;padding:14px 23px;
background:linear-gradient(120deg,#548bff,#a16aff);
color:white;text-decoration:none;border-radius:8px;
font-weight:700;border:0;cursor:pointer;margin:15px 8px 0 0;
}
.btn-outline{background:transparent;border:1px solid #6e95ff}
.cards{
display:grid;grid-template-columns:repeat(auto-fit,minmax(230px,1fr));
gap:22px;margin-top:35px;
}
.card{
background:#111a30;border:1px solid #ffffff15;
border-radius:17px;padding:23px;transition:.3s;
}
.card:hover{transform:translateY(-6px);border-color:#6996ff}
.card img{width:100%;height:170px;object-fit:cover;border-radius:10px}
.card p{font-size:14px}
.center{text-align:center}
.price{font-size:38px;color:#8baeff;font-weight:900;margin:15px 0}
.old{text-decoration:line-through;color:#8792aa;font-size:15px}
.offer{color:#65e8b4;font-weight:bold}
ul{padding-left:20px;color:var(--muted);line-height:2}
.info{
background:#111a30;padding:30px;border-radius:17px;
margin-top:25px;
}
input,textarea,select{
width:100%;padding:14px;margin:9px 0;
background:#101a30;color:white;
border:1px solid #344363;border-radius:8px;
}
textarea{height:120px}
form{max-width:600px;margin:30px auto;text-align:left}
footer{background:#0d1428;padding:40px 7%;text-align:center;line-height:2}
footer strong{color:#fff}
hr{border:0;border-top:1px solid #ffffff15;margin-top:45px}

@media(max-width:850px){
header{flex-wrap:wrap}
.menu-btn{display:block;background:#243354;color:white;border:0;padding:10px;border-radius:7px}
nav{display:none;width:100%;padding:20px 0;flex-wrap:wrap}
nav.show{display:flex}
nav a{padding:5px}
.hero{grid-template-columns:1fr}
h1{font-size:40px}
section{padding:65px 6%}
h2{font-size:29px}
}
</style>
</head>

<body>

<header>
<div class="logo">WEB DESIGNER <span>CREATOR.</span></div>
<button class="menu-btn" onclick="document.querySelector('nav').classList.toggle('show')">☰</button>
<nav>
<a href="#home">Home</a>
<a href="#business">Business</a>
<a href="#services">Services</a>
<a href="#portfolio">Portfolio</a>
<a href="#pricing">Pricing</a>
<a href="#about">About</a>
<a href="#contact">Contact</a>
</nav>
</header>

<!-- 1 HOME -->
<section class="hero" id="home">
<div>
<div class="tag">WELCOME TO WEB DESIGNER CREATOR</div>
<h1>We Build Your <span class="gradient">Digital Future.</span></h1>
<p>Creative Website Design & Mobile App Development. Give your business a powerful digital identity with modern technology.</p>
<a href="#contact" class="btn">Order Your Project →</a>
<a href="#services" class="btn btn-outline">Explore Services</a>
</div>
<img src="https://images.unsplash.com/photo-1460925895917-afdab827c52f?w=1000" alt="Digital workspace">
</section>

<!-- 2 BUSINESS -->
<section id="business">
<div class="center">
<div class="tag">OUR BUSINESS</div>
<h2>Grow Your Business Online</h2>
<p>We help businesses create their online identity through professional digital solutions.</p>
</div>
<div class="cards">
<div class="card"><h3>Business Websites</h3><p>Show your company, services and products online.</p></div>
<div class="card"><h3>Digital Branding</h3><p>Build a memorable identity for your business.</p></div>
<div class="card"><h3>Startup Solutions</h3><p>Bring your new business idea to the digital world.</p></div>
</div>
</section>

<!-- 3 SERVICES -->
<section id="services">
<div class="center">
<div class="tag">WHAT WE OFFER</div>
<h2>Our Professional Services</h2>
<p>Digital solutions made for your ideas.</p>
</div>
<div class="cards">
<div class="card">
<img src="https://images.unsplash.com/photo-1547658719-da2b51169166?w=600" alt="Website development">
<h3>Web Development</h3>
<p>Professional, responsive and modern websites.</p>
<a href="#web" class="btn">Explore</a>
</div>
<div class="card">
<img src="https://images.unsplash.com/photo-1512941937669-90a1b58e7e9c?w=600" alt="App development">
<h3>App Development</h3>
<p>Mobile application development solutions.</p>
<a href="#app" class="btn">Explore</a>
</div>
<div class="card">
<img src="https://images.unsplash.com/photo-1558655146-9f40138edfeb?w=600" alt="UI UX">
<h3>UI/UX Design</h3>
<p>Beautiful and easy-to-use interfaces.</p>
<a href="#uiux" class="btn">Explore</a>
</div>
</div>
</section>

<!-- 4 WEB -->
<section id="web">
<div class="hero">
<div>
<div class="tag">WEBSITE DEVELOPMENT</div>
<h2>Professional <span class="gradient">Web Design</span></h2>
<p>Create a professional online identity for your business.</p>
<ul>
<li>Business websites</li>
<li>Personal portfolio websites</li>
<li>Landing pages</li>
<li>Responsive mobile layouts</li>
<li>Modern website design</li>
</ul>
<div class="price">₹5,000 <span class="old">₹6,000</span></div>
<a href="#contact" class="btn">Order Website</a>
</div>
<img src="https://images.unsplash.com/photo-1498050108023-c5249f4df085?w=900" alt="Web development">
</div>
</section>

<!-- 5 APP -->
<section id="app">
<div class="hero">
<div>
<div class="tag">MOBILE APP DEVELOPMENT</div>
<h2>Build Your <span class="gradient">Own App</span></h2>
<p>Turn your mobile application idea into a digital product.</p>
<ul>
<li>App interface design</li>
<li>Business application concepts</li>
<li>Mobile application development</li>
<li>Custom app solutions</li>
<li>Modern user experience</li>
</ul>
<div class="price">₹8,000 <span class="old">₹10,000</span></div>
<a href="#contact" class="btn">Order App</a>
</div>
<img src="https://images.unsplash.com/photo-1551650975-87deedd944c3?w=900" alt="App design">
</div>
</section>

<!-- 6 UI UX -->
<section id="uiux">
<div class="center">
<div class="tag">CREATIVE EXPERIENCE</div>
<h2>UI / UX Designing</h2>
<p>Attractive and user-friendly digital experiences.</p>
</div>
<div class="cards">
<div class="card"><img src="https://images.unsplash.com/photo-1559028012-481c04fa702d?w=600" alt="UI design"><h3>Website UI</h3><p>Modern website layouts.</p></div>
<div class="card"><img src="https://images.unsplash.com/photo-1551650975-87deedd944c3?w=600" alt="Mobile design"><h3>App UI</h3><p>Creative mobile screen designs.</p></div>
<div class="card"><img src="https://images.unsplash.com/photo-1558655146-9f40138edfeb?w=600" alt="Creative design"><h3>Creative Graphics</h3><p>Visual design concepts.</p></div>
</div>
</section>

<!-- 7 ECOMMERCE -->
<section id="ecommerce">
<div class="hero">
<div>
<div class="tag">ONLINE STORE</div>
<h2>Start Your <span class="gradient">E-Commerce Business</span></h2>
<p>Create an online store and showcase your products to customers.</p>
<ul>
<li>Product display</li>
<li>Shopping website design</li>
<li>Product categories</li>
<li>Mobile responsive design</li>
<li>Order enquiry features</li>
</ul>
<a href="#contact" class="btn">Build My Store</a>
</div>
<img src="https://images.unsplash.com/photo-1556742049-0cfed4f6a45d?w=900" alt="Online store">
</div>
</section>

<!-- 8 PORTFOLIO -->
<section id="portfolio">
<div class="center">
<div class="tag">OUR DESIGN GALLERY</div>
<h2>Creative Portfolio</h2>
<p>Visual examples and design inspiration. These are not claimed client projects.</p>
</div>
<div class="cards">
<div class="card"><img src="https://images.unsplash.com/photo-1467232004584-a241de8bcf5d?w=600" alt="Website"><h3>Website Concept</h3></div>
<div class="card"><img src="https://images.unsplash.com/photo-1519389950473-47ba0277781c?w=600" alt="Technology"><h3>Technology</h3></div>
<div class="card"><img src="https://images.unsplash.com/photo-1551650975-87deedd944c3?w=600" alt="Mobile app"><h3>Mobile App</h3></div>
<div class="card"><img src="https://images.unsplash.com/photo-1460925895917-afdab827c52f?w=600" alt="Dashboard"><h3>Business Dashboard</h3></div>
</div>
</section>

<!-- 9 PROCESS -->
<section id="process">
<div class="center">
<div class="tag">HOW WE WORK</div>
<h2>Our Working Process</h2>
</div>
<div class="cards">
<div class="card"><h3>01. Discussion</h3><p>Understand your business idea.</p></div>
<div class="card"><h3>02. Planning</h3><p>Plan the project and requirements.</p></div>
<div class="card"><h3>03. Design</h3><p>Create the visual layout.</p></div>
<div class="card"><h3>04. Development</h3><p>Build the digital project.</p></div>
<div class="card"><h3>05. Review</h3><p>Review the project with you.</p></div>
<div class="card"><h3>06. Delivery</h3><p>Deliver the agreed project.</p></div>
</div>
</section>

<!-- 10 PRICING -->
<section id="pricing">
<div class="center">
<div class="tag">SPECIAL OFFER</div>
<h2>Our Affordable Pricing</h2>
<p>Introductory discounted prices.</p>
</div>
<div class="cards">
<div class="card center">
<h3>Website Designing</h3>
<p class="old">₹6,000</p>
<div class="price">₹5,000</div>
<p class="offer">SAVE ₹1,000</p>
<ul>
<li>Professional website design</li>
<li>Mobile responsive layout</li>
<li>Contact section</li>
<li>Modern design</li>
</ul>
<a href="#contact" class="btn" onclick="document.getElementById('service').value='Website Designing - ₹5,000'">Order Now</a>
</div>
<div class="card center">
<h3>App Development</h3>
<p class="old">₹10,000</p>
<div class="price">₹8,000</div>
<p class="offer">SAVE ₹2,000</p>
<ul>
<li>App project development</li>
<li>Modern interface</li>
<li>Mobile application design</li>
<li>Project consultation</li>
</ul>
<a href="#contact" class="btn" onclick="document.getElementById('service').value='App Development - ₹8,000'">Order Now</a>
</div>
</div>
<p class="center" style="margin-top:25px;font-size:12px">Final price and included features depend on the agreed project scope. Domain, hosting and third-party services may cost extra.</p>
</section>

<!-- 11 ABOUT + WHY US -->
<section id="about">
<div class="center">
<div class="tag">ABOUT THE FOUNDER</div>
<h2>Meet <span class="gradient">Pritpal Singh</span></h2>
<p>Founder & Developer of WEB DESIGNER CREATOR.</p>
</div>
<div class="hero">
<div class="info">
<h2>Our Mission</h2>
<p>Our mission is to help businesses and individuals build their digital identity with creative and modern solutions.</p>
<h3>Why Choose Us?</h3>
<ul>
<li>Creative design ideas</li>
<li>Affordable introductory pricing</li>
<li>Mobile-friendly layouts</li>
<li>Direct communication</li>
<li>Custom project discussions</li>
</ul>
</div>
<img src="https://images.unsplash.com/photo-1521737711867-e3b97375f902?w=900" alt="Creative workspace">
</div>
</section>

<!-- 12 FAQ + CONTACT -->
<section id="contact">
<div class="center">
<div class="tag">HAVE A PROJECT IN MIND?</div>
<h2>Let's Build Something <span class="gradient">Amazing</span></h2>
<p>Fill in your details. We will receive your enquiry through WhatsApp.</p>
</div>

<div class="cards">
<div class="card">
<h3>Frequently Asked Questions</h3>
<p><b>Website price?</b><br>Introductory price ₹5,000.</p>
<p><b>App price?</b><br>Introductory price ₹8,000.</p>
<p><b>How to order?</b><br>Fill in the form and send your enquiry.</p>
<p><b>Custom projects?</b><br>Contact us for a project estimate.</p>
</div>

<div class="card">
<h3>Contact Details</h3>
<p>Founder: Pritpal Singh</p>
<p>Phone: 9876059968</p>
<p>Email: akki15885@gmail.com</p>
<a class="btn" href="tel:9876059968">Call Now</a>
<a class="btn" href="mailto:akki15885@gmail.com">Email Us</a>
</div>
</div>

<form id="contactForm">
<input id="name" placeholder="Your Full Name" required>
<input id="phone" type="tel" placeholder="Your Contact Number" required>
<input id="businessName" placeholder="Your Business Name">
<select id="service" required>
<option value="">Choose Your Service</option>
<option>Website Designing - ₹5,000</option>
<option>App Development - ₹8,000</option>
<option>UI/UX Design</option>
<option>E-Commerce Website</option>
<option>Other Project</option>
</select>
<textarea id="message" placeholder="Tell us about your project"></textarea>
<button class="btn" type="submit">Send Enquiry on WhatsApp →</button>
</form>
</section>

<footer>
<strong>WEB DESIGNER CREATOR</strong>
<p>Founder & Developer: Pritpal Singh</p>
<p>9876059968 | akki15885@gmail.com</p>
<p>© 2026 All Rights Reserved.</p>
<a href="#home" style="color:#83aaff">↑ Back to Top</a>
</footer>

<script>
document.getElementById('contactForm').addEventListener('submit',function(e){
e.preventDefault();

const name=document.getElementById('name').value;
const phone=document.getElementById('phone').value;
const business=document.getElementById('businessName').value;
const service=document.getElementById('service').value;
const message=document.getElementById('message').value;

const text=`NEW CUSTOMER ENQUIRY
Name: ${name}
Phone: ${phone}
Business: ${business}
Service: ${service}
Message: ${message}`;

window.open('https://wa.me/919876059968?text='+encodeURIComponent(text),'_blank');
});
</script>

</body>
</html>
