# portfolio
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Niriksha Rajeevan | Portfolio</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Segoe UI', sans-serif;
    scroll-behavior: smooth;
}

body {
    background: #f5f7fa;
    color: #333;
    transition: 0.3s;
}

/* Dark Mode */
body.dark {
    background: #1e1e1e;
    color: #fff;
}

header {
    background: #2c3e50;
    color: #fff;
    text-align: center;
    padding: 25px;
}

header img {
    width: 120px;
    height: 120px;
    border-radius: 50%;
    margin-top: 10px;
    object-fit: cover;
}

nav {
    margin-top: 10px;
}

nav a {
    color: #fff;
    margin: 0 12px;
    text-decoration: none;
}

nav a:hover {
    color: #1abc9c;
}

.toggle-btn {
    margin-top: 10px;
    padding: 6px 12px;
    border: none;
    background: #1abc9c;
    color: white;
    border-radius: 5px;
    cursor: pointer;
}

.container {
    width: 90%;
    max-width: 1000px;
    margin: auto;
    padding: 20px;
}

section {
    background: #fff;
    padding: 20px;
    margin-bottom: 20px;
    border-radius: 10px;
    transition: transform 0.3s;
}

body.dark section {
    background: #2a2a2a;
}

section:hover {
    transform: translateY(-5px);
}

h2 {
    margin-bottom: 10px;
    color: #2c3e50;
}

body.dark h2 {
    color: #1abc9c;
}

ul {
    list-style: none;
}

ul li {
    padding: 5px 0;
}

.btn {
    display: inline-block;
    margin-top: 10px;
    padding: 10px 15px;
    background: #2c3e50;
    color: #fff;
    text-decoration: none;
    border-radius: 5px;
}

.btn:hover {
    background: #1abc9c;
}

footer {
    text-align: center;
    padding: 15px;
    background: #2c3e50;
    color: #fff;
}

/* Responsive */
@media (max-width: 768px) {
    nav {
        display: flex;
        flex-direction: column;
    }

    nav a {
        margin: 8px 0;
    }
}
</style>
</head>

<body>

<header>
    <h1>Niriksha Rajeevan</h1>
    <p>Engineering Student</p>

    <!-- Add your photo here -->
   

    <nav>
        <a href="#about">About</a>
        <a href="#skills">Skills</a>
        <a href="#projects">Projects</a>
        <a href="#contact">Contact</a>
    </nav>

    <button class="toggle-btn" onclick="toggleDarkMode()">Toggle Dark Mode</button>
</header>

<div class="container">

<section id="about">
    <h2>About Me</h2>
    <p>
        I am an engineering student studing at Vimal Jyothi Engineering College Chemperi .I am passionate about programming and leadership.
        I enjoy learning new technologies, solving problems, and continuously improving my skills.
    </p>
</section>

<section id="skills">
    <h2>Skills</h2>
    <ul>
        <li>Programming</li>
        <li>Leadership</li>
        <li>Problem Solving</li>
        <li>Team Collaboration</li>
    </ul>
</section>

<section id="projects">
    <h2>Projects</h2>
    <p><strong>Portfolio Website:</strong> Responsive personal portfolio using HTML & CSS.</p>
    <section id="projects">
    <h2>Projects</h2>

    <p><strong>SkillStreak – Skill Building App:</strong></p>
    <p>
        SkillStreak is a mobile application designed to help users build real-world and technical
        skills through daily challenges. The app encourages consistency, tracks progress, and helps
        users stay motivated in their learning journey.
    </p>

    <p><strong>Key Features:</strong></p>
    <ul>
        <li>Daily skill-based challenges</li>
        <li>Progress tracking system</li>
        <li>Motivational learning approach</li>
    </ul>

    <a href="https://tinyurl.com/skillstreak" class="btn">View Project</a>
</section>
    <p><strong>Programming Practice:</strong> Developed basic programs to improve coding skills.</p>
</section>

<section id="contact">
    <h2>Contact</h2>
    <p>Email: niriksharajeevan@gmail.com</p>

    <a href="https://www.linkedin.com/in/niriksha-rajeevan-84469537b" target="_blank" class="btn">
        LinkedIn
    </a>
</section>

</div>
<script>
function toggleDarkMode() {
    document.body.classList.toggle("dark");
}
</script>
<footer>
    <p>©️ 2026 Niriksha Rajeevan</p>
</footer>


</body>
</html>
