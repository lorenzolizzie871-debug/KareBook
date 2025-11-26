<template>
  <div class="admin-verification">
    <!-- ===== HEADER ===== -->
    <header class="header">
      <nav class="nav">
        <div class="logo">
          <img src="/images/karebook-logo.png" alt="KareBook Logo" />
          <span class="logo-text">KareBook</span>
        </div>

        <div class="nav-links">
          <button class="nav-btn" :class="{ active: isActive('admin-dashboard') }" @click="goTo('admin-dashboard')">Dashboard</button>
          <button class="nav-btn" :class="{ active: isActive('admin-verification') }" @click="goTo('admin-verification')">Verification</button>
          <button class="nav-btn" :class="{ active: isActive('admin-users') }" @click="goTo('admin-users')">Users</button>
          <button class="nav-btn" :class="{ active: isActive('admin-shops') }" @click="goTo('admin-shops')">Shops</button>
          <button class="nav-btn" :class="{ active: isActive('admin-payments') }" @click="goTo('admin-payments')">Payments</button>
          <button class="nav-btn" :class="{ active: isActive('admin-analytics') }" @click="goTo('admin-analytics')">Analytics</button>
        </div>
      </nav>
    </header>

    <!-- ===== MAIN ===== -->
    <main class="main">
      <section class="verifications">
        <div class="header-section">
          <div>
            <h2>Shop Verification</h2>
            <p class="subtitle">Review and approve new shop registrations</p>
          </div>
        </div>

        <!-- Stats Summary -->
        <div class="stats-summary">
          <div class="stat-card">
            <div class="stat-icon pending-shops">
              <i class="fas fa-clock"></i>
            </div>
            <div class="stat-info">
              <h3>{{ pendingShopsCount }}</h3>
              <p>Pending</p>
            </div>
          </div>
          <div class="stat-card">
            <div class="stat-icon approved-shops">
              <i class="fas fa-check-circle"></i>
            </div>
            <div class="stat-info">
              <h3>{{ approvedShopsCount }}</h3>
              <p>Approved</p>
            </div>
          </div>
          <div class="stat-card">
            <div class="stat-icon rejected-shops">
              <i class="fas fa-times-circle"></i>
            </div>
            <div class="stat-info">
              <h3>{{ rejectedShopsCount }}</h3>
              <p>Rejected</p>
            </div>
          </div>
          <div class="stat-card">
            <div class="stat-icon total-shops">
              <i class="fas fa-store"></i>
            </div>
            <div class="stat-info">
              <h3>{{ totalShopsCount }}</h3>
              <p>Total Shops</p>
            </div>
          </div>
        </div>

        <!-- LOADING & NO DATA STATES -->
        <div v-if="loading" class="loading-state">
          <i class="fas fa-spinner fa-spin"></i>
          <p>Loading shops...</p>
        </div>

        <div v-else-if="pendingShops.length === 0" class="empty-state">
          <i class="fas fa-check-circle"></i>
          <h3>No Pending Verifications</h3>
          <p>All shops have been reviewed and processed.</p>
        </div>

        <!-- PENDING SHOPS SECTION -->
        <div v-else class="pending-section">
          <h3 class="section-title">Pending Verification ({{ pendingShops.length }})</h3>
          
          <!-- SHOP CARDS -->
          <div class="shop-card" v-for="shop in pendingShops" :key="shop.id">
            <div class="shop-header">
              <div class="shop-info">
                <h3>{{ shop.shopName || "Unnamed Shop" }}</h3>
                <p class="owner">👤 {{ shop.firstName }} {{ shop.lastName }}</p>
                <p class="location">📍 {{ shop.shopAddress || "Address not provided" }}</p>
                <p class="contact">📧 {{ shop.email || "N/A" }} • 📞 {{ shop.phone || "N/A" }}</p>
                <p class="submitted">📅 Submitted: {{ formatDate(shop.businessRegistrationDate) }}</p>
              </div>
              <div class="shop-status">
                <span class="status pending">Pending Review</span>
                <span class="days-ago" v-if="getDaysAgo(shop.businessRegistrationDate)">
                  {{ getDaysAgo(shop.businessRegistrationDate) }} ago
                </span>
              </div>
            </div>

            <!-- DOCUMENTS SECTION - UPDATED FOR BASE64 -->
            <div class="documents-section" v-if="shop.documents">
              <h4>📋 Verification Documents</h4>
              <div class="documents-grid">
                <!-- Valid ID Document - UPDATED FOR BASE64 -->
                <div class="document-card">
                  <div class="document-header">
                    <i class="fas fa-id-card"></i>
                    <h5>Valid Government ID</h5>
                    <span class="document-status" :class="{
                      'status-uploaded': shop.documents.validIdBase64,
                      'status-missing': !shop.documents.validIdBase64
                    }">
                      {{ shop.documents.validIdBase64 ? '✓ Uploaded' : '❌ Missing' }}
                    </span>
                  </div>
                  <div class="document-preview" v-if="shop.documents.validIdBase64 && !isBase64TooLarge(shop.documents.validIdBase64)">
                    <img 
                      :src="shop.documents.validIdBase64" 
                      alt="Valid ID" 
                      @click="openImageModal(shop.documents.validIdBase64, 'Valid ID')"
                      class="document-image"
                    >
                    <button 
                      class="view-document-btn"
                      @click="openImageModal(shop.documents.validIdBase64, 'Valid ID')"
                    >
                      <i class="fas fa-expand"></i> View Full Size
                    </button>
                  </div>
                  <div v-else-if="shop.documents.validIdBase64 && isBase64TooLarge(shop.documents.validIdBase64)" class="document-large">
                    <i class="fas fa-download"></i>
                    <p>File too large to preview</p>
                    <button @click="downloadBase64Image(shop.documents.validIdBase64, 'Valid ID')">
                      Download to view
                    </button>
                  </div>
                  <div v-else class="document-missing">
                    <i class="fas fa-exclamation-triangle"></i>
                    <p>No ID document uploaded</p>
                  </div>
                </div>

                <!-- Business Permit Document - UPDATED FOR BASE64 -->
                <div class="document-card">
                  <div class="document-header">
                    <i class="fas fa-file-contract"></i>
                    <h5>Business Permit</h5>
                    <span class="document-status" :class="{
                      'status-uploaded': shop.documents.businessPermitBase64,
                      'status-missing': !shop.documents.businessPermitBase64
                    }">
                      {{ shop.documents.businessPermitBase64 ? '✓ Uploaded' : '❌ Missing' }}
                    </span>
                  </div>
                  <div class="document-preview" v-if="shop.documents.businessPermitBase64 && !isBase64TooLarge(shop.documents.businessPermitBase64)">
                    <img 
                      :src="shop.documents.businessPermitBase64" 
                      alt="Business Permit" 
                      @click="openImageModal(shop.documents.businessPermitBase64, 'Business Permit')"
                      class="document-image"
                    >
                    <button 
                      class="view-document-btn"
                      @click="openImageModal(shop.documents.businessPermitBase64, 'Business Permit')"
                    >
                      <i class="fas fa-expand"></i> View Full Size
                    </button>
                  </div>
                  <div v-else-if="shop.documents.businessPermitBase64 && isBase64TooLarge(shop.documents.businessPermitBase64)" class="document-large">
                    <i class="fas fa-download"></i>
                    <p>File too large to preview</p>
                    <button @click="downloadBase64Image(shop.documents.businessPermitBase64, 'Business Permit')">
                      Download to view
                    </button>
                  </div>
                  <div v-else class="document-missing">
                    <i class="fas fa-exclamation-triangle"></i>
                    <p>No business permit uploaded</p>
                  </div>
                </div>
              </div>

              <!-- Verification Status -->
              <div class="verification-status">
                <div class="status-overview">
                  <span class="status-label">Overall Verification:</span>
                  <span class="status-badge" :class="getVerificationStatusClass(shop)">
                    {{ getVerificationStatus(shop) }}
                  </span>
                </div>
                <div class="verification-notes" v-if="shop.documents.verificationNotes">
                  <strong>Admin Notes:</strong> {{ shop.documents.verificationNotes }}
                </div>
              </div>
            </div>

            <div class="actions">
              <button 
                class="approve-btn" 
                @click="approveShop(shop)"
                :disabled="!canApproveShop(shop)"
              >
                <i class="fas fa-check"></i> 
                {{ canApproveShop(shop) ? 'Approve Shop' : 'Documents Required' }}
              </button>
              <button class="reject-btn" @click="rejectShop(shop)">
                <i class="fas fa-times"></i> Reject
              </button>
              <button class="view-btn" @click="viewFullDetails(shop)">
                <i class="fas fa-eye"></i> View Full Details
              </button>
              <button class="request-btn" @click="requestMoreDocuments(shop)">
                <i class="fas fa-paperclip"></i> Request Documents
              </button>
            </div>
          </div>
        </div>

        <!-- RECENT ACTIVITY SECTION -->
        <div v-if="recentActivity.length > 0" class="recent-activity">
          <h3 class="section-title">Recent Activity</h3>
          <div class="activity-list">
            <div 
              class="activity-item" 
              v-for="activity in recentActivity" 
              :key="activity.id"
              :class="activity.type"
            >
              <div class="activity-icon">
                <i :class="getActivityIcon(activity.type)"></i>
              </div>
              <div class="activity-content">
                <p class="activity-text">{{ activity.message }}</p>
                <span class="activity-time">{{ formatTimeAgo(activity.timestamp) }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- IMAGE MODAL -->
    <div v-if="showImageModal" class="image-modal-overlay" @click="closeImageModal">
      <div class="image-modal-content" @click.stop>
        <div class="image-modal-header">
          <h3>{{ modalTitle }}</h3>
          <button class="modal-close" @click="closeImageModal">×</button>
        </div>
        <div class="image-modal-body">
          <img :src="modalImageUrl" :alt="modalTitle" class="modal-image">
        </div>
        <div class="image-modal-footer">
          <button class="download-btn" @click="downloadImage">
            <i class="fas fa-download"></i> Download
          </button>
          <button class="close-btn" @click="closeImageModal">Close</button>
        </div>
      </div>
    </div>

    <!-- ===== FOOTER ===== -->
    <footer class="footer">
      <div class="footer-bottom">© 2025 KareBook. All rights reserved.</div>
    </footer>
  </div>
</template>

<script>
import { db } from "@/firebase/config";
import { 
  collection, 
  getDocs, 
  query, 
  where, 
  doc, 
  updateDoc, 
  getDoc,
  addDoc 
} from "firebase/firestore";

export default {
  name: "AdminVerification",
  data() {
    return {
      pendingShops: [],
      allShops: [],
      recentActivity: [],
      loading: true,
      showImageModal: false,
      modalImageUrl: '',
      modalTitle: ''
    };
  },
  computed: {
    pendingShopsCount() {
      return this.pendingShops.length;
    },
    approvedShopsCount() {
      return this.allShops.filter(shop => shop.shopStatus === 'approved').length;
    },
    rejectedShopsCount() {
      return this.allShops.filter(shop => shop.shopStatus === 'rejected').length;
    },
    totalShopsCount() {
      return this.allShops.length;
    }
  },
  methods: {
    // 🔹 Fetch all shops for stats
    async fetchAllShops() {
      try {
        this.loading = true;
        const snapshot = await getDocs(collection(db, "owners"));
        
        this.allShops = snapshot.docs.map((doc) => ({
          id: doc.id,
          ...doc.data(),
        }));

        // Filter pending shops
        this.pendingShops = this.allShops.filter(shop => shop.shopStatus === 'pending');
        
        // Load recent activity
        await this.loadRecentActivity();
        
      } catch (error) {
        console.error("❌ Error fetching shops:", error);
      } finally {
        this.loading = false;
      }
    },

    // 🔹 Check if shop can be approved (Base64 version)
    canApproveShop(shop) {
      return shop.documents && 
             shop.documents.validIdBase64 && 
             shop.documents.businessPermitBase64;
    },

    // 🔹 Get verification status (Base64 version)
    getVerificationStatus(shop) {
      if (!shop.documents) return 'No Documents';
      
      const hasId = !!shop.documents.validIdBase64;
      const hasPermit = !!shop.documents.businessPermitBase64;
      
      if (hasId && hasPermit) return 'Complete';
      if (hasId || hasPermit) return 'Partial';
      return 'Missing Documents';
    },

    // 🔹 Get verification status class
    getVerificationStatusClass(shop) {
      const status = this.getVerificationStatus(shop);
      switch (status) {
        case 'Complete': return 'status-complete';
        case 'Partial': return 'status-partial';
        default: return 'status-missing';
      }
    },

    // 🔹 Image Modal Methods
    openImageModal(imageUrl, title) {
      this.modalImageUrl = imageUrl;
      this.modalTitle = title;
      this.showImageModal = true;
    },

    closeImageModal() {
      this.showImageModal = false;
      this.modalImageUrl = '';
      this.modalTitle = '';
    },

    // 🔹 Download Base64 image
    async downloadImage() {
      try {
        // Convert Base64 to blob
        const base64Response = await fetch(this.modalImageUrl);
        const blob = await base64Response.blob();
        
        const link = document.createElement('a');
        link.href = URL.createObjectURL(blob);
        link.download = `${this.modalTitle}-${new Date().getTime()}.jpg`;
        link.click();
        
        // Clean up
        URL.revokeObjectURL(link.href);
      } catch (error) {
        console.error('Download error:', error);
        // Fallback: Direct Base64 download
        const link = document.createElement('a');
        link.href = this.modalImageUrl;
        link.download = `${this.modalTitle}-${new Date().getTime()}.jpg`;
        link.click();
      }
    },

    // 🔹 Download Base64 image directly (for large files)
    async downloadBase64Image(base64String, title) {
      try {
        const base64Response = await fetch(base64String);
        const blob = await base64Response.blob();
        
        const link = document.createElement('a');
        link.href = URL.createObjectURL(blob);
        link.download = `${title}-${new Date().getTime()}.jpg`;
        link.click();
        
        URL.revokeObjectURL(link.href);
      } catch (error) {
        console.error('Download error:', error);
        const link = document.createElement('a');
        link.href = base64String;
        link.download = `${title}-${new Date().getTime()}.jpg`;
        link.click();
      }
    },

    // 🔹 Check Base64 file size before displaying
    isBase64TooLarge(base64String) {
      if (!base64String) return false;
      // Base64 is about 1.37x larger than binary
      const base64Length = base64String.length;
      const sizeInBytes = Math.floor(base64Length * 0.75);
      return sizeInBytes > 5000000; // 5MB limit
    },

    // 🔹 Request more documents - UPDATED WITH NOTIFICATION SYSTEM
    async requestMoreDocuments(shop) {
      const message = prompt(`Enter message to request more documents from ${shop.shopName}:`);
      if (message) {
        try {
          // Create notification for owner
          await addDoc(collection(db, "notifications"), {
            type: "document_request",
            ownerUID: shop.id,
            shopName: shop.shopName,
            message: message,
            createdAt: new Date(),
            read: false,
            completed: false,
            requestedBy: "admin"
          });

          // Update shop document with request info
          await updateDoc(doc(db, "owners", shop.id), {
            'documents.verificationNotes': message,
            'documents.lastRequestDate': new Date(),
            'documents.verificationStatus': 'documents_requested'
          });
          
          alert(`📨 Document request sent to ${shop.shopName}`);
          await this.fetchAllShops();
        } catch (error) {
          console.error("Error sending document request:", error);
          alert("❌ Error sending request. Please try again.");
        }
      }
    },

    // 🔹 View full details (Base64 version)
    viewFullDetails(shop) {
      const details = `
SHOP VERIFICATION DETAILS:

🏪 SHOP INFORMATION
Name: ${shop.shopName || 'Not provided'}
Owner: ${shop.firstName} ${shop.lastName}
Email: ${shop.email || 'Not provided'}
Phone: ${shop.phone || 'Not provided'}
Address: ${shop.shopAddress || 'Not provided'}
Submitted: ${this.formatDate(shop.businessRegistrationDate)}

📋 DOCUMENT STATUS (Base64)
Valid ID: ${shop.documents?.validIdBase64 ? '✅ Uploaded (Base64)' : '❌ Missing'}
Business Permit: ${shop.documents?.businessPermitBase64 ? '✅ Uploaded (Base64)' : '❌ Missing'}
Verification Status: ${this.getVerificationStatus(shop)}

📍 LOCATION DATA
Latitude: ${shop.latitude || 'N/A'}
Longitude: ${shop.longitude || 'N/A'}
Address: ${shop.address || 'N/A'}

📊 SYSTEM INFORMATION
Shop Status: ${shop.shopStatus || 'pending'}
Account Status: ${shop.status || 'pending_verification'}
Registration Date: ${this.formatDate(shop.businessRegistrationDate)}
      `.trim();

      alert(details);
    },

    // 🔹 Load recent verification activity
    async loadRecentActivity() {
      try {
        const oneWeekAgo = new Date();
        oneWeekAgo.setDate(oneWeekAgo.getDate() - 7);
        
        const recentShops = this.allShops.filter(shop => {
          if (!shop.businessRegistrationDate) return false;
          const shopDate = shop.businessRegistrationDate.toDate ? 
            shop.businessRegistrationDate.toDate() : new Date(shop.businessRegistrationDate);
          return shopDate >= oneWeekAgo && shop.shopStatus !== 'pending';
        });

        this.recentActivity = recentShops
          .sort((a, b) => {
            const dateA = a.businessRegistrationDate.toDate ? 
              a.businessRegistrationDate.toDate() : new Date(a.businessRegistrationDate);
            const dateB = b.businessRegistrationDate.toDate ? 
              b.businessRegistrationDate.toDate() : new Date(b.businessRegistrationDate);
            return dateB - dateA;
          })
          .slice(0, 5)
          .map(shop => ({
            id: shop.id,
            type: shop.shopStatus,
            message: `${shop.shopName} was ${shop.shopStatus}`, 
            timestamp: shop.businessRegistrationDate
          }));

      } catch (error) {
        console.error("❌ Error loading recent activity:", error);
      }
    },

    // 🔹 Approve a shop
    async approveShop(shop) {
      try {
        if (!this.canApproveShop(shop)) {
          alert('❌ Cannot approve shop. Required documents are missing.');
          return;
        }

        if (confirm(`Are you sure you want to APPROVE "${shop.shopName}"? This will allow them to start operating on KareBook.`)) {
          await updateDoc(doc(db, "owners", shop.id), {
            shopStatus: "approved",
            status: "active",
            verifiedAt: new Date(),
            'documents.verificationStatus': 'approved',
            'documents.verifiedAt': new Date()
          });
          
          this.addActivity(shop.id, 'approved', `Approved: ${shop.shopName}`);
          alert(`✅ Successfully approved: ${shop.shopName}`);
          await this.fetchAllShops();
        }
      } catch (error) {
        console.error("Error approving shop:", error);
        alert("❌ Error approving shop. Please try again.");
      }
    },

    // 🔹 Reject a shop
    async rejectShop(shop) {
      try {
        const reason = prompt(`Please provide a reason for rejecting "${shop.shopName}":`);
        if (reason !== null) {
          await updateDoc(doc(db, "owners", shop.id), {
            shopStatus: "rejected",
            status: "suspended",
            rejectionReason: reason,
            rejectedAt: new Date(),
            'documents.verificationStatus': 'rejected'
          });
          
          this.addActivity(shop.id, 'rejected', `Rejected: ${shop.shopName} - ${reason}`);
          alert(`❌ Successfully rejected: ${shop.shopName}`);
          await this.fetchAllShops();
        }
      } catch (error) {
        console.error("Error rejecting shop:", error);
        alert("❌ Error rejecting shop. Please try again.");
      }
    },

    // 🔹 Add activity to recent list
    addActivity(shopId, type, message) {
      this.recentActivity.unshift({
        id: shopId + Date.now(),
        type: type,
        message: message,
        timestamp: new Date()
      });
      
      // Keep only last 5 activities
      if (this.recentActivity.length > 5) {
        this.recentActivity = this.recentActivity.slice(0, 5);
      }
    },

    // 🔹 Date formatter
    formatDate(dateObj) {
      if (!dateObj) return "N/A";
      try {
        const date = dateObj.toDate ? dateObj.toDate() : new Date(dateObj);
        return date.toLocaleDateString("en-PH", {
          year: "numeric",
          month: "long",
          day: "numeric",
        });
      } catch {
        return "Invalid date";
      }
    },

    // 🔹 Calculate days ago
    getDaysAgo(dateObj) {
      if (!dateObj) return null;
      try {
        const date = dateObj.toDate ? dateObj.toDate() : new Date(dateObj);
        const now = new Date();
        const diffTime = Math.abs(now - date);
        const diffDays = Math.ceil(diffTime / (1000 * 60 * 60 * 24));
        
        if (diffDays === 1) return '1 day';
        if (diffDays < 7) return `${diffDays} days`;
        if (diffDays < 30) return `${Math.floor(diffDays / 7)} weeks`;
        return `${Math.floor(diffDays / 30)} months`;
      } catch {
        return null;
      }
    },

    // 🔹 Format time ago for activity
    formatTimeAgo(timestamp) {
      if (!timestamp) return 'Just now';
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
        if (diffDays < 7) return `${diffDays} days ago`;
        return this.formatDate(timestamp);
      } catch {
        return 'Recently';
      }
    },

    // 🔹 Get activity icon
    getActivityIcon(type) {
      switch (type) {
        case 'approved': return 'fas fa-check-circle';
        case 'rejected': return 'fas fa-times-circle';
        default: return 'fas fa-info-circle';
      }
    },

    // 🔹 Navigation
    goTo(routeName) {
      if (this.$route.name !== routeName) this.$router.push({ name: routeName });
    },
    
    isActive(routeName) {
      return this.$route.name === routeName;
    }
  },
  mounted() {
    this.fetchAllShops();
  },
};
</script>

