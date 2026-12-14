<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Davis | Portfolio</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        body {
            background: linear-gradient(135deg, #1e293b, #0f172a);
            color: #f8fafc;
            line-height: 1.6;
        }
        /* Navigation Bar */
        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 10%;
            background: rgba(15, 23, 42, 0.8);
            position: sticky;
            top: 0;
            backdrop-filter: blur(10px);
        }
        nav h2 {
            color: #38bdf8;
        }
        nav a {
            color: #f8fafc;
            text-decoration: none;
            margin-left: 20px;
            font-weight: 500;
        }
        nav a:hover {
            color: #38bdf8;
        }
        /* Hero Section */
        .hero {
            text-align: center;
            padding: 80px 20px;
        }
        .hero h1 {
            font-size: 3rem;
            margin-bottom: 10px;
        }
        .hero h1 span {
            color: #38bdf8;
        }
        .hero p {
            font-size: 1.2rem;
            color: #94a3b8;
            max-width: 600px;
            margin: 0 auto 30px auto;
        }
        .btn {
            display: inline-block;
            background: #38bdf8;
            color: #0f172a;
            padding: 12px 28px;
            border-radius: 8px;
            text-decoration: none;
            font-weight: bold;
            transition: 0.3s;
        }
        .btn:hover {
            background: #7dd3fc;
            transform: translateY(-2px);
        }
        /* Sections */
        section {
            padding: 60px 10%;
        }
        section h2 {
            font-size: 2rem;
            margin-bottom: 20px;
            border-left: 4px solid #38bdf8;
            padding-left: 12px;
        }
        /* Skills */
        .skills-list {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
            list-style: none;
        }
        .skills-list li {
            background: #1e293b;
            border: 1px solid #334155;
            padding: 10px 20px;
            border-radius: 20px;
            color: #e2e8f0;
        }
        /* Projects Cards */
        .projects {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
        }
        .card {
            background: #1e293b;
            padding: 24px;
            border-radius: 12px;
            border: 1px solid #334155;
            transition: 0.3s;
        }
        .card:hover {
            border-color: #38bdf8;
            transform: translateY(-5px);
        }
        .card h3 {
            color: #38bdf8;
            margin-bottom: 10px;
        }
        /* Footer */
        footer {
            text-align: center;
            padding: 40px 20px;
            color: #64748b;
            border-top: 1px solid #1e293b;
        }
    </style>
</head>
<body>

    <!-- Navigation -->
    <nav>
        <h2>Davis.dev</h2>
        <div>
            <a href="#about">About</a>
            <a href="#projects">Projects</a>
            <a href="#contact">Contact</a>
        </div>
    </nav>

    <!-- Hero -->
    <div class="hero">
        <h1>Hello, I'm <span>Davis</span> 👋</h1>
        <p>Welcome to my portfolio. I am learning how to build websites and software using code.</p>
        <a href="#projects" class="btn">See My Work</a>
    </div>

    <!-- About Section -->
    <section id="about">
        <h2>About Me</h2>
        <p>I am a beginner developer building my skills in web development. I enjoy creating clean designs and learning new technologies.</p>
        <br>
        <h3>My Skills:</h3>
        <ul class="skills-list">
            <li>HTML5</li>
            <li>CSS3</li>
            <li>GitHub</li>
            <li>Problem Solving</li>
            <li>Learning JavaScript</li>
        </ul>
    </section>

    <!-- Projects Section -->
    <section id="projects">
        <h2>My Projects</h2>
        <div class="projects">
            <div class="card">
                <h3>Project 1: My First Website</h3>
                <p>This very website, hosted live on GitHub Pages using HTML and CSS.</p>
            </div>
            <div class="card">
                <h3>Project 2: Coming Soon</h3>
                <p>A place to showcase my next coding project as I learn.</p>
            </div>
            <div class="card">
                <h3>Project 3: Coming Soon</h3>
                <p>Building more skills one step at a time.</p>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact">
        <h2>Contact Me</h2>
        <p>Want to get in touch? Send me an email:</p>
        <br>
        <a href="mailto:abugadavis0@gmail.com" class="btn">Email Me</a>
    </section>

    <footer>
        <p>© 2025 Davis. Built with ❤️ and code on GitHub.</p>
    </footer>

</body>
</html>
