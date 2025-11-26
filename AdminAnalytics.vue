<template>
  <div class="admin-analytics">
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
          <button class="logout-btn" @click="logout">Logout</button>
        </div>
      </nav>
    </header>

    <!-- ===== MAIN ===== -->
    <main class="main">
      <!-- Report Controls -->
      <section class="report-controls">
        <div class="controls-left">
          <h2>Analytics & Reports</h2>
          <p>Monitor platform performance and generate reports</p>
        </div>
        <div class="controls-right">
          <button class="feedback-btn" @click="showFeedbackModal = true">
            <i class="fas fa-comments"></i> View Feedback
          </button>
          <button class="print-btn" @click="printReport">
            <i class="fas fa-print"></i> Print Report
          </button>
          <button class="export-btn" @click="exportToExcel">
            <i class="fas fa-file-excel"></i> Export Excel
          </button>
        </div>
      </section>

      <!-- Loading State -->
      <div v-if="loading" class="loading-state">
        <i class="fas fa-spinner fa-spin"></i>
        <p>Loading analytics data...</p>
      </div>

      <section v-else class="analytics-grid">
        <!-- Revenue Overview - Top Section -->
        <div class="card full-width revenue-section">
          <h3>Platform Revenue (Admin Commission)</h3>
          <p class="subtext">Last 6 months - 10% Admin Fees from All Paid Commissions</p>
          <div class="revenue-chart">
            <div class="chart-bars">
              <div v-for="(month, index) in revenueData" :key="index" class="chart-bar">
                <div class="bar" :style="{ height: calculateBarHeight(month.revenue) + '%' }">
                  <span class="bar-value">₱{{ formatPrice(month.revenue) }}</span>
                </div>
                <span class="month-label">{{ month.month }}</span>
              </div>
            </div>
          </div>
          <div class="revenue-summary">
            <div class="summary-item">
              <span>Total Revenue:</span>
              <strong>₱{{ formatPrice(totalAdminRevenue) }}</strong>
            </div>
            <div class="summary-item">
              <span>From Approved:</span>
              <strong>₱{{ formatPrice(revenueFromApproved) }}</strong>
            </div>
            <div class="summary-item">
              <span>From Cancelled:</span>
              <strong>₱{{ formatPrice(revenueFromCancelled) }}</strong>
            </div>
          </div>
        </div>

        <!-- Bottom Section - Three Equal Cards -->
        <div class="bottom-section">
          <!-- Commission Overview -->
          <div class="card">
            <h3>Commission Overview</h3>
            <p class="subtext">Admin fee collection status</p>
            <div class="commission-stats">
              <div class="commission-item paid">
                <div class="commission-icon">
                  <i class="fas fa-check-circle"></i>
                </div>
                <div class="commission-info">
                  <h4>Paid Commissions</h4>
                  <p class="amount">₱{{ formatPrice(totalAdminRevenue) }}</p>
                  <p class="count">{{ paidCommissionsCount }} transactions</p>
                </div>
              </div>
              <div class="commission-item pending">
                <div class="commission-icon">
                  <i class="fas fa-clock"></i>
                </div>
                <div class="commission-info">
                  <h4>Pending Commissions</h4>
                  <p class="amount">₱{{ formatPrice(pendingAdminRevenue) }}</p>
                  <p class="count">{{ pendingCommissionsCount }} approved bookings</p>
                </div>
              </div>
            </div>
          </div>

          <!-- Top Performing Shops -->
          <div class="card">
            <h3>Top Performing Shops</h3>
            <p class="subtext">By commission generated</p>
            <ol class="top-shops">
              <li v-for="(shop, index) in topShops" :key="index">
                <div class="rank">{{ index + 1 }}</div>
                <div class="details">
                  <h4>{{ shop.name }}</h4>
                  <p>{{ shop.location }}</p>
                </div>
                <div class="revenue">₱{{ formatPrice(shop.revenue) }}</div>
              </li>
            </ol>
          </div>

          <!-- Booking Statistics -->
          <div class="card">
            <h3>Booking Statistics</h3>
            <p class="subtext">Current platform overview</p>
            <div class="stats-grid">
              <div class="stat-item">
                <div class="stat-value">{{ totalBookings }}</div>
                <div class="stat-label">Total Bookings</div>
              </div>
              <div class="stat-item">
                <div class="stat-value">{{ approvedBookingsCount }}</div>
                <div class="stat-label">Approved</div>
              </div>
              <div class="stat-item">
                <div class="stat-value">{{ cancelledBookingsCount }}</div>
                <div class="stat-label">Cancelled</div>
              </div>
              <div class="stat-item">
                <div class="stat-value">{{ pendingBookingsCount }}</div>
                <div class="stat-label">Pending</div>
              </div>
            </div>
          </div>
        </div>

        <!-- Payment Methods Distribution -->
        <div class="card full-width">
          <h3>Payment Methods Distribution</h3>
          <p class="subtext">Transaction volume by payment method</p>
          <div class="payment-methods-grid">
            <div class="payment-method-card" v-for="(stat, index) in paymentStats" :key="index">
              <div class="payment-icon" :class="stat.method.toLowerCase()">
                <i class="fas" :class="getPaymentIcon(stat.method)"></i>
              </div>
              <div class="payment-info">
                <h4>{{ stat.method }}</h4>
                <p class="transaction-count">{{ stat.count }} transactions</p>
                <p class="percentage">{{ stat.percent }}% of total</p>
              </div>
            </div>
          </div>
        </div>

        <!-- Detailed Report Table -->
        <div class="card full-width">
          <div class="table-header">
            <h3>Detailed Transactions Report</h3>
            <div class="table-actions">
              <input 
                type="text" 
                v-model="searchQuery" 
                placeholder="Search transactions..." 
                class="search-input"
              >
              <select v-model="dateFilter" class="filter-select">
                <option value="all">All Time</option>
                <option value="month">This Month</option>
                <option value="week">This Week</option>
              </select>
              <select v-model="statusFilter" class="filter-select">
                <option value="all">All Status</option>
                <option value="paid">Paid Commission</option>
                <option value="pending">Pending Commission</option>
              </select>
            </div>
          </div>
          <div class="table-container">
            <table class="transactions-table">
              <thead>
                <tr>
                  <th>Booking ID</th>
                  <th>Customer</th>
                  <th>Shop</th>
                  <th>Machine</th>
                  <th>Amount</th>
                  <th>Admin Fee (10%)</th>
                  <th>Commission Status</th>
                  <th>Booking Status</th>
                  <th>Payment Method</th>
                  <th>Date</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="booking in filteredBookings" :key="booking.id" :class="getBookingRowClass(booking)">
                  <td class="booking-id">{{ booking.id.slice(0, 8) }}...</td>
                  <td>{{ booking.fullName || 'N/A' }}</td>
                  <td>{{ getShopName(booking.ownerUID) }}</td>
                  <td>{{ booking.machineName || 'N/A' }}</td>
                  <td class="amount">₱{{ formatPrice(getBookingAmount(booking)) }}</td>
                  <td class="admin-fee">₱{{ formatPrice(getAdminFee(booking)) }}</td>
                  <td>
                    <span class="commission-badge" :class="booking.adminFeeStatus || 'pending'">
                      {{ booking.adminFeeStatus || 'pending' }}
                    </span>
                  </td>
                  <td>
                    <span class="status-badge" :class="getBookingStatus(booking)">
                      {{ getBookingStatus(booking) }}
                    </span>
                  </td>
                  <td>
                    <span class="payment-badge" :class="formatPaymentMethod(booking.paymentMethod).toLowerCase()">
                      {{ formatPaymentMethod(booking.paymentMethod) }}
                    </span>
                  </td>
                  <td class="date">{{ formatDate(booking.createdAt) }}</td>
                </tr>
              </tbody>
            </table>
            <div v-if="filteredBookings.length === 0" class="no-data">
              <p>No transactions found</p>
            </div>
          </div>
          <div class="table-footer">
            <div class="pagination-info">
              Showing {{ filteredBookings.length }} of {{ allBookings.length }} transactions
            </div>
            <div class="revenue-summary">
              <span>Total Commission: <strong>₱{{ formatPrice(filteredCommissionTotal) }}</strong></span>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Feedback Modal -->
    <div v-if="showFeedbackModal" class="modal-overlay" @click="showFeedbackModal = false">
      <div class="modal-content" @click.stop>
        <div class="modal-header">
          <h3>Customer Feedback & Reviews</h3>
          <button class="close-btn" @click="showFeedbackModal = false">
            <i class="fas fa-times"></i>
          </button>
        </div>
        <div class="modal-body">
          <div class="feedback-stats">
            <div class="feedback-stat">
              <div class="stat-value">{{ feedbacks.length }}</div>
              <div class="stat-label">Total Feedback</div>
            </div>
            <div class="feedback-stat">
              <div class="stat-value">{{ averageRating.toFixed(1) }}</div>
              <div class="stat-label">Average Rating</div>
            </div>
            <div class="feedback-stat">
              <div class="stat-value">{{ complimentsCount }}</div>
              <div class="stat-label">Compliments</div>
            </div>
          </div>

          <div class="feedback-filters">
            <select v-model="feedbackFilter" class="filter-select">
              <option value="all">All Feedback</option>
              <option value="compliment">Compliments</option>
              <option value="system_feedback">System Feedback</option>
              <option value="new">New</option>
            </select>
            <select v-model="ratingFilter" class="filter-select">
              <option value="all">All Ratings</option>
              <option value="5">5 Stars</option>
              <option value="4">4 Stars</option>
              <option value="3">3 Stars</option>
              <option value="2">2 Stars</option>
              <option value="1">1 Star</option>
            </select>
          </div>

          <div class="feedback-list">
            <div v-for="feedback in filteredFeedbacks" :key="feedback.id" class="feedback-item">
              <div class="feedback-header">
                <div class="user-info">
                  <strong>{{ feedback.userName || 'Anonymous' }}</strong>
                  <small>{{ feedback.userEmail }}</small>
                </div>
                <div class="feedback-meta">
                  <div class="rating">
                    <span class="stars">
                      <i v-for="star in 5" :key="star" 
                         class="fas fa-star" 
                         :class="{ 'filled': star <= feedback.rating }"></i>
                    </span>
                    <span class="rating-value">{{ feedback.rating }}/5</span>
                  </div>
                  <span class="feedback-type" :class="feedback.type">
                    {{ formatFeedbackType(feedback.type) }}
                  </span>
                </div>
              </div>
              
              <div class="feedback-content">
                <p>{{ feedback.comments || feedback.comment || 'No comment provided' }}</p>
                <div v-if="feedback.shopName || feedback.machineName" class="feedback-context">
                  <small v-if="feedback.shopName">Shop: {{ feedback.shopName }}</small>
                  <small v-if="feedback.machineName">Machine: {{ feedback.machineName }}</small>
                </div>
              </div>
              
              <div class="feedback-footer">
                <span class="date">{{ formatDate(feedback.createdAt) }}</span>
                <span class="status" :class="feedback.status">{{ feedback.status }}</span>
              </div>
            </div>
            
            <div v-if="filteredFeedbacks.length === 0" class="no-feedback">
              <p>No feedback found</p>
            </div>
          </div>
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
  orderBy
} from "firebase/firestore";
import { getAuth, signOut } from "firebase/auth";

