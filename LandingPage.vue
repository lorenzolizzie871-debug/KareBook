<template>
  <div class="landing-page">
    <header class="header">
      <nav class="nav">
        <div class="logo">
          <img src="/images/karebook-logo.png" alt="KareBook Logo" />
          <span class="logo-text">KareBook</span>
        </div>
      </nav>
      <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700&family=Montserrat:wght@600;700;800&display=swap" rel="stylesheet">
    </header>

    <section class="hero">
      <div class="hero-container">
        <div class="hero-content">
          <p class="tagline">PREMIUM VIDEOKE RENTAL</p>
          <h1 class="hero-title">Sing Your Heart Out<br />Anytime, Anywhere</h1>
          <p class="hero-subtitle">
            Rent professional videoke machines for your parties, events, and celebrations.<br />
            Serving <strong>Victoria, Oriental Mindoro</strong> and nearby areas.
          </p>
          <div class="hero-buttons">
            <button class="browse-btn" @click="scrollToMachines">Browse Machines</button>
            <router-link to="/register" class="get-started-btn">
              Get Started
            </router-link>
          </div>
        </div>
        <div class="hero-image">
          <img src="/images/videoke-hero.jpg" alt="Videoke Machine" />
        </div>
      </div>
    </section>

    <section class="machines" id="machines">
      <h2 class="section-title">Our Machines</h2>
      <p class="section-subtitle">Browse our premium videoke sets</p>

      <div class="machine-grid">
        <div class="machine-card" v-for="machine in machines" :key="machine.id">
          <div class="card-image">
            <img :src="machine.image" :alt="machine.name" class="machine-photo" />
            <div class="card-badge">Popular</div>
          </div>
          <div class="machine-info">
            <h3 class="machine-name">{{ machine.name }}</h3>
            <p class="machine-desc">{{ machine.desc }}</p>

            <div class="rating">
              ⭐ {{ machine.rating }}
             <span class="reviews poppins-font">({{ machine.reviews }} reviews)</span>
            </div>

            <div class="branch">📍 {{ machine.branch }}</div>

            <div class="features">
              <span
                v-for="feature in machine.features"
                :key="feature"
                class="feature-tag"
                >{{ feature }}</span
              >
            </div>

            <div class="prices">
              <div class="price-row">
               <span class="poppins-font">Daily Rate</span>
                 <span class="price poppins-font">₱{{ machine.daily }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section class="how-it-works">
      <h2 class="section-title">How It Works</h2>
      <p class="section-subtitle">Get your videoke machine in 3 easy steps</p>

      <div class="steps-grid">
        <div class="step-item">
          <div class="step-number">1</div>
          <h3>Browse & Select</h3>
          <p>
            Choose from our wide selection of videoke machines that fit your
            needs and budget.
          </p>
        </div>
        <div class="step-item">
          <div class="step-number">2</div>
          <h3>Book & Pay</h3>
          <p>Secure your slot soon — feature coming soon!</p>
        </div>
        <div class="step-item">
          <div class="step-number">3</div>
          <h3>Enjoy & Sing</h3>
          <p>
            We deliver to your location in Oriental Mindoro. Set up and start
            singing!
          </p>
        </div>
      </div>
    </section>

    <section class="testimonials">
      <h2 class="section-title">What Our Customers Say</h2>
      <p class="section-subtitle">Join hundreds of satisfied singers</p>
      
      <div class="testimonials-grid">
        <div class="testimonial-card">
          <div class="testimonial-content">
            <p>"The sound quality was amazing! Perfect for our family reunion."</p>
          </div>
          <div class="testimonial-author">
            <strong>Maria Santos</strong>
            <span>Victoria</span>
          </div>
        </div>
        <div class="testimonial-card">
          <div class="testimonial-content">
            <p>"Very professional service and the machine was delivered on time."</p>
          </div>
          <div class="testimonial-author">
            <strong>Juan Dela Cruz</strong>
            <span>Oriental Mindoro</span>
          </div>
        </div>
      </div>
    </section>

    <footer class="footer">
      <div class="footer-container">
        <div class="footer-col brand">
          <div class="footer-logo">
            <img src="/images/karebook-logo.png" alt="KareBook Logo" />
            <span class="footer-text">KareBook</span>
          </div>
          <p class="tagline poppins-font">Your trusted videoke rental provider in Victoria, Oriental Mindoro.</p>
        </div>

        <div class="footer-col">
          <h4>Quick Links</h4>
          <ul>
            <li><a href="#">Facebook</a></li>
            <li><a href="#">Instagram</a></li>
          </ul>
        </div>

        <div class="footer-col">
          <h4>Service Area</h4>
          <ul>
            <li>Victoria, Oriental Mindoro</li>
            <li>Nearby Municipalities</li>
          </ul>
        </div>

        <div class="footer-col">
          <h4>Contact</h4>
          <ul>
            <li>Email: info@karebook.com</li>
            <li>Phone: +63 912 345 6789</li>
            <li>Support: 24/7 Available</li>
          </ul>
        </div>
      </div>

      <div class="footer-bottom">
        © 2025 KareBook. All rights reserved.
      </div>
    </footer>
  </div>
</template>

<script>
export default {
  name: "LandingPage",
  data() {
    return {
      machines: [
        {
          id: 1,
          name: "Karaoke Pro 3000",
          desc: "Professional-grade videoke machine with massive song library and premium sound system.",
          image: "/images/machines/pro3000.jpg",
          rating: 4.8,
          reviews: 127,
          branch: "Victoria Branch",
          features: ["50,000 Songs", "Dual Wireless Mics", "Echo Effect", "LED Display"],
          daily: 3500,
        },
        {
          id: 2,
          name: "Karaoke Lite Box",
          desc: "Compact and lightweight videoke set, perfect for small gatherings.",
          image: "/images/machines/litebox.jpg",
          rating: 4.6,
          reviews: 95,
          branch: "Victoria Branch",
          features: ["30,000 Songs", "Wireless Mic", "Bluetooth", "Portable"],
          daily: 2800,
        },
        {
          id: 3,
          name: "Party Max Sound",
          desc: "High-power videoke system with subwoofer and party lights.",
          image: "/images/machines/partymax.jpg",
          rating: 4.9,
          reviews: 210,
          branch: "Victoria Branch",
          features: ["70,000 Songs", "Dual Mics", "LED Lights", "Bass Boost"],
          daily: 4000,
        },
      ],
    };
  },
  methods: {
    scrollToMachines() {
      document.querySelector("#machines").scrollIntoView({ behavior: "smooth" });
    },
    goToRegister() {
      this.$router.push("/register");
    },
  },
};
</script>

<style scoped>
/* 🌈 GLOBAL RESET */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: "Poppins", sans-serif;
  color: #333;
  background-color: #fff;
  line-height: 1.6;
}

