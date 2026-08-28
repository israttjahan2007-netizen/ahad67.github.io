[preview.html](https://github.com/user-attachments/files/31550936/preview.html)
<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Abdul Ahad | Premium Profile</title>

<style>
*{
  margin:0;
  padding:0;
  box-sizing:border-box;
  font-family:Inter,Arial,sans-serif;
}

body{
  min-height:100vh;
  color:#fff;
  background:
    radial-gradient(circle at 20% 10%,#173b5b,transparent 35%),
    radial-gradient(circle at 90% 80%,#29154f,transparent 35%),
    #05070c;
}

.container{
  width:min(1000px,92%);
  margin:auto;
  padding:45px 0;
}

.card{
  background:rgba(10,15,25,.82);
  border:1px solid rgba(255,255,255,.1);
  border-radius:28px;
  overflow:hidden;
  box-shadow:0 30px 90px #0009;
  backdrop-filter:blur(18px);
}

.hero{
  text-align:center;
  padding:55px 25px 40px;
  border-bottom:1px solid rgba(255,255,255,.08);
}

.avatar{
  width:105px;
  height:105px;
  margin:auto;
  display:grid;
  place-items:center;
  border-radius:50%;
  background:linear-gradient(135deg,#00e5a0,#467cff);
  color:#06120f;
  font-size:38px;
  font-weight:900;
  box-shadow:0 0 45px #00e5a044;
}

.hero h1{
  margin-top:20px;
  font-size:38px;
}

.badge{
  display:inline-block;
  margin-top:10px;
  padding:7px 14px;
  border-radius:30px;
  background:#102b25;
  color:#25e6a1;
  font-size:12px;
  font-weight:bold;
}

.hero p{
  max-width:650px;
  margin:18px auto 0;
  color:#9aabba;
  line-height:1.7;
}

.buttons{
  display:flex;
  justify-content:center;
  flex-wrap:wrap;
  gap:10px;
  margin-top:25px;
}

.btn{
  text-decoration:none;
  padding:13px 20px;
  border-radius:12px;
  border:1px solid #25364a;
  color:white;
  background:#0d1826;
  transition:.25s;
}

.btn:hover{
  transform:translateY(-3px);
  border-color:#00e5a0;
}

.btn.primary{
  color:#04120d;
  background:linear-gradient(135deg,#00e5a0,#42c8ff);
  border:0;
  font-weight:800;
}

.content{
  padding:30px;
}

.section{
  margin-bottom:30px;
}

.section h2{
  font-size:18px;
  margin-bottom:13px;
}

.section p{
  color:#91a4b7;
  line-height:1.7;
  font-size:14px;
}

.grid{
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:12px;
  margin-top:15px;
}

.item{
  padding:18px;
  border:1px solid #1b2b3d;
  border-radius:15px;
  background:#09121e;
}

.item strong{
  display:block;
  margin-bottom:7px;
}

.item span{
  color:#71879b;
  font-size:12px;
}

.links{
  display:grid;
  grid-template-columns:repeat(2,1fr);
  gap:12px;
}

.link{
  display:flex;
  align-items:center;
  gap:13px;
  padding:16px;
  color:#fff;
  text-decoration:none;
  background:#09121e;
  border:1px solid #1b2b3d;
  border-radius:14px;
  transition:.25s;
}

.link:hover{
  transform:translateY(-3px);
  border-color:#467cff;
  background:#0d1927;
}

.icon{
  width:40px;
  height:40px;
  display:grid;
  place-items:center;
  border-radius:11px;
  background:#142438;
  font-weight:bold;
}

.link small{
  display:block;
  color:#71879b;
  margin-top:3px;
}

.contact{
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:12px;
}

.contact-box{
  padding:18px;
  border-radius:14px;
  background:#09121e;
  border:1px solid #1b2b3d;
}

.contact-box small{
  color:#667c91;
}

.contact-box div{
  margin-top:7px;
  word-break:break-word;
}

.footer{
  text-align:center;
  padding:20px;
  color:#566c80;
  font-size:11px;
  border-top:1px solid #142333;
}

@media(max-width:700px){

  .hero{
    padding:40px 18px 30px;
  }

  .hero h1{
    font-size:30px;
  }

  .content{
    padding:20px;
  }

  .grid{
    grid-template-columns:1fr;
  }

  .links,
  .contact{
    grid-template-columns:1fr;
  }

}
</style>
</head>

<body>

<div class="container">

  <div class="card">

    <!-- HERO -->
    <section class="hero">

      <div class="avatar">AA</div>

      <h1>Abdul Ahad</h1>

      <span class="badge">● Available for Projects</span>

      <p>
        Welcome to my personal profile.
        এখানে আমার কাজ, প্রজেক্ট, যোগাযোগের তথ্য
        এবং গুরুত্বপূর্ণ লিংকগুলো একসাথে পাওয়া যাবে।
      </p>

      <div class="buttons">

        <a href="#contact" class="btn primary">
          Contact Me
        </a>

        <a href="#links" class="btn">
          My Links
        </a>

      </div>

    </section>


    <div class="content">

      <!-- ABOUT -->
      <section class="section">

        <h2>About Me</h2>

        <p>
          আমি আবদুল আহাদ। আমি ওয়েব ডিজাইন, ডিজিটাল
          প্রজেক্ট এবং বিভিন্ন creative project নিয়ে কাজ করি।
          এই পেজটি আমার personal/business profile-এর demo।
        </p>

      </section>


      <!-- SERVICES -->
      <section class="section">

        <h2>What I Do</h2>

        <div class="grid">

          <div class="item">
            <strong>Web Design</strong>
            <span>Modern responsive website design.</span>
          </div>

          <div class="item">
            <strong>HTML Projects</strong>
            <span>Single-file HTML demo projects.</span>
          </div>

          <div class="item">
            <strong>Creative Projects</strong>
            <span>Custom digital ideas and interfaces.</span>
          </div>

        </div>

      </section>


      <!-- LINKS -->
      <section class="section" id="links">

        <h2>My Links</h2>

        <div class="links">

          <a
            class="link"
            href="https://facebook.com/"
            target="_blank"
          >
            <div class="icon">f</div>
            <div>
              <strong>Facebook</strong>
              <small>My Facebook profile</small>
            </div>
          </a>


          <a
            class="link"
            href="https://instagram.com/"
            target="_blank"
          >
            <div class="icon">◎</div>
            <div>
              <strong>Instagram</strong>
              <small>My Instagram profile</small>
            </div>
          </a>


          <a
            class="link"
            href="https://youtube.com/"
            target="_blank"
          >
            <div class="icon">▶</div>
            <div>
              <strong>YouTube</strong>
              <small>My YouTube channel</small>
            </div>
          </a>


          <a
            class="link"
            href="#contact"
          >
            <div class="icon">@</div>
            <div>
              <strong>Email</strong>
              <small>Contact me directly</small>
            </div>
          </a>

        </div>

      </section>


      <!-- CONTACT -->
      <section class="section" id="contact">

        <h2>Contact Details</h2>

        <div class="contact">

          <div class="contact-box">
            <small>Name</small>
            <div>Abdul Ahad</div>
          </div>

          <div class="contact-box">
            <small>Email</small>
            <div>your@email.com</div>
          </div>

          <div class="contact-box">
            <small>Phone</small>
            <div>+880 1XXXXXXXXX</div>
          </div>

          <div class="contact-box">
            <small>Location</small>
            <div>Bangladesh</div>
          </div>

        </div>

      </section>

    </div>


    <footer class="footer">
      © <span id="year"></span> Abdul Ahad.
      All rights reserved.
    </footer>

  </div>

</div>


<script>
document.getElementById("year").textContent =
  new Date().getFullYear();

document.querySelectorAll('a[href^="#"]').forEach(link => {

  link.addEventListener("click", function(e){

    const target =
      document.querySelector(this.getAttribute("href"));

    if(target){

      e.preventDefault();

      target.scrollIntoView({
        behavior:"smooth"
      });

    }

  });

});
</script>

</body>
</html>
