<template>
  <div class="owner-landing-page">
    <!-- HEADER -->
    <header class="header">
      <nav class="nav">
        <div class="logo">
          <img src="/images/karebook-logo.png" alt="KareBook Logo" />
          <span class="logo-text">KareBook - Business Portal</span>
        </div>
        <div class="nav-links">
          <a href="/" class="nav-link">Main Site</a>
          <a href="/owner-login" class="nav-link">Login</a>
        </div>
      </nav>
      <link
        href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700&family=Montserrat:wght@600;700;800&display=swap"
        rel="stylesheet"
      >
    </header>

    <!-- HERO SECTION -->
    <section class="hero">
      <div class="hero-container">
        <div class="hero-content">
          <p class="tagline">FOR BUSINESS OWNERS</p>
          <h1 class="hero-title">Grow Your Videoke<br />Rental Business</h1>
          <p class="hero-subtitle">
            Join our platform and connect with thousands of customers in<br />
            <strong>Victoria, Oriental Mindoro</strong> and nearby areas.
          </p>
          <div class="hero-buttons">
            <button class="learn-more-btn" @click="scrollToBenefits">Learn More</button>
            <router-link to="/owner-register" class="get-started-btn">
              Get Started
            </router-link>
          </div>
          
          <div class="hero-stats">
            <div class="stat">
              <div class="stat-number">500+</div>
              <div class="stat-label">Active Customers</div>
            </div>
            <div class="stat">
              <div class="stat-number">50+</div>
              <div class="stat-label">Business Partners</div>
            </div>
            <div class="stat">
              <div class="stat-number">95%</div>
              <div class="stat-label">Satisfaction Rate</div>
            </div>
          </div>
        </div>
        <div class="hero-image">
          <img src="https://images.unsplash.com/photo-1556761175-5973dc0f32e7?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=800&q=80" alt="Business Owner Managing Rentals" />
          <div class="floating-element element-1"></div>
          <div class="floating-element element-2"></div>
          <div class="floating-element element-3"></div>
        </div>
      </div>
    </section>

    <!-- BENEFITS SECTION -->
    <section class="benefits" id="benefits">
      <div class="container">
        <h2 class="section-title">Why Partner With KareBook?</h2>
        <p class="section-subtitle">Maximize your rental business potential with our comprehensive platform</p>

        <div class="benefits-grid">
          <div class="benefit-card" v-for="(benefit, index) in benefits" :key="index" :style="{ animationDelay: `${index * 0.1}s` }">
            <div class="benefit-icon">
              {{ benefit.icon }}
            </div>
            <h3>{{ benefit.title }}</h3>
            <p>{{ benefit.description }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- HOW IT WORKS SECTION -->
    <section class="how-it-works">
      <div class="container">
        <h2 class="section-title">Get Started in 3 Simple Steps</h2>
        <p class="section-subtitle">Begin your journey to business growth today</p>

        <div class="steps-grid">
          <div class="step-item" v-for="(step, index) in steps" :key="index" :style="{ animationDelay: `${index * 0.2}s` }">
            <div class="step-number">{{ step.number }}</div>
            <div class="step-content">
              <h3>{{ step.title }}</h3>
              <p>{{ step.description }}</p>
            </div>
          </div>
        </div>

        <div class="cta-section">
          <h3>Ready to Transform Your Business?</h3>
          <p>Join our network of successful videoke rental entrepreneurs</p>
          <router-link to="/owner-register" class="cta-button">
            Start Your Journey Today
          </router-link>
        </div>
      </div>
    </section>

    <!-- TESTIMONIALS SECTION -->
    <section class="testimonials">
      <div class="container">
        <h2 class="section-title">Success Stories</h2>
        <p class="section-subtitle">Hear from our valued business partners</p>

        <div class="testimonials-grid">
          <div class="testimonial-card" v-for="(testimonial, index) in testimonials" :key="index" :style="{ animationDelay: `${index * 0.15}s` }">
            <div class="testimonial-content">
              <div class="stars">★★★★★</div>
              <p>"{{ testimonial.quote }}"</p>
            </div>
            <div class="testimonial-author">
              <div class="author-info">
                <div class="author-name">{{ testimonial.name }}</div>
                <div class="author-business">{{ testimonial.business }}</div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- FOOTER -->
    <footer class="footer">
      <div class="container">
        <div class="footer-content">
          <div class="footer-section">
            <div class="footer-logo">
              <img src="/images/karebook-logo.png" alt="KareBook Logo" />
              <span class="footer-text">KareBook Business</span>
            </div>
            <p class="footer-desc">Your trusted partner in growing your videoke rental business in Oriental Mindoro.</p>
          </div>

          <div class="footer-section">
            <h4>For Owners</h4>
            <ul>
              <li><a href="/owner-register">Register Business</a></li>
              <li><a href="/owner-login">Owner Login</a></li>
              <li><a href="#">Business Resources</a></li>
            </ul>
          </div>

          <div class="footer-section">
            <h4>Support</h4>
            <ul>
              <li><a href="#">Help Center</a></li>
              <li><a href="#">Contact Support</a></li>
              <li><a href="#">FAQs</a></li>
            </ul>
          </div>

          <div class="footer-section">
            <h4>Contact</h4>
            <ul>
              <li>📧 partners@karebook.com</li>
              <li>📞 +63 912 345 6789</li>
              <li>🕒 8:00 AM - 8:00 PM</li>
            </ul>
          </div>
        </div>

        <div class="footer-bottom">
          © 2025 KareBook Business Platform. All rights reserved.
        </div>
      </div>
    </footer>
  </div>
</template>

<script>
export default {
  name: "OwnerLandingPage",
  data() {
    return {
      benefits: [
        {
          icon: "👥",
          title: "Expand Your Reach",
          description: "Get discovered by thousands of customers actively searching for videoke rentals in your area."
        },
        {
          icon: "💰",
          title: "Increase Revenue",
          description: "Boost your bookings and revenue with our streamlined booking system and customer management tools."
        },
        {
          icon: "⚡",
          title: "Streamlined Operations",
          description: "Manage your inventory, bookings, and payments efficiently with our intuitive dashboard."
        },
        {
          icon: "🔒",
          title: "Secure Payments",
          description: "Receive payments securely and reliably through our trusted payment processing system."
        },
        {
          icon: "📊",
          title: "Business Analytics",
          description: "Track performance, customer trends, and optimize your business with detailed insights."
        },
        {
          icon: "📱",
          title: "Marketing Support",
          description: "We promote your business through our platform and marketing initiatives to drive more customers."
        }
      ],
      steps: [
        {
          number: "1",
          title: "Register Your Business",
          description: "Create your business account and provide your shop details for verification."
        },
        {
          number: "2",
          title: "List Your Equipment",
          description: "Add your videoke machines with photos, specifications, and competitive pricing."
        },
        {
          number: "3",
          title: "Start Accepting Bookings",
          description: "Manage reservations and grow your rental business with our support system."
        }
      ],
      testimonials: [
        {
          quote: "Since joining KareBook, my rental bookings have increased by 200%. The platform made it incredibly easy to reach new customers and manage my business efficiently.",
          name: "Maria Santos",
          business: "MJ's Videoke Rental"
        },
        {
          quote: "The booking management system has saved me countless hours. I can now focus on providing excellent service while the platform handles customer acquisition.",
          name: "Robert Cruz",
          business: "RS Karaoke Hub"
        },
        {
          quote: "KareBook helped me turn my small side business into a thriving enterprise. The support team is responsive and the platform is incredibly user-friendly.",
          name: "Lisa Reyes",
          business: "Party Sounds Co."
        }
      ]
    };
  },
  methods: {
    scrollToBenefits() {
      document.querySelector("#benefits").scrollIntoView({ behavior: "smooth" });
    }
  }
};
</script>

<style scoped>
.owner-landing-page {
  min-height: 100vh;
  background: #ffffff;
}

/* Global Container */
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
}

