<template>
  <div class="admin-dashboard">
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
            :class="{ active: isActive('admin-dashboard') }"
            @click="goTo('admin-dashboard')"
          >
            Dashboard
          </button>
          <button
            class="nav-btn"
            :class="{ active: isActive('admin-verification') }"
            @click="goTo('admin-verification')"
          >
            Verification
          </button>
          <button
            class="nav-btn"
            :class="{ active: isActive('admin-users') }"
            @click="goTo('admin-users')"
          >
            Users
          </button>
          <button
            class="nav-btn"
            :class="{ active: isActive('admin-shops') }"
            @click="goTo('admin-shops')"
          >
            Shops
          </button>
          <button
            class="nav-btn"
            :class="{ active: isActive('admin-payments') }"
            @click="goTo('admin-payments')"
          >
            Payments
          </button>
          <button
            class="nav-btn"
            :class="{ active: isActive('admin-analytics') }"
            @click="goTo('admin-analytics')"
          >
            Analytics
          </button>
        </div>
      </nav>
    </header>

    <!-- ===== MAIN CONTENT ===== -->
    <main class="main">
      <!-- Loading State -->
      <div v-if="loading" class="loading-state">
        <i class="fas fa-spinner fa-spin"></i>
        <p>Loading dashboard data...</p>
      </div>

      <section v-else class="overview">
        <h2>Admin Dashboard</h2>
        <div class="cards">
          <!-- Total Users Card -->
          <div class="card">
            <div class="card-sidebar total-users"></div>
            <div class="card-content">
              <h3>Total Users</h3>
              <p class="value">{{ stats.totalUsers }}</p>
              <p class="sub">Registered users & owners</p>
            </div>
          </div>

          <!-- Active Shops Card -->
          <div class="card">
            <div class="card-sidebar active-shops"></div>
            <div class="card-content">
              <h3>Verified Shops</h3>
              <p class="value">{{ stats.verifiedShops }}</p>
              <p class="sub">{{ stats.pendingVerification }} pending verification</p>
            </div>
          </div>

          <!-- Total Revenue Card -->
          <div class="card">
            <div class="card-sidebar total-revenue"></div>
            <div class="card-content">
              <h3>Total Admin Revenue</h3>
              <p class="value">₱{{ formatPrice(stats.totalRevenue) }}</p>
              <p class="sub">10% commissions collected</p>
            </div>
          </div>

          <!-- Active Bookings Card -->
          <div class="card">
            <div class="card-sidebar active-bookings"></div>
            <div class="card-content">
              <h3>Total Transactions</h3>
              <p class="value">{{ stats.totalTransactions }}</p>
              <p class="sub">Paid bookings with commission</p>
            </div>
          </div>
        </div>
      </section>

      <!-- MAP SECTION -->
      <section class="map-section">
        <h2>📍 Shop Locations ({{ shops.length }} shops)</h2>
        <div id="adminMap" class="map-container"></div>
        <div class="map-legend">
          <div class="legend-item">
            <div class="pin-icon verified-pin"></div>
            <span>Verified Shop ({{ stats.verifiedShops }})</span>
          </div>
          <div class="legend-item">
            <div class="pin-icon pending-pin"></div>
            <span>Pending Verification ({{ stats.pendingVerification }})</span>
          </div>
        </div>
      </section>

      <!-- TRANSACTION DETAILS SECTION -->
      <section class="transaction-section">
        <div class="section-header">
          <h2>Transaction Details</h2>
          <button 
            class="toggle-btn"
            @click="toggleTransactionView"
          >
            {{ showFullTransactions ? 'Hide Details' : 'View Details' }}
          </button>
        </div>
        
        <div v-if="showFullTransactions" class="transaction-details">
          <div class="transaction-filters">
            <div class="filter-group">
              <label>Date Range:</label>
              <select v-model="dateFilter" @change="filterTransactions">
                <option value="all">All Time</option>
                <option value="today">Today</option>
                <option value="week">This Week</option>
                <option value="month">This Month</option>
              </select>
            </div>
            <div class="filter-group">
              <label>Status:</label>
              <select v-model="statusFilter" @change="filterTransactions">
                <option value="all">All Status</option>
                <option value="paid">Paid</option>
                <option value="pending">Pending</option>
                <option value="cancelled">Cancelled</option>
              </select>
            </div>
          </div>

          <div class="transactions-table">
            <div class="table-header">
              <div class="col">Customer</div>
              <div class="col">Shop</div>
              <div class="col">Machine</div>
              <div class="col">Date</div>
              <div class="col">Amount</div>
              <div class="col">Commission</div>
              <div class="col">Status</div>
            </div>
            
            <div v-if="filteredTransactions.length === 0" class="no-transactions">
              <p>No transactions found</p>
            </div>
            
            < 
              v-else 
              class="table-row" 
              v-for="transaction in filteredTransactions" 
              :key="transaction.id"
              :class="{
                'paid': (transaction.paymentStatus === 'paid' || transaction.isPaid === true) && transaction.adminFeeStatus === 'paid',
                'pending': transaction.paymentStatus === 'pending' || transaction.adminFeeStatus === 'pending',
               'cancelled': transaction.paymentStatus === 'cancelled'

              }"
            >
              <div class="col customer-col">
                <div class="customer-info">
                  <strong>{{ transaction.fullName || 'N/A' }}</strong>
                  <small>{{ transaction.email || 'No email' }}</small>
                </div>
              </div>
          <div class="col shop-col">{{ getShopName(transaction.ownerUID) }}</div>
  <div class="col machine-col">{{ transaction.machineName || 'N/A' }}</div>
  <div class="col date-col">{{ formatDate(transaction.createdAt) }}</div>
  <div class="col amount-col">₱{{ formatPrice(transaction.finalAmount || transaction.totalPrice) }}</div>
  <div class="col commission-col">
    <!-- ✅ ADDED: Show admin fee status -->
    <div class="commission-info">
      <div>₱{{ formatPrice(transaction.adminFee) }}</div>
      <small class="admin-fee-status" :class="transaction.adminFeeStatus">
        {{ transaction.adminFeeStatus || 'pending' }}
      </small>
    </div>
  </div>
  <div class="col status-col">
    <!-- ✅ UPDATED: Show both payment and admin fee status -->
    <div class="status-info">
      <span class="status-badge" :class="transaction.paymentStatus">
        {{ transaction.paymentStatus }}
      </span>
      <small v-if="transaction.adminFeeStatus !== 'paid'" class="admin-status-note">
        (Admin fee: {{ transaction.adminFeeStatus || 'pending' }})
      </small>
    </div>
  </div>
            </div>

          