export default {
  name: "AdminAnalytics",
  data() {
    return {
      loading: true,
      allBookings: [],
      shops: [],
      feedbacks: [],
      searchQuery: '',
      dateFilter: 'all',
      statusFilter: 'all',
      showFeedbackModal: false,
      feedbackFilter: 'all',
      ratingFilter: 'all'
    };
  },
  computed: {
    // ✅ CONSISTENT: Total admin revenue - ALL paid admin fees (including cancelled bookings)
    totalAdminRevenue() {
      const paidCommissions = this.allBookings.filter(booking => 
        booking.adminFeeStatus === 'paid'
      );
      
      return paidCommissions.reduce((sum, booking) => {
        return sum + (Number(booking.adminFee) || this.calculateAdminFee(booking));
      }, 0);
    },

    // ✅ CONSISTENT: Revenue from approved bookings only
    revenueFromApproved() {
      const approvedPaid = this.allBookings.filter(booking => 
        this.isBookingApproved(booking) && booking.adminFeeStatus === 'paid'
      );
      
      return approvedPaid.reduce((sum, booking) => {
        return sum + (Number(booking.adminFee) || this.calculateAdminFee(booking));
      }, 0);
    },

    // ✅ CONSISTENT: Revenue from cancelled bookings (paid before cancellation)
    revenueFromCancelled() {
      const cancelledPaid = this.allBookings.filter(booking => 
        this.isBookingCancelled(booking) && booking.adminFeeStatus === 'paid'
      );
      
      return cancelledPaid.reduce((sum, booking) => {
        return sum + (Number(booking.adminFee) || this.calculateAdminFee(booking));
      }, 0);
    },

    // ✅ CONSISTENT: Pending admin revenue - ONLY approved bookings with unpaid admin fees
    pendingAdminRevenue() {
      const pendingCommissions = this.allBookings.filter(booking => 
        this.isBookingApproved(booking) && // ✅ MUST be approved
        booking.adminFeeStatus !== 'paid'  // ✅ MUST be unpaid
      );
      
      return pendingCommissions.reduce((sum, booking) => {
        return sum + (Number(booking.adminFee) || this.calculateAdminFee(booking));
      }, 0);
    },

    // Counts
    paidCommissionsCount() {
      return this.allBookings.filter(booking => booking.adminFeeStatus === 'paid').length;
    },

    pendingCommissionsCount() {
      return this.allBookings.filter(booking => 
        this.isBookingApproved(booking) && booking.adminFeeStatus !== 'paid'
      ).length;
    },

    totalBookings() {
      return this.allBookings.length;
    },

    approvedBookingsCount() {
      return this.allBookings.filter(booking => this.isBookingApproved(booking)).length;
    },

    cancelledBookingsCount() {
      return this.allBookings.filter(booking => this.isBookingCancelled(booking)).length;
    },

    pendingBookingsCount() {
      return this.allBookings.filter(booking => this.isBookingPending(booking)).length;
    },

    revenueData() {
      const monthlyRevenue = {};
      
      this.allBookings.forEach(booking => {
        // Only count paid commissions for revenue chart
        if (booking.adminFeeStatus === 'paid') {
          const date = booking.createdAt?.toDate ? booking.createdAt.toDate() : new Date(booking.createdAt);
          const monthYear = date.toLocaleDateString('en-US', { month: 'short', year: 'numeric' });
          const adminFee = this.getAdminFee(booking);
          
          if (!monthlyRevenue[monthYear]) {
            monthlyRevenue[monthYear] = 0;
          }
          monthlyRevenue[monthYear] += adminFee;
        }
      });

      const months = [];
      for (let i = 5; i >= 0; i--) {
        const date = new Date();
        date.setMonth(date.getMonth() - i);
        const monthYear = date.toLocaleDateString('en-US', { month: 'short', year: 'numeric' });
        months.push({
          month: date.toLocaleDateString('en-US', { month: 'short' }),
          revenue: monthlyRevenue[monthYear] || 0
        });
      }

      return months;
    },

    maxRevenue() {
      const revenues = this.revenueData.map(m => m.revenue).filter(r => r > 0);
      return revenues.length > 0 ? Math.max(...revenues) : 1;
    },

    paymentStats() {
      const methods = {};
      
      this.allBookings.forEach(booking => {
        const method = this.formatPaymentMethod(booking.paymentMethod);
        methods[method] = (methods[method] || 0) + 1;
      });

      const total = this.allBookings.length;
      const stats = Object.entries(methods).map(([method, count]) => ({
        method,
        count,
        percent: total > 0 ? Math.round((count / total) * 100) : 0
      }));

      // COD and PayPal only
      const allowedMethods = ['COD', 'PayPal'];
      const filteredStats = stats.filter(stat => allowedMethods.includes(stat.method));
      
      allowedMethods.forEach(method => {
        if (!filteredStats.find(s => s.method === method)) {
          filteredStats.push({ method, count: 0, percent: 0 });
        }
      });

      return filteredStats.sort((a, b) => b.count - a.count);
    },

    topShops() {
      const shopRevenue = {};
      
      this.allBookings.forEach(booking => {
        if (booking.adminFeeStatus === 'paid') {
          const shopName = this.getShopName(booking.ownerUID);
          if (shopName) {
            const adminFee = this.getAdminFee(booking);
            shopRevenue[shopName] = (shopRevenue[shopName] || 0) + adminFee;
          }
        }
      });

      return Object.entries(shopRevenue)
        .map(([name, revenue]) => ({
          name,
          location: this.getShopLocation(name),
          revenue
        }))
        .sort((a, b) => b.revenue - a.revenue)
        .slice(0, 5);
    },

    filteredBookings() {
      let filtered = this.allBookings;

      // Date filter
      const now = new Date();
      if (this.dateFilter === 'month') {
        const startOfMonth = new Date(now.getFullYear(), now.getMonth(), 1);
        filtered = filtered.filter(booking => {
          const bookingDate = booking.createdAt?.toDate ? booking.createdAt.toDate() : new Date(booking.createdAt);
          return bookingDate >= startOfMonth;
        });
      } else if (this.dateFilter === 'week') {
        const startOfWeek = new Date(now);
        startOfWeek.setDate(now.getDate() - now.getDay());
        startOfWeek.setHours(0, 0, 0, 0);
        filtered = filtered.filter(booking => {
          const bookingDate = booking.createdAt?.toDate ? booking.createdAt.toDate() : new Date(booking.createdAt);
          return bookingDate >= startOfWeek;
        });
      }

      // Status filter
      if (this.statusFilter !== 'all') {
        if (this.statusFilter === 'paid') {
          filtered = filtered.filter(booking => booking.adminFeeStatus === 'paid');
        } else if (this.statusFilter === 'pending') {
          filtered = filtered.filter(booking => 
            this.isBookingApproved(booking) && booking.adminFeeStatus !== 'paid'
          );
        }
      }

      // Search filter
      if (this.searchQuery) {
        const query = this.searchQuery.toLowerCase();
        filtered = filtered.filter(booking => 
          (booking.fullName?.toLowerCase().includes(query)) ||
          (this.getShopName(booking.ownerUID)?.toLowerCase().includes(query)) ||
          (booking.machineName?.toLowerCase().includes(query)) ||
          (booking.paymentMethod?.toLowerCase().includes(query))
        );
      }

      return filtered;
    },

    filteredCommissionTotal() {
      return this.filteredBookings.reduce((sum, booking) => {
        if (booking.adminFeeStatus === 'paid') {
          return sum + (Number(booking.adminFee) || this.calculateAdminFee(booking));
        }
        return sum;
      }, 0);
    },

    averageRating() {
      if (this.feedbacks.length === 0) return 0;
      const total = this.feedbacks.reduce((sum, feedback) => sum + (feedback.rating || 0), 0);
      return total / this.feedbacks.length;
    },

    complimentsCount() {
      return this.feedbacks.filter(f => f.type === 'compliment').length;
    },

    filteredFeedbacks() {
      let filtered = this.feedbacks;

      if (this.feedbackFilter !== 'all') {
        filtered = filtered.filter(f => f.type === this.feedbackFilter);
      }

      if (this.ratingFilter !== 'all') {
        filtered = filtered.filter(f => f.rating === parseInt(this.ratingFilter));
      }

      return filtered.sort((a, b) => {
        const dateA = a.createdAt?.toDate ? a.createdAt.toDate() : new Date(a.createdAt);
        const dateB = b.createdAt?.toDate ? b.createdAt.toDate() : new Date(b.createdAt);
        return dateB - dateA;
      });
    }
  },
  methods: {
    // ✅ CONSISTENT: Booking Status Helpers (same as payments)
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

    isBookingPending(booking) {
      return !this.isBookingApproved(booking) && !this.isBookingCancelled(booking);
    },

    getBookingStatus(booking) {
      if (this.isBookingCancelled(booking)) return 'cancelled';
      if (this.isBookingApproved(booking)) return 'approved';
      return 'pending';
    },

    getBookingRowClass(booking) {
      if (this.isBookingCancelled(booking)) return 'cancelled-booking';
      if (this.isBookingApproved(booking)) return 'approved-booking';
      return 'pending-booking';
    },

    async loadAnalyticsData() {
      try {
        console.log("🟡 Loading analytics data from Firebase...");
        this.loading = true;

        // Load shops
        const shopsSnapshot = await getDocs(collection(db, "owners"));
        this.shops = shopsSnapshot.docs.map(doc => ({
          id: doc.id,
          ...doc.data()
        }));

        // Load bookings
        const bookingsQuery = query(
          collection(db, "bookings"),
          orderBy("createdAt", "desc")
        );
        const bookingsSnapshot = await getDocs(bookingsQuery);
        
        this.allBookings = bookingsSnapshot.docs.map(doc => ({
          id: doc.id,
          ...doc.data()
        }));

        // Load feedbacks
        await this.loadFeedbacks();

        console.log("✅ Analytics data loaded:");
        console.log("📊 Total bookings:", this.allBookings.length);
        console.log("💰 Total admin revenue:", this.totalAdminRevenue);
        console.log("⏳ Pending revenue:", this.pendingAdminRevenue);
        
        this.loading = false;

      } catch (error) {
        console.error("❌ Error loading analytics data:", error);
        this.loading = false;
      }
    },

    async loadFeedbacks() {
      try {
        const feedbacksQuery = query(
          collection(db, "systemFeedbacks"),
          orderBy("createdAt", "desc")
        );
        const feedbacksSnapshot = await getDocs(feedbacksQuery);
        this.feedbacks = feedbacksSnapshot.docs.map(doc => ({
          id: doc.id,
          ...doc.data()
        }));
        
        console.log("✅ Feedbacks loaded:", this.feedbacks.length);
      } catch (error) {
        console.error("❌ Error loading feedbacks:", error);
      }
    },

    // Amount calculations
    getBookingAmount(booking) {
      const amount = booking.finalAmount || booking.totalPrice || booking.amount || 0;
      return this.safeParseNumber(amount);
    },

    getAdminFee(booking) {
      if (booking.adminFee !== undefined && booking.adminFee !== null) {
        const fee = this.safeParseNumber(booking.adminFee);
        if (fee > 0) return fee;
      }
      
      const amount = this.getBookingAmount(booking);
      return this.calculateAdminFee(amount);
    },

    safeParseNumber(value) {
      if (value === undefined || value === null) return 0;
      const num = typeof value === 'number' ? value : parseFloat(value);
      if (isNaN(num) || !isFinite(num)) return 0;
      if (num > 1000000) return 0;
      return Math.round(num * 100) / 100;
    },

    calculateAdminFee(amount) {
      if (!amount || amount <= 0) return 0;
      const fee = amount * 0.1;
      return Math.round(fee * 100) / 100;
    },

    calculateBarHeight(revenue) {
      if (this.maxRevenue === 0 || revenue === 0) return 0;
      const logMax = Math.log10(this.maxRevenue + 1);
      const logRevenue = Math.log10(revenue + 1);
      const height = (logRevenue / logMax) * 80;
      return Math.max(height, 8);
    },

    getShopName(ownerUID) {
      const shop = this.shops.find(s => s.id === ownerUID);
      return shop?.shopName || 'Unknown Shop';
    },

    getShopLocation(shopName) {
      const shop = this.shops.find(s => s.shopName === shopName);
      return shop?.shopAddress?.split(',')[0] || 'Unknown Location';
    },

    getPaymentIcon(method) {
      const icons = {
        'COD': 'fa-money-bill-wave',
        'PayPal': 'fa-credit-card'
      };
      return icons[method] || 'fa-money-bill-wave';
    },

    formatPaymentMethod(method) {
      if (!method) return 'COD';
      const methodStr = method.toString().toLowerCase();
      const methods = {
        'cod': 'COD',
        'cash': 'COD',
        'paypal': 'PayPal',
        'gcash': 'PayPal',
        'maya': 'PayPal',
        'bank': 'PayPal',
        'card': 'PayPal'
      };
      return methods[methodStr] || 'COD';
    },

    formatFeedbackType(type) {
      const types = {
        compliment: 'Compliment',
        system_feedback: 'System Feedback',
        complaint: 'Complaint'
      };
      return types[type] || type;
    },

    formatPrice(price) {
      const numPrice = this.safeParseNumber(price);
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

    printReport() {
      const printWindow = window.open('', '_blank');
      // Print implementation
    },

    exportToExcel() {
      const headers = ['Booking ID', 'Customer', 'Shop', 'Machine', 'Amount', 'Admin Fee', 'Commission Status', 'Booking Status', 'Payment Method', 'Date'];
      const csvData = this.filteredBookings.map(booking => [
        booking.id,
        booking.fullName || 'N/A',
        this.getShopName(booking.ownerUID),
        booking.machineName || 'N/A',
        this.getBookingAmount(booking),
        this.getAdminFee(booking),
        booking.adminFeeStatus || 'pending',
        this.getBookingStatus(booking),
        this.formatPaymentMethod(booking.paymentMethod),
        this.formatDate(booking.createdAt)
      ]);

      const csvContent = [headers, ...csvData]
        .map(row => row.map(field => `"${field}"`).join(','))
        .join('\n');

      const blob = new Blob([csvContent], { type: 'text/csv' });
      const url = window.URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `karebook-analytics-${new Date().toISOString().split('T')[0]}.csv`;
      a.click();
      window.URL.revokeObjectURL(url);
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
        this.$router.push("/admin-login");
      });
    }
  },

  async mounted() {
    if (!localStorage.getItem("isLoggedIn") || localStorage.getItem("userRole") !== "admin") {
      this.$router.push("/login");
    } else {
      await this.loadAnalyticsData();
    }
  }
};
</script>

