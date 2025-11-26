<template>
  <div class="register-page">
    <!-- HEADER -->
    <header class="header">
      <nav class="nav">
        <div class="logo">
          <img src="/images/karebook-logo.png" alt="KareBook Logo" />
          <span class="logo-text">KareBook - Owner</span>
        </div>
        <div class="nav-links">
          <a href="/owner" class="nav-link">Home</a>
          <a href="/owner-login" class="nav-link">Login</a>
        </div>
      </nav>
      <link
        href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700&family=Montserrat:wght@600;700;800&display=swap"
        rel="stylesheet"
      >
    </header>

    <!-- REGISTRATION SECTION -->
    <section class="register-section">
      <div class="register-card">
        <h2 class="register-title">Create Owner Account</h2>
        <p class="register-subtitle">Register as a business owner on KareBook</p>

        <!-- Progress Steps -->
        <div class="progress-steps">
          <div class="step" :class="{ active: currentStep === 1, completed: currentStep > 1 }">
            <div class="step-number">1</div>
            <span class="step-text">Basic Info</span>
          </div>
          <div class="step-line" :class="{ completed: currentStep > 1 }"></div>
          <div class="step" :class="{ active: currentStep === 2, completed: currentStep > 2 }">
            <div class="step-number">2</div>
            <span class="step-text">Shop Details</span>
          </div>
          <div class="step-line" :class="{ completed: currentStep > 2 }"></div>
          <div class="step" :class="{ active: currentStep === 3 }">
            <div class="step-number">3</div>
            <span class="step-text">Complete</span>
          </div>
        </div>

        <!-- Success Message -->
        <div v-if="success" class="success-message">
          ✅ Owner account created successfully! Redirecting to login...
        </div>

        <!-- Error Message -->
        <div v-if="error" class="error-message">
          {{ error }}
        </div>

        <!-- Upload Progress -->
        <div v-if="uploadProgress" class="upload-progress">
          <div class="progress-text">{{ uploadProgress }}</div>
          <div class="progress-bar">
            <div class="progress-fill"></div>
          </div>
        </div>

        <!-- Loading -->
        <div v-if="loading && !uploadProgress" class="loading">
          <div class="spinner"></div>
          Creating your owner account...
        </div>

        <!-- Step 1: Basic Information -->
        <form v-if="currentStep === 1" @submit.prevent="nextStep" class="register-form">
          <h3 class="step-title">Personal Information</h3>
          
          <div class="form-row">
            <div class="form-group">
              <label class="form-label">First Name</label>
              <input
                type="text"
                v-model="registerData.firstName"
                placeholder="Enter your first name"
                required
              >
            </div>
            <div class="form-group">
              <label class="form-label">Last Name</label>
              <input
                type="text"
                v-model="registerData.lastName"
                placeholder="Enter your last name"
                required
              >
            </div>
          </div>

          <div class="form-group">
            <label class="form-label">Email Address</label>
            <input
              type="email"
              v-model="registerData.email"
              placeholder="Enter your email address"
              required
            >
          </div>

          <div class="form-group">
            <label class="form-label">Phone Number</label>
            <input
              type="tel"
              v-model="registerData.phone"
              placeholder="Enter your phone number"
              required
            >
          </div>

          <div class="form-group">
            <label class="form-label">Password</label>
            <input
              type="password"
              v-model="registerData.password"
              placeholder="Create a password"
              required
              minlength="6"
            >
            <div class="password-hint">Password must be at least 6 characters long</div>
          </div>

          <div class="form-group">
            <label class="form-label">Confirm Password</label>
            <input
              type="password"
              v-model="registerData.confirmPassword"
              placeholder="Confirm your password"
              required
            >
          </div>

          <div class="form-buttons">
            <button type="submit" class="next-btn">
              Next: Shop Details
            </button>
          </div>
        </form>

        <!-- Step 2: Shop Information -->
        <form v-if="currentStep === 2" @submit.prevent="nextStep" class="register-form">
          <h3 class="step-title">Shop Information</h3>
          
          <div class="form-group">
            <label class="form-label">Shop Name</label>
            <input
              type="text"
              v-model="registerData.shopName"
              placeholder="Enter your shop name"
              required
            >
          </div>

          <div class="form-group">
            <label class="form-label">Shop Address</label>
            <textarea
              v-model="registerData.shopAddress"
              placeholder="Enter your complete shop address"
              required
              rows="3"
            ></textarea>
            <small class="address-hint">Enter your complete address for better location accuracy</small>
          </div>

          <!-- Improved Location Detection Section -->
          <div class="location-section">
            <div class="location-header">
              <h4>📍 Location Detection</h4>
              <div class="location-buttons">
                <button type="button" @click="detectLocation" class="detect-location-btn" :disabled="locationLoading">
                  {{ locationLoading ? 'Detecting...' : 'Auto-Detect Location' }}
                </button>
                <button type="button" @click="geocodeAddress" class="geocode-btn" :disabled="!registerData.shopAddress || locationLoading">
                  Get Coordinates from Address
                </button>
              </div>
            </div>
            
            <!-- Error Message -->
            <div v-if="locationError" class="location-error">
              ❌ {{ locationError }}
            </div>

            <!-- Success Message -->
            <div v-if="locationSuccess" class="location-success">
              {{ locationSuccess }}
              <div v-if="registerData.address" class="detected-address">
                <strong>Detected Address:</strong> {{ registerData.address }}
              </div>
              <div v-if="registerData.latitude && registerData.longitude" class="detected-coordinates">
                <strong>Coordinates:</strong> {{ registerData.latitude.toFixed(6) }}, {{ registerData.longitude.toFixed(6) }}
              </div>
            </div>

            <!-- Location Status -->
            <div class="location-status">
              <div class="status-item">
                <span>Latitude:</span>
                <strong>{{ registerData.latitude ? registerData.latitude.toFixed(6) : 'Not set' }}</strong>
              </div>
              <div class="status-item">
                <span>Longitude:</span>
                <strong>{{ registerData.longitude ? registerData.longitude.toFixed(6) : 'Not set' }}</strong>
              </div>
            </div>

            <!-- Instructions -->
            <div class="location-prompt">
              <p><strong>How to set your location:</strong></p>
              <ul>
                <li><strong>Option 1:</strong> Enter your address above and click "Get Coordinates from Address"</li>
                <li><strong>Option 2:</strong> Click "Auto-Detect Location" to use your device's GPS</li>
                <li><strong>Option 3:</strong> Manually enter coordinates if you know them</li>
              </ul>
            </div>

            <!-- Manual Coordinates Input -->
            <div class="manual-coordinates">
              <h5>Manual Coordinates (Optional)</h5>
              <div class="coordinates-inputs">
                <div class="coord-input">
                  <label>Latitude</label>
                  <input
                    type="number"
                    step="any"
                    v-model="manualLatitude"
                    placeholder="e.g., 14.5995"
                    @change="updateManualCoordinates"
                  >
                </div>
                <div class="coord-input">
                  <label>Longitude</label>
                  <input
                    type="number"
                    step="any"
                    v-model="manualLongitude"
                    placeholder="e.g., 120.9842"
                    @change="updateManualCoordinates"
                  >
                </div>
              </div>
            </div>
          </div>

          <div class="form-buttons">
            <button type="button" @click="prevStep" class="back-btn">
              Back
            </button>
            <button type="submit" class="next-btn" :disabled="!registerData.latitude || !registerData.longitude">
              Next: Verification
            </button>
          </div>

          <div v-if="!registerData.latitude || !registerData.longitude" class="location-warning">
            ⚠️ Please set your location coordinates to proceed. This is required for your shop to appear on the map.
          </div>
        </form>

        <!-- Step 3: Verification & Final Step -->
        <form v-if="currentStep === 3" @submit.prevent="handleRegister" class="register-form">
          <h3 class="step-title">Verification & Agreement</h3>
          
          <!-- Document Upload Section with Preview -->
          <div class="verification-section">
            <h4>📋 Required Documents</h4>
            <p class="verification-subtitle">Please upload the following documents for verification:</p>
            
            <!-- Valid ID Upload -->
            <div class="upload-group">
              <label class="upload-label">Valid Government ID</label>
              <div class="upload-area" @click="triggerFileInput('validId')" :class="{ 'has-file': registerData.validIdFile }">
                <input
                  type="file"
                  ref="validIdInput"
                  @change="handleFileUpload($event, 'validId')"
                  accept=".jpg,.jpeg,.png,.pdf"
                  class="file-input"
                >
                <div class="upload-content">
                  <div class="upload-icon">📄</div>
                  <div class="upload-text">
                    <div v-if="!registerData.validIdFile" class="upload-placeholder">
                      <strong>Click to upload Valid ID</strong>
                      <span>Supported formats: JPG, PNG, PDF (Max 2MB)</span>
                    </div>
                    <div v-else class="upload-success">
                      <strong>✓ File uploaded successfully</strong>
                      <span>{{ registerData.validIdFile.name }} ({{ formatFileSize(registerData.validIdFile.size) }})</span>
                      <!-- Preview for images -->
                      <div v-if="registerData.validIdFile.type.includes('image')" class="file-preview">
                        <img :src="registerData.validIdPreview" alt="Valid ID Preview" class="preview-image">
                      </div>
                      <div v-else class="file-preview">
                        <div class="pdf-preview">
                          <i class="fas fa-file-pdf"></i>
                          <span>PDF Document</span>
                        </div>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
              <div class="upload-hint">
                Upload a clear photo of your government-issued ID (Driver's License, Passport, etc.)
              </div>
            </div>

            <!-- Business Permit Upload -->
            <div class="upload-group">
              <label class="upload-label">Business Permit / DTI Registration</label>
              <div class="upload-area" @click="triggerFileInput('businessPermit')" :class="{ 'has-file': registerData.businessPermitFile }">
                <input
                  type="file"
                  ref="businessPermitInput"
                  @change="handleFileUpload($event, 'businessPermit')"
                  accept=".jpg,.jpeg,.png,.pdf"
                  class="file-input"
                >
                <div class="upload-content">
                  <div class="upload-icon">🏢</div>
                  <div class="upload-text">
                    <div v-if="!registerData.businessPermitFile" class="upload-placeholder">
                      <strong>Click to upload Business Permit</strong>
                      <span>Supported formats: JPG, PNG, PDF (Max 2MB)</span>
                    </div>
                    <div v-else class="upload-success">
                      <strong>✓ File uploaded successfully</strong>
                      <span>{{ registerData.businessPermitFile.name }} ({{ formatFileSize(registerData.businessPermitFile.size) }})</span>
                      <!-- Preview for images -->
                      <div v-if="registerData.businessPermitFile.type.includes('image')" class="file-preview">
                        <img :src="registerData.businessPermitPreview" alt="Business Permit Preview" class="preview-image">
                      </div>
                      <div v-else class="file-preview">
                        <div class="pdf-preview">
                          <i class="fas fa-file-pdf"></i>
                          <span>PDF Document</span>
                        </div>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
              <div class="upload-hint">
                Upload a clear photo or scan of your business permit or DTI registration certificate
              </div>
            </div>
          </div>

          <!-- Terms Agreement -->
          <div class="terms-agreement-section">
            <h4>📝 Terms & Conditions</h4>
            <div class="terms-preview">
              <p>By creating an owner account, you agree to our Terms of Service and Privacy Policy.</p>
              <div class="terms-buttons">
                <button type="button" @click="showTermsModal = true" class="terms-btn">
                  View Terms of Service
                </button>
                <button type="button" @click="showPrivacyModal = true" class="terms-btn">
                  View Privacy Policy
                </button>
              </div>
            </div>

            <div class="terms-checkbox">
              <label class="checkbox-label">
                <input type="checkbox" v-model="agreeTerms" required>
                <span class="checkmark"></span>
                I have read and agree to the <a href="#" @click.prevent="showTermsModal = true">Terms of Service</a> and <a href="#" @click.prevent="showPrivacyModal = true">Privacy Policy</a>
              </label>
            </div>
          </div>

          <!-- Registration Summary -->
          <div class="registration-summary">
            <h4>📋 Registration Summary</h4>
            <div class="summary-grid">
              <div class="summary-item">
                <span>Name:</span>
                <strong>{{ registerData.firstName }} {{ registerData.lastName }}</strong>
              </div>
              <div class="summary-item">
                <span>Email:</span>
                <strong>{{ registerData.email }}</strong>
              </div>
              <div class="summary-item">
                <span>Phone:</span>
                <strong>{{ registerData.phone }}</strong>
              </div>
              <div class="summary-item">
                <span>Shop Name:</span>
                <strong>{{ registerData.shopName }}</strong>
              </div>
              <div class="summary-item">
                <span>Shop Address:</span>
                <strong>{{ registerData.shopAddress }}</strong>
              </div>
              <div class="summary-item">
                <span>Location:</span>
                <strong v-if="registerData.latitude && registerData.longitude">
                  {{ registerData.latitude.toFixed(6) }}, {{ registerData.longitude.toFixed(6) }}
                </strong>
              </div>
              <div class="summary-item">
                <span>Valid ID:</span>
                <strong :class="{ 'text-success': registerData.validIdFile, 'text-warning': !registerData.validIdFile }">
                  {{ registerData.validIdFile ? '✓ Uploaded' : '❌ Required' }}
                </strong>
              </div>
              <div class="summary-item">
                <span>Business Permit:</span>
                <strong :class="{ 'text-success': registerData.businessPermitFile, 'text-warning': !registerData.businessPermitFile }">
                  {{ registerData.businessPermitFile ? '✓ Uploaded' : '❌ Required' }}
                </strong>
              </div>
            </div>
          </div>

          <div class="form-buttons">
            <button type="button" @click="prevStep" class="back-btn">
              Back
            </button>
            <button
              type="submit"
              class="register-submit-btn"
              :disabled="loading || !agreeTerms || !registerData.validIdFile || !registerData.businessPermitFile"
            >
              {{ loading ? 'Creating Account...' : 'Create Owner Account' }}
            </button>
          </div>

          <div v-if="!registerData.validIdFile || !registerData.businessPermitFile" class="verification-warning">
            ⚠️ Please upload both Valid ID and Business Permit to complete your registration.
          </div>
        </form>

        <!-- Login Link -->
        <div class="login-link">
          Already have an owner account? <a href="/owner-login">Log in here</a>
        </div>
      </div>
    </section>

    <!-- Terms & Conditions Modal -->
    <div v-if="showTermsModal" class="modal-overlay" @click="showTermsModal = false">
      <div class="modal-content" @click.stop>
        <div class="modal-header">
          <h3>Terms of Service</h3>
          <button class="modal-close" @click="showTermsModal = false">×</button>
        </div>
        <div class="modal-body">
          <div class="terms-full-content">
            <h4>KareBook Platform Terms of Service</h4>
            <p><strong>Last Updated: January 2025</strong></p>
            <img :src="ownerData.documents.validIdBase64" alt="Valid ID">
            <div class="terms-section">
              <h5>1. Acceptance of Terms</h5>
              <p>By accessing or using the KareBook platform, you agree to be bound by these Terms of Service.</p>
            </div>
            
            <div class="terms-section">
              <h5>2. Owner Responsibilities</h5>
              <p>As a business owner on KareBook, you agree to:</p>
              <ul>
                <li>Provide accurate business information</li>
                <li>Maintain up-to-date service offerings</li>
                <li>Respond to booking requests within 24 hours</li>
                <li>Honor all confirmed appointments</li>
                <li>Maintain professional service standards</li>
              </ul>
            </div>
            
            <div class="terms-section">
              <h5>3. Service Fees</h5>
              <p>KareBook charges a 10% service fee on all completed transactions. This fee helps maintain and improve our platform.</p>
            </div>
            
            <div class="terms-section">
              <h5>4. Cancellation Policy</h5>
              <p>Owners must maintain a clear cancellation policy and communicate it to customers.</p>
            </div>
            
            <div class="terms-section">
              <h5>5. Privacy and Data</h5>
              <p>We respect your privacy and handle your data in accordance with our Privacy Policy.</p>
            </div>
          </div>
        </div>
        <div class="modal-footer">
          <button class="modal-ok-btn" @click="showTermsModal = false">I Understand</button>
        </div>
      </div>
    </div>

    <!-- Privacy Policy Modal -->
    <div v-if="showPrivacyModal" class="modal-overlay" @click="showPrivacyModal = false">
      <div class="modal-content" @click.stop>
        <div class="modal-header">
          <h3>Privacy Policy</h3>
          <button class="modal-close" @click="showPrivacyModal = false">×</button>
        </div>
        <div class="modal-body">
          <div class="terms-full-content">
            <h4>KareBook Privacy Policy</h4>
            <p><strong>Last Updated: January 2025</strong></p>
            
            <div class="terms-section">
              <h5>1. Information We Collect</h5>
              <p>We collect information you provide during registration, including:</p>
              <ul>
                <li>Personal identification information</li>
                <li>Business details and contact information</li>
                <li>Service offerings and pricing</li>
                <li>Customer reviews and ratings</li>
              </ul>
            </div>
            
            <div class="terms-section">
              <h5>2. How We Use Your Information</h5>
              <p>Your information is used to:</p>
              <ul>
                <li>Provide and improve our services</li>
                <li>Process bookings and payments</li>
                <li>Communicate important updates</li>
                <li>Enhance user experience</li>
              </ul>
            </div>
            
            <div class="terms-section">
              <h5>3. Data Protection</h5>
              <p>We implement security measures to protect your personal information.</p>
            </div>
            
            <div class="terms-section">
              <h5>4. Your Rights</h5>
              <p>You have the right to access, correct, or delete your personal information.</p>
            </div>
          </div>
        </div>
        <div class="modal-footer">
          <button class="modal-ok-btn" @click="showPrivacyModal = false">I Understand</button>
        </div>
      </div>
    </div>

    <!-- FOOTER -->
    <footer class="footer">
      <p>&copy; 2025 KareBook. All rights reserved.</p>
    </footer>
  </div>
</template>

<script>
import { createUserWithEmailAndPassword } from "firebase/auth";
import { doc, setDoc } from "firebase/firestore";
import { auth, db } from "@/firebase/config";

export default {
  name: "OwnerRegister",
  data() {
    return {
      loading: false,
      success: false,
      error: "",
      agreeTerms: false,
      currentStep: 1,
      showTermsModal: false,
      showPrivacyModal: false,
      locationLoading: false,
      locationError: "",
      locationSuccess: "",
      manualLatitude: null,
      manualLongitude: null,
      uploadProgress: "",
      maxFileSize: 2 * 1024 * 1024, // 2MB instead of 5MB
      registerData: {
        firstName: "",
        lastName: "",
        email: "",
        phone: "",
        password: "",
        confirmPassword: "",
        shopName: "",
        shopAddress: "",
        address: "",
        latitude: null,
        longitude: null,
        businessRegistrationDate: null,
        validIdFile: null,
        businessPermitFile: null,
        validIdPreview: "",
        businessPermitPreview: ""
      }
    };
  },
  methods: {
    nextStep() {
      if (this.currentStep === 1) {
        if (this.registerData.password !== this.registerData.confirmPassword) {
          this.error = "Passwords do not match.";
          return;
        }
        if (this.registerData.password.length < 6) {
          this.error = "Password must be at least 6 characters long.";
          return;
        }
      }
      
      if (this.currentStep === 2 && (!this.registerData.latitude || !this.registerData.longitude)) {
        this.error = "Please set your location coordinates to proceed.";
        return;
      }
      
      this.error = "";
      this.currentStep++;
    },
    
    prevStep() {
      this.currentStep--;
      this.error = "";
    },

    // File Upload Methods
    triggerFileInput(type) {
      if (type === 'validId') {
        this.$refs.validIdInput.click();
      } else if (type === 'businessPermit') {
        this.$refs.businessPermitInput.click();
      }
    },

    // Format file size for display
    formatFileSize(bytes) {
      if (bytes === 0) return '0 Bytes';
      const k = 1024;
      const sizes = ['Bytes', 'KB', 'MB', 'GB'];
      const i = Math.floor(Math.log(bytes) / Math.log(k));
      return parseFloat((bytes / Math.pow(k, i)).toFixed(2)) + ' ' + sizes[i];
    },

    // Improved File Upload Handler with Preview
    handleFileUpload(event, type) {
      const file = event.target.files[0];
      if (file) {
        // Check file size (2MB max)
        if (file.size > this.maxFileSize) {
          this.error = `File size must be less than 2MB. Your file is ${this.formatFileSize(file.size)}.`;
          return;
        }

        // Check file type
        const allowedTypes = ['image/jpeg', 'image/jpg', 'image/png', 'application/pdf'];
        if (!allowedTypes.includes(file.type)) {
          this.error = "Please upload JPG, PNG, or PDF files only.";
          return;
        }

        // Create preview URL for images
        if (file.type.includes('image')) {
          const previewUrl = URL.createObjectURL(file);
          if (type === 'validId') {
            this.registerData.validIdPreview = previewUrl;
          } else if (type === 'businessPermit') {
            this.registerData.businessPermitPreview = previewUrl;
          }
        }

        if (type === 'validId') {
          this.registerData.validIdFile = file;
        } else if (type === 'businessPermit') {
          this.registerData.businessPermitFile = file;
        }

        this.error = "";
      }
    },

    // Improved Location Detection Methods
    async detectLocation() {
      this.locationLoading = true;
      this.locationError = "";
      this.locationSuccess = "";

      if (!navigator.geolocation) {
        this.locationError = "Geolocation is not supported by your browser.";
        this.locationLoading = false;
        return;
      }

      try {
        const position = await new Promise((resolve, reject) => {
          navigator.geolocation.getCurrentPosition(resolve, reject, {
            enableHighAccuracy: true,
            timeout: 15000,
            maximumAge: 60000
          });
        });

        const { latitude, longitude } = position.coords;
        this.registerData.latitude = latitude;
        this.registerData.longitude = longitude;
        
        // Auto-update manual inputs
        this.manualLatitude = latitude;
        this.manualLongitude = longitude;
        
        // Get address from coordinates
        await this.reverseGeocode(latitude, longitude);
        
        this.locationSuccess = "✅ Location detected successfully!";
        
      } catch (error) {
        console.error("Location detection error:", error);
        this.handleLocationError(error);
      } finally {
        this.locationLoading = false;
      }
    },

    // Geocode address to coordinates
    async geocodeAddress() {
      if (!this.registerData.shopAddress || this.registerData.shopAddress.trim().length < 5) {
        this.locationError = "Please enter a complete address first.";
        return;
      }

      this.locationLoading = true;
      this.locationError = "";
      this.locationSuccess = "";

      try {
        const response = await fetch(
          `https://nominatim.openstreetmap.org/search?format=json&q=${encodeURIComponent(this.registerData.shopAddress)}&limit=1&addressdetails=1`
        );
        
        if (response.ok) {
          const data = await response.json();
          
          if (data && data.length > 0) {
            this.registerData.latitude = parseFloat(data[0].lat);
            this.registerData.longitude = parseFloat(data[0].lon);
            this.registerData.address = data[0].display_name;
            
            // Auto-update manual inputs
            this.manualLatitude = this.registerData.latitude;
            this.manualLongitude = this.registerData.longitude;
            
            this.locationSuccess = "✅ Coordinates obtained from address successfully!";
          } else {
            this.locationError = "Address not found. Please try a more specific address or use device location.";
          }
        } else {
          this.locationError = "Failed to geocode address. Please try again.";
        }
      } catch (error) {
        console.error("Geocoding error:", error);
        this.locationError = "Failed to process address. Please try device location or manual coordinates.";
      } finally {
        this.locationLoading = false;
      }
    },

    // Reverse geocode coordinates to address
    async reverseGeocode(latitude, longitude) {
      try {
        const response = await fetch(
          `https://nominatim.openstreetmap.org/reverse?format=json&lat=${latitude}&lon=${longitude}&zoom=16&addressdetails=1`
        );
        
        if (response.ok) {
          const data = await response.json();
          if (data.display_name) {
            this.registerData.address = data.display_name;
            // Update shop address if empty
            if (!this.registerData.shopAddress || this.registerData.shopAddress.trim() === "") {
              this.registerData.shopAddress = data.display_name;
            }
          }
        }
      } catch (error) {
        console.warn("Reverse geocoding failed:", error);
        // Continue without address
      }
    },

    // Manual coordinates update
    updateManualCoordinates() {
      if (this.manualLatitude && this.manualLongitude) {
        this.registerData.latitude = parseFloat(this.manualLatitude);
        this.registerData.longitude = parseFloat(this.manualLongitude);
        this.locationSuccess = "✅ Manual coordinates set successfully!";
        this.locationError = "";
      }
    },

    handleLocationError(error) {
      switch (error.code) {
        case error.PERMISSION_DENIED:
          this.locationError = "Location access denied. Please allow location access or enter address manually.";
          break;
        case error.POSITION_UNAVAILABLE:
          this.locationError = "Location information unavailable. Please enter your address manually.";
          break;
        case error.TIMEOUT:
          this.locationError = "Location request timed out. Please try again or enter address manually.";
          break;
        default:
          this.locationError = "An unknown error occurred. Please enter your address manually.";
      }
    },

    // Upload files to Firebase Storage
    async uploadToStorage(file, userId, documentType) {
      try {
        const { getStorage, ref, uploadBytes, getDownloadURL } = await import('firebase/storage');
        const storage = getStorage();
        
        // Create file path: documents/{userId}/{documentType}-{timestamp}
        const fileExtension = file.name.split('.').pop();
        const fileName = `${documentType}-${Date.now()}.${fileExtension}`;
        const storageRef = ref(storage, `documents/${userId}/${fileName}`);
        
        // Upload file
        const snapshot = await uploadBytes(storageRef, file);
        console.log(`✅ ${documentType} uploaded successfully`);
        
        // Get download URL
        const downloadURL = await getDownloadURL(snapshot.ref);
        console.log(`✅ ${documentType} URL:`, downloadURL);
        
        return downloadURL;
      } catch (error) {
        console.error(`❌ Error uploading ${documentType}:`, error);
        throw new Error(`Failed to upload ${documentType}`);
      }
    },

    // Compress image before upload
    async compressImage(file, maxWidth = 800, quality = 0.7) {
      return new Promise((resolve) => {
        if (!file.type.includes('image')) {
          resolve(file); // Skip compression for PDFs
          return;
        }

        const reader = new FileReader();
        reader.readAsDataURL(file);
        reader.onload = (event) => {
          const img = new Image();
          img.src = event.target.result;
          img.onload = () => {
            const canvas = document.createElement('canvas');
            const ctx = canvas.getContext('2d');
            
            // Calculate new dimensions
            let width = img.width;
            let height = img.height;
            
            if (width > maxWidth) {
              height = (height * maxWidth) / width;
              width = maxWidth;
            }
            
            canvas.width = width;
            canvas.height = height;
            ctx.drawImage(img, 0, 0, width, height);
            
            canvas.toBlob((blob) => {
              const compressedFile = new File([blob], file.name, {
                type: 'image/jpeg',
                lastModified: Date.now()
              });
              resolve(compressedFile);
            }, 'image/jpeg', quality);
          };
        };
      });
    },

    // Optimized file upload with compression
    async uploadToStorageWithCompression(file, userId, documentType) {
      try {
        const compressedFile = await this.compressImage(file);
        const { getStorage, ref, uploadBytes, getDownloadURL } = await import('firebase/storage');
        const storage = getStorage();
        
        const fileExtension = compressedFile.name.split('.').pop();
        const fileName = `${documentType}-${Date.now()}.${fileExtension}`;
        const storageRef = ref(storage, `documents/${userId}/${fileName}`);
        
        const snapshot = await uploadBytes(storageRef, compressedFile);
        const downloadURL = await getDownloadURL(snapshot.ref);
        
        return downloadURL;
      } catch (error) {
        console.error(`Error uploading ${documentType}:`, error);
        throw error;
      }
    },

    // Save owner data to Firestore
    async saveOwnerData(userId, validIdUrl, businessPermitUrl) {
      const currentDate = new Date();
      const ownerData = {
        uid: userId,
        firstName: this.registerData.firstName,
        lastName: this.registerData.lastName,
        email: this.registerData.email,
        phone: this.registerData.phone,
        shopName: this.registerData.shopName,
        shopAddress: this.registerData.shopAddress,
        address: this.registerData.address || this.registerData.shopAddress,
        latitude: this.registerData.latitude,
        longitude: this.registerData.longitude,
        role: "owner",
        shopStatus: "pending",
        status: "pending_verification",
        businessRegistrationDate: currentDate,
        createdAt: currentDate,
        updatedAt: currentDate,
        verifiedAt: null,
        documents: {
          validIdUploaded: true,
          businessPermitUploaded: true,
          validIdUrl: validIdUrl,
          businessPermitUrl: businessPermitUrl,
          verificationStatus: "pending",
          uploadedAt: currentDate
        }
      };

      console.log("💾 Saving to Firestore...", ownerData);

      // Try owners collection first, then users as fallback
      try {
        await setDoc(doc(db, "owners", userId), ownerData);
        console.log("✅ Saved to 'owners' collection");
      } catch (e) {
        console.log("⚠️ Trying 'users' collection...");
        await setDoc(doc(db, "users", userId), ownerData);
        console.log("✅ Saved to 'users' collection");
      }
    },

    // OPTIMIZED Main registration handler
    async handleRegister() {
      if (!this.agreeTerms) {
        this.error = "Please agree to the Terms of Service and Privacy Policy.";
        return;
      }

      if (!this.registerData.validIdFile || !this.registerData.businessPermitFile) {
        this.error = "Please upload both Valid ID and Business Permit documents.";
        return;
      }

      this.loading = true;
      this.error = "";

      try {
        console.log("🔄 Starting optimized registration process...");
        
        // Step 1: Create user in Firebase Authentication (fast)
    const userCredential = await createUserWithEmailAndPassword(
      auth, 
      this.registerData.email, 
      this.registerData.password
    );
    const user = userCredential.user;

    // Step 2: Convert files to Base64
    const validIdBase64 = await this.fileToBase64(this.registerData.validIdFile);
    const businessPermitBase64 = await this.fileToBase64(this.registerData.businessPermitFile);

    // Step 3: Save EVERYTHING to Firestore
    const ownerData = {
      uid: user.uid,
      firstName: this.registerData.firstName,
      lastName: this.registerData.lastName,
      email: this.registerData.email,
      phone: this.registerData.phone,
      shopName: this.registerData.shopName,
      shopAddress: this.registerData.shopAddress,
      latitude: this.registerData.latitude,
      longitude: this.registerData.longitude,
      role: "owner",
      shopStatus: "pending",
      status: "pending_verification",
      businessRegistrationDate: new Date(),
      createdAt: new Date(),
      updatedAt: new Date(),
      documents: {
        validIdBase64: validIdBase64, // ✅ Image as text
        businessPermitBase64: businessPermitBase64, // ✅ Image as text
        validIdFileName: this.registerData.validIdFile.name,
        businessPermitFileName: this.registerData.businessPermitFile.name,
        verificationStatus: "pending",
        uploadedAt: new Date()
      }
    };

    // Step 4: Save to Firestore
    await setDoc(doc(db, "owners", user.uid), ownerData);

    this.success = "✅ Owner account created successfully!";
    setTimeout(() => {
      window.location.href = "/owner-login";
    }, 2000);

  } catch (error) {
    this.error = error.message;
  }
},

// Helper: Convert file to Base64
fileToBase64(file) {
  return new Promise((resolve) => {
    const reader = new FileReader();
    reader.readAsDataURL(file);
    reader.onload = () => resolve(reader.result);
  });
},

    handleFirebaseError(error) {
      console.error("Firebase error:", error);
      if (error.code) {
        switch (error.code) {
          case "auth/email-already-in-use":
            this.error = "This email is already registered. Please use a different email or log in.";
            break;
          case "auth/invalid-email":
            this.error = "Invalid email format.";
            break;
          case "auth/weak-password":
            this.error = "Password is too weak. Please choose a stronger password.";
            break;
          case "auth/network-request-failed":
            this.error = "Network error. Please check your internet connection.";
            break;
          default:
            this.error = `Registration failed: ${error.message}`;
        }
      } else {
        this.error = error.message || "Registration failed. Please try again.";
      }
    }
  }
};
</script>

<style scoped>
/* Previous CSS styles remain the same, adding only new styles */

.register-page {
  min-height: 100vh;
  background: #8f6ca3;
  display: flex;
  flex-direction: column;
  position: relative;
  overflow: hidden;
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
  padding: 1rem 2.5rem;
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
  height: 40px;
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
  gap: 1.5rem;
}

.nav-link {
  font-family: "Montserrat", sans-serif;
  color: #fff;
  font-size: 1rem;
  font-weight: 500;
  text-decoration: none;
}

.nav-link:hover {
  color: #e0bee0;
}

/* REGISTRATION SECTION */
.register-section {
  flex: 1;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 80px 1rem 80px;
  font-family: "Montserrat", sans-serif;
  height: calc(100vh - 160px);
  box-sizing: border-box;
}

.register-card {
  background: rgba(255, 255, 255, 0.97);
  border-radius: 18px;
  padding: 2rem 1.5rem;
  width: 100%;
  max-width: 500px;
  max-height: 100%;
  overflow-y: auto;
  box-shadow: 0 15px 35px rgba(0, 0, 0, 0.25);
  backdrop-filter: blur(8px);
  animation: fadeIn 0.6s ease;
  font-family: "Montserrat", sans-serif;
  box-sizing: border-box;
  &::-webkit-scrollbar {
    display: none;
  }
  -ms-overflow-style: none;
  scrollbar-width: none;
}

.register-title {
  font-size: 1.6rem;
  margin-bottom: 0.5rem;
  text-align: center;
  font-family: "Montserrat", sans-serif;
  color: #333;
  font-weight: 700;
}

.register-subtitle {
  font-size: 0.9rem;
  margin-bottom: 1rem;
  text-align: center;
  color: #666;
  font-family: "Montserrat", sans-serif;
  font-weight: 500;
}

/* PROGRESS STEPS */
.progress-steps {
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 1.5rem;
  padding: 0.8rem;
  background: #f8f9fa;
  border-radius: 12px;
}

.step {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.3rem;
}

.step-number {
  width: 28px;
  height: 28px;
  border-radius: 50%;
  background: #e9ecef;
  color: #6c757d;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 600;
  font-size: 0.8rem;
  transition: all 0.3s ease;
}

.step.active .step-number {
  background: #624d8f;
  color: white;
  transform: scale(1.1);
}

.step.completed .step-number {
  background: #28a745;
  color: white;
}

.step-text {
  font-size: 0.7rem;
  color: #6c757d;
  font-weight: 500;
}

.step.active .step-text {
  color: #624d8f;
  font-weight: 600;
}

.step-line {
  width: 30px;
  height: 2px;
  background: #e9ecef;
  margin: 0 8px;
  transition: all 0.3s ease;
}

.step-line.completed {
  background: #28a745;
}

/* STEP TITLE */
.step-title {
  font-size: 1.2rem;
  margin-bottom: 1rem;
  text-align: center;
  color: #333;
  font-weight: 600;
  font-family: "Montserrat", sans-serif;
}

/* FORM STYLES */
.register-form {
  margin-top: 0.5rem;
  font-family: "Montserrat", sans-serif;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0.8rem;
}

.form-group {
  margin-bottom: 1rem;
  font-family: "Montserrat", sans-serif;
}

.form-label {
  display: block;
  font-weight: 600;
  color: #333;
  margin-bottom: 0.4rem;
  font-size: 0.9rem;
  font-family: "Montserrat", sans-serif;
}

input, select, textarea {
  width: 100%;
  padding: 0.8rem;
  border: 2px solid #e9ecef;
  border-radius: 8px;
  font-size: 0.9rem;
  transition: border-color 0.3s;
  background: #fff;
  font-family: "Montserrat", sans-serif;
  box-sizing: border-box;
}

input:focus, select:focus, textarea:focus {
  outline: none;
  border-color: #624d8f;
  box-shadow: 0 0 0 3px rgba(98, 77, 143, 0.1);
  background: #fff;
}

input::placeholder, textarea::placeholder {
  font-family: "Montserrat", sans-serif;
  font-weight: 400;
}

textarea {
  resize: vertical;
  min-height: 70px;
}

.password-hint {
  font-size: 0.75rem;
  color: #666;
  margin-top: 0.2rem;
  font-family: "Montserrat", sans-serif;
}

/* FORM BUTTONS */
.form-buttons {
  display: flex;
  gap: 0.8rem;
  margin-top: 2rem;
}

.back-btn {
  flex: 1;
  background: #f8f9fa;
  color: #624d8f;
  border: 2px solid #624d8f;
  border-radius: 8px;
  padding: 0.8rem;
  font-size: 0.9rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  font-family: "Montserrat", sans-serif;
}

.back-btn:hover {
  background: #624d8f;
  color: white;
  transform: translateY(-2px);
}

.next-btn {
  flex: 2;
  background: linear-gradient(135deg, #624d8f, #8f6ca3);
  color: white;
  border: none;
  border-radius: 8px;
  padding: 0.8rem;
  font-size: 0.9rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  font-family: "Montserrat", sans-serif;
}

.next-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 20px rgba(98, 77, 143, 0.4);
}

.next-btn:disabled {
  background: #9ca3af;
  cursor: not-allowed;
  transform: none;
  box-shadow: none;
}

/* Upload Progress */
.upload-progress {
  background: #e3f2fd;
  padding: 0.8rem;
  border-radius: 6px;
  margin: 0.5rem 0;
  border-left: 3px solid #2196f3;
}

.progress-text {
  color: #1565c0;
  font-weight: 500;
  margin-bottom: 0.4rem;
  font-size: 0.9rem;
}

.progress-bar {
  width: 100%;
  height: 4px;
  background: #bbdefb;
  border-radius: 2px;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  background: #2196f3;
  animation: progressAnimation 2s infinite;
}

@keyframes progressAnimation {
  0% { transform: translateX(-100%); }
  100% { transform: translateX(100%); }
}

/* Improved Location Section */
.location-section {
  background: #f8f9fa;
  padding: 1.5rem;
  border-radius: 8px;
  margin: 1rem 0;
  border: 1px solid #e9ecef;
}

.location-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
  flex-wrap: wrap;
  gap: 1rem;
}

