<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>My Portfolio</title>

<style>
    * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
        scroll-behavior: smooth;
        font-family: Arial, sans-serif;
    }

    body {
        background: #0f172a;
        color: white;
        line-height: 1.6;
    }

    /* NAVBAR */
    header {
        position: fixed;
        width: 100%;
        top: 0;
        background: rgba(15, 23, 42, 0.9);
        backdrop-filter: blur(10px);
        display: flex;
        justify-content: space-between;
        align-items: center;
        padding: 15px 40px;
        z-index: 1000;
    }

    header h1 {
        font-size: 20px;
        color: #38bdf8;
    }

    nav a {
        margin-left: 20px;
        text-decoration: none;
        color: white;
        transition: 0.3s;
    }

    nav a:hover {
        color: #38bdf8;
    }

    /* SECTIONS */
    section {
        padding: 100px 20px;
        max-width: 1000px;
        margin: auto;
    }

    /* HERO */
    .hero {
        height: 100vh;
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;
        text-align: center;
    }

    .hero h2 {
        font-size: 40px;
        color: #38bdf8;
    }

    .hero p {
        margin-top: 10px;
        color: #cbd5e1;
    }

    .btn {
        margin-top: 20px;
        padding: 10px 20px;
        background: #38bdf8;
        border: none;
        color: black;
        font-weight: bold;
        cursor: pointer;
        border-radius: 8px;
        transition: 0.3s;
    }

    .btn:hover {
        transform: scale(1.05);
    }

    /* CARDS */
    .grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
        gap: 20px;
        margin-top: 20px;
    }

    .card {
        background: #1e293b;
        padding: 20px;
        border-radius: 12px;
        transition: 0.3s;
    }

    .card:hover {
        transform: translateY(-5px);
        background: #273449;
    }

    /* SECTION TITLE */
    h3 {
        font-size: 28px;
        margin-bottom: 20px;
        color: #38bdf8;
    }

    /* SKILLS */
    .skill {
        margin: 10px 0;
    }

    .bar {
        height: 10px;
        background: #334155;
        border-radius: 5px;
        overflow: hidden;
    }

    .fill {
        height: 10px;
        background: #38bdf8;
        width: 0;
        transition: 1.5s;
    }

    /* CONTACT */
    form {
        display: flex;
        flex-direction: column;
        gap: 10px;
    }

    input, textarea {
        padding: 10px;
        border: none;
        border-radius: 8px;
        outline: none;
    }

    button.submit {
        background: #38bdf8;
        border: none;
        padding: 10px;
        cursor: pointer;
        font-weight: bold;
        border-radius: 8px;
    }

    footer {
        text-align: center;
        padding: 20px;
        background: #020617;
        margin-top: 40px;
    }

    /* ANIMATION */
    .hidden {
        opacity: 0;
        transform: translateY(40px);
        transition: all 0.8s ease;
    }

    .show {
        opacity: 1;
        transform: translateY(0);
    }

    @media(max-width:768px){
        header {
            flex-direction: column;
        }
    }
</style>
</head>

<body>

<header>
    <h1>My Portfolio</h1>
    <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#skills">Skills</a>
        <a href="#projects">Projects</a>
        <a href="#resume">Resume</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<!-- HERO -->
<section id="home" class="hero hidden">
    <h2>Hi, I'm a Developer 👋</h2>
    <p>I build modern web applications using HTML, CSS & JavaScript</p>
    <button class="btn" onclick="document.querySelector('#projects').scrollIntoView()">View Projects</button>
</section>

<!-- ABOUT -->
<section id="about" class="hidden">
    <h3>About Me</h3>
    <p>
        I am a passionate web developer learning full-stack development.
        I enjoy building clean and responsive websites.
    </p>
</section>

<!-- SKILLS -->
<section id="skills" class="hidden">
    <h3>Skills</h3>

    <div class="skill">
        HTML
        <div class="bar"><div class="fill" data-width="90%"></div></div>
    </div>

    <div class="skill">
        CSS
        <div class="bar"><div class="fill" data-width="85%"></div></div>
    </div>

    <div class="skill">
        JavaScript
        <div class="bar"><div class="fill" data-width="75%"></div></div>
    </div>
</section>

<!-- PROJECTS -->
<section id="projects" class="hidden">
    <h3>Projects</h3>

    <div class="grid">
        <div class="card">
            <h4>Calculator App</h4>
            <p>Built using HTML, CSS, JS with real-time calculation.</p>
        </div>

        <div class="card">
            <h4>Image Gallery</h4>
            <p>Responsive gallery with JS navigation and filters.</p>
        </div>

        <div class="card">
            <h4>Portfolio Website</h4>
            <p>This very website showcasing my skills and projects.</p>
        </div>
    </div>
</section>

<!-- RESUME -->
<section id="resume" class="hidden">
    <h3>Resume</h3>
    <p>You can download my resume below:</p>
    <br/>
    <a href="#" class="btn">Download Resume</a>
</section>

<!-- CONTACT -->
<section id="contact" class="hidden">
    <h3>Contact Me</h3>

    <form onsubmit="return sendMessage(event)">
        <input type="text" placeholder="Your Name" required />
        <input type="email" placeholder="Your Email" required />
        <textarea rows="5" placeholder="Your Message"></textarea>
        <button class="submit">Send</button>
    </form>
</section>

<footer>
    © 2026 My Portfolio | Built with HTML, CSS & JS
</footer>

<script>
    // Scroll animation
    const elements = document.querySelectorAll('.hidden');

    const observer = new IntersectionObserver(entries => {
        entries.forEach(entry => {
            if(entry.isIntersecting){
                entry.target.classList.add('show');

                // Animate skill bars
                document.querySelectorAll('.fill').forEach(bar => {
                    bar.style.width = bar.dataset.width;
                });
            }
        });
    }, { threshold: 0.2 });

    elements.forEach(el => observer.observe(el));

    // Contact form
    function sendMessage(e){
        e.preventDefault();
        alert("Message sent successfully!");
        return false;
    }
</script>

</body>
</html>
