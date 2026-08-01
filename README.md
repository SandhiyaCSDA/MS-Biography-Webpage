# MS-Biography-Webpage
A simple biography webpage created using HTML and CSS.
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>MS Dhoni | Captain Cool</title>

    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap"
        rel="stylesheet">

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Poppins', sans-serif;
            scroll-behavior: smooth;
        }

        body {
            background: #08111f;
            color: white;
            line-height: 1.8;
            overflow-x: hidden;
        }

        nav {
            position: fixed;
            top: 0;
            width: 100%;
            padding: 18px 8%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: rgba(0, 0, 0, .75);
            backdrop-filter: blur(10px);
            z-index: 1000;
        }

        .logo {
            font-size: 28px;
            font-weight: 700;
            color: #FFD700;
        }

        nav ul {
            display: flex;
            gap: 25px;
            list-style: none;
        }

        nav ul li a {
            color: white;
            text-decoration: none;
            font-size: 15px;
            transition: .4s;
        }

        nav ul li a:hover {
            color: #FFD700;
        }

        .hero {
            height: 100vh;
            background:
                linear-gradient(rgba(0, 0, 0, .55), rgba(0, 0, 0, .65)),
                url("msd.jpg") center/cover;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            padding: 20px;
        }

        .hero-content h1 {
            font-size: 70px;
            letter-spacing: 2px;
            color: #FFD700;
        }

        .hero-content h3 {
            font-size: 28px;
            margin: 10px 0;
        }

        .hero-content p {
            max-width: 700px;
            margin: auto;
            font-size: 18px;
            color: #ddd;
        }

        .btn {
            display: inline-block;
            margin-top: 30px;
            padding: 14px 35px;
            background: #FFD700;
            color: #111;
            text-decoration: none;
            border-radius: 40px;
            font-weight: bold;
            transition: .4s;
        }

        .btn:hover {
            background: white;
            transform: translateY(-5px);
        }

        section {
            padding: 90px 10%;
        }

        .heading {
            text-align: center;
            font-size: 42px;
            color: #FFD700;
            margin-bottom: 50px;
        }

        .about {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 50px;
            align-items: center;
        }

        .about img {
            width: 100%;
            border-radius: 20px;
            box-shadow: 0 0 25px rgba(255, 215, 0, .3);
            transition: .4s;
        }

        .about img:hover {
            transform: scale(1.03);
        }

        .about-text h2 {
            font-size: 40px;
            color: #FFD700;
            margin-bottom: 20px;
        }

        .about-text p {
            font-size: 18px;
            text-align: justify;
            color: #ddd;
        }

        .cards {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 30px;
            margin-top: 50px;
        }

        .card {
            background: #13233b;
            padding: 30px;
            border-radius: 20px;
            text-align: center;
            transition: .4s;
            box-shadow: 0 10px 30px rgba(0, 0, 0, .4);
        }

        .card:hover {
            transform: translateY(-10px);
        }

        .card h2 {
            color: #FFD700;
            font-size: 45px;
        }

        .card p {
            margin-top: 10px;
        }

        .timeline {
            border-left: 4px solid #FFD700;
            margin-top: 40px;
            padding-left: 40px;
        }

        .timeline-item {
            margin-bottom: 40px;
            position: relative;
        }

        .timeline-item::before {
            content: "";
            position: absolute;
            left: -50px;
            top: 5px;
            width: 20px;
            height: 20px;
            border-radius: 50%;
            background: #FFD700;
        }

        .timeline-item h3 {
            color: #FFD700;
            margin-bottom: 10px;
        }

        .gallery {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 25px;
        }

        .gallery img {
            width: 100%;
            height: 320px;
            object-fit: cover;
            border-radius: 20px;
            transition: .4s;
            box-shadow: 0 8px 20px rgba(0, 0, 0, .4);
        }

        .gallery img:hover {
            transform: scale(1.05);
        }

        .quote {
            background: #13233b;
            padding: 60px;
            border-left: 6px solid #FFD700;
            font-size: 24px;
            font-style: italic;
            text-align: center;
            border-radius: 15px;
        }

        form {
            background: #13233b;
            padding: 40px;
            border-radius: 20px;
            max-width: 700px;
            margin: auto;
        }

        form input,
        form textarea {
            width: 100%;
            padding: 15px;
            margin: 10px 0;
            border: none;
            border-radius: 10px;
            font-size: 16px;
        }

        form button {
            width: 100%;
            padding: 15px;
            background: #FFD700;
            font-size: 18px;
            font-weight: bold;
            border: none;
            border-radius: 40px;
            cursor: pointer;
            transition: .4s;
        }

        form button:hover {
            background: white;
        }

        footer {
            background: #050b14;
            padding: 30px;
            text-align: center;
            margin-top: 80px;
        }

        footer p {
            color: #bbb;
        }

        @media(max-width:900px) {

            .hero-content h1 {
                font-size: 48px;
            }

            .about {
                grid-template-columns: 1fr;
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

    <nav>

        <div class="logo">
            MS DHONI
        </div>

        <ul>

            <li><a href="#about">About</a></li>
            <li><a href="#career">Career</a></li>
            <li><a href="#awards">Awards</a></li>
            <li><a href="#gallery">Gallery</a></li>
            <li><a href="#contact">Contact</a></li>

        </ul>

    </nav>

    <section class="hero">

        <div class="hero-content">

            <h1>Mahendra Singh Dhoni</h1>

            <h3>Captain Cool • Finisher • Legend</h3>

            <p>
                The only captain in cricket history to win all three ICC white-ball trophies.
                A leader admired for his calmness, fearless decisions, and unforgettable finishing ability.
            </p>

            <a href="#about" class="btn">
                Explore Journey
            </a>

        </div>

    </section>
    <!-- ================= ABOUT SECTION ================= -->

    <section id="about">

        <h1 class="heading">About The Legend</h1>

        <div class="about">

            <div>
                <img src="msd2.png" alt="MS Dhoni">
            </div>

            <div class="about-text">

                <h2>Captain Cool</h2>

                <p>

                    Mahendra Singh Dhoni, popularly known as <strong>MS Dhoni</strong> or <strong>Mahi</strong>, is one
                    of
                    the greatest captains in the history of cricket. Born on <b>7 July 1981</b> in Ranchi, Jharkhand,
                    Dhoni
                    inspired millions through his calm attitude, fearless leadership, and extraordinary finishing
                    abilities.

                    He is the only captain in cricket history to win all three major ICC white-ball tournaments. His
                    ability
                    to remain composed in the toughest situations earned him the nickname <span
                        style="color:#FFD700;">Captain Cool</span>.

                    Apart from cricket, Dhoni is admired for his humility, love for the Indian Army, motorcycles,
                    farming,
                    and dedication towards family.

                </p>

            </div>

        </div>

    </section>

    <!-- ================= CAREER STATS ================= -->

    <section>

        <h1 class="heading">Career Highlights</h1>

        <div class="cards">

            <div class="card">
                <h2>350</h2>
                <p>ODI Matches</p>
            </div>

            <div class="card">
                <h2>10773</h2>
                <p>ODI Runs</p>
            </div>

            <div class="card">
                <h2>5</h2>
                <p>IPL Titles</p>
            </div>

            <div class="card">
                <h2>3</h2>
                <p>ICC Trophies</p>
            </div>

        </div>

    </section>

    <!-- ================= TIMELINE ================= -->

    <section id="career">

        <h1 class="heading">Career Timeline</h1>

        <div class="timeline">

            <div class="timeline-item">

                <h3>2004</h3>

                <p>
                    Made his One Day International debut for India against Bangladesh.
                </p>

            </div>

            <div class="timeline-item">

                <h3>2005</h3>

                <p>

                    Scored his first ODI century (148 runs) against Pakistan and became India's rising
                    wicketkeeper-batsman.

                </p>

            </div>

            <div class="timeline-item">

                <h3>2007</h3>

                <p>

                    Appointed captain of India's young T20 team and won the inaugural ICC T20 World Cup.

                </p>

            </div>

            <div class="timeline-item">

                <h3>2008–2009</h3>

                <p>

                    Won ICC ODI Player of the Year twice and led India to No.1 position in ICC Test Rankings.

                </p>

            </div>

            <div class="timeline-item">

                <h3>2011</h3>

                <p>

                    Led India to World Cup victory after 28 years and finished the final with the iconic winning six.

                </p>

            </div>

            <div class="timeline-item">

                <h3>2013</h3>

                <p>

                    Won the ICC Champions Trophy and became the only captain to win all ICC white-ball trophies.

                </p>

            </div>

            <div class="timeline-item">

                <h3>2020</h3>

                <p>

                    Announced retirement from international cricket while continuing his IPL journey with Chennai Super
                    Kings.

                </p>

            </div>

            <div class="timeline-item">

                <h3>2023</h3>

                <p>

                    Led Chennai Super Kings to their fifth IPL title, equalling the most successful IPL captain record.

                </p>

            </div>

        </div>

    </section>

    <!-- ================= PLAYING STYLE ================= -->

    <section>

        <h1 class="heading">Playing Style</h1>

        <div class="about">

            <div class="about-text">

                <h2>The Ultimate Finisher</h2>

                <p>

                    MS Dhoni is regarded as one of cricket's greatest finishers. His strategy was simple but
                    effective—stay
                    calm, take the match deep, and attack at the perfect moment.

                    His famous <b>Helicopter Shot</b> became one of the most iconic cricket shots ever played.

                    As a wicketkeeper, Dhoni was lightning fast behind the stumps and known for his sharp reflexes and
                    brilliant game awareness.

                </p>

            </div>

            <div>

                <img src="150264.webp">

            </div>

        </div>

    </section>

    <!-- ================= LEADERSHIP ================= -->

    <section>

        <h1 class="heading">Leadership Qualities</h1>

        <div class="cards">

            <div class="card">

                <h2>🧠</h2>

                <p>
                    Calm Under Pressure
                </p>

            </div>

            <div class="card">

                <h2>🎯</h2>

                <p>
                    Excellent Decision Making
                </p>

            </div>

            <div class="card">

                <h2>🤝</h2>

                <p>
                    Trusted Young Players
                </p>

            </div>

            <div class="card">

                <h2>🏆</h2>

                <p>
                    Team Before Self
                </p>

            </div>

            <div class="card">

                <h2>⚡</h2>

                <p>
                    World Class Finisher
                </p>

            </div>

            <div class="card">

                <h2>💛</h2>

                <p>
                    Respected By Millions
                </p>

            </div>

        </div>

    </section>

    <!-- ================= AWARDS ================= -->

    <section id="awards">

        <h1 class="heading">Awards & Honours</h1>

        <div class="cards">

            <div class="card">

                <h2>🏅</h2>

                <h3>Padma Bhushan</h3>

                <p>
                    India's Third Highest Civilian Award
                </p>

            </div>

            <div class="card">

                <h2>🇮🇳</h2>

                <h3>Padma Shri</h3>

                <p>
                    India's Fourth Highest Civilian Award
                </p>

            </div>

            <div class="card">

                <h2>🏏</h2>

                <h3>Khel Ratna</h3>

                <p>
                    India's Highest Sporting Honour
                </p>

            </div>

            <div class="card">

                <h2>🌍</h2>

                <h3>ICC Hall of Fame</h3>

                <p>
                    Recognized among cricket's greatest legends.
                </p>

            </div>

        </div>

    </section>

    <!-- ================= FACTS ================= -->

    <section>

        <h1 class="heading">Interesting Facts</h1>

        <div class="cards">

            <div class="card">

                <h2>🏍️</h2>

                <p>Loves collecting motorcycles.</p>

            </div>

            <div class="card">

                <h2>🐶</h2>

                <p>Huge animal lover and owns several pet dogs.</p>

            </div>

            <div class="card">

                <h2>🪖</h2>

                <p>Honorary Lieutenant Colonel in the Indian Territorial Army.</p>

            </div>

            <div class="card">

                <h2>🚜</h2>

                <p>Enjoys farming and spends time at his Ranchi farmhouse.</p>

            </div>

        </div>

    </section>
</body>

</html>
<!-- ================= INSPIRATIONAL QUOTE ================= -->

<section>

    <div class="quote">

        "Success doesn't come from power.
        It comes from patience, confidence,
        hard work, and staying calm under pressure."

        <br><br>

        <b>— Mahendra Singh Dhoni</b>

    </div>

</section>

<!-- ================= IMAGE GALLERY ================= -->

<section id="gallery">

    <h1 class="heading">Photo Gallery</h1>

    <div class="gallery">

        <img src="msd8.jpg" alt="">
        <img src="msd9.avif" alt="">
        <img src="msd11.jpg" alt="">
        <img src="msd12.webp" alt="">
        <img src="msd13.jpg" alt="">
        <img src="msd5.jpg" alt="">

    </div>

</section>

<!-- ================= VIDEO ================= -->

<section>

    <h1 class="heading">Best Moments</h1>

    <center>

        <video controls width="90%" style="border-radius:20px;box-shadow:0 10px 30px rgba(0,0,0,.5);">

            <source src="vidssave.com From the vault_ MS Dhoni's best sixes Down Under 1080p.mp4">

        </video>

    </center>

</section>

<!-- ================= CONTACT ================= -->

<section id="contact">

    <h1 class="heading">Meet Your Hero</h1>

    <form>

        <input type="text" placeholder="Your Name" required>

        <input type="email" placeholder="Email Address" required>

        <input type="tel" placeholder="Phone Number">

        <textarea rows="6" placeholder="Write Your Message"></textarea>

        <button type="submit">

            Send Request

        </button>

    </form>

</section>

<!-- ================= SOCIAL MEDIA ================= -->

<section>

    <h1 class="heading">Follow MS Dhoni</h1>

    <div class="cards">

        <div class="card">

            <h2>📸</h2>

            <h3>Instagram</h3>

            <p>

                <a href="https://www.instagram.com/mahi7781" style="color:#FFD700;text-decoration:none;">

                    @mahi7781

                </a>

            </p>

        </div>

        <div class="card">

            <h2>📘</h2>

            <h3>Facebook</h3>

            <p>

                <a href="https://www.facebook.com/MSDhoni" style="color:#FFD700;text-decoration:none;">

                    Official Facebook

                </a>

            </p>

        </div>

        <div class="card">

            <h2>𝕏</h2>

            <h3>Twitter / X</h3>

            <p>

                <a href="https://x.com/msdhoni" style="color:#FFD700;text-decoration:none;">

                    @msdhoni

                </a>

            </p>

        </div>

    </div>

</section>

<!-- ================= FOOTER ================= -->

<footer>

    <h2 style="color:#FFD700;margin-bottom:15px;">

        Mahendra Singh Dhoni

    </h2>

    <p>

        "The Legacy of Captain Cool will continue to inspire generations."

    </p>

    <br>

    <p>

        Designed with ❤️ using HTML • CSS

    </p>

    <br>

    <p>

        © 2026 MS Dhoni Biography Website

    </p>

</footer>

<!-- ================= JAVASCRIPT ================= -->

<script>

    // Fade animation

    const observer = new IntersectionObserver(entries => {

        entries.forEach(entry => {

            if (entry.isIntersecting) {

                entry.target.style.opacity = 1;

                entry.target.style.transform = "translateY(0px)";

            }

        });

    });

    document.querySelectorAll("section").forEach(section => {

        section.style.opacity = "0";

        section.style.transform = "translateY(60px)";

        section.style.transition = "1s";

        observer.observe(section);

    });

    // Counter Animation

    const counters = document.querySelectorAll(".card h2");

    counters.forEach(counter => {

        const text = counter.innerText;

        const number = parseInt(text);

        if (!isNaN(number)) {

            let count = 0;

            const speed = Math.ceil(number / 120);

            const update = () => {

                count += speed;

                if (count < number) {

                    counter.innerText = count;

                    requestAnimationFrame(update);

                } else {

                    counter.innerText = text;

                }

            }

            update();

        }

    });

</script>

</body>

</html>
