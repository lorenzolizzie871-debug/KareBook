<template>
  <div class="register-page">
    <!-- HEADER -->
    <header class="header">
      <nav class="nav">
        <div class="logo">
          <img src="/images/karebook-logo.png" alt="KareBook Logo" />
          <span class="logo-text">KareBook</span>
        </div>
        <a href="/" class="nav-link">Home</a>
      </nav>
       <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700&family=Montserrat:wght@600;700;800&display=swap" rel="stylesheet">
    </header>

    <!-- REGISTER FORM -->
    <main class="register-section">
      <div class="register-card">
        <div class="register-header">
          <h1 class="register-title">Create Your Account</h1>
          <p class="register-subtitle">Join KareBook today</p>
        </div>

        <div v-if="loading" class="loading">
          <p>Creating your account...</p>
        </div>

        <!-- Main Error Message -->
        <div v-if="error" class="error-message">{{ error }}</div>

        <form class="register-form" @submit.prevent="handleRegister">
          <div class="form-row">
            <input type="text" v-model="registerData.firstName" placeholder="First Name" required />
            <input type="text" v-model="registerData.lastName" placeholder="Last Name" required />
          </div>

          <input type="email" v-model="registerData.email" placeholder="Email address" required />
          <input type="tel" v-model="registerData.phone" placeholder="Phone Number" required />
          <input type="text" v-model="registerData.address" placeholder="Address in Victoria, Oriental Mindoro" required />

          <div class="form-row">
            <input type="password" v-model="registerData.password" placeholder="Password (min. 6 characters)" required />
            <input type="password" v-model="registerData.confirmPassword" placeholder="Confirm Password" required />
          </div>

          <button
            type="submit"
            class="register-submit-btn"
            :disabled="loading"
          >
            {{ loading ? 'Creating Account...' : 'Sign Up' }}
          </button>
        </form>

        <div class="login-link">
          Already have an account? <a href="/login">Login here</a>
        </div>
      </div>
    </main>

    <!-- FOOTER -->
    <footer class="footer">
      © 2025 KareBook. All rights reserved.
    </footer>
  </div>
</template>

<script>
import { createUserWithEmailAndPassword } from 'firebase/auth'
import { doc, setDoc, serverTimestamp } from 'firebase/firestore'
import { auth, db } from '../firebase/config'

export default {
  name: 'RegisterPage',
  data() {
    return {
      loading: false,
      error: '',
      registerData: {
        firstName: '',
        lastName: '',
        email: '',
        phone: '',
        address: '',
        password: '',
        confirmPassword: ''
      }
    }
  },

  methods: {
    validateForm() {
      // Validate name fields
      if (!this.registerData.firstName.trim()) {
        this.error = 'First name is required'
        return false
      }

      if (!this.registerData.lastName.trim()) {
        this.error = 'Last name is required'
        return false
      }

      // Validate email
      if (!this.registerData.email.trim()) {
        this.error = 'Email is required'
        return false
      } else if (!this.isValidEmail(this.registerData.email)) {
        this.error = 'Please enter a valid email address'
        return false
      }

      // Validate phone number
      if (!this.registerData.phone.trim()) {
        this.error = 'Phone number is required'
        return false
      } else if (!this.isValidPhone(this.registerData.phone)) {
        this.error = 'Please enter a valid phone number'
        return false
      }

      // Validate address
      if (!this.registerData.address.trim()) {
        this.error = 'Address is required'
        return false
      }

      // Validate password
      if (!this.registerData.password) {
        this.error = 'Password is required'
        return false
      } else if (this.registerData.password.length < 6) {
        this.error = 'Password must be at least 6 characters'
        return false
      }

      // Validate confirm password
      if (!this.registerData.confirmPassword) {
        this.error = 'Please confirm your password'
        return false
      } else if (this.registerData.password !== this.registerData.confirmPassword) {
        this.error = 'Passwords do not match'
        return false
      }

      return true
    },

    isValidEmail(email) {
      const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
      return emailRegex.test(email)
    },

    isValidPhone(phone) {
      // Remove spaces and check if it's a valid phone number
      const cleanPhone = phone.replace(/\s/g, '')
      const phoneRegex = /^[0-9+\-()]{10,}$/
      return phoneRegex.test(cleanPhone)
    },

    // 🧾 Handle Registration
    async handleRegister() {
      this.error = ''

      // Final validation before submission
      if (!this.validateForm()) {
        return
      }

      this.loading = true

      try {
        // 1️⃣ Create Firebase Auth account
        const userCredential = await createUserWithEmailAndPassword(
          auth,
          this.registerData.email,
          this.registerData.password
        )
        const user = userCredential.user

        // 2️⃣ Common user info
        const userData = {
          uid: user.uid,
          firstName: this.registerData.firstName,
          lastName: this.registerData.lastName,
          email: this.registerData.email,
          phone: this.registerData.phone,
          address: this.registerData.address,
          role: 'user',
          createdAt: serverTimestamp(),
          status: 'active'
        }

        // 3️⃣ Save to users collection
        await setDoc(doc(db, 'users', user.uid), userData)

        // 4️⃣ For admin summary
        await setDoc(doc(db, 'allUsers', user.uid), {
          uid: user.uid,
          email: this.registerData.email,
          role: 'user',
          name: `${this.registerData.firstName} ${this.registerData.lastName}`,
          createdAt: serverTimestamp()
        })

        // 5️⃣ Success!
        alert('✅ Registration successful! Redirecting to login...')
        setTimeout(() => (window.location.href = '/login'), 2000)
      } catch (err) {
        this.error = 'Registration failed: ' + err.message
      } finally {
        this.loading = false
      }
    }
  }
}
</script>

