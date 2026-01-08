<!DOCTYPE html>
<html lang="en">
<head>
<title>syawalbhri | Get To Know Me</title>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">

<link rel="stylesheet" href="https://www.w3schools.com/w3css/5/w3.css">
<link rel="stylesheet" href="https://fonts.googleapis.com/css?family=Lato">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/4.7.0/css/font-awesome.min.css">
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600&family=Montserrat:wght@500&display=swap" rel="stylesheet">


<style>
body,h1,h2,h3,h4,h5,h6 {font-family: "Lato", monospace;}
body, html {
  height: 100%;
  color: #777;
  line-height: 1.8;
}
.italic-name {
  font-style: italic;
}


.bgimg-1 {
  background-image: url("background header.jpg");
  min-height: 100%;
}

.bgimg-2 {
  background-image: url("ariana grande.jpg");
  min-height: 60px;
}

.bgimg-3 {
  background-image: url("contact.jpg");
  min-height: 400px;
}

.bgimg-1, .bgimg-2, .bgimg-3 {
  background-attachment: fixed;
  background-position: center;
  background-repeat: no-repeat;
  background-size: cover;
}

/* Skills bar custom colors */
.bar-basic {
  width: 80%;
  background-color: #9b59b6; /* purple */
  color: white;
  text-align: center;
  padding: 5px 0;
}

.bar-video {
  width: 75%;
  background-color: #e91e63; /* pink */
  color: white;
  text-align: center;
  padding: 5px 0;
}

.bar-comm {
  width: 85%;
  background-color: #3498db; 
  color: white;
  text-align: center;
  padding: 5px 0;
}

/* Education section background */
.education-bg {
  background-color: #d6c1f2; 
  padding: 40px 20px;
  border-radius: 10px; 
}

/* About Me section background soft purple */
.about-bg {
  background-color: #e8e0f8; 
  padding: 40px 20px;
  border-radius: 10px;
}


@media only screen and (max-device-width: 1600px) {
  .bgimg-1, .bgimg-2, .bgimg-3 {
    background-attachment: scroll;
    min-height: 400px;
  }
}
</style>
</head>

<body>

<!-- NAVIGATION -->
<div class="w3-top">
<div class="w3-bar
.w3-bar, .w3-bar a {
  font-family: 'Montserrat';
  letter-spacing: 10px;
}
w3-purple">

    <a href="#home" class="w3-bar-item w3-button">HOME</a>
    <a href="#about" class="w3-bar-item w3-button">ABOUT</a>
    <a href="#education" class="w3-bar-item w3-button">EDUCATION</a>
    <a href="#skills" class="w3-bar-item w3-button">SKILLS</a>
    <a href="#media" class="w3-bar-item w3-button">MEDIA</a>
    <a href="#contact" class="w3-bar-item w3-button">CONTACT</a>
  </div>
</div>

<!-- HEADER -->
<div class="bgimg-1 w3-display-container w3-opacity-min" id="home">
  <div class="w3-display-middle w3-center" style="display: flex; flex-direction: column; align-items: center;">
    
    <h1 class="w3-text-white w3-animate-opacity" style="margin-bottom: 20px;">syawalbhri</h1>
    <p class="w3-text-white" style="margin-top: 50px;"><em>slayyy baddieee</em></p>
    
    <img src="syawal mask.jpg" style="height:200px; border-radius:80%;" alt="Syawal Mask">

    <span class="w3-center w3-padding-large w3-purple w3-xlarge w3-wide w3-animate-opacity italic-name" style="margin-top: 20px;">
      syawalbhri
    </span>
  </div>
</div>


<!-- ABOUT -->
<div class="w3-content w3-container w3-padding-64 about-bg" id="about">
  <h3 class="w3-center">ABOUT ME</h3>

  <div class="w3-row">
    <div class="w3-col m6 w3-center">
      <img src="sy_IMCo.jpg" class="w3-round w3-image" style="max-width:300px;">
    </div>

    <div class="w3-col m6">
      <p>
        Hi! My name is Muhammad Syawal Bin Bahari and you can call me Syawal.
        I am 21 years old and currently pursuing my Diploma in Information Management
        at Universiti Teknologi MARA (UiTM), Rembau Campus.
      </p>
      <p>
        Instagram:
        <a href="https://instagram.com/syawalbhri">@syawalbhri</a><br>
        TikTok:
        <a href="https://tiktok.com/@syawalbhri">@syawalbhri</a>
      </p>
    </div>
  </div>
</div>

<!-- EDUCATION -->
<div class="w3-content w3-container w3-padding-64 education-bg" id="education">
  <h3 class="w3-center">EDUCATION</h3>
  <p>
     <div class="w3-row">
    <div class="w3-col m6 w3-center">
      <img src="syawal beach.jpg" class="w3-round w3-image" style="max-width:300px;">
    </div>

      <p>
    <b>SMK Abdul Jalil</b> (2018–2022)<br>
    SPM – 5A
  </p>
  <p>
    <b>Universiti Teknologi MARA (UiTM)</b><br>
    Diploma in Information Management
  </p>
</div>

<!-- SKILLS -->
<div class="w3-content w3-container w3-padding-64" id="skills">
  <h3 class="w3-center">SKILLS</h3>

  <p class="w3-wide">Basic</p>
  <div class="w3-light-grey">
    <div class="bar-basic">Basic</div>
  </div>

  <p class="w3-wide">Digital Video Editing</p>
  <div class="w3-light-grey">
    <div class="bar-video">Intermediate</div>
  </div>

  <p class="w3-wide">Communication Skills</p>
  <div class="w3-light-grey">
    <div class="bar-comm">Good</div>
  </div>
</div>


<!-- MEDIA -->
<div class="bgimg-2 w3-display-container w3-opacity-min">
  <div class="w3-display-middle">
    <span class="w3-xxlarge w3-text-white">MEDIA</span>
  </div>
</div>

<div class="w3-content w3-container w3-padding-64" id="media">
  <p class="w3-center">
      <iframe data-testid="embed-iframe" style="border-radius:12px" src="https://open.spotify.com/embed/track/1UrwJzlNC2oaTlxj1OZmcu?utm_source=generator" width="100%" height="352" frameBorder="0" allowfullscreen="" allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture" loading="lazy"></iframe>
      🎵 Listen Twilight Zone on Spotify
    </a>
  </p>
</div>

<!-- CONTACT -->
<div class="bgimg-3 w3-display-container w3-opacity-min">
  <div class="w3-display-middle">
    <span class="w3-xxlarge w3-text-white">CONTACT</span>
  </div>
</div>

<div class="w3-content w3-container w3-padding-64" id="contact">
  <p class="w3-center">
    📍 Kampung Batu 14, Hulu Langat, Selangor <br>
    📧 Email: 2023658664@student.uitm.edu.my <br>
    📱 Instagram & TikTok: @syawalbhri <br>
    📞 Phone Number: 012-328 7426
  </p>
</div>

<!-- FOOTER -->
<footer class="w3-center w3-black w3-padding-32">
  <p> ❤️ Muhammad Syawal Bin Bahari ❤️ </p>
  2023658664
</footer>

</body>
</html>