/* HEADER */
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
  width: 100%;
}

.logo {
  display: flex;
  align-items: center;
  gap: 10px;
}

.logo img {
  height: 60px;
}

.logo-text {
  font-family: "Montserrat", sans-serif;
  color: #fff;
  font-size: 1.4rem;
  font-weight: 700;
}

.nav-links {
  display: flex;
  align-items: center;
  gap: 2rem;
}

.nav-link {
  font-family: "Montserrat", sans-serif;
  color: #fff;
  font-size: 1rem;
  font-weight: 500;
  text-decoration: none;
  transition: color 0.3s ease;
}

.nav-link:hover {
  color: #e0bee0;
}

/* HERO SECTION */
.hero {
  background: linear-gradient(135deg, #624d8f 0%, #8f6ca3 100%);
  color: white;
  padding: 140px 5% 100px;
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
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
  background-size: 150px;
  animation: float 20s infinite linear;
}

@keyframes float {
  0% { transform: translate(0, 0) rotate(0deg); }
  100% { transform: translate(-100px, -100px) rotate(360deg); }
}

.hero-container {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: center;
  max-width: 1200px;
  width: 100%;
  position: relative;
  z-index: 2;
}

.hero-content {
  text-align: left;
  animation: fadeInUp 1s ease;
}

.tagline {
  font-family: "Montserrat", sans-serif;
  font-size: 1rem;
  font-weight: 600;
  color: #e0bee0;
  margin-bottom: 1rem;
  text-transform: uppercase;
  letter-spacing: 1px;
  animation: fadeInUp 1s ease 0.2s both;
}

.hero-title {
  font-family: "Montserrat", sans-serif;
  font-size: 3.2rem;
  font-weight: 800;
  margin-bottom: 1.5rem;
  line-height: 1.2;
  animation: fadeInUp 1s ease 0.4s both;
}

.hero-subtitle {
  font-family: "Poppins", sans-serif;
  font-size: 1.2rem;
  font-weight: 400;
  margin-bottom: 2rem;
  line-height: 1.6;
  color: #e0bee0;
  animation: fadeInUp 1s ease 0.6s both;
}

.hero-subtitle strong {
  color: white;
}

.hero-buttons {
  display: flex;
  gap: 1rem;
  margin-bottom: 3rem;
  animation: fadeInUp 1s ease 0.8s both;
}

.learn-more-btn,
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
}