<!-- Updated Table Summary -->
<div v-if="filteredTransactions.length > 0" class="table-summary">
  <div class="summary-item">
    <span>Total Transactions:</span>
    <strong>{{ filteredTransactions.length }}</strong>
  </div>
  <div class="summary-item">
    <span>Paid Transactions:</span>
    <strong>{{ calculatePaidTransactions() }}</strong>
  </div>
  <div class="summary-item">
    <span>Total Revenue:</span>
    <strong>₱{{ formatPrice(calculateTotalRevenue()) }}</strong>
  </div>
  <div class="summary-item">
    <span>Total Commission:</span>
    <strong>₱{{ formatPrice(calculateTotalCommission()) }}</strong>
  </div>
</div>
        </div>
      </section>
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
  collection, 
  getDocs, 
  query, 
  orderBy,
  where,
  Timestamp
} from "firebase/firestore";
import { getAuth, signOut } from "firebase/auth";
import L from "leaflet";
import "leaflet/dist/leaflet.css";

export default {
  name: "AdminDashboard",
  data() {
    return {
      loading: true,
      map: null,
      shops: [],
      shopMap: new Map(), // For quick shop name lookup
      stats: {
        totalUsers: 0,
        verifiedShops: 0,
        pendingVerification: 0,
        totalRevenue: 0,
        totalTransactions: 0
      },
      recentBookings: [],
      allTransactions: [],
      filteredTransactions: [],
      showFullTransactions: false,
      dateFilter: 'all',
      statusFilter: 'all'
    };
  },
  methods: {
async loadDashboardData() {
  try {
    console.log("🟡 Loading dashboard data from Firebase...");
    this.loading = true;

    // Load all owners (shops)
    const ownersSnapshot = await getDocs(collection(db, "owners"));
    const shopsData = [];
    let verifiedShops = 0;
    let pendingVerification = 0;

    // Create shop map for quick lookup
    this.shopMap.clear();

    for (const ownerDoc of ownersSnapshot.docs) {
      const ownerData = ownerDoc.data();
      
      // FIXED VERIFICATION LOGIC: Shop is verified if it has verifiedAt OR shopStatus is 'approved'
      const hasVerifiedAt = !!ownerData.verifiedAt;
      const isShopApproved = ownerData.shopStatus === 'approved';
      const isVerified = hasVerifiedAt || isShopApproved;
      
      const shopStatus = ownerData.status || ownerData.shopStatus || 'active';
      
      const shop = {
        id: ownerDoc.id,
        shopName: ownerData.shopName || 'Unnamed Shop',
        latitude: ownerData.latitude,
        longitude: ownerData.longitude,
        status: shopStatus,
        shopStatus: ownerData.shopStatus,
        isVerified: isVerified,
        verifiedAt: ownerData.verifiedAt,
        address: ownerData.shopAddress || ownerData.address,
        ownerName: `${ownerData.firstName || ''} ${ownerData.lastName || ''}`.trim() || 'Owner'
      };

      

      shopsData.push(shop);
      this.shopMap.set(ownerDoc.id, shop.shopName);

      // Count verified shops and pending verification
      if (isVerified) {
        verifiedShops++;
      } else {
        pendingVerification++;
      }
    }

    this.shops = shopsData;

    // Load all users (both customers and owners)
    const usersSnapshot = await getDocs(collection(db, "users"));
    const ownersCount = ownersSnapshot.size;
    const customersCount = usersSnapshot.size;
    
    // Total users = owners + customers
    const totalUsers = ownersCount + customersCount;

    // Load all bookings to calculate revenue
    const bookingsQuery = query(
      collection(db, "bookings"),
      orderBy("createdAt", "desc")
    );
    const bookingsSnapshot = await getDocs(bookingsQuery);
    const allBookings = bookingsSnapshot.docs.map(doc => ({
      id: doc.id,
      ...doc.data()
    }));

    console.log("📊 All bookings loaded:", allBookings.length);

    this.allTransactions = allBookings;
    this.filteredTransactions = allBookings;

    // ✅ FIXED: Filter paid bookings AND adminFeeStatus = 'paid'
    const paidBookings = allBookings.filter(booking => {
      const isPaymentPaid = booking.paymentStatus === 'paid' || booking.isPaid === true;
      const isAdminFeePaid = booking.adminFeeStatus === 'paid';
      
      return isPaymentPaid && isAdminFeePaid;
    });

    console.log("💰 Paid bookings with admin fees paid:", paidBookings.length);

    let totalRevenue = 0;
    paidBookings.forEach(booking => {
      // Use adminFee field for commission (10% of transaction)
      const adminFee = booking.adminFee || 0;
      totalRevenue += Number(adminFee);
      
      console.log(`📋 Booking ${booking.id}:`, {
        finalAmount: booking.finalAmount,
        totalPrice: booking.totalPrice,
        adminFee: booking.adminFee,
        paymentStatus: booking.paymentStatus,
        isPaid: booking.isPaid,
        adminFeeStatus: booking.adminFeeStatus
      });
    });

    

    // Get recent paid bookings for activity feed
    this.recentBookings = paidBookings.slice(0, 5);

    // Update stats
    this.stats = {
      totalUsers,
      verifiedShops,
      pendingVerification,
      totalRevenue,
      totalTransactions: paidBookings.length
    };

    console.log("✅ Final stats:", this.stats);

    this.loading = false;
    
    // Initialize map after data is loaded
    this.$nextTick(() => {
      this.initMap();
    });

  } catch (error) {
    console.error("❌ Error loading dashboard data:", error);
    this.loading = false;
  }
},

    // Get shop name from ownerUID
    getShopName(ownerUID) {
      return this.shopMap.get(ownerUID) || 'N/A';
    },

    // Add this helper method
calculatePaidTransactions() {
  return this.filteredTransactions.filter(transaction => {
    const isPaymentPaid = transaction.paymentStatus === 'paid' || transaction.isPaid === true;
    const isAdminFeePaid = transaction.adminFeeStatus === 'paid';
    return isPaymentPaid && isAdminFeePaid;
  }).length;
},
    initMap() {
      if (this.shops.length === 0) {
        console.log("No shops found for map");
        return;
      }

      // Calculate center point of all shops
      const validShops = this.shops.filter(shop => shop.latitude && shop.longitude);
      if (validShops.length === 0) {
        console.log("No shops with valid coordinates");
        return;
      }

      const centerLat = validShops.reduce((sum, shop) => sum + shop.latitude, 0) / validShops.length;
      const centerLng = validShops.reduce((sum, shop) => sum + shop.longitude, 0) / validShops.length;

      // Remove existing map if any
      if (this.map) {
        this.map.remove();
      }

      this.map = L.map("adminMap").setView([centerLat, centerLng], 10);
      
      L.tileLayer("https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png", {
        maxZoom: 18,
        attribution: "© OpenStreetMap"
      }).addTo(this.map);

      // Create custom colored pin icons with enhanced design
      const createCustomIcon = (color) => {
        return L.divIcon({
          html: `
            <div class="custom-pin-marker" style="background-color: ${color};">
              <div class="pin-inner"></div>
              <div class="pin-pulse"></div>
            </div>
          `,
          className: 'custom-pin',
          iconSize: [30, 30],
          iconAnchor: [15, 30]
        });
      };

      // Add markers for each shop with colored pins
      validShops.forEach((shop) => {
        let pinColor = '#3B82F6'; // BLUE for verified shops
        
        if (!shop.isVerified) {
          pinColor = '#F59E0B'; // ORANGE for pending verification
        }

        const marker = L.marker([shop.latitude, shop.longitude], {
          icon: createCustomIcon(pinColor)
        }).addTo(this.map)
          .bindPopup(`
            <div class="map-popup">
              <h4>${shop.shopName}</h4>
              <div class="popup-details">
                <p><strong>Owner:</strong> ${shop.ownerName}</p>
                <p><strong>Address:</strong> ${shop.address || 'Address not available'}</p>
                <p><strong>Status:</strong> ${shop.status}</p>
                <p><strong>Verified:</strong> ${shop.isVerified ? '✅ Yes' : '⏳ Pending'}</p>
              </div>
            </div>
          `);
      });

      console.log("🗺️ Map initialized with", validShops.length, "shops");
    },

    toggleTransactionView() {
      this.showFullTransactions = !this.showFullTransactions;
    },

 filterTransactions() {
  let filtered = this.allTransactions;
  
  // ✅ FIXED: Apply BOTH payment status AND admin fee status filters
  if (this.statusFilter !== 'all') {
    filtered = filtered.filter(transaction => {
      const paymentStatus = transaction.paymentStatus || 'pending';
      const adminFeeStatus = transaction.adminFeeStatus || 'pending';
      
      // For 'paid' status, both payment AND admin fee must be paid
      if (this.statusFilter === 'paid') {
        const isPaymentPaid = paymentStatus === 'paid' || transaction.isPaid === true;
        const isAdminFeePaid = adminFeeStatus === 'paid';
        return isPaymentPaid && isAdminFeePaid;
      }
      
      // For other statuses, just check payment status
      return paymentStatus === this.statusFilter;
    });
  }
  
  // Apply date filter
  if (this.dateFilter !== 'all') {
    const now = new Date();
    filtered = filtered.filter(transaction => {
      const transactionDate = transaction.createdAt?.toDate ? transaction.createdAt.toDate() : new Date(transaction.createdAt);
      
      switch (this.dateFilter) {
        case 'today':
          return transactionDate.toDateString() === now.toDateString();
        case 'week':
          const weekAgo = new Date(now.getTime() - 7 * 24 * 60 * 60 * 1000);
          return transactionDate >= weekAgo;
        case 'month':
          const monthAgo = new Date(now.getFullYear(), now.getMonth() - 1, now.getDate());
          return transactionDate >= monthAgo;
        default:
          return true;
      }
    });
  }
  
  this.filteredTransactions = filtered;
},

calculateTotalRevenue() {
  return this.filteredTransactions.reduce((total, transaction) => {
    // ✅ FIXED: Only count if admin fee is paid
    const isPaymentPaid = transaction.paymentStatus === 'paid' || transaction.isPaid === true;
    const isAdminFeePaid = transaction.adminFeeStatus === 'paid';
    
    if (isPaymentPaid && isAdminFeePaid) {
      return total + (transaction.finalAmount || transaction.totalPrice || 0);
    }
    return total;
  }, 0);
},

calculateTotalCommission() {
  return this.filteredTransactions.reduce((total, transaction) => {
    // ✅ FIXED: Only count if admin fee is paid
    const isPaymentPaid = transaction.paymentStatus === 'paid' || transaction.isPaid === true;
    const isAdminFeePaid = transaction.adminFeeStatus === 'paid';
    
    if (isPaymentPaid && isAdminFeePaid) {
      return total + (transaction.adminFee || 0);
    }
    return total;
  }, 0);
},

    formatPrice(price) {
      if (!price && price !== 0) return '0';
      const numPrice = Number(price);
      return numPrice.toLocaleString('en-PH', {
        minimumFractionDigits: 2,
        maximumFractionDigits: 2
      });
    },

    formatDate(date) {
      if (!date) return 'Unknown date';
      try {
        if (date.toDate) {
          return date.toDate().toLocaleDateString('en-PH', {
            year: 'numeric',
            month: 'short',
            day: 'numeric',
            hour: '2-digit',
            minute: '2-digit'
          });
        }
        return new Date(date).toLocaleDateString('en-PH', {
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

    goTo(routeName) {
      if (this.$route.name !== routeName) {
        this.$router.push({ name: routeName });
      }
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
    if (!localStorage.getItem("isLoggedIn") || localStorage.getItem("userRole") !== "admin") {
      this.$router.push("/login");
    } else {
      await this.loadDashboardData();
    }
  },

  beforeUnmount() {
    if (this.map) {
      this.map.remove();
    }
  }
};
</script>

<style scoped>
/* ===== GLOBAL ===== */
.admin-dashboard {
  min-height: 100vh;
  font-family: "Inter", sans-serif;
  color: #222;
  display: flex;
  flex-direction: column;
  position: relative;
  overflow-x: hidden;
}

.admin-dashboard::before {
  content: "";
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, rgba(248, 246, 255, 0.95) 0%, rgba(240, 237, 255, 0.9) 100%);
  z-index: -1;
  pointer-events: none;
}

/* Header - Purple Nav Bar */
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

.logout-btn {
  background: rgba(255, 255, 255, 0.2);
  border: 1px solid rgba(255, 255, 255, 0.3);
  color: white;
  padding: 8px 16px;
  border-radius: 9999px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s;
  backdrop-filter: blur(10px);
}

.logout-btn:hover {
  background: rgba(255, 255, 255, 0.3);
  border-color: rgba(255, 255, 255, 0.5);
}

/* ===== MAIN CONTENT ===== */
.main {
  flex: 1;
  max-width: 1900px;
  margin: 100px auto 80px;
  padding: 0 2rem;
  width: 100%;
  box-sizing: border-box;
}

/* Loading State */
.loading-state {
  text-align: center;
  padding: 3rem;
  color: #6b7280;
  background: rgba(255, 255, 255, 0.9);
  backdrop-filter: blur(12px);
  border-radius: 16px;
  margin: 2rem 0;
}

.loading-state i {
  font-size: 2rem;
  margin-bottom: 1rem;
  color: #8B5CF6; /* Purple color */
}

.loading-state p {
  margin: 0;
}

/* OVERVIEW */
.overview h2 {
  font-size: 2rem;
  font-weight: 800;
  color: #624d8f;
  margin-bottom: 1rem;
  font-family: "Montserrat", sans-serif;
  margin-top: 20px;
}

.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1.5rem;
  margin-bottom: 2rem;
}

.card {
  background: rgba(255, 255, 255, 0.9);
  backdrop-filter: blur(12px);
  border-radius: 16px;
  padding: 1.5rem;
  box-shadow: 
    0 4px 20px rgba(0, 0, 0, 0.08),
    0 2px 8px rgba(139, 92, 246, 0.15);
  transition: all 0.3s ease;
  position: relative;
  overflow: hidden;
  border: 1px solid rgba(255, 255, 255, 0.8);
  display: flex;
  align-items: center;
  min-height: 120px;
}

.card:hover {
  transform: translateY(-5px);
  box-shadow: 
    0 8px 30px rgba(0, 0, 0, 0.12),
    0 4px 15px rgba(139, 92, 246, 0.2);
}

/* COLORED SIDEBARS */
.card-sidebar {
  position: absolute;
  left: 0;
  top: 0;
  bottom: 0;
  width: 6px;
  border-radius: 16px 0 0 16px;
}

.card-content {
  text-align: center;
  width: 100%;
  margin-left: 8px;
}

.card h3 {
  font-size: 0.95rem;
  color: #6b7280;
  margin-bottom: 0.5rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.card .value {
  font-size: 2rem;
  font-weight: 800;
  color: #111827;
  margin-bottom: 0.25rem;
  line-height: 1;
}

.card .sub {
  font-size: 0.85rem;
  color: #6b7280;
  margin: 0;
}

/* ===== ENHANCED MAP SECTION ===== */
.map-section {
  margin-top: 2rem;
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(12px);
  padding: 1.5rem;
  border-radius: 16px;
  box-shadow: 
    0 4px 20px rgba(0, 0, 0, 0.08),
    0 2px 8px rgba(139, 92, 246, 0.15);
  border: 1px solid rgba(255, 255, 255, 0.8);
}

.map-section h2 {
  font-size: 1.25rem;
  margin-bottom: 1rem;
  color: #111827;
  font-weight: 700;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.map-container {
  width: 100%;
  height: 450px;
  border-radius: 12px;
  overflow: hidden;
  border: 1px solid rgba(229, 231, 235, 0.8);
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
  position: relative;
}

/* Custom map marker styles */
:deep(.custom-pin-marker) {
  width: 24px;
  height: 24px;
  border-radius: 50% 50% 50% 0;
  transform: rotate(-45deg);
  border: 3px solid white;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.3);
  position: relative;
  animation: pin-appear 0.3s ease-out;
}

:deep(.pin-inner) {
  position: absolute;
  width: 8px;
  height: 8px;
  background: white;
  border-radius: 50%;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%) rotate(45deg);
}

:deep(.pin-pulse) {
  position: absolute;
  width: 30px;
  height: 30px;
  border-radius: 50%;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  animation: pin-pulse 2s infinite;
  z-index: -1;
}

@keyframes pin-appear {
  0% {
    transform: rotate(-45deg) scale(0);
    opacity: 0;
  }
  70% {
    transform: rotate(-45deg) scale(1.1);
    opacity: 0.8;
  }
  100% {
    transform: rotate(-45deg) scale(1);
    opacity: 1;
  }
}

@keyframes pin-pulse {
  0% {
    box-shadow: 0 0 0 0 rgba(59, 130, 246, 0.4);
  }
  70% {
    box-shadow: 0 0 0 10px rgba(59, 130, 246, 0);
  }
  100% {
    box-shadow: 0 0 0 0 rgba(59, 130, 246, 0);
  }
}

/* Map popup styling */
:deep(.map-popup) {
  min-width: 220px;
}

:deep(.map-popup h4) {
  margin: 0 0 8px 0;
  color: #111827;
  font-size: 1.1rem;
  font-weight: 700;
  border-bottom: 2px solid #8B5CF6;
  padding-bottom: 4px;
}

:deep(.popup-details) {
  font-size: 0.85rem;
}

:deep(.popup-details p) {
  margin: 4px 0;
  color: #6b7280;
}

:deep(.popup-details strong) {
  color: #374151;
}

.map-legend {
  display: flex;
  gap: 1.5rem;
  justify-content: center;
  flex-wrap: wrap;
  margin-top: 1rem;
  background: rgba(248, 250, 252, 0.9);
  padding: 1rem;
  border-radius: 12px;
  border: 1px solid rgba(229, 231, 235, 0.8);
}

.legend-item {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.9rem;
  color: #6b7280;
  padding: 0.5rem 1rem;
  background: rgba(255, 255, 255, 0.8);
  border-radius: 8px;
  backdrop-filter: blur(5px);
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.05);
  transition: all 0.3s ease;
}

.legend-item:hover {
  transform: translateY(-2px);
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.1);
}

.pin-icon {
  width: 16px;
  height: 16px;
  border-radius: 50% 50% 50% 0;
  transform: rotate(-45deg);
  border: 2px solid white;
  box-shadow: 0 1px 3px rgba(0,0,0,0.2);
  position: relative;
}

.pin-icon::after {
  content: "";
  position: absolute;
  width: 6px;
  height: 6px;
  background: white;
  border-radius: 50%;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%) rotate(45deg);
}

