<template>
  <div class="owner-dashboard">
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
        </div>
      </nav>
    </header>

    <!-- ===== MAIN CONTENT ===== -->
    <main class="main">
      <div class="analytics-header">
        <h1 class="page-title">Analytics Overview</h1>
        <h2 class="shop-name">{{ shopName }}</h2>
      </div>

      <!-- Loading State -->
      <div v-if="loading" class="loading-state">
        <i class="fas fa-spinner fa-spin"></i>
        <p>Loading analytics...</p>
      </div>

      <div v-else class="analytics-content">
        <!-- Revenue Overview Section -->
        <div class="revenue-section">
          <div class="section-header">
            <h3>Revenue Overview</h3>
            <p class="section-subtitle">Last 5 months performance (Net Income)</p>
          </div>
          
          <!-- Revenue Chart -->
          <div class="chart-container">
            <div class="revenue-chart">
              <div class="chart-bars">
                <div 
                  v-for="(month, index) in revenueData" 
                  :key="month.name" 
                  class="chart-bar-container"
                  @click="showMonthDetails(month)"
                >
                  <div class="chart-bar" :style="{ height: (month.netRevenue / maxRevenue) * 150 + 'px' }">
                    <span class="bar-amount">₱{{ month.netRevenue.toLocaleString() }}</span>
                  </div>
                  <span class="month-label">{{ month.name }}</span>
                </div>
              </div>
            </div>
            <div class="chart-legend">
              <div class="legend-item">
                <span class="legend-color" style="background: #a855f7;"></span>
                <span>Net Monthly Revenue - Click bars for details</span>
              </div>
            </div>
          </div>

          <!-- Month Details Modal -->
          <div v-if="selectedMonth" class="month-details-modal">
            <div class="modal-content">
              <div class="modal-header">
                <h4>{{ selectedMonth.name }} Revenue Details</h4>
                <button class="close-btn" @click="selectedMonth = null">
                  <i class="fas fa-times"></i>
                </button>
              </div>
              <div class="modal-body">
                <div class="detail-item">
                  <span>Paid Bookings:</span>
                  <span>{{ selectedMonth.paidBookings }}</span>
                </div>
                <div class="detail-item">
                  <span>Cancelled with Fee:</span>
                  <span>{{ selectedMonth.cancelledWithFee }}</span>
                </div>
                <div class="detail-item">
                  <span>Total Revenue:</span>
                  <span>₱{{ selectedMonth.totalRevenue.toLocaleString() }}</span>
                </div>
                <div class="detail-item">
                  <span>Admin Fees:</span>
                  <span class="deduction">-₱{{ selectedMonth.adminFees.toLocaleString() }}</span>
                </div>
                <div class="detail-item">
                  <span>Delivery Costs:</span>
                  <span class="deduction">-₱{{ selectedMonth.deliveryCosts.toLocaleString() }}</span>
                </div>
                <div class="detail-item total">
                  <span><strong>Net Revenue:</strong></span>
                  <span><strong>₱{{ selectedMonth.netRevenue.toLocaleString() }}</strong></span>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Popular Machines Section -->
        <div class="machines-section">
          <div class="section-header">
            <h3>Popular Machines</h3>
            <p class="section-subtitle">Most booked items in your shop</p>
          </div>
          
          <div class="machines-list">
            <div v-if="popularMachines.length === 0" class="no-data">
              <i class="fas fa-microphone-slash"></i>
              <p>No machines have been booked yet</p>
            </div>
            <div v-for="(machine, index) in popularMachines" :key="machine.id" class="machine-item">
              <div class="machine-rank">{{ index + 1 }}</div>
              <div class="machine-info">
                <h4>{{ machine.name }}</h4>
                <p class="bookings-count">{{ machine.totalBookings }} bookings • ₱{{ machine.price }}/day</p>
                <p class="machine-status" :class="machine.status">{{ machine.status }}</p>
              </div>
              <div class="machine-revenue">
                <span class="revenue-amount">₱{{ machine.netRevenue.toLocaleString() }}</span>
                <small>{{ machine.paidBookings }} paid</small>
              </div>
            </div>
          </div>
        </div>

        <!-- Analytics Filters -->
        <div class="analytics-filters">
          <div class="filter-group">
            <label for="dateRange">Date Range</label>
            <select id="dateRange" v-model="selectedDateRange" @change="applyFilters">
              <option value="7days">Last 7 Days</option>
              <option value="30days">Last 30 Days</option>
              <option value="3months">Last 3 Months</option>
              <option value="5months" selected>Last 5 Months</option>
              <option value="1year">Last 1 Year</option>
            </select>
          </div>

          <div class="filter-group">
            <label for="machineFilter">Filter by Machine</label>
            <select id="machineFilter" v-model="selectedMachine" @change="applyFilters">
              <option value="all">All Machines</option>
              <option v-for="machine in allMachines" :key="machine.id" :value="machine.id">
                {{ machine.name }} (₱{{ machine.price }}/day)
              </option>
            </select>
          </div>

          <div class="export-options">
            <button class="export-btn print" @click="printReport">
              <i class="fas fa-print"></i> Print Report
            </button>
          </div>
        </div>

        <!-- Quick Stats -->
        <div class="quick-stats">
          <div class="stat-card">
            <div class="stat-icon total-revenue">
              <i class="fas fa-money-bill-wave"></i>
            </div>
            <div class="stat-info">
              <h4>Total Revenue</h4>
              <span class="stat-amount">₱{{ totalRevenue.toLocaleString() }}</span>
              <small>Before fees</small>
            </div>
          </div>
          
          <div class="stat-card">
            <div class="stat-icon total-fees">
              <i class="fas fa-percentage"></i>
            </div>
            <div class="stat-info">
              <h4>Total Fees</h4>
              <span class="stat-amount">₱{{ totalFees.toLocaleString() }}</span>
              <small>Admin + Delivery</small>
            </div>
          </div>
          
          <div class="stat-card">
            <div class="stat-icon net-revenue">
              <i class="fas fa-chart-line"></i>
            </div>
            <div class="stat-info">
              <h4>Net Revenue</h4>
              <span class="stat-amount">₱{{ netRevenue.toLocaleString() }}</span>
              <small>After all fees</small>
            </div>
          </div>
          
          <div class="stat-card">
            <div class="stat-icon total-bookings">
              <i class="fas fa-calendar-check"></i>
            </div>
            <div class="stat-info">
              <h4>Total Bookings</h4>
              <span class="stat-amount">{{ totalBookings.toLocaleString() }}</span>
              <small>{{ paidBookings }} paid</small>
            </div>
          </div>
        </div>

        <!-- Detailed Breakdown with View Button -->
        <div class="breakdown-section">
          <div class="section-header">
            <h3>Revenue Breakdown</h3>
            <p class="section-subtitle">Detailed financial analysis</p>
            <button class="view-details-btn" @click="showBreakdownDetails = !showBreakdownDetails">
              <i class="fas" :class="showBreakdownDetails ? 'fa-eye-slash' : 'fa-eye'"></i>
              {{ showBreakdownDetails ? 'Hide Details' : 'View Details' }}
            </button>
          </div>
          
          <div v-if="showBreakdownDetails" class="breakdown-grid">
            <div class="breakdown-card">
              <h4>Income Sources</h4>
              <div class="breakdown-item">
                <span>Paid Bookings:</span>
                <span>₱{{ paidBookingsRevenue.toLocaleString() }}</span>
              </div>
              <div class="breakdown-item">
                <span>Cancellation Fees:</span>
                <span>₱{{ cancellationRevenue.toLocaleString() }}</span>
              </div>
              <div class="breakdown-item total">
                <span><strong>Total Revenue:</strong></span>
                <span><strong>₱{{ totalRevenue.toLocaleString() }}</strong></span>
              </div>
            </div>
            
            <div class="breakdown-card">
              <h4>Deductions</h4>
              <div class="breakdown-item">
                <span>Admin Fees:</span>
                <span class="deduction">-₱{{ adminFees.toLocaleString() }}</span>
              </div>
              <div class="breakdown-item">
                <span>Delivery Costs:</span>
                <span class="deduction">-₱{{ deliveryCosts.toLocaleString() }}</span>
              </div>
              <div class="breakdown-item total net">
                <span><strong>Net Revenue:</strong></span>
                <span><strong>₱{{ netRevenue.toLocaleString() }}</strong></span>
              </div>
            </div>

            <div class="breakdown-card">
              <h4>Booking Statistics</h4>
              <div class="breakdown-item">
                <span>Total Bookings:</span>
                <span>{{ totalBookings }}</span>
              </div>
              <div class="breakdown-item">
                <span>Paid Bookings:</span>
                <span class="completed">{{ paidBookings }}</span>
              </div>
              <div class="breakdown-item">
                <span>Cancelled with Fee:</span>
                <span class="cancelled">{{ cancelledWithFeeBookings }}</span>
              </div>
              <div class="breakdown-item">
                <span>Active Machines:</span>
                <span>{{ activeMachines }}/{{ totalMachines }}</span>
              </div>
            </div>
          </div>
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
  collection, 
  getDocs
} from "firebase/firestore";
import { getAuth, onAuthStateChanged, signOut } from "firebase/auth";

