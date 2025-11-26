<template>
  <div class="login-page">
    <!-- HEADER -->
    <header class="header">
      <nav class="nav">
        <div class="logo">
          <img src="/images/karebook-logo.png" alt="KareBook Logo" />
          <span class="logo-text">KareBook - Owner</span>
        </div>
        <div class="nav-links">
          <router-link to="/owner" class="nav-link">Home</router-link>
          <a href="/owner-register" class="nav-link">Sign Up</a>
        </div>
      </nav>
      <link
        href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700&family=Montserrat:wght@600;700;800&display=swap"
        rel="stylesheet"
      >
    </header>

    <!-- LOGIN SECTION -->
    <section class="login-section">
      <div class="login-card">
        <!-- FORGOT PASSWORD FORM -->
        <div v-if="showForgotPassword" class="forgot-password-form">
          <h2 class="login-title">Reset Password</h2>
          <p class="login-subtitle">Enter your email to receive a password reset link</p>

          <!-- Success Message -->
          <div v-if="forgotPasswordSuccess" class="success-message">
            ✅ Password reset link sent! Check your email.
          </div>

          <!-- Error Message -->
          <div v-if="forgotPasswordError" class="error-message">
            {{ forgotPasswordError }}
          </div>

          <form @submit.prevent="handleForgotPassword" class="login-form">
            <div class="form-group">
              <label class="form-label">Email Address</label>
              <input
                type="email"
                v-model="forgotPasswordEmail"
                placeholder="Enter your email address"
                required
              >
            </div>

            <div class="form-buttons">
              <button
                type="submit"
                class="login-submit-btn"
                :disabled="forgotPasswordLoading"
              >
                {{ forgotPasswordLoading ? 'Sending...' : 'Send Reset Link' }}
              </button>
              
              <button
                type="button"
                @click="showForgotPassword = false"
                class="back-to-login-btn"
              >
                Back to Login
              </button>
            </div>
          </form>
        </div>

        <!-- LOGIN FORM -->
        <div v-else>
          <h2 class="login-title">Owner Login</h2>
          <p class="login-subtitle">Log in to your KareBook Owner account</p>

          <!-- Error Message -->
          <div v-if="error" class="error-message">
            {{ error }}
          </div>

          <!-- Loading -->
          <div v-if="loading" class="loading">
            <div class="spinner"></div>
            Logging in...
          </div>

          <!-- Login Form -->
          <form @submit.prevent="handleLogin" class="login-form">
            <div class="form-group">
              <label class="form-label">Email Address</label>
              <input
                type="email"
                v-model="loginData.email"
                placeholder="Enter your email address"
                required
              >
            </div>
            <div class="form-group">
              <label class="form-label">Password</label>
              <input
                type="password"
                v-model="loginData.password"
                placeholder="Enter your password"
                required
              >
            </div>
            
            <!-- Forgot Password -->
            <div class="forgot-password">
              <a href="#" @click.prevent="showForgotPassword = true" class="forgot-link">Forgot your password?</a>
            </div>

            <button
              type="submit"
              class="login-submit-btn"
              :disabled="loading"
            >
              {{ loading ? 'Logging In...' : 'Log In to Owner Account' }}
            </button>
          </form>

          <!-- Register Link -->
          <div class="register-link">
            Don't have an owner account? <a href="/owner-register">Sign up here</a>
          </div>
        </div>
      </div>
    </section>

    <!-- FOOTER -->
    <footer class="footer">
      <p>&copy; 2025 KareBook. All rights reserved.</p>
    </footer>
  </div>
</template>

<script>
import { signInWithEmailAndPassword, sendPasswordResetEmail } from "firebase/auth";
import { doc, getDoc } from "firebase/firestore";
import { auth, db } from "../../firebase/config";

