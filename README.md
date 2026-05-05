<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kehinde Hassanat Kehinde | Entrepreneur</title>

    <style>
        /* RESET */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }

        body {
            line-height: 1.6;
            background-color: #f9f9f9;
        }

        /* COLORS */
        :root {
            --green: #0f5132;
            --gold: #d4af37;
            --light: #ffffff;
        }

        /* NAVBAR */
        nav {
            background: var(--green);
            color: white;
            padding: 15px;
            text-align: center;
            position: sticky;
            top: 0;
        }

        nav h2 {
            color: var(--gold);
        }

        /* HERO SECTION */
        .hero {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: center;
            padding: 50px 20px;
            background: var(--light);
        }

        .hero-text {
            flex: 1;
            min-width: 250px;
            padding: 20px;
        }

        .hero-text h1 {
            font-size: 32px;
            color: var(--green);
        }

        .hero-text h2 {
            color: var(--gold);
            margin: 10px 0;
        }

        .hero-text p {
            margin-top: 10px;
        }

        .hero-img {
            flex: 1;
            min-width: 250px;
            text-align: center;
        }

        .hero-img img {
            width: 250px;
            border-radius: 50%;
            border: 5px solid var(--gold);
        }

        /* SECTIONS */
        section {
            padding: 40px 20px;
        }

        h2.section-title {
            text-align: center;
            color: var(--green);
            margin-bottom: 20px;
        }

        /* SKILLS */
        .skills {
            text-align: center;
        }

        .skill {
            display: inline-block;
            background: var(--gold);
            color: white;
            padding: 10px 15px;
            margin: 5px;
            border-radius: 20px;
        }

        /* PROJECTS */
        .projects {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
        }

        .project {
            background: white;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
        }

        .project h3 {
            color: var(--green);
        }

        /* CONTACT */
        .contact {
            text-align: center;
        }

        .contact a {
            color: var(--gold);
            text-decoration: none;
        }

        /* FOOTER */
        footer {
            background: var(--green);
            color: white;
            text-align: center;
            padding: 15px;
        }

        /* RESPONSIVE */
        @media(max-width: 768px){
            .hero {
                flex-direction: column;
            }
        }
    </style>
</head>

<body>

    <!-- NAVBAR -->
    <nav>
        <h2>Kehinde Hassanat Kehinde</h2>
    </nav>

    <!-- HERO SECTION -->
    <section class="hero">
        <div class="hero-text">
            <h1>Kehinde Hassanat Kehinde</h1>
            <h2>Entrepreneur</h2>
            <p>
                Ambitious entrepreneur focused on organic soap and skincare products.
                Passionate about building a recognized brand and promoting natural beauty.
            </p>
        </div>

        <div class="hero-img">
            <!-- REPLACE "your-image.jpg" WITH YOUR IMAGE FILE NAME -->
            <img src="your-image.jpg" alt="Profile Photo">
        </div>
    </section>

    <!-- ABOUT -->
    <section>
        <h2 class="section-title">About Me</h2>
        <p style="text-align:center; max-width:600px; margin:auto;">
            I am a hardworking entrepreneur dedicated to creating high-quality organic
            skincare products. My goal is to build a strong and recognized brand that
            promotes natural beauty and wellness while impacting lives positively.
        </p>
    </section>

    <!-- SKILLS -->
    <section>
        <h2 class="section-title">Skills</h2>
        <div class="skills">
            <span class="skill">Product Making</span>
            <span class="skill">Entrepreneurship</span>
            <span class="skill">Creativity</span>
        </div>
    </section>

    <!-- PROJECTS -->
    <section>
        <h2 class="section-title">Projects / Experience</h2>
        <div class="projects">

            <div class="project">
                <h3>Organic Soap Production</h3>
                <p>Developed natural soaps using skin-friendly ingredients focused on healthy skincare.</p>
            </div>

            <div class="project">
                <h3>Homemade Cream Formulation</h3>
                <p>Created nourishing body creams designed to improve skin texture and glow.</p>
            </div>

            <div class="project">
                <h3>Startup Business Development</h3>
                <p>Planning and building a personal skincare brand with a focus on growth and recognition.</p>
            </div>

        </div>
    </section>

    <!-- CONTACT -->
    <section class="contact">
        <h2 class="section-title">Contact</h2>
        <p>Email: <a href="mailto:kehindehassanat16@gmail.com">kehindehassanat16@gmail.com</a></p>
    </section>

    <!-- FOOTER -->
    <footer>
        <p>© 2026 Kehinde Hassanat Kehinde | All Rights Reserved</p>
    </footer>

    <script>
        // Simple animation when scrolling
        const projects = document.querySelectorAll('.project');

        window.addEventListener('scroll', () => {
            projects.forEach(project => {
                const position = project.getBoundingClientRect().top;
                const screenPosition = window.innerHeight / 1.3;

                if(position < screenPosition){
                    project.style.opacity = "1";
                    project.style.transform = "translateY(0)";
                }
            });
        });

        // Initial style
        projects.forEach(project => {
            project.style.opacity = "0";
            project.style.transform = "translateY(50px)";
            project.style.transition = "all 0.5s ease";
        });
    </script>

</body>
</html>
