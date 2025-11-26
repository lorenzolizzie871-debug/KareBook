<template>
  <div class="owner-shop-info">
    <!-- ===== HEADER ===== -->
    <header class="header">
      <nav class="nav">
        <div class="logo">
          <img src="/images/karebook-logo.png" alt="KareBook Logo" />
          <span class="logo-text">KareBook</span>
        </div>

        <div class="nav-links">
          <button
            class="nav-btn"
            :class="{ active: isActive('owner-dashboard') }"
            @click="goTo('owner-dashboard')"
          >
            Dashboard
          </button>
          <button
            class="nav-btn"
            :class="{ active: isActive('owner-bookings') }"
            @click="goTo('owner-bookings')"
          >
            Bookings
          </button>
          <button
            class="nav-btn"
            :class="{ active: isActive('owner-videoke') }"
            @click="goTo('owner-videoke')"
          >
            Videoke Machines
          </button>
          <button
            class="nav-btn"
            :class="{ active: isActive('owner-payments') }"
            @click="goTo('owner-payments')"
          >
            Payments
          </button>
          <button
            class="nav-btn"
            :class="{ active: isActive('owner-analytics') }"
            @click="goTo('owner-analytics')"
          >
            Analytics
          </button>
          <button
            class="nav-btn"
            :class="{ active: isActive('owner-shop-info') }"
            @click="goTo('owner-shop-info')"
          >
            Shop Info
          </button>
          
          <!-- NOTIFICATION BUTTON -->
          <button class="notification-btn" @click="toggleNotifications">
            <i class="fas fa-bell"></i> Notification
            <span v-if="unreadNotifications > 0" class="notification-badge">
              {{ unreadNotifications }}
            </span>
          </button>
          
          <button class="logout-btn" @click="logout">
            Logout
          </button>
        </div>
      </nav>
    </header>

    <!-- ===== MAIN CONTENT ===== -->
    <main class="main">
      <div class="shop-container">
        <!-- Loading State -->
        <div v-if="loading" class="loading-state">
          <div class="loading-spinner"></div>
          <p>Loading shop information...</p>
        </div>

        <!-- Shop Information Card -->
        <div v-else class="shop-card">
          <div class="card-header">
            <h2 class="shop-title">Shop Information</h2>
            <p class="shop-subtitle">Manage your shop details and contact information</p>
          </div>

          <div class="shop-content">
            <!-- View Mode -->
            <div v-if="!isEditing" class="view-mode">
              <div class="detail-grid">
                <div class="detail-item">
                  <div class="detail-icon">
                    <i class="fas fa-store"></i>
                  </div>
                  <div class="detail-content">
                    <label>Shop Name</label>
                    <p>{{ shopData.shopName || 'Not set' }}</p>
                  </div>
                </div>

                <div class="detail-item">
                  <div class="detail-icon">
                    <i class="fas fa-user"></i>
                  </div>
                  <div class="detail-content">
                    <label>Owner Name</label>
                    <p>{{ shopData.firstName }} {{ shopData.lastName }}</p>
                  </div>
                </div>

                <div class="detail-item">
                  <div class="detail-icon">
                    <i class="fas fa-envelope"></i>
                  </div>
                  <div class="detail-content">
                    <label>Email</label>
                    <p>{{ shopData.email || 'Not set' }}</p>
                  </div>
                </div>

                <div class="detail-item">
                  <div class="detail-icon">
                    <i class="fas fa-phone"></i>
                  </div>
                  <div class="detail-content">
                    <label>Phone Number</label>
                    <p>{{ shopData.phone || 'Not set' }}</p>
                  </div>
                </div>

                <div class="detail-item full-width">
                  <div class="detail-icon">
                    <i class="fas fa-map-marker-alt"></i>
                  </div>
                  <div class="detail-content">
                    <label>Shop Address</label>
                    <p>{{ shopData.shopAddress || 'Not set' }}</p>
                  </div>
                </div>

                <div class="detail-item">
                  <div class="detail-icon">
                    <i class="fas fa-map-pin"></i>
                  </div>
                  <div class="detail-content">
                    <label>Coordinates</label>
                    <p v-if="shopData.latitude && shopData.longitude">
                      {{ shopData.latitude.toFixed(6) }}, {{ shopData.longitude.toFixed(6) }}
                    </p>
                    <p v-else>Not set - Update in Dashboard Map</p>
                  </div>
                </div>

                <div class="detail-item">
                  <div class="detail-icon">
                    <i class="fas fa-badge-check"></i>
                  </div>
                  <div class="detail-content">
                    <label>Verification Status</label>
                    <p :class="getStatusClass(shopData.verificationStatus)">
                      {{ formatStatus(shopData.verificationStatus) }}
                    </p>
                    <small v-if="shopData.verificationStatus === 'documents_requested'" class="status-note">
                      {{ shopData.verificationNotes || 'Please submit required documents' }}
                    </small>
                  </div>
                </div>
              </div>

              <div class="edit-btn-container">
                <button class="edit-btn" @click="startEditing">
                  <i class="fas fa-edit"></i> Edit Information
                </button>
              </div>
            </div>

            <!-- Edit Mode -->
            <div v-else class="edit-mode">
              <form @submit.prevent="saveShopInfo" class="edit-form">
                <div class="form-grid">
                  <div class="form-group">
                    <label for="shopName">Shop Name</label>
                    <input
                      id="shopName"
                      v-model="editData.shopName"
                      type="text"
                      placeholder="Enter shop name"
                      class="form-input"
                    />
                  </div>

                  <div class="form-group">
                    <label for="firstName">First Name</label>
                    <input
                      id="firstName"
                      v-model="editData.firstName"
                      type="text"
                      placeholder="Enter first name"
                      class="form-input"
                    />
                  </div>

                  <div class="form-group">
                    <label for="lastName">Last Name</label>
                    <input
                      id="lastName"
                      v-model="editData.lastName"
                      type="text"
                      placeholder="Enter last name"
                      class="form-input"
                    />
                  </div>

                  <div class="form-group">
                    <label for="email">Email</label>
                    <input
                      id="email"
                      v-model="editData.email"
                      type="email"
                      placeholder="Enter email address"
                      class="form-input"
                    />
                  </div>

                  <div class="form-group">
                    <label for="phone">Phone Number</label>
                    <input
                      id="phone"
                      v-model="editData.phone"
                      type="tel"
                      placeholder="Enter phone number"
                      class="form-input"
                    />
                  </div>

                  <div class="form-group full-width">
                    <label for="shopAddress">Shop Address</label>
                    <textarea
                      id="shopAddress"
                      v-model="editData.shopAddress"
                      placeholder="Enter complete shop address"
                      class="form-textarea"
                      rows="3"
                    ></textarea>
                    <small class="char-hint">Full address helps customers find your shop</small>
                  </div>
                </div>

                <div class="form-actions">
                  <button type="button" class="cancel-btn" @click="cancelEditing">
                    <i class="fas fa-times"></i> Cancel
                  </button>
                  <button type="submit" class="save-btn" :disabled="saving">
                    <i class="fas fa-save"></i> {{ saving ? 'Saving...' : 'Save Changes' }}
                  </button>
                </div>
              </form>
            </div>
          </div>
        </div>

        <!-- Additional Actions Section -->
        <div class="actions-section">
          <div class="action-cards">
            <div class="action-card">
              <div class="action-icon">
                <i class="fas fa-file-contract"></i>
              </div>
              <div class="action-content">
                <h3>Terms & Conditions</h3>
                <p>View and print your rental agreement terms</p>
                <button class="action-btn terms-btn" @click="showTermsModal = true">
                  <i class="fas fa-eye"></i> View Terms
                </button>
              </div>
            </div>

            <div class="action-card">
              <div class="action-icon">
                <i class="fas fa-comments"></i>
              </div>
              <div class="action-content">
                <h3>Customer Feedbacks</h3>
                <p>View feedbacks from your customers</p>
                <button class="action-btn feedback-btn" @click="openFeedbackModal">
                  <i class="fas fa-star"></i> View Feedbacks
                </button>
              </div>
            </div>

            <div class="action-card">
              <div class="action-icon">
                <i class="fas fa-bullhorn"></i>
              </div>
              <div class="action-content">
                <h3>System Feedback</h3>
                <p>Send feedback to improve KareBook</p>
                <button class="action-btn system-feedback-btn" @click="openSystemFeedbackModal">
                  <i class="fas fa-paper-plane"></i> Send Feedback
                </button>
              </div>
            </div>
          </div>
        </div>

        <!-- Document Upload Section - Always visible when documents are requested -->
        <div v-if="shopData.verificationStatus === 'documents_requested'" class="document-section">
          <div class="document-card">
            <div class="document-header">
              <h3>Document Verification Required</h3>
              <p class="document-subtitle">{{ shopData.verificationNotes || 'Please submit the required documents for verification' }}</p>
            </div>
            
            <div class="upload-sections">
              <!-- Valid ID Upload -->
              <div class="upload-section">
                <h4>Valid Government ID</h4>
                <div class="upload-area" 
                     @click="triggerFileInput('validId')"
                     @drop="handleDrop($event, 'validId')"
                     @dragover.prevent
                     @dragenter.prevent>
                  <input 
                    type="file" 
                    ref="validIdInput"
                    @change="handleFileSelect($event, 'validId')"
                    accept=".jpg,.jpeg,.png,.pdf"
                    hidden
                  />
                  <div v-if="!uploadedDocuments.validId" class="upload-placeholder">
                    <i class="fas fa-cloud-upload-alt"></i>
                    <p>Click or drag to upload Valid ID</p>
                    <small>Driver's License, Passport, etc.</small>
                  </div>
                  <div v-else class="upload-preview">
                    <i class="fas fa-check-circle"></i>
                    <p>{{ uploadedDocuments.validId.name }}</p>
                    <button @click.stop="removeDocument('validId')" class="remove-btn">
                      Remove
                    </button>
                  </div>
                </div>
              </div>

              <!-- Business Permit Upload -->
              <div class="upload-section">
                <h4>Business Permit</h4>
                <div class="upload-area"
                     @click="triggerFileInput('businessPermit')"
                     @drop="handleDrop($event, 'businessPermit')"
                     @dragover.prevent
                     @dragenter.prevent>
                  <input 
                    type="file" 
                    ref="businessPermitInput"
                    @change="handleFileSelect($event, 'businessPermit')"
                    accept=".jpg,.jpeg,.png,.pdf"
                    hidden
                  />
                  <div v-if="!uploadedDocuments.businessPermit" class="upload-placeholder">
                    <i class="fas fa-cloud-upload-alt"></i>
                    <p>Click or drag to upload Business Permit</p>
                    <small>DTI, SEC, or Mayor's Permit</small>
                  </div>
                  <div v-else class="upload-preview">
                    <i class="fas fa-check-circle"></i>
                    <p>{{ uploadedDocuments.businessPermit.name }}</p>
                    <button @click.stop="removeDocument('businessPermit')" class="remove-btn">
                      Remove
                    </button>
                  </div>
                </div>
              </div>
            </div>

            <div class="upload-actions">
              <button 
                class="submit-btn" 
                @click="submitDocuments"
                :disabled="!canSubmitDocuments || uploading"
              >
                <i class="fas fa-paper-plane"></i>
                {{ uploading ? 'Uploading...' : 'Submit Documents for Verification' }}
              </button>
            </div>
          </div>
        </div>

        <!-- Notification Modal -->
        <div v-if="showNotifications" class="notifications-modal">
          <div class="modal-overlay" @click="showNotifications = false"></div>
          <div class="modal-content">
            <div class="modal-header">
              <h3>Notifications</h3>
              <button class="close-btn" @click="showNotifications = false">×</button>
            </div>
            
            <div class="modal-body">
              <div v-if="notifications.length === 0" class="no-notifications">
                <i class="fas fa-bell-slash"></i>
                <p>No notifications</p>
              </div>
              
              <div v-else class="notifications-list">
                <div 
                  v-for="notification in notifications" 
                  :key="notification.id"
                  class="notification-item"
                  :class="{ unread: !notification.read }"
                >
                  <div class="notification-icon">
                    <i class="fas fa-file-alt"></i>
                  </div>
                  <div class="notification-content">
                    <h4>Document Request</h4>
                    <p>{{ notification.message }}</p>
                    <span class="notification-time">
                      {{ formatTimeAgo(notification.createdAt) }}
                    </span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Status Messages -->
        <div v-if="message" class="message" :class="messageType">
          {{ message }}
        </div>
      </div>
    </main>

    <!-- ===== FOOTER ===== -->
    <footer class="footer">
      <div class="footer-bottom">© 2025 KareBook. All rights reserved.</div>
    </footer>
  </div>
