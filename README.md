
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SneakerZone | Good Kicks Matter</title>

<link href="https://fonts.googleapis.com/css2?family=Bowlby+One+SC&family=DM+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">

<style>
* { margin:0; padding:0; box-sizing:border-box; }

body {
  background:#f7f7f3;
  color:#111;
  font-family:'DM Sans',sans-serif;
}

header {
  background:#080808;
  color:white;
  padding:22px 7%;
  display:flex;
  align-items:center;
  justify-content:space-between;
}

.logo {
  font-family:'Bowlby One SC',sans-serif;
  font-size:27px;
  letter-spacing:-1px;
}

.logo span { color:#35d8c5; }

nav a {
  color:white;
  text-decoration:none;
  margin-left:20px;
  font-size:12px;
  font-weight:700;
}

.hero {
  background:#101313;
  color:white;
  text-align:center;
  padding:100px 20px 110px;
  position:relative;
  overflow:hidden;
}

.hero:before {
  content:"";
  position:absolute;
  width:300px;
  height:300px;
  border:2px solid #35d8c5;
  border-radius:50%;
  opacity:.15;
  left:-120px;
  top:40px;
}

.hero small {
  color:#35d8c5;
  font-weight:800;
  letter-spacing:5px;
}

.hero h1 {
  font-family:'Bowlby One SC',sans-serif;
  font-size:clamp(48px,10vw,100px);
  line-height:1.05;
  margin:25px 0;
}

.hero h1 span { color:#35d8c5; }

.hero p {
  color:#c6c6c6;
  line-height:1.8;
  font-size:15px;
}

.button {
  display:inline-block;
  margin-top:30px;
  padding:16px 30px;
  background:#35d8c5;
  color:#080808;
  font-size:12px;
  font-weight:800;
  text-decoration:none;
  letter-spacing:1px;
  transition:.2s;
}

.button:hover { background:white; }

.section {
  padding:75px 7%;
}

.section-heading {
  text-align:center;
  margin-bottom:40px;
}

.section-heading small {
  color:#00a995;
  font-weight:800;
  letter-spacing:4px;
}

.section-heading h2 {
  font-family:'Bowlby One SC',sans-serif;
  font-size:38px;
  margin-top:12px;
}

.categories {
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
  gap:18px;
}

.category {
  background:#111;
  color:white;
  padding:45px 25px;
  min-height:190px;
  display:flex;
  flex-direction:column;
  justify-content:flex-end;
  border-bottom:5px solid #35d8c5;
}

.category h3 {
  font-family:'Bowlby One SC',sans-serif;
  font-size:23px;
  margin-bottom:8px;
}

.category p {
  color:#bbb;
  font-size:13px;
}

.shop {
  background:#e9eeeb;
  text-align:center;
}

.shop p {
  max-width:520px;
  margin:12px auto;
  color:#555;
  line-height:1.8;
}

.contact {
  background:#111;
  color:white;
  text-align:center;
}

.contact h2 {
  font-family:'Bowlby One SC',sans-serif;
  font-size:clamp(28px,5vw,46px);
}

.contact p {
  color:#bbb;
  margin-top:15px;
}

footer {
  background:#080808;
  color:#999;
  padding:25px 7%;
  text-align:center;
  font-size:12px;
}

footer strong { color:#35d8c5; }

@media(max-width:600px) {
  header { padding:18px 5%; }
  .logo { font-size:21px; }
  nav a { margin-left:10px; font-size:10px; }
  .hero { padding:85px 15px; }
  .section { padding:55px 6%; }
}
</style>
</head>

<body>

<header>
  <div class="logo">SNEAKER<span>ZONE</span></div>
  <nav>
    <a href="#collection">SHOP</a>
    <a href="#contact">CONTACT</a>
  </nav>
</header>

<section class="hero">
  <small>WELCOME TO SNEAKERZONE</small>
  <h1>GOOD KICKS<br><span>MATTER.</span></h1>
  <p>Fresh kicks. Timeless styles. Everyday comfort.<br>
  Find your next favourite pair.</p>
  <a href="#collection" class="button">EXPLORE THE COLLECTION ↗</a>
</section>

<section class="section" id="collection">
  <div class="section-heading">
    <small>FIND YOUR STYLE</small>
    <h2>THE COLLECTION</h2>
  </div>

  <div class="categories">
    <div class="category">
      <h3>THE CLASSICS.</h3>
      <p>Everyday styles that never miss.</p>
    </div>

    <div class="category">
      <h3>STREET STYLE.</h3>
      <p>Make every step count.</p>
    </div>

    <div class="category">
      <h3>FRESH DROPS.</h3>
      <p>Discover your next pair.</p>
    </div>
  </div>
</section>

<section class="section shop">
  <div class="section-heading">
    <small>YOUR NEXT PAIR AWAITS</small>
    <h2>SHOP SNEAKERZONE</h2>
  </div>
  <p>Browse our latest sneaker arrivals and get in touch with us to check available colours, sizes and prices.</p>
  <a class="button" href="https://wa.me/27814262305" target="_blank">
    SHOP VIA WHATSAPP ↗
  </a>
</section>

<section class="section contact" id="contact">
  <h2>LET'S TALK KICKS.</h2>
  <p>Have a question? We're just a message away.</p>
  <a class="button" href="https://wa.me/27814262305" target="_blank">
    MESSAGE US
  </a>
</section>

<footer>
  SNEAKERZONE · <strong>GOOD KICKS MATTER.</strong>
  <p style="margin-top:8px;">© 2026 SneakerZone. All rights reserved.</p>
</footer>

</body>
</html>
