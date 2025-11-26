<template>
  <div class="admin-payments">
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
      <!-- Loading State -->
      <div v-if="loading" class="loading-state">
        <i class="fas fa-spinner fa-spin"></i>
        <p>Loading admin payments...</p>
      </div>

      <div v-else>
        <!-- Admin Revenue Summary -->
        <section class="admin-revenue-summary">
          <h2>Admin Revenue Dashboard</h2>
          <p class="subtitle">10% Commission Management</p>
          
          <div class="revenue-cards">
            <div class="revenue-card total">
              <div class="card-icon">
                <i class="fas fa-money-bill-wave"></i>
              </div>
              <div class="card-content">
                <h3>Total Admin Revenue</h3>
                <p class="amount">₱{{ formatPrice(totalAdminRevenue) }}</p>
                <p class="description">All paid commissions</p>
              </div>
            </div>
            
            <div class="revenue-card monthly">
              <div class="card-icon">
                <i class="fas fa-calendar-alt"></i>
              </div>
              <div class="card-content">
                <h3>This Month</h3>
                <p class="amount">₱{{ formatPrice(monthlyAdminRevenue) }}</p>
                <p class="description">Paid this month</p>
              </div>
            </div>
            
            <div class="revenue-card pending">
              <div class="card-icon">
                <i class="fas fa-clock"></i>
              </div>
              <div class="card-content">
                <h3>Pending Commission</h3>
                <p class="amount">₱{{ formatPrice(pendingAdminRevenue) }}</p>
                <p class="description">From approved bookings only</p>
              </div>
            </div>
            
            <div class="revenue-card transactions">
              <div class="card-icon">
                <i class="fas fa-receipt"></i>
              </div>
              <div class="card-content">
                <h3>Paid Commissions</h3>
                <p class="amount">{{ paidCommissionsCount }}</p>
                <p class="description">Total paid transactions</p>
              </div>
            </div>
          </div>
        </section>

        <!-- Revenue Breakdown -->
        <section class="revenue-breakdown">
          <h3>💰 Revenue Breakdown</h3>
          <div class="breakdown-cards">
            <div class="breakdown-card approved">
              <div class="breakdown-icon">
                <i class="fas fa-check-circle"></i>
              </div>
              <div class="breakdown-content">
                <h4>From Approved Bookings</h4>
                <p class="amount">₱{{ formatPrice(revenueFromApproved) }}</p>
                <p class="count">{{ approvedPaidCount }} transactions</p>
              </div>
            </div>
            <div class="breakdown-card cancelled">
              <div class="breakdown-icon">
                <i class="fas fa-times-circle"></i>
              </div>
              <div class="breakdown-content">
                <h4>From Cancelled Bookings</h4>
                <p class="amount">₱{{ formatPrice(revenueFromCancelled) }}</p>
                <p class="count">{{ cancelledPaidCount }} transactions</p>
                <p class="note">*Paid before cancellation</p>
              </div>
            </div>
          </div>
        </section>

        <!-- Pending Commission Details -->
        <section class="pending-commissions">
          <div class="section-header">
            <h3>📋 Pending Commission Details</h3>
            <p class="subtext">Approved bookings with unpaid admin fees</p>
          </div>

          <!-- Empty State -->
          <div v-if="pendingCommissions.length === 0" class="empty-state">
            <i class="fas fa-check-circle"></i>
            <h4>No pending commissions</h4>
            <p>All approved bookings have paid commissions.</p>
          </div>

          <!-- Pending Commissions List -->
          <div v-else class="pending-list">
            <div class="pending-card" v-for="commission in pendingCommissions" :key="commission.id">
              <div class="pending-info">
                <div class="shop-details">
                  <h4>{{ commission.shopName }}</h4>
                  <p class="customer">{{ commission.customerName }}</p>
                  <p class="machine">🛠️ {{ commission.machineName }}</p>
                  <p class="date">📅 {{ formatDate(commission.createdAt) }}</p>
                  <div class="status-badge approved">
                    ✅ Approved Booking
                  </div>
                </div>
                
                <div class="amount-details">
                  <div class="amount-item">
                    <span>Booking Amount:</span>
                    <strong>₱{{ formatPrice(commission.finalAmount) }}</strong>
                  </div>
                  <div class="amount-item pending-fee">
                    <span>Pending Commission (10%):</span>
                    <strong class="pending-amount">₱{{ formatPrice(commission.adminFee) }}</strong>
                  </div>
                  <div class="payment-info">
                    <span class="payment-method">{{ formatPaymentMethod(commission.paymentMethod) }}</span>
                    <span class="days-pending" v-if="commission.daysPending > 0">
                      ⏳ {{ commission.daysPending }} day(s) pending
                    </span>
                  </div>
                </div>
              </div>
              
              <div class="pending-actions">
                <button class="action-btn remind" @click="sendReminder(commission)">
                  <i class="fas fa-bell"></i>
                  Send Reminder
                </button>
                <button class="action-btn view" @click="viewBookingDetails(commission)">
                  <i class="fas fa-eye"></i>
                  View Details
                </button>
              </div>
            </div>
          </div>

          <!-- Pending Summary -->
          <div v-if="pendingCommissions.length > 0" class="pending-summary">
            <div class="summary-item">
              <span>Total Pending:</span>
              <strong>{{ pendingCommissions.length }}</strong>
            </div>
            <div class="summary-item">
              <span>Total Amount:</span>
              <strong>₱{{ formatPrice(pendingCommissionsTotal) }}</strong>
            </div>
            <div class="summary-item">
              <span>Average Days Pending:</span>
              <strong>{{ averageDaysPending }} days</strong>
            </div>
          </div>
        </section>

        <!-- Cancelled with Pending Commission -->
        <section class="cancelled-pending">
          <div class="section-header">
            <h3>❌ Cancelled Bookings with Pending Commission</h3>
            <p class="subtext">These commissions will not be collected</p>
          </div>

          <div v-if="cancelledPendingCommissions.length === 0" class="empty-state">
            <i class="fas fa-check-circle"></i>
            <h4>No cancelled bookings with pending commission</h4>
            <p>All cancelled bookings have no pending commissions.</p>
          </div>

          <div v-else class="cancelled-list">
            <div class="cancelled-card" v-for="commission in cancelledPendingCommissions" :key="commission.id">
              <div class="cancelled-info">
                <div class="shop-details">
                  <h4>{{ commission.shopName }}</h4>
                  <p class="customer">{{ commission.customerName }}</p>
                  <p class="machine">🛠️ {{ commission.machineName }}</p>
                  <p class="date">📅 {{ formatDate(commission.createdAt) }}</p>
                  <div class="status-badge cancelled">
                    ❌ Cancelled Booking
                  </div>
                </div>
                
                <div class="amount-details">
                  <div class="amount-item">
                    <span>Booking Amount:</span>
                    <strong>₱{{ formatPrice(commission.finalAmount) }}</strong>
                  </div>
                  <div class="amount-item lost-fee">
                    <span>Lost Commission (10%):</span>
                    <strong class="lost-amount">₱{{ formatPrice(commission.adminFee) }}</strong>
                  </div>
                  <div class="cancelled-note">
                    ⚠️ Commission cannot be collected - Booking was cancelled
                  </div>
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- Paid Commissions -->
        <section class="paid-commissions">
          <div class="section-header">
            <h3>✅ Paid Commissions</h3>
            <div class="filter-options">
              <select v-model="paidFilterPeriod" class="filter-select">
                <option value="week">This Week</option>
                <option value="month">This Month</option>
                <option value="all">All Time</option>
              </select>
              <select v-model="paidStatusFilter" class="filter-select">
                <option value="all">All Bookings</option>
                <option value="approved">Approved Only</option>
                <option value="cancelled">Cancelled Only</option>
              </select>
            </div>
          </div>

          <div v-if="paidCommissionsList.length === 0" class="empty-state">
            <i class="fas fa-money-bill-wave"></i>
            <h4>No paid commissions</h4>
            <p>No commissions have been paid yet.</p>
          </div>

          <div v-else class="paid-list">
            <div class="paid-card" v-for="commission in paidCommissionsList" :key="commission.id" :class="commission.bookingStatus">
              <div class="paid-info">
                <div class="shop-details">
                  <h4>{{ commission.shopName }}</h4>
                  <p class="customer">{{ commission.customerName }}</p>
                  <p class="machine">🛠️ {{ commission.machineName }}</p>
                  <div class="status-badge" :class="commission.bookingStatus">
                    {{ commission.bookingStatus }} booking
                  </div>
                </div>
                
                <div class="amount-details">
                  <div class="amount-item">
                    <span>Commission Paid:</span>
                    <strong class="paid-amount">₱{{ formatPrice(commission.adminFee) }}</strong>
                  </div>
                  <div class="payment-info">
                    <span class="payment-method">{{ formatPaymentMethod(commission.paymentMethod) }}</span>
                    <span class="paid-date">✅ {{ formatDate(commission.paidAt) }}</span>
                    <span v-if="commission.bookingStatus === 'cancelled'" class="cancelled-paid-note">
                      💡 Paid before cancellation
                    </span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </section>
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
  collection, 
  getDocs, 
  doc, 
  getDoc,
  query,
  orderBy 
} from "firebase/firestore";
import { getAuth, onAuthStateChanged } from "firebase/auth";

