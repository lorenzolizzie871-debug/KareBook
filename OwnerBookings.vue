<template>
  <div class="owner-bookings">
    <!-- ===== HEADER ===== -->
    <header class="header">
      <nav class="nav">
        <div class="logo">
          <img src="/images/karebook-logo.png" alt="KareBook Logo" />
          <span class="logo-text">KareBook</span>
        </div>

        <div class="nav-links">
          <button
            v-for="btn in navButtons"
            :key="btn.name"
            class="nav-btn"
            :class="{ active: activePage === btn.name }"
            @click="navigate(btn.route, btn.name)"
          >
            {{ btn.label }}
          </button>
        </div>
      </nav>
    </header>

    <!-- ===== NOTIFICATION ===== -->
    <div v-if="showNotification" class="notification" :class="notificationType">
      <div class="notification-content">
        <i :class="notificationIcon"></i>
        <span>{{ notificationMessage }}</span>
      </div>
      <button class="close-notification" @click="hideNotification">×</button>
    </div>

    <!-- ===== MAIN CONTENT ===== -->
    <main class="main">
      <div class="content-header">
        <h1 class="page-title">Booking Requests</h1>
        <p class="page-subtitle">Manage your active and past bookings</p>
        
        <!-- Search and Filter -->
        <div class="search-filter-container">
          <div class="search-box">
            <i class="fas fa-search"></i>
            <input 
              type="text" 
              v-model="searchQuery" 
              placeholder="Search by customer name or machine..."
              class="search-input"
            >
          </div>
          <div class="date-filter">
            <input 
              type="date" 
              v-model="dateFilter" 
              class="date-input"
            >
            <button v-if="dateFilter" class="clear-date" @click="clearDateFilter">×</button>
          </div>
        </div>

        <!-- Status Filter -->
        <div class="filter-tabs">
          <button 
            v-for="status in statusFilters" 
            :key="status.value"
            class="filter-tab"
            :class="{ active: currentFilter === status.value, 'has-new': hasNewBookings(status.value) }"
            @click="setCurrentFilter(status.value)"
          >
            {{ status.label }}
            <span 
              v-if="status.value === 'pending' && getStatusCount('pending') > 0" 
              class="count-badge"
            >
              {{ getStatusCount('pending') }}
            </span>
            <span 
              v-if="status.value !== 'pending' && status.value !== 'all' && hasNewBookings(status.value)" 
              class="new-indicator"
            ></span>
          </button>
        </div>

        <!-- Compact Stats Summary -->
        <div class="compact-stats">
          <div class="stat-item" v-for="stat in compactStats" :key="stat.label">
            <div class="stat-value">{{ stat.value }}</div>
            <div class="stat-label">{{ stat.label }}</div>
          </div>
        </div>
      </div>

      <div class="bookings-container">
        <!-- Loading State -->
        <div v-if="loading" class="loading-state">
          <i class="fas fa-spinner fa-spin"></i>
          <p>Loading bookings...</p>
        </div>

        <!-- Empty State -->
        <div v-else-if="filteredBookings.length === 0" class="empty-state">
          <i class="fas fa-calendar-times"></i>
          <h3>No {{ currentFilter }} bookings</h3>
          <p>There are no {{ currentFilter }} bookings at the moment.</p>
        </div>

        <!-- Bookings Table -->
        <div v-else class="bookings-table">
          <!-- HEADER -->
          <div class="table-header">
            <span>Customer</span>
            <span>Package</span>
            <span>Date</span>
            <span>Duration</span>
            <span>Amount</span>
            <span>Status</span>
            <span class="action-header">Action</span>
          </div>

          <!-- ROWS -->
          <div
            v-for="booking in sortedBookings"
            :key="booking.id"
            class="table-row"
            :class="`status-${booking.status}`"
          >
            <span class="customer-info">
              <strong>{{ booking.fullName }}</strong>
              <small>{{ booking.phone }}</small>
              <small class="request-time" v-if="booking.createdAt">
                Requested: {{ formatTimeAgo(booking.createdAt) }}
              </small>

              <small v-if="booking.autoDeclined" class="auto-declined-info">
                ⚡ Auto-declined due to conflict
              </small>
              
              <!-- Cancellation Info -->
              <small v-if="booking.status === 'cancelled'" class="cancellation-info">
                Cancelled: {{ formatTimeAgo(booking.cancelledAt) }}
                <span v-if="booking.cancelReason" class="cancel-reason">
                  • Reason: {{ booking.cancelReason }}
                </span>
              </small>
              
              <!-- Payment Method Info -->
              <small class="payment-method">
                <i class="fas fa-credit-card"></i>
                {{ formatPaymentMethod(booking.paymentMethod) }}
                <span v-if="isPaid(booking)" class="paid-badge">• Paid</span>
                <span v-else class="unpaid-badge">• Unpaid</span>
              </small>
              
              <!-- Refund Status -->
              <small v-if="booking.status === 'cancelled' || booking.status === 'declined'" class="refund-status" :class="booking.refundStatus || 'pending'">
                <i class="fas fa-wallet"></i>
                Refund: {{ formatRefundStatus(booking.refundStatus) }}
              </small>
            </span>
            
            <span class="machine-info">{{ booking.machineName }}</span>
            
            <span class="date-info">
              {{ formatDate(booking.startDate) }}
              <small class="date-badge" v-if="isBookingActive(booking)">Active</small>
              <small class="date-badge started" v-if="hasRentalStarted(booking)">Started</small>
              <small class="date-badge completed" v-if="isBookingCompleted(booking) && booking.status === 'completed'">Completed</small>
            </span>
            
            <span>{{ booking.totalDays }} day(s)</span>
            
            <span class="amount">₱{{ formatAmount(getBookingAmount(booking)) }}</span>
            
            <span class="status-badge" :class="booking.status">
              {{ formatStatus(booking.status) }}
            </span>

            <div class="table-actions">
              <!-- Pending Actions -->
              <button 
                v-if="booking.status === 'pending'" 
                class="action-btn approve" 
                @click="handleApprove(booking)"
                :disabled="updatingBooking === booking.id"
              >
                <i v-if="updatingBooking === booking.id" class="fas fa-spinner fa-spin"></i>
                {{ updatingBooking === booking.id ? '...' : 'Approve' }}
              </button>
              
              <button 
                v-if="booking.status === 'pending'" 
                class="action-btn decline" 
                @click="handleDecline(booking)"
                :disabled="updatingBooking === booking.id"
              >
                <i v-if="updatingBooking === booking.id" class="fas fa-spinner fa-spin"></i>
                {{ updatingBooking === booking.id ? '...' : 'Decline' }}
              </button>

              <!-- Approved Actions - Show Complete button only if not auto-completed -->
              <button 
                v-if="booking.status === 'approved' && !isBookingCompleted(booking) && !shouldAutoComplete(booking)" 
                class="action-btn complete" 
                @click="handleComplete(booking)"
                :disabled="updatingBooking === booking.id"
              >
                <i v-if="updatingBooking === booking.id" class="fas fa-spinner fa-spin"></i>
                {{ updatingBooking === booking.id ? '...' : 'Complete' }}
              </button>

              <!-- Auto Complete Indicator -->
              <div 
                v-if="booking.status === 'approved' && shouldAutoComplete(booking)" 
                class="auto-complete-indicator"
              >
                <small>
                  <i class="fas fa-clock"></i>
                  Auto completes {{ formatTimeUntilCompletion(booking) }}
                </small>
              </div>

              <button 
                v-if="booking.status === 'approved' && !isPaid(booking)" 
                class="action-btn mark-paid" 
                @click="handleMarkAsPaid(booking)"
                :disabled="updatingBooking === booking.id"
              >
                <i v-if="updatingBooking === booking.id" class="fas fa-spinner fa-spin"></i>
                Mark Paid
              </button>

              <!-- Cancel Booking Button -->
              <button 
                v-if="canCancelBooking(booking)" 
                class="action-btn cancel" 
                @click="handleCancelBooking(booking)"
                :disabled="updatingBooking === booking.id"
              >
                <i v-if="updatingBooking === booking.id" class="fas fa-spinner fa-spin"></i>
                {{ updatingBooking === booking.id ? '...' : 'Cancel' }}
              </button>

              <!-- Cannot Cancel Message -->
              <div v-if="booking.status === 'approved' && !canCancelBooking(booking)" class="no-cancel-message">
                <small>
                  <i class="fas fa-info-circle"></i>
                  Cannot cancel - rental started
                </small>
              </div>

              <!-- Refund Button for Cancelled/Declined Bookings -->
              <button 
                v-if="canProcessRefund(booking)" 
                class="action-btn refund" 
                @click="processRefund(booking)"
                :disabled="updatingBooking === booking.id"
              >
                <i v-if="updatingBooking === booking.id" class="fas fa-spinner fa-spin"></i>
                <i v-else class="fas fa-money-bill-wave"></i>
                {{ updatingBooking === booking.id ? 'Processing...' : 'Refund' }}
              </button>

              <!-- Refund Not Applicable Message -->
              <div v-else-if="(booking.status === 'cancelled' || booking.status === 'declined') && !booking.refundStatus && !canProcessRefund(booking)" 
                   class="no-refund-message">
                <small>
                  <i class="fas fa-info-circle"></i>
                  {{ getRefundNotApplicableReason(booking) }}
                </small>
              </div>

              <!-- Refund Status Badge -->
              <span 
                v-if="booking.refundStatus" 
                class="refund-badge" 
                :class="booking.refundStatus"
              >
                <i :class="getRefundStatusIcon(booking.refundStatus)"></i>
                {{ formatRefundStatus(booking.refundStatus) }}
              </span>

              <!-- View Button for All -->
              <button 
                class="action-btn view" 
                @click="viewBookingDetails(booking)"
              >
                <i class="fas fa-eye"></i>
                <span class="view-text">View</span>
              </button>
            </div>
          </div>
        </div>
      </div>
    </main>

    <!-- ===== BOOKING DETAILS MODAL ===== -->
    <div v-if="showBookingDetails" class="modal-overlay" @click.self="closeBookingDetails">
      <div class="modal booking-details-modal">
        <button class="close-btn" @click="closeBookingDetails">×</button>
        
        <div class="modal-header">
          <h2>Booking Details</h2>
          <p class="modal-subtitle">Complete booking information</p>
        </div>

        <div class="booking-details" v-if="selectedBooking">
          <!-- PayPal Refund Info -->
          <div v-if="selectedBooking.paymentMethod === 'paypal' && (selectedBooking.status === 'cancelled' || selectedBooking.status === 'declined')" class="paypal-refund-info">
            <p><strong>Payment Method:</strong> PayPal</p>
            <p><strong>Refund Type:</strong> 
              <span v-if="selectedBooking.cancelledBy === 'user' && selectedBooking.cancellationFee > 0">
                Partial Refund (Cancellation Fee Applied)
              </span>
              <span v-else>
                Full Refund
              </span>
            </p>
            <p><strong>Revenue Impact:</strong> This refund will be deducted from your total revenue</p>
          </div>

          <!-- COD No Refund Info -->
          <div v-if="selectedBooking.paymentMethod === 'cod' && (selectedBooking.status === 'cancelled' || selectedBooking.status === 'declined')" class="cod-no-refund-info">
            <p><strong>Payment Method:</strong> Cash on Delivery (COD)</p>
            <p><strong>Refund Status:</strong> No refund applicable for COD payments</p>
            <p><strong>Revenue Impact:</strong> No revenue was recorded for this booking</p>
          </div>

          <!-- Auto Completion Alert -->
          <div v-if="selectedBooking.status === 'approved' && shouldAutoComplete(selectedBooking)" class="auto-complete-alert">
            <i class="fas fa-clock"></i>
            <div>
              <strong>Auto Completion</strong>
              <p>This booking will automatically be marked as completed on {{ formatDate(selectedBooking.endDate) }}</p>
              <p><strong>Time remaining:</strong> {{ formatTimeUntilCompletion(selectedBooking) }}</p>
            </div>
          </div>

          <!-- Cancellation/Decline Alert -->
          <div v-if="selectedBooking.status === 'cancelled' || selectedBooking.status === 'declined'" class="cancellation-alert">
            <i class="fas fa-times-circle"></i>
            <div>
              <strong>Booking {{ selectedBooking.status === 'declined' ? 'Declined' : 'Cancelled' }}</strong>
              <p>This booking was {{ selectedBooking.status }} on {{ formatTimestamp(selectedBooking.cancelledAt || selectedBooking.declinedAt) }}</p>
              <p v-if="selectedBooking.cancelReason || selectedBooking.declineReason" class="cancel-reason-text">
                <strong>Reason:</strong> {{ selectedBooking.cancelReason || selectedBooking.declineReason }}
              </p>
              <div class="refund-info">
                <p><strong>Total Amount:</strong> ₱{{ formatAmount(getBookingAmount(selectedBooking)) }}</p>
                <p v-if="selectedBooking.cancellationFee"><strong>Cancellation Fee:</strong> ₱{{ formatAmount(selectedBooking.cancellationFee || 0) }}</p>
                <p><strong>Refund Amount:</strong> ₱{{ formatAmount(calculateRefundAmount(selectedBooking)) }}</p>
                <div v-if="selectedBooking.refundStatus" class="refund-status-info">
                  <p><strong>Refund Status:</strong> 
                    <span class="refund-badge large" :class="selectedBooking.refundStatus">
                      {{ formatRefundStatus(selectedBooking.refundStatus) }}
                    </span>
                  </p>
                  <p v-if="selectedBooking.refundedAt">
                    <strong>Refunded On:</strong> {{ formatTimestamp(selectedBooking.refundedAt) }}
                  </p>
                </div>
              </div>
            </div>
          </div>

          <div class="detail-section">
            <h3>👤 Customer Information</h3>
            <div class="detail-grid">
              <div class="detail-item">
                <label>Full Name:</label>
                <span>{{ selectedBooking.fullName }}</span>
              </div>
              <div class="detail-item">
                <label>Phone:</label>
                <span>{{ selectedBooking.phone }}</span>
              </div>
              <div class="detail-item">
                <label>Email:</label>
                <span>{{ selectedBooking.email }}</span>
              </div>
              <div class="detail-item">
                <label>Address:</label>
                <span>{{ selectedBooking.address || 'N/A' }}</span>
              </div>
              <div class="detail-item">
                <label>Requested At:</label>
                <span>{{ formatTimestamp(selectedBooking.createdAt) }}</span>
              </div>
            </div>
          </div>

          <div class="detail-section">
            <h3>📅 Booking Information</h3>
            <div class="detail-grid">
              <div class="detail-item">
                <label>Videoke Machine:</label>
                <span>{{ selectedBooking.machineName }}</span>
              </div>
              <div class="detail-item">
                <label>Start Date:</label>
                <span>{{ formatDate(selectedBooking.startDate) }}</span>
              </div>
              <div class="detail-item">
                <label>End Date:</label>
                <span>{{ formatDate(selectedBooking.endDate) }}</span>
              </div>
              <div class="detail-item">
                <label>Duration:</label>
                <span>{{ selectedBooking.totalDays }} day(s)</span>
              </div>
              <div class="detail-item">
                <label>Booking Status:</label>
                <span class="status-badge large" :class="selectedBooking.status">
                  {{ formatStatus(selectedBooking.status) }}
                </span>
              </div>
              <div class="detail-item">
                <label>Payment Status:</label>
                <span class="status-badge large" :class="isPaid(selectedBooking) ? 'paid' : 'unpaid'">
                  {{ isPaid(selectedBooking) ? 'Paid' : 'Unpaid' }}
                </span>
              </div>
              <div class="detail-item">
                <label>Rental Status:</label>
                <span class="status-badge large" :class="hasRentalStarted(selectedBooking) ? 'started' : 'not-started'">
                  {{ hasRentalStarted(selectedBooking) ? 'Started' : 'Not Started' }}
                </span>
              </div>
              <div v-if="selectedBooking.status === 'approved' && shouldAutoComplete(selectedBooking)" class="detail-item">
                <label>Auto Completion:</label>
                <span class="status-badge large auto-complete">
                  {{ formatTimeUntilCompletion(selectedBooking) }}
                </span>
              </div>
            </div>
          </div>

          <div class="detail-section">
            <h3>💰 Payment Information</h3>
            <div class="detail-grid">
              <div class="detail-item">
                <label>Payment Method:</label>
                <span>{{ formatPaymentMethod(selectedBooking.paymentMethod) }}</span>
              </div>
              <div class="detail-item">
                <label>Price per Day:</label>
                <span>₱{{ formatAmount(selectedBooking.pricePerDay || selectedBooking.machinePrice || 0) }}</span>
              </div>
              <div class="detail-item">
                <label>Delivery Fee:</label>
                <span>₱{{ formatAmount(selectedBooking.deliveryFee || 0) }}</span>
              </div>
              <div class="detail-item">
                <label>Admin Fee:</label>
                <span>₱{{ formatAmount(selectedBooking.adminFee || 0) }}</span>
              </div>
              <div class="detail-item">
                <label>Subtotal:</label>
                <span>₱{{ formatAmount(selectedBooking.subtotal || 0) }}</span>
              </div>
              <div class="detail-item total">
                <label>Total Amount:</label>
                <span class="total-amount">₱{{ formatAmount(getBookingAmount(selectedBooking)) }}</span>
              </div>
              <!-- Cancellation Fee Info -->
              <div v-if="selectedBooking.cancellationFee" class="detail-item">
                <label>Cancellation Fee:</label>
                <span class="cancellation-fee">-₱{{ formatAmount(selectedBooking.cancellationFee) }}</span>
              </div>
              <div v-if="selectedBooking.refundAmount" class="detail-item">
                <label>Refund Amount:</label>
                <span class="refund-amount">₱{{ formatAmount(selectedBooking.refundAmount) }}</span>
              </div>
            </div>
          </div>

          <div v-if="selectedBooking.suggestions" class="detail-section">
            <h3>💬 Special Requests</h3>
            <p class="suggestions">{{ selectedBooking.suggestions }}</p>
          </div>

          <!-- Timeline -->
          <div class="detail-section">
            <h3>📋 Booking Timeline</h3>
            <div class="timeline">
              <div class="timeline-item" :class="{ active: true }">
                <div class="timeline-dot"></div>
                <div class="timeline-content">
                  <strong>Booking Requested</strong>
                  <span>{{ formatTimestamp(selectedBooking.createdAt) }}</span>
                </div>
              </div>
              <div class="timeline-item" :class="{ active: selectedBooking.status !== 'pending' }">
                <div class="timeline-dot"></div>
                <div class="timeline-content">
                  <strong>Booking {{ selectedBooking.status === 'declined' ? 'Declined' : 'Approved' }}</strong>
                  <span v-if="selectedBooking.approvedAt">{{ formatTimestamp(selectedBooking.approvedAt) }}</span>
                  <span v-else-if="selectedBooking.declinedAt">{{ formatTimestamp(selectedBooking.declinedAt) }}</span>
                  <span v-else>Pending</span>
                </div>
              </div>
              <div class="timeline-item" :class="{ active: isPaid(selectedBooking) }">
                <div class="timeline-dot"></div>
                <div class="timeline-content">
                  <strong>Payment</strong>
                  <span v-if="selectedBooking.paidAt">{{ formatTimestamp(selectedBooking.paidAt) }}</span>
                  <span v-else>Pending</span>
                </div>
              </div>
              <div class="timeline-item" :class="{ active: hasRentalStarted(selectedBooking) }">
                <div class="timeline-dot"></div>
                <div class="timeline-content">
                  <strong>Rental Started</strong>
                  <span v-if="hasRentalStarted(selectedBooking)">{{ formatDate(selectedBooking.startDate) }}</span>
                  <span v-else>Pending</span>
                </div>
              </div>
              <div class="timeline-item" :class="{ active: selectedBooking.status === 'completed' }">
                <div class="timeline-dot"></div>
                <div class="timeline-content">
                  <strong>Completed</strong>
                  <span v-if="selectedBooking.completedAt">{{ formatTimestamp(selectedBooking.completedAt) }}</span>
                  <span v-else-if="shouldAutoComplete(selectedBooking)">Auto completes {{ formatTimeUntilCompletion(selectedBooking) }}</span>
                  <span v-else>Pending</span>
                </div>
              </div>
              <!-- Cancellation/Decline Timeline Item -->
              <div class="timeline-item" :class="{ active: selectedBooking.status === 'cancelled' || selectedBooking.status === 'declined' }">
                <div class="timeline-dot cancelled"></div>
                <div class="timeline-content">
                  <strong>Booking {{ selectedBooking.status === 'declined' ? 'Declined' : 'Cancelled' }}</strong>
                  <span v-if="selectedBooking.cancelledAt">{{ formatTimestamp(selectedBooking.cancelledAt) }}</span>
                  <span v-else-if="selectedBooking.declinedAt">{{ formatTimestamp(selectedBooking.declinedAt) }}</span>
                  <span v-else>{{ selectedBooking.status }}</span>
                </div>
              </div>
              <!-- Refund Timeline Item -->
              <div class="timeline-item" :class="{ active: selectedBooking.refundStatus === 'completed' }">
                <div class="timeline-dot refunded"></div>
                <div class="timeline-content">
                  <strong>Refund Processed</strong>
                  <span v-if="selectedBooking.refundedAt">{{ formatTimestamp(selectedBooking.refundedAt) }}</span>
                  <span v-else>Pending</span>
                </div>
              </div>
            </div>
          </div>
        </div>

        <div class="modal-actions" v-if="selectedBooking">
          <!-- Cancel Button in Modal -->
          <button 
            v-if="canCancelBooking(selectedBooking)" 
            class="action-btn cancel" 
            @click="handleCancelBooking(selectedBooking)"
            :disabled="updatingBooking === selectedBooking.id"
          >
            <i v-if="updatingBooking === selectedBooking.id" class="fas fa-spinner fa-spin"></i>
            {{ updatingBooking === selectedBooking.id ? 'Cancelling...' : 'Cancel Booking' }}
          </button>

          <!-- Refund Button in Modal -->
          <button 
            v-if="canProcessRefund(selectedBooking)" 
            class="action-btn refund" 
            @click="processRefund(selectedBooking)"
            :disabled="updatingBooking === selectedBooking.id"
          >
            <i v-if="updatingBooking === selectedBooking.id" class="fas fa-spinner fa-spin"></i>
            <i v-else class="fas fa-money-bill-wave"></i>
            {{ updatingBooking === selectedBooking.id ? 'Processing Refund...' : 'Process Refund' }}
          </button>
          <button class="cancel-btn" @click="closeBookingDetails">Close</button>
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
  doc, 
  updateDoc, 
  query, 
  where, 
  orderBy, 
  onSnapshot,
  addDoc,
  serverTimestamp,
  getDoc,
  setDoc,
  increment
} from "firebase/firestore";
import { getAuth, onAuthStateChanged, signOut } from "firebase/auth";