.learn-more-btn {
  background: transparent;
  color: white;
  border: 2px solid white;
}

.learn-more-btn:hover {
  background: white;
  color: #624d8f;
  transform: translateY(-2px);
}

.get-started-btn {
  background: white;
  color: #624d8f;
  border: 2px solid white;
}

.get-started-btn:hover {
  background: #f8fafc;
  transform: translateY(-2px);
  box-shadow: 0 8px 25px rgba(255, 255, 255, 0.2);
}

.hero-stats {
  display: flex;
  gap: 3rem;
  animation: fadeInUp 1s ease 1s both;
}

.stat {
  text-align: left;
}

.stat-number {
  font-family: "Montserrat", sans-serif;
  font-size: 2rem;
  font-weight: 700;
  color: white;
  margin-bottom: 0.5rem;
}

.stat-label {
  font-family: "Poppins", sans-serif;
  font-size: 0.9rem;
  color: #e0bee0;
}

.hero-image {
  display: flex;
  justify-content: flex-end;
  align-items: center;
  position: relative;
  animation: fadeInRight 1s ease 0.5s both;
}

.hero-image img {
  width: 100%;
  max-width: 500px;
  border-radius: 15px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
  transform: perspective(1000px) rotateY(-5deg) rotateX(5deg);
  transition: transform 0.5s ease;
}

.hero-image img:hover {
  transform: perspective(1000px) rotateY(0deg) rotateX(0deg) scale(1.02);
}

.floating-element {
  position: absolute;
  font-size: 2rem;
  animation: floatElement 3s ease-in-out infinite;
}

.element-1 {
  top: 20%;
  left: 10%;
  animation-delay: 0s;
}

.element-2 {
  top: 60%;
  right: 15%;
  animation-delay: 1s;
}

.element-3 {
  bottom: 20%;
  left: 20%;
  animation-delay: 2s;
}

@keyframes floatElement {
  0%, 100% { transform: translateY(0px) rotate(0deg); }
  50% { transform: translateY(-20px) rotate(180deg); }
}

