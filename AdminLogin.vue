<template>
  <div class="admin-login-page">
    <!-- HEADER -->
    <header class="header">
      <nav class="nav">
        <div class="logo">
          <img src="/images/karebook-logo.png" alt="KareBook Logo" />
          <span class="logo-text">KareBook</span>
        </div>
        <div class="nav-links">
          <a href="/" class="nav-link">Home</a>
        </div>
      </nav>
      <link
        href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700&family=Montserrat:wght@600;700;800&display=swap"
        rel="stylesheet"
      />
    </header>

    <!-- LOGIN SECTION -->
    <section class="login-section">
      <div class="login-card">
        <h2 class="login-title">Administrator Access</h2>
        <p class="login-subtitle">System Administration Panel</p>

        <div v-if="loading" class="loading">
          <div class="spinner"></div>
          <p>Verifying administrator credentials...</p>
        </div>

        <div v-if="error" class="error-message">
          <span>🔒</span> {{ error }}
        </div>

        <form class="admin-login-form" @submit.prevent="handleAdminLogin">
          <div class="form-group">
            <label for="admin-email">Administrator Email</label>
            <input
              type="email"
              id="admin-email"
              v-model="adminData.email"
              placeholder="karebook@gmail.com"
              required
              :disabled="loading"
              @blur="validateAdminEmail"
              :class="{ 'error-field': emailError }"
            />
            <div v-if="emailError" class="field-error">{{ emailError }}</div>
          </div>

          <div class="form-group">
            <label for="admin-password">Administrator Password</label>
            <input
              type="password"
              id="admin-password"
              v-model="adminData.password"
              placeholder="Enter administrator password"
              required
              :disabled="loading"
              @blur="validatePassword"
              :class="{ 'error-field': passwordError }"
            />
            <div v-if="passwordError" class="field-error">{{ passwordError }}</div>
          </div>

          <button
            type="submit"
            class="login-submit-btn"
            :disabled="loading || !isFormValid"
          >
            {{ loading ? 'Authenticating...' : 'Access Admin Panel' }}
          </button>
        </form>

        <div class="register-link">
          Need help? <a href="mailto:support@karebook.com">Contact System Administrator</a>
        </div>
      </div>
    </section>

    <!-- FOOTER -->
    <footer class="footer">
      <p>🔒 Secure Admin Portal • © 2025 KareBook • Authorized Access Only</p>
    </footer>
  </div>
</template>

<script>
import { signInWithEmailAndPassword } from "firebase/auth";
import { doc, getDoc } from "firebase/firestore";
import { auth, db } from "../../firebase/config";

export default {
  name: "AdminLogin",
  data() {
    return {
      loading: false,
      error: "",
      emailError: "",
      passwordError: "",
      adminData: { email: "", password: "" },
    };
  },
  computed: {
    isFormValid() {
      return (
        this.adminData.email &&
        this.adminData.password &&
        !this.emailError &&
        !this.passwordError
      );
    },
  },
  methods: {
    validateAdminEmail() {
      this.emailError = "";
      if (!this.adminData.email) {
        this.emailError = "Administrator email is required";
        return;
      }
      const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
      if (!emailRegex.test(this.adminData.email)) {
        this.emailError = "Please enter a valid email address";
        return;
      }
    },

    validatePassword() {
      this.passwordError = "";
      if (!this.adminData.password) {
        this.passwordError = "Administrator password is required";
        return;
      }
      if (this.adminData.password.length < 6) {
        this.passwordError = "Password must be at least 6 characters";
      }
    },

    async handleAdminLogin() {
      this.validateAdminEmail();
      this.validatePassword();

      if (this.emailError || this.passwordError) {
        this.error = "Please fix the errors above before submitting";
        return;
      }

      this.loading = true;
      this.error = "";

      try {
        const userCredential = await signInWithEmailAndPassword(
          auth,
          this.adminData.email,
          this.adminData.password
        );
        const user = userCredential.user;

        // ✅ Fetch from ADMIN collection (not users)
        const adminDoc = await getDoc(doc(db, "admin", user.uid));
        if (!adminDoc.exists()) {
          throw new Error("Administrator account not found in the admin database.");
        }

        const adminData = adminDoc.data();
        this.validateAdminAccount(adminData);
        this.redirectToAdminDashboard(adminData);
      } catch (error) {
        console.error("Admin login error:", error);
        this.handleAdminError(error);
      } finally {
        this.loading = false;
      }
    },

    validateAdminAccount(adminData) {
      if (adminData.status !== "active")
        throw new Error("Administrator account is not active.");
      if (!adminData.role || adminData.role !== "admin")
        throw new Error("Access denied. Administrator privileges required.");
      if (adminData.isVerified === false)
        throw new Error("Administrator account requires verification.");
    },

    redirectToAdminDashboard(adminData) {
      localStorage.setItem("userRole", "admin");
      localStorage.setItem("isLoggedIn", "true");
      localStorage.setItem("userEmail", adminData.email);
      localStorage.setItem("adminName", adminData.name || "Admin");
      localStorage.setItem("isAdmin", "true");

      setTimeout(() => {
        window.location.href = "/admin-dashboard";
      }, 1000);
    },

    handleAdminError(error) {
      if (error.code) {
        switch (error.code) {
          case "auth/invalid-email":
            this.error = "Invalid administrator email.";
            break;
          case "auth/user-disabled":
            this.error = "Administrator account has been suspended.";
            break;
          case "auth/user-not-found":
            this.error = "No administrator account found.";
            break;
          case "auth/wrong-password":
            this.error = "Incorrect administrator password.";
            break;
          default:
            this.error = "Administrator authentication failed.";
        }
      } else {
        this.error = error.message || "Administrator authentication failed.";
      }
    },
  },
  mounted() {
    // FIXED: Check if user is actually authenticated with Firebase
    // instead of just checking localStorage
    const isLoggedIn = localStorage.getItem("isLoggedIn");
    const isAdmin = localStorage.getItem("isAdmin");
    
    if (isLoggedIn && isAdmin) {
      // Additional check: verify with Firebase auth state
      auth.onAuthStateChanged((user) => {
        if (user) {
          // User is actually authenticated with Firebase
          this.redirectToAdminDashboard({});
        } else {
          // User is not authenticated, clear localStorage
          localStorage.removeItem("isLoggedIn");
          localStorage.removeItem("isAdmin");
          localStorage.removeItem("userRole");
          localStorage.removeItem("userEmail");
          localStorage.removeItem("adminName");
        }
      });
    }
  },
};
</script>