<style scoped>
/* ===== GLOBAL ===== */
.admin-verification {
  background: linear-gradient(135deg, rgba(248, 246, 255, 0.95) 0%, rgba(240, 237, 255, 0.9) 100%);
  min-height: 100vh;
  font-family: "Inter", sans-serif;
  color: #222;
  display: flex;
  flex-direction: column;
  overflow-x: hidden;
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

.logout-btn {
  background: #fb0c0c;
  border: none;
  color: white;
  padding: 8px 16px;
  border-radius: 9999px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
}

.logout-btn:hover {
  background: #e05a5a;
  transform: translateY(-2px);
}

/* ===== MAIN ===== */
.main {
  flex: 1;
  max-width: 1900px;
  margin: 110px auto 100px;
  padding: 0 2rem;
  width: 100%;
  box-sizing: border-box;
}

.header-section {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2rem;
  flex-wrap: wrap;
  gap: 1rem;
}

.verifications h2 {
  font-size: 2rem;
  font-weight: 800;
  color: #624d8f;
  margin-bottom: 1rem;
  font-family: "Montserrat", sans-serif;
  margin-top: 20px;
}

.subtitle {
  font-size: 1.1rem;
  color: #8f6ca3;
  font-weight: 500;
  margin-top: -5px;
}


/* ===== STATS SUMMARY ===== */
.stats-summary {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1.5rem;
  margin-bottom: 2.5rem;
}

.stat-card {
  background: white;
  border-radius: 12px;
  padding: 1rem rem;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: -0.1rem;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  transition: transform 0.3s ease;
  text-align: center;
}

.stat-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 12px 25px rgba(0, 0, 0, 0.15);
}