/* BENEFITS SECTION */
.benefits {
  background: linear-gradient(to bottom, #f8f6ff 0%, #ffffff 100%);
  padding: 100px 0;
  text-align: center;
}

.section-title {
  font-family: "Montserrat", sans-serif;
  font-size: 2.5rem;
  font-weight: 700;
  color: #624d8f;
  margin-bottom: 1rem;
  animation: fadeInUp 0.8s ease;
}

.section-subtitle {
  font-family: "Poppins", sans-serif;
  font-size: 1.1rem;
  color: #8f6ca3;
  margin-bottom: 4rem;
  max-width: 600px;
  margin-left: auto;
  margin-right: auto;
  animation: fadeInUp 0.8s ease 0.2s both;
}

.benefits-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: 2rem;
}

.benefit-card {
  background: white;
  padding: 3rem 2rem;
  border-radius: 15px;
  box-shadow: 0 8px 30px rgba(98, 77, 143, 0.1);
  transition: all 0.3s ease;
  text-align: center;
  animation: fadeInUp 0.8s ease both;
}

.benefit-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 15px 40px rgba(98, 77, 143, 0.15);
}

.benefit-icon {
  font-size: 3rem;
  margin-bottom: 1.5rem;
}

.benefit-card h3 {
  font-family: "Montserrat", sans-serif;
  font-size: 1.4rem;
  font-weight: 600;
  color: #624d8f;
  margin-bottom: 1rem;
}

.benefit-card p {
  font-family: "Poppins", sans-serif;
  font-size: 1rem;
  color: #666;
  line-height: 1.6;
}

/* HOW IT WORKS SECTION */
.how-it-works {
  background: white;
  padding: 100px 0;
  text-align: center;
}

.steps-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 3rem;
  margin: 4rem auto;
}

.step-item {
  display: flex;
  align-items: flex-start;
  gap: 2rem;
  text-align: left;
  padding: 2rem;
  background: #fafafa;
  border-radius: 15px;
  transition: all 0.3s ease;
  animation: fadeInUp 0.8s ease both;
}

.step-item:hover {
  background: white;
  transform: translateY(-5px);
  box-shadow: 0 10px 30px rgba(98, 77, 143, 0.1);
}