export default {
  name: "OwnerBookings",
  data() {
    return {
      activePage: "Bookings",
      loading: true,
      currentFilter: "pending",
      showBookingDetails: false,
      selectedBooking: null,
      updatingBooking: null,
      loadError: null,
      searchQuery: "",
      dateFilter: "",
      showNotification: false,
      notificationMessage: "",
      notificationType: "success",
      notificationIcon: "",
      viewedBookings: new Set(),
      
      navButtons: [
        { name: "Dashboard", label: "Dashboard", route: "/owner-dashboard" },
        { name: "Bookings", label: "Bookings", route: "/owner-bookings" },
        { name: "Videoke Machine", label: "Videoke Machine", route: "/owner-videoke" },
        { name: "Payments", label: "Payments", route: "/owner-payments" },
        { name: "Analytics", label: "Analytics", route: "/owner-analytics" },
        { name: "Shop Info", label: "Shop Info", route: "/owner-shop-info" },
      ],
      statusFilters: [
        { value: "all", label: "All Bookings" },
        { value: "pending", label: "Pending" },
        { value: "approved", label: "Approved" },
        { value: "completed", label: "Completed" },
        { value: "declined", label: "Declined" },
        { value: "cancelled", label: "Cancelled" }
      ],
      bookings: [],
      currentUser: null,
      unsubscribeBookings: null,
      autoCompleteInterval: null
    };
  },
  computed: {
    filteredBookings() {
      let filtered = this.bookings;
      if (this.currentFilter !== "all") {
        filtered = filtered.filter(booking => booking.status === this.currentFilter);
      }
      if (this.searchQuery) {
        const query = this.searchQuery.toLowerCase();
        filtered = filtered.filter(booking => 
          booking.fullName?.toLowerCase().includes(query) ||
          booking.machineName?.toLowerCase().includes(query) ||
          booking.phone?.includes(query)
        );
      }
      if (this.dateFilter) {
        filtered = filtered.filter(booking => 
          booking.startDate === this.dateFilter
        );
      }
      return filtered;
    },

    sortedBookings() {
      return [...this.filteredBookings].sort((a, b) => {
        const getTimestamp = (booking) => {
          if (booking.createdAt?.toDate) {
            return booking.createdAt.toDate().getTime();
          }
          if (booking.createdAt?.seconds) {
            return new Date(booking.createdAt.seconds * 1000).getTime();
          }
          if (booking.createdAt) {
            return new Date(booking.createdAt).getTime();
          }
          return new Date(booking.startDate || 0).getTime();
        };
        const timeA = getTimestamp(a);
        const timeB = getTimestamp(b);
        return timeB - timeA;
      });
    },

    compactStats() {
      return [
        { label: 'Pending', value: this.getStatusCount('pending') },
        { label: 'Approved', value: this.getStatusCount('approved') },
        { label: 'Completed', value: this.getStatusCount('completed') },
        { label: 'Declined', value: this.getStatusCount('declined') },
        { label: 'Cancelled', value: this.getStatusCount('cancelled') }
      ];
    }
  },
  methods: {
    // ✅ AUTO-REJECT SYSTEM
    async checkRealTimeAvailability(booking) {
      try {
        console.log("🔍 Checking availability for:", booking.machineName);
        
        const today = new Date();
        const bookingStart = new Date(booking.startDate);
        
        // Calculate hours until start (not days)
        const timeUntilStartMs = bookingStart - today;
        const hoursUntilStart = timeUntilStartMs / (1000 * 60 * 60);
        
        console.log("⏰ Time until start:", {
          today: today.toString(),
          bookingStart: bookingStart.toString(), 
          hoursUntilStart: hoursUntilStart,
          isWithin24Hours: hoursUntilStart < 24
        });
        
        // 🚨 CHECK 1: If start date is within 24 hours from NOW
        if (hoursUntilStart < 24) {
          console.log("❌ Cannot approve - Start date is within 24 hours");
          this.showNotificationMessage(
            `❌ Cannot approve - Start date is within 24 hours. ` +
            `Booking starts: ${this.formatDate(booking.startDate)} (${Math.ceil(hoursUntilStart)} hours from now). ` +
            `Please ask customer to book for dates at least 1 day in advance.`, 
            'error'
          );
          return false;
        }
        
        // 🚨 CHECK 2: Check for conflicting approved bookings
        const availabilityQuery = query(
          collection(db, "bookings"),
          where("machineID", "==", booking.machineID),
          where("status", "in", ["approved", "completed"])
        );
        
        const querySnapshot = await getDocs(availabilityQuery);
        const conflictingBookings = [];
        
        querySnapshot.forEach((doc) => {
          const existingBooking = doc.data();
          
          // Skip the current booking being checked
          if (doc.id === booking.id) return;
          
          // Check for date conflicts
          const existingStart = new Date(existingBooking.startDate);
          const existingEnd = new Date(existingBooking.endDate);
          const newStart = new Date(booking.startDate);
          const newEnd = new Date(booking.endDate);
          
          // Check if dates overlap
          if (
            (newStart >= existingStart && newStart <= existingEnd) ||
            (newEnd >= existingStart && newEnd <= existingEnd) ||
            (newStart <= existingStart && newEnd >= existingEnd)
          ) {
            conflictingBookings.push({
              id: doc.id,
              ...existingBooking
            });
          }
        });
        
        console.log("📊 Availability check result:", {
          machine: booking.machineName,
          requestedDates: `${booking.startDate} to ${booking.endDate}`,
          conflictsFound: conflictingBookings.length,
          conflicts: conflictingBookings
        });
        
        if (conflictingBookings.length > 0) {
          this.showNotificationMessage(
            "❌ Cannot approve - Date conflict with existing approved booking", 
            'error'
          );
          return false;
        }
        
        return true;
        
      } catch (error) {
        console.error("❌ Error checking availability:", error);
        this.showNotificationMessage("Error checking availability. Please try again.", 'error');
        return false;
      }
    },

    async rejectConflictingBookings(approvedBooking) {
      try {
        console.log("🔄 Checking for conflicting bookings to auto-reject...");
        
        // Find all pending bookings for the same machine and overlapping dates
        const conflictQuery = query(
          collection(db, "bookings"),
          where("machineID", "==", approvedBooking.machineID),
          where("status", "==", "pending")
        );
        
        const querySnapshot = await getDocs(conflictQuery);
        const autoRejectPromises = [];
        
        querySnapshot.forEach((doc) => {
          const pendingBooking = doc.data();
          
          // Skip the approved booking itself
          if (doc.id === approvedBooking.id) return;
          
          // Check for date conflicts
          const pendingStart = new Date(pendingBooking.startDate);
          const pendingEnd = new Date(pendingBooking.endDate);
          const approvedStart = new Date(approvedBooking.startDate);
          const approvedEnd = new Date(approvedBooking.endDate);
          
          // Check if dates overlap
          const hasConflict = (
            (pendingStart >= approvedStart && pendingStart <= approvedEnd) ||
            (pendingEnd >= approvedStart && pendingEnd <= approvedEnd) ||
            (pendingStart <= approvedStart && pendingEnd >= approvedEnd)
          );
          
          if (hasConflict) {
            console.log(`⏳ Auto-rejecting conflicting booking: ${pendingBooking.fullName}`);
            
            const rejectPromise = updateDoc(doc(db, "bookings", doc.id), {
              status: "declined",
              declineReason: "Auto-declined due to date conflict with another approved booking",
              declinedAt: new Date(),
              autoDeclined: true
            }).then(() => {
              // Send notification to user
              return this.sendUserNotification(
                pendingBooking.userUID, 
                "booking_declined", 
                pendingBooking, 
                { reason: "Auto-declined due to date conflict with another approved booking" }
              );
            });
            
            autoRejectPromises.push(rejectPromise);
          }
        });
        
        if (autoRejectPromises.length > 0) {
          await Promise.all(autoRejectPromises);
          console.log(`✅ Auto-rejected ${autoRejectPromises.length} conflicting bookings`);
          this.showNotificationMessage(
            `Auto-rejected ${autoRejectPromises.length} conflicting bookings`,
            'info'
          );
        } else {
          console.log("✅ No conflicting bookings found to auto-reject");
        }
        
      } catch (error) {
        console.error("❌ Error auto-rejecting conflicting bookings:", error);
      }
    },

    // ✅ GET BOOKING AMOUNT - FIXED FOR YOUR FIRESTORE STRUCTURE
    getBookingAmount(booking) {
      // Use finalAmount if available, otherwise calculate from components
      if (booking.finalAmount !== undefined && booking.finalAmount !== null) {
        return booking.finalAmount;
      }
      
      if (booking.totalPrice !== undefined && booking.totalPrice !== null) {
        return booking.totalPrice;
      }
      
      if (booking.netAmount !== undefined && booking.netAmount !== null) {
        return booking.netAmount;
      }
      
      // Calculate from components
      const subtotal = booking.subtotal || 0;
      const deliveryFee = booking.deliveryFee || 0;
      const adminFee = booking.adminFee || 0;
      
      return subtotal + deliveryFee + adminFee;
    },

    // ✅ CHECK IF BOOKING ELIGIBLE FOR REVENUE
    isEligibleForRevenue(booking) {
      // Include approved, completed, and paid pending bookings
      const eligibleStatuses = ['approved', 'completed'];
      return eligibleStatuses.includes(booking.status) || this.isPaid(booking);
    },

    // ✅ CHECK IF PAID (SAME LOGIC SA BOOKINGS)
    isPaid(booking) {
      return booking.paymentStatus === 'paid' || booking.isPaid === true || booking.paidAt;
    },


    // ✅ FORMAT AMOUNT PROPERLY
    formatAmount(amount) {
      if (!amount && amount !== 0) return '0';
      
      const numAmount = typeof amount === 'string' ? parseFloat(amount) : amount;
      
      if (isNaN(numAmount)) return '0';
      
      return numAmount.toLocaleString('en-PH', {
        minimumFractionDigits: 2,
        maximumFractionDigits: 2
      });
    },

    // ✅ CHECK IF RENTAL HAS STARTED
    hasRentalStarted(booking) {
      if (!booking.startDate) return false;
      const today = new Date();
      const startDate = new Date(booking.startDate);
      return today >= startDate;
    },

    // ✅ CHECK IF BOOKING SHOULD AUTO COMPLETE
    shouldAutoComplete(booking) {
      if (booking.status !== 'approved') return false;
      
      const today = new Date();
      const endDate = new Date(booking.endDate);
      return today > endDate;
    },

    // ✅ FORMAT TIME UNTIL COMPLETION
    formatTimeUntilCompletion(booking) {
      if (!booking.endDate) return 'N/A';
      
      const today = new Date();
      const endDate = new Date(booking.endDate);
      
      if (today > endDate) {
        return 'Today';
      }
      
      const diffTime = endDate - today;
      const diffDays = Math.ceil(diffTime / (1000 * 60 * 60 * 24));
      
      if (diffDays === 1) {
        return '1 day';
      } else if (diffDays > 1) {
        return `${diffDays} days`;
      } else {
        const diffHours = Math.ceil(diffTime / (1000 * 60 * 60));
        return `${diffHours} hours`;
      }
    },

    // ✅ AUTO COMPLETE BOOKINGS
    async checkAndAutoCompleteBookings() {
      const today = new Date();
      
      for (const booking of this.bookings) {
        if (booking.status === 'approved' && this.shouldAutoComplete(booking) && !booking.autoCompleted) {
          try {
            console.log(`🔄 Auto-completing booking: ${booking.id}`);
            
            const bookingRef = doc(db, "bookings", booking.id);
            await updateDoc(bookingRef, {
              status: "completed",
              completedAt: new Date(),
              autoCompleted: true
            });
            
            await this.sendUserNotification(booking.userUID, "booking_completed", booking);
            
            // Update local state
            const index = this.bookings.findIndex(b => b.id === booking.id);
            if (index !== -1) {
              this.bookings[index].status = 'completed';
              this.bookings[index].completedAt = new Date();
              this.bookings[index].autoCompleted = true;
            }
            
            console.log(`✅ Auto-completed booking: ${booking.id}`);
          } catch (error) {
            console.error(`❌ Error auto-completing booking ${booking.id}:`, error);
          }
        }
      }
    },

    // ✅ UPDATED CANCEL BOOKING VALIDATION
    canCancelBooking(booking) {
      // Only pending or approved bookings can be cancelled
      if (!['pending', 'approved'].includes(booking.status)) return false;
      
      // Check if rental has already started
      if (this.hasRentalStarted(booking)) {
        return false; // Cannot cancel if rental has started
      }
      
      const today = new Date();
      const startDate = new Date(booking.startDate);
      return today < startDate;
    },

    // ✅ UPDATED REFUND VALIDATION - SPECIFIC FOR PAYPAL
// ✅ UPDATED REFUND VALIDATION - SPECIFIC FOR PAYPAL
canProcessRefund(booking) {
  // 1. Dapat cancelled or declined ang booking
  if (!['cancelled', 'declined'].includes(booking.status)) return false;
  
  // 2. Kung may refund status na, wag na ulit
  if (booking.refundStatus && booking.refundStatus !== 'pending') return false;
  
  // 3. DAPAT PAYPAL PAYMENT METHOD at NA-MARK AS PAID at MAY REFUND AMOUNT
  if (booking.paymentMethod !== 'paypal' || !this.isPaid(booking) || !booking.refundAmount || booking.refundAmount <= 0) {
    return false;
  }
  
  return true;
},

// ✅ GET PAYMENT STATUS TEXT
getPaymentStatusText(booking) {
  if (booking.status === 'cancelled' || booking.status === 'declined') {
    if (booking.paymentMethod === 'cod') {
      return 'Cancelled (COD)';
    } else if (!this.isPaid(booking)) {
      return 'Cancelled (Unpaid)';
    } else {
      return `Cancelled (Refund: ₱${this.formatAmount(booking.refundAmount || 0)})`;
    }
  }
  return this.formatStatus(booking.status);
},

    // ✅ GET REASON WHY REFUND IS NOT APPLICABLE
    getRefundNotApplicableReason(booking) {
      if (booking.paymentMethod === 'cod') {
        return "COD payment - no refund applicable";
      }
      if (!this.isPaid(booking)) {
        return "Payment not yet received - no refund needed";
      }
      if (booking.refundStatus) {
        return "Refund already processed";
      }
      return "Refund not applicable";
    },

    // ✅ FIXED CANCELLATION FEE CALCULATION FOR PAYPAL
    calculateCancellationFee(booking) {
      console.log("💰 Calculating cancellation fee for:", {
        paymentMethod: booking.paymentMethod,
        cancelledBy: booking.cancelledBy,
        status: booking.status,
        createdAt: booking.createdAt
      });

      // ❌ WALANG CANCELLATION FEE KUNG HINDI PAYPAL
      if (booking.paymentMethod === 'cod') {
        console.log("❌ COD payment - no cancellation fee applicable");
        return 0;
      }

      // ✅ FULL REFUND KUNG OWNER ANG NAG-CANCEL/DECLINE
      if (booking.cancelledBy === 'owner' || booking.status === 'declined') {
        console.log("✅ Full refund - Cancelled by owner or declined");
        return 0;
      }

      // ✅ USER CANCELLATION - CHECK 24 HOURS RULE
      if (booking.cancelledBy === 'user') {
        try {
          const now = new Date();
          let bookingDate;

          // Get booking creation date properly
          if (booking.createdAt?.toDate) {
            bookingDate = booking.createdAt.toDate();
          } else if (booking.createdAt?.seconds) {
            bookingDate = new Date(booking.createdAt.seconds * 1000);
          } else if (booking.createdAt) {
            bookingDate = new Date(booking.createdAt);
          } else {
            console.log("⚠️ No createdAt found, using current date");
            bookingDate = now;
          }

          const hoursDiff = (now - bookingDate) / (1000 * 60 * 60);
          console.log("⏰ Cancellation time check:", {
            bookingDate: bookingDate.toString(),
            now: now.toString(),
            hoursDiff: hoursDiff
          });

          // ✅ 20% CANCELLATION FEE AFTER 24 HOURS
          if (hoursDiff > 24) {
            const totalAmount = this.getBookingAmount(booking);
            const cancellationFee = Math.round(totalAmount * 0.2);
            console.log("💰 Applying 20% cancellation fee:", {
              totalAmount: totalAmount,
              cancellationFee: cancellationFee,
              hoursAfterBooking: hoursDiff
            });
            return cancellationFee;
          } else {
            console.log("✅ No cancellation fee - Within 24 hours");
            return 0;
          }
        } catch (error) {
          console.error("❌ Error calculating cancellation fee:", error);
          return 0;
        }
      }

      console.log("❓ No cancellation fee - Default case");
      return 0;
    },

    // ✅ CALCULATE REFUND AMOUNT
    calculateRefundAmount(booking) {
      const totalAmount = this.getBookingAmount(booking);
      const cancellationFee = booking.cancellationFee || this.calculateCancellationFee(booking) || 0;
      return Math.max(0, totalAmount - cancellationFee);
    },

    // ✅ FIXED PAYPAL REFUND SYSTEM
    async processRefund(booking) {
      try {
        // Check if refund is applicable
        if (!this.canProcessRefund(booking)) {
          if (booking.paymentMethod === 'cod') {
            this.showNotificationMessage(
              "ℹ️ COD payment - no refund applicable", 
              'info'
            );
            return;
          }
          if (!this.isPaid(booking)) {
            this.showNotificationMessage(
              "ℹ️ No refund needed - Payment not yet received", 
              'info'
            );
            return;
          }
          this.showNotificationMessage("Refund not applicable for this booking", 'error');
          return;
        }

        const totalAmount = this.getBookingAmount(booking);
        
        // ✅ RECALCULATE CANCELLATION FEE TO ENSURE ACCURACY
        let cancellationFee = 0;
        let refundAmount = totalAmount;

        // Apply cancellation fee rules
        if (booking.status === 'cancelled' && booking.cancelledBy === 'user') {
          cancellationFee = this.calculateCancellationFee(booking);
          refundAmount = totalAmount - cancellationFee;
        }
        // For owner-declined or owner-cancelled: FULL REFUND
        else if (booking.status === 'declined' || 
                (booking.status === 'cancelled' && booking.cancelledBy === 'owner')) {
          cancellationFee = 0;
          refundAmount = totalAmount;
        }
       console.log("💰 Final Refund Calculation:", {
          status: booking.status,
          cancelledBy: booking.cancelledBy,
          totalAmount: totalAmount,
          cancellationFee: cancellationFee,
          refundAmount: refundAmount,
          paymentMethod: booking.paymentMethod
        });

        if (confirm(`Process refund of ₱${this.formatAmount(refundAmount)} to ${booking.fullName}?${cancellationFee > 0 ? `\nCancellation fee: ₱${this.formatAmount(cancellationFee)}` : '\nFull refund (no cancellation fee)'}\n\nThis amount will be deducted from your total revenue.`)) {
          this.updatingBooking = booking.id;
          
          // 1. Update booking with refund status and fees
          const bookingRef = doc(db, "bookings", booking.id);
          await updateDoc(bookingRef, {
            refundStatus: "completed",
            refundedAt: new Date(),
            refundAmount: refundAmount,
            cancellationFee: cancellationFee,
            processedBy: this.currentUser.uid
          });

          // 2. Add to user's wallet
          await this.addToUserWallet(booking.userUID, refundAmount, booking);

          // 3. Create refund transaction record
          await this.createRefundTransaction(booking, refundAmount, cancellationFee);

          // 4. ✅ DEDUCT FROM REVENUE - IMPORTANT!
          await this.deductFromRevenue(booking, refundAmount, cancellationFee, totalAmount);

          // 5. Update local state
          const index = this.bookings.findIndex(b => b.id === booking.id);
          if (index !== -1) {
            this.bookings[index].refundStatus = 'completed';
            this.bookings[index].refundedAt = new Date();
            this.bookings[index].refundAmount = refundAmount;
            this.bookings[index].cancellationFee = cancellationFee;
          }

          // 6. Send notification to user
          await this.sendUserNotification(
            booking.userUID, 
            "refund_processed", 
            booking, 
            { refundAmount, cancellationFee }
          );

          this.showNotificationMessage(
            `✅ Refund of ₱${this.formatAmount(refundAmount)} processed for ${booking.fullName}${cancellationFee > 0 ? ` (₱${this.formatAmount(cancellationFee)} cancellation fee retained)` : ' (Full refund)'}\nAmount deducted from your revenue.`,
            'success'
          );
          this.updatingBooking = null;
        }
      } catch (error) {
        console.error("❌ Error processing refund:", error);
        this.showNotificationMessage("Error processing refund. Please try again.", 'error');
        this.updatingBooking = null;
      }
    },

    // ✅ UPDATE REVENUE - ONLY KEEP CANCELLATION FEE
    async updateRevenue(booking, cancellationFee, totalAmount) {
      try {
        const revenueRef = doc(db, "revenue", booking.ownerUID);
        const revenueSnap = await getDoc(revenueRef);

        if (revenueSnap.exists()) {
          const currentData = revenueSnap.data();
          
          // Calculate the amount to deduct (total amount minus cancellation fee)
          const amountToDeduct = totalAmount - cancellationFee;
          
          await updateDoc(revenueRef, {
            totalRevenue: increment(-amountToDeduct),
            cancelledRevenue: increment(totalAmount),
            netRevenue: increment(-amountToDeduct), // Only cancellation fee remains
            updatedAt: new Date()
          });

          console.log(`💰 Revenue updated: Deducted ₱${amountToDeduct}, kept ₱${cancellationFee} as cancellation fee`);
        }
      } catch (error) {
        console.error("❌ Error updating revenue:", error);
        throw error;
      }
    },

    // ✅ REMOVE FROM REVENUE COMPLETELY (FOR FULL REFUNDS)
    async removeFromRevenue(booking) {
      try {
        const revenueRef = doc(db, "revenue", booking.ownerUID);
        const revenueSnap = await getDoc(revenueRef);

        if (revenueSnap.exists()) {
          const totalAmount = this.getBookingAmount(booking);
          
          await updateDoc(revenueRef, {
            totalRevenue: increment(-totalAmount),
            cancelledRevenue: increment(totalAmount),
            netRevenue: increment(-totalAmount),
            updatedAt: new Date()
          });

          console.log(`💰 Removed ₱${totalAmount} from revenue (full refund)`);
        }
      } catch (error) {
        console.error("❌ Error removing from revenue:", error);
        throw error;
      }
    },

    // ✅ UPDATED REFUND TRANSACTION WITH CANCELLATION FEE INFO
    async createRefundTransaction(booking, refundAmount, cancellationFee) {
      try {
        await addDoc(collection(db, "transactions"), {
          userId: booking.userUID,
          type: "refund",
          amount: refundAmount,
          bookingId: booking.id,
          description: `Refund for ${booking.status} booking: ${booking.machineName}${cancellationFee > 0 ? ` (₱${cancellationFee} cancellation fee applied)` : ' (Full refund)'}`,
          status: "completed",
          createdAt: new Date(),
          processedBy: this.currentUser.uid,
          userEmail: booking.email,
          userName: booking.fullName,
          cancellationFee: cancellationFee,
          originalAmount: this.getBookingAmount(booking),
          paymentMethod: booking.paymentMethod || 'cash',
          refundType: booking.status === 'cancelled' && booking.cancelledBy === 'user' ? 'partial' : 'full',
          revenueImpact: -refundAmount // Track revenue impact
        });
      } catch (error) {
        console.error("❌ Error creating refund transaction:", error);
        throw error;
      }
    },

    async addToUserWallet(userId, amount, booking) {
      try {
        const walletRef = doc(db, "wallets", userId);
        const walletSnap = await getDoc(walletRef);

        if (!walletSnap.exists()) {
          // Create new wallet
          await setDoc(walletRef, {
            userId: userId,
            balance: amount,
            totalEarned: amount,
            totalSpent: 0,
            createdAt: new Date(),
            updatedAt: new Date()
          });
        } else {
          // Update existing wallet
          const currentData = walletSnap.data();
          await updateDoc(walletRef, {
            balance: increment(amount),
            totalEarned: increment(amount),
            updatedAt: new Date()
          });
        }

        console.log(`💰 Added ₱${amount} to wallet of user ${userId}`);
      } catch (error) {
        console.error("❌ Error adding to wallet:", error);
        throw error;
      }
    },

        async deductFromRevenue(booking, refundAmount, cancellationFee, totalAmount) {
      try {
        const revenueRef = doc(db, "revenue", booking.ownerUID);
        const revenueSnap = await getDoc(revenueRef);

        if (revenueSnap.exists()) {
          const currentData = revenueSnap.data();
          
          console.log("💰 Before Revenue Deduction:", {
            currentTotalRevenue: currentData.totalRevenue,
            currentNetRevenue: currentData.netRevenue,
            refundAmount: refundAmount,
            cancellationFee: cancellationFee,
            totalAmount: totalAmount
          });

          // Calculate deductions
          const amountToDeductFromTotal = totalAmount;
          const amountToDeductFromNet = refundAmount; // Only refund amount affects net revenue
          
          await updateDoc(revenueRef, {
            totalRevenue: increment(-amountToDeductFromTotal),
            cancelledRevenue: increment(totalAmount),
            netRevenue: increment(-amountToDeductFromNet), // Only deduct refund amount from net
            updatedAt: new Date()
          });

          console.log(`💰 Revenue updated:`, {
            deductedFromTotal: amountToDeductFromTotal,
            deductedFromNet: amountToDeductFromNet,
            cancellationFeeRetained: cancellationFee
          });

        } else {
          console.log("⚠️ No revenue record found for owner:", booking.ownerUID);
        }
      } catch (error) {
        console.error("❌ Error deducting from revenue:", error);
        throw error;
      }
    },

// ✅ FIXED CANCEL BOOKING METHOD
async handleCancelBooking(booking) {
  try {
    // Check if can still cancel
    if (!this.canCancelBooking(booking)) {
      if (this.hasRentalStarted(booking)) {
        this.showNotificationMessage("Cannot cancel - rental has already started", 'error');
      } else {
        this.showNotificationMessage("Cannot cancel this booking", 'error');
      }
      return;
    }

    const reason = prompt("Please provide a reason for cancelling this booking:");
    if (reason !== null) {
      this.updatingBooking = booking.id;
      
      // ✅ PROPERLY CALCULATE REFUND AMOUNT BASED ON PAYMENT STATUS
      const totalAmount = this.getBookingAmount(booking);
      let refundAmount = 0;
      let cancellationFee = 0;
      
      // Determine cancellation fee and refund amount
      if (this.isPaid(booking)) {
        // If paid, calculate cancellation fee and refund amount
        cancellationFee = this.calculateCancellationFee(booking);
        refundAmount = Math.max(0, totalAmount - cancellationFee);
      } else {
        // If not paid, no refund needed
        refundAmount = 0;
        cancellationFee = 0;
      }
      
      console.log("📊 Cancellation Details:", {
        paymentMethod: booking.paymentMethod,
        isPaid: this.isPaid(booking),
        totalAmount: totalAmount,
        cancellationFee: cancellationFee,
        refundAmount: refundAmount,
        cancelledBy: 'owner'
      });

      const bookingRef = doc(db, "bookings", booking.id);
      const updateData = {
        status: "cancelled",
        cancelReason: reason,
        cancelledAt: new Date(),
        cancelledBy: 'owner', // Set explicitly as owner cancellation
        cancellationFee: cancellationFee,
        refundAmount: refundAmount
      };
      
      // Only set refundStatus if there's an actual refund to process
      if (this.isPaid(booking) && booking.paymentMethod === 'paypal' && refundAmount > 0) {
        updateData.refundStatus = 'pending';
      } else if (!this.isPaid(booking) || booking.paymentMethod === 'cod') {
        updateData.refundStatus = null; // No refund needed for unpaid or COD
      }
      
      await updateDoc(bookingRef, updateData);
      
      // ✅ SEND PROPER NOTIFICATION
      await this.sendUserNotification(booking.userUID, "booking_cancelled_by_owner", booking, { 
        reason,
        refundAmount: refundAmount,
        cancellationFee: cancellationFee,
        totalAmount: totalAmount
      });
      
      // Update local state
      const index = this.bookings.findIndex(b => b.id === booking.id);
      if (index !== -1) {
        this.bookings[index].status = 'cancelled';
        this.bookings[index].cancelReason = reason;
        this.bookings[index].cancelledAt = new Date();
        this.bookings[index].cancelledBy = 'owner';
        this.bookings[index].cancellationFee = cancellationFee;
        this.bookings[index].refundAmount = refundAmount;
        
        // Update refund status in local state
        if (this.isPaid(booking) && booking.paymentMethod === 'paypal' && refundAmount > 0) {
          this.bookings[index].refundStatus = 'pending';
        } else {
          this.bookings[index].refundStatus = null;
        }
      }
      
      // Show appropriate message
      let message = '';
      if (booking.paymentMethod === 'cod') {
        message = `❌ Booking cancelled for ${booking.fullName} (COD - No refund applicable)`;
      } else if (!this.isPaid(booking)) {
        message = `❌ Booking cancelled for ${booking.fullName} (Unpaid - No refund needed)`;
      } else if (cancellationFee > 0) {
        message = `❌ Booking cancelled for ${booking.fullName} (₱${this.formatAmount(cancellationFee)} cancellation fee applied, ₱${this.formatAmount(refundAmount)} to refund)`;
      } else {
        message = `❌ Booking cancelled for ${booking.fullName} (Full refund of ₱${this.formatAmount(refundAmount)})`;
      }
      
      this.showNotificationMessage(message, 'success');
      this.updatingBooking = null;
      
      if (this.showBookingDetails) {
        this.closeBookingDetails();
      }
    }
  } catch (error) {
    console.error("❌ Error cancelling booking:", error);
    this.showNotificationMessage("Error cancelling booking. Please try again.", 'error');
    this.updatingBooking = null;
  }
},

    // ✅ NOTIFICATION SYSTEM METHODS
    async sendUserNotification(userId, type, booking, additionalData = {}) {
      try {
        const notificationTemplates = {
          booking_confirmed: {
            title: "✅ Booking Confirmed!",
            message: `Your booking for ${booking.machineName} has been confirmed by the owner. Rental starts on ${this.formatDate(booking.startDate)}.`
          },
          booking_declined: {
            title: "❌ Booking Declined",
            message: `Your booking for ${booking.machineName} was declined${additionalData.reason ? `: ${additionalData.reason}` : '.'}`
          },
          booking_completed: {
            title: "🎉 Rental Completed",
            message: `Your rental for ${booking.machineName} has been completed successfully. Thank you for using KareBook!`
          },
          marked_as_paid: {
            title: "💰 Payment Confirmed",
            message: `Your payment for ${booking.machineName} has been confirmed. Thank you!`
          },
          delivery_started: {
            title: "🚚 Rental Started",
            message: `Your rental period for ${booking.machineName} starts today! Enjoy your videoke session.`
          },
          booking_cancelled_by_owner: {
            title: "📝 Booking Cancelled by Owner",
            message: `Your booking for ${booking.machineName} has been cancelled by the owner${additionalData.reason ? `: ${additionalData.reason}` : '.'}`
          },
          booking_cancelled_by_user: {
            title: "📝 Booking Cancelled by You",
            message: `Your booking for ${booking.machineName} has been cancelled. ${additionalData.cancellationFee > 0 ? `Cancellation fee: ₱${additionalData.cancellationFee}. Refund amount: ₱${additionalData.refundAmount}` : 'Full refund will be processed.'}`
          },
          refund_processed: {
            title: "💸 PayPal Refund Processed",
            message: `Your refund of ₱${additionalData.refundAmount} for ${booking.machineName} has been processed${additionalData.cancellationFee > 0 ? ` (₱${additionalData.cancellationFee} cancellation fee applied)` : ' (Full refund)'} and added to your wallet.`
          }
        };

        const template = notificationTemplates[type];
        if (!template) return;

        await addDoc(collection(db, "notifications"), {
          userId: userId,
          type: type,
          title: template.title,
          message: template.message,
          bookingId: booking.id,
          bookingData: {
            machineName: booking.machineName,
            startDate: booking.startDate,
            endDate: booking.endDate,
            totalPrice: this.getBookingAmount(booking)
          },
          isRead: false,
          createdAt: serverTimestamp(),
          ownerId: this.currentUser.uid
        });

        console.log(`📢 Notification sent: ${type} to user ${userId}`);
      } catch (error) {
        console.error("❌ Error sending notification:", error);
      }
    },

    // ✅ CHECK AND SEND AUTOMATED NOTIFICATIONS
    async checkAutomatedNotifications() {
      const today = new Date().toISOString().split('T')[0];
      
      for (const booking of this.bookings) {
        if (booking.status === 'approved' && 
            booking.startDate === today && 
            !booking.deliveryNotificationSent) {
          
          await this.sendUserNotification(booking.userUID, "delivery_started", booking);
          
          const bookingRef = doc(db, "bookings", booking.id);
          await updateDoc(bookingRef, {
            deliveryNotificationSent: true,
            deliveryNotifiedAt: new Date()
          });
        }
      }
    },

    // ✅ EXISTING METHODS
    navigate(route, name) {
      this.activePage = name;
      this.$router.push(route);
    },
    
    logout() {
      const auth = getAuth();
      signOut(auth).then(() => {
        localStorage.removeItem("isLoggedIn");
        localStorage.removeItem("userRole");
        window.location.href = "/";
      });
    },

    getStatusCount(status) {
      if (status === 'all') return this.bookings.length;
      return this.bookings.filter(booking => booking.status === status).length;
    },

    hasNewBookings(status) {
      if (status === 'all' || status === 'pending') return false;
      return this.bookings.some(booking => 
        booking.status === status && !this.viewedBookings.has(booking.id)
      );
    },

    setCurrentFilter(status) {
      this.currentFilter = status;
      this.bookings
        .filter(booking => booking.status === status)
        .forEach(booking => this.viewedBookings.add(booking.id));
    },

    isBookingActive(booking) {
      if (booking.status !== 'approved') return false;
      const today = new Date();
      const startDate = new Date(booking.startDate);
      const endDate = new Date(booking.endDate);
      return today >= startDate && today <= endDate;
    },

    isBookingCompleted(booking) {
      if (booking.status === 'completed') return true;
      if (booking.status === 'approved') {
        const today = new Date();
        const endDate = new Date(booking.endDate);
        return today > endDate;
      }
      return false;
    },

    formatRefundStatus(status) {
      const statusMap = {
        'pending': 'Pending',
        'processing': 'Processing',
        'completed': 'Completed',
        'failed': 'Failed'
      };
      return statusMap[status] || status || 'Not Processed';
    },

    getRefundStatusIcon(status) {
      const icons = {
        'pending': 'fas fa-clock',
        'processing': 'fas fa-sync-alt',
        'completed': 'fas fa-check-circle',
        'failed': 'fas fa-times-circle'
      };
      return icons[status] || 'fas fa-question-circle';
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

    clearDateFilter() {
      this.dateFilter = '';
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

    async loadBookings() {
      try {
        if (!this.currentUser) return;

        console.log("🟡 Loading bookings for owner:", this.currentUser.uid);
        this.loading = true;
        this.loadError = null;
        
        try {
          const q = query(
            collection(db, "bookings"),
            where("ownerUID", "==", this.currentUser.uid)
          );
          
          const querySnapshot = await getDocs(q);
          
          this.bookings = querySnapshot.docs.map(doc => ({
            id: doc.id,
            ...doc.data()
          }));
          
          console.log("✅ Bookings loaded:", this.bookings.length);
          await this.checkAutomatedNotifications();
          await this.checkAndAutoCompleteBookings(); // Check for auto-completion on load
          this.loading = false;
          
        } catch (error) {
          console.error("❌ Error loading bookings:", error);
          this.loadError = error.message;
          this.loading = false;
        }

      } catch (error) {
        console.error("❌ Error in loadBookings:", error);
        this.loadError = error.message;
        this.loading = false;
      }
    },

    formatDate(dateString) {
      if (!dateString) return "N/A";
      try {
        const date = new Date(dateString);
        return date.toLocaleDateString('en-US', {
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
          month: 'long',
          day: 'numeric',
          hour: '2-digit',
          minute: '2-digit'
        });
      } catch (error) {
        return "Invalid Date";
      }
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
      return methods[method] || method || 'N/A';
    },

    formatStatus(status) {
      const statusMap = {
        'pending': 'Pending',
        'approved': 'Approved',
        'completed': 'Completed',
        'declined': 'Declined',
        'cancelled': 'Cancelled'
      };
      return statusMap[status] || status || 'Unknown';
    },

    // ✅ BOOKING ACTIONS - UPDATED WITH AUTO-REJECT
    async handleApprove(booking) {
      try {
        // 🔥 CHECK REAL-TIME AVAILABILITY BAGO MAG-APPROVE
        const isAvailable = await this.checkRealTimeAvailability(booking);
        if (!isAvailable) {
          return;
        }

        if (confirm(`Approve booking for ${booking.fullName}?\n\nMachine: ${booking.machineName}\nDates: ${this.formatDate(booking.startDate)} to ${this.formatDate(booking.endDate)}`)) {
          this.updatingBooking = booking.id;
          
          const bookingRef = doc(db, "bookings", booking.id);
          await updateDoc(bookingRef, {
            status: "approved",
            approvedAt: new Date()
          });
          
          // 🔥 AUTO-REJECT CONFLICTING BOOKINGS
          await this.rejectConflictingBookings({
            ...booking,
            status: "approved"
          });
          
          await this.sendUserNotification(booking.userUID, "booking_confirmed", booking);
          
          const index = this.bookings.findIndex(b => b.id === booking.id);
          if (index !== -1) {
            this.bookings[index].status = 'approved';
            this.bookings[index].approvedAt = new Date();
          }
          
          this.showNotificationMessage(`✅ Booking approved for ${booking.fullName}`, 'success');
          this.updatingBooking = null;
        }
      } catch (error) {
        console.error("❌ Error approving booking:", error);
        this.showNotificationMessage("Error approving booking. Please try again.", 'error');
        this.updatingBooking = null;
      }
    },

// ✅ FIXED DECLINE METHOD WITH REFUND SUPPORT
async handleDecline(booking) {
  try {
    const reason = prompt("Please provide a reason for declining:");
    if (reason !== null) {
      this.updatingBooking = booking.id;
      
      // ✅ CALCULATE REFUND AMOUNT FOR DECLINED BOOKINGS
      const totalAmount = this.getBookingAmount(booking);
      let refundAmount = 0;
      
      // For declined bookings, always full refund if paid
      if (this.isPaid(booking) && booking.paymentMethod === 'paypal') {
        refundAmount = totalAmount; // Full refund for owner declines
      }
      
      console.log("📊 Decline Details:", {
        paymentMethod: booking.paymentMethod,
        isPaid: this.isPaid(booking),
        totalAmount: totalAmount,
        refundAmount: refundAmount
      });

      const bookingRef = doc(db, "bookings", booking.id);
      const updateData = {
        status: "declined",
        declineReason: reason,
        declinedAt: new Date(),
        refundAmount: refundAmount,
        cancellationFee: 0 // No cancellation fee for owner declines
      };
      
      // Set refund status for PayPal payments
      if (this.isPaid(booking) && booking.paymentMethod === 'paypal') {
        updateData.refundStatus = 'pending';
      }
      
      await updateDoc(bookingRef, updateData);
      
      await this.sendUserNotification(booking.userUID, "booking_declined", booking, { 
        reason,
        refundAmount: refundAmount
      });
      
      const index = this.bookings.findIndex(b => b.id === booking.id);
      if (index !== -1) {
        this.bookings[index].status = 'declined';
        this.bookings[index].declineReason = reason;
        this.bookings[index].declinedAt = new Date();
        this.bookings[index].refundAmount = refundAmount;
        this.bookings[index].cancellationFee = 0;
        
        if (this.isPaid(booking) && booking.paymentMethod === 'paypal') {
          this.bookings[index].refundStatus = 'pending';
        }
      }
      
      // Show appropriate message
      let message = '';
      if (booking.paymentMethod === 'cod') {
        message = `❌ Booking declined for ${booking.fullName} (COD - No refund applicable)`;
      } else if (!this.isPaid(booking)) {
        message = `❌ Booking declined for ${booking.fullName} (Unpaid - No refund needed)`;
      } else {
        message = `❌ Booking declined for ${booking.fullName} (Full refund of ₱${this.formatAmount(refundAmount)} will be processed)`;
      }
      
      this.showNotificationMessage(message, 'success');
      this.updatingBooking = null;
    }
  } catch (error) {
    console.error("❌ Error declining booking:", error);
    this.showNotificationMessage("Error declining booking. Please try again.", 'error');
    this.updatingBooking = null;
  }
},

    async handleComplete(booking) {
      try {
        if (confirm(`Mark booking for ${booking.fullName} as completed?`)) {
          this.updatingBooking = booking.id;
          
          const bookingRef = doc(db, "bookings", booking.id);
          await updateDoc(bookingRef, {
            status: "completed",
            completedAt: new Date(),
            manuallyCompleted: true
          });
          
          await this.sendUserNotification(booking.userUID, "booking_completed", booking);
          
          const index = this.bookings.findIndex(b => b.id === booking.id);
          if (index !== -1) {
            this.bookings[index].status = 'completed';
            this.bookings[index].completedAt = new Date();
            this.bookings[index].manuallyCompleted = true;
          }
          
          this.showNotificationMessage(`✅ Booking marked as completed for ${booking.fullName}`, 'success');
          this.updatingBooking = null;
        }
      } catch (error) {
        console.error("❌ Error completing booking:", error);
        this.showNotificationMessage("Error completing booking. Please try again.", 'error');
        this.updatingBooking = null;
      }
    },

 
    async handleMarkAsPaid(booking) {
      try {
        if (confirm(`Mark booking for ${booking.fullName} as paid?\n\nThis will add ₱${this.formatAmount(this.getBookingAmount(booking))} to your revenue.`)) {
          this.updatingBooking = booking.id;
          
          const bookingRef = doc(db, "bookings", booking.id);
          await updateDoc(bookingRef, {
            paymentStatus: "paid",
            paidAt: new Date(),
            isPaid: true
          });
          
          // ✅ ADD TO REVENUE WHEN MARKED AS PAID
          await this.addToRevenue(booking);

          await this.sendUserNotification(booking.userUID, "marked_as_paid", booking);
          
          const index = this.bookings.findIndex(b => b.id === booking.id);
          if (index !== -1) {
            this.bookings[index].paymentStatus = 'paid';
            this.bookings[index].paidAt = new Date();
            this.bookings[index].isPaid = true;
          }
          
          this.showNotificationMessage(`✅ Booking marked as paid for ${booking.fullName}. Amount added to revenue.`, 'success');
          this.updatingBooking = null;
        }
      } catch (error) {
        console.error("❌ Error marking as paid:", error);
        this.showNotificationMessage("Error marking booking as paid. Please try again.", 'error');
        this.updatingBooking = null;
      }
    },

    viewBookingDetails(booking) {
      this.selectedBooking = booking;
      this.showBookingDetails = true;
      this.viewedBookings.add(booking.id);
    },

    closeBookingDetails() {
      this.showBookingDetails = false;
      this.selectedBooking = null;
    }
  },

      async addToRevenue(booking) {
      try {
        const revenueRef = doc(db, "revenue", booking.ownerUID);
        const revenueSnap = await getDoc(revenueRef);

        const totalAmount = this.getBookingAmount(booking);

        if (!revenueSnap.exists()) {
          // Create new revenue record
          await setDoc(revenueRef, {
            ownerUID: booking.ownerUID,
            totalRevenue: totalAmount,
            netRevenue: totalAmount,
            completedRevenue: 0,
            cancelledRevenue: 0,
            pendingRevenue: 0,
            createdAt: new Date(),
            updatedAt: new Date()
          });
        } else {
          // Update existing revenue
          await updateDoc(revenueRef, {
            totalRevenue: increment(totalAmount),
            netRevenue: increment(totalAmount),
            updatedAt: new Date()
          });
        }

        console.log(`💰 Added ₱${totalAmount} to revenue for booking: ${booking.id}`);
      } catch (error) {
        console.error("❌ Error adding to revenue:", error);
        throw error;
      }
    },

  async mounted() {
    const auth = getAuth();
    
    onAuthStateChanged(auth, async (user) => {
      if (user) {
        this.currentUser = user;
        await this.loadBookings();
        
        const q = query(
          collection(db, "bookings"),
          where("ownerUID", "==", user.uid)
        );
        
        this.unsubscribeBookings = onSnapshot(q, (snapshot) => {
          this.bookings = snapshot.docs.map(doc => ({
            id: doc.id,
            ...doc.data()
          }));
          this.checkAutomatedNotifications();
          this.checkAndAutoCompleteBookings(); // Check for auto-completion on data changes
        });

        // Set up interval to check for auto-completion every minute
        this.autoCompleteInterval = setInterval(() => {
          this.checkAndAutoCompleteBookings();
        }, 60000); // Check every minute
        
      } else {
        window.location.href = "/";
      }
    });
  },

  beforeUnmount() {
    if (this.unsubscribeBookings) {
      this.unsubscribeBookings();
    }
    if (this.autoCompleteInterval) {
      clearInterval(this.autoCompleteInterval);
    }
  }
};
</script>

<style scoped>
/* ===== PAGE BASE ===== */
.owner-bookings {
  background: linear-gradient(135deg, rgba(248, 246, 255, 0.95) 0%, rgba(240, 237, 255, 0.9) 100%);
  min-height: 100vh;
  font-family: 'Inter', sans-serif;
  color: #2d3748;
  display: flex;
  flex-direction: column;
  position: relative;
}

.owner-bookings::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: 
    radial-gradient(circle at 20% 80%, rgba(168, 85, 247, 0.1) 0%, transparent 50%),
    radial-gradient(circle at 80% 20%, rgba(139, 92, 246, 0.1) 0%, transparent 50%);
  z-index: -1;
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

/* ===== NOTIFICATION ===== */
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

/* ===== MAIN ===== */
.main {
  flex: 1;
  width: 100%;
  max-width: 1800px;
  margin: 120px auto 80px;
  padding: 0 2rem;
}

.content-header {
  margin-bottom: 2rem;
}

.page-title {
  font-size: 2rem;
  font-weight: 800;
  color: #624d8f;
  margin-bottom: 0.5rem;
  font-family: "Montserrat", sans-serif;
}

.page-subtitle {
  color: #8f6ca3;
  font-size: 1.1rem;
  margin-bottom: 2rem;
  font-weight: 500;
}

/* ===== SEARCH AND FILTER ===== */
.search-filter-container {
  display: flex;
  gap: 1rem;
  margin-bottom: 1.5rem;
  flex-wrap: wrap;
}

.search-box {
  position: relative;
  flex: 1;
  min-width: 250px;
}

.search-box i {
  position: absolute;
  left: 12px;
  top: 50%;
  transform: translateY(-50%);
  color: #8f6ca3;
}

.search-input {
  width: 100%;
  padding: 12px 12px 12px 40px;
  border: 2px solid rgba(98, 77, 143, 0.2);
  border-radius: 10px;
  font-size: 1rem;
  background: rgba(255, 255, 255, 0.9);
  transition: all 0.3s ease;
}

.search-input:focus {
  outline: none;
  border-color: #624d8f;
  background: white;
  box-shadow: 0 0 0 3px rgba(98, 77, 143, 0.1);
}

.date-filter {
  position: relative;
  display: flex;
  align-items: center;
}

.date-input {
  padding: 12px;
  border: 2px solid rgba(98, 77, 143, 0.2);
  border-radius: 10px;
  font-size: 1rem;
  background: rgba(255, 255, 255, 0.9);
  min-width: 150px;
}

.clear-date {
  position: absolute;
  right: 8px;
  background: none;
  border: none;
  color: #8f6ca3;
  cursor: pointer;
  font-size: 1.2rem;
  padding: 0;
  width: 20px;
  height: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
}

/* ===== FILTER TABS ===== */
.filter-tabs {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 1.5rem;
  flex-wrap: wrap;
}

.filter-tab {
  background: rgba(255, 255, 255, 0.8);
  border: 2px solid rgba(98, 77, 143, 0.2);
  padding: 0.6rem 1.2rem;
  border-radius: 10px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  position: relative;
  font-family: "Poppins", sans-serif;
  color: #624d8f;
}

.filter-tab.active {
  background: #624d8f;
  color: white;
  border-color: #624d8f;
}

.filter-tab:hover:not(.active) {
  background: rgba(98, 77, 143, 0.1);
  border-color: rgba(98, 77, 143, 0.4);
}

/* RED BADGE WITH NUMBER - PENDING ONLY */
.count-badge {
  background: #ef4444;
  color: white;
  border-radius: 50%;
  width: 20px;
  height: 20px;
  font-size: 0.7rem;
  display: flex;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: -5px;
  right: -5px;
  font-weight: bold;
}

/* RED DOT INDICATOR - FOR OTHER STATUSES */
.new-indicator {
  position: absolute;
  top: -2px;
  right: -2px;
  width: 8px;
  height: 8px;
  background: #ef4444;
  border-radius: 50%;
  border: 2px solid white;
}

/* ===== COMPACT STATS ===== */
.compact-stats {
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  gap: 1rem;
  margin-bottom: 2rem;
}

.stat-item {
  background: rgba(255, 255, 255, 0.9);
  backdrop-filter: blur(10px);
  padding: 1rem;
  border-radius: 12px;
  text-align: center;
  border: 1px solid rgba(255, 255, 255, 0.5);
  box-shadow: 0 4px 15px rgba(98, 77, 143, 0.1);
  transition: all 0.3s ease;
}

.stat-item:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(98, 77, 143, 0.15);
}

.stat-value {
  font-size: 1.8rem;
  font-weight: 800;
  color: #624d8f;
  font-family: "Montserrat", sans-serif;
  margin-bottom: 0.3rem;
}

.stat-label {
  font-size: 0.9rem;
  color: #8f6ca3;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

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

/* ===== BOOKINGS CONTAINER ===== */
.bookings-container {
  background: rgba(255, 255, 255, 0.9);
  backdrop-filter: blur(10px);
  border-radius: 16px;
  box-shadow: 0 8px 25px rgba(98, 77, 143, 0.1);
  padding: 2rem;
  overflow: hidden;
  min-height: 400px;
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

/* PayPal Refund Specific Styling */
.paypal-refund-info {
  background: #f0f9ff;
  border: 1px solid #3b82f6;
  border-radius: 8px;
  padding: 1rem;
  margin-bottom: 1rem;
}

.paypal-refund-info p {
  margin: 0.25rem 0;
  color: #1e40af;
}

.refund-badge.paypal {
  background: #f0f9ff;
  color: #1e40af;
  border: 1px solid #3b82f6;
}

/* ===== BOOKINGS TABLE ===== */
.bookings-table {
  display: flex;
  flex-direction: column;
  gap: 0.8rem;
}

/* GRID ALIGNMENT */
.table-header,
.table-row {
  display: grid;
  grid-template-columns: 1.2fr 1.2fr 1fr 0.8fr 0.8fr 1fr 1.2fr;
  align-items: center;
  column-gap: 8rem;
}

/* HEADER STYLE */
.table-header {
  background: rgba(98, 77, 143, 0.1);
  color: #624d8f;
  font-weight: 700;
  font-size: 0.85rem;
  padding: 1rem 1.5rem;
  border-radius: 10px;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.table-row {
  background: rgba(255, 255, 255, 0.8);
  padding: 1rem 1.5rem;
  border: 1px solid rgba(98, 77, 143, 0.1);
  border-radius: 12px;
  transition: all 0.25s ease;
}

.table-row:hover {
  background: rgba(255, 255, 255, 0.95);
  border-color: rgba(98, 77, 143, 0.3);
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(98, 77, 143, 0.1);
}

/* TEXT ALIGNMENT */
.table-header span,
.table-row span {
  display: flex;
  align-items: center;
}

.action-header {
  justify-content: center;
}

/* CUSTOMER INFO */
.customer-info {
  flex-direction: column;
  align-items: flex-start;
  gap: 2px;
}

.customer-info small {
  font-size: 0.75rem;
  color: #8f6ca3;
}

.cancellation-info {
  color: #ef4444 !important;
  font-weight: 500;
}

.cancel-reason {
  color: #991b1b;
  font-style: italic;
}

.machine-info {
  font-weight: 600;
  color: #624d8f;
}

.date-info {
  flex-direction: column;
  align-items: flex-start;
  gap: 2px;
}

.date-badge {
  background: #10b981;
  color: white;
  padding: 2px 6px;
  border-radius: 8px;
  font-size: 0.7rem;
  margin-top: 4px;
}

.date-badge.started {
  background: #3b82f6;
}

.date-badge.completed {
  background: #8b5cf6;
}

/* AMOUNT STYLE */
.amount {
  font-weight: 700;
  color: #624d8f;
  font-size: 1rem;
}

/* STATUS BADGES */
.status-badge {
  width: 100px;
  padding: 8px 12px;
  border-radius: 20px;
  font-size: 0.75rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  text-align: center;
  margin: 0 auto;
  margin-left: -10px;
}

.status-badge.pending {
  background: #fef3c7;
  color: #92400e;
  border: 1px solid #f59e0b;
}

.status-badge.approved {
  background: #d1fae5;
  color: #065f46;
  border: 1px solid #10b981;
}

.status-badge.completed {
  background: #dbeafe;
  color: #1e40af;
  border: 1px solid #3b82f6;
}

.status-badge.declined {
  background: #fee2e2;
  color: #991b1b;
  border: 1px solid #ef4444;
}

.status-badge.cancelled {
  background: #f3f4f6;
  color: #6b7280;
  border: 1px solid #9ca3af;
}

.status-badge.paid {
  background: #d1fae5;
  color: #065f46;
}

.status-badge.unpaid {
  background: #fef3c7;
  color: #92400e;
}

.status-badge.large {
  padding: 8px 16px;
  font-size: 0.9rem;
  width: auto;
}

.status-badge.started {
  background: #dbeafe;
  color: #1e40af;
  border: 1px solid #3b82f6;
}

.status-badge.not-started {
  background: #f3f4f6;
  color: #6b7280;
  border: 1px solid #9ca3af;
}

.status-badge.auto-complete {
  background: #fef3c7;
  color: #92400e;
  border: 1px solid #f59e0b;
}

/* ACTIONS */
.table-actions {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 0.5rem;
  flex-wrap: wrap;
}

.action-btn {
  border: none;
  border-radius: 8px;
  padding: 8px 12px;
  font-size: 0.75rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s;
  min-width: auto;
  display: flex;
  align-items: center;
  gap: 4px;
  white-space: nowrap;
  margin-left: -10px;
  margin-right: 10px;
}

.action-btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
  transform: none !important;
}

/* COMPLETE BUTTON */
.action-btn.complete {
  background: #3b82f6;
  color: #fff;
}
.action-btn.complete:hover:not(:disabled) {
  background: #2563eb;
  transform: translateY(-1px);
}

/* CANCEL BUTTON */
.action-btn.cancel {
  background: #ef4444;
  color: #fff;
}
.action-btn.cancel:hover:not(:disabled) {
  background: #dc2626;
  transform: translateY(-1px);
}

/* VIEW BUTTON - WITH TEXT */
.action-btn.view {
  background: #8f6ca3;
  color: #fff;
  padding: 8px 12px;
}
.action-btn.view:hover:not(:disabled) {
  background: #7d5ba1;
  transform: translateY(-1px);
}

.action-btn.mark-paid {
  background: #10b981;
  color: #fff;
}

.action-btn.mark-paid:hover:not(:disabled) {
  background: #059669;
  transform: translateY(-1px);
}

.action-btn.approve {
  background: #10b981;
  color: #fff;
}
.action-btn.approve:hover:not(:disabled) {
  background: #059669;
  transform: translateY(-1px);
}

.action-btn.decline {
  background: #ef4444;
  color: #fff;
}
.action-btn.decline:hover:not(:disabled) {
  background: #dc2626;
  transform: translateY(-1px);
}

.action-btn.refund {
  background: #10b981;
  color: #fff;
}

.action-btn.refund:hover:not(:disabled) {
  background: #059669;
  transform: translateY(-1px);
}

/* ===== BOOKING DETAILS MODAL ===== */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.6);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 2000;
  backdrop-filter: blur(4px);
}

.booking-details-modal {
  background: #ffffff;
  width: 100%;
  max-width: 600px;
  max-height: 90vh;
  overflow-y: auto;
  padding: 2rem;
  border-radius: 16px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.25);
  position: relative;
  animation: popIn 0.25s ease;
}