<style scoped>
.admin-login-page {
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
  backdrop-filter: blur(12px);
  padding: 1.5rem 3rem;
  box-shadow: 0 2px 20px rgba(98, 77, 143, 0.2);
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
  font-size: 1.4rem;
  font-weight: 700;
}

.nav-links a {
  color: white;
  font-weight: 600;
  text-decoration: none;
  font-size: 1.5rem;
  margin-left: 1.5rem;
  transition: color 0.25s ease;
}

.nav-links a:hover {
  color: #a18ef5;
}

/* LOGIN SECTION */
.login-section {
  flex: 1;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 120px 1rem 1rem;
}

.login-card {
  background: rgba(255, 255, 255, 0.97);
  border-radius: 18px;
  padding: 3rem 2rem;
  width: 100%;
  max-width: 420px;
  box-shadow: 0 15px 35px rgba(0, 0, 0, 0.25);
  animation: fadeIn 0.6s ease;
  font-family: "Montserrat", sans-serif;
}

.login-title {
  font-size: 1.4rem;
  margin-bottom: 0.2rem;
  text-align: center;
}

.login-subtitle {
  font-size: 0.85rem;
  margin-bottom: 1.2rem;
  text-align: center;
  color: #555;
}

/* FORM */
.form-group {
  margin-bottom: 0.8rem;
}
label {
  display: block;
  font-weight: 600;
  margin-bottom: 0.3rem;
  color: #333;
}
input {
  width: 100%;
  padding: 0.8rem;
  border: 2px solid #e9ecef;
  border-radius: 10px;
  font-size: 0.95rem;
  transition: border-color 0.3s;
}
input:focus {
  border-color: #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}
.field-error {
  color: #c62828;
  font-size: 0.85rem;
  margin-top: 0.3rem;
}

/* BUTTON */
.login-submit-btn {
  width: 100%;
  background:#764ba2;
  color: white;
  border: none;
  border-radius: 10px;
  padding: 0.8rem;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: 0.3s;
}
.login-submit-btn:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 10px 25px rgba(102, 126, 234, 0.4);
}

/* ERROR + LOADING */
.error-message {
  background: #ffebee;
  color: #c62828;
  padding: 0.8rem;
  border-radius: 10px;
  margin-bottom: 0.8rem;
  border: 1px solid #ffcdd2;
  font-weight: 500;
  text-align: center;
}
.loading {
  text-align: center;
  padding: 0.8rem;
  background: #e3f2fd;
  border-radius: 8px;
  margin-bottom: 0.8rem;
  color: #1976d2;
  font-weight: 500;
}
.spinner {
  width: 22px;
  height: 22px;
  border: 3px solid #e3f2fd;
  border-top: 3px solid #1976d2;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

.register-link {
  margin-top: 1rem;
  text-align: center;
  font-size: 1rem;
  color: #555;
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

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
@keyframes spin {
  0% {
    transform: rotate(0deg);
  }
  100% {
    transform: rotate(360deg);
  }
}
</style>
