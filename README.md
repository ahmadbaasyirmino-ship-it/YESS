<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Portfolio Modern</title>

  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      scroll-behavior: smooth;
      font-family: 'Poppins', sans-serif;
    }

    body {
      background: #0f172a;
      color: white;
      overflow-x: hidden;
    }

    nav {
      width: 100%;
      padding: 20px 10%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      position: fixed;
      top: 0;
      background: rgba(15, 23, 42, 0.9);
      backdrop-filter: blur(10px);
      z-index: 1000;
    }

    nav h1 {
      color: #38bdf8;
      font-size: 28px;
    }

    nav ul {
      display: flex;
      list-style: none;
      gap: 30px;
    }

    nav ul li a {
      text-decoration: none;
      color: white;
      transition: 0.3s;
    }

    nav ul li a:hover {
      color: #38bdf8;
    }

    section {
      min-height: 100vh;
      padding: 120px 10%;
    }

    .hero {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 40px;
      flex-wrap: wrap;
    }

    .hero-text {
      flex: 1;
    }

    .hero-text h3 {
      font-size: 22px;
      color: #38bdf8;
      margin-bottom: 10px;
    }

    .hero-text h1 {
      font-size: 60px;
      line-height: 1.2;
      margin-bottom: 20px;
    }

    .hero-text p {
      color: #cbd5e1;
      line-height: 1.8;
      margin-bottom: 30px;
    }

    .btn {
      display: inline-block;
      padding: 14px 30px;
      background: #38bdf8;
      color: white;
      text-decoration: none;
      border-radius: 10px;
      transition: 0.3s;
      font-weight: 600;
    }

    .btn:hover {
      background: #0ea5e9;
      transform: translateY(-3px);
    }

    .hero-image {
      flex: 1;
      display: flex;
      justify-content: center;
    }

    .hero-image img {
      width: 350px;
      border-radius: 20px;
      box-shadow: 0 0 30px rgba(56, 189, 248, 0.4);
    }

    .title {
      text-align: center;
      margin-bottom: 60px;
    }

    .title h2 {
      font-size: 40px;
      margin-bottom: 10px;
    }

    .title p {
      color: #94a3b8;
    }

    .about {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 40px;
      align-items: center;
    }

    .about img {
      width: 100%;
      border-radius: 20px;
    }

    .about-text p {
      color: #cbd5e1;
      line-height: 1.8;
    }

    .skills {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 25px;
    }

    .skill-card {
      background: #1e293b;
      padding: 30px;
      border-radius: 20px;
      transition: 0.3s;
      text-align: center;
    }

    .skill-card:hover {
      transform: translateY(-10px);
      background: #334155;
    }

    .skill-card h3 {
      margin-top: 15px;
    }

    .projects {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 30px;
    }

    .project-card {
      background: #1e293b;
      border-radius: 20px;
      overflow: hidden;
      transition: 0.3s;
    }

    .project-card:hover {
      transform: translateY(-10px);
    }

    .project-card img {
      width: 100%;
      height: 500px;
      object-fit: cover;
      object-fit: cover;
      object-position: center;
      display: block;
    }

    .project-content {
      padding: 25px;
    }

    .project-content h3 {
      margin-bottom: 10px;
      display: block;
      
    }

    .project-content p {
      color: #cbd5e1;
      line-height: 1.7;
    }

    .contact {
      text-align: center;
    }

    .contact p {
      color: #cbd5e1;
      margin: 15px 0;
    }

    .socials {
      margin-top: 30px;
      display: flex;
      justify-content: center;
      gap: 20px;
      flex-wrap: wrap;
    }

    .socials a {
      padding: 14px 22px;
      background: #1e293b;
      border-radius: 10px;
      color: white;
      text-decoration: none;
      transition: 0.3s;
    }

    .socials a:hover {
      background: #38bdf8;
    }

    footer {
      text-align: center;
      padding: 30px;
      border-top: 1px solid #334155;
      color: #94a3b8;
    }

    @media(max-width: 768px) {
      .hero-text h1 {
        font-size: 42px;
      }

      nav ul {
        gap: 15px;
      }

      nav {
        padding: 20px 5%;
      }

      section {
        padding: 120px 5%;
      }
    }
  </style>
