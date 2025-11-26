<template>
  <div class="owner-payments">
    <header class="header">
      <nav class="nav">
        <div class="logo">
          <img src="/images/karebook-logo.png" alt="KareBook Logo" />
          <span class="logo-text">KareBook</span>
        </div>
        <div class="nav-links">
          <router-link to="/owner-dashboard" class="nav-btn">Dashboard</router-link>
          <router-link to="/owner-bookings" class="nav-btn">Bookings</router-link>
          <router-link to="/owner-videoke" class="nav-btn">Videoke Machines</router-link>
          <router-link to="/owner-payments" class="nav-btn active">Payments</router-link>
          <router-link to="/owner-analytics" class="nav-btn">Analytics</router-link>
          <router-link to="/owner-shop-info" class="nav-btn">Shop Info</router-link>
        </div>
      </nav>
    </header>

    <!-- Notification System -->
    <div v-if="showNotification" class="notification" :class="notificationType">
      <div class="notification-content">
        <i :class="notificationIcon"></i>
        <span>{{ notificationMessage }}</span>
      </div>
      <button class="close-notification" @click="hideNotification">×</button>
    </div>

    <main class="main">
      <div class="shop-header">
        <h1 class="page-title">Payment History</h1>
        <h2 class="shop-name">{{ shopName }}</h2>
      </div>

      <!-- Loading State -->
      <div v-if="loading" class="loading-state">
        <i class="fas fa-spinner fa-spin"></i>
        <p>Loading payments...</p>
      </div>

      <div v-else class="content-section">
        <!-- Payment Summary Cards - TOP SECTION -->
        <div class="payment-summary">
          <div class="summary-card">
            <div class="summary-icon">
              <i class="fas fa-wallet"></i>
            </div>
            <div class="summary-info">
              <h4>Total Revenue</h4>
              <span class="summary-amount">₱{{ totalRevenue.toLocaleString() }}</span>
              <small>Before admin fees (Paid bookings only)</small>
            </div>
          </div>
          <div class="summary-card">
            <div class="summary-icon pending">
              <i class="fas fa-clock"></i>
            </div>
            <div class="summary-info">
              <h4>Pending Payments</h4>
              <span class="summary-amount pending">₱{{ pendingAmount.toLocaleString() }}</span>
              <small>Approved but not paid yet</small>
            </div>
          </div>
          <div class="summary-card">
            <div class="summary-icon">
              <i class="fas fa-calendar-alt"></i>
            </div>
            <div class="summary-info">
              <h4>This Month</h4>
              <span class="summary-amount">₱{{ monthlyRevenue.toLocaleString() }}</span>
              <small>Net amount received this month</small>
            </div>
          </div>
          <div class="summary-card">
            <div class="summary-icon admin">
              <i class="fas fa-percentage"></i>
            </div>
            <div class="summary-info">
              <h4>Admin Fees Due</h4>
              <span class="summary-amount admin">₱{{ totalAdminFeesDue.toLocaleString() }}</span>
              <small>To be paid to admin</small>
            </div>
          </div>
        </div>

        <!-- Admin Fee Payment Section -->
        <div class="admin-payment-section" v-if="totalAdminFeesDue > 0">
          <div class="admin-payment-header">
            <h3><i class="fas fa-money-bill-transfer"></i> Pay Admin Fees</h3>
            <span class="due-amount">Due: ₱{{ totalAdminFeesDue.toLocaleString() }}</span>
          </div>
          <div class="admin-payment-methods">
            <div class="payment-method-card" @click="selectPaymentMethod('paypal')" :class="{ active: selectedPaymentMethod === 'paypal' }">
              <div class="method-icon">
                <i class="fab fa-paypal"></i>
              </div>
              <div class="method-info">
                <h4>PayPal</h4>
                <p>Send to: admin@karebook.com</p>
                <small>Instant transfer</small>
              </div>
            </div>
            <div class="payment-method-card" @click="selectPaymentMethod('bank')" :class="{ active: selectedPaymentMethod === 'bank' }">
              <div class="method-icon">
                <i class="fas fa-university"></i>
              </div>
              <div class="method-info">
                <h4>Bank Transfer</h4>
                <p>BDO: 1234-5678-9012</p>
                <small>Account Name: KareBook Admin</small>
              </div>
            </div>
          </div>
          
          <!-- PayPal Integration -->
          <div v-if="selectedPaymentMethod === 'paypal'" class="paypal-section">
            <div class="paypal-container">
              <div class="paypal-header">
                <h4>Complete Your Payment via PayPal</h4>
                <div class="paypal-options">
                  <div class="paypal-option active">
                    <i class="fab fa-paypal"></i>
                    <span>PayPal Account</span>
                  </div>
                  <div class="paypal-option">
                    <i class="fas fa-credit-card"></i>
                    <span>Credit/Debit Card</span>
                  </div>
                </div>
              </div>
              
              <!-- PayPal Button Container -->
              <div id="paypal-button-container" class="paypal-button-wrapper"></div>
              
              <div class="paypal-footer">
                <div class="paypal-secure">
                  <i class="fas fa-shield-alt"></i>
                  <span>Secure payment processed by PayPal</span>
                </div>
                <p class="paypal-note">You can pay with your PayPal balance or any credit/debit card</p>
                <div class="paypal-powered">
                  <span>Powered by</span>
                  <i class="fab fa-paypal"></i>
                  <strong>PayPal</strong>
                </div>
              </div>
            </div>
          </div>

          <!-- Manual Payment for Bank Transfer -->
          <div v-else-if="selectedPaymentMethod === 'bank'" class="manual-payment-section">
            <div class="payment-instructions">
              <h4>Bank Transfer Instructions:</h4>
              <div class="instructions">
                <div class="bank-details">
                  <div class="bank-detail">
                    <span class="label">Bank:</span>
                    <span class="value">BDO (Banco de Oro)</span>
                  </div>
                  <div class="bank-detail">
                    <span class="label">Account Number:</span>
                    <span class="value">1234-5678-9012</span>
                  </div>
                  <div class="bank-detail">
                    <span class="label">Account Name:</span>
                    <span class="value">KareBook Admin</span>
                  </div>
                  <div class="bank-detail">
                    <span class="label">Amount:</span>
                    <span class="value amount">₱{{ totalAdminFeesDue.toLocaleString() }}</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="proof-upload-section">
              <label class="upload-label">
                <i class="fas fa-upload"></i>
                Upload Payment Proof (Screenshot/Receipt)
              </label>
              <input 
                type="file" 
                @change="handleProofUpload" 
                accept="image/*,.pdf" 
                class="file-input" 
                ref="fileInput"
              />
              <div v-if="paymentProof" class="upload-preview">
                <i class="fas fa-file-invoice"></i>
                <span>{{ paymentProof.name }}</span>
                <button @click="removeProof" class="remove-proof">×</button>
              </div>
              <small class="upload-note">Upload clear screenshot of your bank transfer confirmation</small>
            </div>

            <button class="submit-proof-btn" @click="submitManualPayment" :disabled="!paymentProof">
              <i class="fas fa-paper-plane"></i>
              Submit Payment Proof
            </button>
          </div>

          <div class="payment-note">
            <i class="fas fa-info-circle"></i>
            After payment verification, your admin fees will be marked as paid and funds will be released.
          </div>
        </div>

        <!-- Payment Transactions Section -->
        <div class="section-header">
          <h3>Payment Transactions</h3>
          <div class="filter-options">
            <select v-model="filterStatus" class="filter-select">
              <option value="all">All Status</option>
              <option value="paid">Paid</option>
              <option value="pending">Pending</option>
              <option value="failed">Failed</option>
            </select>
            <select v-model="filterPeriod" class="filter-select">
              <option value="all">All Time</option>
              <option value="today">Today</option>
              <option value="week">This Week</option>
              <option value="month">This Month</option>
            </select>
          </div>
        </div>

        <!-- Empty State -->
        <div v-if="filteredPayments.length === 0" class="empty-state">
          <i class="fas fa-receipt"></i>
          <h3>No payments found</h3>
          <p>There are no {{ filterStatus !== 'all' ? filterStatus : '' }} payments {{ filterPeriod !== 'all' ? 'this ' + filterPeriod : '' }}.</p>
        </div>

        <!-- Payments Grid - Compact Cards -->
        <div v-else class="payments-grid">
          <div class="payment-card" v-for="payment in sortedPayments" :key="payment.id">
            <div class="payment-header">
              <div class="payment-info">
                <h4>{{ payment.customerName }}</h4>
                <span class="booking-id">Booking #{{ payment.bookingId || payment.id.slice(-8) }}</span>
                <small class="payment-time" v-if="payment.paidAt || payment.createdAt">
                  {{ formatTimeAgo(payment.paidAt || payment.createdAt) }}
                </small>
                <span class="booking-status" :class="payment.status">
                  Booking: {{ formatBookingStatus(payment.status) }}
                </span>
              </div>
              <div class="payment-status-group">
                <span class="payment-status" :class="payment.paymentStatus || payment.status">
                  {{ formatPaymentStatus(payment.paymentStatus || payment.status) }}
                </span>
                <span v-if="payment.adminFeeStatus === 'pending'" class="admin-status pending">
                  <i class="fas fa-clock"></i> Admin Fee Due
                </span>
                <span v-else-if="payment.adminFeeStatus === 'paid'" class="admin-status paid">
                  <i class="fas fa-check"></i> Admin Fee Paid
                </span>
                <span v-else-if="payment.adminFeeStatus === 'processing'" class="admin-status processing">
                  <i class="fas fa-sync-alt"></i> Under Review
                </span>
              </div>
            </div>
            
            <div class="payment-details-compact">
              <div class="detail-compact">
                <span class="label">Net Amount:</span>
                <span class="value amount">₱{{ calculateNetAmount(payment) }}</span>
              </div>
              <div class="detail-compact">
                <span class="label">Admin Fee:</span>
                <span class="value admin-fee">₱{{ calculateAdminFee(payment) }}</span>
              </div>
              <div class="detail-compact">
                <span class="label">Date:</span>
                <span class="value">{{ formatDate(payment.createdAt || payment.date) }}</span>
              </div>

              <div v-if="(payment.status === 'cancelled' || payment.paymentStatus === 'cancelled') && calculateCancellationFee(payment) > 0" class="detail-compact">
                <span class="label">Cancellation Fee (20%):</span>
                <span class="value cancellation-fee">₱{{ calculateCancellationFee(payment) }}</span>
              </div>
              
              <div v-if="(payment.status === 'cancelled' || payment.paymentStatus === 'cancelled') && calculateCancellationAdminFee(payment) > 0" class="detail-compact">
                <span class="label">Cancellation Admin Fee:</span>
                <span class="value admin-fee">₱{{ calculateCancellationAdminFee(payment) }}</span>
              </div>
              
              <div v-if="(payment.status === 'cancelled' || payment.paymentStatus === 'cancelled') && calculateCancellationFee(payment) > 0" class="detail-compact">
                <span class="label">Net from Cancellation:</span>
                <span class="value amount">₱{{ calculateCancellationNetAmount(payment) }}</span>
              </div>
              
              <div class="detail-compact">
                <span class="label">Method:</span>
                <span class="value">{{ formatPaymentMethod(payment.paymentMethod) }}</span>
              </div>
              <div class="detail-compact">
                <span class="label">Booking Status:</span>
                <span class="value" :class="payment.status">{{ formatBookingStatus(payment.status) }}</span>
              </div>
            </div>

            <!-- Payment Actions -->
            <div class="payment-actions">
              <button class="action-btn view-btn" @click="togglePaymentDetails(payment.id)">
                <i class="fas" :class="payment.showDetails ? 'fa-eye-slash' : 'fa-eye'"></i>
                {{ payment.showDetails ? 'Hide Details' : 'View Details' }}
              </button>
              
              <!-- Show Mark Paid button for APPROVED bookings that are NOT already paid -->
              <div v-if="payment.status === 'approved' && !payment.isPaid && payment.paymentStatus !== 'paid' && payment.paymentStatus !== 'failed'" class="status-actions">
                
                <!-- SPECIAL CASE: PayPal Payments - Manual Verification Required -->
                <button 
                  v-if="payment.paymentMethod === 'paypal' && payment.paypalTransactionId && !payment.paypalVerified" 
                  class="action-btn verify-paypal-btn" 
                  @click="markPayPalAsPaid(payment)"
                >
                  <i class="fab fa-paypal"></i> Verify PayPal & Mark Paid
                </button>
                
                <!-- REGULAR CASE: Other Payment Methods - Direct Mark as Paid -->
                <button 
                  v-else-if="payment.paymentMethod !== 'paypal'" 
                  class="action-btn confirm-btn" 
                  @click="confirmPayment(payment)"
                >
                  <i class="fas fa-check"></i> Mark Paid
                </button>
                
                <button class="action-btn cancel-btn" @click="cancelPayment(payment)">
                  <i class="fas fa-times"></i> Mark Failed
                </button>
              </div>

              <!-- Show message if booking is not approved -->
              <div v-else-if="!payment.isPaid && payment.paymentStatus !== 'paid' && payment.paymentStatus !== 'failed'" class="status-actions">
                <button class="action-btn disabled-btn" disabled>
                  <i class="fas fa-clock"></i> Waiting for Approval
                </button>
                <small class="approval-note">Booking must be approved first</small>
              </div>

              <!-- Pay Admin Fee Button for individual payments -->
              <div v-if="payment.adminFeeStatus === 'pending' && (payment.isPaid || payment.paymentStatus === 'paid')" class="admin-fee-action">
                <button class="action-btn pay-admin-btn" @click="paySingleAdminFee(payment)">
                  <i class="fas fa-money-bill"></i> Pay Admin Fee
                </button>
              </div>
            </div>

            <!-- Full Details - Hidden by default, shown when view is clicked -->
            <div v-if="payment.showDetails" class="payment-full-details">
              <div class="full-details-section">
                <h5>Transaction Details</h5>
                <div class="details-grid">
                  <div class="detail-full">
                    <span class="label">Customer:</span>
                    <span class="value">{{ payment.customerName }}</span>
                  </div>
                  <div class="detail-full">
                    <span class="label">Transaction ID:</span>
                    <span class="value transaction-id">{{ payment.id.slice(-8).toUpperCase() }}</span>
                  </div>
                  <div class="detail-full">
                    <span class="label">Videoke:</span>
                    <span class="value">{{ payment.machineName }}</span>
                  </div>
                  <div class="detail-full">
                    <span class="label">Payment Method:</span>
                    <span class="value">
                      {{ formatPaymentMethod(payment.paymentMethod) }}
                      <span v-if="payment.paymentMethod === 'paypal' && !payment.paypalVerified" class="verification-badge pending">
                        <i class="fas fa-clock"></i> Awaiting Verification
                      </span>
                      <span v-else-if="payment.paymentMethod === 'paypal' && payment.paypalVerified" class="verification-badge verified">
                        <i class="fas fa-check"></i> Verified
                      </span>
                    </span>
                  </div>
                  <div class="detail-full">
                    <span class="label">Duration:</span>
                    <span class="value">{{ payment.totalDays }} day(s)</span>
                  </div>
                  <div class="detail-full">
                    <span class="label">Payment Date:</span>
                    <span class="value">{{ formatTimestamp(payment.paidAt || payment.createdAt) }}</span>
                  </div>
                </div>
              </div>

              <!-- Payment Breakdown -->
              <div class="payment-breakdown">
                <h5>Payment Breakdown:</h5>
                <div class="breakdown-grid">
                  <div class="breakdown-item">
                    <span>Rental Fee:</span>
                    <span>₱{{ calculateRentalAmount(payment) }}</span>
                  </div>
                  <div class="breakdown-item">
                    <span>Delivery Fee:</span>
                    <span>₱{{ payment.deliveryFee || 0 }}</span>
                  </div>
                  <div class="breakdown-item subtotal">
                    <span>Subtotal:</span>
                    <span>₱{{ calculateSubtotal(payment) }}</span>
                  </div>
                  <div class="breakdown-item admin-fee">
                    <span>Admin Fee (10%):</span>
                    <span>-₱{{ calculateAdminFee(payment) }}</span>
                  </div>
                  <div class="breakdown-item net-amount">
                    <span><strong>Net to You:</strong></span>
                    <span><strong>₱{{ calculateNetAmount(payment) }}</strong></span>
                  </div>
                </div>
              </div>

              <div class="payment-timeline" v-if="payment.paidAt || payment.paymentDate">
                <div class="timeline-item">
                  <i class="fas fa-check-circle paid"></i>
                  <span>Paid on {{ formatTimestamp(payment.paidAt || payment.paymentDate) }}</span>
                </div>
                <div v-if="payment.adminFeePaidAt" class="timeline-item">
                  <i class="fas fa-check-circle admin-paid"></i>
                  <span>Admin fee paid on {{ formatTimestamp(payment.adminFeePaidAt) }}</span>
                </div>
                <div v-else-if="payment.adminPaymentSubmittedAt" class="timeline-item">
                  <i class="fas fa-clock processing"></i>
                  <span>Admin fee payment submitted on {{ formatTimestamp(payment.adminPaymentSubmittedAt) }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Financial Summary - BOTTOM SECTION -->
        <div class="financial-summary">
          <h3>Financial Summary</h3>
          <div class="financial-grid">
            <div class="financial-card">
              <h4>Gross Revenue</h4>
              <p class="financial-amount">₱{{ grossRevenue.toLocaleString() }}</p>
              <small>Total before any fees</small>
            </div>
            <div class="financial-card">
              <h4>Total Admin Fees</h4>
              <p class="financial-amount admin">-₱{{ totalAdminFees.toLocaleString() }}</p>
              <small>10% of rental amounts</small>
            </div>
            <div class="financial-card net">
              <h4>Net Income</h4>
              <p class="financial-amount net">₱{{ netIncome.toLocaleString() }}</p>
              <small>Amount you received</small>
            </div>
            <div class="financial-card">
              <h4>Pending Collection</h4>
              <p class="financial-amount pending">₱{{ pendingAmount.toLocaleString() }}</p>
              <small>Approved but not paid yet</small>
            </div>
          </div>
        </div>
      </div>
    </main>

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
  addDoc,
  serverTimestamp 
} from "firebase/firestore";
import { getAuth, onAuthStateChanged, signOut } from "firebase/auth";

