<template>
  <div class="admin-shops">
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

    <main class="main">
      <div v-if="loading" class="loading-state">
        <i class="fas fa-spinner fa-spin"></i>
        <p>Loading approved shops...</p>
      </div>

      <section v-else class="shop-management">
        <div class="header-section">
          <div>
            <h2>Approved Shop Management</h2>
            <p>Monitor all verified and approved shops</p>
          </div>
          <input
            type="text"
            v-model="search"
            placeholder="Search approved shops"
            class="search-bar"
          />
        </div>

        <!-- Stats Summary -->
        <div class="stats-summary">
          <div class="stat-card">
            <div class="stat-sidebar total-shops"></div>
            <div class="stat-content">
              <h3>{{ shops.length }}</h3>
              <p>APPROVED SHOPS</p>
            </div>
          </div>
          <div class="stat-card">
            <div class="stat-sidebar active-shops"></div>
            <div class="stat-content">
              <h3>{{ activeShopsCount }}</h3>
              <p>ACTIVE SHOPS</p>
            </div>
          </div>
          <div class="stat-card">
            <div class="stat-sidebar suspended-shops"></div>
            <div class="stat-content">
              <h3>{{ suspendedShopsCount }}</h3>
              <p>SUSPENDED SHOPS</p>
            </div>
          </div>
          <div class="stat-card">
            <div class="stat-sidebar total-machines"></div>
            <div class="stat-content">
              <h3>{{ totalMachinesCount }}</h3>
              <p>TOTAL MACHINES</p>
            </div>
          </div>
        </div>

        <!-- Empty State -->
        <div v-if="filteredShops.length === 0 && !loading" class="empty-state">
          <i class="fas fa-store"></i>
          <h3>No approved shops found</h3>
          <p>There are currently no approved shops in the system.</p>
        </div>

        <!-- SHOP CARDS -->
        <div
          class="shop-card"
          v-for="shop in filteredShops"
          :key="shop.id"
        >
          <div class="shop-header">
            <div class="shop-info">
              <h3>{{ shop.shopName }}</h3>
              <p class="location">Location: {{ formatAddress(shop.shopAddress) }}</p>
              <p class="owner">Owner: <span>{{ formatOwnerName(shop.ownerName) }}</span></p>
              <p class="contact">Contact Number: {{ formatPhoneNumber(shop.phoneNumber) }}</p>
              <p class="email">Email: {{ shop.email || 'No email' }}</p>
              <p class="joined">Joined: {{ formatDate(shop.createdAt) }}</p>
            </div>
            <div class="shop-status">
              <div class="rating-display">
                <span class="rating-value">{{ shop.rating || 'N/A' }}</span>
                <div class="stars">
                  <i v-for="star in 5" :key="star" 
                    class="fas fa-star" 
                    :class="{ 'filled': star <= Math.floor(shop.rating || 0), 'half-filled': !Number.isInteger(shop.rating) && star === Math.ceil(shop.rating || 0) }">
                  </i>
                </div>
                <span class="reviews-count">({{ shop.reviewsCount || 0 }} reviews)</span>
              </div>
              <span class="bookings">Total Bookings: {{ shop.totalBookings || 0 }}</span>
              <span class="machines-count">Machines: {{ shop.machinesCount || 0 }}</span>
              <span class="status" :class="shop.status?.toLowerCase() || 'active'">
                {{ formatStatus(shop.status) }}
              </span>
            </div>
          </div>

          <!-- Machines Preview -->
          <div class="machines" v-if="shop.machines && shop.machines.length > 0">
            <p><strong>Available Machines ({{ shop.machines.length }}):</strong></p>
            <div class="machines-list">
              <div 
                v-for="machine in shop.machines.slice(0, 3)" 
                :key="machine.id" 
                class="machine-item"
              >
                <div class="machine-info">
                  <strong>{{ machine.name || machine.machineName || 'Unnamed Machine' }}</strong>
                  <span class="machine-price">₱{{ formatPrice(machine.price) }}/day</span>
                  <span class="machine-status" :class="getMachineStatus(machine)">
                    {{ getMachineStatusText(machine) }}
                  </span>
                </div>
              </div>
              <div v-if="shop.machines.length > 3" class="more-machines">
                +{{ shop.machines.length - 3 }} more machines
              </div>
            </div>
          </div>

          <div class="actions">
            <button class="view-btn" @click="viewDetails(shop)">
              <i class="fas fa-eye"></i> View Details
            </button>
            <button 
              v-if="shop.status !== 'suspended'" 
              class="suspend-btn" 
              @click="suspendShop(shop)"
            >
              <i class="fas fa-pause"></i> Suspend
            </button>
            <button 
              v-else 
              class="activate-btn" 
              @click="activateShop(shop)"
            >
              <i class="fas fa-play"></i> Activate
            </button>
            <button class="machines-btn" @click="openMachinesModal(shop)">
              <i class="fas fa-microchip"></i> View Machines
            </button>
            <button class="reviews-btn" @click="openReviewsModal(shop)">
              <i class="fas fa-comments"></i> Reviews ({{ shop.reviewsCount || 0 }})
            </button>
          </div>
        </div>
      </section>
    </main>

    <!-- Machines Modal -->
    <div v-if="showMachinesModal" class="modal-overlay" @click="closeMachinesModal">
      <div class="modal-content" @click.stop>
        <div class="modal-header">
          <h3>{{ selectedShop?.shopName }} - All Machines</h3>
          <button class="close-btn" @click="closeMachinesModal">
            <i class="fas fa-times"></i>
          </button>
        </div>
        <div class="modal-body">
          <div v-if="selectedShop?.machines && selectedShop.machines.length > 0" class="machines-grid">
            <div 
              v-for="machine in selectedShop.machines" 
              :key="machine.id" 
              class="machine-card"
            >
              <div class="machine-image">
                <img 
                  :src="machine.image || machine.imageUrl || '/images/default-machine.jpg'" 
                  :alt="machine.name || machine.machineName"
                  @error="handleImageError"
                />
              </div>
              <div class="machine-details">
                <h4>{{ machine.name || machine.machineName || 'Unnamed Machine' }}</h4>
                <p class="machine-status-tag" :class="getMachineStatus(machine)">
                  {{ getMachineStatusText(machine) }}
                </p>
                <p class="machine-description">
                  {{ machine.description || 'High-quality videoke machine with excellent sound system.' }}
                </p>
                
                <div class="machine-features">
                  <div class="feature">
                    <i class="fas fa-music"></i>
                    <span>{{ machine.songCount || '50,000' }} Songs</span>
                  </div>
                  <div class="feature">
                    <i class="fas fa-microphone"></i>
                    <span>{{ machine.microphoneCount || '2' }} Wireless Mics</span>
                  </div>
                  <div class="feature">
                    <i class="fas fa-wave-square"></i>
                    <span>Echo Effect</span>
                  </div>
                  <div class="feature">
                    <i class="fas fa-tv"></i>
                    <span>LED Display</span>
                  </div>
                </div>

                <div class="machine-rating">
                  <div class="stars">
                    <i v-for="star in 5" :key="star"
                      class="fas fa-star"
                      :class="{ 'filled': star <= Math.floor(machine.rating || 0) }">
                    </i>
                  </div>
                  <span class="rating-text">
                    {{ machine.rating || '0.0' }} ({{ machine.reviewCount || 0 }} reviews)
                  </span>
                </div>

                <div class="machine-footer">
                  <div class="price-section">
                    <span class="daily-rate">Daily Rate</span>
                    <span class="machine-price">₱{{ formatPrice(machine.price) }}</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
          <div v-else class="no-machines">
            <i class="fas fa-microchip"></i>
            <h4>No machines available</h4>
            <p>This shop doesn't have any machines listed yet.</p>
          </div>
        </div>
      </div>
    </div>

    <!-- Reviews Modal -->
    <div v-if="showReviewsModal" class="modal-overlay" @click="closeReviewsModal">
      <div class="modal-content reviews-modal" @click.stop>
        <div class="modal-header">
          <h3>{{ selectedShop?.shopName }} - Customer Reviews</h3>
          <button class="close-btn" @click="closeReviewsModal">
            <i class="fas fa-times"></i>
          </button>
        </div>
        <div class="modal-body">
          <div class="reviews-stats">
            <div class="overall-rating">
              <div class="rating-circle">
                <span class="rating-number">{{ selectedShop?.rating || '0.0' }}</span>
                <div class="stars">
                  <i v-for="star in 5" :key="star" 
                    class="fas fa-star" 
                    :class="{ 'filled': star <= Math.floor(selectedShop?.rating || 0) }">
                  </i>
                </div>
              </div>
              <div class="rating-info">
                <h4>Overall Rating</h4>
                <p>Based on {{ selectedShop?.reviewsCount || 0 }} reviews</p>
              </div>
            </div>
          </div>

          <div class="reviews-list">
            <div 
              v-for="review in selectedShopReviews" 
              :key="review.id" 
              class="review-item"
            >
              <div class="review-header">
                <div class="user-info">
                  <h4>{{ review.userName }}</h4>
                  <p class="user-email">{{ review.userEmail }}</p>
                </div>
                <div class="review-rating">
                  <div class="stars">
                    <i v-for="star in 5" :key="star" 
                      class="fas fa-star" 
                      :class="{ 'filled': star <= review.rating }">
                    </i>
                  </div>
                  <span class="rating-value">{{ review.rating }}/5</span>
                </div>
              </div>
              
              <div class="review-content">
                <p class="review-comments">{{ review.comments }}</p>
                <div class="review-meta">
                  <span class="machine-name">Machine: {{ review.machineName }}</span>
                  <span class="review-date">{{ formatDate(review.createdAt) }}</span>
                  <span class="booking-id" v-if="review.bookingID">Booking: {{ review.bookingID }}</span>
                </div>
              </div>
            </div>

            <div v-if="selectedShopReviews.length === 0" class="no-reviews">
              <i class="fas fa-comments"></i>
              <h4>No reviews yet</h4>
              <p>This shop doesn't have any customer reviews yet.</p>
            </div>
          </div>
        </div>
      </div>
    </div>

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
  doc,
  updateDoc,
  query,
  where
} from "firebase/firestore";
import { getAuth, onAuthStateChanged, signOut } from "firebase/auth";

