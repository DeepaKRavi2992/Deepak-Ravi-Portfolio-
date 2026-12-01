<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Deepak Ravi - Portfolio</title>
  <style>
    /* Reset & body */
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }
    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      display: flex;
      min-height: 100vh;
      color: #333;
      background: #f4f6f8;
    }
    /* Side Navigation */
    nav {
      width: 220px;
      background-color: #24292e;
      color: white;
      display: flex;
      flex-direction: column;
      padding: 20px;
    }
    nav h2 {
      margin-bottom: 20px;
      font-weight: 700;
      font-size: 1.5rem;
    }
    nav a {
      color: #cdd9e5;
      text-decoration: none;
      margin: 10px 0;
      padding: 8px;
      border-radius: 4px;
      transition: background-color 0.3s ease;
    }
    nav a:hover {
      background-color: #0366d6;
      color: white;
    }
    /* Main content layout */
    .main {
      flex: 1;
      display: flex;
      flex-direction: column;
    }
    header {
      background-color: white;
      padding: 15px 30px;
      box-shadow: 0 2px 4px rgb(0 0 0 / 0.1);
      font-size: 1.25rem;
      font-weight: 600;
    }
    section {
      padding: 30px;
      flex: 1;
      background: white;
      margin: 20px;
      border-radius: 8px;
      box-shadow: 0 4px 6px rgb(0 0 0 / 0.1);
      overflow-y: auto;
    }
    footer {
      text-align: center;
      padding: 15px;
      background-color: #24292e;
      color: #cdd9e5;
      font-size: 0.9rem;
    }
    /* Responsive for smaller screens */
    @media (max-width: 768px) {
      body {
        flex-direction: column;
      }
      nav {
        width: 100%;
        flex-direction: row;
        overflow-x: auto;
      }
      nav a {
        margin: 0 10px;
      }
      .main {
        margin-top: 10px;
      }
      section {
        margin: 10px;
      }
    }
  </style>
</head>
<body>

  <nav>
    <h2>Deepak Ravi</h2>
    <a href="#about">About Me</a>
    <a href="#projects">Projects</a>
    <a href="#skills">Skills</a>
    <a href="#contact">Contact</a>
  </nav>

  <div class="main">
    <header>
      Welcome to My Portfolio
    </header>

    <section id="about">
      <h3>About Me</h3>
      <p>8+ years of experience in engineering robust full-stack solutions and leading cross-functional developer teams. Proven expertise across .NET, Node.js, SharePoint On-Premises 2019.</p>
      <p>Introduce yourself here — your background, goals, and passions.</p>
    </section>

    <section id="projects">
      <h3>Projects</h3>
      <ul>
        <li><strong>Project 1</strong>: Brief description with GitHub link.</li>
        <li><strong>Project 2</strong>: Brief description with GitHub link.</li>
        <li><strong>Project 3</strong>: Brief description with GitHub link.</li>
      </ul>
    </section>

    <section id="skills">
      <h3>Skills</h3>
      <p>List your main technical skills here (e.g., HTML, CSS, JavaScript, Python).</p>
    </section>

    <section id="contact">
      <h3>Contact</h3>
      <p>Email: your.email@example.com</p>
      <p>GitHub: <a href="https://github.com/yourusername" target="_blank">github.com/yourusername</a></p>
    </section>

    <footer>
      &copy; 2026 Your Name. All rights reserved.
    </footer>
  </div>

</body>
</html>