<style scoped>
.admin-analytics {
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
}

/* ===== MAIN ===== */
.main {
  flex: 1;
  max-width: 1900px;
  margin: 100px auto 80px;
  padding: 0 2rem;
  width: 100%;
}

/* Report Controls */
.report-controls {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2rem;
  padding: 1.5rem;
  background: white;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  margin-top: 20px;
}

.controls-left h2 {
  margin: 0 0 0.5rem 0;
  color: #111827;
  font-size: 1.5rem;
}

.controls-left p {
  margin: 0;
  color: #6b7280;
}

.controls-right {
  display: flex;
  gap: 1rem;
}

.print-btn, .export-btn {
  padding: 0.75rem 1.5rem;
  border: none;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  transition: all 0.3s;
}

.print-btn {
  background: #3b82f6;
  color: white;
}

.print-btn:hover {
  background: #2563eb;
}

.export-btn {
  background: #10b981;
  color: white;
}

.export-btn:hover {
  background: #059669;
}

/* Loading State */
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

/* Analytics Grid */
.analytics-grid {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
  margin-bottom: 2rem;
}

.card {
  background: #fff;
  border-radius: 12px;
  padding: 1.5rem;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.card.full-width {
  width: 100%;
}

/* Revenue Section */
.revenue-section {
  margin-bottom: 1.5rem;
}

.revenue-chart {
  height: 250px;
  display: flex;
  align-items: end;
  gap: 1rem;
  padding: 1rem 0;
  position: relative;
}

.chart-bars {
  display: flex;
  align-items: end;
  justify-content: space-between;
  gap: 1.5rem;
  flex: 1;
  height: 100%;
}

.chart-bar {
  display: flex;
  flex-direction: column;
  align-items: center;
  flex: 1;
  height: 100%;
  justify-content: flex-end;
}

.bar {
  background: linear-gradient(135deg, #a855f7, #7c3aed);
  width: 50px;
  border-radius: 4px 4px 0 0;
  position: relative;
  min-height: 5px;
  transition: height 0.3s ease;
  max-height: 95%;
}

.bar-value {
  position: absolute;
  top: -30px;
  left: 50%;
  transform: translateX(-50%);
  font-size: 0.75rem;
  font-weight: 600;
  color: #374151;
  white-space: nowrap;
  background: white;
  padding: 2px 6px;
  border-radius: 4px;
  box-shadow: 0 1px 3px rgba(0,0,0,0.1);
  border: 1px solid #e5e7eb;
}

.month-label {
  margin-top: 0.5rem;
  font-size: 0.9rem;
  color: #6b7280;
  font-weight: 500;
}

/* Bottom Section - Three Equal Cards */
.bottom-section {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1.5rem;
  margin-bottom: 1.5rem;
}

.bottom-section .card {
  height: 100%;
  display: flex;
  flex-direction: column;
}

/* Payment Stats - New Design */
.payment-stats {
  margin-top: 1rem;
  flex: 1;
}

.payment-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.8rem 0;
  border-bottom: 1px solid #f3f4f6;
}

.payment-info {
  display: flex;
  justify-content: space-between;
  align-items: center;
  width: 100%;
}

.payment-name {
  font-weight: 500;
  color: #374151;
}

.payment-count {
  font-weight: 600;
  color: #a855f7;
}

.payment-badge.cod {
  background: #dcfce7;
  color: #166534;
}

.payment-badge.paypal {
  background: #dbeafe;
  color: #1e40af;
}

/* Top Shops */
.top-shops {
  list-style: none;
  padding: 0;
  margin: 0;
  flex: 1;
}

.top-shops li {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0.8rem 0.5rem;
  border-bottom: 1px solid #e5e7eb;
}

.rank {
  background: #e5e7eb;
  width: 28px;
  height: 28px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 600;
  margin-right: 0.8rem;
  font-size: 0.9rem;
}

.details {
  flex: 1;
}

.details h4 {
  margin: 0 0 0.2rem 0;
  font-size: 0.95rem;
}

.details p {
  margin: 0;
  color: #6b7280;
  font-size: 0.85rem;
}

.revenue {
  font-weight: 700;
  color: #059669;
  font-size: 1rem;
}

/* Stats Grid */
.stats-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
  margin-top: 1rem;
  flex: 1;
}