.stat-icon {
  width: 60px;
  height: 60px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.5rem;
  flex-shrink: 0;
}

.stat-info {
  flex: 1;
  text-align: center;
  width: 100%;
}

.stat-info h3 {
  font-size: 2.5rem;
  font-weight: 800;
  margin: 0 0 0.5rem 0;
  color: #111827;
  line-height: 1;
}

.stat-info p {
  margin: 0;
  color: #6b7280;
  font-size: 0.9rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  margin-bottom: 30px;
  margin-top: 20px;
}

/* ===== PENDING SECTION ===== */
.pending-section {
  margin-bottom: 3rem;
}

.section-title {
  color: #111827;
  font-size: 1.4rem;
  margin-bottom: 1.5rem;
  font-weight: 600;
  padding-bottom: 0.5rem;
  border-bottom: 2px solid rgba(0, 0, 0, 0.1);
}

/* ===== SHOP CARD ===== */
.shop-card {
  background: rgba(255, 255, 255, 0.95);
  border-radius: 16px;
  padding: 1.5rem 2rem;
  margin-bottom: 1.5rem;
  box-shadow: 0 5px 18px rgba(0, 0, 0, 0.12);
  transition: all 0.3s ease;
  border: 1px solid rgba(255, 255, 255, 0.4);
}