<style scoped>
.register-page {
  min-height: 100vh;
  background: #8f6ca3 ;
  display: flex;
  flex-direction: column;
}

/* HEADER */
.header {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 1000;
  background: rgba(98, 77, 143, 0.95);
  backdrop-filter: blur(10px);
  padding: 1.5rem 2.5rem;
  box-shadow: 0 2px 20px rgba(98, 77, 143, 0.3);
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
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
  font-size: 1.6rem;
  font-weight: 700;
}

.nav-link {
  font-family: "Montserrat", sans-serif;
  color: #fff;
  font-size: 1.1rem;
  font-weight: 500;
  text-decoration: none;
  transition: color 0.3s ease;
}

.nav-link:hover {
  color: #e0bee0;
}

/* REGISTER SECTION */
.register-section {
  flex: 1;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 120px 1rem 2rem;
  font-family: "Montserrat", sans-serif;
}

.register-card {
  background: rgb(255, 255, 255);
  border-radius: 20px;
  padding: 3rem 2.5rem;
  width: 100%;
  max-width: 500px;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
  backdrop-filter: blur(8px);
  border: 1px solid rgba(255, 255, 255, 0.2);
  animation: fadeIn 0.6s ease;
}

.register-header {
  text-align: center;
  margin-bottom: 2rem;
}

.register-title {
  font-size: 2rem;
  margin-bottom: 0.5rem;
  font-family: "Montserrat", sans-serif;
  color: #624d8f;
  font-weight: 700;
}

.register-subtitle {
  font-size: 1rem;
  color: #666;
  font-family: "Poppins", sans-serif;
  font-weight: 400;
}

/* FORM STYLES */
.register-form {
  font-family: "Montserrat", sans-serif;
}

.register-form input {
  width: 100%;
  padding: 1rem 1.2rem;
  border: 2px solid #dee3e8;
  border-radius: 12px;
  margin-bottom: 1.2rem;
  transition: all 0.3s ease;
  background: #fff;
  font-family: "Poppins", sans-serif;
  font-size: 1rem;
  box-sizing: border-box;
}

.register-form input:focus {
  outline: none;
  border-color: #624d8f;
  box-shadow: 0 0 0 3px rgba(98, 77, 143, 0.1);
  background: #fff;
}

.register-form input::placeholder {
  font-family: "Poppins", sans-serif;
  font-weight: 400;
  color: #a7a1a1;
}

.form-row {
  display: flex;
  gap: 1rem;
}

.form-row input {
  flex: 1;
}

.register-submit-btn {
  width: 100%;
  background: linear-gradient(135deg, #624d8f, #8f6ca3);
  color: white;
  border: none;
  border-radius: 12px;
  padding: 1.2rem;
  font-size: 1.1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  margin-top: 1rem;
  font-family: "Montserrat", sans-serif;
  box-shadow: 0 8px 20px rgba(98, 77, 143, 0.3);
}

.register-submit-btn:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 12px 25px rgba(98, 77, 143, 0.4);
}

.register-submit-btn:disabled {
  opacity: 0.7;
  cursor: not-allowed;
  transform: none;
}

.login-link {
  text-align: center;
  margin-top: 2rem;
  font-family: "Poppins", sans-serif;
  color: #555;
  font-size: 1rem;
}

.login-link a {
  color: #624d8f;
  font-weight: 600;
  text-decoration: none;
  font-family: "Montserrat", sans-serif;
  transition: color 0.3s ease;
}

.login-link a:hover {
  color: #8f6ca3;
  text-decoration: underline;
}

/* FOOTER */
.footer {
  background: #2d1b2d;
  color: white;
  text-align: center;
  padding: 1.5rem;
  font-size: 0.9rem;
  font-family: "Poppins", sans-serif;
  margin-top: auto;
}

/* ERROR STYLES */
.error-message {
  background: #ffebee;
  color: #c62828;
  padding: 1rem;
  border-radius: 12px;
  margin-bottom: 1.5rem;
  text-align: center;
  font-weight: 500;
  border: 1px solid #ffcdd2;
  font-family: "Poppins", sans-serif;
}

.loading {
  text-align: center;
  padding: 1.5rem;
  background: #e8f4fd;
  border-radius: 12px;
  margin-bottom: 1.5rem;
  color: #624d8f;
  font-weight: 500;
  font-family: "Poppins", sans-serif;
}

.loading p {
  font-family: "Poppins", sans-serif;
  margin: 0;
}

/* ANIMATIONS */
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}

/* RESPONSIVE DESIGN */
@media (max-width: 768px) {
  .header {
    padding: 1rem 1.5rem;
  }
  
  .register-card {
    padding: 2rem 1.5rem;
    margin: 1rem;
  }
  
  .register-title {
    font-size: 1.7rem;
  }
  
  .register-section {
    padding: 100px 1rem 1rem;
  }
  
  .form-row {
    flex-direction: column;
    gap: 0;
  }
}

@media (max-width: 480px) {
  .logo-text {
    font-size: 1.4rem;
  }
  
  .nav-link {
    font-size: 1rem;
  }
  
  .register-card {
    padding: 1.5rem 1.2rem;
  }
  
  .register-title {
    font-size: 1.5rem;
  }
  
  .register-form input {
    padding: 0.9rem 1rem;
  }
  
  .register-submit-btn {
    padding: 1rem;
  }
}
</style>