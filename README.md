
<!DOCTYPE html>
<html lang="en">
<head>
    <style>
        /* Google Fonts */
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600&display=swap');

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  scroll-behavior: smooth;
}

body {
  font-family: 'Poppins', sans-serif;
  background-color: #f7f9fc;
  color: #333;
}

/* Header */
header {
  background: linear-gradient(135deg, #0072ff, #00c6ff);
  background: clip . . .mp 8px; ;
  color: white;
  text-align: center;
  padding: 70px 20px;
}

header h1 {
  font-size: 2.8rem;
}

header p {
  margin: 10px 0 20px;
  font-size: 1.2rem;
}

.btn {
  background-color: white;
  color: #0072ff;
  padding: 10px 25px;
  border-radius: 25px;
  text-decoration: none;
  font-weight: 600;
  transition: 0.3s;
}

.btn:hover {
  background-color: #0072ff;
  color: white;
  box-shadow: 0 0 10px rgba(0,0,0,0.2);
}

/* Navigation */
nav {
  background-color: #fff;
  box-shadow: 0 2px 8px rgba(0,0,0,0.05);
  position: sticky;
  top: 0;
  z-index: 999;
}

nav ul {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  list-style: none;
  padding: 10px 0;
}

nav li {
  margin: 0 15px;
}

nav a {
  text-decoration: none;
  color: #333;
  font-weight: 500;
  transition: 0.3s;
}

nav a:hover {
  color: #0072ff;
}

/* Sections */
.section {
  padding: 60px 20px;
  text-align: center;
}

.section h2 {
  color: #0072ff;
  margin-bottom: 20px;
  font-size: 1.8rem;
}

.content-box {
  background: #fff;
  padding: 25px;
  max-width: 900px;
  margin: 0 auto;
  border-radius: 15px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.05);
  text-align: left;
}

/* Grid Layout for Skills */
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
  gap: 15px;
}

.card {
  background: #0072ff;
  color: white;
  padding: 15px;
  text-align: center;
  border-radius: 10px;
  transition: 0.3s;
}

.card:hover {
  transform: translateY(-5px);
  background-color: #00c6ff;
}

/* Footer */
footer {
  background-color: #0072ff;
  color: white;
  text-align: center;
  padding: 20px 10px;
  margin-top: 40px;
}

@media (max-width: 600px) {
  header h1 {
    font-size: 2rem;
  }
  .section h2 {
    font-size: 1.5rem;
  }
}

    </style>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>PRABHAS RAJU</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
    
  <!-- Header Section -->
  <header>
    <div class="container">
      <h1><em>SARATH KUMAR.M</em></h1>
      <p>Full Stack Developer | Designer | Learner</p>
      <a href="#contact" class="btn">Contact Me</a>
    </div>
  </header>

  <!-- Navigation -->
  <nav>
    <ul style ="background-color: blue" ></style><a href="#info">

       <li><a href="#my profile">
        <button>
        <em>My Profile</em>
        </button>
    </a></li>
        <button>
    
      <li>
        <em> Personal information</em>
        </button>
      </a>
     </li>

      <li><a href="#objective">
        <button>
        <em>Career Objective</em>
        </button>
    </a></li>

      <li><a href="#education">
        <button>
        <em>Education</em>
        </button>
    </a></li>
      <li><a href="#skills">
        <button>
        <em>Technical Skills</em>
        </button>
    </a></li>
      <li><a href="#softskills">
        <button>
        <em>Soft Skills</em>
        </button>
    </a></li>
      <li><a href="#internship">
        <button>
        <em>Internship</em>            
        </button>
    </a></li>
      <li><a href="#achievements">
        <button>
        <em>Achievements</em>
    </button>
    </a></li>
      <li><a href="#conclusion">
        <button>
        <em>Conclusions</em>
        </button>
    </a></li>
    </ul>
  </nav>