.shop-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.15);
}

.shop-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 1.5rem;
  flex-wrap: wrap;
  gap: 1rem;
}

.shop-info {
  flex: 1;
  min-width: 400px;
}

.shop-info h3 {
  font-size: 1.4rem;
  margin-bottom: 0.75rem;
  color: #111827;
  font-weight: 700;
}

.shop-info .owner,
.shop-info .location,
.shop-info .contact,
.shop-info .submitted {
  color: #6b7280;
  font-size: 0.9rem;
  margin-bottom: 0.5rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.shop-status {
  text-align: right;
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 0.5rem;
  min-width: 150px;
}

.status.pending {
  background: #fef3c7;
  color: #92400e;
  padding: 0.5rem 1rem;
  border-radius: 20px;
  font-size: 0.8rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  border: 1px solid #fde68a;
}

.days-ago {
  color: #6b7280;
  font-size: 0.8rem;
  font-style: italic;
}

/* ===== ACTION BUTTONS ===== */
.actions {
  display: flex;
  gap: 0.75rem;
  flex-wrap: wrap;
  padding-top: 1rem;
  border-top: 2px solid #e5e7eb;
}

.approve-btn:disabled {
  background: #9ca3af !important;
  cursor: not-allowed !important;
  transform: none !important;
}

.approve-btn:disabled:hover {
  box-shadow: none !important;
  transform: none !important;
}

.approve-btn,
.reject-btn,
.view-btn {
  padding: 0.75rem 1.5rem;
  border-radius: 10px;
  border: none;
  font-size: 0.9rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  flex: 1;
  min-width: 140px;
  justify-content: center;
}

.approve-btn {
  background: linear-gradient(135deg, #22c55e, #16a34a);
  color: white;
}
.approve-btn:hover {
  background: linear-gradient(135deg, #16a34a, #15803d);
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(34, 197, 94, 0.3);
}

.reject-btn {
  background: linear-gradient(135deg, #ef4444, #dc2626);
  color: white;
}
.reject-btn:hover {
  background: linear-gradient(135deg, #dc2626, #b91c1c);
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(239, 68, 68, 0.3);
}

.view-btn {
  background: transparent;
  color: #2563eb;
  border: 2px solid #2563eb;
}
.view-btn:hover {
  background: #2563eb;
  color: white;
  transform: translateY(-2px);
}

/* ===== RECENT ACTIVITY ===== */
.recent-activity {
  background: rgba(255, 255, 255, 0.95);
  border-radius: 16px;
  padding: 1.5rem 2rem;
  margin-top: 2rem;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  transition: transform 0.3s ease;
  
}

.activity-list {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.activity-item {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1rem;
  border-radius: 12px;
  transition: all 0.3s ease;
}

.activity-item.approved {
  background: #f0fdf4;
  border-left: 4px solid #22c55e;
}

.activity-item.rejected {
  background: #fef2f2;
  border-left: 4px solid #ef4444;
}

.activity-icon {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1rem;
  flex-shrink: 0;
}

.activity-item.approved .activity-icon {
  background: #dcfce7;
  color: #16a34a;
}

.activity-item.rejected .activity-icon {
  background: #fee2e2;
  color: #dc2626;
}

.activity-content {
  flex: 1;
}

.activity-text {
  font-weight: 600;
  color: #374151;
  margin: 0 0 0.25rem 0;
}

.activity-time {
  color: #6b7280;
  font-size: 0.8rem;
}

/* ===== STATES ===== */
.loading-state {
  text-align: center;
  padding: 3rem;
  color: #111827;
}

.loading-state i {
  font-size: 2rem;
  margin-bottom: 1rem;
  color: #a855f7;
}

.empty-state {
  text-align: center;
  padding: 3rem;
  background: white;
  border-radius: 16px;
  color: #6b7280;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  transition: transform 0.3s ease;
}

.empty-state i {
  font-size: 3rem;
  margin-bottom: 1rem;
  color: #9ca3af;
}

.empty-state h3 {
  margin-bottom: 0.5rem;
  color: #4b5563;
  font-size: 1.5rem;
}

.empty-state p {
  color: #6b7280;
  font-size: 1rem;
}

.documents-section {
  background: #f8f9fa;
  border-radius: 12px;
  padding: 1.5rem;
  margin: 1.5rem 0;
  border: 1px solid #e9ecef;
}

.documents-section h4 {
  color: #333;
  margin-bottom: 1rem;
  font-size: 1.1rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.documents-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1.5rem;
  margin-bottom: 1.5rem;
}

.document-card {
  background: white;
  border-radius: 8px;
  padding: 1rem;
  border: 1px solid #e9ecef;
  transition: all 0.3s ease;
}

.document-card:hover {
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  transform: translateY(-2px);
}

.document-header {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  margin-bottom: 1rem;
}

.document-header h5 {
  margin: 0;
  color: #333;
  font-size: 1rem;
  flex: 1;
}

.document-header i {
  color: #624d8f;
  font-size: 1.2rem;
}

.document-status {
  padding: 0.25rem 0.75rem;
  border-radius: 20px;
  font-size: 0.8rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.status-uploaded {
  background: #e8f5e8;
  color: #2e7d32;
  border: 1px solid #c8e6c9;
}

.status-missing {
  background: #ffebee;
  color: #c62828;
  border: 1px solid #ffcdd2;
}

.document-preview {
  text-align: center;
}

.document-image {
  width: 100%;
  max-height: 200px;
  object-fit: contain;
  border-radius: 6px;
  border: 1px solid #ddd;
  cursor: pointer;
  transition: transform 0.3s ease;
  background: #f8f9fa;
  padding: 0.5rem;
}

.document-image:hover {
  transform: scale(1.02);
}

.view-document-btn {
  background: #624d8f;
  color: white;
  border: none;
  border-radius: 6px;
  padding: 0.5rem 1rem;
  margin-top: 0.75rem;
  font-size: 0.8rem;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  justify-content: center;
  width: 100%;
}

.view-document-btn:hover {
  background: #8f6ca3;
  transform: translateY(-1px);
}

.document-missing {
  text-align: center;
  padding: 2rem;
  color: #666;
  background: #f8f9fa;
  border-radius: 6px;
  border: 2px dashed #ddd;
}

.document-missing i {
  font-size: 2rem;
  margin-bottom: 0.5rem;
  color: #ffc107;
}

.document-missing p {
  margin: 0;
  font-size: 0.9rem;
}

.verification-status {
  background: white;
  padding: 1rem;
  border-radius: 8px;
  border: 1px solid #e9ecef;
}

.status-overview {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 0.5rem;
}

.status-label {
  font-weight: 600;
  color: #333;
}

.status-badge {
  padding: 0.5rem 1rem;
  border-radius: 20px;
  font-size: 0.8rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.status-complete {
  background: #e8f5e8;
  color: #2e7d32;
  border: 1px solid #c8e6c9;
}

.status-partial {
  background: #fff3e0;
  color: #ef6c00;
  border: 1px solid #ffcc80;
}

.status-missing {
  background: #ffebee;
  color: #c62828;
  border: 1px solid #ffcdd2;
}

.verification-notes {
  background: #e3f2fd;
  padding: 0.75rem;
  border-radius: 6px;
  border-left: 4px solid #2196f3;
  font-size: 0.9rem;
  color: #1565c0;
}

/* ===== IMAGE MODAL STYLES ===== */
.image-modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.8);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 2000;
  padding: 2rem;
}

.image-modal-content {
  background: white;
  border-radius: 12px;
  width: 100%;
  max-width: 90vw;
  max-height: 90vh;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.image-modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 1.5rem;
  border-bottom: 1px solid #e9ecef;
  background: #f8f9fa;
}

.image-modal-header h3 {
  margin: 0;
  color: #333;
  font-size: 1.2rem;
}

.modal-close {
  background: none;
  border: none;
  font-size: 1.5rem;
  cursor: pointer;
  color: #666;
  padding: 0;
  width: 32px;
  height: 32px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
}

.modal-close:hover {
  background: #e9ecef;
}

.image-modal-body {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem;
  overflow: auto;
}

.modal-image {
  max-width: 100%;
  max-height: 100%;
  object-fit: contain;
  border-radius: 8px;
}

.image-modal-footer {
  padding: 1rem 1.5rem;
  border-top: 1px solid #e9ecef;
  display: flex;
  gap: 1rem;
  justify-content: flex-end;
  background: #f8f9fa;
}

.download-btn, .close-btn {
  padding: 0.75rem 1.5rem;
  border-radius: 6px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  border: none;
}

.download-btn {
  background: #624d8f;
  color: white;
}

.download-btn:hover {
  background: #8f6ca3;
  transform: translateY(-1px);
}

.close-btn {
  background: #6c757d;
  color: white;
}

.close-btn:hover {
  background: #5a6268;
  transform: translateY(-1px);
}

/* ===== NEW ACTION BUTTONS ===== */
.request-btn {
  background: transparent;
  color: #ff9800;
  border: 2px solid #ff9800;
  padding: 0.75rem 1.5rem;
  border-radius: 10px;
  font-size: 0.9rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  flex: 1;
  min-width: 140px;
  justify-content: center;
}

.request-btn:hover {
  background: #ff9800;
  color: white;
  transform: translateY(-2px);
}

.document-large {
  text-align: center;
  padding: 2rem;
  color: #666;
  background: #f8f9fa;
  border-radius: 6px;
  border: 2px dashed #ff9800;
}

.document-large i {
  font-size: 2rem;
  margin-bottom: 0.5rem;
  color: #ff9800;
}

.document-large button {
  background: #ff9800;
  color: white;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 4px;
  cursor: pointer;
  margin-top: 0.5rem;
}

.document-large button:hover {
  background: #f57c00;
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
  padding: 1.2rem;
  font-size: 0.9rem;
  z-index: 999;
  border-top: 1px solid rgba(255, 255, 255, 0.1);
}

/* ===== RESPONSIVE ===== */
@media (max-width: 768px) {
  .main {
    padding: 0 1rem;
    margin: 100px auto 80px;
  }

   .documents-grid {
    grid-template-columns: 1fr;
    gap: 1rem;
  }
  
  .document-header {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.5rem;
  }
  
  .image-modal-content {
    max-width: 95vw;
    max-height: 95vh;
  }
  
  .image-modal-body {
    padding: 1rem;
  }
  
  .actions {
    flex-direction: column;
  }
  
  .actions button {
    width: 100%;
  }

  .nav-links {
    flex-wrap: wrap;
    gap: 0.4rem;
  }

  .shop-card {
    padding: 1.2rem;
  }

  .shop-header {
    flex-direction: column;
    align-items: flex-start;
  }

  .shop-status {
    text-align: left;
    align-items: flex-start;
    width: 100%;
  }

  .actions {
    flex-direction: column;
  }

  .actions button {
    width: 100%;
  }

  .stats-summary {
    grid-template-columns: 1fr 1fr;
    gap: 1rem;
  }

  .stat-card {
    padding: 1rem;
  }

  .stat-info h3 {
    font-size: 1.5rem;
  }
}

@media (max-width: 480px) {
  .stats-summary {
    grid-template-columns: 1fr;
  }

  .stat-card {
    flex-direction: column;
    text-align: center;
    gap: 0.75rem;
  }

  .stat-info {
    text-align: center;
  }
}
</style>