</template>

<script>
import { db } from "@/firebase/config";
import { 
  doc, 
  getDoc, 
  updateDoc, 
  collection, 
  query, 
  where, 
  getDocs, 
  addDoc,
  orderBy 
} from "firebase/firestore";
import { getAuth, onAuthStateChanged, signOut } from "firebase/auth";

export default {
  name: "OwnerShopInfo",
  data() {
    return {
      shopData: {
        shopName: '',
        firstName: '',
        lastName: '',
        email: '',
        phone: '',
        shopAddress: '',
        latitude: null,
        longitude: null,
        verificationStatus: '',
        verificationNotes: ''
      },
      editData: {
        shopName: '',
        firstName: '',
        lastName: '',
        email: '',
        phone: '',
        shopAddress: ''
      },
      feedbacks: [],
      isEditing: false,
      saving: false,
      message: '',
      messageType: 'success',
      currentUID: null,
      loading: true,
      showTermsModal: false,
      showFeedbackModal: false,
      showSystemFeedbackModal: false,
      
      // Notification System Data
      showNotifications: false,
      notifications: [],
      uploadedDocuments: {
        validId: null,
        businessPermit: null
      },
      uploading: false,
      unreadNotifications: 0
    }
  },
  
  computed: {
    averageRating() {
      if (this.feedbacks.length === 0) return 0;
      const total = this.feedbacks.reduce((sum, feedback) => sum + feedback.rating, 0);
      return total / this.feedbacks.length;
    },
    
    canSubmitDocuments() {
      return this.uploadedDocuments.validId && this.uploadedDocuments.businessPermit;
    }
  },

  methods: {
    goTo(routeName) {
      if (this.$route.name !== routeName) {
        this.$router.push({ name: routeName });
      }
    },
    
    isActive(routeName) {
      return this.$route.name === routeName;
    },
    
    async logout() {
      try {
        const auth = getAuth();
        
        if (auth.currentUser) {
          await signOut(auth);
        }
        
        localStorage.removeItem("ownerData");
        localStorage.removeItem("ownerUID");
        localStorage.removeItem("isLoggedIn");
        localStorage.removeItem("userRole");
        sessionStorage.clear();
        
        window.location.href = "/owner";
        
      } catch (error) {
        console.error("Logout error:", error);
        window.location.href = "/owner";
      }
    },

    async loadShopInfo(uid) {
      try {
        const docRef = doc(db, "owners", uid);
        const docSnap = await getDoc(docRef);

        if (docSnap.exists()) {
          const data = docSnap.data();
          this.shopData = {
            shopName: data.shopName || '',
            firstName: data.firstName || '',
            lastName: data.lastName || '',
            email: data.email || '',
            phone: data.phone || '',
            shopAddress: data.shopAddress || '',
            latitude: data.latitude || null,
            longitude: data.longitude || null,
            verificationStatus: data.verificationStatus || '',
            verificationNotes: data.verificationNotes || ''
          };
          localStorage.setItem("ownerData", JSON.stringify(this.shopData));
          
          // Create notification if documents are requested
          if (data.verificationStatus === 'documents_requested') {
            await this.createDocumentRequestNotification();
          }
        } else {
          this.showMessage("No shop information found.", "error");
        }
      } catch (error) {
        console.error("Error loading shop info:", error);
        this.showMessage("Error loading shop information", "error");
      } finally {
        this.loading = false;
      }
    },

    async createDocumentRequestNotification() {
      try {
        // Check if notification already exists
        const notificationsQuery = query(
          collection(db, "notifications"),
          where("ownerUID", "==", this.currentUID)
        );
        
        const querySnapshot = await getDocs(notificationsQuery);
        
        if (querySnapshot.empty) {
          // Create new notification
          await addDoc(collection(db, "notifications"), {
            ownerUID: this.currentUID,
            type: "document_request",
            message: this.shopData.verificationNotes || "Please provide your valid ID and business permit",
            read: false,
            createdAt: new Date()
          });
        }
        
        // Load notifications after creating
        await this.loadNotifications();
      } catch (error) {
        console.error("Error creating notification:", error);
      }
    },

    async loadCustomerFeedbacks(uid) {
      try {
        const feedbacksQuery = query(
          collection(db, "feedbacks"),
          where("ownerUID", "==", uid)
        );

        const querySnapshot = await getDocs(feedbacksQuery);
        this.feedbacks = querySnapshot.docs.map(doc => ({
          id: doc.id,
          ...doc.data()
        }));

        this.feedbacks.sort((a, b) => {
          const dateA = a.createdAt?.toDate?.() || new Date(a.createdAt);
          const dateB = b.createdAt?.toDate?.() || new Date(b.createdAt);
          return dateB - dateA;
        });

      } catch (error) {
        console.error("Error loading customer feedbacks:", error);
      }
    },

    // SIMPLIFIED NOTIFICATION METHODS
    async toggleNotifications() {
      this.showNotifications = !this.showNotifications;
      if (this.showNotifications) {
        await this.loadNotifications();
      }
    },

    async loadNotifications() {
      try {
        // Simple query without complex ordering to avoid index requirements
        const notificationsQuery = query(
          collection(db, "notifications"),
          where("ownerUID", "==", this.currentUID)
        );

        const querySnapshot = await getDocs(notificationsQuery);
        this.notifications = querySnapshot.docs.map(doc => ({
          id: doc.id,
          ...doc.data()
        }));

        // Sort manually by date
        this.notifications.sort((a, b) => {
          const dateA = a.createdAt?.toDate?.() || new Date(a.createdAt);
          const dateB = b.createdAt?.toDate?.() || new Date(b.createdAt);
          return dateB - dateA;
        });

        this.unreadNotifications = this.notifications.filter(n => !n.read).length;
      } catch (error) {
        console.error("Error loading notifications:", error);
        // If there's an index error, create a simple notification based on shop status
        if (this.shopData.verificationStatus === 'documents_requested') {
          this.notifications = [{
            id: 'manual-notification',
            message: this.shopData.verificationNotes || "Please provide your valid ID and business permit",
            read: false,
            createdAt: new Date()
          }];
          this.unreadNotifications = 1;
        }
      }
    },

    async markAsRead(notificationId) {
      try {
        await updateDoc(doc(db, "notifications", notificationId), {
          read: true,
          readAt: new Date()
        });
        await this.loadNotifications();
      } catch (error) {
        console.error("Error marking notification as read:", error);
      }
    },

    // DOCUMENT UPLOAD METHODS
    triggerFileInput(documentType) {
      if (documentType === 'validId') {
        this.$refs.validIdInput.click();
      } else if (documentType === 'businessPermit') {
        this.$refs.businessPermitInput.click();
      }
    },

    handleDrop(event, documentType) {
      event.preventDefault();
      const files = event.dataTransfer.files;
      if (files.length > 0) {
        this.processFile(files[0], documentType);
      }
    },

    handleFileSelect(event, documentType) {
      const file = event.target.files[0];
      if (file) {
        this.processFile(file, documentType);
      }
      event.target.value = '';
    },

    async processFile(file, documentType) {
      // Check file size (5MB limit)
      if (file.size > 5 * 1024 * 1024) {
        this.showMessage('File size must be less than 5MB', 'error');
        return;
      }

      // Check file type
      const validTypes = ['image/jpeg', 'image/png', 'application/pdf'];
      if (!validTypes.includes(file.type)) {
        this.showMessage('Please upload JPG, PNG, or PDF files only', 'error');
        return;
      }

      try {
        const base64 = await this.fileToBase64(file);
        this.uploadedDocuments[documentType] = {
          file: file,
          base64: base64,
          name: file.name,
          type: file.type,
          size: file.size
        };
        this.showMessage(`${documentType === 'validId' ? 'Valid ID' : 'Business Permit'} uploaded successfully`, 'success');
      } catch (error) {
        console.error('Error processing file:', error);
        this.showMessage('Error processing file', 'error');
      }
    },

    fileToBase64(file) {
      return new Promise((resolve, reject) => {
        const reader = new FileReader();
        reader.readAsDataURL(file);
        reader.onload = () => resolve(reader.result);
        reader.onerror = error => reject(error);
      });
    },

    removeDocument(documentType) {
      this.uploadedDocuments[documentType] = null;
      this.showMessage(`${documentType === 'validId' ? 'Valid ID' : 'Business Permit'} removed`, 'info');
    },

    async submitDocuments() {
      if (!this.canSubmitDocuments) {
        this.showMessage('Please upload both documents before submitting', 'error');
        return;
      }

      this.uploading = true;

      try {
        const updateData = {
          documents: {
            validId: {
              name: this.uploadedDocuments.validId.name,
              type: this.uploadedDocuments.validId.type,
              base64: this.uploadedDocuments.validId.base64,
              uploadedAt: new Date()
            },
            businessPermit: {
              name: this.uploadedDocuments.businessPermit.name,
              type: this.uploadedDocuments.businessPermit.type,
              base64: this.uploadedDocuments.businessPermit.base64,
              uploadedAt: new Date()
            },
            lastSubmitted: new Date()
          },
          verificationStatus: 'under_review',
          updatedAt: new Date()
        };

        // Update owner document
        await updateDoc(doc(db, "owners", this.currentUID), updateData);

        // Mark notifications as read
        const notificationsQuery = query(
          collection(db, "notifications"),
          where("ownerUID", "==", this.currentUID)
        );
        const querySnapshot = await getDocs(notificationsQuery);
        const updatePromises = querySnapshot.docs.map(doc => 
          updateDoc(doc.ref, { read: true, readAt: new Date() })
        );
        await Promise.all(updatePromises);

        // Create admin notification
        await addDoc(collection(db, "notifications"), {
          type: "documents_submitted",
          adminNotification: true,
          ownerUID: this.currentUID,
          shopName: this.shopData.shopName,
          message: `${this.shopData.shopName} has submitted required documents for verification`,
          createdAt: new Date(),
          read: false
        });

        // Update local data
        this.shopData.verificationStatus = 'under_review';
        this.shopData.documents = updateData.documents;
        this.uploadedDocuments = { validId: null, businessPermit: null };

        this.showMessage('Documents submitted successfully! Your verification is now under review.', 'success');
        await this.loadNotifications();

      } catch (error) {
        console.error('Error submitting documents:', error);
        this.showMessage('Error submitting documents. Please try again.', 'error');
      } finally {
        this.uploading = false;
      }
    },

    formatTimeAgo(timestamp) {
      if (!timestamp) return 'Recently';
      try {
        const date = timestamp.toDate ? timestamp.toDate() : new Date(timestamp);
        const now = new Date();
        const diffMs = now - date;
        const diffMins = Math.floor(diffMs / (1000 * 60));
        const diffHours = Math.floor(diffMs / (1000 * 60 * 60));
        const diffDays = Math.floor(diffMs / (1000 * 60 * 60 * 24));

        if (diffMins < 1) return 'Just now';
        if (diffMins < 60) return `${diffMins}m ago`;
        if (diffHours < 24) return `${diffHours}h ago`;
        if (diffDays === 1) return '1 day ago';
        return `${diffDays} days ago`;
      } catch {
        return 'Recently';
      }
    },

    getStatusClass(status) {
      const classes = {
        'pending': 'status-pending',
        'documents_requested': 'status-requested',
        'under_review': 'status-review',
        'verified': 'status-verified',
        'rejected': 'status-rejected'
      };
      return classes[status] || 'status-pending';
    },

    formatStatus(status) {
      const statusMap = {
        'pending': 'Pending',
        'documents_requested': 'Documents Requested',
        'under_review': 'Under Review',
        'verified': 'Verified',
        'rejected': 'Rejected'
      };
      return statusMap[status] || 'Pending';
    },

    // EXISTING METHODS
    startEditing() {
      this.editData = { ...this.shopData };
      this.isEditing = true;
      this.message = '';
    },

    cancelEditing() {
      this.isEditing = false;
      this.message = '';
    },

    async saveShopInfo() {
      if (!this.currentUID) {
        this.showMessage("User not logged in", "error");
        return;
      }

      this.saving = true;

      try {
        const updateData = {
          shopName: this.editData.shopName,
          firstName: this.editData.firstName,
          lastName: this.editData.lastName,
          email: this.editData.email,
          phone: this.editData.phone,
          shopAddress: this.editData.shopAddress,
          updatedAt: new Date()
        };

        const docRef = doc(db, "owners", this.currentUID);
        await updateDoc(docRef, updateData);

        this.shopData = { ...this.shopData, ...this.editData };
        this.isEditing = false;
        localStorage.setItem("ownerData", JSON.stringify(this.shopData));
        this.showMessage("Shop information updated successfully!", "success");

      } catch (error) {
        console.error("Error updating shop info:", error);
        this.showMessage("Failed to update shop information", "error");
      } finally {
        this.saving = false;
      }
    },

    openFeedbackModal() {
      this.showFeedbackModal = true;
    },

    openSystemFeedbackModal() {
      this.showSystemFeedbackModal = true;
    },

    closeSystemFeedbackModal() {
      this.showSystemFeedbackModal = false;
    },

    showMessage(text, type = 'success') {
      this.message = text;
      this.messageType = type;
      setTimeout(() => {
        this.message = '';
      }, 5000);
    }
  },

  mounted() {
    const auth = getAuth();
    
    onAuthStateChanged(auth, async (user) => {
      if (user) {
        this.currentUID = user.uid;
        await this.loadShopInfo(user.uid);
        await this.loadCustomerFeedbacks(user.uid);
        await this.loadNotifications();
      } else {
        this.showMessage("Please log in to view shop information", "error");
        this.loading = false;
      }
    });
  }
}
</script>