<!-- Personal Information -->
  <section id="info" class="section">
  
    <div class="profile-card">


      <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    .profile-photo {
      width: 250px;
      height: 250px;
      border-radius: 100%;       /* make it circular */
      object-fit: cover;        /* crop the image nicely */
      border: 3px solid #4CAF50; /* optional border */
      box-shadow: 0 2px 8px rgba(0,0,0,0.2);
    }
  </style>
</head>
<body>
  <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Profile Photo Fullscreen</title>
  <style>
    /* Profile image style */
    .profile-photo {
      width: 150px;
      height: 150px;
      border-radius: 50%;
      cursor: pointer;
      transition: transform 0.3s;
    }
    .profile-photo:hover {
      transform: scale(1.05);
    }

    /* Fullscreen overlay */
    .overlay {
      display: none;
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background-color: rgba(0,0,0,0.8);
      justify-content: center;
      align-items: center;
    }

    .overlay img {
      width: 90%;
      max-width: 600px;
      border-radius: 10px;
    }
  </style>
</head>
<body>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Profile Photo Example</title>
</head>
<body>
  
</head>
<body>
<body>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Profile Photo</title>
  <style>
    .profile-photo {
      width: 150px;
      height: 150px;
      border-radius: 50%; /* makes it round */
      border: 3px solid #333; /* optional border */
      object-fit: cover; /* keeps image shape correct */
    }
  </style>
 <style>
    /* Profile image style */
    .profile-photo {
      width: 150px;
      height: 150px;
      border-radius: 50%;
      cursor: pointer;
      transition: transform 0.3s;
    }
    .profile-photo:hover {
      transform: scale(1.05);
    }

    /* Fullscreen overlay */
    .overlay {
      display: none;
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background-color: rgba(0,0,0,0.8);
      justify-content: center;
      align-items: center;
    }

    .overlay img {
      width: 90%;
      max-width: 600px;
      border-radius: 10px;
    }
  </style>
</head>
<body>
   <section id="info" class="section">
    <h2><em>MY PROFILE</em></h2>
    <div class="profile-card">



  <img src="Sarath kuamar.M.jpg" alt="My Profile Photo" class="profile-photo">


  <!-- Fullscreen overlay -->
  <div class="overlay" id="overlay">
    <img src="Sarath kuamar.M.jpg" alt="Profile Fullscreen">
  </div>

  <script>
    const profile = document.getElementById('profile');
    const overlay = document.getElementById('overlay');

    // Show overlay when clicked
    profile.onclick = function() {
      overlay.style.display = 'flex';
    }

    // Hide overlay when clicked
    overlay.onclick = function() {
      overlay.style.display = 'none';
    }
  </script>
  

  <p>Hello, I’m Sarath Kumar. Welcome to my website!</p>

</body>

 

  <section id="info" class="section">
    <h2><em>PERSONAL INFORMATION</em></h2>
    <div class="profile-card">


  
</style>
<ol>
  
    <div class="content-box">
      <p><strong>
        <li><img src="Person.jpg" alt="My Icon" width="25" height="25"></li>
        Name:</strong> Sarath Kumar .M</p>
      <p><strong><br>
        <li><img src="Mail.jpg" alt="My Icon" width="25" height="25"></li>
        Email:</strong> sarathkumarm478@gmail.com</p>
      <p><strong><br>
        <li><img src="Phone.jpg" alt="My Icon" width="25" height="25"></li>
        Phone:</strong> +91 7604997319</p>
      <p><strong><br>
        <li><img src="Location.jpg" alt="My Icon" width="25" height="25"></li>
        Address:</strong> Chinthala Doddi,Hosur</p>
    </div>
  