.stat-item {
  text-align: center;
  padding: 1rem;
  background: #f8fafc;
  border-radius: 8px;
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.stat-value {
  font-size: 1.5rem;
  font-weight: 800;
  color: #111827;
  margin-bottom: 0.3rem;
}

.stat-label {
  font-size: 0.85rem;
  color: #6b7280;
  font-weight: 500;
}

/* Table Styles */
.table-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.5rem;
}

.table-header h3 {
  margin: 0;
  color: #111827;
}

.table-actions {
  display: flex;
  gap: 1rem;
  align-items: center;
}

.search-input {
  padding: 0.5rem 1rem;
  border: 1px solid #d1d5db;
  border-radius: 6px;
  font-size: 0.9rem;
  width: 200px;
}

.filter-select {
  padding: 0.5rem;
  border: 1px solid #d1d5db;
  border-radius: 6px;
  font-size: 0.9rem;
  background: white;
}

.table-container {
  overflow-x: auto;
}

.transactions-table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.9rem;
}

.transactions-table th {
  background: #f8fafc;
  padding: 1rem;
  text-align: left;
  font-weight: 600;
  color: #374151;
  border-bottom: 1px solid #e5e7eb;
}

.transactions-table td {
  padding: 1rem;
  border-bottom: 1px solid #f3f4f6;
}