/* 🧭 HEADER */
.header {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 1000;
  background: #624d8f; /* Sophisticated purple from palette */
  backdrop-filter: blur(12px);
  padding: 1.5rem 2.5rem;
  box-shadow: 0 2px 20px rgba(98, 77, 143, 0.3);
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

/* LOGO */
.logo {
  display: flex;
  align-items: center;
  gap: 10px;
}

.logo img {
  height: 70px;
}

.logo-text {
  font-family: "Montserrat", sans-serif;
  color: #fff;
  font-size: 1.6rem;
  font-weight: 700;
}

/* 💜 HERO SECTION */
.hero {
  background: linear-gradient(135deg, #8f6ca3 0%, #624d8f 100%);
  color: white;
  padding: 140px 5% 100px;
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: left;
  position: relative;
  overflow: hidden;
}

.hero::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100" fill="%23ffffff" opacity="0.05"><path d="M30,30 Q50,10 70,30 T90,50 T70,70 T50,90 T30,70 T10,50 T30,30 Z"/></svg>');
  background-size: 200px;
  animation: float 20s infinite linear;
}

@keyframes float {
  0% { transform: translate(0, 0) rotate(0deg); }
  100% { transform: translate(-100px, -100px) rotate(360deg); }
}

.hero-container {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 5rem;
  align-items: center;
  max-width: 1300px;
  width: 100%;
  position: relative;
  z-index: 2;

}

/* ✨ Tagline Section (Text Side) */
.hero-content {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  justify-content: center;
  text-align: left;
  padding-left: 40px;
}

.tagline {
  font-family: "Montserrat", sans-serif;
  color: #e0bee0; /* Light lavender from palette */
  font-size: 16px;
  margin-bottom: 1rem;
  font-weight: 600;
  letter-spacing: 1px;
  text-transform: uppercase;
}

.hero-title {
  font-family: "Montserrat", sans-serif;
  font-size: 3.2rem;
  font-weight: 800;
  margin-bottom: 1rem;
  line-height: 1.2;
  color: white;
  text-shadow: 0 2px 10px rgba(0, 0, 0, 0.2);
}

.hero-subtitle {
  font-size: 1.2rem;
  font-weight: 400;
  margin-bottom: 2rem;
  font-family: "Poppins", sans-serif;
  color: #e0bee0;
  line-height: 1.8;
}

.hero-buttons {
  margin-top: 20px;
  display: flex;
  gap: 1.5rem;
}

/* ✨ Hero Image Side */
.hero-image {
  display: flex;
  justify-content: flex-end;
  align-items: center;
  position: relative;
  margin-left: 50px;
}

.hero-image img {
  width: 90%;
  max-width: 480px;
  border-radius: 16px;
  transform: translateX(40px);
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.3);
  border: 8px solid rgba(255, 255, 255, 0.1);
  transition: transform 0.3s ease;
}