<style scoped>
/* ===== GLOBAL ===== */
.owner-shop-info {
  background: linear-gradient(135deg, rgba(248, 246, 255, 0.95) 0%, rgba(240, 237, 255, 0.9) 100%);
  min-height: 100vh;
  font-family: "Inter", sans-serif;
  color: #222;
  display: flex;
  flex-direction: column;
}

/* ===== HEADER ===== */
.header {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  background: rgba(98, 77, 143, 0.95);
  backdrop-filter: blur(10px);
  padding: 0.6rem 2.5rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
  z-index: 1000;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.4);
}

.nav {
  display: flex;
  align-items: center;
  justify-content: space-between;
  width: 100%;
}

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

/* NAV LINKS */
.nav-links {
  display: flex;
  align-items: center;
  gap: 0.8rem;
}

.nav-btn {
  background: rgba(255, 255, 255, 0.15);
  color: #fff;
  border: 1px solid rgba(255, 255, 255, 0.2);
  font-weight: 600;
  padding: 10px 20px;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s ease;
  font-family: "Poppins", sans-serif;
  font-size: 0.95rem;
  backdrop-filter: blur(10px);
}

.nav-btn.active {
  background: rgba(46, 44, 44, 0.25);
  color: #fff;
  border-color: rgba(255, 255, 255, 0.3);
}