.location-header h4 {
  margin: 0;
  color: #333;
  font-size: 1rem;
}

.location-buttons {
  display: flex;
  gap: 0.5rem;
  flex-wrap: wrap;
}

.detect-location-btn, .geocode-btn {
  background: #624d8f;
  color: white;
  border: none;
  border-radius: 6px;
  padding: 0.6rem 1rem;
  font-size: 0.8rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  font-family: "Montserrat", sans-serif;
}

.geocode-btn {
  background: #2196f3;
}

.detect-location-btn:hover:not(:disabled), .geocode-btn:hover:not(:disabled) {
  transform: translateY(-1px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
}

.detect-location-btn:disabled, .geocode-btn:disabled {
  background: #9ca3af;
  cursor: not-allowed;
  transform: none;
}

.location-status {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
  margin: 1rem 0;
  padding: 1rem;
  background: white;
  border-radius: 6px;
  border: 1px solid #e9ecef;
}

.status-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.status-item span {
  color: #666;
  font-size: 0.9rem;
}

.status-item strong {
  color: #333;
  font-size: 0.9rem;
}

.manual-coordinates {
  margin-top: 1rem;
  padding: 1rem;
  background: white;
  border-radius: 6px;
  border: 1px solid #e9ecef;
}

.manual-coordinates h5 {
  margin: 0 0 0.8rem 0;
  color: #333;
  font-size: 0.9rem;
}

.coordinates-inputs {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0.8rem;
}

.coord-input {
  display: flex;
  flex-direction: column;
  gap: 0.3rem;
}

.coord-input label {
  font-size: 0.8rem;
  color: #666;
  font-weight: 500;
}

.coord-input input {
  padding: 0.6rem;
  font-size: 0.8rem;
}

/* File Preview Styles */
.file-preview {
  margin-top: 1rem;
  text-align: center;
}

.preview-image {
  max-width: 200px;
  max-height: 150px;
  border-radius: 8px;
  border: 2px solid #e9ecef;
  object-fit: contain;
}

.pdf-preview {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
  padding: 1rem;
  background: #f8f9fa;
  border-radius: 6px;
  border: 2px dashed #ddd;
}

.pdf-preview i {
  font-size: 2rem;
  color: #f44336;
}

.pdf-preview span {
  color: #666;
  font-size: 0.8rem;
}

.location-error {
  background: #ffebee;
  color: #c62828;
  padding: 0.8rem;
  border-radius: 6px;
  margin: 0.5rem 0;
  border: 1px solid #ffcdd2;
  font-size: 0.8rem;
}

.location-success {
  background: #e8f5e8;
  color: #2e7d32;
  padding: 0.8rem;
  border-radius: 6px;
  margin: 0.5rem 0;
  border: 1px solid #c8e6c9;
  font-size: 0.85rem;
}

.location-prompt {
  background: #e3f2fd;
  color: #1565c0;
  padding: 0.8rem;
  border-radius: 6px;
  margin: 0.5rem 0;
  border: 1px solid #bbdefb;
  font-size: 0.8rem;
}

.location-warning {
  background: #fff3e0;
  color: #ef6c00;
  padding: 0.8rem;
  border-radius: 6px;
  margin: 1rem 0;
  border: 1px solid #ffcc80;
  font-size: 0.8rem;
  text-align: center;
}

.address-hint {
  font-size: 0.75rem;
  color: #666;
  margin-top: 0.2rem;
  display: block;
}

.detected-address, .detected-coordinates {
  margin-top: 0.5rem;
  padding: 0.5rem;
  background: rgba(255, 255, 255, 0.7);
  border-radius: 4px;
  font-size: 0.8rem;
}

.detected-address {
  border-left: 3px solid #4caf50;
}

.detected-coordinates {
  border-left: 3px solid #2196f3;
}

/* Verification Section */
.verification-section {
  background: #f8f9fa;
  padding: 1.2rem;
  border-radius: 8px;
  margin-bottom: 1.5rem;
  border: 1px solid #e9ecef;
}

.verification-section h4 {
  margin: 0 0 0.5rem 0;
  color: #333;
  font-size: 1.1rem;
}

.verification-subtitle {
  color: #666;
  margin-bottom: 1rem;
  font-size: 0.9rem;
}

.upload-group {
  margin-bottom: 1.5rem;
}

.upload-label {
  display: block;
  font-weight: 600;
  color: #333;
  margin-bottom: 0.5rem;
  font-size: 0.9rem;
}

.upload-area {
  border: 2px dashed #ddd;
  border-radius: 8px;
  padding: 1.5rem;
  text-align: center;
  cursor: pointer;
  transition: all 0.3s ease;
  background: #fff;
}

.upload-area:hover {
  border-color: #624d8f;
  background: #f8f9fa;
}

.upload-area.has-file {
  border-color: #28a745;
  background: #e8f5e8;
}

.file-input {
  display: none;
}

.upload-content {
  display: flex;
  align-items: center;
  gap: 1rem;
  justify-content: center;
}

.upload-icon {
  font-size: 1.5rem;
}

.upload-text {
  text-align: left;
}

.upload-placeholder strong {
  display: block;
  color: #333;
  margin-bottom: 0.2rem;
}

.upload-placeholder span {
  color: #666;
  font-size: 0.8rem;
}

.upload-success strong {
  display: block;
  color: #28a745;
  margin-bottom: 0.2rem;
}

.upload-success span {
  color: #666;
  font-size: 0.8rem;
}

.upload-hint {
  font-size: 0.75rem;
  color: #666;
  margin-top: 0.4rem;
}

/* Terms Agreement */
.terms-agreement-section {
  background: #f8f9fa;
  padding: 1.2rem;
  border-radius: 8px;
  margin-bottom: 1.5rem;
  border: 1px solid #e9ecef;
}

.terms-agreement-section h4 {
  margin: 0 0 0.5rem 0;
  color: #333;
  font-size: 1.1rem;
}

.terms-preview {
  background: #fff;
  padding: 1rem;
  border-radius: 6px;
  margin-bottom: 1rem;
  border-left: 3px solid #624d8f;
}

.terms-preview p {
  margin: 0 0 0.8rem 0;
  color: #666;
  font-size: 0.9rem;
}

.terms-buttons {
  display: flex;
  gap: 0.8rem;
  flex-wrap: wrap;
}

.terms-btn {
  background: #624d8f;
  color: white;
  border: none;
  border-radius: 6px;
  padding: 0.6rem 1rem;
  font-size: 0.8rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.3s ease;
  font-family: "Montserrat", sans-serif;
}

.terms-btn:hover {
  background: #8f6ca3;
  transform: translateY(-1px);
}

.terms-checkbox {
  background: #fff;
  padding: 1rem;
  border-radius: 6px;
  border: 1px solid #e9ecef;
}

.checkbox-label {
  display: flex;
  align-items: flex-start;
  gap: 0.6rem;
  font-size: 0.85rem;
  color: #333;
  cursor: pointer;
  font-family: "Montserrat", sans-serif;
}

.checkbox-label input {
  width: auto;
  margin-top: 0.1rem;
}

.checkbox-label a {
  color: #624d8f;
  text-decoration: none;
  font-weight: 500;
  cursor: pointer;
}

.checkbox-label a:hover {
  text-decoration: underline;
}

/* Registration Summary */
.registration-summary {
  background: #f8f9fa;
  padding: 1rem;
  border-radius: 8px;
  margin: 1.5rem 0;
  border: 1px solid #e9ecef;
}

.registration-summary h4 {
  margin: 0 0 0.8rem 0;
  color: #333;
  font-size: 1rem;
}

.summary-grid {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.summary-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.4rem 0;
  border-bottom: 1px solid #e9ecef;
}

.summary-item:last-child {
  border-bottom: none;
}

.summary-item span {
  color: #666;
  font-size: 0.85rem;
}

.summary-item strong {
  color: #333;
  font-size: 0.85rem;
  text-align: right;
}

.text-success {
  color: #28a745;
}

.text-warning {
  color: #dc3545;
}

/* Register Submit Button */
.register-submit-btn {
  flex: 2;
  background: linear-gradient(135deg, #624d8f, #8f6ca3);
  color: white;
  border: none;
  border-radius: 8px;
  padding: 0.8rem;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  font-family: "Montserrat", sans-serif;
}

.register-submit-btn:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 8px 20px rgba(98, 77, 143, 0.4);
}

.register-submit-btn:disabled {
  opacity: 0.7;
  cursor: not-allowed;
  transform: none;
}

.verification-warning {
  background: #fff3e0;
  color: #ef6c00;
  padding: 0.8rem;
  border-radius: 6px;
  margin: 1rem 0;
  border: 1px solid #ffcc80;
  font-size: 0.85rem;
  text-align: center;
}

/* Success, Error, Loading */
.success-message {
  background: #e8f5e8;
  color: #2e7d32;
  padding: 0.8rem;
  border-radius: 8px;
  margin-bottom: 0.8rem;
  border: 1px solid #c8e6c9;
  font-weight: 500;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.4rem;
  text-align: center;
  font-family: "Montserrat", sans-serif;
  font-size: 0.9rem;
}

.error-message {
  background: #ffebee;
  color: #c62828;
  padding: 0.8rem;
  border-radius: 8px;
  margin-bottom: 0.8rem;
  border: 1px solid #ffcdd2;
  font-weight: 500;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.4rem;
  text-align: center;
  font-family: "Montserrat", sans-serif;
  font-size: 0.9rem;
}

.loading {
  text-align: center;
  padding: 0.8rem;
  background: #e8f4fd;
  border-radius: 8px;
  margin-bottom: 0.8rem;
  color: #624d8f;
  font-weight: 500;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.4rem;
  font-family: "Montserrat", sans-serif;
  font-size: 0.9rem;
}

.spinner {
  width: 20px;
  height: 20px;
  border: 2px solid #e8f4fd;
  border-top: 2px solid #624d8f;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

/* Login Link */
.login-link {
  margin-top: 1rem;
  text-align: center;
  font-size: 0.9rem;
  color: #444;
  padding-top: 0.8rem;
  border-top: 1px solid #e9ecef;
  font-family: "Montserrat", sans-serif;
}

.login-link a {
  color: #624d8f;
  font-weight: 600;
  text-decoration: none;
  transition: color 0.3s ease, text-decoration 0.3s ease;
  font-family: "Montserrat", sans-serif;
}

.login-link a:hover {
  color: #8f6ca3;
  text-decoration: underline;
}

/* FOOTER */
.footer {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  background: #2d1b2d;
  color: white;
  text-align: center;
  padding: 1rem;
  font-size: 0.8rem;
  z-index: 999;
  font-family: "Montserrat", sans-serif;
}

/* Modal Styles */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 2000;
  padding: 1rem;
}

.modal-content {
  background: white;
  border-radius: 12px;
  width: 100%;
  max-width: 500px;
  max-height: 70vh;
  display: flex;
  flex-direction: column;
  box-shadow: 0 15px 40px rgba(0, 0, 0, 0.3);
  animation: modalSlideIn 0.3s ease;
  overflow: hidden;
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 1.5rem;
  border-bottom: 1px solid #e9ecef;
}

.modal-header h3 {
  margin: 0;
  color: #624d8f;
  font-family: "Montserrat", sans-serif;
  font-size: 1.2rem;
}

.modal-close {
  background: none;
  border: none;
  font-size: 1.3rem;
  cursor: pointer;
  color: #666;
  padding: 0;
  width: 28px;
  height: 28px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.modal-close:hover {
  color: #333;
  background: #f8f9fa;
  border-radius: 50%;
}

.modal-body {
  flex: 1;
  padding: 1rem 1.5rem;
  overflow-y: auto;
  &::-webkit-scrollbar {
    display: none;
  }
  -ms-overflow-style: none;
  scrollbar-width: none;
}

.terms-full-content {
  font-family: "Montserrat", sans-serif;
}

.terms-full-content h4 {
  color: #333;
  margin-bottom: 0.8rem;
  font-size: 1.1rem;
}

.terms-full-content h5 {
  color: #624d8f;
  margin: 0.8rem 0 0.4rem 0;
  font-size: 1rem;
}

.terms-full-content ul {
  margin: 0.4rem 0;
  padding-left: 1.2rem;
}

.terms-full-content li {
  margin-bottom: 0.2rem;
  color: #666;
  font-size: 0.9rem;
}

.modal-footer {
  padding: 0.8rem 1.5rem;
  border-top: 1px solid #e9ecef;
  display: flex;
  justify-content: flex-end;
}

.modal-ok-btn {
  background: #624d8f;
  color: white;
  border: none;
  border-radius: 6px;
  padding: 0.6rem 1.2rem;
  font-weight: 600;
  cursor: pointer;
  font-family: "Montserrat", sans-serif;
  font-size: 0.9rem;
}

.modal-ok-btn:hover {
  background: #8f6ca3;
}

/* Animations */
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes modalSlideIn {
  from { opacity: 0; transform: translateY(-20px) scale(0.95); }
  to { opacity: 1; transform: translateY(0) scale(1); }
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

/* Responsive Design */
@media (max-width: 480px) {
  .register-section {
    padding: 70px 0.5rem 70px;
    height: calc(100vh - 140px);
  }
  
  .register-card {
    padding: 1.5rem 1rem;
    max-height: 100%;
  }
  
  .form-row {
    grid-template-columns: 1fr;
    gap: 0;
  }
  
  .nav-links {
    gap: 1rem;
  }
  
  .nav-link {
    font-size: 0.9rem;
  }
  
  .progress-steps {
    padding: 0.5rem;
  }
  
  .step-text {
    font-size: 0.65rem;
  }
  
  .step-line {
    width: 15px;
  }
  
  .form-buttons {
    flex-direction: column;
  }
  
  .modal-content {
    margin: 0.5rem;
  }
  
  .header {
    padding: 0.8rem 1.5rem;
  }
  
  .logo img {
    height: 35px;
  }
  
  .logo-text {
    font-size: 1.2rem;
  }
  
  .footer {
    padding: 0.8rem;
  }
  
  .location-header {
    flex-direction: column;
    align-items: stretch;
  }
  
  .location-buttons {
    flex-direction: column;
  }
  
  .location-status {
    grid-template-columns: 1fr;
  }
  
  .coordinates-inputs {
    grid-template-columns: 1fr;
  }
  
  .upload-content {
    flex-direction: column;
    gap: 0.5rem;
  }
  
  .terms-buttons {
    flex-direction: column;
  }
  
  .terms-btn {
    width: 100%;
  }
  
  .upload-area {
    padding: 1rem;
  }
  
  .summary-item {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.2rem;
  }
  
  .summary-item strong {
    text-align: left;
  }
}

/* For very small screens */
@media (max-height: 600px) {
  .register-section {
    padding: 70px 0.5rem 70px;
    height: calc(100vh - 140px);
  }
  
  .register-card {
    padding: 1rem;
  }
  
  .form-group {
    margin-bottom: 0.8rem;
  }
}
</style>