export default {
  name: "AdminPayments",
  data() {
    return {
      loading: true,
      paidFilterPeriod: 'week',
      paidStatusFilter: 'all',
      allTransactions: [],
      shopsData: {}
    };
  },
  computed: {
    // ✅ FIXED: Total admin revenue - ALL paid admin fees (including cancelled bookings)
    totalAdminRevenue() {
      const paidCommissions = this.allTransactions.filter(booking => 
        booking.adminFeeStatus === 'paid'
      );
      
      return paidCommissions.reduce((sum, booking) => {
        return sum + (Number(booking.adminFee) || this.calculateAdminFee(booking));
      }, 0);
    },

    // ✅ FIXED: Monthly admin revenue - ALL paid admin fees
    monthlyAdminRevenue() {
      const now = new Date();
      const currentMonth = now.getMonth();
      const currentYear = now.getFullYear();
      
      const monthlyCommissions = this.allTransactions.filter(booking => {
        const paidDate = booking.paidAt?.toDate?.() || booking.createdAt?.toDate?.() || new Date();
        const isThisMonth = paidDate.getMonth() === currentMonth && 
                          paidDate.getFullYear() === currentYear;
        return isThisMonth && booking.adminFeeStatus === 'paid';
      });
      
      return monthlyCommissions.reduce((sum, booking) => {
        return sum + (Number(booking.adminFee) || this.calculateAdminFee(booking));
      }, 0);
    },

    // ✅ FIXED: Pending admin revenue - ONLY approved bookings with unpaid admin fees
    pendingAdminRevenue() {
      const pendingCommissions = this.allTransactions.filter(booking => 
        this.isBookingApproved(booking) && // ✅ MUST be approved
        booking.adminFeeStatus !== 'paid'  // ✅ MUST be unpaid
      );
      
      return pendingCommissions.reduce((sum, booking) => {
        return sum + (Number(booking.adminFee) || this.calculateAdminFee(booking));
      }, 0);
    },

    // Count of paid commissions
    paidCommissionsCount() {
      return this.allTransactions.filter(booking => booking.adminFeeStatus === 'paid').length;
    },

    // Revenue breakdown
    revenueFromApproved() {
      const approvedPaid = this.allTransactions.filter(booking => 
        this.isBookingApproved(booking) && booking.adminFeeStatus === 'paid'
      );
      
      return approvedPaid.reduce((sum, booking) => {
        return sum + (Number(booking.adminFee) || this.calculateAdminFee(booking));
      }, 0);
    },

    revenueFromCancelled() {
      const cancelledPaid = this.allTransactions.filter(booking => 
        this.isBookingCancelled(booking) && booking.adminFeeStatus === 'paid'
      );
      
      return cancelledPaid.reduce((sum, booking) => {
        return sum + (Number(booking.adminFee) || this.calculateAdminFee(booking));
      }, 0);
    },

    approvedPaidCount() {
      return this.allTransactions.filter(booking => 
        this.isBookingApproved(booking) && booking.adminFeeStatus === 'paid'
      ).length;
    },

    cancelledPaidCount() {
      return this.allTransactions.filter(booking => 
        this.isBookingCancelled(booking) && booking.adminFeeStatus === 'paid'
      ).length;
    },

    // ✅ FIXED: Pending commissions - ONLY approved bookings with unpaid admin fees
    pendingCommissions() {
      const pending = this.allTransactions
        .filter(booking => 
          this.isBookingApproved(booking) && // ✅ MUST be approved
          booking.adminFeeStatus !== 'paid'  // ✅ MUST be unpaid
        )
        .map(booking => {
          const shopInfo = this.shopsData[booking.ownerUID] || {};
          const adminFee = Number(booking.adminFee) || this.calculateAdminFee(booking);
          const createdAt = booking.createdAt?.toDate?.() || new Date();
          const now = new Date();
          const daysPending = Math.floor((now - createdAt) / (1000 * 60 * 60 * 24));
          
          return {
            id: booking.id,
            shopName: shopInfo.shopName || 'Shop Name Not Available',
            ownerName: shopInfo.ownerName || 'Owner Name Not Available',
            customerName: booking.customerName || booking.fullName || 'N/A',
            machineName: booking.machineName || 'N/A',
            finalAmount: booking.finalAmount || booking.totalPrice,
            adminFee: adminFee,
            paymentMethod: booking.paymentMethod,
            createdAt: booking.createdAt,
            daysPending: daysPending > 0 ? daysPending : 0
          };
        })
        .sort((a, b) => {
          const dateA = a.createdAt?.toDate?.() || new Date();
          const dateB = b.createdAt?.toDate?.() || new Date();
          return dateB - dateA;
        });

      return pending;
    },

    // ✅ NEW: Cancelled bookings with pending commission (for information only)
    cancelledPendingCommissions() {
      const cancelledPending = this.allTransactions
        .filter(booking => 
          this.isBookingCancelled(booking) && // ✅ MUST be cancelled
          booking.adminFeeStatus !== 'paid'   // ✅ MUST be unpaid
        )
        .map(booking => {
          const shopInfo = this.shopsData[booking.ownerUID] || {};
          const adminFee = Number(booking.adminFee) || this.calculateAdminFee(booking);
          
          return {
            id: booking.id,
            shopName: shopInfo.shopName || 'Shop Name Not Available',
            customerName: booking.customerName || booking.fullName || 'N/A',
            machineName: booking.machineName || 'N/A',
            finalAmount: booking.finalAmount || booking.totalPrice,
            adminFee: adminFee,
            paymentMethod: booking.paymentMethod,
            createdAt: booking.createdAt
          };
        })
        .sort((a, b) => {
          const dateA = a.createdAt?.toDate?.() || new Date();
          const dateB = b.createdAt?.toDate?.() || new Date();
          return dateB - dateA;
        });

      return cancelledPending;
    },

    // Pending commissions summary
    pendingCommissionsTotal() {
      return this.pendingCommissions.reduce((sum, commission) => {
        return sum + (Number(commission.adminFee) || 0);
      }, 0);
    },

    averageDaysPending() {
      if (this.pendingCommissions.length === 0) return 0;
      const totalDays = this.pendingCommissions.reduce((sum, commission) => sum + commission.daysPending, 0);
      return Math.round(totalDays / this.pendingCommissions.length);
    },

    // Paid commissions list - ALL paid admin fees
    paidCommissionsList() {
      let paid = this.allTransactions
        .filter(booking => booking.adminFeeStatus === 'paid')
        .map(booking => {
          const shopInfo = this.shopsData[booking.ownerUID] || {};
          const adminFee = Number(booking.adminFee) || this.calculateAdminFee(booking);
          const bookingStatus = this.getBookingStatus(booking);
          
          return {
            id: booking.id,
            shopName: shopInfo.shopName || 'Shop Name Not Available',
            customerName: booking.customerName || booking.fullName || 'N/A',
            machineName: booking.machineName || 'N/A',
            adminFee: adminFee,
            paymentMethod: booking.paymentMethod,
            bookingStatus: bookingStatus,
            paidAt: booking.paidAt || booking.createdAt
          };
        })
        .sort((a, b) => {
          const dateA = a.paidAt?.toDate?.() || new Date();
          const dateB = b.paidAt?.toDate?.() || new Date();
          return dateB - dateA;
        });

      // Filter by period
      if (this.paidFilterPeriod !== 'all') {
        const now = new Date();
        paid = paid.filter(commission => {
          const paidDate = commission.paidAt?.toDate?.() || new Date();
          
          if (this.paidFilterPeriod === 'week') {
            const weekAgo = new Date(now.getTime() - 7 * 24 * 60 * 60 * 1000);
            return paidDate >= weekAgo;
          }
          if (this.paidFilterPeriod === 'month') {
            return paidDate.getMonth() === now.getMonth() && 
                   paidDate.getFullYear() === now.getFullYear();
          }
          return true;
        });
      }

      // Filter by booking status
      if (this.paidStatusFilter !== 'all') {
        paid = paid.filter(commission => commission.bookingStatus === this.paidStatusFilter);
      }

      return paid.slice(0, 20);
    }
  },
  methods: {
    // ✅ Booking Status Helpers
    isBookingApproved(booking) {
      return booking.bookingStatus === 'approved' || 
             booking.status === 'approved' ||
             (booking.paymentStatus === 'paid' && !this.isBookingCancelled(booking));
    },

    isBookingCancelled(booking) {
      return booking.bookingStatus === 'cancelled' || 
             booking.status === 'cancelled' ||
             booking.paymentStatus === 'cancelled';
    },

    getBookingStatus(booking) {
      if (this.isBookingCancelled(booking)) return 'cancelled';
      if (this.isBookingApproved(booking)) return 'approved';
      return 'pending';
    },

    async loadShopData(ownerUID) {
      try {
        if (this.shopsData[ownerUID]) {
          return this.shopsData[ownerUID];
        }

        const ownerDoc = await getDoc(doc(db, "owners", ownerUID));
        if (ownerDoc.exists()) {
          const ownerData = ownerDoc.data();
          const shopInfo = {
            shopName: ownerData.shopName || 'Shop Name Not Available',
            ownerName: `${ownerData.firstName || ''} ${ownerData.lastName || ''}`.trim() || 'Owner Name Not Available',
            shopAddress: ownerData.shopAddress || ownerData.address
          };
          
          this.shopsData[ownerUID] = shopInfo;
          return shopInfo;
        }
        
        const defaultShopInfo = {
          shopName: 'Shop Name Not Available',
          ownerName: 'Owner Name Not Available',
          shopAddress: null
        };
        this.shopsData[ownerUID] = defaultShopInfo;
        return defaultShopInfo;

      } catch (error) {
        console.error(`❌ Error loading shop data for ${ownerUID}:`, error);
        const defaultShopInfo = {
          shopName: 'Shop Name Not Available',
          ownerName: 'Owner Name Not Available',
          shopAddress: null
        };
        this.shopsData[ownerUID] = defaultShopInfo;
        return defaultShopInfo;
      }
    },

    async loadAdminPayments() {
      try {
        console.log("🟡 Loading admin payments from Firebase...");
        this.loading = true;

        // Load all bookings
        const bookingsQuery = query(
          collection(db, "bookings"),
          orderBy("createdAt", "desc")
        );
        const querySnapshot = await getDocs(bookingsQuery);
        
        const allBookings = querySnapshot.docs.map(doc => ({
          id: doc.id,
          ...doc.data()
        }));

        console.log("📊 Total bookings found:", allBookings.length);

        // Load shop data for all unique owners
        const uniqueOwnerUIDs = [...new Set(allBookings.map(booking => booking.ownerUID).filter(Boolean))];
        console.log("🏪 Unique owners found:", uniqueOwnerUIDs.length);

        const shopDataPromises = uniqueOwnerUIDs.map(ownerUID => this.loadShopData(ownerUID));
        await Promise.all(shopDataPromises);

        // Store all transactions
        this.allTransactions = allBookings;

        // Log summary
        const paidCount = allBookings.filter(booking => booking.adminFeeStatus === 'paid').length;
        const pendingApprovedCount = allBookings.filter(booking => 
          this.isBookingApproved(booking) && booking.adminFeeStatus !== 'paid'
        ).length;
        const cancelledPendingCount = allBookings.filter(booking => 
          this.isBookingCancelled(booking) && booking.adminFeeStatus !== 'paid'
        ).length;

        console.log("💰 Payment Summary:");
        console.log("- Total bookings:", allBookings.length);
        console.log("- Paid commissions:", paidCount);
        console.log("- Pending commissions (approved only):", pendingApprovedCount);
        console.log("- Cancelled with pending (not collectible):", cancelledPendingCount);
        console.log("- Total revenue: ₱", this.totalAdminRevenue);
        console.log("- Pending revenue: ₱", this.pendingAdminRevenue);

        this.loading = false;

      } catch (error) {
        console.error("❌ Error loading admin payments:", error);
        this.loading = false;
      }
    },

    // Calculate admin fee (10% of total amount)
    calculateAdminFee(booking) {
      const totalAmount = Number(booking.finalAmount || booking.totalPrice) || 0;
      return Math.round(totalAmount * 0.10);
    },

    formatPaymentMethod(method) {
      if (!method) return 'COD';
      const methodStr = method.toString().toLowerCase();
      const methods = {
        'cod': 'COD',
        'cash': 'COD',
        'paypal': 'PayPal',
        'gcash': 'GCash',
        'maya': 'Maya',
        'bank': 'Bank Transfer',
        'card': 'Credit Card'
      };
      return methods[methodStr] || 'COD';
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
      if (!date) return "N/A";
      try {
        const dateObj = date.toDate?.() || new Date(date);
        return dateObj.toLocaleDateString('en-US', {
          year: 'numeric',
          month: 'short',
          day: 'numeric'
        });
      } catch (error) {
        return "Invalid Date";
      }
    },

    sendReminder(commission) {
      console.log("🔔 Sending reminder for:", commission);
      alert(`Reminder sent to ${commission.shopName} for pending commission of ₱${this.formatPrice(commission.adminFee)}`);
    },

    viewBookingDetails(commission) {
      console.log("👀 Viewing details for:", commission);
      alert(`Viewing details for booking: ${commission.customerName} - ${commission.machineName}`);
    },

    goTo(routeName) {
      if (this.$route.name !== routeName) {
        this.$router.push({ name: routeName });
      }
    },

    isActive(routeName) {
      return this.$route.name === routeName;
    }
  },

  async mounted() {
    const auth = getAuth();
    
    onAuthStateChanged(auth, async (user) => {
      if (user && localStorage.getItem("userRole") === "admin") {
        await this.loadAdminPayments();
      } else {
        this.$router.push("/login");
      }
    });
  }
};
</script>