.hero-image img:hover {
  transform: translateX(40px) scale(1.02);
}

/* BUTTONS */
.browse-btn,
.get-started-btn {
  padding: 14px 32px;
  border: none;
  border-radius: 10px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  font-family: "Poppins", sans-serif;
  font-size: 1rem;
  text-decoration: none;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
}

.browse-btn {
  background: white;
  color: #624d8f;
}

.browse-btn:hover {
  background: #e0bee0;
  transform: translateY(-3px);
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.3);
}

.get-started-btn {
  background: #624d8f;
  color: white;
  border: 2px solid white;
}

.get-started-btn:hover {
  background: white;
  color: #624d8f;
  transform: translateY(-3px);
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.3);
}

/* 🛠️ BROWSE MACHINES */
.machines {
  background: linear-gradient(to bottom, #fafafa 0%, #ffffff 100%);
  padding: 100px 5%;
  text-align: center;
  position: relative;
}

.machines::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 2px;
  background: linear-gradient(to right, transparent, #624d8f, transparent);
}

.machines h2 {
  font-family: "Montserrat", sans-serif;
  font-size: 2.2rem;
  font-weight: 700;
  color: #624d8f;
  margin-bottom: 0.5rem;
}

.section-subtitle {
  font-family:"Poppins", sans-serif;
  font-size: 1.1rem;
  color: #666;
  margin-bottom: 3rem;
}

.machine-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: 2.5rem;
  margin-top: 3rem;
}

.machine-card {
  background: white;
  border-radius: 16px;
  box-shadow: 0 8px 30px rgba(0, 0, 0, 0.08);
  overflow: hidden;
  transition: all 0.3s ease;
  border: 1px solid #f0f0f0;
  position: relative;
}

.machine-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 20px 40px rgba(98, 77, 143, 0.15);
}

.card-image {
  position: relative;
  overflow: hidden;
}

.machine-photo {
  width: 100%;
  height: 240px;
  object-fit: cover;
  transition: transform 0.3s ease;
}