export default {
  name: "AdminShops",
  data() {
    return {
      loading: true,
      search: "",
      shops: [],
      stats: {
        totalShops: 0,
        activeShops: 0,
        suspendedShops: 0,
        totalMachines: 0
      },
      showMachinesModal: false,
      showReviewsModal: false,
      selectedShop: null,
      selectedShopReviews: []
    };
  },
  computed: {
    filteredShops() {
      return this.shops.filter(shop =>
        shop.shopName?.toLowerCase().includes(this.search.toLowerCase()) ||
        shop.ownerName?.toLowerCase().includes(this.search.toLowerCase()) ||
        shop.shopAddress?.toLowerCase().includes(this.search.toLowerCase()) ||
        shop.email?.toLowerCase().includes(this.search.toLowerCase())
      );
    },
    activeShopsCount() {
      return this.shops.filter(shop => shop.status === 'active').length;
    },
    suspendedShopsCount() {
      return this.shops.filter(shop => shop.status === 'suspended').length;
    },
    totalMachinesCount() {
      return this.shops.reduce((total, shop) => total + (shop.machinesCount || 0), 0);
    }
  },
  methods: {
    async loadShops() {
      try {
        console.log("🔄 Loading APPROVED shops from Firebase...");
        this.loading = true;

        // 🔥 BAGO: Query para sa APPROVED shops lang gamit ang shopStatus field
        const ownersQuery = query(
          collection(db, "owners"),
          where("shopStatus", "==", "approved") // 🎯 ITO ANG IMPORTANTE - APPROVED LANG
        );
        
        const ownersSnapshot = await getDocs(ownersQuery);
        console.log("📊 Approved shops found:", ownersSnapshot.size);
        
        const shopsData = [];
        
        for (const ownerDoc of ownersSnapshot.docs) {
          const ownerData = ownerDoc.data();
          console.log("✅ APPROVED Shop:", ownerData.shopName, "- Status:", ownerData.shopStatus);
          
          // Double check na approved talaga
          if (ownerData.shopStatus !== 'approved') {
            console.log("⏭️ Skipping non-approved shop:", ownerData.shopName);
            continue;
          }
          
          // Load machines for this shop
          const machinesQuery = query(
            collection(db, "videokeMachines"),
            where("ownerUID", "==", ownerDoc.id)
          );
          const machinesSnapshot = await getDocs(machinesQuery);
          const machines = machinesSnapshot.docs.map(doc => ({
            id: doc.id,
            ...doc.data()
          }));

          console.log("🛠️ Machines loaded for approved shop:", ownerData.shopName, machines.length);

          // Load bookings for this shop to calculate total bookings
          const bookingsQuery = query(
            collection(db, "bookings"),
            where("ownerUID", "==", ownerDoc.id)
          );
          const bookingsSnapshot = await getDocs(bookingsQuery);
          const totalBookings = bookingsSnapshot.size;

          // Load reviews from FEEDBACKS collection and calculate rating
          const reviewsQuery = query(
            collection(db, "feedbacks"),
            where("ownerUID", "==", ownerDoc.id)
          );
          const reviewsSnapshot = await getDocs(reviewsQuery);
          const reviews = reviewsSnapshot.docs.map(doc => ({
            id: doc.id,
            ...doc.data()
          }));
          const reviewsCount = reviews.length;
          
          // Calculate average rating
          let averageRating = 0;
          if (reviewsCount > 0) {
            const totalRating = reviews.reduce((sum, review) => sum + (review.rating || 0), 0);
            averageRating = Math.round((totalRating / reviewsCount) * 10) / 10;
          }

          // Get owner name from firstName and lastName
          const ownerName = ownerData.firstName && ownerData.lastName 
            ? `${ownerData.firstName} ${ownerData.lastName}`
            : ownerData.ownerName || 'Owner name not set';

          const shop = {
            id: ownerDoc.id,
            shopName: ownerData.shopName || 'Unnamed Shop',
            ownerName: ownerName,
            shopAddress: ownerData.shopAddress || ownerData.address,
            phoneNumber: ownerData.phone || ownerData.phoneNumber || 'Not provided',
            email: ownerData.email,
            status: ownerData.status || 'active', // Shop operation status (active/suspended)
            shopStatus: ownerData.shopStatus, // Approval status (approved/pending)
            rating: averageRating,
            reviewsCount: reviewsCount,
            totalBookings: totalBookings,
            machinesCount: machines.length,
            machines: machines,
            latitude: ownerData.latitude,
            longitude: ownerData.longitude,
            createdAt: ownerData.createdAt,
            isVerified: ownerData.isVerified || false,
            reviews: reviews
          };

          shopsData.push(shop);
        }

        this.shops = shopsData.sort((a, b) => b.totalBookings - a.totalBookings);
        
        console.log("✅ APPROVED Shops loaded:", this.shops.length);
        console.log("📋 All APPROVED shops:", this.shops);
        
        // Update stats
        this.updateStats();
        
        this.loading = false;

      } catch (error) {
        console.error("❌ Error loading approved shops:", error);
        this.loading = false;
        
        // Fallback: Try to load all shops and filter manually
        if (error.message.includes('index') || error.code === 'failed-precondition') {
          console.log("🔄 Falling back to manual filtering...");
          await this.loadAllShopsAndFilter();
        }
      }
    },

    // Fallback method kung may index error
    async loadAllShopsAndFilter() {
      try {
        const ownersSnapshot = await getDocs(collection(db, "owners"));
        const shopsData = [];
        
        for (const ownerDoc of ownersSnapshot.docs) {
          const ownerData = ownerDoc.data();
          
          // MANUAL FILTERING: Tanging approved shops lang
          if (ownerData.shopStatus !== 'approved') {
            continue;
          }
          
          // ... rest of the shop loading logic same as above
          const machinesQuery = query(
            collection(db, "videokeMachines"),
            where("ownerUID", "==", ownerDoc.id)
          );
          const machinesSnapshot = await getDocs(machinesQuery);
          const machines = machinesSnapshot.docs.map(doc => ({
            id: doc.id,
            ...doc.data()
          }));

          const bookingsQuery = query(
            collection(db, "bookings"),
            where("ownerUID", "==", ownerDoc.id)
          );
          const bookingsSnapshot = await getDocs(bookingsQuery);
          const totalBookings = bookingsSnapshot.size;

          const reviewsQuery = query(
            collection(db, "feedbacks"),
            where("ownerUID", "==", ownerDoc.id)
          );
          const reviewsSnapshot = await getDocs(reviewsQuery);
          const reviews = reviewsSnapshot.docs.map(doc => ({
            id: doc.id,
            ...doc.data()
          }));
          const reviewsCount = reviews.length;
          
          let averageRating = 0;
          if (reviewsCount > 0) {
            const totalRating = reviews.reduce((sum, review) => sum + (review.rating || 0), 0);
            averageRating = Math.round((totalRating / reviewsCount) * 10) / 10;
          }

          const ownerName = ownerData.firstName && ownerData.lastName 
            ? `${ownerData.firstName} ${ownerData.lastName}`
            : ownerData.ownerName || 'Owner name not set';

          const shop = {
            id: ownerDoc.id,
            shopName: ownerData.shopName || 'Unnamed Shop',
            ownerName: ownerName,
            shopAddress: ownerData.shopAddress || ownerData.address,
            phoneNumber: ownerData.phone || ownerData.phoneNumber || 'Not provided',
            email: ownerData.email,
            status: ownerData.status || 'active',
            shopStatus: ownerData.shopStatus,
            rating: averageRating,
            reviewsCount: reviewsCount,
            totalBookings: totalBookings,
            machinesCount: machines.length,
            machines: machines,
            latitude: ownerData.latitude,
            longitude: ownerData.longitude,
            createdAt: ownerData.createdAt,
            isVerified: ownerData.isVerified || false,
            reviews: reviews
          };

          shopsData.push(shop);
        }

        this.shops = shopsData.sort((a, b) => b.totalBookings - a.totalBookings);
        console.log("✅ APPROVED Shops loaded (manual filter):", this.shops.length);
        this.updateStats();
        
      } catch (fallbackError) {
        console.error("❌ Error in fallback loading:", fallbackError);
      }
    },

    async openReviewsModal(shop) {
      try {
        this.selectedShop = shop;
        
        if (shop.reviews && shop.reviews.length > 0) {
          this.selectedShopReviews = shop.reviews;
        } else {
          const reviewsQuery = query(
            collection(db, "feedbacks"),
            where("ownerUID", "==", shop.id)
          );
          const reviewsSnapshot = await getDocs(reviewsQuery);
          this.selectedShopReviews = reviewsSnapshot.docs.map(doc => ({
            id: doc.id,
            ...doc.data()
          }));
        }

        this.selectedShopReviews.sort((a, b) => {
          const dateA = a.createdAt?.toDate?.() || new Date(a.createdAt);
          const dateB = b.createdAt?.toDate?.() || new Date(b.createdAt);
          return dateB - dateA;
        });

        this.showReviewsModal = true;
      } catch (error) {
        console.error("Error loading reviews:", error);
        alert("Error loading reviews. Please try again.");
      }
    },

    closeReviewsModal() {
      this.showReviewsModal = false;
      this.selectedShop = null;
      this.selectedShopReviews = [];
    },

    updateStats() {
      this.stats = {
        totalShops: this.shops.length,
        activeShops: this.activeShopsCount,
        suspendedShops: this.suspendedShopsCount,
        totalMachines: this.totalMachinesCount
      };
      
      console.log("📊 APPROVED Shops Stats:", this.stats);
    },

    async suspendShop(shop) {
      try {
        if (confirm(`Are you sure you want to suspend ${shop.shopName}? This will prevent them from receiving new bookings.`)) {
          const shopRef = doc(db, "owners", shop.id);
          await updateDoc(shopRef, {
            status: "suspended",
            suspendedAt: new Date()
          });

          shop.status = "suspended";
          this.updateStats();
          
          alert(`✅ ${shop.shopName} has been suspended.`);
        }
      } catch (error) {
        console.error("❌ Error suspending shop:", error);
        alert("Error suspending shop. Please try again.");
      }
    },

    async activateShop(shop) {
      try {
        if (confirm(`Are you sure you want to activate ${shop.shopName}?`)) {
          const shopRef = doc(db, "owners", shop.id);
          await updateDoc(shopRef, {
            status: "active",
            activatedAt: new Date()
          });

          shop.status = "active";
          this.updateStats();
          
          alert(`✅ ${shop.shopName} has been activated.`);
        }
      } catch (error) {
        console.error("❌ Error activating shop:", error);
        alert("Error activating shop. Please try again.");
      }
    },

    viewDetails(shop) {
      console.log("Viewing shop details:", shop);
      alert(`Shop Details:\n\nName: ${shop.shopName}\nOwner: ${shop.ownerName}\nAddress: ${shop.shopAddress}\nEmail: ${shop.email}\nPhone: ${shop.phoneNumber}\nMachines: ${shop.machinesCount}\nBookings: ${shop.totalBookings}\nRating: ${shop.rating} ⭐ (${shop.reviewsCount} reviews)\nStatus: ${shop.status}\nApproval: ${shop.shopStatus}`);
    },

    openMachinesModal(shop) {
      this.selectedShop = shop;
      this.showMachinesModal = true;
    },

    closeMachinesModal() {
      this.showMachinesModal = false;
      this.selectedShop = null;
    },

    handleImageError(event) {
      event.target.src = '/images/default-machine.jpg';
    },

    // Formatting helper methods
    formatAddress(address) {
      if (!address) return 'Address not provided';
      return address.length > 50 ? address.substring(0, 50) + '...' : address;
    },

    formatOwnerName(ownerName) {
      if (!ownerName || ownerName === 'Owner name not set') {
        return 'Owner name not set';
      }
      return ownerName;
    },

    formatPhoneNumber(phone) {
      if (!phone || phone === 'Not provided') {
        return 'Phone not provided';
      }
      return phone;
    },

    formatPrice(price) {
      if (!price) return '0';
      return typeof price === 'number' ? price.toFixed(2) : price;
    },

    formatDate(date) {
      if (!date) return 'Unknown date';
      try {
        if (date.toDate) {
          return date.toDate().toLocaleDateString('en-US', {
            year: 'numeric',
            month: 'short',
            day: 'numeric',
            hour: '2-digit',
            minute: '2-digit'
          });
        }
        return new Date(date).toLocaleDateString('en-US', {
          year: 'numeric',
          month: 'short',
          day: 'numeric',
          hour: '2-digit',
          minute: '2-digit'
        });
      } catch (error) {
        return 'Invalid date';
      }
    },

    formatStatus(status) {
      if (!status) return 'Active';
      return status.charAt(0).toUpperCase() + status.slice(1);
    },

    getMachineStatus(machine) {
      return machine.status ? machine.status.toLowerCase() : 'available';
    },

    getMachineStatusText(machine) {
      if (!machine.status) return 'Available';
      return machine.status.charAt(0).toUpperCase() + machine.status.slice(1);
    },

    goTo(routeName) {
      if (this.$route.name !== routeName) this.$router.push({ name: routeName });
    },

    isActive(routeName) {
      return this.$route.name === routeName;
    },

    logout() {
      const auth = getAuth();
      signOut(auth).then(() => {
        localStorage.clear();
        this.$router.push("/");
      });
    }
  },

  async mounted() {
    const auth = getAuth();
    
    onAuthStateChanged(auth, async (user) => {
      if (user) {
        await this.loadShops();
      } else {
        this.$router.push("/");
      }
    });
  }
};
</script>

