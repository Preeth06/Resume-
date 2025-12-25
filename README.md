<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Preethika J | Web Developer Portfolio Resume</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
:root {
    --primary: #1f2937;
    --accent: #2563eb;
    --text: #374151;
    --bg: #f9fafb;
    --card: #ffffff;
}

* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: "Segoe UI", system-ui, sans-serif;
    background: var(--bg);
    color: var(--text);
}

.container {
    max-width: 1000px;
    margin: 40px auto;
    background: var(--card);
    padding: 50px;
    border-radius: 12px;
    box-shadow: 0 20px 40px rgba(0,0,0,0.08);
}

/* HEADER */
.header {
    border-bottom: 2px solid #e5e7eb;
    padding-bottom: 25px;
}

.header h1 {
    margin: 0;
    font-size: 34px;
    color: var(--primary);
}

.header p {
    margin: 8px 0 0;
    font-size: 15px;
}

.header a {
    color: var(--accent);
    text-decoration: none;
}

.location {
    margin-top: 6px;
    font-size: 14px;
    color: #6b7280;
}

/* SECTION */
section {
    margin-top: 35px;
}

section h2 {
    font-size: 20px;
    color: var(--primary);
    border-left: 5px solid var(--accent);
    padding-left: 12px;
    margin-bottom: 15px;
}

/* TEXT */
p {
    line-height: 1.7;
}

/* EXPERIENCE */
.role {
    font-weight: 600;
    color: var(--primary);
}

.date {
    float: right;
    font-size: 14px;
    color: #6b7280;
}

/* PROJECTS */
.project {
    margin-bottom: 20px;
}

.project h3 {
    margin-bottom: 6px;
    color: var(--primary);
}

ul {
    padding-left: 20px;
}

li {
    margin-bottom: 6px;
}

/* SKILLS */
.skills-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
    gap: 12px;
}

.skill-box {
    background: #f3f4f6;
    padding: 12px 14px;
    border-radius: 8px;
    font-size: 14px;
}

/* FOOTER */
footer {
    text-align: center;
    margin-top: 50px;
    font-size: 13px;
    color: #6b7280;
}

/* RESPONSIVE */
@media (max-width: 600px) {
    .container {
        padding: 25px;
    }

    .date {
        float: none;
        display: block;
        margin-top: 5px;
    }
}
</style>
</head>

<body>

<div class="container">

<!-- HEADER -->
<div class="header">
    <h1>Preethika J</h1>
    <p>
        📞 +91 8667507092 |
        ✉️ <a href="mailto:preethika06.2005@gmail.com">preethika06.2005@gmail.com</a> |
        🔗 <a href="https://linkedin.com/in/preethika-j" target="_blank">LinkedIn</a> |
        💻 <a href="https://github.com/Preeth06" target="_blank">GitHub</a>
    </p>
    <div class="location">📍 Vellore, India</div>
</div>

<!-- SUMMARY -->
<section>
<h2>Executive Summary</h2>
<p>
Aspiring Web Developer with a strong foundation in front-end technologies and UI/UX principles.
Experienced in building responsive, user-centric web applications with clean design and optimized performance.
Passionate about continuous learning, creative problem-solving, and delivering high-quality digital experiences.
</p>
</section>

<!-- INTERNSHIP -->
<section>
<h2>Internship Experience</h2>
<p class="role">
Web Designing Intern – Focuslogic IT Services
<span class="date">Jul 2025 – Aug 2025</span>
</p>
<p>
Gained hands-on experience in designing and developing responsive, visually appealing websites with a strong
focus on usability and cross-browser compatibility. Strengthened understanding of UI/UX principles,
front-end best practices, and real-world implementation of design concepts in professional development environments.
</p>
</section>

<!-- PROJECTS -->
<section>
<h2>Projects</h2>

<div class="project">
<h3>Online Food Delivery Website</h3>
<ul>
<li>Developed a fully responsive food ordering platform using HTML, CSS, and JavaScript.</li>
<li>Implemented category filtering, add-to-cart functionality, smooth navigation, and order flow.</li>
<li>Focused on modern UI/UX design, interactivity, and consistent performance across devices.</li>
</ul>
</div>

<div class="project">
<h3>Weather Application</h3>
<ul>
<li>Built a real-time weather application using JavaScript and public weather APIs.</li>
<li>Displayed live temperature, weather conditions, humidity, and location-based data.</li>
<li>Designed a clean, responsive UI ensuring usability across mobile and desktop devices.</li>
</ul>
</div>

<div class="project">
<h3>Tic Tac Toe Web Application</h3>
<ul>
<li>Created an interactive Tic Tac Toe game using HTML, CSS, and JavaScript.</li>
<li>Implemented game logic including turn indicators, win/draw detection, and resets.</li>
<li>Designed a responsive and intuitive interface for smooth gameplay.</li>
</ul>
</div>

</section>

<!-- SKILLS -->
<section>
<h2>Skills</h2>
<div class="skills-grid">
<div class="skill-box"><strong>Technical:</strong> Python, HTML, CSS, JavaScript</div>
<div class="skill-box"><strong>Soft Skills:</strong> Strategic Planning, Collaboration, Creative Thinking, Adaptability</div>
<div class="skill-box"><strong>IDEs:</strong> VS Code, Eclipse</div>
<div class="skill-box"><strong>Tools:</strong> Git, GitHub</div>
</div>
</section>

<!-- EDUCATION -->
<section>
<h2>Education</h2>
<p><strong>Kingston Engineering College</strong> – Bachelor of Information Technology (2022–2026)</p>
<p><strong>VK Vinayaga Mudaliar Govt. Girls’</strong> – HSC (2021–2022)</p>
<p><strong>St. Mary’s Higher Secondary School</strong> – SSLC (2019–2020)</p>
</section>

<!-- CERTIFICATIONS -->
<section>
<h2>Certifications</h2>
<ul>
<li>Prodigy InfoTech – Web Development Internship</li>
<li>Infosys SpringBoard – Python, Front-End Development, OOP</li>
<li>Guvi – SAWIT.AI Learnathon (Generative AI Fundamentals)</li>
</ul>
</section>

<footer>
© <span id="year"></span> Preethika J | Portfolio Resume
</footer>

</div>

<script>
document.getElementById("year").textContent = new Date().getFullYear();
</script>

</body>
</html>