.nav-btn:hover {
  background: rgba(255, 255, 255, 0.2);
  transform: translateY(-1px);
}

/* NOTIFICATION BUTTON */
.notification-btn {
  position: relative;
  background: rgba(255, 255, 255, 0.15);
  color: #fff;
  border: 1px solid rgba(255, 255, 255, 0.2);
  padding: 10px 20px;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s ease;
  font-family: "Poppins", sans-serif;
  backdrop-filter: blur(10px);
}

.notification-btn:hover {
  background: rgba(255, 255, 255, 0.2);
  transform: translateY(-1px);
}

.notification-badge {
  position: absolute;
  top: -8px;
  right: -8px;
  background: #ef4444;
  color: white;
  border-radius: 50%;
  width: 20px;
  height: 20px;
  font-size: 0.7rem;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
}

.logout-btn {
  background: #fb0c0c;
  border: none;
  color: white;
  padding: 10px 20px;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  font-family: "Poppins", sans-serif;
  backdrop-filter: blur(10px);
}

.logout-btn:hover {
  background: #e05a5a;
  transform: translateY(-1px);
}

/* ===== MAIN CONTENT ===== */
.main {
  flex: 1;
  width: 100%;
  max-width: 1400px;
  margin: 130px auto 80px;
  padding: 0 2rem;
  box-sizing: border-box;
}