.booking-id {
  font-family: 'Courier New', monospace;
  font-size: 0.8rem;
  color: #6b7280;
}

.amount {
  font-weight: 600;
  color: #059669;
}

.admin-fee {
  font-weight: 600;
  color: #a855f7;
}

.date {
  color: #6b7280;
  font-size: 0.85rem;
}


.payment-badge.cod {
  background: #dcfce7;
  color: #166534;
}

.payment-badge.paypal {
  background: #dbeafe;
  color: #1e40af;
}
.payment-badge {
  padding: 0.3rem 0.8rem;
  border-radius: 12px;
  font-size: 0.8rem;
  font-weight: 600;
  text-transform: uppercase;
}

.payment-badge.cod {
  background: #dcfce7;
  color: #166534;
}


.status-badge {
  padding: 0.3rem 0.8rem;
  border-radius: 12px;
  font-size: 0.8rem;
  font-weight: 600;
  text-transform: capitalize;
}

.status-badge.completed {
  background: #dcfce7;
  color: #166534;
}

.status-badge.active {
  background: #fef3c7;
  color: #92400e;
}

.status-badge.pending {
  background: #fef3c7;
  color: #92400e;
}

.status-badge.cancelled {
  background: #fee2e2;
  color: #dc2626;
}

.no-data {
  text-align: center;
  padding: 3rem;
  color: #6b7280;
}