.machine-card:hover .machine-photo {
  transform: scale(1.05);
}

.card-badge {
  position: absolute;
  top: 1rem;
  right: 1rem;
  background: #624d8f;
  color: white;
  padding: 0.5rem 1rem;
  border-radius: 20px;
  font-size: 0.8rem;
  font-weight: 600;
  font-family: "Poppins", sans-serif;
}

.machine-info {
  padding: 1.8rem;
  text-align: left;
}

.machine-name {
  font-family: "Montserrat", sans-serif;
  font-size: 1.4rem;
  font-weight: 700;
  margin-bottom: 0.5rem;
  color: #333;
}

.machine-desc {
  color: #666;
  font-size: 0.95rem;
  margin-bottom: 1rem;
  font-family: "Poppins", sans-serif;
  line-height: 1.6;
}

.rating {
  color: #fbbf24;
  font-weight: 600;
  margin-bottom: 0.8rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.branch,
.reviews {
  color: #777;
  font-size: 0.9rem;
  margin-bottom: 1rem;
}

.features {
  margin: 1.2rem 0;
}

.feature-tag {
  display: inline-block;
  background: #e0bee0;
  border-radius: 8px;
  padding: 6px 12px;
  margin: 4px;
  font-size: 0.85rem;
  font-family: "Poppins", sans-serif;
  color: #624d8f;
  font-weight: 500;
  border: 1px solid #d0a9d1;
}

.price-row {
  display: flex;
  justify-content: space-between;
  margin: 3px 0;
  font-weight: 600;
  margin-top: 1.5rem;
  padding-top: 1rem;
  border-top: 2px solid #f0f0f0;
}

.price {
  color: #624d8f;
  font-size: 1.3rem;
}

/* ⚙️ HOW IT WORKS */
.how-it-works {
  background: white;
  padding: 100px 5%;
  text-align: center;
  position: relative;
}

.how-it-works::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 2px;
  background: linear-gradient(to right, transparent, #8f6ca3, transparent);
}

.how-it-works .section-title {
  font-family: "Montserrat", sans-serif;
  font-size: 2.2rem;
  font-weight: 700;
  color: #624d8f;
  margin-bottom: 0.5rem;
}

.how-it-works .section-subtitle {
  font-family: "Poppins", sans-serif;
  font-size: 1.1rem;
  color: #666;
  margin-bottom: 3rem;
}

.steps-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 2.5rem;
  margin-top: 3rem;
}

.step-item {
  background: #fafafa;
  border-radius: 16px;
  padding: 2.5rem 2rem;
  box-shadow: 0 8px 30px rgba(0, 0, 0, 0.06);
  transition: all 0.3s ease;
  border: 1px solid #f0f0f0;
  position: relative;
}

.step-item:hover {
  transform: translateY(-5px);
  box-shadow: 0 15px 35px rgba(98, 77, 143, 0.1);
  background: white;
}