<style scoped>
/* Enhanced Styles for Admin Payments */
.admin-payments {
  background: linear-gradient(135deg, rgba(248, 246, 255, 0.95) 0%, rgba(240, 237, 255, 0.9) 100%);
  min-height: 100vh;
  font-family: "Inter", sans-serif;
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

/* ===== MAIN ===== */
.main {
  flex: 1;
  max-width: 1900px;
  margin: 100px auto 80px;
  padding: 0 2rem;
  width: 100%;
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
  color: #8B5CF6;
}

.loading-state p {
  margin: 0;
}

/* Admin Revenue Summary */
.admin-revenue-summary {
  margin-bottom: 2rem;
}

.admin-revenue-summary h2 {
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
  margin-top: -10px;
  margin-bottom: 20px;
}

.revenue-cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 1.5rem;
  margin-bottom: 2rem;
}

.revenue-card {
  background: rgba(255, 255, 255, 0.9);
  backdrop-filter: blur(12px);
  border-radius: 16px;
  padding: 2rem 1.5rem;
  box-shadow: 
    0 4px 20px rgba(0, 0, 0, 0.08),
    0 2px 8px rgba(139, 92, 246, 0.15);
  transition: all 0.3s ease;
  text-align: center;
  min-height: 140px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  border: 1px solid rgba(255, 255, 255, 0.8);
}