.table-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 1rem;
  padding-top: 1rem;
  border-top: 1px solid #e5e7eb;
}

.pagination-info {
  color: #6b7280;
  font-size: 0.9rem;
}

/* Feedback Button */
.feedback-btn {
  padding: 0.75rem 1.5rem;
  border: none;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  transition: all 0.3s;
  background: #8b5cf6;
  color: white;
}

.feedback-btn:hover {
  background: #7c3aed;
  transform: translateY(-2px);
}

/* Modal Styles */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 10000;
  padding: 1rem;
}

.modal-content {
  background: white;
  border-radius: 12px;
  width: 90%;
  max-width: 800px;
  max-height: 90vh;
  overflow: hidden;
  box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1);
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.5rem;
  border-bottom: 1px solid #e5e7eb;
  background: #f8fafc;
}

.modal-header h3 {
  margin: 0;
  color: #111827;
  font-size: 1.25rem;
}

.close-btn {
  background: none;
  border: none;
  font-size: 1.25rem;
  cursor: pointer;
  color: #6b7280;
  padding: 0.5rem;
  border-radius: 6px;
}

.close-btn:hover {
  background: #f3f4f6;
  color: #374151;
}

.modal-body {
  padding: 1.5rem;
  max-height: calc(90vh - 80px);
  overflow-y: auto;
}

