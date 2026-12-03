<!DOCTYPE html>
<html lang="ky">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#062b20">
<title>NEW YEAR CORPORATE PARTY 2027</title>

<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;500;600;700&family=Montserrat:wght@300;400;500;600;700&display=swap" rel="stylesheet">

<style>
:root {
    --green: #062b20;
    --green2: #0c4030;
    --gold: #d8b56b;
    --lightgold: #f5dfaa;
    --white: #fffdf6;
}

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    background: var(--green);
    color: var(--white);
    font-family: 'Montserrat', sans-serif;
    overflow-x: hidden;
}

button {
    font-family: inherit;
    cursor: pointer;
}

#snow {
    position: fixed;
    inset: 0;
    pointer-events: none;
    z-index: 10;
}

section {
    padding: 100px 20px;
    text-align: center;
    position: relative;
}

.gold {
    color: var(--gold);
}

.label {
    color: var(--gold);
    letter-spacing: 5px;
    font-size: 11px;
    text-transform: uppercase;
    margin-bottom: 20px;
}

h2 {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(38px, 7vw, 60px);
    color: var(--lightgold);
    margin-bottom: 25px;
}

.line {
    width: 70px;
    height: 2px;
    background: var(--gold);
    margin: 25px auto;
}

/* HERO */

.hero {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    overflow: hidden;
    background:
    radial-gradient(ellipse at center, #14513a 0%, #062b20 65%, #031a13 100%);
}

.hero::before,
.hero::after {
    content: "✦";
    position: absolute;
    color: var(--gold);
    opacity: .35;
    font-size: 45px;
}

.hero::before {
    top: 15%;
    left: 12%;
}

.hero::after {
    right: 12%;
    bottom: 20%;
}

.top-label {
    color: var(--gold);
    letter-spacing: 7px;
    font-size: 11px;
    margin-bottom: 25px;
}

.hero h1 {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(45px, 10vw, 100px);
    line-height: .9;
    color: var(--lightgold);
    text-shadow: 0 0 35px #d8b56b44;
}

.hero h1 span {
    display: block;
    font-size: .48em;
    letter-spacing: 8px;
    margin: 18px 0;
}

.hero p {
    margin: 30px 0;
    font-size: 14px;
    line-height: 1.9;
    max-width: 450px;
    color: #eee8d8;
}

.tree {
    position: relative;
    font-size: clamp(100px, 20vw, 175px);
    margin: 20px 0;
    filter: drop-shadow(0 0 25px #d8b56b55);
    animation: glow 3s infinite alternate;
}

@keyframes glow {
    from { filter: drop-shadow(0 0 10px #d8b56b33); }
    to { filter: drop-shadow(0 0 35px #d8b56baa); }
}

.btn {
    display: inline-block;
    padding: 17px 35px;
    background: linear-gradient(135deg, #f4dfaa, #bd9144);
    color: #08251c;
    text-decoration: none;
    font-size: 11px;
    font-weight: 700;
    letter-spacing: 2px;
    border: none;
    transition: .3s;
}

.btn:hover {
    transform: translateY(-4px);
    box-shadow: 0 10px 30px #d8b56b44;
}

/* INVITATION */

.invitation {
    background: linear-gradient(180deg, #062b20, #0a3829);
}

.invitation-card {
    max-width: 750px;
    margin: auto;
    padding: 55px 35px;
    border: 1px solid #d8b56b88;
    outline: 1px solid #d8b56b33;
    outline-offset: 9px;
    background: #ffffff05;
}

.invitation-card p {
    font-size: 14px;
    line-height: 2.1;
    color: #e5e0d3;
}

/* EVENT DETAILS */

.details {
    background: #082e22;
}

.details-grid {
    max-width: 900px;
    margin: 45px auto 0;
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}

.detail-box {
    padding: 35px 15px;
    border: 1px solid #d8b56b66;
    background: #ffffff05;
}

.detail-box .icon {
    font-size: 32px;
    margin-bottom: 20px;
}

.detail-box h3 {
    font-family: 'Cormorant Garamond', serif;
    color: var(--gold);
    font-size: 25px;
    margin-bottom: 12px;
}

.detail-box p {
    font-size: 13px;
    line-height: 1.8;
}

/* COUNTDOWN */

.countdown {
    background:
    radial-gradient(circle, #14513a, #062b20 70%);
}

.timer {
    display: flex;
    justify-content: center;
    gap: 15px;
    flex-wrap: wrap;
    margin-top: 40px;
}

.time-box {
    width: 105px;
    padding: 22px 10px;
    border: 1px solid #d8b56b77;
    background: #ffffff08;
}

.time-box strong {
    display: block;
    font-family: 'Cormorant Garamond', serif;
    color: var(--gold);
    font-size: 42px;
}

.time-box span {
    font-size: 10px;
    letter-spacing: 2px;
}

/* PROGRAM */

.program {
    background: #082e22;
}

.program-list {
    max-width: 600px;
    margin: 40px auto 0;
    text-align: left;
}

.program-item {
    padding: 20px;
    border-bottom: 1px solid #d8b56b55;
    display: flex;
    align-items: center;
    gap: 20px;
    font-size: 14px;
}

.program-item span {
    font-size: 26px;
}

/* GALLERY */

.gallery {
    background: linear-gradient(180deg, #082e22, #062b20);
}

.gallery-grid {
    max-width: 850px;
    margin: 40px auto 0;
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 15px;
}

.gallery-card {
    height: 220px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 65px;
    background: linear-gradient(145deg, #14513a, #0a241b);
    border: 1px solid #d8b56b55;
    transition: .4s;
}

.gallery-card:hover {
    transform: scale(1.04);
}

/* RSVP */

.rsvp {
    background: radial-gradient(circle, #14513a, #062b20 75%);
}

.rsvp-box {
    max-width: 550px;
    margin: 35px auto 0;
    padding: 35px;
    border: 1px solid #d8b56b77;
    background: #ffffff07;
}

.rsvp-box input,
.rsvp-box select {
    width: 100%;
    padding: 16px;
    margin-bottom: 15px;
    background: #ffffff0c;
    border: 1px solid #d8b56b66;
    color: white;
    outline: none;
    font-family: inherit;
}

.rsvp-box select option {
    color: black;
}

.rsvp-box input::placeholder {
    color: #d5d0c5;
}

.rsvp-box button {
    width: 100%;
}

#responseMessage {
    margin-top: 20px;
    color: var(--lightgold);
    font-size: 13px;
    line-height: 1.8;
}

/* LOCATION */

.location {
    background: #082e22;
}

.location p {
    line-height: 2;
    font-size: 14px;
}

.map-link {
    margin-top: 25px;
}

/* FOOTER */

footer {
    padding: 45px 20px;
    text-align: center;
    background: #031a13;
    color: var(--gold);
}

footer h3 {
    font-family: 'Cormorant Garamond', serif;
    font-size: 30px;
    margin-bottom: 12px;
}

footer p {
    font-size: 10px;
    letter-spacing: 2px;
}

/* MUSIC BUTTON */

.music-btn {
    position: fixed;
    z-index: 20;
    right: 20px;
    top: 20px;
    width: 45px;
    height: 45px;
    border: 1px solid var(--gold);
    border-radius: 50%;
    background: var(--green);
    color: var(--gold);
    font-size: 20px;
}

/* REVEAL */

.reveal {
    opacity: 0;
    transform: translateY(30px);
    transition: opacity .8s ease, transform .8s ease;
}

.reveal.show {
    opacity: 1;
    transform: translateY(0);
}

@media(max-width:650px) {
    section {
        padding: 75px 18px;
    }

    .details-grid {
        grid-template-columns: 1fr;
    }

    .gallery-grid {
        grid-template-columns: repeat(2, 1fr);
    }

    .gallery-card {
        height: 150px;
    }

    .invitation-card {
        padding: 40px 20px;
    }

    .rsvp-box {
        padding: 25px 18px;
    }

    .time-box {
        width: 75px;
        padding: 15px 5px;
    }

    .time-box strong {
        font-size: 32px;
    }
}
</style>
</head>

<body>

<canvas id="snow"></canvas>

<button class="music-btn" id="musicBtn" aria-label="Музыканы күйгүзүү">♫</button>

<audio id="music" loop>
    <source src="music.mp3" type="audio/mpeg">
</audio>

<!-- HERO -->

<section class="hero" id="home">

    <div class="top-label">YOU ARE INVITED TO</div>

    <div class="tree">🎄</div>

    <h1>
        NEW YEAR
        <span>CORPORATE PARTY</span>
        2027
    </h1>

    <p>
        Сизди жаңы жылдык корпоративдик
        кечеге чакырабыз!
    </p>

    <a href="#invitation" class="btn" id="openInvitation">
        ✨ ЧАКЫРУУНУ АЧУУ ✨
    </a>

</section>

<!-- INVITATION -->

<section class="invitation" id="invitation">

    <div class="invitation-card reveal">

        <div class="label">A SPECIAL INVITATION</div>

        <h2>Урматтуу кесиптештер!</h2>

        <div class="line"></div>

        <p>
            Сиздерди келе жаткан Жаңы жыл майрамына
            арналган өзгөчө корпоративдик кечебизге
            чакырабыз!
            <br><br>
            Бул кечте биз бир жылдык жетишкендиктерибизди
            жыйынтыктап, жагымдуу көз ирмемдерди бөлүшүп,
            жаңы жылды шаңдуу маанайда чогуу тосуп алабыз.
            <br><br>
            Сиздердин катышууңуздар майрамыбызга
            өзгөчө көрк кошот!
            <br><br>
            <span class="gold">Сиздерди чыдамсыздык менен күтөбүз!</span>
        </p>

        <div class="line"></div>

        <div class="label">WITH LOVE, ORGANIZERS</div>
        <h2>Танцующие</h2>

    </div>

</section>

<!-- DETAILS -->

<section class="details">

    <div class="reveal">

        <div class="label">SAVE THE DATE</div>

        <h2>Кеченин маалыматы</h2>

        <div class="line"></div>

        <div class="details-grid">

            <div class="detail-box">
                <div class="icon">📅</div>
                <h3>Дата</h3>
                <p>25-декабрь<br>2026-жыл</p>
            </div>

            <div class="detail-box">
                <div class="icon">🕕</div>
                <h3>Убактысы</h3>
                <p>18:00</p>
            </div>

            <div class="detail-box">
                <div class="icon">📍</div>
                <h3>Өтүүчү жай</h3>
                <p>Novotel<br>Проспект Мира, 220</p>
            </div>

        </div>

    </div>

</section>

<!-- COUNTDOWN -->

<section class="countdown">

    <div class="reveal">

        <div class="label">THE CELEBRATION IS COMING</div>

        <h2>Кечеге чейин</h2>

        <div class="timer">

            <div class="time-box">
                <strong id="days">00</strong>
                <span>КҮН</span>
            </div>

            <div class="time-box">
                <strong id="hours">00</strong>
                <span>СААТ</span>
            </div>

            <div class="time-box">
                <strong id="minutes">00</strong>
                <span>МҮНӨТ</span>
            </div>

            <div class="time-box">
                <strong id="seconds">00</strong>
                <span>СЕКУНД</span>
            </div>

        </div>

    </div>

</section>

<!-- PROGRAM -->

<section class="program">

    <div class="reveal">

        <div class="label">EVENING PROGRAM</div>

        <h2>Майрамдык программа</h2>

        <div class="line"></div>

        <div class="program-list">

            <div class="program-item">
                <span>🥂</span>
                Конокторду тосуп алуу
            </div>

            <div class="program-item">
                <span>🎉</span>
                Майрамдык ачылыш
            </div>

            <div class="program-item">
                <span>🎤</span>
                Жетекчиликтин куттуктоосу
            </div>

            <div class="program-item">
                <span>🌟</span>
                Шоу-программа
            </div>

            <div class="program-item">
                <span>💃</span>
                Музыка жана бий
            </div>

            <div class="program-item">
                <span>🎁</span>
                Белектер жана сюрприздер
            </div>

            <div class="program-item">
                <span>🪩</span>
                Майрамдык дискотека
            </div>

        </div>

    </div>

</section>

<!-- GALLERY -->

<section class="gallery">

    <div class="reveal">

        <div class="label">MAGIC MOMENTS</div>

        <h2>Майрамдык маанай</h2>

        <div class="line"></div>

        <div class="gallery-grid">

            <div class="gallery-card">🎄</div>
            <div class="gallery-card">✨</div>
            <div class="gallery-card">🥂</div>
            <div class="gallery-card">🎁</div>
            <div class="gallery-card">❄️</div>
            <div class="gallery-card">🎉</div>

        </div>

    </div>

</section>

<!-- RSVP -->

<section class="rsvp">

    <div class="reveal">

        <div class="label">PLEASE CONFIRM YOUR ATTENDANCE</div>

        <h2>Сизди күтөбүз!</h2>

        <p>Кечеге катышууңузду ырастап коюңуз.</p>

        <div class="rsvp-box">

            <form id="rsvpForm">

                <input
                    type="text"
                    id="name"
                    placeholder="Аты-жөнүңүз"
                    required
                >

                <select id="attendance" required>
                    <option value="">Катышууңузду тандаңыз</option>
                    <option value="Ооба, катышам">Ооба, сөзсүз катышам!</option>
                    <option value="Катыша албайм">Тилекке каршы, катыша албайм</option>
                </select>

                <button type="submit" class="btn">
                    ЖООПТУ ЖӨНӨТҮҮ
                </button>

            </form>

            <div id="responseMessage"></div>

        </div>

    </div>

</section>

<!-- LOCATION -->

<section class="location">

    <div class="reveal">

        <div class="label">FIND US</div>

        <h2>Биздин дарек</h2>

        <div class="line"></div>

        <p>
            📍 Novotel<br>
            Проспект Мира, 220
        </p>

        <a
            href="https://www.google.com/maps/search/?api=1&query=Novotel+Prospekt+Mira+220"
            target="_blank"
            rel="noopener"
            class="btn map-link"
        >
            КАРТАДАН КӨРҮҮ
        </a>

    </div>

</section>

<!-- FOOTER -->

<footer>

    <h3>NEW YEAR 2027</h3>

    <p>MADE WITH LOVE BY TANCOUYUSHIE</p>

    <br>

    <p>© 2026 ALL RIGHTS RESERVED</p>

</footer>

<script>

/* SNOW ANIMATION */

const canvas = document.getElementById("snow");
const ctx = canvas.getContext("2d");

let width, height, flakes = [];

function resizeCanvas() {
    width = canvas.width = window.innerWidth;
    height = canvas.height = window.innerHeight;
}

window.addEventListener("resize", resizeCanvas);
resizeCanvas();

for(let i = 0; i < 100; i++) {
    flakes.push({
        x: Math.random() * width,
        y: Math.random() * height,
        r: Math.random() * 3 + 1,
        speed: Math.random() * 1.5 + .5,
        drift: Math.random() * .8 - .4
    });
}

function snow() {
    ctx.clearRect(0, 0, width, height);

    ctx.fillStyle = "rgba(255,255,255,.8)";
    ctx.beginPath();

    flakes.forEach(f => {
        ctx.moveTo(f.x, f.y);
        ctx.arc(f.x, f.y, f.r, 0, Math.PI * 2);

        f.y += f.speed;
        f.x += f.drift;

        if(f.y > height) {
            f.y = -5;
            f.x = Math.random() * width;
        }

        if(f.x > width) f.x = 0;
        if(f.x < 0) f.x = width;
    });

    ctx.fill();
    requestAnimationFrame(snow);
}

snow();


/* COUNTDOWN */

const eventDate = new Date("2026-12-25T18:00:00+06:00").getTime();

function updateCountdown() {

    const now = Date.now();
    let distance = eventDate - now;

    if(distance <= 0) {
        document.querySelector(".countdown h2").textContent =
            "Майрамыбыз башталды!";
        ["days","hours","minutes","seconds"].forEach(id => {
            document.getElementById(id).textContent = "00";
        });
        return;
    }

    const days = Math.floor(distance / (1000 * 60 * 60 * 24));
    const hours = Math.floor((distance / (1000 * 60 * 60)) % 24);
    const minutes = Math.floor((distance / (1000 * 60)) % 60);
    const seconds = Math.floor((distance / 1000) % 60);

    document.getElementById("days").textContent = String(days).padStart(2,"0");
    document.getElementById("hours").textContent = String(hours).padStart(2,"0");
    document.getElementById("minutes").textContent = String(minutes).padStart(2,"0");
    document.getElementById("seconds").textContent = String(seconds).padStart(2,"0");
}

updateCountdown();
setInterval(updateCountdown, 1000);


/* SCROLL REVEAL */

const observer = new IntersectionObserver(entries => {
    entries.forEach(entry => {
        if(entry.isIntersecting) {
            entry.target.classList.add("show");
        }
    });
}, {threshold: .12});

document.querySelectorAll(".reveal").forEach(el => observer.observe(el));


/* INVITATION BUTTON */

document.getElementById("openInvitation").addEventListener("click", () => {
    document.getElementById("invitation").scrollIntoView({
        behavior: "smooth"
    });
});


/* MUSIC */

const music = document.getElementById("music");
const musicBtn = document.getElementById("musicBtn");

let musicPlaying = false;

musicBtn.addEventListener("click", async () => {

    if(!musicPlaying) {
        try {
            await music.play();
            musicPlaying = true;
            musicBtn.textContent = "♫";
            musicBtn.style.animation = "glow 1s infinite alternate";
        } catch(error) {
            alert("Музыка файлын music.mp3 деп жүктөп коюңуз.");
        }
    } else {
        music.pause();
        musicPlaying = false;
        musicBtn.textContent = "♪";
        musicBtn.style.animation = "none";
    }

});


/* RSVP FORM */

document.getElementById("rsvpForm").addEventListener("submit", function(e) {

    e.preventDefault();

    const name = document.getElementById("name").value.trim();
    const attendance = document.getElementById("attendance").value;
    const message = document.getElementById("responseMessage");

    if(!name || !attendance) {
        message.textContent = "Бардык талааларды толтуруңуз.";
        return;
    }

    const responses = JSON.parse(localStorage.getItem("rsvpResponses") || "[]");

    responses.push({
        name: name,
        attendance: attendance,
        date: new Date().toISOString()
    });

    localStorage.setItem("rsvpResponses", JSON.stringify(responses));

    message.textContent = "Жообуңуз кабыл алынды. Рахмат! 🎄";

    this.reset();

});

</script>

</body>
</html>