.shop-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 2rem;
  width: 100%;
}

/* Loading and Empty States */
.loading-state, .empty-state {
  text-align: center;
  padding: 4rem 2rem;
  color: #6b7280;
  width: 100%;
}

.loading-spinner {
  border: 3px solid #f3f4f6;
  border-top: 3px solid #7c3aed;
  border-radius: 50%;
  width: 50px;
  height: 50px;
  animation: spin 1s linear infinite;
  margin: 0 auto 1.5rem;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

.empty-state i {
  font-size: 4rem;
  margin-bottom: 1.5rem;
  color: #d1d5db;
}

.empty-state h3 {
  margin: 0 0 1rem 0;
  color: #374151;
  font-size: 1.5rem;
}

.empty-state p {
  margin: 0 0 2rem 0;
  color: #6b7280;
}

.setup-btn {
  background: #7c3aed;
  color: white;
  border: none;
  padding: 12px 24px;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin: 0 auto;
}

.setup-btn:hover {
  background: #6d28d9;
  transform: translateY(-2px);
}

/* Shop Card */
.shop-card {
  background: #fff;
  border-radius: 16px;
  padding: 2.5rem;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
  width: 100%;
  border: 1px solid #e5e7eb;
}

.card-header {
  text-align: center;
  margin-bottom: 2.5rem;
  padding-bottom: 1.5rem;
  border-bottom: 2px solid #f3f4f6;
}

.shop-title {
  font-size: 2rem;
  font-weight: 700;
  color: #111827;
  margin-bottom: 0.5rem;
}

.shop-subtitle {
  color: #6b7280;
  font-size: 1.1rem;
}

/* Detail Grid - IMPROVED LAYOUT */
.detail-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1.5rem;
  margin-bottom: 2.5rem;
}

.detail-item {
  display: flex;
  align-items: flex-start;
  gap: 1rem;
  padding: 1.5rem;
  background: #f9fafb;
  border-radius: 12px;
  border: 1px solid #e5e7eb;
  transition: all 0.3s ease;
}

.detail-item:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.detail-item.full-width {
  grid-column: 1 / -1;
}

.detail-icon {
  font-size: 1.3rem;
  color: #7c3aed;
  margin-top: 0.25rem;
  min-width: 24px;
  text-align: center;
}

.detail-content {
  flex: 1;
  min-width: 0; /* Prevent content overflow */
}

.detail-content label {
  display: block;
  font-size: 0.8rem;
  font-weight: 600;
  color: #374151;
  margin-bottom: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.detail-content p {
  color: #111827;
  font-size: 1.1rem;
  margin: 0;
  word-break: break-word;
  line-height: 1.5;
  font-weight: 500;
}

/* Edit Button Container */
.edit-btn-container {
  display: flex;
  justify-content: center;
  margin-top: 2rem;
}

.edit-btn {
  background: #a855f7;
  color: white;
  border: none;
  padding: 14px 550px;
  border-radius: 10px;
  font-weight: 600;
  font-size: 1.1rem;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.edit-btn:hover {
  background: #9333ea;
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(168, 85, 247, 0.3);
}

/* Edit Form - IMPROVED TEXT BOX POSITIONING */
.edit-form {
  margin-top: 1rem;
}

.form-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1.5rem;
  margin-bottom: 2rem;
}

.form-group {
  display: flex;
  flex-direction: column;
  position: relative;
}

.form-group.full-width {
  grid-column: 1 / -1;
}

.form-group label {
  font-weight: 600;
  color: #374151;
  margin-bottom: 0.75rem;
  font-size: 0.9rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.form-group label::before {
  content: "•";
  color: #7c3aed;
  font-weight: bold;
}

.form-input, .form-textarea {
  padding: 14px 16px;
  border: 2px solid #e5e7eb;
  border-radius: 10px;
  font-size: 1rem;
  transition: all 0.3s ease;
  background: #fff;
  font-family: inherit;
  width: 100%;
  box-sizing: border-box;
  position: relative;
}

.form-input {
  height: 52px;
}

.form-input:focus, .form-textarea:focus {
  outline: none;
  border-color: #a855f7;
  box-shadow: 0 0 0 3px rgba(168, 85, 247, 0.1);
  transform: translateY(-1px);
}

.form-textarea {
  resize: vertical;
  min-height: 100px;
  line-height: 1.5;
  padding: 16px;
}

.char-hint {
  color: #6b7280;
  font-size: 0.75rem;
  margin-top: 0.5rem;
  text-align: right;
  position: absolute;
  bottom: -20px;
  right: 0;
}

/* Form Actions */
.form-actions {
  display: flex;
  gap: 1rem;
  justify-content: center;
  margin-top: 3rem;
  padding-top: 2rem;
  border-top: 1px solid #e5e7eb;
}

.cancel-btn {
  background: #6b7280;
  color: white;
  border: none;
  padding: 14px 28px;
  border-radius: 10px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 1rem;
}

.cancel-btn:hover {
  background: #4b5563;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(107, 114, 128, 0.3);
}

.save-btn {
  background: #10b981;
  color: white;
  border: none;
  padding: 14px 28px;
  border-radius: 10px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 1rem;
}

.save-btn:hover:not(:disabled) {
  background: #059669;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(16, 185, 129, 0.3);
}

.save-btn:disabled {
  background: #9ca3af;
  cursor: not-allowed;
  transform: none;
}

/* Actions Section */
.actions-section {
  width: 100%;
}

.action-cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
  margin-bottom: 30px;
}

.action-card {
  background: #fff;
  border-radius: 16px;
  padding: 2.5rem;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
  border: 1px solid #e5e7eb;
  text-align: center;
  transition: all 0.3s ease;
  display: flex;
  flex-direction: column;
  height: 100%;
}

.action-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 30px rgba(0, 0, 0, 0.12);
}