/* Feedback Stats */
.feedback-stats {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
  margin-bottom: 1.5rem;
}

.feedback-stat {
  text-align: center;
  padding: 1rem;
  background: #f8fafc;
  border-radius: 8px;
  border: 1px solid #e5e7eb;
}

.feedback-stat .stat-value {
  font-size: 1.5rem;
  font-weight: 800;
  color: #8b5cf6;
  margin-bottom: 0.3rem;
}

.feedback-stat .stat-label {
  font-size: 0.85rem;
  color: #6b7280;
  font-weight: 500;
}

/* Feedback Filters */
.feedback-filters {
  display: flex;
  gap: 1rem;
  margin-bottom: 1.5rem;
  flex-wrap: wrap;
}

.feedback-filters .filter-select {
  padding: 0.5rem;
  border: 1px solid #d1d5db;
  border-radius: 6px;
  font-size: 0.9rem;
  background: white;
  min-width: 150px;
}

/* Feedback List */
.feedback-list {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.feedback-item {
  background: #f8fafc;
  border-radius: 8px;
  padding: 1.25rem;
  border: 1px solid #e5e7eb;
  transition: all 0.3s ease;
}

.feedback-item:hover {
  background: #f0f9ff;
  border-color: #bfdbfe;
}

.feedback-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 0.75rem;
}

.user-info {
  display: flex;
  flex-direction: column;
}

.user-info strong {
  color: #111827;
  margin-bottom: 0.2rem;
}

.user-info small {
  color: #6b7280;
  font-size: 0.8rem;
}

.feedback-meta {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 0.5rem;
}

.rating {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.stars {
  display: flex;
  gap: 0.1rem;
}

.stars .fa-star {
  color: #d1d5db;
  font-size: 0.8rem;
}

.stars .fa-star.filled {
  color: #f59e0b;
}

.rating-value {
  font-size: 0.8rem;
  color: #6b7280;
  font-weight: 600;
}

.feedback-type {
  padding: 0.2rem 0.6rem;
  border-radius: 12px;
  font-size: 0.7rem;
  font-weight: 600;
  text-transform: uppercase;
}

.feedback-type.compliment {
  background: #dcfce7;
  color: #166534;
}

.feedback-type.system_feedback {
  background: #dbeafe;
  color: #1e40af;
}

.feedback-content {
  margin-bottom: 0.75rem;
}

.feedback-content p {
  margin: 0 0 0.5rem 0;
  color: #374151;
  line-height: 1.5;
}

.feedback-context {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
}

.feedback-context small {
  color: #6b7280;
  font-size: 0.75rem;
  background: white;
  padding: 0.2rem 0.5rem;
  border-radius: 4px;
  border: 1px solid #e5e7eb;
}

.feedback-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 0.8rem;
}

.feedback-footer .date {
  color: #6b7280;
}

.feedback-footer .status {
  padding: 0.2rem 0.6rem;
  border-radius: 12px;
  font-weight: 600;
  text-transform: capitalize;
  font-size: 0.7rem;
}

.feedback-footer .status.new {
  background: #fef3c7;
  color: #92400e;
}

.feedback-footer .status.read {
  background: #dcfce7;
  color: #166534;
}

.no-feedback {
  text-align: center;
  padding: 3rem;
  color: #6b7280;
  background: #f8fafc;
  border-radius: 8px;
  border: 1px dashed #d1d5db;
}