.step-number {
  width: 70px;
  height: 70px;
  background: linear-gradient(135deg, #624d8f, #8f6ca3);
  color: white;
  border-radius: 50%;
  display: flex;
  justify-content: center;
  align-items: center;
  margin: 0 auto 1.5rem;
  font-weight: bold;
  font-size: 1.5rem;
  font-family: "Montserrat", sans-serif;
  box-shadow: 0 8px 20px rgba(98, 77, 143, 0.3);
}

.step-item h3 {
  font-family: "Montserrat", sans-serif;
  font-size: 1.3rem;
  color: #333;
  margin-bottom: 1rem;
}

.step-item p {
  font-family: "Poppins", sans-serif;
  font-size: 1rem;
  color: #666;
  line-height: 1.7;
}

/* TESTIMONIALS */
.testimonials {
  background: linear-gradient(135deg, #e0bee0 0%, #d0a9d1 100%);
  padding: 100px 5%;
  text-align: center;
}

.testimonials .section-title {
  font-family: "Montserrat", sans-serif;
  font-size: 2.2rem;
  font-weight: 700;
  color: #624d8f;
  margin-bottom: 0.5rem;
}

.testimonials .section-subtitle {
  font-family: "Poppins", sans-serif;
  font-size: 1.1rem;
  color: #666;
  margin-bottom: 3rem;
}

.testimonials-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
  margin-top: 3rem;
}

.testimonial-card {
  background: white;
  border-radius: 16px;
  padding: 2.5rem;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
  text-align: left;
  position: relative;
}

.testimonial-card::before {
  content: '"';
  position: absolute;
  top: 1rem;
  left: 1.5rem;
  font-size: 4rem;
  color: #e0bee0;
  font-family: serif;
  line-height: 1;
}

.testimonial-content {
  margin-bottom: 1.5rem;
  position: relative;
  z-index: 2;
}

.testimonial-content p {
  font-family: "Poppins", sans-serif;
  font-size: 1rem;
  color: #555;
  line-height: 1.7;
  font-style: italic;
}

.testimonial-author {
  border-top: 1px solid #f0f0f0;
  padding-top: 1rem;
}

.testimonial-author strong {
  font-family: "Montserrat", sans-serif;
  color: #624d8f;
  display: block;
  margin-bottom: 0.3rem;
}

.testimonial-author span {
  font-family: "Poppins", sans-serif;
  color: #777;
  font-size: 0.9rem;
}

/* 🦶 FOOTER */
.footer {
  background: linear-gradient(135deg, #2d1b2d 0%, #1a0f1a 100%);
  color: white;
  padding: 80px 5% 30px;
  margin-top: 100px;
}

.footer-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 3rem;
  max-width: 1200px;
  margin: 0 auto;
}

.footer-logo {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 1.5rem;
}

.footer-logo img {
  height: 35px;
}

.footer-text {
  font-family: "Montserrat", sans-serif;
  font-weight: bold;
  font-size: 1.4rem;
}

.footer-col h4 {
  font-family: "Montserrat", sans-serif;
  color: #d0a9d1;
  margin-bottom: 1.5rem;
  font-size: 1.2rem;
}

.footer-col li {
  list-style: none;
  margin-bottom: 0.8rem;
  font-family: "Poppins", sans-serif;
  color: #DDD;
}

.footer-col a {
  color: #DDD;
  text-decoration: none;
  display: block;
  margin: 0.5rem 0;
  font-family: "Poppins", sans-serif;
  transition: all 0.3s ease;
  padding: 0.3rem 0;
}

.footer-col a:hover {
  color: #d0a9d1;
  transform: translateX(5px);
}

.footer-bottom {
  text-align: center;
  border-top: 1px solid #333;
  margin-top: 3rem;
  padding-top: 2rem;
  color: #AAA;
  font-size: 0.9rem;
  font-family: "Poppins", sans-serif;
}

/* 📱 RESPONSIVE */
@media (max-width: 900px) {
  .hero-container {
    grid-template-columns: 1fr;
    text-align: center;
    gap: 3rem;
  }

  .hero-content {
    align-items: center;
    padding-left: 0;
  }

  .hero-image {
    justify-content: center;
    transform: none;
  }

  .hero-image img {
    transform: none;
  }

  .hero-buttons {
    justify-content: center;
    flex-wrap: wrap;
  }

  .header {
    padding: 1rem 1.5rem;
  }

  .hero-title {
    font-size: 2.5rem;
  }
}

@media (max-width: 600px) {
  .hero-title {
    font-size: 2rem;
  }
  
  .hero-subtitle {
    font-size: 1rem;
  }
  
  .hero-buttons {
    flex-direction: column;
    width: 100%;
  }
  
  .browse-btn, .get-started-btn {
    width: 100%;
  }

  .machine-grid {
    grid-template-columns: 1fr;
  }

  .steps-grid {
    grid-template-columns: 1fr;
  }
}
</style>