</ol>
  </section>

  <!-- Career Objective -->
  <section id="objective" class="section">
    <h2><em>CAREER OBJECTIVE</em></h2>
    <div class="content-box">
      <p>To secure a challenging position in a reputable organization where I can utilize my technical, analytical, and interpersonal skills to contribute effectively to organizational goals and personal growth.</p>
    </div>
  </section>

  <!-- Education -->
  <section id="education" class="section">
    <h2><em>EDUCATION QUALIFICATION</em></h2>
    <div class="content-box">
      <ul>
        <li><strong>B.Tech in Information Technology</strong> - AVS Engineering College (2022–2026)</li>
        <li><strong>HSC</strong> - Govt Higher Secondary School (2021–2022)</li>
        <li><strong>SSLC</strong> -  Matric Higher School (2019–2020)</li>
      </ul>
    </div>
  </section>

  <!-- Technical Skills -->
  <section id="skills" class="section">
    <h2><em>TECHNICAL SKILLS</em></h2>
    <div class="content-box grid">
      <div1 class="card">HTML5 / CSS3</div1>
      <div2 class="card">JavaScript / React</div2>
      <div class="card">Python / Flask</div>
      <div class="card">MySQL / MongoDB</div>
      <div class="card">Git & GitHub</div>
      <div class="card">Responsive Design</div>
    </div>
  </section>

  <!-- Soft Skills -->
  <section id="softskills" class="section">
    <h2><em>SOFT SKILLS</em></h2>
    <div class="content-box grid">
      <div class="card">Teamwork</div>
      <div class="card">Leadership</div>
      <div class="card">Communication</div>
      <div class="card">Problem Solving</div>
      <div class="card">Adaptability</div>
      <div class="card">Creativity</div>
    </div>
  </section>

  <!-- Internship -->
  <section id="internship" class="section">
    <h2><em>INTENSHIP</em></h2>
    <div class="content-box">
      <h3>Web Development Intern - ABC Tech</h3>
      <p>Developed responsive web pages and optimized front-end code for performance. Worked with REST APIs and improved UI components for better UX.</p>
    </div>
  </section>

  <!-- Achievements -->
  <section id="achievements" class="section">
    <h2><em>ACHIVEVEMENTS</em></h2>
    <div class="content-box">
      <ul>
        <li>Certified in Full Stack Web Development</li>
        <li>Winner of College Hackathon 2024</li>
        <li>Top Performer in Web Design Competition</li>
      </ul>
    </div>
  </section>

  <!-- Conclusion -->
  <section id="conclusion" class="section">
    <h2><i>CONCLUSION</i></h2>
    <div class="content-box">
      <p>Thank you for visiting my portfolio. I am continuously learning and building projects. Feel free to connect with me for collaborations and opportunities.</p>
    </div>
  </section>

  <!-- Footer -->
  <footer id="Contact">
  
  
    <p></p> <!-- Put these where you want the links -->
    <a href="https://www.instagram.com/the__error__boy__19?igsh=bXQ3ejRmYzA0anZh" target="_blank" rel="noopener"
      >
<!-- Simple icon -->
<img src="Instagram_icon.png" alt="My Icon" width="25" height="25">
</a
    >
    |
    
    <a href="https://www.linkedin.com/in/sharath-kumar-m-2888362a1?utm_source=share&utm_campaign=share_via&utm_content=profile&utm_medium=android_app" target="_blank" rel="noopener">
    <img src="Linkedin.jpg" alt="My Icon" width="25" height="25">
      </a
    >
    |
  

    <a href="https://youtube.com/@sharathkumarm2331?si=CshthqiPcKwLJeKL" target="_blank" rel="noopener">
      
    <img src="Youtube.jpg" alt="My Icon" width="25" height="25">
      </a
    >
      |

      <a href="https://github.com/mkavya19102003-rgb" target="_blank" rel="noopener">
    <img src="githut.jpg" alt="My Icon" width="25" height="25">
      </a
    >
  
    <p>© 2025<em> Sarath Kumar | Designed</em> ❤️ <em>by Darling</em></p>
     
    
  </footer>


</body>
</html>