.commission-stats {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  margin-top: 1rem;
}

.commission-item {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1rem;
  border-radius: 8px;
  border: 1px solid #e5e7eb;
}

.commission-item.paid {
  background: rgba(16, 185, 129, 0.05);
  border-color: rgba(16, 185, 129, 0.2);
}

.commission-item.pending {
  background: rgba(245, 158, 11, 0.05);
  border-color: rgba(245, 158, 11, 0.2);
}

.commission-icon {
  font-size: 1.5rem;
  width: 50px;
  height: 50px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.commission-item.paid .commission-icon {
  background: rgba(16, 185, 129, 0.1);
  color: #10b981;
}

.commission-item.pending .commission-icon {
  background: rgba(245, 158, 11, 0.1);
  color: #f59e0b;
}

.commission-info h4 {
  margin: 0 0 0.3rem 0;
  font-size: 0.9rem;
  color: #374151;
}

.commission-info .amount {
  font-size: 1.2rem;
  font-weight: 700;
  margin: 0 0 0.2rem 0;
}

.commission-item.paid .amount {
  color: #10b981;
}

.commission-item.pending .amount {
  color: #f59e0b;
}

.commission-info .count {
  color: #6b7280;
  font-size: 0.8rem;
  margin: 0;
}

/* Payment Methods Grid */
.payment-methods-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1rem;
  margin-top: 1rem;
}

.payment-method-card {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1.5rem;
  background: #f8fafc;
  border-radius: 8px;
  border: 1px solid #e5e7eb;
  transition: all 0.3s ease;
}

.payment-method-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.payment-icon {
  width: 60px;
  height: 60px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.5rem;
}

.payment-icon.cod {
  background: rgba(16, 185, 129, 0.1);
  color: #10b981;
}

.payment-icon.paypal {
  background: rgba(59, 130, 246, 0.1);
  color: #3b82f6;
}

.payment-info h4 {
  margin: 0 0 0.3rem 0;
  color: #111827;
}

.transaction-count {
  font-weight: 600;
  color: #374151;
  margin: 0 0 0.2rem 0;
}

.percentage {
  color: #6b7280;
  font-size: 0.85rem;
  margin: 0;
}

/* Commission Badge */
.commission-badge {
  padding: 0.3rem 0.8rem;
  border-radius: 12px;
  font-size: 0.8rem;
  font-weight: 600;
  text-transform: capitalize;
}

.commission-badge.paid {
  background: #dcfce7;
  color: #166534;
}

.commission-badge.pending {
  background: #fef3c7;
  color: #92400e;
}

/* Revenue Summary */
.revenue-summary {
  display: flex;
  justify-content: space-between;
  margin-top: 1rem;
  padding-top: 1rem;
  border-top: 1px solid #e5e7eb;
  flex-wrap: wrap;
  gap: 1rem;
}

.revenue-summary .summary-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.3rem;
}

.revenue-summary .summary-item span {
  font-size: 0.85rem;
  color: #6b7280;
}

.revenue-summary .summary-item strong {
  font-size: 1rem;
  color: #111827;
  font-weight: 700;
}

/* Table Row Styles */
.approved-booking {
  background: rgba(16, 185, 129, 0.02);
}

.cancelled-booking {
  background: rgba(239, 68, 68, 0.02);
}

.pending-booking {
  background: rgba(245, 158, 11, 0.02);
}

/* Table Footer */
.table-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 1rem;
  padding-top: 1rem;
  border-top: 1px solid #e5e7eb;
  flex-wrap: wrap;
  gap: 1rem;
}

.pagination-info {
  color: #6b7280;
  font-size: 0.9rem;
}

/* Responsive Design for Modal */
@media (max-width: 768px) {
  .modal-content {
    width: 95%;
    margin: 1rem;
  }
  
  .feedback-stats {
    grid-template-columns: 1fr;
  }
  
  .feedback-header {
    flex-direction: column;
    gap: 1rem;
  }
  
  .feedback-meta {
    align-items: flex-start;
  }
  
  .feedback-filters {
    flex-direction: column;
  }
}

.debug-info {
  background: #fff3cd;
  border: 1px solid #ffeaa7;
  border-radius: 8px;
  padding: 1rem;
  margin-bottom: 1rem;
  font-family: monospace;
  font-size: 0.8rem;
}

.debug-info h4 {
  margin: 0 0 0.5rem 0;
  color: #856404;
}

.debug-info p {
  margin: 0.2rem 0;
  color: #856404;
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

/* Print Styles */
@media print {
  .header, .footer, .report-controls, .nav-links,
  .revenue-section, .bottom-section, .table-header,
  .table-actions, .table-footer {
    display: none !important;
  }
  
  .main {
    margin: 0;
    padding: 0;
  }
  
  .printable-table {
    box-shadow: none;
    border: none;
    padding: 0;
  }
}

/* Responsive Design */
@media (max-width: 1024px) {
  .bottom-section {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 768px) {
  .analytics-grid {
    grid-template-columns: 1fr;
  }
  
  .report-controls {
    flex-direction: column;
    gap: 1rem;
    text-align: center;
  }
  
  .table-header {
    flex-direction: column;
    gap: 1rem;
    align-items: stretch;
  }
  
  .table-actions {
    justify-content: center;
  }
  
  .chart-bars {
    gap: 0.5rem;
  }
  
  .bar {
    width: 30px;
  }
}
</style>