.verified-pin {
  background-color: #3B82F6;
}

.pending-pin {
  background-color: #F59E0B;
}

/* ===== TRANSACTION SECTION ===== */
.transaction-section {
  margin-top: 2rem;
  background: rgba(255, 255, 255, 0.9);
  backdrop-filter: blur(12px);
  padding: 1.5rem;
  border-radius: 16px;
  box-shadow: 
    0 4px 20px rgba(0, 0, 0, 0.08),
    0 2px 8px rgba(139, 92, 246, 0.15);
  border: 1px solid rgba(255, 255, 255, 0.8);
}

.section-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
}

.section-header h2 {
  font-size: 1.25rem;
  color: #111827;
  font-weight: 700;
  margin: 0;
}

.toggle-btn {
  background: #8B5CF6;
  color: white;
  border: none;
  padding: 8px 16px;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
}

.toggle-btn:hover {
  background: #7C3AED;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(139, 92, 246, 0.3);
}

.transaction-filters {
  display: flex;
  gap: 1.5rem;
  margin-bottom: 1.5rem;
  flex-wrap: wrap;
}

.filter-group {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.filter-group label {
  font-weight: 600;
  color: #374151;
  font-size: 0.9rem;
}

.filter-group select {
  padding: 6px 12px;
  border: 1px solid #D1D5DB;
  border-radius: 6px;
  background: white;
  font-size: 0.9rem;
  transition: all 0.3s ease;
}

.filter-group select:focus {
  outline: none;
  border-color: #8B5CF6;
  box-shadow: 0 0 0 3px rgba(139, 92, 246, 0.1);
}

.transactions-table {
  background: rgba(255, 255, 255, 0.8);
  border-radius: 12px;
  overflow: hidden;
  border: 1px solid rgba(229, 231, 235, 0.8);
  margin-bottom: 1.5rem;
}

.table-header {
  display: grid;
  grid-template-columns: 1.5fr 1fr 1fr 1.2fr 1fr 1fr 1fr;
  background: #8B5CF6;
  color: white;
  font-weight: 600;
  font-size: 0.9rem;
  padding: 1rem;
}

.table-row {
  display: grid;
  grid-template-columns: 1.5fr 1fr 1fr 1.2fr 1fr 1fr 1fr;
  padding: 1rem;
  border-bottom: 1px solid rgba(229, 231, 235, 0.8);
  transition: all 0.3s ease;
  align-items: center;
}

.table-row:last-child {
  border-bottom: none;
}

.table-row:hover {
  background: rgba(248, 250, 252, 0.9);
}

.table-row.paid {
  border-left: 4px solid #10B981;
}

.table-row.pending {
  border-left: 4px solid #F59E0B;
}

.table-row.cancelled {
  border-left: 4px solid #EF4444;
}

.col {
  padding: 0 0.5rem;
  font-size: 0.9rem;
}

.customer-col .customer-info {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.customer-col strong {
  color: #111827;
}

.customer-col small {
  color: #6B7280;
  font-size: 0.8rem;
}

.amount-col, .commission-col {
  font-weight: 600;
  color: #059669;
}

.status-badge {
  padding: 4px 8px;
  border-radius: 20px;
  font-size: 0.8rem;
  font-weight: 600;
  text-transform: capitalize;
}

.status-badge.paid {
  background: #D1FAE5;
  color: #065F46;
}

.status-badge.pending {
  background: #FEF3C7;
  color: #92400E;
}

.status-badge.cancelled {
  background: #FEE2E2;
  color: #991B1B;
}

.no-transactions {
  text-align: center;
  padding: 3rem;
  color: #6B7280;
}

.table-summary {
  display: flex;
  justify-content: space-between;
  background: rgba(248, 250, 252, 0.9);
  padding: 1rem 1.5rem;
  border-radius: 12px;
  border: 1px solid rgba(229, 231, 235, 0.8);
}

.summary-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
}

.summary-item span {
  font-size: 0.9rem;
  color: #6B7280;
}

.summary-item strong {
  font-size: 1.1rem;
  color: #111827;
}

/* Add these CSS styles */
.commission-info {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.admin-fee-status {
  font-size: 0.75rem;
  padding: 2px 6px;
  border-radius: 12px;
  text-transform: capitalize;
}

.admin-fee-status.paid {
  background: #D1FAE5;
  color: #065F46;
}

.admin-fee-status.pending {
  background: #FEF3C7;
  color: #92400E;
}

.admin-fee-status.processing {
  background: #DBEAFE;
  color: #1E40AF;
}

.status-info {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.admin-status-note {
  font-size: 0.7rem;
  color: #6B7280;
  font-style: italic;
}

/* Update row colors based on complete payment status */
.table-row.paid {
  border-left: 4px solid #10B981;
  background: rgba(16, 185, 129, 0.05);
}

.table-row.pending {
  border-left: 4px solid #F59E0B;
  background: rgba(245, 158, 11, 0.05);
}

.table-row.cancelled {
  border-left: 4px solid #EF4444;
  background: rgba(239, 68, 68, 0.05);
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

/* Responsive Design */
@media (max-width: 768px) {
  .header {
    padding: 0.8rem 1rem;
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

  .main {
    margin: 80px auto 60px;
    padding: 0 1rem;
  }

  .cards {
    grid-template-columns: 1fr 1fr;
    gap: 1rem;
  }

  .card {
    padding: 1.25rem 1rem;
  }

  .card .value {
    font-size: 1.6rem;
  }

  .map-container {
    height: 350px;
  }

  .map-legend {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.75rem;
  }

  .section-header {
    flex-direction: column;
    gap: 1rem;
    align-items: flex-start;
  }

  .transaction-filters {
    flex-direction: column;
    align-items: flex-start;
  }

  .transactions-table {
    overflow-x: auto;
  }

  .table-header, .table-row {
    grid-template-columns: repeat(7, 150px);
    min-width: 1050px;
  }

  .table-summary {
    flex-direction: column;
    gap: 1rem;
  }

  .activity-item {
    flex-direction: column;
    gap: 0.75rem;
  }

  .activity-amount {
    align-self: flex-end;
    flex-direction: row;
    gap: 1rem;
  }
}

@media (max-width: 480px) {
  .cards {
    grid-template-columns: 1fr;
  }

  .card .value {
    font-size: 1.4rem;
  }

  .map-container {
    height: 300px;
  }
  
  .logo-text {
    font-size: 1.3rem;
  }
  
  .logo img {
    height: 50px;
  }
}
</style>