.revenue-card:hover {
  transform: translateY(-5px);
  box-shadow: 
    0 8px 30px rgba(0, 0, 0, 0.12),
    0 4px 15px rgba(139, 92, 246, 0.2);
}

.card-icon {
  font-size: 2rem;
  margin-bottom: 1rem;
  color: #8B5CF6;
}

.card-content h3 {
  font-size: 0.9rem;
  color: #6b7280;
  margin-bottom: 0.5rem;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.card-content .amount {
  font-size: 2rem;
  font-weight: 800;
  color: #111827;
  margin: 0;
  line-height: 1;
}

.card-content .description {
  color: #6b7280;
  font-size: 0.8rem;
  margin: 0;
}

/* Commission Breakdown */
.commission-breakdown {
  background: rgba(255, 255, 255, 0.9);
  backdrop-filter: blur(12px);
  border-radius: 16px;
  padding: 1.5rem;
  margin-bottom: 2rem;
  box-shadow: 
    0 4px 20px rgba(0, 0, 0, 0.08),
    0 2px 8px rgba(139, 92, 246, 0.15);
  border: 1px solid rgba(255, 255, 255, 0.8);
}

.commission-breakdown h3 {
  font-size: 1.3rem;
  margin-bottom: 0.5rem;
  color: #111827;
  font-weight: 700;
}

.subtext {
  color: #6b7280;
  margin-bottom: 1.5rem;
}

.breakdown-cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1rem;
}