export default {
  name: "OwnerLogin",
  data() {
    return {
      // Login Data
      loading: false,
      error: "",
      loginData: { email: "", password: "" },
      
      // Forgot Password Data
      showForgotPassword: false,
      forgotPasswordEmail: "",
      forgotPasswordLoading: false,
      forgotPasswordError: "",
      forgotPasswordSuccess: false
    };
  },
  methods: {
    async handleLogin() {
      this.loading = true;
      this.error = "";

      try {
        // ✅ Step 1: Firebase Authentication
        const userCredential = await signInWithEmailAndPassword(
          auth,
          this.loginData.email,
          this.loginData.password
        );
        const user = userCredential.user;

        // ✅ Step 2: Fetch owner document
        const ownerDoc = await getDoc(doc(db, "owners", user.uid));
        if (!ownerDoc.exists())
          throw new Error("No owner account found with this email.");

        const ownerData = ownerDoc.data();

        // ✅ Step 3: Check if account active
        if (ownerData.status && ownerData.status !== "active")
          throw new Error("Your owner account is not active. Contact support.");

        // ✅ Step 4: Verify role
        if (ownerData.role !== "owner")
          throw new Error("This account is not registered as an owner.");

        // ✅ Step 5: Redirect to owner dashboard
        this.redirectOwner();
      } catch (error) {
        console.error("Owner login error:", error);
        this.handleFirebaseError(error);
      } finally {
        this.loading = false;
      }
    },

    async handleForgotPassword() {
      if (!this.forgotPasswordEmail) {
        this.forgotPasswordError = "Please enter your email address.";
        return;
      }

      this.forgotPasswordLoading = true;
      this.forgotPasswordError = "";
      this.forgotPasswordSuccess = false;

      try {
        // Send password reset email
        await sendPasswordResetEmail(auth, this.forgotPasswordEmail);
        
        // Show success message
        this.forgotPasswordSuccess = true;
        this.forgotPasswordEmail = "";
        
        // Auto hide after 5 seconds
        setTimeout(() => {
          this.showForgotPassword = false;
          this.forgotPasswordSuccess = false;
        }, 5000);
        
      } catch (error) {
        console.error("Forgot password error:", error);
        this.handleForgotPasswordError(error);
      } finally {
        this.forgotPasswordLoading = false;
      }
    },

    handleForgotPasswordError(error) {
      if (error.code) {
        switch (error.code) {
          case "auth/invalid-email":
            this.forgotPasswordError = "Invalid email format.";
            break;
          case "auth/user-not-found":
            this.forgotPasswordError = "No owner account found with this email.";
            break;
          case "auth/too-many-requests":
            this.forgotPasswordError = "Too many attempts. Please try again later.";
            break;
          default:
            this.forgotPasswordError = "Failed to send reset link. Please try again.";
        }
      } else {
        this.forgotPasswordError = error.message || "Failed to send reset link. Please try again.";
      }
    },

    redirectOwner() {
      localStorage.setItem("userRole", "owner");
      localStorage.setItem("isLoggedIn", "true");
      window.location.href = "/owner-dashboard";
    },

    handleFirebaseError(error) {
      if (error.code) {
        switch (error.code) {
          case "auth/invalid-email":
            this.error = "Invalid email format.";
            break;
          case "auth/user-disabled":
            this.error = "This owner account has been disabled.";
            break;
          case "auth/user-not-found":
            this.error = "Your email is incorrect.";
            break;
          case "auth/wrong-password":
            this.error = "Your password is incorrect.";
            break;
          default:
            this.error = "Login failed. Please check your credentials.";
        }
      } else {
        this.error = error.message || "Login failed. Please try again.";
      }
    }
  }
};
</script>

<style scoped>
.login-page {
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
  width: 100%;
}

.logo {
  display: flex;
  align-items: center;
  gap: 10px;
}

.logo img {
  height: 50px;
}

.logo-text {
  font-family: "Montserrat", sans-serif;
  color: #fff;
  font-size: 1.6rem;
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
  font-size: 1.1rem;
  font-weight: 500;
  text-decoration: none;
  transition: color 0.3s ease;
}

.nav-link:hover {
  color: #e0bee0;
}

/* LOGIN SECTION */
.login-section {
  flex: 1;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 120px 1rem 2rem;
  font-family: "Montserrat", sans-serif;
}

.login-card {
  background: rgba(255, 255, 255, 0.95);
  border-radius: 20px;
  padding: 3rem 2.5rem;
  width: 100%;
  max-width: 450px;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
  backdrop-filter: blur(8px);
  animation: fadeIn 0.6s ease;
  border: 1px solid rgba(255, 255, 255, 0.2);
}

.login-title {
  font-size: 2rem;
  margin-bottom: 0.5rem;
  text-align: center;
  font-family: "Montserrat", sans-serif;
  color: #624d8f;
  font-weight: 700;
}

.login-subtitle {
  font-size: 1rem;
  margin-bottom: 2rem;
  text-align: center;
  color: #666;
  font-family: "Poppins", sans-serif;
  font-weight: 400;
}

/* FORM STYLES */
.login-form {
  margin-top: 1rem;
}

.form-group {
  margin-bottom: 1.5rem;
}