<style scoped>
/* ===== LAYOUT ===== */
.admin-shops {
  background: linear-gradient(135deg, rgba(248, 246, 255, 0.95) 0%, rgba(240, 237, 255, 0.9) 100%);
  min-height: 100vh;
  font-family: "Inter", sans-serif;
  color: #222;
  display: flex;
  flex-direction: column;
}

.header {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  background: rgba(98, 77, 143, 0.95);
  backdrop-filter: blur(10px);
  padding: 0.8rem 2.5rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
  z-index: 1000;
  box-shadow: 0 2px 20px rgba(98, 77, 143, 0.2);
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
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

.main {
  flex: 1;
  max-width: 1900px;
  margin: 100px auto 80px;
  padding: 0 2rem;
  width: 100%;
}

.loading-state {
  text-align: center;
  padding: 3rem;
  color: #6b7280;
}

.loading-state i {
  font-size: 2rem;
  margin-bottom: 1rem;
  color: #a855f7;
}

.stats-summary {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 1.5rem;
  margin-bottom: 2rem;
}

.stat-card {
  background: white;
  border-radius: 12px;
  padding: 2rem 1.5rem;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  transition: all 0.3s ease;
  border: 1px solid #e5e7eb;
  position: relative;
  overflow: hidden;
  min-height: 120px;
  display: flex;
  align-items: center;
}

.stat-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.15);
}