@keyframes popIn {
  0% {
    transform: scale(0.9);
    opacity: 0;
  }
  100% {
    transform: scale(1);
    opacity: 1;
  }
}

.close-btn {
  position: absolute;
  top: 12px;
  right: 12px;
  background: none;
  border: none;
  font-size: 1.5rem;
  color: #555;
  cursor: pointer;
  transition: 0.2s;
}

.close-btn:hover {
  color: #a855f7;
}

.modal-header {
  margin-bottom: 1.5rem;
  text-align: center;
}

.modal-header h2 {
  font-size: 1.5rem;
  font-weight: 700;
  color: #111;
  margin: 0 0 0.5rem 0;
}

.modal-subtitle {
  color: #666;
  font-size: 0.95rem;
  margin: 0;
}

/* Cancellation Alert */
.cancellation-alert {
  background: #fef2f2;
  border: 1px solid #fecaca;
  border-radius: 8px;
  padding: 1rem;
  margin-bottom: 1.5rem;
  display: flex;
  align-items: flex-start;
  gap: 0.75rem;
}

.cancellation-alert i {
  color: #ef4444;
  font-size: 1.2rem;
  margin-top: 0.1rem;
}

.cancellation-alert strong {
  color: #991b1b;
  display: block;
  margin-bottom: 0.25rem;
}

