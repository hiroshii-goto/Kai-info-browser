
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>MY INFO! | Personal Browser</title>

<style>
* {
  box-sizing: border-box;
  scroll-behavior: smooth;
}

body {
  margin: 0;
  font-family: Georgia, serif;
  color: #edf7ff;

  /* SECOND PICTURE: BACKGROUND */
  background:
    linear-gradient(
      rgba(3, 8, 30, 0.55),
      rgba(3, 8, 30, 0.78)
    ),
    url("1000007266.jpg");

  background-size: cover;
  background-position: center;
  background-attachment: fixed;
}

/* FIRST PICTURE: BANNER */

header {
  height: 320px;

  background:
    linear-gradient(
      transparent,
      rgba(2, 8, 28, 0.85)
    ),
    url("1000007265.jpg");

  background-size: cover;
  background-position: center;

  display: flex;
  flex-direction: column;
  justify-content: flex-end;
  align-items: center;

  padding: 35px 15px;
  text-align: center;

  border-bottom: 2px solid #48cfff;
}

header h1 {
  font-size: 55px;
  letter-spacing: 8px;
  margin: 0;
  color: #ffffff;

  text-shadow:
    0 0 12px #168cff,
    0 0 25px #8b5cff;
}

header p {
  color: #b9f3ff;
  letter-spacing: 4px;
}

/* NAVIGATION */

nav {
  position: sticky;
  top: 0;
  z-index: 10;

  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 10px;

  padding: 15px;

  background: rgba(3, 12, 35, 0.95);
  backdrop-filter: blur(12px);

  border-bottom: 1px solid #347fbd;
}

nav a {
  color: #d8f8ff;
  text-decoration: none;

  padding: 9px 14px;

  border: 1px solid #347fbd;
  border-radius: 20px;

  transition: 0.3s;
}

nav a:hover {
  background: #174b85;
  color: white;
  box-shadow: 0 0 12px #00cfff;
}

/* MAIN CONTENT */

main {
  width: 90%;
  max-width: 1000px;
  margin: 35px auto;
}

.intro {
  text-align: center;
  padding: 30px;

  background: rgba(3, 13, 38, 0.88);

  border: 1px solid #50cfff;
  border-radius: 18px;

  margin-bottom: 25px;
}

.intro h2 {
  color: #72e5ff;
  font-size: 30px;
}

/* INFORMATION CARDS */

.container {
  display: grid;
  grid-template-columns: repeat(
    auto-fit,
    minmax(240px, 1fr)
  );

  gap: 20px;
}

.card {
  padding: 25px;

  background: rgba(4, 12, 35, 0.90);

  border: 1px solid #8064d9;
  border-radius: 16px;

  backdrop-filter: blur(8px);

  box-shadow: 0 8px 25px rgba(0,0,0,0.3);

  transition: 0.3s;
}

.card:hover {
  transform: translateY(-5px);
  border-color: #65eaff;
  box-shadow: 0 0 18px rgba(65,190,255,0.3);
}

.card h2 {
  color: #83eaff;
  border-bottom: 1px solid #594eaa;
  padding-bottom: 10px;
}

.card p,
.card li {
  line-height: 1.8;
}

.tag {
  display: inline-block;
  padding: 7px 12px;
  margin: 4px;

  background: rgba(102, 83, 190, 0.35);
  border: 1px solid #a38bff;
  border-radius: 20px;
}

/* FOOTER */

footer {
  text-align: center;
  padding: 25px;

  background: rgba(2, 9, 28, 0.95);

  border-top: 1px solid #48cfff;
  color: #bdeeff;
}

@media(max-width: 600px) {
  header {
    height: 240px;
  }

  header h1 {
    font-size: 37px;
    letter-spacing: 5px;
  }

  nav {
    gap: 6px;
  }

  nav a {
    font-size: 12px;
    padding: 8px 10px;
  }
}
</style>
</head>

<body>

<!-- BANNER -->
<header>
  <h1>MY INFO!</h1>
  <p> Hello there </p>
</header>

<!-- NAVIGATION -->
<nav>
  <a href="#greeting">Home</a>
  <a href="#about">About Me</a>
  <a href="#hobbies">Hobbies</a>
  <a href="#favorites">Favorites</a>
  <a href="#birthday">Birthday</a>
</nav>

<main>

<!-- GREETING -->
<div class="intro" id="greeting">
  <h2>Welcome to My Personal Page!</h2>

  <p>
   Name's Kaizen/Kai! ima  student who is very different than others way. I know you are like not interested about me but here is the info about me especially public that I'm comfortable with but I'm 100% more anonymous other things so please respect the privacy reason but this is my interests and hobbies about me! 
- かい  </p>

  <p>Thank you for reading! ✦</p>
</div>

<div class="container">

  <!-- ABOUT ME -->
  <section class="card" id="about">
    <h2>✦ About Me</h2>

    <p><b>Name:</b> [Mikyle]</p>
    <p><b>Nickname:</b> [Kylee]</p>
    <p><b>Personality:</b> [Not used on Romance in real life] <p><b>Country:</b> [Saudi Arabia]</p>
    <p><b>About:</b> [Myself is that Im not used to be a Filipino person that how I don't like it very much so I chooses myself rather not to say. especially I'm more different on different cultures especially nationalities.]</p>
  </section>

  <!-- HOBBIES -->
  <section class="card" id="hobbies">
    <h2>✦ My Hobbies</h2>

    <ul>
      <li>[Drawings (especially commissions) ]</li>
      <li>[Animating (I get 100% Busy]</li>
      <li>[Travelling countries/places]</li>
      <li>[Doing martial arts]</li>
    </ul>
  </section>

  <!-- FAVORITES -->
  <section class="card" id="favorites">
    <h2>✦ My Favorites</h2>

    <p><b>Color:</b> [Red,Blue,purple]</p>
    <p><b>Food:</b> [Tempura/Matcha]</p>
    <p><b>Animal:</b> [Dragon/Snake (reptiles) ]</p>
    <p><b>Anime:</b> [Jujutsu Kaisen/Demon slayer ]</p>
    <p><b>Music:</b> [Cyber city pop themed ]</p>
    <p><b>Place:</b> [any but only Rich Cities especially Cyberpunk]</p>
  </section>

  <!-- BIRTHDAY -->
  <section class="card" id="birthday">
    <h2>✦ Birthday</h2>

    <p><b>Birthday:</b> [21 2012]</p>
    <p><b>Zodiac:</b> [Pisces/Dragon]</p>
    <p><b>Birth Month:</b> [February]</p>
  </section>

  <!-- MORE ABOUT -->
  <section class="card">
    <h2>✦ More About Me</h2>

    <p><b>Dream:</b> [Trying my best to escape the country to go to Japan for new life and peace (Not just only Common things there) ]</p>
    <p><b>Goal:</b> [Survive this chaotic place ]</p>
    <p><b>Dream Destination:</b> [making more commissions rather than being shy especially just a gift request]</p>
  </section>

  <!-- INTERESTS -->
  <section class="card">
    <h2>✦ My Interests</h2>

    <span class="tag">[Cultures]</span>
    <span class="tag">[Science/History]</span>
    <span class="tag">[Animating]</span>
    <span class="tag">[Travelling Expensive places]</span>
  </section>

</div>
</main>

<footer>
  <p>MY INFO! ✦ Personal Website</p>
  <p>Designed with a neon city aesthetic.</p>
 Anyways note I hate people who hated/humiliated/left out especially the ones who treat me I'm dead the ones who are Out of this! 
</footer>

</body>
</html>