export default {
  name: "OwnerAnalytics",
  data() {
    return {
      loading: true,
      currentUser: null,
      shopName: "Victoria Karaoke Hub",
      bookings: [],
      machines: [],
      selectedDateRange: '5months',
      selectedMachine: 'all',
      selectedMonth: null,
      showBreakdownDetails: false,
      
      revenueData: [],
      popularMachines: []
    }
  },
  computed: {
    maxRevenue() {
      const revenues = this.revenueData.map(m => m.netRevenue);
      return Math.max(...revenues, 1000);
    },
    
    // ✅ FIXED: Total Revenue - PAID bookings + CANCELLED with fee ONLY
    totalRevenue() {
      return this.bookings.reduce((sum, booking) => {
        // ✅ 1. REFUNDED BOOKINGS - ZERO REVENUE
        if (booking.refundStatus === 'completed' || booking.paymentStatus === 'refunded') {
          return sum;
        }

        // ✅ 2. PAID BOOKINGS - Use netAmount from database
        if (booking.paymentStatus === 'paid' || booking.isPaid === true) {
          const netAmount = parseInt(booking.netAmount) || 0;
          return sum + netAmount;
        }
        // ✅ 3. CANCELLED WITH FEE - Use cancellationFee from database
        else if ((booking.paymentStatus === 'cancelled' || booking.status === 'cancelled') && 
                 (parseInt(booking.cancellationFee) || 0) > 0) {
          const cancellationFee = parseInt(booking.cancellationFee) || 0;
          return sum + cancellationFee;
        }
        // ✅ 4. OTHER STATUS - NO REVENUE (including cancelled without fee)
        return sum;
      }, 0);
    },
    
    // ✅ ADDED: Paid bookings revenue only
    paidBookingsRevenue() {
      return this.bookings
        .filter(booking => (booking.paymentStatus === 'paid' || booking.isPaid === true) &&
                          booking.refundStatus !== 'completed' && 
                          booking.paymentStatus !== 'refunded')
        .reduce((sum, booking) => sum + (parseInt(booking.netAmount) || 0), 0);
    },
    
    // ✅ ADDED: Cancellation revenue only
    cancellationRevenue() {
      return this.bookings
        .filter(booking => (booking.status === 'cancelled' || booking.paymentStatus === 'cancelled') && 
                          (parseInt(booking.cancellationFee) || 0) > 0 &&
                          booking.refundStatus !== 'completed' && 
                          booking.paymentStatus !== 'refunded')
        .reduce((sum, booking) => sum + (parseInt(booking.cancellationFee) || 0), 0);
    },
    
    // ✅ FIXED: Admin fees - from PAID bookings + CANCELLED with fee
    adminFees() {
      return this.bookings.reduce((sum, booking) => {
        // ✅ PAID BOOKINGS - Use adminFee from database
        if ((booking.paymentStatus === 'paid' || booking.isPaid === true) &&
            booking.refundStatus !== 'completed' && 
            booking.paymentStatus !== 'refunded') {
          const adminFee = parseInt(booking.adminFee) || 0;
          return sum + adminFee;
        }
        // ✅ CANCELLED WITH FEE - Calculate 10% admin fee on cancellation
        else if ((booking.status === 'cancelled' || booking.paymentStatus === 'cancelled') && 
                 (parseInt(booking.cancellationFee) || 0) > 0 &&
                 booking.refundStatus !== 'completed' && 
                 booking.paymentStatus !== 'refunded') {
          const cancellationFee = parseInt(booking.cancellationFee) || 0;
          return sum + Math.round(cancellationFee * 0.10);
        }
        return sum;
      }, 0);
    },
    
    // ✅ FIXED: Delivery costs - from PAID bookings only
    deliveryCosts() {
      return this.bookings
        .filter(booking => (booking.paymentStatus === 'paid' || booking.isPaid === true) &&
                          booking.refundStatus !== 'completed' && 
                          booking.paymentStatus !== 'refunded')
        .reduce((sum, booking) => sum + (parseInt(booking.deliveryFee) || 0), 0);
    },
    
    totalFees() {
      return this.adminFees + this.deliveryCosts;
    },
    
    netRevenue() {
      return this.totalRevenue - this.totalFees;
    },
    
    // ✅ FIXED: Total bookings count - include PAID + CANCELLED with fee
    totalBookings() {
      return this.bookings.filter(booking => 
        ((booking.paymentStatus === 'paid' || booking.isPaid === true) || 
         ((booking.status === 'cancelled' || booking.paymentStatus === 'cancelled') && 
          (parseInt(booking.cancellationFee) || 0) > 0)) &&
        booking.refundStatus !== 'completed' && 
        booking.paymentStatus !== 'refunded'
      ).length;
    },

    // ✅ ADDED: Paid bookings count
    paidBookings() {
      return this.bookings.filter(booking => 
        (booking.paymentStatus === 'paid' || booking.isPaid === true) &&
        booking.refundStatus !== 'completed' && 
        booking.paymentStatus !== 'refunded'
      ).length;
    },

    // ✅ ADDED: Cancelled with fee bookings count
    cancelledWithFeeBookings() {
      return this.bookings.filter(booking => 
        (booking.status === 'cancelled' || booking.paymentStatus === 'cancelled') && 
        (parseInt(booking.cancellationFee) || 0) > 0 &&
        booking.refundStatus !== 'completed' && 
        booking.paymentStatus !== 'refunded'
      ).length;
    },

    // ✅ ADDED: Machine statistics
    totalMachines() {
      return this.machines.length;
    },

    activeMachines() {
      return this.machines.filter(machine => machine.status === 'available').length;
    },
    
    allMachines() {
      const machines = this.machines.map(machine => ({
        id: machine.id,
        name: machine.name,
        price: machine.price || machine.pricePerDay || 0
      }));
      return machines;
    }
  },
  methods: {
    showMonthDetails(month) {
      this.selectedMonth = month;
    },

    // 🔥 FIXED ANALYTICS - Same logic as Owner Payments
    async loadAnalyticsData() {
      try {
        if (!this.currentUser) return;

        console.log("🟡 Loading analytics data for owner:", this.currentUser.uid);
        this.loading = true;

        // ✅ KUHAIN ANG MACHINES NG CURRENT OWNER
        const machinesSnapshot = await getDocs(collection(db, "videokeMachines"));
        this.machines = machinesSnapshot.docs
          .map(doc => ({
            id: doc.id,
            ...doc.data()
          }))
          .filter(machine => machine.ownerUID === this.currentUser.uid);

        console.log("✅ Machines found for owner:", this.machines.length);

        // ✅ KUHAIN ANG LAHAT NG BOOKINGS
        const bookingsSnapshot = await getDocs(collection(db, "bookings"));
        
        // ✅ FILTER: Bookings ng current owner ONLY
        this.bookings = bookingsSnapshot.docs
          .map(doc => ({
            id: doc.id,
            ...doc.data()
          }))
          .filter(booking => booking.ownerUID === this.currentUser.uid);

        console.log("✅ Bookings found for analytics:", this.bookings.length);
        
        // ✅ LOG DETAILED BREAKDOWN
        const paidBookings = this.bookings.filter(b => 
          (b.paymentStatus === 'paid' || b.isPaid === true) &&
          b.refundStatus !== 'completed' && 
          b.paymentStatus !== 'refunded'
        );
        
        const cancelledWithFee = this.bookings.filter(b => 
          (b.status === 'cancelled' || b.paymentStatus === 'cancelled') && 
          (parseInt(b.cancellationFee) || 0) > 0 &&
          b.refundStatus !== 'completed' && 
          b.paymentStatus !== 'refunded'
        );

        const refunded = this.bookings.filter(b => 
          b.refundStatus === 'completed' || b.paymentStatus === 'refunded'
        );

        console.log("📋 Bookings breakdown:", {
          total: this.bookings.length,
          paid: paidBookings.length,
          cancelledWithFee: cancelledWithFee.length,
          refunded: refunded.length,
          other: this.bookings.length - paidBookings.length - cancelledWithFee.length - refunded.length
        });

        // ✅ LOG REVENUE DETAILS
        paidBookings.forEach(booking => {
          console.log("💰 PAID Booking:", {
            machine: booking.machineName,
            netAmount: booking.netAmount,
            adminFee: booking.adminFee,
            deliveryFee: booking.deliveryFee,
            status: booking.status
          });
        });

        cancelledWithFee.forEach(booking => {
          console.log("❌ CANCELLED with Fee:", {
            machine: booking.machineName,
            cancellationFee: booking.cancellationFee,
            status: booking.status
          });
        });

        this.processRevenueData();
        this.processPopularMachines();

        console.log("✅ Analytics data loaded successfully");
        this.loading = false;

      } catch (error) {
        console.error("❌ Error loading analytics data:", error);
        this.loading = false;
      }
    },

    // 🔥 FIXED REVENUE PROCESSING - Same logic as Owner Payments
    processRevenueData() {
      // Start from November to current month (5 months total)
      const currentMonth = new Date().getMonth();
      const currentYear = new Date().getFullYear();
      const months = [];
      
      // Generate months from November to current month (5 months)
      for (let i = 4; i >= 0; i--) {
        const date = new Date(currentYear, currentMonth - i, 1);
        months.push({
          name: date.toLocaleDateString('en-US', { month: 'short', year: 'numeric' }),
          month: date.getMonth(),
          year: date.getFullYear()
        });
      }

      this.revenueData = months.map(month => {
        const monthBookings = this.bookings.filter(booking => {
          let bookingDate;
          
          // ✅ Handle different date formats - Use paidAt for revenue calculation
          if (booking.paidAt?.toDate) {
            bookingDate = booking.paidAt.toDate();
          } else if (booking.paidAt?.seconds) {
            bookingDate = new Date(booking.paidAt.seconds * 1000);
          } else if (booking.paidAt) {
            bookingDate = new Date(booking.paidAt);
          } else if (booking.createdAt?.toDate) {
            bookingDate = booking.createdAt.toDate();
          } else if (booking.createdAt?.seconds) {
            bookingDate = new Date(booking.createdAt.seconds * 1000);
          } else if (booking.createdAt) {
            bookingDate = new Date(booking.createdAt);
          } else {
            bookingDate = new Date(booking.date || 0);
          }

          return bookingDate.getMonth() === month.month && 
                 bookingDate.getFullYear() === month.year;
        });

        // ✅ SAME LOGIC AS OWNER PAYMENTS:
        let totalRevenue = 0;
        let adminFees = 0;
        let deliveryCosts = 0;
        let paidBookings = 0;
        let cancelledWithFee = 0;

        monthBookings.forEach(booking => {
          // ✅ 1. REFUNDED BOOKINGS - ZERO REVENUE
          if (booking.refundStatus === 'completed' || booking.paymentStatus === 'refunded') {
            console.log("🔄 REFUNDED Booking - NO REVENUE:", booking.machineName);
            return;
          }

          // ✅ 2. PAID BOOKINGS - Use netAmount from database
          if (booking.paymentStatus === 'paid' || booking.isPaid === true) {
            const netAmount = parseInt(booking.netAmount) || 0;
            const adminFee = parseInt(booking.adminFee) || 0;
            const deliveryFee = parseInt(booking.deliveryFee) || 0;
            
            totalRevenue += netAmount;
            adminFees += adminFee;
            deliveryCosts += deliveryFee;
            paidBookings++;
            
            console.log("💰 PAID Booking - ADD NET AMOUNT:", {
              machine: booking.machineName,
              netAmount: netAmount,
              adminFee: adminFee,
              deliveryFee: deliveryFee
            });
          }
          // ✅ 3. CANCELLED WITH FEE - Use cancellationFee from database
          else if ((booking.paymentStatus === 'cancelled' || booking.status === 'cancelled') && 
                  (parseInt(booking.cancellationFee) || 0) > 0) {
            const cancellationFee = parseInt(booking.cancellationFee) || 0;
            const cancellationAdminFee = Math.round(cancellationFee * 0.10);
            
            totalRevenue += cancellationFee;
            adminFees += cancellationAdminFee;
            cancelledWithFee++;
            
            console.log("❌ CANCELLED with Fee - ADD CANCELLATION FEE:", {
              machine: booking.machineName,
              cancellationFee: cancellationFee,
              adminFee: cancellationAdminFee
            });
          }
          // ✅ 4. OTHER STATUS - NO REVENUE (including cancelled without fee)
          else {
            console.log("⚠️ Other Status - NO REVENUE:", {
              machine: booking.machineName,
              status: booking.status,
              paymentStatus: booking.paymentStatus,
              cancellationFee: booking.cancellationFee
            });
          }
        });

        const netRevenue = totalRevenue - adminFees - deliveryCosts;

        console.log(`💰 ${month.name} revenue:`, {
          totalRevenue,
          adminFees,
          deliveryCosts,
          netRevenue,
          totalBookings: monthBookings.length,
          paidBookings,
          cancelledWithFee
        });

        return {
          name: month.name,
          totalRevenue: totalRevenue,
          adminFees: adminFees,
          deliveryCosts: deliveryCosts,
          netRevenue: netRevenue,
          paidBookings: paidBookings,
          cancelledWithFee: cancelledWithFee
        };
      });
    },

    // 🔥 FIXED: Popular machines based on ACTUAL revenue-generating bookings
    processPopularMachines() {
      const machineStats = {};

      this.bookings.forEach(booking => {
        // ✅ SAME REVENUE LOGIC AS ABOVE:
        let revenue = 0;
        let isPaid = false;

        // Skip refunded bookings
        if (booking.refundStatus === 'completed' || booking.paymentStatus === 'refunded') {
          return;
        }

        // Paid bookings
        if (booking.paymentStatus === 'paid' || booking.isPaid === true) {
          revenue = parseInt(booking.netAmount) || 0;
          isPaid = true;
        }
        // Cancelled with fee
        else if ((booking.status === 'cancelled' || booking.paymentStatus === 'cancelled') && 
                 (parseInt(booking.cancellationFee) || 0) > 0) {
          const cancellationFee = parseInt(booking.cancellationFee) || 0;
          const cancellationAdminFee = Math.round(cancellationFee * 0.10);
          revenue = cancellationFee - cancellationAdminFee;
        }
        // Other status - no revenue (including cancelled without fee)
        else {
          return;
        }

        const machineId = booking.machineID || booking.machineName;
        const machineName = booking.machineName || 'Unknown Machine';
        
        if (!machineStats[machineId]) {
          // Find machine details from owner's machines
          const machineDetails = this.machines.find(machine => 
            machine.id === booking.machineID || 
            machine.name === booking.machineName
          );
          
          machineStats[machineId] = {
            id: machineId,
            name: machineName,
            price: machineDetails?.price || machineDetails?.pricePerDay || 0,
            status: machineDetails?.status || 'unknown',
            totalBookings: 0,
            paidBookings: 0,
            netRevenue: 0
          };
        }

        machineStats[machineId].totalBookings += 1;
        machineStats[machineId].netRevenue += revenue;
        
        if (isPaid) {
          machineStats[machineId].paidBookings += 1;
        }
      });

      this.popularMachines = Object.values(machineStats)
        .sort((a, b) => b.netRevenue - a.netRevenue)
        .slice(0, 5)
        .map((machine, index) => ({
          id: machine.id,
          name: machine.name,
          price: machine.price,
          status: machine.status,
          totalBookings: machine.totalBookings,
          paidBookings: machine.paidBookings,
          netRevenue: machine.netRevenue
        }));

      console.log("🎵 Popular machines:", this.popularMachines);
    },

    applyFilters() {
      this.processRevenueData();
      this.processPopularMachines();
    },

    printReport() {
      this.generatePrintableReport();
    },

    generatePrintableReport() {
      const printContent = `
        <html>
          <head>
            <title>Analytics Report - ${this.shopName}</title>
            <style>
              body { font-family: Arial, sans-serif; margin: 20px; line-height: 1.4; }
              .header { text-align: center; margin-bottom: 30px; border-bottom: 2px solid #333; padding-bottom: 15px; }
              .section { margin-bottom: 25px; }
              .section-title { font-size: 18px; font-weight: bold; margin-bottom: 10px; color: #333; border-bottom: 1px solid #ddd; padding-bottom: 5px; }
              .stats-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 15px; margin-bottom: 20px; }
              .stat-item { padding: 10px; background: #f9f9f9; border-radius: 5px; }
              .stat-label { font-weight: bold; color: #555; }
              .stat-value { font-size: 16px; font-weight: bold; color: #333; margin-top: 5px; }
              table { width: 100%; border-collapse: collapse; margin: 10px 0; }
              th, td { border: 1px solid #ddd; padding: 8px; text-align: left; }
              th { background-color: #f5f5f5; font-weight: bold; }
              .total { font-weight: bold; background-color: #f0f0f0; }
              .negative { color: #d32f2f; }
              .positive { color: #388e3c; }
              .footer { margin-top: 30px; text-align: center; font-size: 12px; color: #777; border-top: 1px solid #ddd; padding-top: 10px; }
              @media print {
                body { margin: 0; }
                .no-print { display: none; }
              }
            </style>
          </head>
          <body>
            <div class="header">
              <h1>Analytics Report</h1>
              <h2>${this.shopName}</h2>
              <p>Generated on: ${new Date().toLocaleDateString()}</p>
            </div>
            
            <div class="section">
              <div class="section-title">Financial Summary</div>
              <div class="stats-grid">
                <div class="stat-item">
                  <div class="stat-label">Total Revenue</div>
                  <div class="stat-value">₱${this.totalRevenue.toLocaleString()}</div>
                </div>
                <div class="stat-item">
                  <div class="stat-label">Total Fees</div>
                  <div class="stat-value negative">₱${this.totalFees.toLocaleString()}</div>
                </div>
                <div class="stat-item">
                  <div class="stat-label">Net Revenue</div>
                  <div class="stat-value positive">₱${this.netRevenue.toLocaleString()}</div>
                </div>
                <div class="stat-item">
                  <div class="stat-label">Total Bookings</div>
                  <div class="stat-value">${this.totalBookings}</div>
                </div>
              </div>
            </div>
            
            <div class="section">
              <div class="section-title">Monthly Revenue Breakdown</div>
              <table>
                <tr>
                  <th>Month</th>
                  <th>Total Revenue</th>
                  <th>Admin Fees</th>
                  <th>Delivery Costs</th>
                  <th>Net Revenue</th>
                  <th>Bookings</th>
                </tr>
                ${this.revenueData.map(month => `
                  <tr>
                    <td>${month.name}</td>
                    <td>₱${month.totalRevenue.toLocaleString()}</td>
                    <td class="negative">-₱${month.adminFees.toLocaleString()}</td>
                    <td class="negative">-₱${month.deliveryCosts.toLocaleString()}</td>
                    <td class="positive">₱${month.netRevenue.toLocaleString()}</td>
                    <td>${month.paidBookings + month.cancelledWithFee}</td>
                  </tr>
                `).join('')}
              </table>
            </div>
            
            <div class="section">
              <div class="section-title">Popular Machines</div>
              ${this.popularMachines.length > 0 ? `
                <table>
                  <tr>
                    <th>Rank</th>
                    <th>Machine</th>
                    <th>Price/Day</th>
                    <th>Bookings</th>
                    <th>Net Revenue</th>
                  </tr>
                  ${this.popularMachines.map((machine, index) => `
                    <tr>
                      <td>${index + 1}</td>
                      <td>${machine.name}</td>
                      <td>₱${machine.price}</td>
                      <td>${machine.totalBookings}</td>
                      <td class="positive">₱${machine.netRevenue.toLocaleString()}</td>
                    </tr>
                  `).join('')}
                </table>
              ` : '<p>No machines have been booked yet</p>'}
            </div>

            <div class="section">
              <div class="section-title">Revenue Breakdown</div>
              <div class="stats-grid">
                <div class="stat-item">
                  <div class="section-title" style="font-size: 16px; margin-bottom: 10px;">Income Sources</div>
                  <div style="margin-bottom: 8px;">
                    <span>Paid Bookings:</span>
                    <span style="float: right;">₱${this.paidBookingsRevenue.toLocaleString()}</span>
                  </div>
                  <div style="margin-bottom: 8px;">
                    <span>Cancellation Fees:</span>
                    <span style="float: right;">₱${this.cancellationRevenue.toLocaleString()}</span>
                  </div>
                  <div style="margin-top: 10px; padding-top: 8px; border-top: 1px solid #ddd; font-weight: bold;">
                    <span>Total Revenue:</span>
                    <span style="float: right;">₱${this.totalRevenue.toLocaleString()}</span>
                  </div>
                </div>
                
                <div class="stat-item">
                  <div class="section-title" style="font-size: 16px; margin-bottom: 10px;">Deductions</div>
                  <div style="margin-bottom: 8px;">
                    <span>Admin Fees:</span>
                    <span style="float: right;" class="negative">-₱${this.adminFees.toLocaleString()}</span>
                  </div>
                  <div style="margin-bottom: 8px;">
                    <span>Delivery Costs:</span>
                    <span style="float: right;" class="negative">-₱${this.deliveryCosts.toLocaleString()}</span>
                  </div>
                  <div style="margin-top: 10px; padding-top: 8px; border-top: 1px solid #ddd; font-weight: bold;" class="positive">
                    <span>Net Revenue:</span>
                    <span style="float: right;">₱${this.netRevenue.toLocaleString()}</span>
                  </div>
                </div>
              </div>
            </div>
            
            <div class="footer">
              <p>© 2025 KareBook. All rights reserved.</p>
              <p>This report was generated from the KareBook Analytics system.</p>
            </div>
          </body>
        </html>
      `;
      
      const printWindow = window.open('', '_blank');
      printWindow.document.write(printContent);
      printWindow.document.close();
      printWindow.print();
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
        localStorage.removeItem("isLoggedIn");
        localStorage.removeItem("userRole");
        this.$router.push("/owner-landing");
      });
    }
  },

  async mounted() {
    const auth = getAuth();
    
    onAuthStateChanged(auth, async (user) => {
      if (user) {
        this.currentUser = user;
        
        // Load shop name from localStorage
        const ownerData = JSON.parse(localStorage.getItem("ownerData"));
        if (ownerData && ownerData.shopName) {
          this.shopName = ownerData.shopName;
        }
        
        await this.loadAnalyticsData();
      } else {
        this.$router.push("/");
      }
    });
  }
}
</script>