export default {
  name: "OwnerPayments",
  data() {
    return {
      loading: true,
      filterStatus: 'all',
      filterPeriod: 'all',
      payments: [],
      currentUser: null,
      selectedPaymentMethod: null,
      paymentProof: null,
      shopName: "Victoria Karaoke Hub",
      showNotification: false,
      notificationMessage: "",
      notificationType: "success",
      notificationIcon: "",
      paypalScriptLoaded: false,
      processingPayment: false
    }
  },
  computed: {
    filteredPayments() {
      let filtered = this.payments.filter(payment => 
        payment.status === 'approved' || 
        payment.isPaid || 
        payment.paymentStatus === 'paid'
      );

      // Filter by status
      if (this.filterStatus !== 'all') {
        filtered = filtered.filter(payment => {
          const status = payment.paymentStatus || payment.status;
          const isPaid = payment.isPaid || status === 'paid' || status === 'completed';
          
          if (this.filterStatus === 'paid') return isPaid;
          if (this.filterStatus === 'pending') return !isPaid && status !== 'failed';
          if (this.filterStatus === 'failed') return status === 'failed';
          return true;
        });
      }

      // Filter by period
      if (this.filterPeriod !== 'all') {
        const now = new Date();
        filtered = filtered.filter(payment => {
          const paymentDate = payment.paidAt?.toDate?.() || 
                            payment.paymentDate?.toDate?.() || 
                            payment.createdAt?.toDate?.() || 
                            new Date(payment.date);

          if (this.filterPeriod === 'today') {
            return paymentDate.toDateString() === now.toDateString();
          }
          if (this.filterPeriod === 'week') {
            const startOfWeek = new Date(now.setDate(now.getDate() - now.getDay()));
            return paymentDate >= startOfWeek;
          }
          if (this.filterPeriod === 'month') {
            return paymentDate.getMonth() === now.getMonth() && 
                   paymentDate.getFullYear() === now.getFullYear();
          }
          return true;
        });
      }

      return filtered;
    },

    sortedPayments() {
      return [...this.filteredPayments].sort((a, b) => {
        const getTimestamp = (payment) => {
          if (payment.paidAt?.toDate) return payment.paidAt.toDate().getTime();
          if (payment.paidAt?.seconds) return new Date(payment.paidAt.seconds * 1000).getTime();
          if (payment.paidAt) return new Date(payment.paidAt).getTime();
          if (payment.createdAt?.toDate) return payment.createdAt.toDate().getTime();
          if (payment.createdAt?.seconds) return new Date(payment.createdAt.seconds * 1000).getTime();
          if (payment.createdAt) return new Date(payment.createdAt).getTime();
          return new Date(payment.date || 0).getTime();
        };

        const timeA = getTimestamp(a);
        const timeB = getTimestamp(b);
        return timeB - timeA;
      });
    },

    // ✅ FIXED: Total Revenue - EXCLUDE cancelled/refunded
    totalRevenue() {
      return this.payments
        .filter(p => (p.isPaid || p.paymentStatus === 'paid') && 
                   p.paymentStatus !== 'cancelled' && 
                   p.paymentStatus !== 'refunded' &&
                   p.status !== 'cancelled' && 
                   p.status !== 'refunded')
        .reduce((sum, payment) => sum + this.calculateSubtotal(payment), 0);
    },

    // ✅ FIXED: Pending Amount - EXCLUDE cancelled/refunded
    pendingAmount() {
      return this.payments
        .filter(p => p.status === 'approved' && 
                   !p.isPaid && 
                   p.paymentStatus !== 'paid' && 
                   p.paymentStatus !== 'failed' &&
                   p.paymentStatus !== 'cancelled' && 
                   p.paymentStatus !== 'refunded' &&
                   p.status !== 'cancelled' && 
                   p.status !== 'refunded')
        .reduce((sum, payment) => sum + this.calculateSubtotal(payment), 0);
    },

    // ✅ FIXED: Monthly Revenue - EXCLUDE cancelled/refunded
    monthlyRevenue() {
      const now = new Date();
      const currentMonth = now.getMonth();
      const currentYear = now.getFullYear();
      
      return this.payments
        .filter(p => {
          const isPaid = p.isPaid || p.paymentStatus === 'paid';
          if (!isPaid || 
              p.paymentStatus === 'cancelled' || 
              p.paymentStatus === 'refunded' ||
              p.status === 'cancelled' || 
              p.status === 'refunded') return false;
          
          let paymentDate;
          if (p.paidAt?.toDate) {
            paymentDate = p.paidAt.toDate();
          } else if (p.paidAt?.seconds) {
            paymentDate = new Date(p.paidAt.seconds * 1000);
          } else if (p.paidAt) {
            paymentDate = new Date(p.paidAt);
          } else if (p.createdAt?.toDate) {
            paymentDate = p.createdAt.toDate();
          } else if (p.createdAt?.seconds) {
            paymentDate = new Date(p.createdAt.seconds * 1000);
          } else if (p.createdAt) {
            paymentDate = new Date(p.paidAt);
          } else {
            paymentDate = new Date(p.date || 0);
          }
          
          return paymentDate.getMonth() === currentMonth && 
                 paymentDate.getFullYear() === currentYear;
        })
        .reduce((sum, payment) => sum + this.calculateNetAmount(payment), 0);
    },

    // ✅ FIXED: Gross Revenue - EXCLUDE cancelled/refunded
    grossRevenue() {
      return this.payments
        .filter(p => (p.isPaid || p.paymentStatus === 'paid') && 
                   p.paymentStatus !== 'cancelled' && 
                   p.paymentStatus !== 'refunded' &&
                   p.status !== 'cancelled' && 
                   p.status !== 'refunded')
        .reduce((sum, payment) => sum + this.calculateSubtotal(payment), 0);
    },

    // ✅ FIXED: Total Admin Fees - EXCLUDE cancelled/refunded
    totalAdminFees() {
      return this.payments
        .filter(p => (p.isPaid || p.paymentStatus === 'paid') && 
                   p.paymentStatus !== 'cancelled' && 
                   p.paymentStatus !== 'refunded' &&
                   p.status !== 'cancelled' && 
                   p.status !== 'refunded')
        .reduce((sum, payment) => sum + this.calculateAdminFee(payment), 0);
    },

    // ✅ FIXED: Total Admin Fees Due - EXCLUDE cancelled/refunded
    totalAdminFeesDue() {
      return this.payments
        .filter(p => (p.isPaid || p.paymentStatus === 'paid') && 
                  (p.adminFeeStatus === 'pending' || p.adminFeeStatus === 'processing') &&
                  p.paymentStatus !== 'cancelled' && 
                  p.paymentStatus !== 'refunded' &&
                  p.status !== 'cancelled' && 
                  p.status !== 'refunded')
        .reduce((sum, payment) => sum + this.calculateAdminFee(payment), 0);
    },

    // ✅ FIXED: Net Income - EXCLUDE cancelled/refunded
    netIncome() {
      return this.payments
        .filter(p => (p.isPaid || p.paymentStatus === 'paid') && 
                   p.paymentStatus !== 'cancelled' && 
                   p.paymentStatus !== 'refunded' &&
                   p.status !== 'cancelled' && 
                   p.status !== 'refunded')
        .reduce((sum, payment) => {
          if (payment.adminFeeStatus === 'paid') {
            return sum + this.calculateNetAmount(payment);
          } else {
            return sum;
          }
        }, 0);
    },

    // ✅ ADDED: Total Cancellation Revenue
    totalCancellationRevenue() {
      return this.payments
        .filter(p => (p.status === 'cancelled' || p.paymentStatus === 'cancelled') && 
                 this.calculateCancellationFee(p) > 0)
        .reduce((sum, payment) => sum + this.calculateCancellationNetAmount(payment), 0);
    },

    // ✅ ADDED: Total Refunded Amount
    totalRefundedAmount() {
      return this.payments
        .filter(p => p.status === 'refunded' || p.paymentStatus === 'refunded')
        .reduce((sum, payment) => sum + this.calculateNetAmount(payment), 0);
    }
  },
  methods: {
    // ✅ ADDED: Calculate if cancellation has fee (after 24 hours)
    shouldChargeCancellationFee(booking) {
      if (!booking.createdAt) return false;
      
      const createdDate = booking.createdAt.toDate?.() || new Date(booking.createdAt);
      const now = new Date();
      const hoursDiff = (now - createdDate) / (1000 * 60 * 60);
      
      return hoursDiff > 24; // 20% fee if cancelled after 24 hours
    },

    // ✅ ADDED: Calculate cancellation fee amount (20% of rental)
    calculateCancellationFee(payment) {
      if (!this.shouldChargeCancellationFee(payment)) return 0;
      
      const rentalAmount = this.calculateRentalAmount(payment);
      return Math.round(rentalAmount * 0.20); // 20% cancellation fee
    },

    // ✅ ADDED: Calculate cancellation admin fee (10% of cancellation fee)
    calculateCancellationAdminFee(payment) {
      const cancellationFee = this.calculateCancellationFee(payment);
      return Math.round(cancellationFee * 0.10); // 10% admin fee on cancellation fee
    },

    // ✅ ADDED: Calculate net from cancellation
    calculateCancellationNetAmount(payment) {
      const cancellationFee = this.calculateCancellationFee(payment);
      const cancellationAdminFee = this.calculateCancellationAdminFee(payment);
      return cancellationFee - cancellationAdminFee;
    },

    formatBookingStatus(status) {
      const statusMap = {
        'pending': 'Pending',
        'approved': 'Approved',
        'declined': 'Declined',
        'completed': 'Completed',
        'cancelled': 'Cancelled'
      };
      return statusMap[status] || status || 'Pending';
    },

    formatPaymentStatus(status) {
      const statusMap = {
        'paid': 'Paid',
        'pending': 'Pending',
        'failed': 'Failed',
        'completed': 'Paid'
      };
      return statusMap[status] || 'Pending';
    },

    async sendUserNotification(userId, type, payment, additionalData = {}) {
      try {
        const notificationTemplates = {
          payment_confirmed: {
            title: "💰 Payment Confirmed!",
            message: `Your payment of ₱${this.calculateNetAmount(payment)} for ${payment.machineName} has been confirmed.`
          },
          payment_failed: {
            title: "❌ Payment Failed",
            message: `Your payment for ${payment.machineName} was marked as failed. Please contact support.`
          },
          admin_fee_paid: {
            title: "✅ Admin Fee Paid",
            message: `Admin fee for your booking has been paid. Your funds are now released.`
          }
        };

        const template = notificationTemplates[type];
        if (!template) return;

        await addDoc(collection(db, "notifications"), {
          userId: userId,
          type: type,
          title: template.title,
          message: template.message,
          bookingId: payment.id,
          paymentData: {
            amount: this.calculateNetAmount(payment),
            machineName: payment.machineName,
            adminFee: this.calculateAdminFee(payment)
          },
          isRead: false,
          createdAt: serverTimestamp(),
          ownerId: this.currentUser.uid
        });

        console.log(`📢 Payment notification sent: ${type} to user ${userId}`);
      } catch (error) {
        console.error("❌ Error sending payment notification:", error);
      }
    },

    showNotificationMessage(message, type = 'success') {
      this.notificationMessage = message;
      this.notificationType = type;
      this.notificationIcon = type === 'success' ? 'fas fa-check-circle' : 
                            type === 'error' ? 'fas fa-exclamation-circle' : 'fas fa-info-circle';
      this.showNotification = true;

      setTimeout(() => {
        this.hideNotification();
      }, 5000);
    },

    hideNotification() {
      this.showNotification = false;
    },

    formatTimeAgo(timestamp) {
      if (!timestamp) return "N/A";
      
      try {
        const date = timestamp.toDate?.() || new Date(timestamp);
        const now = new Date();
        const diffMs = now - date;
        const diffMins = Math.floor(diffMs / 60000);
        const diffHours = Math.floor(diffMs / 3600000);
        const diffDays = Math.floor(diffMs / 86400000);

        if (diffMins < 1) return "Just now";
        if (diffMins < 60) return `${diffMins}m ago`;
        if (diffHours < 24) return `${diffHours}h ago`;
        if (diffDays === 1) return "1 day ago";
        if (diffDays < 7) return `${diffDays} days ago`;
        
        return this.formatDate(date);
      } catch (error) {
        return "Recently";
      }
    },

    togglePaymentDetails(paymentId) {
      const payment = this.payments.find(p => p.id === paymentId);
      if (payment) {
        payment.showDetails = !payment.showDetails;
      }
    },

    calculateRentalAmount(payment) {
      const pricePerDay = parseInt(payment.pricePerDay) || parseInt(payment.machinePrice) || 0;
      const days = parseInt(payment.totalDays) || 1;
      return pricePerDay * days;
    },

    calculateSubtotal(payment) {
      const rentalAmount = this.calculateRentalAmount(payment);
      const deliveryFee = parseInt(payment.deliveryFee) || 0;
      return rentalAmount + deliveryFee;
    },

    calculateAdminFee(payment) {
      const rentalAmount = this.calculateRentalAmount(payment);
      return Math.round(rentalAmount * 0.10);
    },

    calculateNetAmount(payment) {
      const subtotal = this.calculateSubtotal(payment);
      const adminFee = this.calculateAdminFee(payment);
      return subtotal - adminFee;
    },

    async loadPayments() {
      try {
        if (!this.currentUser) return;

        console.log("🟡 Loading payments for owner:", this.currentUser.uid);
        this.loading = true;

        const querySnapshot = await getDocs(collection(db, "bookings"));
        
        this.payments = querySnapshot.docs
          .map(doc => ({
            id: doc.id,
            ...doc.data(),
            showDetails: false
          }))
          .filter(booking => booking.ownerUID === this.currentUser.uid)
          .map(booking => ({
            ...booking,
            customerName: booking.customerName || booking.fullName,
            bookingId: booking.id.slice(-6).toUpperCase(),
            paymentStatus: this.getPaymentStatus(booking),
            isPaid: booking.isPaid || booking.paymentStatus === 'paid',
            adminFeeStatus: booking.adminFeeStatus || 'pending',
            pricePerDay: parseInt(booking.pricePerDay) || parseInt(booking.machinePrice) || 0,
            totalDays: parseInt(booking.totalDays) || 1,
            deliveryFee: parseInt(booking.deliveryFee) || 0,
            totalPrice: parseInt(booking.totalPrice) || 0
          }));

        console.log("✅ Payments loaded:", this.payments.length);
        this.loading = false;

      } catch (error) {
        console.error("❌ Error loading payments:", error);
        this.showNotificationMessage("Error loading payments. Please refresh the page.", 'error');
        this.loading = false;
      }
    },

    getPaymentStatus(booking) {
      if (booking.paymentStatus) return booking.paymentStatus;
      if (booking.isPaid) return 'paid';
      if (booking.status === 'declined') return 'failed';
      return 'pending';
    },

    formatPaymentMethod(method) {
      const methods = {
        'cash': 'Cash',
        'gcash': 'GCash',
        'maya': 'Maya',
        'bank': 'Bank Transfer',
        'card': 'Credit Card',
        'paypal': 'PayPal'
      };
      return methods[method] || method || 'Cash';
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

    formatTimestamp(timestamp) {
      if (!timestamp) return "N/A";
      try {
        const date = timestamp.toDate?.() || new Date(timestamp);
        return date.toLocaleDateString('en-US', {
          year: 'numeric',
          month: 'short',
          day: 'numeric',
          hour: '2-digit',
          minute: '2-digit'
        });
      } catch (error) {
        return "Invalid Date";
      }
    },

    // Payment Method Selection
    selectPaymentMethod(method) {
      this.selectedPaymentMethod = method;
      this.paymentProof = null;
      
      if (method === 'paypal') {
        if (!this.paypalScriptLoaded) {
          this.loadPayPalSDK();
        } else {
          this.$nextTick(() => {
            this.renderPayPalButtons();
          });
        }
      }
    },

    loadPayPalSDK() {
      if (this.paypalScriptLoaded || this.totalAdminFeesDue <= 0) return;

      const container = document.getElementById('paypal-button-container');
      if (container) {
        container.innerHTML = '<div class="paypal-loading"><i class="fas fa-spinner fa-spin"></i> Loading PayPal...</div>';
      }

      const clientId = 'AaZhKx1Hvkme-7veZn6QT2EqPstbz2yePoKm8qFJQNwl3SCMYvP5xkU5zxjmrBJv_VqpL0k-N3OYz8me';
      
      console.log('🔄 Loading PayPal SDK with your client ID');
      
      const script = document.createElement('script');
      script.src = `https://www.paypal.com/sdk/js?client-id=${clientId}&currency=PHP&components=buttons`;
      
      script.addEventListener('load', () => {
        console.log('✅ PayPal SDK loaded successfully');
        this.paypalScriptLoaded = true;
        this.renderPayPalButtons();
      });
      
      script.addEventListener('error', (err) => {
        console.error('❌ Failed to load PayPal SDK:', err);
        this.showNotificationMessage('PayPal payment system is temporarily unavailable. Please try again later or use bank transfer.', 'error');
        if (container) {
          container.innerHTML = `
            <div class="paypal-error">
              <i class="fas fa-exclamation-triangle"></i> 
              <p>Payment System Unavailable</p>
              <small>Please try bank transfer or contact support</small>
            </div>
          `;
        }
      });
      
      document.body.appendChild(script);
    },

    renderPayPalButtons() {
      if (!window.paypal || !this.totalAdminFeesDue) {
        console.log('🔄 PayPal not ready, waiting...');
        setTimeout(() => this.renderPayPalButtons(), 500);
        return;
      }

      try {
        const container = document.getElementById('paypal-button-container');
        if (!container) {
          console.error('❌ PayPal container not found');
          return;
        }

        container.innerHTML = '';

        window.paypal.Buttons({
          style: {
            layout: 'vertical',
            color: 'blue',
            shape: 'rect',
            label: 'paypal',
            height: 48,
            tagline: false
          },
          
          createOrder: (data, actions) => {
            console.log('💰 Creating PayPal order in PHP...');
            const phpAmount = (this.totalAdminFeesDue).toFixed(2);
            
            return actions.order.create({
              purchase_units: [{
                amount: {
                  value: phpAmount,
                  currency_code: 'PHP'
                },
                description: `Admin fees payment for ${this.shopName}`,
                custom_id: `admin_fee_${this.currentUser.uid}_${Date.now()}`
              }],
              application_context: {
                brand_name: 'KareBook',
                landing_page: 'LOGIN',
                user_action: 'PAY_NOW',
                return_url: window.location.href,
                cancel_url: window.location.href
              }
            });
          },
          
          onApprove: async (data, actions) => {
            try {
              this.processingPayment = true;
              this.showNotificationMessage('Processing PayPal payment...', 'info');
              
              console.log('✅ PayPal payment approved, capturing...', data);
              const details = await actions.order.capture();
              console.log('💰 PayPal payment captured:', details);
              
              await this.processPayPalPayment(details);
              this.showNotificationMessage('✅ PayPal payment completed successfully! Admin fees marked as paid.', 'success');
              
              await this.loadPayments();
              
            } catch (error) {
              console.error('❌ PayPal capture error:', error);
              this.showNotificationMessage('❌ PayPal payment failed. Please try again.', 'error');
            } finally {
              this.processingPayment = false;
            }
          },
          
          onError: (err) => {
            console.error('❌ PayPal error:', err);
            this.showNotificationMessage('❌ PayPal payment error occurred. Please try again or use bank transfer.', 'error');
          },
          
          onCancel: (data) => {
            console.log('⚠️ PayPal payment cancelled by user');
            this.showNotificationMessage('Payment cancelled. You can try again or use bank transfer.', 'info');
          },
          
          onClick: (data, actions) => {
            console.log('🖱️ PayPal button clicked');
            if (this.totalAdminFeesDue <= 0) {
              this.showNotificationMessage('No admin fees due for payment.', 'error');
              return actions.reject();
            }
            return actions.resolve();
          }
          
        }).render('#paypal-button-container');
        
        console.log('✅ PayPal buttons rendered successfully');
        
      } catch (error) {
        console.error('❌ Error rendering PayPal buttons:', error);
        this.showNotificationMessage('Error initializing PayPal. Please refresh the page.', 'error');
      }
    },

    async markPayPalAsPaid(payment) {
      try {
        if (confirm(`Mark PayPal payment from ${payment.customerName} as verified and paid?\n\nAmount: ₱${this.calculateNetAmount(payment)}`)) {
          const paymentRef = doc(db, "bookings", payment.id);
          
          const updateData = {
            paymentStatus: "paid",
            isPaid: true,
            paidAt: new Date(),
            adminFee: this.calculateAdminFee(payment),
            netAmount: this.calculateNetAmount(payment),
            adminFeeStatus: 'pending',
            paypalVerified: true,
            verifiedBy: this.currentUser.uid,
            verifiedAt: new Date()
          };

          await updateDoc(paymentRef, updateData);

          await this.sendUserNotification(payment.userUID, "payment_confirmed", payment);

          const index = this.payments.findIndex(p => p.id === payment.id);
          if (index !== -1) {
            this.payments[index] = {
              ...this.payments[index],
              ...updateData
            };
          }

          this.showNotificationMessage(`✅ PayPal payment verified and marked as paid for ${payment.customerName}`, 'success');
        }
      } catch (error) {
        console.error("❌ Error marking PayPal as paid:", error);
        this.showNotificationMessage("Error verifying PayPal payment. Please try again.", 'error');
      }
    },

    handleProofUpload(event) {
      const file = event.target.files[0];
      if (file) {
        const validTypes = ['image/jpeg', 'image/png', 'image/jpg', 'application/pdf'];
        const maxSize = 5 * 1024 * 1024;
        
        if (!validTypes.includes(file.type)) {
          this.showNotificationMessage('Please upload a valid image (JPEG, PNG, JPG) or PDF file', 'error');
          return;
        }
        
        if (file.size > maxSize) {
          this.showNotificationMessage('File size must be less than 5MB', 'error');
          return;
        }
        
        this.paymentProof = file;
      }
    },

    removeProof() {
      this.paymentProof = null;
      this.$refs.fileInput.value = '';
    },

    async submitManualPayment() {
      if (!this.paymentProof) {
        this.showNotificationMessage('Please upload payment proof', 'error');
        return;
      }

      try {
        this.processingPayment = true;
        
        const proofUrl = await this.uploadPaymentProof(this.paymentProof);

        const adminPaymentData = {
          ownerUID: this.currentUser.uid,
          ownerName: this.shopName,
          amount: this.totalAdminFeesDue,
          paymentMethod: this.selectedPaymentMethod,
          paymentProof: proofUrl,
          status: 'pending_verification',
          createdAt: new Date(),
          paymentsIncluded: this.getPendingAdminFeePayments()
        };

        await addDoc(collection(db, "adminPayments"), adminPaymentData);
        await this.updateAdminFeeStatus('processing');

        this.showNotificationMessage('✅ Payment proof submitted! Admin will verify within 24 hours.', 'success');
        this.paymentProof = null;
        this.$refs.fileInput.value = '';
        await this.loadPayments();

      } catch (error) {
        console.error('Error submitting manual payment:', error);
        this.showNotificationMessage('❌ Error submitting payment. Please try again.', 'error');
      } finally {
        this.processingPayment = false;
      }
    },

    async processPayPalPayment(details) {
      try {
        console.log('💰 Processing PayPal admin fee payment...');
        
        const adminPaymentData = {
          ownerUID: this.currentUser.uid,
          ownerName: this.shopName,
          amount: this.totalAdminFeesDue,
          paymentMethod: 'paypal',
          paypalTransactionId: details.id,
          paypalOrderId: details.purchase_units[0]?.reference_id || details.id,
          paypalPayerId: details.payer?.payer_id,
          paypalDetails: details,
          status: 'completed',
          paymentStatus: 'paid',
          paidAt: new Date(),
          createdAt: new Date(),
          paymentsIncluded: this.getPendingAdminFeePayments()
        };

        const adminPaymentRef = await addDoc(collection(db, "adminPayments"), adminPaymentData);
        console.log('✅ Admin payment record created:', adminPaymentRef.id);

        await this.updateAdminFeeStatus('paid');

        await this.sendAdminPaymentNotification();

        console.log('✅ Admin fees payment completed successfully');

      } catch (error) {
        console.error('❌ Error processing PayPal payment:', error);
        throw error;
      }
    },

    async updateAdminFeeStatus(status) {
      const updatePromises = this.payments
        .filter(p => (p.isPaid || p.paymentStatus === 'paid') && 
                    (p.adminFeeStatus === 'pending' || p.adminFeeStatus === 'processing'))
        .map(payment => 
          updateDoc(doc(db, "bookings", payment.id), {
            adminFeeStatus: status,
            adminFeePaidAt: status === 'paid' ? new Date() : null,
            adminPaymentId: status === 'paid' ? `admin_${Date.now()}` : null
          })
        );

      await Promise.all(updatePromises);
      console.log(`✅ Updated ${updatePromises.length} payments admin fee status to: ${status}`);
    },

    async sendAdminPaymentNotification() {
      try {
        await addDoc(collection(db, "notifications"), {
          userId: this.currentUser.uid,
          type: "admin_fee_paid",
          title: "✅ Admin Fees Paid",
          message: `Your admin fees of ₱${this.totalAdminFeesDue.toLocaleString()} have been paid successfully.`,
          isRead: false,
          createdAt: serverTimestamp()
        });
      } catch (error) {
        console.error("❌ Error sending admin payment notification:", error);
      }
    },

    async uploadPaymentProof(file) {
      return new Promise((resolve) => {
        setTimeout(() => {
          resolve(`proof_${Date.now()}_${file.name}`);
        }, 1000);
      });
    },

    getPendingAdminFeePayments() {
      return this.payments
        .filter(p => (p.isPaid || p.paymentStatus === 'paid') && 
                     p.adminFeeStatus === 'pending')
        .map(p => ({
          paymentId: p.id,
          amount: this.calculateAdminFee(p),
          customerName: p.customerName,
          bookingId: p.bookingId
        }));
    },

    paySingleAdminFee(payment) {
      this.showNotificationMessage('Please use the main admin fee payment section above.', 'info');
    },

    async confirmPayment(payment) {
      try {
        if (confirm(`Mark payment from ${payment.customerName} as paid?\n\nNet Amount: ₱${this.calculateNetAmount(payment)}\nAdmin Fee Due: ₱${this.calculateAdminFee(payment)}`)) {
          const paymentRef = doc(db, "bookings", payment.id);
          
          const updateData = {
            paymentStatus: "paid",
            isPaid: true,
            paidAt: new Date(),
            adminFee: this.calculateAdminFee(payment),
            netAmount: this.calculateNetAmount(payment),
            adminFeeStatus: 'pending'
          };

          await updateDoc(paymentRef, updateData);

          await this.sendUserNotification(payment.userUID, "payment_confirmed", payment);

          const index = this.payments.findIndex(p => p.id === payment.id);
          if (index !== -1) {
            this.payments[index] = {
              ...this.payments[index],
              ...updateData
            };
          }

          this.showNotificationMessage(`✅ Payment marked as paid for ${payment.customerName}`, 'success');
          console.log(`✅ Payment ${payment.id} marked as paid with paidAt:`, updateData.paidAt);
        }
      } catch (error) {
        console.error("❌ Error confirming payment:", error);
        this.showNotificationMessage("Error confirming payment. Please try again.", 'error');
      }
    },

    async cancelPayment(payment) {
      try {
        const reason = prompt("Please provide a reason for marking as failed:");
        if (reason !== null) {
          const paymentRef = doc(db, "bookings", payment.id);
          
          const updateData = {
            paymentStatus: "failed",
            declineReason: reason,
            failedAt: new Date(),
            isPaid: false
          };

          await updateDoc(paymentRef, updateData);

          await this.sendUserNotification(payment.userUID, "payment_failed", payment);

          const index = this.payments.findIndex(p => p.id === payment.id);
          if (index !== -1) {
            this.payments[index] = {
              ...this.payments[index],
              ...updateData
            };
          }

          this.showNotificationMessage(`❌ Payment marked as failed for ${payment.customerName}`, 'success');
        }
      } catch (error) {
        console.error("❌ Error cancelling payment:", error);
        this.showNotificationMessage("Error cancelling payment. Please try again.", 'error');
      }
    },

    logout() {
      const auth = getAuth();
      signOut(auth).then(() => {
        localStorage.removeItem("isLoggedIn");
        localStorage.removeItem("userRole");
        window.location.href = "/";
      });
    }
  },

  async mounted() {
    const auth = getAuth();
    
    onAuthStateChanged(auth, async (user) => {
      if (user) {
        this.currentUser = user;
        
        const ownerData = JSON.parse(localStorage.getItem("ownerData"));
        if (ownerData && ownerData.shopName) {
          this.shopName = ownerData.shopName;
        }

        await this.loadPayments();
      } else {
        window.location.href = "/";
      }
    });
  }
}
</script>

<style scoped>
/* All CSS remains exactly the same as before */
/* ===== UPDATED COLOR SCHEME ===== */
.owner-payments {
  background: linear-gradient(135deg, #f8fafc 0%, #e2e8f0 100%);
  min-height: 100vh;
  font-family: "Inter", sans-serif;
  color: #1e293b;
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
  text-decoration: none;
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
  background: rgba(220, 38, 38, 0.9);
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
  background: rgba(185, 28, 28, 0.9);
  transform: translateY(-1px);
}

/* Notification System */
.notification {
  position: fixed;
  top: 100px;
  right: 2rem;
  background: white;
  padding: 1rem 1.5rem;
  border-radius: 12px;
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.15);
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  z-index: 2000;
  animation: slideInRight 0.3s ease;
  border-left: 4px solid;
  max-width: 400px;
}

.notification.success {
  border-left-color: #10b981;
  background: #f0fdf4;
}

.notification.error {
  border-left-color: #ef4444;
  background: #fef2f2;
}

.notification.info {
  border-left-color: #3b82f6;
  background: #f0f9ff;
}

.notification-content {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  flex: 1;
}

.notification-content i {
  font-size: 1.2rem;
}

.notification.success .notification-content i {
  color: #10b981;
}

.notification.error .notification-content i {
  color: #ef4444;
}

.notification.info .notification-content i {
  color: #3b82f6;
}

.close-notification {
  background: none;
  border: none;
  font-size: 1.2rem;
  color: #6b7280;
  cursor: pointer;
  padding: 0;
  width: 24px;
  height: 24px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  transition: all 0.3s ease;
}

.close-notification:hover {
  background: rgba(0, 0, 0, 0.1);
  color: #374151;
}

@keyframes slideInRight {
  from {
    transform: translateX(100%);
    opacity: 0;
  }
  to {
    transform: translateX(0);
    opacity: 1;
  }
}

.main {
  flex: 1;
  max-width: 1800px;
  margin: 120px auto 80px;
  padding: 0 2rem;
  width: 100%;
}

.shop-header {
  margin-bottom: 2rem;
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

.content-section {
  background: rgba(255, 255, 255, 0.9);
  backdrop-filter: blur(10px);
  padding: 2rem;
  border-radius: 16px;
  box-shadow: 0 8px 25px rgba(98, 77, 143, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.5);
}

/* Loading State */
.loading-state {
  text-align: center;
  padding: 3rem;
  color: #8f6ca3;
}

.loading-state i {
  font-size: 2rem;
  margin-bottom: 1rem;
  color: #624d8f;
}

.loading-state p {
  font-size: 1.1rem;
  font-weight: 500;
}

/* Empty State */
.empty-state {
  text-align: center;
  padding: 3rem;
  color: #8f6ca3;
}

.empty-state i {
  font-size: 3rem;
  margin-bottom: 1rem;
  color: #d0a9d1;
}

.empty-state h3 {
  margin-bottom: 0.5rem;
  color: #624d8f;
}

.empty-state p {
  color: #8f6ca3;
}

/* ===== PAYMENT SUMMARY CARDS ===== */
.payment-summary {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 1.5rem;
  margin-bottom: 2rem;
}

.payment-time {
  font-size: 0.7rem;
  color: #6b7280;
  margin-top: 2px;
}

/* Payment Info Enhancement */
.payment-info {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.summary-card {
  background: rgba(255, 255, 255, 0.8);
  backdrop-filter: blur(10px);
  padding: 1.5rem;
  border-radius: 12px;
  display: flex;
  align-items: center;
  gap: 1rem;
  border: 1px solid rgba(98, 77, 143, 0.1);
  box-shadow: 0 4px 15px rgba(98, 77, 143, 0.1);
  transition: all 0.3s ease;
}

.summary-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(98, 77, 143, 0.15);
}

.summary-icon {
  width: 50px;
  height: 50px;
  border-radius: 10px;
  background: linear-gradient(135deg, #624d8f, #8f6ca3);
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  font-size: 1.2rem;
}

.summary-icon.pending {
  background: linear-gradient(135deg, #f59e0b, #fbbf24);
}

.summary-icon.admin {
  background: linear-gradient(135deg, #ef4444, #f87171);
}

.summary-info {
  display: flex;
  flex-direction: column;
}

.summary-info h4 {
  font-size: 0.9rem;
  color: #8f6ca3;
  margin-bottom: 0.5rem;
  font-weight: 600;
}

.summary-amount {
  font-size: 1.5rem;
  font-weight: 800;
  color: #624d8f;
  font-family: "Montserrat", sans-serif;
}

.summary-amount.pending {
  color: #f59e0b;
}

.summary-amount.admin {
  color: #ef4444;
}

.summary-info small {
  color: #8f6ca3;
  font-size: 0.8rem;
  margin-top: 0.25rem;
}

/* ===== ADMIN PAYMENT SECTION ===== */
.admin-payment-section {
  background: linear-gradient(135deg, #fff7ed, #fed7aa);
  border: 1px solid #fdba74;
  border-radius: 12px;
  padding: 1.5rem;
  margin-bottom: 2rem;
}

.admin-payment-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
}

.admin-payment-header h3 {
  color: #c2410c;
  font-size: 1.2rem;
  font-weight: 600;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.due-amount {
  background: #c2410c;
  color: white;
  padding: 0.5rem 1rem;
  border-radius: 20px;
  font-weight: 600;
  font-size: 0.9rem;
}

.admin-payment-methods {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1rem;
  margin-bottom: 1.5rem;
}

.payment-method-card {
  background: white;
  border: 2px solid #e5e7eb;
  border-radius: 10px;
  padding: 1rem;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  gap: 1rem;
}

.payment-method-card:hover {
  border-color: #624d8f;
  transform: translateY(-2px);
}

.payment-method-card.active {
  border-color: #624d8f;
  background: rgba(98, 77, 143, 0.05);
}

.method-icon {
  width: 40px;
  height: 40px;
  border-radius: 8px;
  background: linear-gradient(135deg, #624d8f, #8f6ca3);
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  font-size: 1.1rem;
}

.method-info h4 {
  font-size: 0.9rem;
  font-weight: 600;
  color: #624d8f;
  margin-bottom: 0.25rem;
}

.method-info p {
  font-size: 0.8rem;
  color: #6b7280;
  margin: 0;
}

.method-info small {
  font-size: 0.75rem;
  color: #9ca3af;
}

/* PayPal Section */
.paypal-section {
  margin: 1.5rem 0;
}

.paypal-container {
  background: white;
  padding: 1.5rem;
  border-radius: 10px;
  border: 1px solid #e5e7eb;
}

/* Manual Payment Section */
.manual-payment-section {
  margin: 1.5rem 0;
}

.payment-instructions {
  margin-bottom: 1.5rem;
}

.payment-instructions h4 {
  color: #624d8f;
  margin-bottom: 1rem;
  font-size: 1rem;
}

.instructions {
  background: #f8fafc;
  padding: 1rem;
  border-radius: 8px;
  border-left: 4px solid #624d8f;
}

.bank-details {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.bank-detail {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.5rem 0;
  border-bottom: 1px solid #e5e7eb;
}

.bank-detail:last-child {
  border-bottom: none;
}

.bank-detail .label {
  color: #6b7280;
  font-weight: 500;
}

.bank-detail .value {
  color: #1f2937;
  font-weight: 600;
}

.bank-detail .value.amount {
  color: #059669;
  font-size: 1.1rem;
}

.proof-upload-section {
  margin-bottom: 1.5rem;
}

.upload-label {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  color: #624d8f;
  font-weight: 500;
  margin-bottom: 0.5rem;
  cursor: pointer;
}

.file-input {
  width: 100%;
  padding: 0.75rem;
  border: 2px dashed #d1d5db;
  border-radius: 8px;
  background: #f9fafb;
  margin-bottom: 0.5rem;
  transition: all 0.3s ease;
}

.file-input:hover {
  border-color: #624d8f;
  background: #f3f4f6;
}

.upload-preview {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  background: #d1fae5;
  padding: 0.75rem;
  border-radius: 8px;
  margin-top: 0.5rem;
  border: 1px solid #10b981;
}

.upload-preview i {
  color: #059669;
}

.upload-preview span {
  flex: 1;
  color: #065f46;
  font-weight: 500;
}

.remove-proof {
  background: none;
  border: none;
  color: #dc2626;
  cursor: pointer;
  font-size: 1.2rem;
  padding: 0;
  width: 24px;
  height: 24px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  transition: all 0.3s ease;
}

.remove-proof:hover {
  background: #fef2f2;
}

.upload-note {
  color: #6b7280;
  font-size: 0.8rem;
  display: block;
  margin-top: 0.25rem;
}

.submit-proof-btn {
  background: linear-gradient(135deg, #059669, #10b981);
  color: white;
  border: none;
  padding: 1rem 2rem;
  border-radius: 10px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  font-size: 1rem;
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  width: 100%;
  justify-content: center;
}

.submit-proof-btn:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(5, 150, 105, 0.3);
}

.submit-proof-btn:disabled {
  background: #9ca3af;
  cursor: not-allowed;
  transform: none;
}

.payment-note {
  background: #dbeafe;
  color: #1e40af;
  padding: 1rem;
  border-radius: 8px;
  font-size: 0.9rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin-top: 1rem;
  border-left: 4px solid #3b82f6;
}

/* ===== PAYMENT CARDS ===== */
.section-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2rem;
  flex-wrap: wrap;
  gap: 1rem;
}

.section-header h3 {
  font-size: 1.3rem;
  font-weight: 600;
  color: #624d8f;
}

.filter-options {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
}

.filter-select {
  padding: 0.5rem 1rem;
  border: 2px solid rgba(98, 77, 143, 0.2);
  border-radius: 8px;
  background: rgba(255, 255, 255, 0.9);
  font-size: 0.9rem;
  min-width: 120px;
  transition: all 0.3s ease;
}

.filter-select:focus {
  outline: none;
  border-color: #624d8f;
  background: white;
}

.payments-grid {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  margin-bottom: 2rem;
}

.payment-card {
  background: rgba(255, 255, 255, 0.8);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(98, 77, 143, 0.1);
  border-radius: 12px;
  padding: 1.5rem;
  transition: all 0.3s ease;
}

.payment-card:hover {
  box-shadow: 0 4px 12px rgba(98, 77, 143, 0.1);
  transform: translateY(-2px);
}

.payment-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 1rem;
  flex-wrap: wrap;
  gap: 1rem;
}

.payment-info h4 {
  font-size: 1.1rem;
  font-weight: 700;
  margin-bottom: 0.25rem;
  color: #624d8f;
}

.booking-id {
  color: #8f6ca3;
  font-size: 0.85rem;
}

/* ✅ ADDED: Booking Status Styles */
.booking-status {
  padding: 0.3rem 0.8rem;
  border-radius: 12px;
  font-size: 0.7rem;
  font-weight: 600;
  display: inline-flex;
  align-items: center;
  gap: 0.25rem;
  margin-top: 0.25rem;
}

.booking-status.pending {
  background: #fef3c7;
  color: #92400e;
  border: 1px solid #f59e0b;
}

.booking-status.approved {
  background: #d1fae5;
  color: #065f46;
  border: 1px solid #10b981;
}

.booking-status.declined {
  background: #fee2e2;
  color: #991b1b;
  border: 1px solid #ef4444;
}

.booking-status.completed {
  background: #dbeafe;
  color: #1e40af;
  border: 1px solid #3b82f6;
}

.payment-status-group {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  align-items: flex-end;
}

.payment-status {
  padding: 0.4rem 1rem;
  border-radius: 20px;
  font-size: 0.75rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.payment-status.paid {
  background: #d1fae5;
  color: #065f46;
  border: 1px solid #10b981;
}

.payment-status.pending {
  background: #fef3c7;
  color: #92400e;
  border: 1px solid #f59e0b;
}

.payment-status.failed {
  background: #fee2e2;
  color: #991b1b;
  border: 1px solid #ef4444;
}

.admin-status {
  padding: 0.3rem 0.8rem;
  border-radius: 12px;
  font-size: 0.7rem;
  font-weight: 600;
  display: flex;
  align-items: center;
  gap: 0.25rem;
}

.admin-status.pending {
  background: #fef3c7;
  color: #92400e;
  border: 1px solid #f59e0b;
}

.admin-status.paid {
  background: #d1fae5;
  color: #065f46;
  border: 1px solid #10b981;
}

.admin-status.processing {
  background: #dbeafe;
  color: #1e40af;
  border: 1px solid #3b82f6;
}

/* Compact Payment Details */
.payment-details-compact {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
  gap: 1rem;
  margin-bottom: 1rem;
}

.detail-compact {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.detail-compact .label {
  font-size: 0.8rem;
  color: #8f6ca3;
  font-weight: 500;
}

.detail-compact .value {
  font-size: 0.9rem;
  color: #624d8f;
  font-weight: 500;
}

.detail-compact .value.amount {
  font-weight: 700;
  font-size: 1rem;
  color: #059669;
}

.detail-compact .value.admin-fee {
  color: #ef4444;
  font-weight: 600;
}

/* ✅ ADDED: Booking Status in Details */
.detail-compact .value.pending {
  color: #f59e0b;
  font-weight: 600;
}

.detail-compact .value.approved {
  color: #10b981;
  font-weight: 600;
}

.detail-compact .value.declined {
  color: #ef4444;
  font-weight: 600;
}

.detail-compact .value.completed {
  color: #3b82f6;
  font-weight: 600;
}

/* Payment Actions */
.payment-actions {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 0.75rem;
  margin-top: 1rem;
  flex-wrap: wrap;
}

.status-actions {
  display: flex;
  gap: 0.5rem;
}

.admin-fee-action {
  display: flex;
  gap: 0.5rem;
}

.action-btn {
  padding: 0.5rem 1rem;
  border: none;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  font-size: 0.85rem;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  white-space: nowrap;
}

.view-btn {
  background: #3b82f6;
  color: white;
}

.view-btn:hover {
  background: #2563eb;
  transform: translateY(-1px);
}

.confirm-btn {
  background: #22c55e;
  color: white;
}

.confirm-btn:hover {
  background: #16a34a;
  transform: translateY(-1px);
}

.cancel-btn {
  background: #ef4444;
  color: white;
}

.cancel-btn:hover {
  background: #dc2626;
  transform: translateY(-1px);
}

.pay-admin-btn {
  background: #f59e0b;
  color: white;
}

.pay-admin-btn:hover {
  background: #d97706;
  transform: translateY(-1px);
}

/* ✅ ADDED: Disabled Button Styles */
.disabled-btn {
  background: #9ca3af !important;
  color: #6b7280 !important;
  cursor: not-allowed !important;
  transform: none !important;
}

.disabled-btn:hover {
  transform: none !important;
}

.approval-note {
  color: #6b7280;
  font-size: 0.75rem;
  margin-top: 0.25rem;
  display: block;
}

/* Full Payment Details */
.payment-full-details {
  margin-top: 1.5rem;
  padding-top: 1.5rem;
  border-top: 1px solid rgba(98, 77, 143, 0.1);
}

.full-details-section {
  margin-bottom: 1.5rem;
}

.full-details-section h5 {
  margin: 0 0 1rem 0;
  color: #624d8f;
  font-size: 1rem;
  font-weight: 600;
}

.details-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1rem;
}

.detail-full {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.detail-full .label {
  font-size: 0.8rem;
  color: #8f6ca3;
  font-weight: 500;
}

.detail-full .value {
  font-size: 0.9rem;
  color: #624d8f;
  font-weight: 500;
}

.transaction-id {
  font-family: monospace;
  background: rgba(98, 77, 143, 0.1);
  padding: 0.25rem 0.5rem;
  border-radius: 4px;
  font-size: 0.8rem;
  color: #624d8f;
}

/* Payment Breakdown */
.payment-breakdown {
  background: rgba(98, 77, 143, 0.05);
  padding: 1rem;
  border-radius: 8px;
  margin: 1rem 0;
  border-left: 4px solid #624d8f;
}

.payment-breakdown h5 {
  margin: 0 0 0.75rem 0;
  color: #624d8f;
  font-size: 0.9rem;
  font-weight: 600;
}

.breakdown-grid {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.breakdown-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.25rem 0;
  font-size: 0.85rem;
}

.breakdown-item.subtotal {
  border-top: 1px solid rgba(98, 77, 143, 0.2);
  padding-top: 0.5rem;
  margin-top: 0.25rem;
  font-weight: 600;
}

.breakdown-item.admin-fee {
  color: #ef4444;
  border-top: 1px solid rgba(98, 77, 143, 0.2);
  padding-top: 0.5rem;
  margin-top: 0.25rem;
  font-weight: 600;
}

.breakdown-item.net-amount {
  border-top: 2px solid #059669;
  padding-top: 0.75rem;
  margin-top: 0.5rem;
  font-weight: 700;
  color: #059669;
  font-size: 1rem;
}

.payment-timeline {
  margin-top: 1rem;
  padding-top: 1rem;
  border-top: 1px solid rgba(98, 77, 143, 0.1);
}

.timeline-item {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.9rem;
  margin-bottom: 0.5rem;
}

.timeline-item .paid {
  color: #22c55e;
}

.timeline-item .admin-paid {
  color: #059669;
}

.timeline-item .processing {
  color: #3b82f6;
}

/* Financial Summary */
.financial-summary {
  margin-top: 2rem;
  padding-top: 2rem;
  border-top: 2px solid rgba(98, 77, 143, 0.1);
}

.financial-summary h3 {
  font-size: 1.3rem;
  font-weight: 600;
  color: #624d8f;
  margin-bottom: 1.5rem;
}

.financial-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1.5rem;
}

.financial-card {
  background: rgba(255, 255, 255, 0.8);
  backdrop-filter: blur(10px);
  padding: 1.5rem;
  border-radius: 12px;
  text-align: center;
  border: 1px solid rgba(98, 77, 143, 0.1);
  box-shadow: 0 4px 15px rgba(98, 77, 143, 0.1);
  transition: all 0.3s ease;
}

.financial-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(98, 77, 143, 0.15);
}

.financial-card.net {
  background: rgba(209, 250, 229, 0.8);
  border-color: rgba(16, 185, 129, 0.3);
}

.financial-card h4 {
  font-size: 0.9rem;
  color: #8f6ca3;
  margin-bottom: 0.5rem;
  font-weight: 600;
}

.financial-amount {
  font-size: 1.5rem;
  font-weight: 800;
  color: #624d8f;
  margin: 0.5rem 0;
  font-family: "Montserrat", sans-serif;
}

.financial-amount.admin {
  color: #ef4444;
}

.financial-amount.net {
  color: #059669;
}

.financial-card small {
  color: #8f6ca3;
  font-size: 0.8rem;
}

/* ✅ ADDED: Enhanced PayPal Styles */
.paypal-header {
  text-align: center;
  margin-bottom: 1.5rem;
  padding-bottom: 1rem;
  border-bottom: 1px solid #e5e7eb;
}

.paypal-header h4 {
  color: #003087;
  margin-bottom: 1rem;
  font-weight: 600;
}

.paypal-options {
  display: flex;
  gap: 1rem;
  justify-content: center;
  margin-bottom: 1rem;
}

.paypal-option {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.75rem 1rem;
  border: 2px solid #e5e7eb;
  border-radius: 8px;
  background: white;
  color: #6b7280;
  font-weight: 500;
  transition: all 0.3s ease;
}

.paypal-option.active {
  border-color: #0070ba;
  background: #f0f9ff;
  color: #0070ba;
}

.paypal-option i {
  font-size: 1.2rem;
}

.paypal-button-wrapper {
  margin: 1.5rem 0;
  min-height: 100px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.paypal-loading,
.paypal-error {
  text-align: center;
  padding: 2rem;
  color: #6b7280;
}

.paypal-loading i {
  font-size: 2rem;
  margin-bottom: 1rem;
  color: #0070ba;
}

.paypal-error i {
  font-size: 2rem;
  margin-bottom: 1rem;
  color: #ef4444;
}

.paypal-footer {
  text-align: center;
  margin-top: 1.5rem;
  padding-top: 1.5rem;
  border-top: 1px solid #e5e7eb;
}

.paypal-secure {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  color: #059669;
  font-weight: 500;
  margin-bottom: 0.5rem;
}

.paypal-note {
  color: #6b7280;
  font-size: 0.9rem;
  margin-bottom: 1rem;
}

.paypal-powered {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  color: #003087;
  font-size: 0.9rem;
}

.paypal-powered i {
  font-size: 1.2rem;
  color: #003087;
}

/* Ensure PayPal button container styles */
#paypal-button-container {
  width: 100%;
  max-width: 400px;
  margin: 0 auto;
}

#paypal-button-container iframe {
  border-radius: 8px !important;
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
  .main {
    margin: 110px auto 80px;
    padding: 0 1rem;
  }
  
  .nav-links {
    gap: 0.4rem;
  }
  
  .nav-btn {
    padding: 6px 12px;
    font-size: 0.8rem;
  }
  
  .header {
    padding: 0.8rem 1rem;
  }
  
  .content-section {
    padding: 1.5rem;
  }
  
  .payment-summary {
    grid-template-columns: repeat(2, 1fr);
  }
  
  .admin-payment-methods {
    grid-template-columns: 1fr;
  }
  
  .payment-header {
    flex-direction: column;
    align-items: flex-start;
  }
  
  .payment-status-group {
    align-items: flex-start;
  }
  
  .payment-actions {
    flex-direction: column;
    align-items: stretch;
  }
  
  .status-actions, .admin-fee-action {
    justify-content: space-between;
    width: 100%;
  }
  
  .financial-grid {
    grid-template-columns: 1fr;
  }
  
  .payment-details-compact {
    grid-template-columns: 1fr;
  }
  
  .details-grid {
    grid-template-columns: 1fr;
  }
  
  .bank-detail {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.25rem;
  }
}

@media (max-width: 480px) {
  .payment-summary {
    grid-template-columns: 1fr;
  }
  
  .page-title {
    font-size: 1.8rem;
  }
  
  .action-btn {
    width: 100%;
    justify-content: center;
  }
  
  .status-actions, .admin-fee-action {
    flex-direction: column;
  }
}
</style>