.step-number {
  width: 70px;
  height: 70px;
  background: linear-gradient(135deg, #624d8f, #8f6ca3);
  color: white;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.8rem;
  font-weight: 800;
  font-family: "Montserrat", sans-serif;
  flex-shrink: 0;
  box-shadow: 0 8px 20px rgba(98, 77, 143, 0.3);
}

.step-content h3 {
  font-family: "Montserrat", sans-serif;
  font-size: 1.4rem;
  color: #624d8f;
  margin-bottom: 1rem;
}

.step-content p {
  font-family: "Poppins", sans-serif;
  font-size: 1rem;
  color: #666;
  line-height: 1.7;
}

.cta-section {
  background: linear-gradient(135deg, #624d8f, #8f6ca3);
  color: white;
  padding: 4rem 2rem;
  border-radius: 20px;
  margin-top: 4rem;
  text-align: center;
  animation: fadeInUp 1s ease;
}

.cta-section h3 {
  font-family: "Montserrat", sans-serif;
  font-size: 2rem;
  margin-bottom: 1rem;
}

.cta-section p {
  font-family: "Poppins", sans-serif;
  font-size: 1.1rem;
  margin-bottom: 2rem;
  color: #e0bee0;
}

.cta-button {
  background: white;
  color: #624d8f;
  padding: 16px 40px;
  border-radius: 12px;
  text-decoration: none;
  font-family: "Poppins", sans-serif;
  font-weight: 600;
  font-size: 1.1rem;
  transition: all 0.3s ease;
  display: inline-block;
}

.cta-button:hover {
  transform: translateY(-3px);
  box-shadow: 0 12px 30px rgba(255, 255, 255, 0.2);
}

/* TESTIMONIALS SECTION */
.testimonials {
  background: linear-gradient(135deg, #e0bee0 0%, #d0a9d1 100%);
  padding: 100px 0;
  text-align: center;
}

.testimonials .section-title {
  color: #624d8f;
}

.testimonials .section-subtitle {
  color: #8f6ca3;
}

.testimonials-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: 2.5rem;
  margin-top: 4rem;
}

.testimonial-card {
  background: white;
  padding: 2.5rem;
  border-radius: 15px;
  box-shadow: 0 10px 30px rgba(98, 77, 143, 0.1);
  text-align: left;
  animation: fadeInUp 0.8s ease both;
}

.stars {
  color: #fbbf24;
  font-size: 1.2rem;
  margin-bottom: 1.5rem;
}

.testimonial-content p {
  color: #555;
  font-family: "Poppins", sans-serif;
  font-size: 1.1rem;
  line-height: 1.7;
  font-style: italic;
  margin-bottom: 2rem;
}

.testimonial-author {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding-top: 1.5rem;
  border-top: 1px solid #f0f0f0;
}

.author-info {
  flex: 1;
}

.author-name {
  font-family: "Montserrat", sans-serif;
  color: #624d8f;
  font-weight: 600;
  display: block;
  margin-bottom: 0.3rem;
}

.author-business {
  font-family: "Poppins", sans-serif;
  color: #8f6ca3;
  font-size: 0.9rem;
}

/* FOOTER */
.footer {
  background: linear-gradient(135deg, #2d1b2d 0%, #1a0f1a 100%);
  color: white;
  padding: 80px 0 30px;
}

.footer-content {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 3rem;
  margin-bottom: 3rem;
}

.footer-section h4 {
  font-family: "Montserrat", sans-serif;
  color: #e0bee0;
  margin-bottom: 1.5rem;
  font-size: 1.2rem;
}

.footer-logo {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 1.5rem;
}

.footer-logo img {
  height: 40px;
}

.footer-text {
  font-family: "Montserrat", sans-serif;
  font-weight: 800;
  font-size: 1.8rem;
  color: #e0bee0;
}

.footer-desc {
  color: #d0a9d1;
  font-family: "Poppins", sans-serif;
  margin-bottom: 2rem;
  line-height: 1.6;
}

.footer-section ul {
  list-style: none;
}

.footer-section li {
  margin-bottom: 0.8rem;
  font-family: "Poppins", sans-serif;
  color: #d0a9d1;
}

.footer-section a {
  color: #d0a9d1;
  text-decoration: none;
  transition: color 0.3s ease;
}

.footer-section a:hover {
  color: #e0bee0;
}

.footer-bottom {
  text-align: center;
  padding-top: 2rem;
  border-top: 1px solid rgba(224, 190, 224, 0.2);
  color: #a586bb;
  font-family: "Poppins", sans-serif;
}

/* ANIMATIONS */
@keyframes slideDown {
  from {
    transform: translateY(-100%);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes fadeInRight {
  from {
    opacity: 0;
    transform: translateX(30px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

/* RESPONSIVE DESIGN */
@media (max-width: 1024px) {
  .hero-title {
    font-size: 2.8rem;
  }
  
  .hero-container {
    gap: 3rem;
  }
}

@media (max-width: 768px) {
  .header {
    padding: 1rem 1.5rem;
  }
  
  .logo-text {
    font-size: 1.2rem;
  }
  
  .nav-links {
    gap: 1rem;
  }
  
  .hero {
    padding: 120px 5% 60px;
  }
  
  .hero-container {
    grid-template-columns: 1fr;
    gap: 3rem;
    text-align: center;
  }
  
  .hero-content {
    text-align: center;
  }
  
  .hero-title {
    font-size: 2.5rem;
  }
  
  .hero-buttons {
    flex-direction: column;
    align-items: center;
  }
  
  .hero-stats {
    justify-content: center;
    gap: 2rem;
  }
  
  .benefits-grid {
    grid-template-columns: 1fr;
  }
  
  .steps-grid {
    grid-template-columns: 1fr;
  }
  
  .step-item {
    flex-direction: column;
    text-align: center;
    gap: 1.5rem;
  }
  
  .testimonials-grid {
    grid-template-columns: 1fr;
  }
  
  .footer-content {
    grid-template-columns: 1fr;
    text-align: center;
  }
  
  .footer-logo {
    justify-content: center;
  }
}

@media (max-width: 480px) {
  .hero-title {
    font-size: 2rem;
  }
  
  .section-title {
    font-size: 2rem;
  }
  
  .benefit-card,
  .step-item,
  .testimonial-card {
    padding: 2rem 1.5rem;
  }
  
  .benefit-icon {
    font-size: 2.5rem;
  }
  
  .hero-stats {
    flex-direction: column;
    gap: 1.5rem;
  }
}
</style>