.breakdown-card {
  background: rgba(248, 250, 252, 0.9);
  border-radius: 12px;
  padding: 1.5rem;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.05);
  border: 1px solid rgba(229, 231, 235, 0.8);
  transition: all 0.3s ease;
}

.breakdown-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.breakdown-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
}

.breakdown-header h4 {
  margin: 0;
  font-size: 1rem;
  color: #374151;
  font-weight: 600;
}

.percentage {
  background: #8B5CF6;
  color: white;
  padding: 0.3rem 0.8rem;
  border-radius: 20px;
  font-size: 0.8rem;
  font-weight: 600;
}

.commission-amount {
  font-size: 1.5rem;
  font-weight: 700;
  color: #111827;
  margin: 0.5rem 0;
}

.total-amount, .transaction-count {
  color: #6b7280;
  font-size: 0.85rem;
  margin: 0.2rem 0;
}

/* Recent Commissions */
.recent-commissions {
  background: rgba(255, 255, 255, 0.9);
  backdrop-filter: blur(12px);
  border-radius: 16px;
  padding: 1.5rem;
  margin-bottom: 2rem;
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
  flex-wrap: wrap;
  gap: 1rem;
}

.section-header h3 {
  margin: 0;
  color: #111827;
  font-weight: 700;
}

.filter-options {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
}

