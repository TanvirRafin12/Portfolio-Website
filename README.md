# Portfolio-Website
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Tanvir Rafin Portfolio</title>

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, sans-serif;
    }

    body {
      background: #0f172a;
      color: white;
      line-height: 1.6;
    }

    html {
      scroll-behavior: smooth;
    }

    /* Navbar */
    nav {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 20px 10%;
      background: rgba(15, 23, 42, 0.95);
      position: sticky;
      top: 0;
      z-index: 1000;
      border-bottom: 1px solid #1e293b;
    }

    nav h1 {
      color: #38bdf8;
      font-size: 28px;
    }

    nav ul {
      display: flex;
      list-style: none;
      gap: 25px;
    }

    nav ul li a {
      text-decoration: none;
      color: white;
      transition: 0.3s;
      font-size: 17px;
    }

    nav ul li a:hover {
      color: #38bdf8;
    }

    /* Hero */
    .hero {
      height: 100vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      text-align: center;
      padding: 20px;
      background: linear-gradient(to right, #0f172a, #1e293b);
    }

    .hero img {
      width: 180px;
      height: 180px;
      border-radius: 50%;
      border: 5px solid #38bdf8;
      margin-bottom: 25px;
      object-fit: cover;
      box-shadow: 0 0 30px rgba(56, 189, 248, 0.5);
    }

    .hero h2 {
      font-size: 60px;
      margin-bottom: 15px;
    }

    .hero span {
      color: #38bdf8;
    }

    .hero p {
      font-size: 22px;
      color: #cbd5e1;
      max-width: 700px;
    }

    .btn {
      display: inline-block;
      margin-top: 30px;
      padding: 14px 32px;
      background: #38bdf8;
      color: #0f172a;
      border-radius: 10px;
      text-decoration: none;
      font-weight: bold;
      transition: 0.3s;
    }

    .btn:hover {
      background: white;
      transform: scale(1.05);
    }

    /* Sections */
    section {
      padding: 80px 10%;
    }

    .title {
      text-align: center;
      font-size: 42px;
      margin-bottom: 50px;
      color: #38bdf8;
    }

    /* About */
    .about {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 40px;
      align-items: center;
    }

    .about-text {
      font-size: 18px;
      color: #cbd5e1;
    }

    .info-box {
      background: #1e293b;
      padding: 30px;
      border-radius: 20px;
      border: 1px solid #334155;
    }

    .info-box p {
      margin: 15px 0;
    }

    /* Skills */
    .skills-container {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 25px;
    }

    .skill {
      background: #1e293b;
      padding: 25px;
      border-radius: 20px;
      transition: 0.3s;
      border: 1px solid #334155;
    }

    .skill:hover {
      transform: translateY(-10px);
    }

    .skill h3 {
      margin-bottom: 15px;
      color: #38bdf8;
    }

    .bar {
      width: 100%;
      height: 10px;
      background: #334155;
      border-radius: 10px;
      overflow: hidden;
    }

    .fill {
      height: 100%;
      background: #38bdf8;
    }

    /* Projects */
    .projects {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 30px;
    }

    .project-card {
      background: #1e293b;
      border-radius: 20px;
      overflow: hidden;
      transition: 0.3s;
      border: 1px solid #334155;
    }

    .project-card:hover {
      transform: translateY(-10px);
    }

    .project-img {
      height: 200px;
      background: linear-gradient(to right, #38bdf8, #2563eb);
    }

    .project-content {
      padding: 25px;
    }

    .project-content h3 {
      margin-bottom: 15px;
      color: #38bdf8;
    }

    /* Contact */
    .contact-boxes {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 25px;
    }

    .contact-box {
      background: #1e293b;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      border: 1px solid #334155;
    }

    .contact-box h3 {
      color: #38bdf8;
      margin-bottom: 10px;
    }

    footer {
      text-align: center;
      padding: 20px;
      border-top: 1px solid #334155;
      color: #94a3b8;
    }

    /* Responsive */
    @media(max-width: 768px) {
      .hero h2 {
        font-size: 40px;
      }

      nav {
        flex-direction: column;
        gap: 15px;
      }

      nav ul {
        flex-wrap: wrap;
        justify-content: center;
      }
    }
  </style>
</head>
<body>

  <!-- Navbar -->
  <nav>
    <h1>Portfolio</h1>

    <ul>
      <li><a href="#home">Home</a></li>
      <li><a href="#about">About</a></li>
      <li><a href="#skills">Skills</a></li>
      <li><a href="#projects">Projects</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
  </nav>

  <!-- Hero Section -->
  <section class="hero" id="home">
    
    <!-- Change image name here -->
    <!-- Example: myphoto.jpg -->
    <img id="profile-pic" src="MVIMG_20260422_104818.jpg" alt="Tanvir Rafin Profile Picture" loading="lazy">

    <!-- Upload New Profile Picture -->
    <input type="file" id="upload" accept="image/*" style="margin-top:15px; color:white;">

    <h2>Hello, I'm <span>Tanvir Rafin</span></h2>

    <p>
      Aspiring Software Developer | Java Programmer | Web Designer
    </p>

    <a href="#projects" class="btn">View My Work</a>
  </section>

  <script>
    // Change profile picture dynamically
    const upload = document.getElementById('upload');
    const profilePic = document.getElementById('profile-pic');

    upload.addEventListener('change', function(event) {
      const file = event.target.files[0];

      if (file) {
        profilePic.src = URL.createObjectURL(file);
      }
    });
  </script>
  </section>

  <!-- About -->
  <section id="about">
    <h2 class="title">About Me</h2>

    <div class="about">
      <div class="about-text">
        <p>
          I am a passionate programmer and future software engineer from Bangladesh.
          I love building websites, solving programming problems, and learning new technologies.
          I work with Java, C programming, HTML, and CSS.
        </p>
      </div>

      <div class="info-box">
        <p><strong>Name:</strong> Tanvir Rafin</p>
        <p><strong>Country:</strong> Bangladesh</p>
        <p><strong>Skills:</strong> Java, C, HTML, CSS</p>
        <p><strong>Goal:</strong> Full Stack Developer</p>
      </div>
    </div>
  </section>

  <!-- Skills -->
  <section id="skills">
    <h2 class="title">My Skills</h2>

    <div class="skills-container">
      <div class="skill">
        <h3>Java</h3>
        <div class="bar">
          <div class="fill" style="width:90%"></div>
        </div>
      </div>

      <div class="skill">
        <h3>C Programming</h3>
        <div class="bar">
          <div class="fill" style="width:85%"></div>
        </div>
      </div>

      <div class="skill">
        <h3>HTML & CSS</h3>
        <div class="bar">
          <div class="fill" style="width:95%"></div>
        </div>
      </div>

      <div class="skill">
        <h3>Problem Solving</h3>
        <div class="bar">
          <div class="fill" style="width:80%"></div>
        </div>
      </div>
    </div>
  </section>

  <!-- Projects -->
  <section id="projects">
    <h2 class="title">Projects</h2>

    <div class="projects">

      <!-- Calculator Project -->
      <div class="project-card">
        <div class="project-img"></div>

        <div class="project-content">
          <h3>Calculator App</h3>
          <p>
            A modern calculator built using C programming language with arithmetic operations.
          </p>

          <br>

          <pre style="background:#0f172a; padding:10px; border-radius:10px; overflow:auto; color:#38bdf8; font-size:13px;">
#include <stdio.h>
int main() {
   int a = 10, b = 5;
   printf("Sum = %d", a+b);
   return 0;
}
          </pre>

          <br>

          <a href="https://github.com/tanvirrafin12" target="_blank" class="btn">
            View on GitHub
          </a>
        </div>
      </div>

      <!-- Java Project -->
      <div class="project-card">
        <div class="project-img"></div>

        <div class="project-content">
          <h3>Java Management System</h3>
          <p>
            Employee and student management system using Java OOP concepts.
          </p>

          <br>

          <pre style="background:#0f172a; padding:10px; border-radius:10px; overflow:auto; color:#38bdf8; font-size:13px;">
class Student {
   void show(){
      System.out.println("Student Info");
   }
}
          </pre>

          <br>

          <a href="https://github.com/tanvirrafin12" target="_blank" class="btn">
            View on GitHub
          </a>
        </div>
      </div>

      <!-- Portfolio Project -->
      <div class="project-card">
        <div class="project-img"></div>

        <div class="project-content">
          <h3>Portfolio Website</h3>
          <p>
            Responsive portfolio website using HTML, CSS, and JavaScript.
          </p>

          <br>

          <pre style="background:#0f172a; padding:10px; border-radius:10px; overflow:auto; color:#38bdf8; font-size:13px;">
.hero {
   display: flex;
   justify-content: center;
}
          </pre>

          <br>

          <a href="https://github.com/tanvirrafin12" target="_blank" class="btn">
            View on GitHub
          </a>
        </div>
      </div>

          <!-- Queue Project -->
      <div class="project-card">
        <div class="project-img"></div>

        <div class="project-content">
          <h3>Queue Implementation using Array</h3>
          <p>
            Queue data structure implementation using arrays in C programming language.
          </p>

          <br>

          <pre style="background:#0f172a; padding:10px; border-radius:10px; overflow:auto; color:#38bdf8; font-size:13px;">
int queue[100], front = -1, rear = -1;

void enqueue(int value){
   queue[++rear] = value;
}
          </pre>

          <br>

          <a href="https://github.com/tanvirrafin12" target="_blank" class="btn">
            View on GitHub
          </a>
        </div>
      </div>

      <!-- Stack Project -->
      <div class="project-card">
        <div class="project-img"></div>

        <div class="project-content">
          <h3>Stack Implementation using Array</h3>
          <p>
            Stack data structure implementation using arrays with push and pop operations.
          </p>

          <br>

          <pre style="background:#0f172a; padding:10px; border-radius:10px; overflow:auto; color:#38bdf8; font-size:13px;">
int stack[100], top = -1;

void push(int value){
   stack[++top] = value;
}
          </pre>

          <br>

          <a href="https://github.com/tanvirrafin12" target="_blank" class="btn">
            View on GitHub
          </a>
        </div>
      </div>

    </div>
  </section>

  <!-- Contact -->
  <section id="contact">
    <h2 class="title">Contact Me</h2>

    <div class="contact-boxes">
      <div class="contact-box">
        <h3>GitHub</h3>
        <p><a href="https://github.com/tanvirrafin12" target="_blank" style="color:#38bdf8; text-decoration:none;">github.com/tanvirrafin12</a></p>
      </div>

      <div class="contact-box">
        <h3>Codeforces</h3>
        <p><a href="https://codeforces.com/profile/tanvirrafin100" target="_blank" style="color:#38bdf8; text-decoration:none;">codeforces.com/profile/tanvirrafin100</a></p>
      </div>
      <div class="contact-box">
        <h3>Email</h3>
        <p>tanvirrafin12@gmail.com</p>
      </div>

      <div class="contact-box">
        <h3>Phone</h3>
        <p>+880181784905</p>
      </div>

      <div class="contact-box">
        <h3>Location</h3>
        <p>Dhaka, Bangladesh</p>
      </div>
    </div>
  </section>

  <!-- Footer -->
  <footer>
    <p>© 2026 Tanvir Rafin | All Rights Reserved</p>
  </footer>

</body>
</html>