<style scoped>
/* ===== GLOBAL ===== */
.owner-dashboard {
  background: linear-gradient(135deg, rgba(248, 246, 255, 0.95) 0%, rgba(240, 237, 255, 0.9) 100%);
  min-height: 100vh;
  font-family: "Inter", sans-serif;
  color: #2d3748;
  display: flex;
  flex-direction: column;
  position: relative;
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

.logout-btn {
  background: #fb0c0c;
  border: none;
  color: white;
  padding: 8px 16px;
  border-radius: 9999px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s;
}

.logout-btn:hover {
  background: #e05a5a;
}

/* ===== MAIN CONTENT ===== */
.main {
  flex: 1;
  max-width: 1800px;
  margin: 100px auto 80px;
  padding: 0 2rem;
  width: 100%;
  box-sizing: border-box;
  margin-top: 130px;
}

.analytics-header {
 margin-bottom: 2.5rem;
  text-align: left;
}

.page-title {
  font-size: 2rem;
  font-weight: 800;
  color: #624d8f;
  margin-bottom: 0.5rem;
  font-family: "Montserrat", sans-serif;
}

.shop-name {
  font-size: 1.1rem;
  color: #8f6ca3;
  font-weight: 500;
}

/* ===== LOADING STATE ===== */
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

/* ===== ANALYTICS CONTENT ===== */
.analytics-content {
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

/* ===== SECTIONS ===== */
.revenue-section,
.machines-section {
  background: #fff;
  padding: 2rem;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
}

.section-header {
  margin-bottom: 1.5rem;
}

.section-header h3 {
  font-size: 1.3rem;
  font-weight: 600;
  color: #333;
  margin-bottom: 0.5rem;
}

.section-subtitle {
  color: #666;
  font-size: 0.9rem;
}

/* ===== REVENUE CHART ===== */
.chart-container {
  background: #f8fafc;
  padding: 1.5rem;
  border-radius: 8px;
  position: relative;
  border: 1px solid #e2e8f0;
}

.revenue-chart {
  height: 300px;
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  margin-bottom: 1rem;
  position: relative;
}

.chart-bars {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  width: 100%;
  height: 100%;
  gap: 1rem;
  position: relative;
}

.chart-bar-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  flex: 1;
  height: 100%;
  cursor: pointer;
  transition: all 0.3s ease;
  position: relative;
}

.chart-bar-container:hover {
  transform: translateY(-5px);
}

.chart-bar {
  background: linear-gradient(180deg, #a855f7, #9333ea);
  width: 40px;
  border-radius: 4px 4px 0 0;
  position: relative;
  transition: all 0.3s ease;
  min-height: 20px;
  margin-top: auto;
}

.chart-bar:hover {
  background: linear-gradient(180deg, #9333ea, #7e22ce);
  box-shadow: 0 4px 12px rgba(168, 85, 247, 0.3);
}

.bar-amount {
  position: absolute;
  top: -35px;
  left: 50%;
  transform: translateX(-50%);
  background: #333;
  color: white;
  padding: 6px 10px;
  border-radius: 6px;
  font-size: 0.75rem;
  white-space: nowrap;
  opacity: 0;
  transition: opacity 0.3s ease;
  z-index: 10;
  font-weight: 600;
}

.chart-bar-container:hover .bar-amount {
  opacity: 1;
}

.month-label {
  margin-top: 0.8rem;
  font-size: 0.85rem;
  color: #666;
  font-weight: 600;
  text-align: center;
}

.chart-legend {
  display: flex;
  justify-content: center;
  gap: 1rem;
  margin-top: 1rem;
}

.legend-item {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.8rem;
  color: #666;
}

.legend-color {
  width: 12px;
  height: 12px;
  border-radius: 2px;
  background: linear-gradient(180deg, #a855f7, #9333ea);
}

/* Additional styles for the revenue overview header */
.revenue-overview {
  margin-bottom: 1.5rem;
}

.revenue-overview h2 {
  font-size: 1.25rem;
  font-weight: 700;
  color: #1f2937;
  margin-bottom: 0.5rem;
}

.revenue-overview p {
  font-size: 0.875rem;
  color: #6b7280;
  margin-bottom: 0.25rem;
}

/* Grid lines for better visualization */
.chart-bars::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-image: 
    linear-gradient(to bottom, transparent 90%, #e2e8f0 90%),
    linear-gradient(to bottom, transparent 80%, #e2e8f0 80%),
    linear-gradient(to bottom, transparent 70%, #e2e8f0 70%),
    linear-gradient(to bottom, transparent 60%, #e2e8f0 60%),
    linear-gradient(to bottom, transparent 50%, #e2e8f0 50%),
    linear-gradient(to bottom, transparent 40%, #e2e8f0 40%),
    linear-gradient(to bottom, transparent 30%, #e2e8f0 30%),
    linear-gradient(to bottom, transparent 20%, #e2e8f0 20%),
    linear-gradient(to bottom, transparent 10%, #e2e8f0 10%);
  background-size: 100% 10%;
  pointer-events: none;
  z-index: 0;
}

/* ===== NO DATA STATE ===== */
.no-data {
  text-align: center;
  padding: 2rem;
  color: #6b7280;
}

.no-data i {
  font-size: 3rem;
  margin-bottom: 1rem;
  color: #d1d5db;
}

.no-data p {
  font-size: 1rem;
  color: #9ca3af;
}

/* ===== MONTH DETAILS MODAL ===== */
.month-details-modal {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}

.modal-content {
  background: white;
  padding: 2rem;
  border-radius: 12px;
  max-width: 400px;
  width: 90%;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.5rem;
}

.modal-header h4 {
  margin: 0;
  color: #333;
  font-size: 1.2rem;
}

.close-btn {
  background: none;
  border: none;
  font-size: 1.2rem;
  color: #666;
  cursor: pointer;
  padding: 0.5rem;
  border-radius: 50%;
  transition: all 0.3s;
}

.close-btn:hover {
  background: #f3f4f6;
  color: #333;
}

.modal-body {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.detail-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.75rem 0;
  border-bottom: 1px solid #e5e7eb;
}

.detail-item:last-child {
  border-bottom: none;
}

.detail-item.total {
  border-top: 2px solid #059669;
  padding-top: 1rem;
  margin-top: 0.5rem;
  font-weight: 600;
  color: #059669;
}

.deduction {
  color: #dc2626;
  font-weight: 500;
}

/* ===== POPULAR MACHINES ===== */
.machines-list {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.machine-item {
  display: flex;
  align-items: center;
  padding: 1rem;
  background: #f8fafc;
  border-radius: 8px;
  transition: all 0.3s ease;
}

.machine-item:hover {
  transform: translateX(4px);
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.machine-rank {
  width: 32px;
  height: 32px;
  background: #a855f7;
  color: white;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 600;
  margin-right: 1rem;
}

.machine-info {
  flex: 1;
}

.machine-info h4 {
  font-weight: 600;
  margin-bottom: 0.25rem;
  color: #333;
}

.bookings-count {
  color: #666;
  font-size: 0.8rem;
}

.machine-revenue {
  text-align: right;
}

.revenue-amount {
  font-weight: 600;
  color: #059669;
}

/* ===== FILTERS ===== */
.analytics-filters {
  display: flex;
  gap: 1.5rem;
  align-items: flex-end;
  background: #fff;
  padding: 1.5rem;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
  flex-wrap: wrap;
}

.filter-group {
  flex: 1;
  min-width: 200px;
  display: flex;
  flex-direction: column;
}

.filter-group label {
  font-weight: 600;
  margin-bottom: 0.5rem;
  color: #333;
  font-size: 0.9rem;
}

.filter-group select {
  padding: 0.6rem 0.8rem;
  border: 1px solid #ddd;
  border-radius: 8px;
  font-size: 0.9rem;
  outline: none;
  background: white;
}

.filter-group select:focus {
  border-color: #a855f7;
  box-shadow: 0 0 0 3px rgba(168, 85, 247, 0.2);
}

/* ===== EXPORT OPTIONS ===== */
.export-options {
  display: flex;
  gap: 0.5rem;
}

.export-btn {
  padding: 0.6rem 1rem;
  border: none;
  border-radius: 6px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.85rem;
}

.export-btn.print {
  background: #059669;
  color: white;
}

.export-btn.print:hover {
  background: #047857;
  transform: translateY(-1px);
}

/* ===== QUICK STATS ===== */
.quick-stats {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1.5rem;
}

.stat-card {
  background: #fff;
  padding: 1.5rem;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
  display: flex;
  align-items: center;
  gap: 1rem;
  transition: all 0.3s ease;
}

.stat-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.stat-info {
  flex: 1;
}

.stat-info h4 {
  font-size: 0.9rem;
  color: #666;
  margin-bottom: 0.5rem;
  font-weight: 500;
}

.stat-amount {
  font-size: 1.3rem;
  font-weight: 700;
  color: #111;
  display: block;
  margin-bottom: 0.25rem;
}

.stat-info small {
  color: #6b7280;
  font-size: 0.8rem;
}

/* ===== BREAKDOWN SECTION ===== */
.breakdown-section {
  background: #fff;
  padding: 2rem;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
}

.breakdown-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
}

.breakdown-card {
  background: #f8fafc;
  padding: 1.5rem;
  border-radius: 8px;
  border-left: 4px solid #a855f7;
}

.breakdown-card h4 {
  margin: 0 0 1rem 0;
  color: #333;
  font-size: 1.1rem;
  font-weight: 600;
}

.breakdown-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.5rem 0;
  border-bottom: 1px solid #e5e7eb;
}

.breakdown-item:last-child {
  border-bottom: none;
}

.breakdown-item.total {
  border-top: 2px solid #a855f7;
  padding-top: 0.75rem;
  margin-top: 0.5rem;
  font-weight: 600;
}

.breakdown-item.net {
  border-top: 2px solid #059669;
  color: #059669;
}

.breakdown-item .deduction {
  color: #dc2626;
  font-weight: 600;
}

/* ===== VIEW DETAILS BUTTON ===== */
.view-details-btn {
  background: #3b82f6;
  color: white;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 6px;
  font-size: 0.85rem;
  cursor: pointer;
  transition: all 0.3s;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.view-details-btn:hover {
  background: #2563eb;
  transform: translateY(-1px);
}

.section-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.5rem;
  flex-wrap: wrap;
  gap: 1rem;
}

.section-header h3 {
  margin-bottom: 0;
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

/* ===== RESPONSIVE DESIGN ===== */
@media (max-width: 768px) {
  .analytics-filters {
    flex-direction: column;
    align-items: stretch;
  }
  
  .quick-stats {
    grid-template-columns: 1fr;
  }
  
  .chart-bars {
    gap: 0.5rem;
  }
  
  .chart-bar {
    width: 30px;
  }
  
  .bar-amount {
    font-size: 0.6rem;
    padding: 4px 8px;
  }
  
  .nav-links {
    gap: 0.5rem;
  }
  
  .nav-btn {
    padding: 6px 12px;
    font-size: 0.85rem;
  }

  .section-header {
    flex-direction: column;
    align-items: flex-start;
  }
  
  .export-options {
    justify-content: stretch;
  }
  
  .export-btn {
    flex: 1;
    justify-content: center;
  }
}

@media (max-width: 480px) {
  .main {
    margin: 80px auto 60px;
    padding: 0 1rem;
  }
  
  .revenue-section,
  .machines-section,
  .analytics-filters {
    padding: 1rem;
  }
  
  .export-options {
    flex-direction: column;
  }
  
  .chart-bar {
    width: 25px;
  }
  
  .month-label {
    font-size: 0.75rem;
  }
}

/* Print Styles */
@media print {
  .header, .footer, .analytics-filters, .view-details-btn {
    display: none !important;
  }
  
  .main {
    margin: 0 !important;
    max-width: none !important;
  }
  
  .analytics-content {
    gap: 1rem !important;
  }
  
  .revenue-section, .machines-section, .breakdown-section {
    box-shadow: none !important;
    border: 1px solid #ddd !important;
    page-break-inside: avoid;
  }
}
</style>