.filter-select {
  padding: 0.5rem 1rem;
  border: 1px solid #e5e7eb;
  border-radius: 8px;
  background: white;
  font-size: 0.9rem;
  transition: all 0.3s ease;
}

.filter-select:focus {
  outline: none;
  border-color: #8B5CF6;
  box-shadow: 0 0 0 3px rgba(139, 92, 246, 0.1);
}

/* Empty State */
.empty-state {
  text-align: center;
  padding: 3rem;
  color: #6b7280;
  background: rgba(248, 250, 252, 0.9);
  border-radius: 12px;
  margin: 1rem 0;
}

.empty-state i {
  font-size: 3rem;
  margin-bottom: 1rem;
  color: #9ca3af;
}

.empty-state h4 {
  margin-bottom: 0.5rem;
  color: #4b5563;
}

/* Commission Transactions */
.commission-transactions {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.commission-card {
  background: rgba(248, 250, 252, 0.9);
  border-radius: 12px;
  padding: 1.5rem;
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 1.5rem;
  border: 1px solid rgba(229, 231, 235, 0.8);
  transition: all 0.3s ease;
  border-left: 4px solid #F59E0B;
}

.commission-card.paid {
  border-left: 4px solid #10B981;
  background: rgba(16, 185, 129, 0.05);
}

.commission-card.pending {
  border-left: 4px solid #F59E0B;
  background: rgba(245, 158, 11, 0.05);
}

.commission-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.commission-info {
  flex: 1;
}

.shop-customer h4 {
  margin: 0 0 0.25rem 0;
  color: #111827;
  font-size: 1.1rem;
  font-weight: 600;
}

.shop-customer p {
  color: #6b7280;
  margin: 0.1rem 0;
  font-size: 0.9rem;
}

.owner-name {
  color: #6b7280;
  font-size: 0.85rem;
  margin: 0.25rem 0;
  font-style: italic;
}

.booking-details {
  display: flex;
  gap: 0.5rem;
  flex-wrap: wrap;
  margin-top: 0.75rem;
}

.machine, .duration, .location {
  background: rgba(229, 231, 235, 0.8);
  padding: 0.3rem 0.6rem;
  border-radius: 6px;
  font-size: 0.8rem;
  color: #374151;
  font-weight: 500;
}

.location {
  background: rgba(219, 234, 254, 0.8);
  color: #1e40af;
}

.commission-amounts {
  text-align: right;
  min-width: 200px;
}

.amount-breakdown {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  margin-bottom: 1rem;
}

.breakdown-item {
  display: flex;
  justify-content: space-between;
  font-size: 0.9rem;
  color: #374151;
}

.breakdown-item.admin-fee {
  border-top: 2px solid #059669;
  padding-top: 0.5rem;
  margin-top: 0.5rem;
  color: #059669;
  font-weight: 600;
}

.payment-status {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
  align-items: flex-end;
}

.status-badge {
  padding: 0.4rem 0.8rem;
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

.payment-method {
  color: #6b7280;
  font-size: 0.8rem;
}

/* Transactions Summary */
.transactions-summary {
  display: flex;
  justify-content: space-between;
  background: rgba(248, 250, 252, 0.9);
  padding: 1rem 1.5rem;
  border-radius: 12px;
  border: 1px solid rgba(229, 231, 235, 0.8);
  margin-top: 1.5rem;
  flex-wrap: wrap;
  gap: 1rem;
}

.summary-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
}

.summary-item span {
  font-size: 0.9rem;
  color: #6b7280;
}

.summary-item strong {
  font-size: 1.1rem;
  color: #111827;
}

/* Top Shops */
.top-shops {
  background: rgba(255, 255, 255, 0.9);
  backdrop-filter: blur(12px);
  border-radius: 16px;
  padding: 1.5rem;
  box-shadow: 
    0 4px 20px rgba(0, 0, 0, 0.08),
    0 2px 8px rgba(139, 92, 246, 0.15);
  border: 1px solid rgba(255, 255, 255, 0.8);
}

.top-shops h3 {
  font-size: 1.3rem;
  margin-bottom: 0.5rem;
  color: #111827;
  font-weight: 700;
}

.shops-list {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.shop-card {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.5rem;
  background: rgba(248, 250, 252, 0.9);
  border-radius: 12px;
  border-left: 4px solid #8B5CF6;
  transition: all 0.3s ease;
  border: 1px solid rgba(229, 231, 235, 0.8);
}

.shop-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.shop-info {
  flex: 1;
}

.shop-info h4 {
  margin: 0 0 0.25rem 0;
  color: #111827;
  font-size: 1.1rem;
  font-weight: 600;
}

.owner {
  color: #6b7280;
  font-size: 0.9rem;
  margin: 0.1rem 0;
}

.address {
  color: #6b7280;
  font-size: 0.8rem;
  margin: 0.25rem 0;
}

.shop-revenue {
  text-align: right;
}

.commission {
  font-size: 1.3rem;
  font-weight: 700;
  color: #059669;
  margin: 0 0 0.25rem 0;
}

.transactions {
  color: #6b7280;
  font-size: 0.85rem;
  margin: 0;
}

.avg-commission {
  color: #059669;
  font-size: 0.8rem;
  font-weight: 600;
  margin: 0.25rem 0 0 0;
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
  .main {
    margin: 80px auto 60px;
    padding: 0 1rem;
  }
  
  .revenue-cards {
    grid-template-columns: 1fr;
  }
  
  .breakdown-cards {
    grid-template-columns: 1fr;
  }
  
  .commission-card {
    flex-direction: column;
    gap: 1.5rem;
  }
  
  .commission-amounts {
    text-align: left;
    width: 100%;
  }
  
  .section-header {
    flex-direction: column;
    align-items: flex-start;
  }
  
  .filter-options {
    width: 100%;
    justify-content: flex-start;
  }
  
  .shop-card {
    flex-direction: column;
    align-items: flex-start;
    gap: 1rem;
  }
  
  .shop-revenue {
    text-align: left;
    width: 100%;
  }
  
  .transactions-summary {
    flex-direction: column;
    gap: 1rem;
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
}

@media (max-width: 480px) {
  .revenue-card {
    padding: 1.5rem 1rem;
  }
  
  .card-content .amount {
    font-size: 1.6rem;
  }
  
  .commission-card {
    padding: 1.25rem;
  }
  
  .logo-text {
    font-size: 1.3rem;
  }
  
  .logo img {
    height: 50px;
  }
}
</style>