.form-label {
  display: block;
  font-weight: 600;
  color: #333;
  margin-bottom: 0.5rem;
  font-size: 0.95rem;
  font-family: "Montserrat", sans-serif;
}

input {
  width: 100%;
  padding: 1rem 1.2rem;
  border: 2px solid #e9ecef;
  border-radius: 12px;
  font-size: 1rem;
  transition: all 0.3s ease;
  background: #fff;
  font-family: "Poppins", sans-serif;
  box-sizing: border-box;
}

input:focus {
  outline: none;
  border-color: #624d8f;
  box-shadow: 0 0 0 3px rgba(98, 77, 143, 0.1);
  background: #fff;
}

input::placeholder {
  font-family: "Poppins", sans-serif;
  font-weight: 400;
  color: #999;
}

.forgot-password {
  text-align: right;
  margin-bottom: 2rem;
}

.forgot-link {
  color: #624d8f;
  font-size: 0.9rem;
  text-decoration: none;
  font-weight: 500;
  font-family: "Poppins", sans-serif;
  cursor: pointer;
  transition: color 0.3s ease;
}

.forgot-link:hover {
  color: #8f6ca3;
  text-decoration: underline;
}

.login-submit-btn {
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
  margin-bottom: 1rem;
  font-family: "Montserrat", sans-serif;
  box-shadow: 0 8px 20px rgba(98, 77, 143, 0.3);
}

.login-submit-btn:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 12px 25px rgba(98, 77, 143, 0.4);
}

.login-submit-btn:disabled {
  opacity: 0.7;
  cursor: not-allowed;
  transform: none;
}

/* FORGOT PASSWORD FORM STYLES */
.forgot-password-form {
  animation: slideIn 0.3s ease;
}

.form-buttons {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.back-to-login-btn {
  width: 100%;
  background: #f8f9fa;
  color: #624d8f;
  border: 2px solid #624d8f;
  border-radius: 12px;
  padding: 1rem;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  font-family: "Montserrat", sans-serif;
}

.back-to-login-btn:hover {
  background: #624d8f;
  color: white;
  transform: translateY(-2px);
}

.success-message {
  background: #e8f5e8;
  color: #2e7d32;
  padding: 1rem;
  border-radius: 12px;
  margin-bottom: 1.5rem;
  border: 1px solid #c8e6c9;
  font-weight: 500;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  text-align: center;
  font-family: "Poppins", sans-serif;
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

/* ERROR + LOADING */
.error-message {
  background: #ffebee;
  color: #c62828;
  padding: 1rem;
  border-radius: 12px;
  margin-bottom: 1.5rem;
  border: 1px solid #ffcdd2;
  font-weight: 500;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  text-align: center;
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
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.8rem;
  font-family: "Poppins", sans-serif;
}

.spinner {
  width: 24px;
  height: 24px;
  border: 3px solid #e8f4fd;
  border-top: 3px solid #624d8f;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

/* REGISTER LINK */
.register-link {
  margin-top: 2rem;
  text-align: center;
  font-size: 1rem;
  color: #555;
  padding-top: 1.5rem;
  border-top: 1px solid #e9ecef;
  font-family: "Poppins", sans-serif;
}

.register-link a {
  color: #624d8f;
  font-weight: 600;
  text-decoration: none;
  transition: color 0.3s ease, text-decoration 0.3s ease;
  font-family: "Montserrat", sans-serif;
}

.register-link a:hover {
  color: #8f6ca3;
  text-decoration: underline;
}

/* ANIMATIONS */
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes slideIn {
  from { opacity: 0; transform: translateX(-20px); }
  to { opacity: 1; transform: translateX(0); }
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

/* RESPONSIVE DESIGN */
@media (max-width: 768px) {
  .header {
    padding: 1rem 1.5rem;
  }
  
  .login-card {
    padding: 2rem 1.5rem;
    margin: 1rem;
  }
  
  .login-title {
    font-size: 1.7rem;
  }
  
  .login-section {
    padding: 100px 1rem 1rem;
  }
}

@media (max-width: 480px) {
  .logo-text {
    font-size: 1.4rem;
  }
  
  .nav-link {
    font-size: 1rem;
  }
  
  .login-card {
    padding: 1.5rem 1.2rem;
  }
  
  .login-title {
    font-size: 1.5rem;
  }
  
  input {
    padding: 0.9rem 1rem;
  }
  
  .login-submit-btn {
    padding: 1rem;
  }
  
  .nav-links {
    gap: 1rem;
  }
}
</style>