.stat-sidebar {
  position: absolute;
  left: 0;
  top: 0;
  bottom: 0;
  width: 8px;
}



.stat-content {
  text-align: center;
  width: 100%;
  margin-left: 8px;
}

.stat-content h3 {
  font-size: 2.5rem;
  font-weight: 800;
  margin: 0 0 0.5rem 0;
  color: #111827;
  line-height: 1;
}

.stat-content p {
  margin: 0;
  color: #6b7280;
  font-size: 0.9rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

/* Empty State */
.empty-state {
  text-align: center;
  padding: 3rem;
  background: white;
  border-radius: 16px;
  color: #6b7280;
  margin-top: 2rem;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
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

.shop-management h2 {
  font-size: 2rem;
  font-weight: 800;
  color: #624d8f;
  margin-bottom: 1rem;
  font-family: "Montserrat", sans-serif;
  margin-top: 20px;
}

.shop-management > .header-section > div > p {
  font-size: 1.1rem;
  color: #8f6ca3;
  font-weight: 500;
  margin-top: -5px;
}

.header-section {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2rem;
  flex-wrap: wrap;
  gap: 1rem;
}

.search-bar {
  background: #fff;
  border: 2px solid #e5e7eb;
  border-radius: 12px;
  padding: 0.75rem 1rem;
  width: 300px;
  outline: none;
  font-size: 1rem;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  transition: all 0.3s ease;
}

.search-bar:focus {
  border-color: #a855f7;
  box-shadow: 0 0 0 3px rgba(168, 85, 247, 0.2);
  transform: translateY(-1px);
}

/* ===== SHOP CARD ===== */
.shop-card {
  background: #fff;
  border-radius: 16px;
  padding: 1.5rem;
  margin-bottom: 1.5rem;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  transition: all 0.3s ease;
  border: 1px solid #f3f4f6;
}

.shop-card:hover {
  transform: translateY(-3px);
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.15);
}

.shop-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 1rem;
  flex-wrap: wrap;
  gap: 1rem;
}