.action-icon {
  font-size: 3.5rem;
  margin-bottom: 1.5rem;
  color: #7c3aed;
}

.action-content {
  flex: 1;
  display: flex;
  flex-direction: column;
}

.action-content h3 {
  font-size: 1.5rem;
  font-weight: 700;
  color: #111827;
  margin-bottom: 1rem;
}

.action-content p {
  color: #6b7280;
  margin-bottom: 2rem;
  font-size: 1.05rem;
  line-height: 1.5;
  flex: 1;
}

.action-btn {
  background: #7c3aed;
  color: white;
  border: none;
  padding: 12px 24px;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin: 0 auto;
  font-size: 1rem;
}

.action-btn:hover {
  background: #6d28d9;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(124, 58, 237, 0.3);
}

.terms-btn {
  background: #3b82f6;
}

.terms-btn:hover {
  background: #2563eb;
}

.feedback-btn {
  background: #f59e0b;
}

.feedback-btn:hover {
  background: #d97706;
}

.system-feedback-btn {
  background: #10b981;
}

.system-feedback-btn:hover {
  background: #059669;
}

/* Modal Styles */
.feedback-modal,
.terms-modal,
.system-feedback-modal,
.notifications-modal,
.document-upload-modal {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 2000;
  padding: 20px;
}

.modal-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.5);
  backdrop-filter: blur(5px);
}

.modal-content {
  position: relative;
  background: white;
  border-radius: 16px;
  width: 100%;
  max-width: 900px;
  max-height: 80vh;
  display: flex;
  flex-direction: column;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
  animation: modalSlideIn 0.3s ease-out;
}

@keyframes modalSlideIn {
  from {
    opacity: 0;
    transform: scale(0.9) translateY(-20px);
  }
  to {
    opacity: 1;
    transform: scale(1) translateY(0);
  }
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 2rem;
  border-bottom: 2px solid #e5e7eb;
  background: #f8fafc;
  border-radius: 16px 16px 0 0;
}

.modal-header h3 {
  margin: 0;
  color: #111827;
  font-size: 1.75rem;
  font-weight: 700;
}

.close-btn {
  background: none;
  border: none;
  font-size: 2rem;
  color: #6b7280;
  cursor: pointer;
  padding: 0;
  width: 40px;
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 8px;
  transition: all 0.3s ease;
}

.close-btn:hover {
  background: #e5e7eb;
  color: #374151;
}

.modal-body {
  flex: 1;
  padding: 2rem;
  overflow-y: auto;
}

/* NOTIFICATION STYLES */
.notifications-modal .modal-content {
  max-width: 500px;
}

.notification-item {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1.5rem;
  border-bottom: 1px solid #e5e7eb;
  cursor: pointer;
  transition: all 0.3s ease;
}

.notification-item.unread {
  background: #f0f9ff;
  border-left: 4px solid #3b82f6;
}

.notification-item:hover {
  background: #f8fafc;
}

.notification-icon {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  background: #e0f2fe;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #0ea5e9;
  flex-shrink: 0;
}

.notification-content {
  flex: 1;
}

.notification-content h4 {
  margin: 0 0 0.5rem 0;
  color: #111827;
  font-size: 1rem;
}

.notification-content p {
  margin: 0 0 0.5rem 0;
  color: #6b7280;
  font-size: 0.9rem;
}

.notification-time {
  font-size: 0.8rem;
  color: #9ca3af;
}

.notification-actions {
  flex-shrink: 0;
}

.upload-btn {
  background: #10b981;
  color: white;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 6px;
  font-size: 0.8rem;
  cursor: pointer;
  transition: all 0.3s ease;
}

.upload-btn:hover {
  background: #059669;
  transform: translateY(-1px);
}

.no-notifications {
  text-align: center;
  padding: 3rem;
  color: #6b7280;
}

.no-notifications i {
  font-size: 3rem;
  margin-bottom: 1rem;
  color: #d1d5db;
}

/* DOCUMENT UPLOAD MODAL */
.document-upload-modal .modal-content {
  max-width: 600px;
}

.upload-instructions {
  background: #f0f9ff;
  padding: 1.5rem;
  border-radius: 8px;
  margin-bottom: 2rem;
  border-left: 4px solid #3b82f6;
}

.instruction-text {
  margin: 0.5rem 0 0 0;
  font-size: 0.9rem;
  color: #6b7280;
}