</head>
<body>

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

  <section class="hero" id="home">
    <div class="hero-text">
      <h3>Hello, Saya</h3>
      <h1>Ahmad Ba'asyir</h1>
      <p>
        “Menjadi mahasiswa bukan hanya tentang mencari nilai di dalam kelas, 
        tetapi juga tentang terus mencari pengetahuan di setiap kesempatan. 
        Ilmu akademik mengajarkan cara berpikir, sementara pengalaman non akademik
        mengajarkan cara memahami kehidupan, bekerja sama, dan menghadapi tantangan. 
        Karena sejatinya, mahasiswa yang hebat bukan mereka yang merasa paling pintar,
        tetapi mereka yang tidak pernah berhenti belajar, bertumbuh, dan mencari pengalaman
        untuk menjadi pribadi yang lebih baik.”
      </p>

      <a href="#contact" class="btn">Hubungi Saya</a>
    </div>

    <div class="hero-image">
      <img src="c:\Users\Teza\Downloads\WhatsApp Image 2026-05-08 at 01.17.16.jpeg" alt="profile">
    </div>
  </section>

  <section id="about">
    <div class="title">
      <h2>Tentang Saya</h2>
      <p>Perkenalan singkat mengenai diri saya</p>
    </div>

    <div class="about">
      <img src="c:\Users\Teza\Downloads\WhatsApp Image 2026-05-08 at 00.22.14.jpeg" alt="about">

      <div class="about-text">
        <p>
          Saya merupakan mahasiswa yang aktif dalam berorganisasi dan saya sangat senang
          terhadap apa yang saya jalani selamah saya mengikuti perkuliahan dan banyak
          pemgalaman saya selamah mengikuti orgnisasi dan menjadi bagian orang-orang yang berpengaruh
        </p>
      </div>
    </div>
  </section>

  <section id="skills">
    <div class="title">
      <h2>Skills</h2>
      <p>INSYALLAH PADA DIRI SAYA</p>
    </div>

    <div class="skills">
      <div class="skill-card">
        <h3>BERMANFAAT BAGI ORANG LAIN</h3>
      </div>

      <div class="skill-card">
        <h3>KERJA KERAS</h3>
      </div>

      <div class="skill-card">
        <h3>DOA ORANG TUA</h3>
      </div>

      <div class="skill-card">
        <h3>SHOLAT 5 WAKTU</h3>
      </div>
    </div>
  </section>
  <section id="projects">
    <div class="title">
      <h2>KEGIATAN DALAM BERORGANISASI</h2>
      <p>Pengalaman Dalam Organisasi</p>
    </div>

    <div class="projects">
      <div class="project-card">
        <img src="c:\Users\Teza\Downloads\WhatsApp Image 2026-05-07 at 23.04.06.jpeg" alt="project">

        <div class="project-content">
          <h3>"Menjadi Moderator di Kegiatan organisai Bina Akrab HIPPMA BB"</h3>
          <p>
            “Dari ruang terbuka dan suasana sederhana, lahir pemikiran-pemikiran luar biasa.”
          </p>
        </div>
      </div>
      <div class="project-card">
        <img src="c:\Users\Teza\Downloads\WhatsApp Image 2026-05-06 at 18.17.10.jpeg" alt="project">

        <div class="project-content">
          <h3>"PENYAMBUTAN KETUA PANITIA DI MUSYAWARA BESAR HIPPMA BB"</h3>
          <p>
         “Berdiri di depan mimbar bukan tentang terlihat hebat, tetapi tentang berani menyampaikan gagasan untuk perubahan.”
          </p>
        </div>
      </div>
      <div class="project-card">
        <img src="c:\Users\Teza\Downloads\WhatsApp Image 2026-05-08 at 01.16.04.jpeg" alt="project">

        <div class="project-content">
          <h3>“MENJADI SALAH SATU TIM SUKSES UPGRADING DI HIPPMA BB"</h3>
          <p>
            “Menjadi bagian dari tim sukses bukan hanya soal bekerja di balik layar, tetapi tentang memastikan setiap proses berjalan demi lahirnya generasi organisasi yang lebih baik.”
          </p>
        </div>
      </div>
    </div>
  </section>

  <section id="contact">
    <div class="title">
      <h2>Contact</h2>
      <p>Hubungi saya melalui media berikut</p>
    </div>

    <div class="contact">
      <p>Email : ahmad@example.com</p>
      <p>WhatsApp : 082223513050</p>

      <div class="socials">
        <a href="https://www.instagram.com/ahmad_baasyir6726?igsh=MWxmd3VpZml1ZWphNQ%3D%3D">Instagram</a>
        <a href="#">GitHub</a>
        <a href="https://api.whatsapp.com/qr/4IYOC6ZW73HGF1?autoload=1&app_absent=0">WhatsApp</a>
      </div>
    </div>
  </section>

  <footer>
    <p>© 2026 Portfolio Website | Dibuat dengan HTML CSS JavaScript</p>
  </footer>

</body>
</html>
# YESS