.cancellation-alert p {
  margin: 0.25rem 0;
  color: #991b1b;
}

.cancel-reason-text {
  background: #fef2f2;
  padding: 0.5rem;
  border-radius: 4px;
  border-left: 3px solid #ef4444;
}

.refund-info {
  margin-top: 0.5rem;
  padding-top: 0.5rem;
  border-top: 1px solid #fecaca;
}

.refund-info p {
  margin: 0.25rem 0;
  font-size: 0.9rem;
}

/* Auto Complete Alert */
.auto-complete-alert {
  background: #fef3c7;
  border: 1px solid #f59e0b;
  border-radius: 8px;
  padding: 1rem;
  margin-bottom: 1.5rem;
  display: flex;
  align-items: flex-start;
  gap: 0.75rem;
}

.auto-complete-alert i {
  color: #f59e0b;
  font-size: 1.2rem;
  margin-top: 0.1rem;
}

.auto-complete-alert strong {
  color: #92400e;
  display: block;
  margin-bottom: 0.25rem;
}

.auto-complete-alert p {
  margin: 0.25rem 0;
  color: #92400e;
}

/* Booking Details */
.booking-details {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.detail-section {
  border-bottom: 1px solid #e5e7eb;
  padding-bottom: 1.5rem;
}

.detail-section:last-of-type {
  border-bottom: none;
}

.detail-section h3 {
  font-size: 1.1rem;
  font-weight: 600;
  color: #333;
  margin-bottom: 1rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.payment-method {
  display: flex;
  align-items: center;
  gap: 0.3rem;
  font-size: 0.75rem;
  color: #6b7280;
  margin-top: 2px;
}

.paid-badge {
  color: #10b981;
  font-weight: 600;
}

.unpaid-badge {
  color: #ef4444;
  font-weight: 600;
}

.cod-no-refund-info {
  background: #f3f4f6;
  border: 1px solid #9ca3af;
  border-radius: 8px;
  padding: 1rem;
  margin-bottom: 1rem;
}

.cod-no-refund-info p {
  margin: 0.25rem 0;
  color: #6b7280;
}

.detail-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
}

.detail-item {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.detail-item label {
  font-weight: 600;
  color: #6b7280;
  font-size: 0.9rem;
}

.detail-item.total {
  grid-column: 1 / -1;
  border-top: 1px solid #e5e7eb;
  padding-top: 0.8rem;
  margin-top: 0.8rem;
}

.total-amount {
  font-size: 1.2rem;
  font-weight: 700;
  color: #111827;
}

.cancellation-fee {
  color: #ef4444;
  font-weight: 600;
}

.refund-amount {
  color: #10b981;
  font-weight: 600;
}

.suggestions {
  background: #f9fafb;
  padding: 1rem;
  border-radius: 8px;
  border-left: 4px solid #a855f7;
  margin: 0;
}

.modal-actions {
  display: flex;
  justify-content: flex-end;
  gap: 1rem;
  margin-top: 2rem;
  padding-top: 1.5rem;
  border-top: 1px solid #e5e7eb;
}

.cancel-btn {
  background: #e5e7eb;
  color: #333;
  border: none;
  padding: 0.8rem 1.5rem;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: 0.3s;
}

.cancel-btn:hover {
  background: #d1d5db;
}

/* Timeline Styles */
.timeline {
  position: relative;
  padding-left: 20px;
}

.timeline::before {
  content: '';
  position: absolute;
  left: 7px;
  top: 0;
  bottom: 0;
  width: 2px;
  background: #e5e7eb;
}

.timeline-item {
  position: relative;
  margin-bottom: 1rem;
}

.timeline-dot {
  position: absolute;
  left: -20px;
  top: 5px;
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: #d1d5db;
  border: 2px solid white;
}

.timeline-dot.cancelled {
  background: #ef4444;
}

.timeline-dot.refunded {
  background: #10b981;
}

.timeline-item.active .timeline-dot {
  background: #10b981;
}

.timeline-content {
  margin-left: 0;
}

.timeline-content strong {
  display: block;
  font-weight: 600;
  color: #374151;
}

.timeline-content span {
  font-size: 0.875rem;
  color: #6b7280;
}

.refund-status {
  display: flex;
  align-items: center;
  gap: 0.3rem;
  font-size: 0.7rem;
  margin-top: 2px;
  padding: 2px 6px;
  border-radius: 4px;
  width: fit-content;
}

.refund-status.pending {
  background: #fef3c7;
  color: #92400e;
  border: 1px solid #f59e0b;
}

.refund-status.processing {
  background: #dbeafe;
  color: #1e40af;
  border: 1px solid #3b82f6;
}

.refund-status.completed {
  background: #d1fae5;
  color: #065f46;
  border: 1px solid #10b981;
}

.refund-status.failed {
  background: #fee2e2;
  color: #991b1b;
  border: 1px solid #ef4444;
}

/* Refund Badge */
.refund-badge {
  display: inline-flex;
  align-items: center;
  gap: 0.3rem;
  padding: 4px 8px;
  border-radius: 12px;
  font-size: 0.7rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.3px;
}

.refund-badge.pending {
  background: #fef3c7;
  color: #92400e;
}

.refund-badge.processing {
  background: #dbeafe;
  color: #1e40af;
}

.refund-badge.completed {
  background: #d1fae5;
  color: #065f46;
}

.refund-badge.failed {
  background: #fee2e2;
  color: #991b1b;
}

.refund-badge.large {
  padding: 6px 12px;
  font-size: 0.8rem;
}

/* Refund Info in Modal */
.refund-info {
  margin-top: 0.5rem;
  padding-top: 0.5rem;
  border-top: 1px solid #fecaca;
}

.refund-info p {
  margin: 0.25rem 0;
  font-size: 0.9rem;
}

.refund-status-info {
  margin-top: 0.5rem;
  padding: 0.5rem;
  background: #f8fafc;
  border-radius: 6px;
  border-left: 3px solid #10b981;
}

/* Auto Complete Indicator */
.auto-complete-indicator {
  padding: 4px 8px;
  background: #fef3c7;
  border-radius: 6px;
  border: 1px solid #f59e0b;
}

.auto-complete-indicator small {
  color: #92400e;
  font-size: 0.7rem;
  display: flex;
  align-items: center;
  gap: 4px;
}

/* No Cancel Message */
.no-cancel-message {
  padding: 4px 8px;
  background: #fef3c7;
  border-radius: 6px;
  border: 1px solid #f59e0b;
}

.no-cancel-message small {
  color: #92400e;
  font-size: 0.7rem;
  display: flex;
  align-items: center;
  gap: 4px;
}

/* No Refund Message */
.no-refund-message {
  padding: 4px 8px;
  background: #f3f4f6;
  border-radius: 6px;
  border: 1px solid #9ca3af;
}

.no-refund-message small {
  color: #6b7280;
  font-size: 0.7rem;
  display: flex;
  align-items: center;
  gap: 4px;
}

/* 🔥 AUTO-DECLINED STYLING */
.auto-declined-info {
  color: #f59e0b;
  font-size: 0.7rem;
  font-weight: 600;
  background: #fef3c7;
  padding: 2px 6px;
  border-radius: 4px;
  margin-top: 2px;
  display: inline-block;
}

.request-time {
  color: #6b7280;
  font-size: 0.7rem;
  margin-top: 2px;
}

/* Responsive Design */
@media (max-width: 1024px) {
  .table-header,
  .table-row {
    grid-template-columns: 1.2fr 1.2fr 1fr 0.8fr 0.8fr 1fr 1.2fr;
    column-gap: 0.8rem;
    padding: 1rem;
  }
}

@media (max-width: 768px) {
  .main {
    margin: 110px auto 80px;
    padding: 0 1rem;
  }

  .refund-badge {
    font-size: 0.65rem;
    padding: 3px 6px;
  }
  
  .refund-status {
    font-size: 0.65rem;
  }
  
  .action-btn.refund {
    font-size: 0.7rem;
    padding: 4px 8px;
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
  
  .bookings-container {
    padding: 1.5rem;
  }
  
  .bookings-table {
    gap: 0.6rem;
  }
  
  .table-header,
  .table-row {
    grid-template-columns: 1fr 1fr;
    gap: 0.5rem;
    padding: 0.8rem;
  }
  
  .table-header span:nth-child(n+4),
  .table-row span:nth-child(n+4) {
    display: none;
  }
  
  .table-header .action-header,
  .table-row .table-actions {
    grid-column: 1 / -1;
    justify-content: center;
    margin-top: 0.5rem;
  }
  
  .table-header .action-header {
    display: flex !important;
  }
  
  .action-btn {
    min-width: 80px;
    font-size: 0.7rem;
    padding: 4px 8px;
  }

  .compact-stats {
    grid-template-columns: repeat(2, 1fr);
  }

  .search-filter-container {
    flex-direction: column;
  }

  .search-box {
    min-width: auto;
  }

  .action-btn.view span {
    display: none;
  }
  .action-btn.view {
    padding: 8px;
    min-width: 36px;
    justify-content: center;
  }
}

@media (max-width: 480px) {
  .content-header {
    text-align: center;
  }
  
  .page-title {
    font-size: 1.8rem;
  }
  
  .page-subtitle {
    font-size: 1rem;
  }
  
  .table-header,
  .table-row {
    padding: 0.6rem;
  }
  
  .table-actions {
    flex-direction: row;
    gap: 0.3rem;
  }
  
  .action-btn {
    width: auto;
    min-width: auto;
    font-size: 0.65rem;
    padding: 3px 6px;
  }

  .booking-details-modal {
    padding: 1rem;
    margin: 1rem;
  }

  .modal-actions {
    flex-direction: column;
  }

  .compact-stats {
    grid-template-columns: 1fr;
  }

  .filter-tabs {
    justify-content: center;
  }

  .notification {
    right: 1rem;
    left: 1rem;
    max-width: none;
  }
}
</style>