.upload-sections {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.upload-section h4 {
  margin: 0 0 1rem 0;
  color: #374151;
  font-size: 1.1rem;
}

.upload-area {
  border: 2px dashed #d1d5db;
  border-radius: 8px;
  padding: 2rem;
  text-align: center;
  cursor: pointer;
  transition: all 0.3s ease;
  background: #f9fafb;
}

.upload-area:hover {
  border-color: #3b82f6;
  background: #f0f9ff;
}

.upload-placeholder i {
  font-size: 2rem;
  color: #9ca3af;
  margin-bottom: 1rem;
}

.upload-placeholder p {
  margin: 0 0 0.5rem 0;
  color: #374151;
  font-weight: 500;
}

.upload-placeholder small {
  color: #6b7280;
}

.upload-preview {
  color: #10b981;
}

.upload-preview i {
  font-size: 2rem;
  margin-bottom: 1rem;
}

.remove-btn {
  background: #ef4444;
  color: white;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 4px;
  font-size: 0.8rem;
  cursor: pointer;
  margin-top: 0.5rem;
}

.remove-btn:hover {
  background: #dc2626;
}

.upload-actions {
  display: flex;
  gap: 1rem;
  justify-content: flex-end;
  margin-top: 2rem;
  padding-top: 1.5rem;
  border-top: 1px solid #e5e7eb;
}

.submit-btn {
  background: #10b981;
  color: white;
  border: none;
  padding: 1rem 2rem;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
}

.submit-btn:hover:not(:disabled) {
  background: #059669;
  transform: translateY(-1px);
}

.submit-btn:disabled {
  background: #9ca3af;
  cursor: not-allowed;
}

/* Feedback Stats */
.feedback-stats {
  display: flex;
  gap: 2rem;
  margin-bottom: 2rem;
  padding-bottom: 1.5rem;
  border-bottom: 2px solid #e5e7eb;
}

.stat-item {
  text-align: center;
  padding: 1.5rem 2rem;
  background: #f8fafc;
  border-radius: 12px;
  border: 1px solid #e5e7eb;
  flex: 1;
}

.stat-value {
  display: block;
  font-size: 2.5rem;
  font-weight: 700;
  color: #7c3aed;
  margin-bottom: 0.5rem;
}

.stat-label {
  font-size: 1rem;
  color: #6b7280;
  font-weight: 500;
}

/* Feedbacks List */
.feedbacks-list {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.feedback-item {
  background: #f8fafc;
  border-radius: 12px;
  padding: 2rem;
  border: 1px solid #e5e7eb;
  transition: all 0.3s ease;
}

.feedback-item:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.feedback-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 1.5rem;
}

.user-info h4 {
  margin: 0 0 0.5rem 0;
  color: #111827;
  font-size: 1.25rem;
  font-weight: 600;
}

.user-email {
  margin: 0;
  color: #6b7280;
  font-size: 1rem;
}

.rating-display {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 0.5rem;
}

.stars {
  display: flex;
  gap: 0.25rem;
}

.star {
  font-size: 1.4rem;
  opacity: 0.3;
  transition: all 0.3s ease;
}

.star.active {
  opacity: 1;
  color: #f59e0b;
}

.rating-value {
  font-weight: 600;
  color: #374151;
  font-size: 1rem;
}

.feedback-content {
  margin-top: 1rem;
}

.comments {
  margin: 0 0 1.5rem 0;
  color: #374151;
  line-height: 1.6;
  font-size: 1.1rem;
}

.feedback-meta {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 0.95rem;
  color: #6b7280;
}

.machine-name {
  font-weight: 500;
  color: #7c3aed;
}

.feedback-date {
  font-style: italic;
}

.no-feedbacks {
  text-align: center;
  padding: 4rem;
  color: #6b7280;
}

.no-feedbacks i {
  font-size: 4rem;
  margin-bottom: 1.5rem;
  color: #d1d5db;
}

.no-feedbacks p {
  margin: 0 0 1rem 0;
  font-size: 1.25rem;
}

.no-feedbacks small {
  font-size: 1rem;
}

/* System Feedback Modal Styles */
.feedback-form {
  max-width: 100%;
}

.user-info {
  text-align: center;
  margin-bottom: 2rem;
  padding: 1.5rem;
  background: #f8fafc;
  border-radius: 12px;
  border-left: 4px solid #7c3aed;
}

.user-info h4 {
  margin: 0 0 0.75rem 0;
  color: #7c3aed;
  font-weight: 600;
  font-size: 1.25rem;
}

.user-info p {
  margin: 0;
  color: #6b7280;
  font-size: 1rem;
  line-height: 1.5;
}

.rating-section {
  text-align: center;
  margin-bottom: 2rem;
  padding: 1.5rem;
  background: #f9fafb;
  border-radius: 12px;
  border: 1px solid #e5e7eb;
}

.rating-section p {
  margin-bottom: 1.5rem;
  color: #374151;
  font-weight: 500;
  font-size: 1.1rem;
}

.stars-rating {
  display: flex;
  justify-content: center;
  gap: 0.75rem;
  margin-bottom: 1rem;
}

.stars-rating .star {
  font-size: 3rem;
  cursor: pointer;
  transition: all 0.2s;
  opacity: 0.6;
  filter: grayscale(1);
}

.stars-rating .star.active {
  opacity: 1;
  filter: grayscale(0);
  transform: scale(1.1);
  color: #ffd700;
}

.stars-rating .star:hover {
  transform: scale(1.2);
  filter: grayscale(0.5);
}

.rating-label {
  color: #7c3aed;
  font-weight: 600;
  margin: 0;
  font-size: 1.1rem;
  min-height: 1.2rem;
}

.feedback-type-section {
  margin-bottom: 2rem;
}

.feedback-type-section label {
  display: block;
  margin-bottom: 1rem;
  color: #374151;
  font-weight: 500;
  font-size: 1.1rem;
}

.type-options {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1rem;
}

.type-option {
  display: flex;
  align-items: center;
  padding: 1rem;
  background: #f9fafb;
  border: 2px solid #e5e7eb;
  border-radius: 10px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.type-option:hover {
  border-color: #7c3aed;
  background: rgba(124, 58, 237, 0.05);
}

.type-option input[type="radio"] {
  display: none;
}

.type-option input[type="radio"]:checked + .type-label {
  color: #7c3aed;
  font-weight: 600;
}

.type-option input[type="radio"]:checked + .type-label::before {
  content: "✓ ";
  color: #7c3aed;
  font-weight: bold;
}

.type-label {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  color: #6b7280;
  font-size: 1rem;
  transition: all 0.3s ease;
  width: 100%;
}

.type-label i {
  font-size: 1.2rem;
  width: 20px;
}

.comments-section {
  margin-bottom: 2rem;
}

.comments-section label {
  display: block;
  margin-bottom: 0.75rem;
  color: #374151;
  font-weight: 500;
  font-size: 1.1rem;
}

.comments-section textarea {
  width: 100%;
  padding: 1rem;
  border: 2px solid #d1d5db;
  border-radius: 10px;
  font-family: inherit;
  resize: vertical;
  transition: all 0.3s;
  font-size: 1rem;
  line-height: 1.5;
  min-height: 120px;
  box-sizing: border-box;
}

.comments-section textarea:focus {
  outline: none;
  border-color: #7c3aed;
  box-shadow: 0 0 0 3px rgba(124, 58, 237, 0.1);
}

.char-count {
  display: block;
  text-align: right;
  color: #6b7280;
  font-size: 0.9rem;
  margin-top: 0.5rem;
}

.char-count.warning {
  color: #f59e0b;
}

.char-count.error {
  color: #ef4444;
}

.feedback-actions {
  display: flex;
  gap: 1rem;
  justify-content: flex-end;
  margin-top: 2rem;
}

.submit-feedback-btn {
  background: #7c3aed;
  color: white;
  border: none;
  padding: 1rem 2rem;
  border-radius: 10px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 1.1rem;
}

.submit-feedback-btn:hover:not(:disabled) {
  background: #6d28d9;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(124, 58, 237, 0.3);
}

.submit-feedback-btn:disabled {
  background: #9ca3af;
  cursor: not-allowed;
  transform: none;
}

/* Modal Footer */
.modal-footer {
  display: flex;
  gap: 1rem;
  justify-content: flex-end;
  padding: 2rem;
  border-top: 2px solid #e5e7eb;
  background: #f8fafc;
  border-radius: 0 0 16px 16px;
}

.close-modal-btn,
.cancel-modal-btn {
  background: #6b7280;
  color: white;
  border: none;
  padding: 1rem 2rem;
  border-radius: 10px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 1rem;
}

.close-modal-btn:hover,
.cancel-modal-btn:hover {
  background: #4b5563;
  transform: translateY(-2px);
}

.print-modal-btn {
  background: #10b981;
  color: white;
  border: none;
  padding: 1rem 2rem;
  border-radius: 10px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 1rem;
}

.print-modal-btn:hover {
  background: #059669;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(16, 185, 129, 0.3);
}

/* Messages */
.message {
  padding: 1.5rem 2rem;
  border-radius: 12px;
  font-weight: 600;
  text-align: center;
  width: 100%;
  font-size: 1.1rem;
}

.message.success {
  background: #d1fae5;
  color: #065f46;
  border: 1px solid #a7f3d0;
}

.message.error {
  background: #fee2e2;
  color: #991b1b;
  border: 1px solid #fecaca;
}

/* ===== FOOTER ===== */
.footer {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  background: rgba(98, 77, 143, 0.95);
  backdrop-filter: blur(10px);
  color: white;
  text-align: center;
  padding: 1.5rem;
  font-size: 1rem;
  z-index: 999;
  border-top: 1px solid rgba(255, 255, 255, 0.1);
}

.document-section {
  width: 100%;
  margin-top: 2rem;
}

.document-card {
  background: #fff;
  border-radius: 16px;
  padding: 2.5rem;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
  border: 2px solid #f59e0b;
  width: 100%;
}

.document-header {
  text-align: center;
  margin-bottom: 2rem;
  padding-bottom: 1.5rem;
  border-bottom: 2px solid #f3f4f6;
}

.document-header h3 {
  color: #f59e0b;
  font-size: 1.5rem;
  margin-bottom: 0.5rem;
}

.document-subtitle {
  color: #6b7280;
  font-size: 1.1rem;
}

.upload-sections {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
  margin-bottom: 2rem;
}

.upload-section h4 {
  margin: 0 0 1rem 0;
  color: #374151;
  font-size: 1.1rem;
}

.upload-area {
  border: 2px dashed #d1d5db;
  border-radius: 8px;
  padding: 2rem;
  text-align: center;
  cursor: pointer;
  transition: all 0.3s ease;
  background: #f9fafb;
  min-height: 150px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.upload-area:hover {
  border-color: #3b82f6;
  background: #f0f9ff;
}

.upload-placeholder i {
  font-size: 2rem;
  color: #9ca3af;
  margin-bottom: 1rem;
}

.upload-placeholder p {
  margin: 0 0 0.5rem 0;
  color: #374151;
  font-weight: 500;
}

.upload-placeholder small {
  color: #6b7280;
}

.upload-preview {
  color: #10b981;
  text-align: center;
}

.upload-preview i {
  font-size: 2rem;
  margin-bottom: 1rem;
}

.upload-preview p {
  margin: 0.5rem 0;
  word-break: break-all;
}

.remove-btn {
  background: #ef4444;
  color: white;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 4px;
  font-size: 0.8rem;
  cursor: pointer;
  margin-top: 0.5rem;
}

.remove-btn:hover {
  background: #dc2626;
}

.upload-actions {
  display: flex;
  justify-content: center;
  margin-top: 2rem;
}

.submit-btn {
  background: #10b981;
  color: white;
  border: none;
  padding: 1rem 2rem;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  font-size: 1.1rem;
}

.submit-btn:hover:not(:disabled) {
  background: #059669;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(16, 185, 129, 0.3);
}

.submit-btn:disabled {
  background: #9ca3af;
  cursor: not-allowed;
  transform: none;
}

/* Status styles */
.status-note {
  color: #ef4444;
  font-style: italic;
  margin-top: 0.5rem;
  display: block;
}

.status-pending {
  color: #f59e0b;
}

.status-requested {
  color: #ef4444;
}

.status-review {
  color: #3b82f6;
}

.status-verified {
  color: #10b981;
}

.status-rejected {
  color: #ef4444;
}

/* File input styles */
input[type="file"] {
  display: none;
}

/* Responsive Design */
@media (max-width: 1200px) {
  .main {
    padding: 0 2rem;
  }
}

@media (max-width: 768px) {
  .main {
    padding: 0 1rem;
    margin: 120px auto 80px;
  }

  .shop-card {
    padding: 2rem;
  }

  .detail-grid {
    grid-template-columns: 1fr;
    gap: 1rem;
  }

  .form-grid {
    grid-template-columns: 1fr;
    gap: 1rem;
  }

  .form-actions {
    flex-direction: column;
    align-items: center;
  }

  .action-cards {
    grid-template-columns: 1fr;
    gap: 1.5rem;
  }

  .action-card {
    padding: 2rem;
  }

  .nav-links {
    flex-wrap: wrap;
    gap: 0.5rem;
  }

  .nav-btn {
    padding: 8px 16px;
    font-size: 0.9rem;
  }

  .notification-btn {
    padding: 8px 16px;
    font-size: 0.9rem;
  }

  .logout-btn {
    padding: 8px 16px;
    font-size: 0.9rem;
  }

  .modal-content {
    margin: 10px;
    max-height: 90vh;
  }

  .modal-header,
  .modal-body,
  .modal-footer {
    padding: 1.5rem;
  }

  .modal-footer {
    flex-direction: column;
  }

  .feedback-stats {
    flex-direction: column;
    gap: 1rem;
  }

  .feedback-header {
    flex-direction: column;
    gap: 1rem;
  }

  .rating-display {
    align-items: flex-start;
  }

  .feedback-meta {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.5rem;
  }

  .type-options {
    grid-template-columns: 1fr;
  }

  .feedback-actions {
    flex-direction: column;
  }

  .stars-rating .star {
    font-size: 2.5rem;
  }

  .notifications-modal .modal-content {
    margin: 10px;
    max-width: calc(100vw - 20px);
  }
  
  .notification-item {
    flex-direction: column;
    align-items: flex-start;
    gap: 1rem;
  }
  
  .notification-actions {
    align-self: flex-end;
  }
  
  .document-upload-modal .modal-content {
    margin: 10px;
    max-width: calc(100vw - 20px);
  }
  
  .upload-sections {
    gap: 1rem;
  }
  
  .upload-area {
    padding: 1.5rem;
  }
}

@media (max-width: 480px) {
  .main {
    padding: 0 0.5rem;
  }

  .shop-card {
    padding: 1.5rem;
  }

  .action-card {
    padding: 1.5rem;
  }

  .modal-header,
  .modal-body,
  .modal-footer {
    padding: 1rem;
  }

  .stars-rating .star {
    font-size: 2rem;
  }

  .header {
    padding: 0.8rem 1rem;
  }

  .logo img {
    height: 50px;
  }

  .logo-text {
    font-size: 1.3rem;
  }
}
</style>