.shop-info {
  flex: 1;
  min-width: 300px;
}

.shop-info h3 {
  font-size: 1.4rem;
  margin-bottom: 0.75rem;
  color: #111827;
  font-weight: 700;
}

.shop-info .location {
  color: #6b7280;
  font-size: 1rem;
  margin-bottom: 0.5rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.shop-info .owner {
  color: #555;
  font-size: 0.95rem;
  margin-bottom: 0.5rem;
}

.shop-info .owner span {
  color: #6d28d9;
  font-weight: 600;
}

.shop-info .contact,
.shop-info .email,
.shop-info .joined {
  color: #6b7280;
  font-size: 0.9rem;
  margin-bottom: 0.25rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.shop-status {
  text-align: right;
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 0.75rem;
  min-width: 220px;
}

.rating-display {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 0.5rem;
  padding: 0.75rem;
  background: #f8fafc;
  border-radius: 12px;
  border-left: 4px solid #f59e0b;
}

.rating-value {
  font-size: 1.3rem;
  font-weight: 800;
  color: #f59e0b;
}

.stars {
  display: flex;
  gap: 3px;
}

.stars .fas.fa-star {
  color: #d1d5db;
  font-size: 0.9rem;
}

.stars .fas.fa-star.filled {
  color: #f59e0b;
}

.stars .fas.fa-star.half-filled {
  background: linear-gradient(90deg, #f59e0b 50%, #d1d5db 50%);
  background-clip: text;
  -webkit-text-fill-color: transparent;
}

.reviews-count {
  font-size: 0.8rem;
  color: #6b7280;
  font-weight: 500;
}

.bookings, .machines-count {
  color: #6b7280;
  font-size: 0.9rem;
  font-weight: 500;
  padding: 0.4rem 0.8rem;
  background: #f3f4f6;
  border-radius: 8px;
}

.status {
  background: #e5e7eb;
  color: #111827;
  padding: 0.5rem 1rem;
  border-radius: 20px;
  font-size: 0.8rem;
  font-weight: 700;
  text-transform: capitalize;
  letter-spacing: 0.5px;
}

.status.active {
  background: #dcfce7;
  color: #166534;
  border: 1px solid #bbf7d0;
}

.status.suspended {
  background: #fee2e2;
  color: #dc2626;
  border: 1px solid #fecaca;
}

/* Machines Section */
.machines {
  margin-top: 1rem;
  padding-top: 1rem;
  border-top: 2px solid #e5e7eb;
}

.machines p {
  font-weight: 700;
  color: #374151;
  margin-bottom: 1rem;
  font-size: 1.1rem;
}

.machines-list {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.machine-item {
  background: #f8fafc;
  padding: 1rem;
  border-radius: 12px;
  border-left: 4px solid #a855f7;
  transition: all 0.3s ease;
}

.machine-item:hover {
  background: #f1f5f9;
  transform: translateX(5px);
}

.machine-info {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 0.75rem;
}

.machine-info strong {
  color: #111827;
  flex: 1;
  min-width: 150px;
  font-size: 1rem;
}

.machine-price {
  color: #059669;
  font-weight: 700;
  font-size: 1rem;
  background: #dcfce7;
  padding: 0.3rem 0.6rem;
  border-radius: 6px;
}

.machine-status {
  padding: 0.3rem 0.8rem;
  border-radius: 12px;
  font-size: 0.8rem;
  font-weight: 700;
  text-transform: capitalize;
  min-width: 100px;
  text-align: center;
}

.machine-status.available {
  background: #dcfce7;
  color: #166534;
  border: 1px solid #bbf7d0;
}

.machine-status.unavailable {
  background: #b4a7a7;
  color: #6b7280;
  border: 1px solid #cbbfbf;
}

.machine-status.reserved {
  background: #f59e0b;
  color: #92400e;
  border: 1px solid #fde68a;
}

.machine-status.rented {
  background: #dbeafe;
  color: #f43f5e;
  border: 1px solid #fc6c56;
}

.machine-status.maintenance {
  background: #f3f4f6;
  color: #6b7280;
  border: 1px solid #e5e7eb;
}

.more-machines {
  text-align: center;
  color: #6b7280;
  font-size: 0.9rem;
  font-style: italic;
  padding: 0.75rem;
  background: #f3f4f6;
  border-radius: 8px;
  border: 1px dashed #d1d5db;
}

/* Actions */
.actions {
  margin-top: 1.5rem;
  display: flex;
  gap: 0.75rem;
  flex-wrap: wrap;
  padding-top: 1rem;
  border-top: 1px solid #e5e7eb;
}

.view-btn, .suspend-btn, .activate-btn, .machines-btn, .reviews-btn {
  border: none;
  padding: 0.75rem 1.25rem;
  border-radius: 10px;
  cursor: pointer;
  font-size: 0.9rem;
  font-weight: 600;
  transition: all 0.3s;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  flex: 1;
  min-width: 140px;
  justify-content: center;
}

.view-btn {
  background: linear-gradient(135deg, #6d28d9, #8b5cf6);
  color: white;
}

.view-btn:hover {
  background: linear-gradient(135deg, #5b21b6, #7c3aed);
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(107, 33, 182, 0.3);
}

.suspend-btn {
  background: linear-gradient(135deg, #e11d48, #f43f5e);
  color: white;
}

.suspend-btn:hover {
  background: linear-gradient(135deg, #be123c, #e11d48);
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(190, 18, 60, 0.3);
}

.activate-btn {
  background: linear-gradient(135deg, #059669, #10b981);
  color: white;
}

.activate-btn:hover {
  background: linear-gradient(135deg, #047857, #059669);
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(5, 150, 105, 0.3);
}

.machines-btn {
  background: #ff6ec7;
  color: white;
}

.machines-btn:hover {
  background: #c9539c;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(109, 40, 217, 0.3);
}

.reviews-btn {
  background: linear-gradient(135deg, #f59e0b, #fbbf24);
  color: white;
}

.reviews-btn:hover {
  background: linear-gradient(135deg, #d97706, #f59e0b);
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(217, 119, 6, 0.3);
}

/* ===== MACHINES MODAL ===== */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.7);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 2000;
  padding: 2rem;
}

.modal-content {
  background: white;
  border-radius: 20px;
  width: 90%;
  max-width: 1000px;
  max-height: 80vh;
  overflow-y: auto;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
  animation: modalSlideIn 0.3s ease-out;
}

@keyframes modalSlideIn {
  from {
    opacity: 0;
    transform: translateY(-50px) scale(0.9);
  }
  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.5rem 2rem;
  border-bottom: 2px solid #e5e7eb;
  background: linear-gradient(135deg, #f8fafc, #f1f5f9);
  border-radius: 20px 20px 0 0;
}

.modal-header h3 {
  margin: 0;
  color: #111827;
  font-size: 1.4rem;
  font-weight: 700;
}

.close-btn {
  background: transparent;
  border: none;
  color: #6b7280;
  width: 40px;
  height: 40px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all 0.3s;
  font-size: 1.2rem;
}

.close-btn:hover {
  color: #374151;
  background: #f3f4f6;
  transform: rotate(90deg);
}

.modal-body {
  padding: 2rem;
}

.machines-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 1.5rem;
}

.machine-card {
  background: white;
  border-radius: 16px;
  overflow: hidden;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.08);
  transition: all 0.3s ease;
  border: 2px solid #f0f0f0;
  display: flex;
  flex-direction: column;
  height: 100%;
}

.machine-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.15);
  border-color: #a855f7;
}

.machine-image {
  height: 140px;
  overflow: hidden;
  background: linear-gradient(135deg, #f3f4f6, #e5e7eb);
}

.machine-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.3s ease;
}

.machine-card:hover .machine-image img {
  transform: scale(1.05);
}

.machine-details {
  padding: 1.25rem;
  flex: 1;
  display: flex;
  flex-direction: column;
}

.machine-details h4 {
  margin: 0 0 0.5rem 0;
  color: #111827;
  font-size: 1.1rem;
  font-weight: 700;
  line-height: 1.3;
}

.machine-status-tag {
  padding: 0.3rem 0.8rem;
  border-radius: 20px;
  font-size: 0.75rem;
  font-weight: 700;
  text-transform: capitalize;
  display: inline-block;
  margin-bottom: 0.75rem;
  width: fit-content;
}

.machine-status-tag.available {
  background: #dcfce7;
  color: #166534;
  border: 1px solid #bbf7d0;
}

.machine-status-tag.unavailable {
  background: #fee2e2;
  color: #dc2626;
  border: 1px solid #fecaca;
}

.machine-description {
  color: #6b7280;
  margin-bottom: 1rem;
  line-height: 1.4;
  font-size: 0.85rem;
  flex: 1;
}

.machine-features {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0.75rem;
  margin-bottom: 1rem;
}

.feature {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  color: #4b5563;
  font-size: 0.8rem;
}

.feature i {
  color: #a855f7;
  width: 14px;
  font-size: 0.9rem;
}

.machine-rating {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin-bottom: 1rem;
  padding: 0.75rem;
  background: #f8fafc;
  border-radius: 10px;
}

.stars {
  display: flex;
  gap: 2px;
}

.stars .fas.fa-star {
  color: #d1d5db;
  font-size: 0.8rem;
}

.stars .fas.fa-star.filled {
  color: #f59e0b;
}

.rating-text {
  color: #6b7280;
  font-size: 0.8rem;
}

.machine-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
  margin-top: auto;
}

.price-section {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 0.2rem;
}

.daily-rate {
  font-size: 0.75rem;
  color: #6b7280;
}

.machine-price {
  font-size: 1.2rem;
  font-weight: 800;
  color: #059669;
}

.no-machines {
  text-align: center;
  padding: 3rem;
  color: #6b7280;
}

.no-machines i {
  font-size: 3rem;
  margin-bottom: 1rem;
  color: #9ca3af;
}

.no-machines h4 {
  margin-bottom: 0.5rem;
  color: #4b5563;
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

.reviews-modal {
  max-width: 800px;
}

.reviews-stats {
  display: flex;
  justify-content: center;
  margin-bottom: 2rem;
  padding: 1.5rem;
  background: linear-gradient(135deg, #f8fafc, #f1f5f9);
  border-radius: 12px;
}

.overall-rating {
  display: flex;
  align-items: center;
  gap: 1.5rem;
}

.rating-circle {
  text-align: center;
  padding: 1.5rem;
  background: white;
  border-radius: 50%;
  width: 120px;
  height: 120px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  border: 3px solid #f59e0b;
}

.rating-number {
  font-size: 2rem;
  font-weight: 800;
  color: #f59e0b;
  line-height: 1;
}

.rating-info h4 {
  margin: 0 0 0.5rem 0;
  color: #111827;
  font-size: 1.3rem;
}

.rating-info p {
  margin: 0;
  color: #6b7280;
  font-size: 1rem;
}

.reviews-list {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
  max-height: 400px;
  overflow-y: auto;
  padding-right: 0.5rem;
}

.review-item {
  background: #f8fafc;
  border-radius: 12px;
  padding: 1.5rem;
  border-left: 4px solid #a855f7;
  transition: all 0.3s ease;
}

.review-item:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.review-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 1rem;
}

.user-info h4 {
  margin: 0 0 0.25rem 0;
  color: #111827;
  font-size: 1.1rem;
  font-weight: 600;
}

.user-email {
  margin: 0;
  color: #6b7280;
  font-size: 0.9rem;
}

.review-rating {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 0.5rem;
}

.review-rating .stars {
  display: flex;
  gap: 2px;
}

.review-rating .stars .fas.fa-star {
  color: #d1d5db;
  font-size: 0.9rem;
}

.review-rating .stars .fas.fa-star.filled {
  color: #f59e0b;
}

.review-rating .rating-value {
  font-weight: 600;
  color: #374151;
  font-size: 0.9rem;
}

.review-content {
  margin-top: 1rem;
}

.review-comments {
  margin: 0 0 1rem 0;
  color: #374151;
  line-height: 1.5;
  font-size: 1rem;
  font-style: italic;
  background: white;
  padding: 1rem;
  border-radius: 8px;
  border-left: 3px solid #e5e7eb;
}

.review-meta {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 0.85rem;
  color: #6b7280;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.machine-name {
  font-weight: 500;
  color: #7c3aed;
}

.review-date {
  font-style: italic;
}

.booking-id {
  background: #e5e7eb;
  padding: 0.2rem 0.5rem;
  border-radius: 6px;
  font-family: monospace;
  font-size: 0.8rem;
}

.no-reviews {
  text-align: center;
  padding: 3rem;
  color: #6b7280;
}

.no-reviews i {
  font-size: 3rem;
  margin-bottom: 1rem;
  color: #d1d5db;
}

.no-reviews h4 {
  margin-bottom: 0.5rem;
  color: #4b5563;
}

.no-reviews p {
  color: #6b7280;
  font-size: 1rem;
}

/* Responsive Design */
@media (max-width: 768px) {
  .header-section {
    flex-direction: column;
    align-items: flex-start;
  }
  
  .search-bar {
    width: 100%;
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
  
  .rating-display {
    align-items: flex-start;
  }
  
  .machine-info {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.5rem;
  }
  
  .actions {
    flex-direction: column;
  }
  
  .actions button {
    width: 100%;
    justify-content: center;
  }
  
  .nav-links {
    gap: 0.5rem;
    flex-wrap: wrap;
    justify-content: center;
  }
  
  .nav-btn {
    padding: 6px 12px;
    font-size: 0.85rem;
  }
  
  .header {
    padding: 0.8rem 1rem;
  }
  
  .stats-summary {
    grid-template-columns: 1fr 1fr;
    gap: 1rem;
  }
  
  .stat-card {
    padding: 1.5rem 1rem;
  }
  
  .stat-content h3 {
    font-size: 2rem;
  }

  .machines-grid {
    grid-template-columns: 1fr;
  }

  .modal-content {
    width: 95%;
    margin: 1rem;
  }

  .machine-features {
    grid-template-columns: 1fr;
  }

  .machine-footer {
    flex-direction: column;
    gap: 0.75rem;
  }

  .price-section {
    align-items: center;
    width: 100%;
  }

  .reviews-stats {
    flex-direction: column;
    align-items: center;
    text-align: center;
  }
  
  .overall-rating {
    flex-direction: column;
    gap: 1rem;
  }
  
  .review-header {
    flex-direction: column;
    gap: 1rem;
  }
  
  .review-rating {
    align-items: flex-start;
  }
  
  .review-meta {
    flex-direction: column;
    align-items: flex-start;
  }
}

@media (max-width: 480px) {
  .main {
    margin: 80px auto 60px;
    padding: 0 1rem;
  }
  
  .shop-card {
    padding: 1rem;
  }
  
  .stats-summary {
    grid-template-columns: 1fr;
  }
  
  .stat-card {
    padding: 1.5rem 1rem;
  }
  
  .stat-content h3 {
    font-size: 1.8rem;
  }

  .modal-header {
    padding: 1.25rem;
    flex-direction: column;
    gap: 1rem;
  }

  .modal-body {
    padding: 1.25rem;
  }

  .machines-grid {
    grid-template-columns: 1fr;
  }
} 
</style>