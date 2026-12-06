
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ADAM | DIGITAL WORLD</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&display=swap');

:root {
  --bg: #070b16;
  --card: #101a2d;
  --blue: #00c8ff;
  --purple: #8b5cf6;
  --text: #f2f7ff;
  --muted: #9aacc4;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  scroll-behavior: smooth;
}

body {
  font-family: 'Cairo', sans-serif;
  background: var(--bg);
  color: var(--text);
  overflow-x: hidden;
}

body::before {
  content: "";
  position: fixed;
  inset: 0;
  background-image:
    linear-gradient(#14233b55 1px, transparent 1px),
    linear-gradient(90deg, #14233b55 1px, transparent 1px);
  background-size: 45px 45px;
  opacity: .3;
  pointer-events: none;
  z-index: -1;
}

header {
  position: fixed;
  top: 0;
  width: 100%;
  padding: 16px 8%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: #070b16ee;
  backdrop-filter: blur(15px);
  z-index: 100;
  border-bottom: 1px solid #ffffff12;
}

.logo {
  font-size: 23px;
  font-weight: 800;
  color: var(--blue);
  direction: ltr;
}

nav {
  display: flex;
  gap: 25px;
}

nav a {
  color: var(--text);
  text-decoration: none;
  font-size: 14px;
  transition: .3s;
}

nav a:hover {
  color: var(--blue);
}

section {
  padding: 110px 9%;
}

.hero {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 50px;
}

.hero-text {
  max-width: 600px;
}

.tag {
  color: var(--blue);
  font-size: 14px;
  letter-spacing: 2px;
}

h1 {
  font-size: clamp(38px, 6vw, 65px);
  line-height: 1.4;
  margin: 15px 0;
}

h1 span {
  color: var(--blue);
  text-shadow: 0 0 25px #00c8ff77;
}

.hero p, .about p {
  color: var(--muted);
  line-height: 2.2;
  font-size: 16px;
}

.btn {
  display: inline-block;
  margin-top: 25px;
  padding: 12px 30px;
  background: var(--blue);
  color: #06101c;
  text-decoration: none;
  border-radius: 9px;
  font-weight: 800;
  transition: .3s;
}

.btn:hover {
  transform: translateY(-5px);
  box-shadow: 0 0 25px #00c8ff88;
}

.profile {
  width: 300px;
  height: 300px;
  flex-shrink: 0;
  border-radius: 50%;
  border: 3px solid var(--blue);
  box-shadow: 0 0 40px #00c8ff55;
  background: linear-gradient(135deg, #122b49, #432a75);
  display: flex;
  justify-content: center;
  align-items: center;
  overflow: hidden;
  position: relative;
}

.profile img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  position: relative;
  z-index: 1;
}

.initials {
  position: absolute;
  font-size: 75px;
  font-weight: 800;
  color: white;
}

.section-title {
  text-align: center;
  margin-bottom: 45px;
}

.section-title h2 {
  font-size: 34px;
}

.section-title span {
  color: var(--blue);
}

.section-title p {
  color: var(--muted);
  margin-top: 10px;
}

.about {
  background: #0c1424;
  border-top: 1px solid #ffffff10;
  border-bottom: 1px solid #ffffff10;
}

.about-content {
  max-width: 850px;
  margin: auto;
  text-align: center;
}

.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
  gap: 22px;
}

.card {
  background: var(--card);
  border: 1px solid #263957;
  border-radius: 15px;
  padding: 30px 22px;
  text-align: center;
  transition: .3s;
}

.card:hover {
  transform: translateY(-9px);
  border-color: var(--blue);
  box-shadow: 0 0 25px #00c8ff22;
}

.card .emoji {
  font-size: 42px;
  margin-bottom: 15px;
}

.card h3 {
  color: var(--blue);
  margin-bottom: 12px;
}

.card p {
  color: var(--muted);
  line-height: 1.9;
  font-size: 14px;
}

.skills {
  max-width: 750px;
  margin: auto;
}

.skill {
  margin-bottom: 25px;
}

.skill-info {
  display: flex;
  justify-content: space-between;
  margin-bottom: 10px;
}

.bar {
  height: 9px;
  background: #26334a;
  border-radius: 20px;
  overflow: hidden;
}

.fill {
  height: 100%;
  background: linear-gradient(90deg, var(--purple), var(--blue));
  border-radius: 20px;
}

.goal {
  background: linear-gradient(135deg, #111e35, #1a1740);
  border: 1px solid #344d76;
  border-radius: 20px;
  padding: 45px;
  text-align: center;
  max-width: 850px;
  margin: auto;
}

.goal h3 {
  color: var(--blue);
  font-size: 27px;
  margin-bottom: 15px;
}

.goal p {
  color: var(--muted);
  line-height: 2;
}

footer {
  padding: 30px;
  text-align: center;
  color: var(--muted);
  border-top: 1px solid #ffffff15;
  font-size: 13px;
}

footer span {
  color: var(--blue);
}

.reveal {
  opacity: 0;
  transform: translateY(25px);
  transition: .8s;
}

.reveal.show {
  opacity: 1;
  transform: translateY(0);
}

.menu-btn {
  display: none;
  background: none;
  color: var(--blue);
  border: none;
  font-size: 25px;
  cursor: pointer;
}

@media(max-width: 750px) {
  header {
    padding: 15px 5%;
  }

  nav {
    display: none;
    position: absolute;
    top: 65px;
    right: 0;
    width: 100%;
    background: #0c1424;
    flex-direction: column;
    text-align: center;
    padding: 20px;
  }

  nav.active {
    display: flex;
  }

  .menu-btn {
    display: block;
  }

  .hero {
    flex-direction: column-reverse;
    text-align: center;
    padding-top: 140px;
  }

  .profile {
    width: 220px;
    height: 220px;
  }

  section {
    padding: 90px 6%;
  }

  .goal {
    padding: 25px;
  }
}
</style>
</head>

<body>

<header>
  <div class="logo">ADAM.</div>
  <button class="menu-btn" onclick="toggleMenu()">☰</button>

  <nav id="nav">
    <a href="#home" onclick="closeMenu()">الرئيسية</a>
    <a href="#about" onclick="closeMenu()">من أنا</a>
    <a href="#interests" onclick="closeMenu()">اهتماماتي</a>
    <a href="#skills" onclick="closeMenu()">مهاراتي</a>
    <a href="#goals" onclick="closeMenu()">طموحاتي</a>
  </nav>
</header>

<section class="hero" id="home">
  <div class="hero-text">
    <div class="tag">WELCOME TO MY DIGITAL WORLD</div>
    <h1>أهلاً، أنا <span>آدم علي</span></h1>
    <p>
      مرحباً بك في موقعي الشخصي!
      أنا طالب أحب التكنولوجيا والتعلم
      واكتشاف أشياء جديدة، وأسعى دائماً
      لتطوير نفسي وتحقيق أحلامي.
    </p>
    <a href="#about" class="btn">اكتشف المزيد ←</a>
  </div>

  <div class="profile">
    <div class="initials">AA</div>
    <img src="FEC2F34D-823C-421C-BC07-76C8DD046B30(1).webp" alt="صورتي الشخصية"
      onerror="this.style.display='none'">
  </div>
</section>

<section class="about" id="about">
  <div class="section-title">
    <h2>من <span>أنا؟</span></h2>
    <p>تعرف عليّ أكثر</p>
  </div>
  <div class="about-content">
    <p>
      اسمي آدم علي، طالب مهتم بعالم التكنولوجيا
      والعلوم والرياضة. أحب تعلم مهارات جديدة،
      وتجربة الأفكار الإبداعية، واستخدام التكنولوجيا
      لصناعة أشياء مفيدة ومميزة.
      أؤمن أن النجاح يبدأ بالتعلم والعمل المستمر،
      وأن كل يوم يمثل فرصة جديدة للتطور.
    </p>
  </div>
</section>

<section id="interests">
  <div class="section-title">
    <h2>اهتماماتي <span>وهواياتي</span></h2>
    <p>الأشياء التي أحبها وأستمتع بها</p>
  </div>

  <div class="cards">
    <div class="card reveal">
      <div class="emoji">💻</div>
      <h3>التكنولوجيا</h3>
      <p>أحب الحاسوب والبرمجة واكتشاف التقنيات الحديثة.</p>
    </div>

    <div class="card reveal">
      <div class="emoji">✈️</div>
      <h3>الطيران</h3>
      <p>أهتم بالطائرات وعالم الطيران وأحلم بأن أصبح طياراً.</p>
    </div>

    <div class="card reveal">
      <div class="emoji">⚽</div>
      <h3>الرياضة</h3>
      <p>أحب كرة القدم والتمارين الرياضية وتطوير لياقتي.</p>
    </div>

    <div class="card reveal">
      <div class="emoji">🎮</div>
      <h3>الألعاب</h3>
      <p>أستمتع بألعاب الفيديو والتحديات الإلكترونية.</p>
    </div>
  </div>
</section>

<section id="skills" class="about">
  <div class="section-title">
    <h2>مهاراتي <span>وقدراتي</span></h2>
    <p>مهارات أعمل على تطويرها</p>
  </div>

  <div class="skills">
    <div class="skill">
      <div class="skill-info">
        <span>استخدام الحاسوب</span><span>85%</span>
      </div>
      <div class="bar"><div class="fill" style="width:85%"></div></div>
    </div>

    <div class="skill">
      <div class="skill-info">
        <span>الإبداع والتصميم</span><span>75%</span>
      </div>
      <div class="bar"><div class="fill" style="width:75%"></div></div>
    </div>

    <div class="skill">
      <div class="skill-info">
        <span>التعلم وحل المشكلات</span><span>80%</span>
      </div>
      <div class="bar"><div class="fill" style="width:80%"></div></div>
    </div>

    <div class="skill">
      <div class="skill-info">
        <span>اللغة الإنجليزية</span><span>70%</span>
      </div>
      <div class="bar"><div class="fill" style="width:70%"></div></div>
    </div>
  </div>
</section>

<section id="goals">
  <div class="section-title">
    <h2>أحلامي <span>وطموحاتي</span></h2>
    <p>المستقبل الذي أعمل من أجله</p>
  </div>

  <div class="goal reveal">
    <h3>✈️ أن أصبح طياراً محترفاً</h3>
    <p>
      أحد أكبر أحلامي هو أن أصبح طياراً محترفاً،
      وأسافر حول العالم، وأتعرف على ثقافات جديدة.
      أطمح أيضاً إلى النجاح في دراستي،
      وتعلم التكنولوجيا والبرمجة،
      وبناء مستقبل مليء بالإنجازات.
    </p>
  </div>
</section>

<footer>
  <p>© <span id="year"></span> ADAM ALI | جميع الحقوق محفوظة</p>
  <p>DESIGNED WITH PASSION 💙</p>
</footer>

<script>
function toggleMenu() {
  document.getElementById("nav").classList.toggle("active");
}

function closeMenu() {
  document.getElementById("nav").classList.remove("active");
}

document.getElementById("year").textContent =
  new Date().getFullYear();

const observer = new IntersectionObserver(entries => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add("show");
    }
  });
}, { threshold: 0.15 });

document.querySelectorAll(".reveal").forEach(element => {
  observer.observe(element);
});
</script>

</body>
</html>