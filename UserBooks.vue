<template>
  <div class="bookings-page">
    <!-- ===== HEADER ===== -->
    <header class="header">
      <nav class="nav">
        <div class="logo">
          <img src="/images/karebook-logo.png" alt="KareBook Logo" class="logo-img" />
          <span class="logo-text">KareBook</span>
        </div>

          <button class="burger-menu" @click="toggleMobileMenu">
      <span></span>
      <span></span>
      <span></span>
    </button>

    <!-- Navigation Links -->
    <div class="nav-links" :class="{ 'mobile-open': showMobileMenu }">
      <button
        v-for="btn in navButtons"
        :key="btn.name"
        class="nav-btn"
        :class="{ active: activePage === btn.name }"
        @click="navigate(btn.route, btn.name)"
      >
        {{ btn.label }}
        <!-- Notification Badges -->
        <span 
          v-if="btn.name === 'My Bookings' && unreadBookingsCount > 0" 
          class="notification-badge"
        >
          {{ unreadBookingsCount }}
        </span>
        <span 
          v-if="btn.name === 'Payments' && unreadPaymentsCount > 0" 
          class="notification-badge"
        >
          {{ unreadPaymentsCount }}
        </span>
      </button>
        </div>
      </nav>
    </header>

    <!-- ===== NOTIFICATION TOAST ===== -->
    <div v-if="showNotification" class="notification-toast" :class="notificationType">
      <div class="notification-content">
        <i :class="notificationIcon"></i>
        <span>{{ notificationMessage }}</span>
      </div>
      <button class="close-notification" @click="hideNotification">×</button>
    </div>

    <!-- ===== MAIN CONTENT ===== -->
    <main class="main">
      <div class="content-header">
        <h1 class="page-title">My Bookings</h1>
        <p class="page-subtitle">Manage your active and past bookings</p>
        
        <!-- Notification Bell -->
        <div class="notification-header">
          <button class="notification-bell" @click="toggleNotifications">
            <i class="fas fa-bell"></i>
            <span v-if="unreadNotificationsCount > 0" class="notification-badge">
              {{ unreadNotificationsCount }}
            </span>
          </button>
        </div>
      </div>

      <!-- Notifications Dropdown -->
      <div v-if="showNotificationsDropdown" class="notifications-dropdown">
        <div class="notifications-header">
          <h3>Notifications</h3>
          <button class="mark-all-read" @click="markAllAsRead" v-if="unreadNotificationsCount > 0">
            Mark all as read
          </button>
        </div>
        <div class="notifications-list">
          <div v-if="notifications.length === 0" class="no-notifications">
            <p>No notifications</p>
          </div>
          <div 
            v-else
            v-for="notification in sortedNotifications" 
            :key="notification.id"
            class="notification-item"
            :class="{ unread: !notification.isRead }"
            @click="handleNotificationClick(notification)"
          >
            <div class="notification-icon">
              <i :class="getNotificationIcon(notification.type)"></i>
            </div>
            <div class="notification-content">
              <h4>{{ notification.title }}</h4>
              <p>{{ notification.message }}</p>
              <small>{{ formatTimeAgo(notification.createdAt) }}</small>
            </div>
            <button 
              v-if="!notification.isRead" 
              class="mark-read-btn"
              @click.stop="markAsRead(notification)"
            >
              <i class="fas fa-check"></i>
            </button>
          </div>
        </div>
      </div>

      <!-- Loading State -->
      <div v-if="loading" class="loading-container">
        <p>Loading bookings...</p>
      </div>

      <!-- Error State -->
      <div v-else-if="error" class="error-container">
        <p>Error loading bookings: {{ error }}</p>
        <button @click="fetchBookings" class="retry-btn">Retry</button>
      </div>

      <!-- Bookings List -->
      <div v-else class="bookings-container">
        <div class="bookings-list">
          <div
            class="booking-card"
            v-for="booking in sortedBookings"
            :key="booking.id"
            @click="showBookingDetails(booking)"
          >
            <div class="booking-left">
              <h3 class="booking-title">{{ booking.machineName }}</h3>
              <p class="booking-details">
                <i class="fas fa-calendar-alt"></i> {{ formatDate(booking.startDate) }} - {{ formatDate(booking.endDate) }}
              </p>
              <p class="booking-address">
                <i class="fas fa-map-marker-alt"></i> {{ booking.address }}
              </p>
              <p class="booking-customer">
                <i class="fas fa-user"></i> {{ booking.fullName }}
              </p>
              
              <!-- Shop Name Display -->
              <p class="booking-shop" v-if="booking.shopName">
                <i class="fas fa-store"></i> {{ booking.shopName }}
              </p>
              
              <!-- New Booking Indicator -->
              <div v-if="isNewBooking(booking.id)" class="new-booking-indicator">
                <span class="new-badge">NEW</span>
                <span>Booking updated</span>
              </div>
              
              <!-- Cancel Booking Button -->
              <div v-if="canCancelBooking(booking)" class="cancel-booking-section">
                <p class="cancel-note">{{ getCancellationTimeInfo(booking) }}</p>
              </div>
              
              <!-- Cannot Cancel Message -->
              <div v-else-if="booking.status === 'approved' && !canCancelBooking(booking)" class="cannot-cancel-message">
                <p><i class="fas fa-info-circle"></i> Cannot cancel - rental has started</p>
              </div>
              
              <!-- Feedback Status -->
              <div v-if="booking.status === 'completed'" class="feedback-status">
                <span v-if="hasGivenFeedback(booking.id)" class="feedback-given">
                  ✅ Feedback Submitted
                </span>
                <button 
                  v-else 
                  class="give-feedback-btn"
                  @click.stop="openFeedbackModal(booking)"
                >
                  💬 Give Feedback
                </button>
              </div>
            </div>
            <div class="booking-right">
              <span :class="'status ' + booking.status">{{ formatStatus(booking.status) }}</span>
              <span :class="'payment-status ' + (booking.paymentStatus || 'pending')">
                {{ formatPaymentStatus(booking.paymentStatus) }}
              </span>
              <p class="price">₱{{ calculateTotalPrice(booking) }}</p>
              
              <!-- Booking Timeline -->
              <div class="booking-timeline">
                <div class="timeline-item" :class="{ active: true }">
                  <i class="fas fa-check-circle"></i>
                  <span>Request Sent</span>
                </div>
                <div class="timeline-item" :class="{ active: ['approved', 'completed'].includes(booking.status) }">
                  <i class="fas fa-check-circle"></i>
                  <span>Confirmed</span>
                </div>
                <div class="timeline-item" :class="{ active: booking.status === 'completed' }">
                  <i class="fas fa-check-circle"></i>
                  <span>Completed</span>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Empty State -->
        <div v-if="bookings.length === 0 && !loading" class="empty-state">
          <p>No bookings found.</p>
          <p class="empty-subtitle">You haven't made any bookings yet.</p>
        </div>
      </div>

      <!-- Booking Details Modal -->
      <div v-if="selectedBooking" class="modal-overlay" @click="closeModal">
        <div class="modal-content" @click.stop>
          <div class="modal-header">
            <h2>Booking Details</h2>
            <button class="close-btn" @click="closeModal">&times;</button>
          </div>
          <div class="modal-body">
            <!-- Booking Status Alert -->
            <div v-if="selectedBooking.status === 'approved'" class="status-alert success">
              <i class="fas fa-check-circle"></i>
              <div>
                <strong>Booking Approved!</strong>
                <p>Your booking has been confirmed by the owner. Get ready for your rental!</p>
              </div>
            </div>

            <div v-else-if="selectedBooking.status === 'declined'" class="status-alert error">
              <i class="fas fa-times-circle"></i>
              <div>
                <strong>Booking Declined</strong>
                <p v-if="selectedBooking.declineReason">Reason: {{ selectedBooking.declineReason }}</p>
                <p v-else>The owner has declined your booking request.</p>
              </div>
            </div>

            <!-- Machine Information -->
            <div class="detail-section">
              <h3>Machine Information</h3>
              <div class="detail-row">
                <span class="detail-label">Machine Name:</span>
                <span class="detail-value">{{ selectedBooking.machineName }}</span>
              </div>
              <div class="detail-row">
                <span class="detail-label">Shop Name:</span>
                <span class="detail-value">{{ selectedBooking.shopName || 'N/A' }}</span>
              </div>
            </div>

            <!-- Booking Period -->
            <div class="detail-section">
              <h3>Booking Period</h3>
              <div class="detail-row">
                <span class="detail-label">Start Date:</span>
                <span class="detail-value">{{ formatDate(selectedBooking.startDate) }}</span>
              </div>
              <div class="detail-row">
                <span class="detail-label">End Date:</span>
                <span class="detail-value">{{ formatDate(selectedBooking.endDate) }}</span>
              </div>
              <div class="detail-row">
                <span class="detail-label">Total Days:</span>
                <span class="detail-value">{{ calculateTotalDays(selectedBooking) }} days</span>
              </div>
              <div class="detail-row" v-if="isBookingActive(selectedBooking)">
                <span class="detail-label">Rental Status:</span>
                <span class="detail-value active-rental">🎤 Currently Active</span>
              </div>
            </div>

            <!-- Customer Information -->
            <div class="detail-section">
              <h3>Your Information</h3>
              <div class="detail-row">
                <span class="detail-label">Full Name:</span>
                <span class="detail-value">{{ selectedBooking.fullName }}</span>
              </div>
              <div class="detail-row">
                <span class="detail-label">Email:</span>
                <span class="detail-value">{{ selectedBooking.email }}</span>
              </div>
              <div class="detail-row">
                <span class="detail-label">Phone:</span>
                <span class="detail-value">{{ selectedBooking.phone }}</span>
              </div>
              <div class="detail-row">
                <span class="detail-label">Delivery Address:</span>
                <span class="detail-value">{{ selectedBooking.address }}</span>
              </div>
            </div>

            <!-- Payment Information -->
            <div class="detail-section">
              <h3>Payment Information</h3>
              <div class="detail-row">
                <span class="detail-label">Payment Method:</span>
                <span class="detail-value">{{ formatPaymentMethod(selectedBooking.paymentMethod) }}</span>
              </div>
              <div class="detail-row">
                <span class="detail-label">Payment Status:</span>
                <span :class="'payment-status ' + (selectedBooking.paymentStatus || 'pending')">
                  {{ formatPaymentStatus(selectedBooking.paymentStatus) }}
                </span>
              </div>
              <div class="detail-row">
                <span class="detail-label">Payment Date:</span>
                <span class="detail-value">
                  {{ selectedBooking.paidAt ? formatTimestamp(selectedBooking.paidAt) : 'Not paid yet' }}
                </span>
              </div>
            </div>

            <!-- Price Breakdown -->
            <div class="detail-section">
              <h3>Price Breakdown</h3>
              <div class="detail-row">
                <span class="detail-label">Price per Day:</span>
                <span class="detail-value">₱{{ getPriceBreakdown(selectedBooking).pricePerDay }}</span>
              </div>
              <div class="detail-row">
                <span class="detail-label">Total Days:</span>
                <span class="detail-value">{{ getPriceBreakdown(selectedBooking).totalDays }} days</span>
              </div>
              <div class="detail-row">
                <span class="detail-label">Rental Cost:</span>
                <span class="detail-value">₱{{ getPriceBreakdown(selectedBooking).rentalCost }}</span>
              </div>
              <div class="detail-row">
                <span class="detail-label">Delivery Fee:</span>
                <span class="detail-value">₱{{ getPriceBreakdown(selectedBooking).deliveryFee }}</span>
              </div>
              <div class="detail-row">
                <span class="detail-label">Admin Fee:</span>
                <span class="detail-value">₱{{ getPriceBreakdown(selectedBooking).adminFee }}</span>
              </div>
              <div class="detail-row total-row">
                <span class="detail-label">Total Price:</span>
                <span class="detail-value">₱{{ getPriceBreakdown(selectedBooking).totalPrice }}</span>
              </div>
            </div>

            <!-- Timeline -->
            <div class="detail-section">
              <h3>Booking Timeline</h3>
              <div class="booking-timeline-detailed">
                <div class="timeline-item-detailed" :class="{ active: true }">
                  <div class="timeline-dot"></div>
                  <div class="timeline-content">
                    <strong>Booking Requested</strong>
                    <span>{{ formatTimestamp(selectedBooking.createdAt) }}</span>
                  </div>
                </div>
                <div class="timeline-item-detailed" :class="{ active: selectedBooking.status !== 'pending' }">
                  <div class="timeline-dot"></div>
                  <div class="timeline-content">
                    <strong>Booking {{ selectedBooking.status === 'declined' ? 'Declined' : 'Confirmed' }}</strong>
                    <span v-if="selectedBooking.approvedAt">{{ formatTimestamp(selectedBooking.approvedAt) }}</span>
                    <span v-else-if="selectedBooking.declinedAt">{{ formatTimestamp(selectedBooking.declinedAt) }}</span>
                    <span v-else>Pending</span>
                  </div>
                </div>
                <div class="timeline-item-detailed" :class="{ active: selectedBooking.paidAt }">
                  <div class="timeline-dot"></div>
                  <div class="timeline-content">
                    <strong>Payment</strong>
                    <span v-if="selectedBooking.paidAt">{{ formatTimestamp(selectedBooking.paidAt) }}</span>
                    <span v-else>Pending</span>
                  </div>
                </div>
                <div class="timeline-item-detailed" :class="{ active: selectedBooking.status === 'completed' }">
                  <div class="timeline-dot"></div>
                  <div class="timeline-content">
                    <strong>Completed</strong>
                    <span v-if="selectedBooking.completedAt">{{ formatTimestamp(selectedBooking.completedAt) }}</span>
                    <span v-else>Pending</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Cancel Booking Section in Modal -->
            <div v-if="canCancelBooking(selectedBooking)" class="detail-section">
              <h3>Cancel Booking</h3>
              <div class="cancel-booking-info">
                <p>{{ getCancellationTimeInfo(selectedBooking) }}</p>
                <div class="cancel-refund-info">
                  <p><strong>Refund Policy:</strong></p>
                  <ul>
                    <li v-if="isWithin24Hours(selectedBooking)">
                      ✅ Cancellation within 24 hours: <strong>Full refund</strong>
                    </li>
                    <li v-else>
                      ⚠️ Cancellation after 24 hours: <strong>20% cancellation fee</strong> (₱{{ calculateCancellationFee(selectedBooking) }})
                    </li>
                  </ul>
                </div>
                <button class="cancel-booking-btn" @click="openCancelModal(selectedBooking)">
                  <i class="fas fa-times-circle"></i> Cancel Booking
                </button>
              </div>
            </div>

            <!-- Cannot Cancel Message in Modal -->
            <div v-else-if="selectedBooking.status === 'approved' && !canCancelBooking(selectedBooking)" class="detail-section">
              <h3>Cancellation</h3>
              <div class="cannot-cancel-info">
                <p><i class="fas fa-info-circle"></i> This booking cannot be cancelled because the rental period has already started.</p>
              </div>
            </div>

            <!-- Feedback Section in Modal -->
            <div v-if="selectedBooking.status === 'completed'" class="detail-section">
              <h3>Your Feedback</h3>
              <div v-if="hasGivenFeedback(selectedBooking.id)" class="existing-feedback">
                <div class="feedback-display">
                  <div class="rating-display">
                    <span class="stars">
                      <span v-for="star in 5" :key="star">
                        {{ star <= getFeedbackRating(selectedBooking.id) ? '⭐' : '☆' }}
                      </span>
                    </span>
                    <span class="rating-text">{{ getFeedbackRating(selectedBooking.id) }}/5</span>
                  </div>
                  <p class="feedback-comment">{{ getFeedbackComment(selectedBooking.id) }}</p>
                  <small class="feedback-date">Submitted on {{ getFeedbackDate(selectedBooking.id) }}</small>
                </div>
              </div>
              <div v-else class="feedback-prompt">
                <p>How was your experience with this booking?</p>
                <button class="give-feedback-btn" @click="openFeedbackModal(selectedBooking)">
                  💬 Share Your Feedback
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Cancel Booking Modal -->
      <div v-if="showCancelModal" class="modal-overlay" @click="closeCancelModal">
        <div class="modal-content cancel-modal" @click.stop>
          <div class="modal-header">
            <h2>Cancel Booking</h2>
            <button class="close-btn" @click="closeCancelModal">&times;</button>
          </div>
          <div class="modal-body">
            <div class="cancel-booking-form">
              <div class="booking-info">
                <h4>{{ cancelBooking.machineName }}</h4>
                <p>Booking Date: {{ formatDate(cancelBooking.startDate) }}</p>
                <p>Total Price: ₱{{ calculateTotalPrice(cancelBooking) }}</p>
                <p class="cancellation-time-info">
                  <i class="fas fa-clock"></i>
                  {{ getCancellationTimeInfo(cancelBooking) }}
                </p>
              </div>

              <!-- Cancellation Reason -->
              <div class="reason-section">
                <label for="cancel-reason">Reason for cancellation (optional)</label>
                <textarea 
                  id="cancel-reason"
                  v-model="cancelReason" 
                  placeholder="Please let us know why you're cancelling this booking..."
                  rows="3"
                ></textarea>
              </div>

              <!-- Refund Information -->
              <div class="refund-section" v-if="hasPaymentBeenMade(cancelBooking)">
                <h4>Refund Details</h4>
                <div class="refund-breakdown">
                  <div class="refund-row">
                    <span class="refund-label">Total Amount Paid:</span>
                    <span class="refund-value">₱{{ calculateTotalPrice(cancelBooking) }}</span>
                  </div>
                  
                  <!-- Show cancellation fee ONLY after 24 hours -->
                  <div class="refund-row" v-if="!isWithin24Hours(cancelBooking)">
                    <span class="refund-label">Cancellation Fee (20%):</span>
                    <span class="refund-value fee">-₱{{ calculateCancellationFee(cancelBooking) }}</span>
                  </div>
                  
                  <div class="refund-row" v-else>
                    <span class="refund-label">Cancellation Fee:</span>
                    <span class="refund-value no-fee">₱0</span>
                  </div>
                  
                  <div class="refund-row total-refund">
                    <span class="refund-label">Amount to be Refunded:</span>
                    <span class="refund-value">₱{{ calculateRefundAmount(cancelBooking) }}</span>
                  </div>
                </div>
                
                <!-- Show appropriate message based on timing -->
                <div class="refund-note success" v-if="isWithin24Hours(cancelBooking)">
                  <i class="fas fa-check-circle"></i>
                  <p>You'll receive a <strong>full refund</strong> as you're cancelling within 24 hours of booking.</p>
                </div>
                
                <div class="refund-note warning" v-else>
                  <i class="fas fa-exclamation-triangle"></i>
                  <p>A <strong>cancellation fee of 20% (₱{{ calculateCancellationFee(cancelBooking) }})</strong> will be deducted as you're cancelling after 24 hours.</p>
                </div>
              </div>

              <div class="refund-section" v-else>
                <h4>Payment Status</h4>
                <div class="refund-note info">
                  <i class="fas fa-info-circle"></i>
                  <p><strong>No payment has been made yet.</strong> Cancelling this booking will not involve any refund process.</p>
                </div>
              </div>

              <!-- Cancel Actions -->
              <div class="cancel-actions">
                <button 
                  class="confirm-cancel-btn" 
                  @click="confirmCancelBooking"
                  :disabled="cancellingBooking"
                >
                  {{ cancellingBooking ? 'Cancelling...' : 'Confirm Cancellation' }}
                </button>
                <button class="cancel-btn" @click="closeCancelModal">Keep Booking</button>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Feedback Modal -->
      <div v-if="showFeedbackModal" class="modal-overlay" @click="closeFeedbackModal">
        <div class="modal-content feedback-modal" @click.stop>
          <div class="modal-header">
            <h2>Share Your Experience</h2>
            <button class="close-btn" @click="closeFeedbackModal">&times;</button>
          </div>
          <div class="modal-body">
            <div class="feedback-form">
              <div class="booking-info">
                <h4>{{ feedbackBooking.machineName }}</h4>
                <p>Booking Date: {{ formatDate(feedbackBooking.startDate) }}</p>
                <p>Shop Owner: {{ feedbackBooking.shopName || feedbackBooking.ownerUID }}</p>
              </div>

              <!-- Star Rating -->
              <div class="rating-section">
                <p>How would you rate your overall experience?</p>
                <div class="stars-rating">
                  <span 
                    v-for="star in 5" 
                    :key="star" 
                    class="star"
                    :class="{ active: star <= feedbackRating }"
                    @click="feedbackRating = star"
                  >
                    ⭐
                  </span>
                </div>
                <p class="rating-label">{{ getRatingLabel(feedbackRating) }}</p>
              </div>

              <!-- Comments -->
              <div class="comments-section">
                <label for="feedback-comments">Comments (Optional)</label>
                <textarea 
                  id="feedback-comments"
                  v-model="feedbackComments" 
                  placeholder="What did you like about the service? Any suggestions for improvement?"
                  rows="4"
                ></textarea>
              </div>

              <!-- Submit Button -->
              <div class="feedback-actions">
                <button 
                  class="submit-feedback-btn" 
                  @click="submitFeedback"
                  :disabled="!feedbackRating || submittingFeedback"
                >
                  {{ submittingFeedback ? 'Submitting...' : 'Submit Feedback' }}
                </button>
                <button class="cancel-btn" @click="closeFeedbackModal">Cancel</button>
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
import { db } from '@/firebase/config.js';
import { 
  collection, 
  query, 
  where, 
  getDocs, 
  orderBy, 
  addDoc,
  doc,
  getDoc,
  onSnapshot,
  updateDoc,
  serverTimestamp
} from 'firebase/firestore';
import { getAuth, onAuthStateChanged } from 'firebase/auth';

export default {
  name: "UserBooks",
  data() {
    return {
      activePage: "Bookings",
      navButtons: [
        { name: "Dashboard", label: "Dashboard", route: "/user-dashboard" },
        { name: "MapView", label: "Map View", route: "/user-mapview" },
        { name: "Bookings", label: "Bookings", route: "/user-books" },
        { name: "Notifications", label: "Notifications", route: "/user-notifications" },
        { name: "Profile", label: "Profile", route: "/user-profile" },
      ],
      bookings: [],
      loading: true,
      selectedBooking: null,
      error: null,
      currentUserUID: '',
      
      // Notification System - FIXED
      showNotification: false,
      notificationMessage: '',
      notificationType: 'success',
      notificationIcon: '',
      notifications: [],
      showMobileMenu: false,
      showNotificationsDropdown: false,
      unreadNotificationsCount: 0,
      viewedBookings: new Set(JSON.parse(localStorage.getItem('viewedBookings') || '[]')),
      
      // Shop names cache
      shopNamesCache: new Map(),
      
      // Feedback System
      showFeedbackModal: false,
      feedbackBooking: null,
      feedbackRating: 0,
      feedbackComments: '',
      submittingFeedback: false,
      userFeedbacks: [],
      
      // Cancel Booking System
      showCancelModal: false,
      cancelBooking: null,
      cancelReason: '',
      cancellingBooking: false,

      // Firebase listeners
      unsubscribeBookings: null,
      unsubscribeNotifications: null
    };
  },
  computed: {
    sortedBookings() {
      return [...this.bookings].sort((a, b) => {
        const getTimestamp = (booking) => {
          if (booking.createdAt?.toDate) return booking.createdAt.toDate().getTime();
          if (booking.createdAt?.seconds) return new Date(booking.createdAt.seconds * 1000).getTime();
          if (booking.createdAt) return new Date(booking.createdAt).getTime();
          return new Date(booking.startDate || 0).getTime();
        };
        return getTimestamp(b) - getTimestamp(a);
      });
    },
    
    sortedNotifications() {
      return [...this.notifications].sort((a, b) => {
        const getTimestamp = (notification) => {
          if (notification.createdAt?.toDate) return notification.createdAt.toDate().getTime();
          if (notification.createdAt?.seconds) return new Date(notification.createdAt.seconds * 1000).getTime();
          if (notification.createdAt) return new Date(notification.createdAt).getTime();
          return new Date(0).getTime();
        };
        return getTimestamp(b) - getTimestamp(a);
      });
    },

    // ✅ FIXED: Notification counts for navigation
    unreadBookingsCount() {
      const viewedBookings = JSON.parse(localStorage.getItem('viewedBookings') || '[]');
      const viewedSet = new Set(viewedBookings);
      
      return this.notifications.filter(notification => {
        // Check if it's a booking notification AND unread AND not viewed
        const isBookingNotification = notification.type.includes('booking') || 
                                     notification.title.toLowerCase().includes('booking') ||
                                     notification.type === 'approved' || 
                                     notification.type === 'declined' ||
                                     notification.type === 'completed';
        
        const isUnread = !notification.isRead;
        const isNotViewed = notification.bookingId ? !viewedSet.has(notification.bookingId) : true;
        
        return isBookingNotification && isUnread && isNotViewed;
      }).length;
    },

    unreadPaymentsCount() {
      return this.notifications.filter(notification => {
        // Check if it's a payment notification AND unread
        const isPaymentNotification = notification.type.includes('payment') || 
                                     notification.title.toLowerCase().includes('payment') ||
                                     notification.type === 'paid' ||
                                     notification.type === 'marked_as_paid';
        
        return isPaymentNotification && !notification.isRead;
      }).length;
    }
  },
  async mounted() {
    await this.initializeUser();
    await this.fetchBookings();
    await this.fetchUserFeedbacks();
    this.setupRealTimeListeners();
  },
  methods: {
    // ✅ FIXED: Authentication and User Initialization
    async initializeUser() {
      try {
        const auth = getAuth();
        
        return new Promise((resolve, reject) => {
          onAuthStateChanged(auth, async (user) => {
            if (user) {
              this.currentUserUID = user.uid;
              console.log("✅ User authenticated:", user.uid);
              resolve(user);
            } else {
              const storedUID = localStorage.getItem('userUID') || 
                               localStorage.getItem('uid') || 
                               localStorage.getItem('userId');
              
              if (storedUID) {
                this.currentUserUID = storedUID;
                console.log("🟡 Using stored UID:", storedUID);
                resolve({ uid: storedUID });
              } else {
                const error = new Error('User not authenticated');
                this.showNotificationMessage('Please login to access your bookings', 'error');
                console.error("❌ No user authentication found");
                
                setTimeout(() => {
                  this.$router.push('/login');
                }, 2000);
                
                reject(error);
              }
            }
          });
        });
      } catch (error) {
        console.error("❌ Error initializing user:", error);
        this.showNotificationMessage('Authentication error. Please login again.', 'error');
        throw error;
      }
    },

     toggleMobileMenu() {
    this.showMobileMenu = !this.showMobileMenu;
  },

  // ✅ CLOSE MOBILE MENU WHEN NAVIGATING
  navigate(route, name) {
    this.showMobileMenu = false;
    this.activePage = name;
    this.$router.push(route);
  },

  // ✅ CLOSE MOBILE MENU WHEN CLICKING OUTSIDE
  closeMobileMenuOnClickOutside(event) {
    if (this.showMobileMenu && 
        !event.target.closest('.nav-links') && 
        !event.target.closest('.burger-menu')) {
      this.showMobileMenu = false;
    }
  },
    

    // ✅ FIXED: Shop Name Fetching
    async fetchShopName(ownerUID) {
      if (!ownerUID) return 'N/A';
      
      // Check cache first
      if (this.shopNamesCache.has(ownerUID)) {
        return this.shopNamesCache.get(ownerUID);
      }
      
      try {
        const ownerDoc = await getDoc(doc(db, 'owners', ownerUID));
        if (ownerDoc.exists()) {
          const ownerData = ownerDoc.data();
          const shopName = ownerData.businessName || ownerData.shopName || 'N/A';
          
          // Cache the result
          this.shopNamesCache.set(ownerUID, shopName);
          return shopName;
        }
        
        // If not found in owners, try users collection
        const userDoc = await getDoc(doc(db, 'users', ownerUID));
        if (userDoc.exists()) {
          const userData = userDoc.data();
          const shopName = userData.businessName || userData.shopName || 'N/A';
          
          // Cache the result
          this.shopNamesCache.set(ownerUID, shopName);
          return shopName;
        }
        
        return 'N/A';
      } catch (error) {
        console.error('Error fetching shop name:', error);
        return 'N/A';
      }
    },

    // ✅ FIXED: Enhanced bookings fetching with shop names
    async fetchBookings() {
      try {
        this.loading = true;
        this.error = null;

        if (!this.currentUserUID) {
          await this.initializeUser();
        }

        console.log("🟡 Fetching bookings for user:", this.currentUserUID);

        const bookingsQuery = query(
          collection(db, 'bookings'),
          where('userUID', '==', this.currentUserUID),
          orderBy('createdAt', 'desc')
        );

        const querySnapshot = await getDocs(bookingsQuery);
        const bookingsPromises = querySnapshot.docs.map(async (docSnapshot) => {
          const bookingData = {
            id: docSnapshot.id,
            ...docSnapshot.data()
          };
          
          // Fetch shop name for each booking
          if (bookingData.ownerUID) {
            bookingData.shopName = await this.fetchShopName(bookingData.ownerUID);
          }
          
          return bookingData;
        });

        this.bookings = await Promise.all(bookingsPromises);
        console.log("✅ Bookings loaded with shop names:", this.bookings.length);

      } catch (error) {
        console.error('Error fetching bookings:', error);
        this.error = error.message;
        this.showNotificationMessage('Error loading bookings: ' + error.message, 'error');
      } finally {
        this.loading = false;
      }
    },

    // ✅ FIXED: Real-time Listeners with shop names
    setupRealTimeListeners() {
      if (!this.currentUserUID) {
        console.error("❌ Cannot setup listeners: No user UID");
        return;
      }

      try {
        // Listen for booking changes
        const bookingsQuery = query(
          collection(db, 'bookings'),
          where('userUID', '==', this.currentUserUID),
          orderBy('createdAt', 'desc')
        );
        
        this.unsubscribeBookings = onSnapshot(bookingsQuery, 
          async (snapshot) => {
            const updatedBookings = await Promise.all(
              snapshot.docs.map(async (docSnapshot) => {
                const bookingData = {
                  id: docSnapshot.id,
                  ...docSnapshot.data()
                };
                
                // Fetch shop name for each booking
                if (bookingData.ownerUID) {
                  bookingData.shopName = await this.fetchShopName(bookingData.ownerUID);
                }
                
                return bookingData;
              })
            );
            
            // Check for changes and show notifications
            snapshot.docChanges().forEach((change) => {
              if (change.type === 'modified') {
                const updatedBooking = {
                  id: change.doc.id,
                  ...change.doc.data()
                };
                this.handleBookingUpdate(updatedBooking);
              }
            });
            
            this.bookings = updatedBookings;
            console.log("📡 Real-time bookings update:", this.bookings.length);
          },
          (error) => {
            console.error("❌ Bookings listener error:", error);
            this.showNotificationMessage('Error connecting to bookings', 'error');
          }
        );

        // Listen for notifications
        const notificationsQuery = query(
          collection(db, 'notifications'),
          where('userId', '==', this.currentUserUID),
          orderBy('createdAt', 'desc')
        );
        
        this.unsubscribeNotifications = onSnapshot(notificationsQuery, 
          (snapshot) => {
            this.notifications = snapshot.docs.map(doc => ({
              id: doc.id,
              ...doc.data()
            }));
            this.updateUnreadCount();
            console.log("📢 Notifications update:", this.notifications.length);
          },
          (error) => {
            console.error("❌ Notifications listener error:", error);
          }
        );

      } catch (error) {
        console.error("❌ Error setting up real-time listeners:", error);
      }
    },

    // ✅ FIXED: Mark bookings as viewed when navigating
    navigate(route, name) {
      this.activePage = name;
      
      // Mark bookings as viewed when navigating to bookings page
      if (name === 'My Bookings') {
        this.markBookingsAsViewed();
      }
      
      this.$router.push(route);
    },

    markBookingsAsViewed() {
      console.log('📘 Marking all booking notifications as viewed...');
      
      // Get current viewed bookings
      const viewedBookings = JSON.parse(localStorage.getItem('viewedBookings') || '[]');
      const viewedSet = new Set(viewedBookings);
      
      // Add all booking IDs from current bookings to viewed set
      this.bookings.forEach(booking => {
        viewedSet.add(booking.id);
      });
      
      // Save back to localStorage
      localStorage.setItem('viewedBookings', JSON.stringify([...viewedSet]));
      
      console.log('✅ Bookings marked as viewed. Count:', viewedSet.size);
      
      // Update notification counts
      this.updateUnreadCount();
    },

    // ✅ FIXED: Show booking details and mark as viewed
    showBookingDetails(booking) {
      this.selectedBooking = booking;
      
      // Mark this booking as viewed
      const viewedBookings = JSON.parse(localStorage.getItem('viewedBookings') || '[]');
      const viewedSet = new Set(viewedBookings);
      viewedSet.add(booking.id);
      localStorage.setItem('viewedBookings', JSON.stringify([...viewedSet]));
      
      // Update notification counts
      this.updateUnreadCount();
    },

    // ✅ FIXED: Check if booking is new
    isNewBooking(bookingId) {
      const viewedBookings = JSON.parse(localStorage.getItem('viewedBookings') || '[]');
      return !viewedBookings.includes(bookingId);
    },

    // ✅ FIXED: Notification Methods
    showNotificationMessage(message, type = 'success') {
      this.notificationMessage = message;
      this.notificationType = type;
      this.notificationIcon = this.getNotificationIcon(type);
      this.showNotification = true;

      setTimeout(() => {
        this.hideNotification();
      }, 5000);
    },

    hideNotification() {
      this.showNotification = false;
    },

    getNotificationIcon(type) {
      const icons = {
        success: 'fas fa-check-circle',
        error: 'fas fa-exclamation-circle',
        info: 'fas fa-info-circle',
        warning: 'fas fa-exclamation-triangle'
      };
      return icons[type] || 'fas fa-bell';
    },

    handleBookingUpdate(updatedBooking) {
      const oldBooking = this.bookings.find(b => b.id === updatedBooking.id);
      if (!oldBooking) return;

      // Check for status changes
      if (oldBooking.status !== updatedBooking.status) {
        this.showBookingNotification(updatedBooking);
      }

      // Check for payment status changes
      if (oldBooking.paymentStatus !== updatedBooking.paymentStatus) {
        this.showPaymentNotification(updatedBooking);
      }
    },

    showBookingNotification(booking) {
      const messages = {
        'approved': {
          title: '🎉 Booking Approved!',
          message: `Your booking for ${booking.machineName} has been approved! Get ready for your rental.`,
          type: 'success'
        },
        'declined': {
          title: '❌ Booking Declined',
          message: `Your booking for ${booking.machineName} was declined.`,
          type: 'error'
        },
        'completed': {
          title: '✅ Rental Completed',
          message: `Your rental for ${booking.machineName} has been completed. Thank you for using KareBook!`,
          type: 'success'
        },
        'cancelled': {
          title: '📝 Booking Cancelled',
          message: `Your booking for ${booking.machineName} has been cancelled.`,
          type: 'info'
        }
      };

      const notification = messages[booking.status];
      if (notification) {
        this.showNotificationMessage(notification.message, notification.type);
      }
    },

    showPaymentNotification(booking) {
      if (booking.paymentStatus === 'paid') {
        this.showNotificationMessage(
          `💰 Payment confirmed for ${booking.machineName}`,
          'success'
        );
      }
    },

    // ✅ FIXED: Notification UI Methods
    toggleNotifications() {
      this.showNotificationsDropdown = !this.showNotificationsDropdown;
    },

    async markAsRead(notification) {
      try {
        await updateDoc(doc(db, 'notifications', notification.id), {
          isRead: true
        });
      } catch (error) {
        console.error('Error marking notification as read:', error);
        this.showNotificationMessage('Error updating notification', 'error');
      }
    },

    async markAllAsRead() {
      try {
        const unreadNotifications = this.notifications.filter(n => !n.isRead);
        const updatePromises = unreadNotifications.map(notification => 
          updateDoc(doc(db, 'notifications', notification.id), { isRead: true })
        );
        
        await Promise.all(updatePromises);
        this.showNotificationMessage('All notifications marked as read', 'success');
      } catch (error) {
        console.error('Error marking all as read:', error);
        this.showNotificationMessage('Error updating notifications', 'error');
      }
    },

    updateUnreadCount() {
      this.unreadNotificationsCount = this.notifications.filter(n => !n.isRead).length;
    },

    handleNotificationClick(notification) {
      this.markAsRead(notification);
      
      // If notification has bookingId, show that booking
      if (notification.bookingId) {
        const booking = this.bookings.find(b => b.id === notification.bookingId);
        if (booking) {
          this.showBookingDetails(booking);
          this.showNotificationsDropdown = false;
        }
      }
    },

    // ... (rest of your existing methods remain the same)
    // Price calculations, cancel booking, feedback methods, etc.

    // ✅ FIXED: Price Calculation Methods
    calculateTotalDays(booking) {
      if (booking.totalDays && booking.totalDays > 0) return booking.totalDays;
      
      try {
        const startDate = new Date(booking.startDate);
        const endDate = new Date(booking.endDate);
        const timeDiff = endDate.getTime() - startDate.getTime();
        const daysDiff = Math.ceil(timeDiff / (1000 * 3600 * 24));
        return daysDiff > 0 ? daysDiff : 1;
      } catch (error) {
        return 1;
      }
    },

    calculatePricePerDay(booking) {
      if (booking.pricePerDay && booking.pricePerDay > 0) return booking.pricePerDay;
      
      // Calculate based on machine name or default price
      const machineName = booking.machineName || '';
      if (machineName.includes('1000') || machineName.includes('Star')) {
        return 1000;
      } else if (machineName.includes('800') || machineName.includes('Pro')) {
        return 800;
      } else if (machineName.includes('600') || machineName.includes('Basic')) {
        return 600;
      } else {
        return 500; // Default price
      }
    },

    calculateTotalPrice(booking) {
      // If totalPrice exists in booking data and is valid, use it
      if (booking.totalPrice && booking.totalPrice > 0) {
        return booking.totalPrice;
      }
      
      // Otherwise calculate it properly
      const pricePerDay = this.calculatePricePerDay(booking);
      const totalDays = this.calculateTotalDays(booking);
      const deliveryFee = Number(booking.deliveryFee) || 0;
      const adminFee = Number(booking.adminFee) || 100;
      
      const total = (pricePerDay * totalDays) + deliveryFee + adminFee;
      return total;
    },

    getPriceBreakdown(booking) {
      const pricePerDay = this.calculatePricePerDay(booking);
      const totalDays = this.calculateTotalDays(booking);
      const deliveryFee = Number(booking.deliveryFee) || 0;
      const adminFee = Number(booking.adminFee) || 100;
      const rentalCost = pricePerDay * totalDays;
      const totalPrice = rentalCost + deliveryFee + adminFee;
      
      return {
        pricePerDay,
        totalDays,
        deliveryFee,
        adminFee,
        rentalCost,
        totalPrice
      };
    },

    // ✅ FIXED: Cancel Booking Methods
    canCancelBooking(booking) {
      // Check if booking hasn't started yet
      const today = new Date();
      const startDate = new Date(booking.startDate);
      
      // Cannot cancel if rental has started
      if (today >= startDate) {
        return false;
      }
      
      // Only pending or approved bookings can be cancelled
      if (!['pending', 'approved'].includes(booking.status)) {
        return false;
      }
      
      return true;
    },

    hasPaymentBeenMade(booking) {
      return booking.paymentStatus === 'paid' || booking.paidAt;
    },

    isWithin24Hours(booking) {
      const now = new Date();
      let bookingDate;
      
      if (booking.createdAt?.toDate) {
        bookingDate = booking.createdAt.toDate();
      } else if (booking.createdAt?.seconds) {
        bookingDate = new Date(booking.createdAt.seconds * 1000);
      } else if (booking.createdAt) {
        bookingDate = new Date(booking.createdAt);
      } else {
        return false;
      }
      
      const hoursDiff = (now - bookingDate) / (1000 * 60 * 60);
      return hoursDiff <= 24;
    },

    getCancellationTimeInfo(booking) {
      if (this.isWithin24Hours(booking)) {
        return "You can cancel within 24 hours of booking for free";
      } else {
        return "Cancellation after 24 hours - 20% fee applies";
      }
    },

    calculateCancellationFee(booking) {
      // No cancellation fee if no payment was made
      if (!this.hasPaymentBeenMade(booking)) {
        return 0;
      }
      
      if (this.isWithin24Hours(booking)) {
        return 0; // No fee within 24 hours
      } else {
        // Calculate 20% cancellation fee for bookings cancelled after 24 hours
        const totalPrice = this.calculateTotalPrice(booking);
        return Math.round(totalPrice * 0.2);
      }
    },

    calculateRefundAmount(booking) {
      // No refund if no payment was made
      if (!this.hasPaymentBeenMade(booking)) {
        return 0;
      }
      
      const totalPrice = this.calculateTotalPrice(booking);
      const cancellationFee = this.calculateCancellationFee(booking);
      return totalPrice - cancellationFee;
    },

    openCancelModal(booking) {
      this.cancelBooking = booking;
      this.cancelReason = '';
      this.showCancelModal = true;
    },

    closeCancelModal() {
      this.showCancelModal = false;
      this.cancelBooking = null;
      this.cancelReason = '';
      this.cancellingBooking = false;
    },

    async confirmCancelBooking() {
      if (!this.cancelBooking) return;

      try {
        this.cancellingBooking = true;

        // Update booking status to cancelled
        const bookingRef = doc(db, 'bookings', this.cancelBooking.id);
        await updateDoc(bookingRef, {
          status: 'cancelled',
          cancelledAt: serverTimestamp(),
          cancelReason: this.cancelReason,
          refundAmount: this.calculateRefundAmount(this.cancelBooking),
          cancellationFee: this.calculateCancellationFee(this.cancelBooking)
        });

        // Create appropriate notification
        let notificationMessage;
        
        if (this.hasPaymentBeenMade(this.cancelBooking)) {
          const cancellationFee = this.calculateCancellationFee(this.cancelBooking);
          if (cancellationFee > 0) {
            notificationMessage = `Your booking for ${this.cancelBooking.machineName} has been cancelled. A cancellation fee of ₱${cancellationFee} has been deducted from your refund.`;
          } else {
            notificationMessage = `Your booking for ${this.cancelBooking.machineName} has been cancelled. You will receive a full refund.`;
          }
        } else {
          notificationMessage = `Your booking for ${this.cancelBooking.machineName} has been cancelled. No payment was made, so no refund is applicable.`;
        }

        await addDoc(collection(db, 'notifications'), {
          userId: this.currentUserUID,
          title: '📝 Booking Cancelled',
          message: notificationMessage,
          type: 'info',
          isRead: false,
          createdAt: serverTimestamp(),
          bookingId: this.cancelBooking.id
        });

        // Show success notification
        if (this.hasPaymentBeenMade(this.cancelBooking)) {
          const cancellationFee = this.calculateCancellationFee(this.cancelBooking);
          if (cancellationFee > 0) {
            this.showNotificationMessage(
              `Booking cancelled. Cancellation fee: ₱${cancellationFee}`,
              'info'
            );
          } else {
            this.showNotificationMessage(
              'Booking cancelled. Full refund will be processed.',
              'info'
            );
          }
        } else {
          this.showNotificationMessage(
            'Booking cancelled successfully.',
            'info'
          );
        }

        this.closeCancelModal();

      } catch (error) {
        console.error('Error cancelling booking:', error);
        this.showNotificationMessage(
          'Failed to cancel booking. Please try again.',
          'error'
        );
      } finally {
        this.cancellingBooking = false;
      }
    },

    isBookingActive(booking) {
      if (booking.status !== 'approved') return false;
      const today = new Date();
      const startDate = new Date(booking.startDate);
      const endDate = new Date(booking.endDate);
      return today >= startDate && today <= endDate;
    },

    // ✅ FIXED: Feedback Methods
    async fetchUserFeedbacks() {
      try {
        if (!this.currentUserUID) return;
        
        const feedbacksQuery = query(
          collection(db, 'feedbacks'),
          where('userUID', '==', this.currentUserUID)
        );
        const querySnapshot = await getDocs(feedbacksQuery);
        this.userFeedbacks = querySnapshot.docs.map(doc => ({
          id: doc.id,
          ...doc.data()
        }));
        console.log("✅ User feedbacks loaded:", this.userFeedbacks.length);
      } catch (error) {
        console.error('Error fetching feedbacks:', error);
      }
    },

    openFeedbackModal(booking) {
      this.feedbackBooking = booking;
      this.feedbackRating = 0;
      this.feedbackComments = '';
      this.showFeedbackModal = true;
    },

    closeFeedbackModal() {
      this.showFeedbackModal = false;
      this.feedbackBooking = null;
      this.feedbackRating = 0;
      this.feedbackComments = '';
      this.submittingFeedback = false;
    },

    async submitFeedback() {
      if (!this.feedbackRating || !this.feedbackBooking) return;

      try {
        this.submittingFeedback = true;

        let ownerUID = this.feedbackBooking.ownerUID;
        let machineID = this.feedbackBooking.machineID;

        // Fetch machine details if needed
        if (!ownerUID && machineID) {
          try {
            const machineDoc = await getDoc(doc(db, 'videokeMachines', machineID));
            if (machineDoc.exists()) {
              const machineData = machineDoc.data();
              ownerUID = machineData.ownerUID;
            }
          } catch (machineError) {
            console.error('Error fetching machine details:', machineError);
          }
        }

        const feedbackData = {
          userUID: this.currentUserUID,
          bookingID: this.feedbackBooking.id,
          machineID: machineID,
          machineName: this.feedbackBooking.machineName,
          ownerUID: ownerUID,
          rating: this.feedbackRating,
          comments: this.feedbackComments,
          createdAt: serverTimestamp(),
          userName: this.feedbackBooking.fullName,
          userEmail: this.feedbackBooking.email,
          shopName: this.feedbackBooking.shopName || 'Unknown Shop'
        };

        const docRef = await addDoc(collection(db, 'feedbacks'), feedbackData);
        this.userFeedbacks.push({ id: docRef.id, ...feedbackData });

        this.showNotificationMessage(
          'Thank you for sharing your experience!',
          'success'
        );

        this.closeFeedbackModal();

      } catch (error) {
        console.error('Error submitting feedback:', error);
        this.showNotificationMessage(
          'Failed to submit feedback. Please try again.',
          'error'
        );
      } finally {
        this.submittingFeedback = false;
      }
    },

    hasGivenFeedback(bookingId) {
      return this.userFeedbacks.some(feedback => feedback.bookingID === bookingId);
    },

    getFeedbackRating(bookingId) {
      const feedback = this.userFeedbacks.find(f => f.bookingID === bookingId);
      return feedback ? feedback.rating : 0;
    },

    getFeedbackComment(bookingId) {
      const feedback = this.userFeedbacks.find(f => f.bookingID === bookingId);
      return feedback ? feedback.comments : '';
    },

    getFeedbackDate(bookingId) {
      const feedback = this.userFeedbacks.find(f => f.bookingID === bookingId);
      if (!feedback || !feedback.createdAt) return '';
      
      try {
        const date = feedback.createdAt.toDate ? 
          feedback.createdAt.toDate() : 
          new Date(feedback.createdAt);
        
        return date.toLocaleDateString('en-US');
      } catch (error) {
        return 'Unknown date';
      }
    },

    getRatingLabel(rating) {
      const labels = {
        1: 'Poor',
        2: 'Fair',
        3: 'Good', 
        4: 'Very Good',
        5: 'Excellent'
      };
      return labels[rating] || 'Select rating';
    },

    // ✅ FIXED: Utility Methods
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

    formatDate(dateString) {
      if (!dateString) return 'N/A';
      try {
        const date = new Date(dateString);
        return date.toLocaleDateString('en-US', {
          year: 'numeric',
          month: 'short',
          day: 'numeric'
        });
      } catch (error) {
        return dateString;
      }
    },

    formatTimestamp(timestamp) {
      if (!timestamp) return 'N/A';
      
      try {
        if (timestamp.toDate) {
          const date = timestamp.toDate();
          return date.toLocaleString('en-US', {
            year: 'numeric',
            month: 'short',
            day: 'numeric',
            hour: '2-digit',
            minute: '2-digit'
          });
        }
        
        if (typeof timestamp === 'string') {
          const date = new Date(timestamp);
          if (!isNaN(date.getTime())) {
            return date.toLocaleString('en-US', {
              year: 'numeric',
              month: 'short',
              day: 'numeric',
              hour: '2-digit',
              minute: '2-digit'
            });
          }
        }
        
        return timestamp.toString();
      } catch (error) {
        return timestamp.toString();
      }
    },

    formatStatus(status) {
      const statusMap = {
        'pending': 'Pending',
        'approved': 'Approved',
        'completed': 'Completed',
        'declined': 'Declined',
        'cancelled': 'Cancelled'
      };
      return statusMap[status] || status;
    },

    formatPaymentStatus(status) {
      const statusMap = {
        'pending': 'Pending',
        'paid': 'Paid',
        'failed': 'Failed',
        'refunded': 'Refunded'
      };
      return statusMap[status] || status || 'Pending';
    },

    formatPaymentMethod(method) {
      const methods = {
        'cash': 'Cash',
        'gcash': 'GCash',
        'maya': 'Maya',
        'bank': 'Bank Transfer'
      };
      return methods[method] || method || 'Cash';
    },

    closeModal() {
      this.selectedBooking = null;
    },

    logout() {
      // Clean up listeners first
      if (this.unsubscribeBookings) this.unsubscribeBookings();
      if (this.unsubscribeNotifications) this.unsubscribeNotifications();
      
      // Clear storage
      localStorage.removeItem("isLoggedIn");
      localStorage.removeItem("userRole");
      localStorage.removeItem("userUID");
      localStorage.removeItem("uid");
      localStorage.removeItem("userId");
      localStorage.removeItem("viewedBookings");
      
      // Sign out from Firebase
      const auth = getAuth();
      auth.signOut();
      
      // Redirect to home
      window.location.href = "/";
    },
  },

  beforeUnmount() {
    // Clean up Firebase listeners
    if (this.unsubscribeBookings) this.unsubscribeBookings();
    if (this.unsubscribeNotifications) this.unsubscribeNotifications();
  }
};
</script>
<style scoped>
/* Your existing CSS styles remain the same */
/* ===== GLOBAL STYLES ===== */
.bookings-page {
 background: linear-gradient(135deg, rgba(248, 246, 255, 0.95) 0%, rgba(240, 237, 255, 0.9) 100%);
  min-height: 100vh;
  font-family: "Inter", sans-serif;
  color: #1f2937;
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
  height: 80px;
}

.logo-text {
  font-family: "Montserrat", sans-serif;
  color: #fff;
  font-size: 1.8rem;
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
  padding: 13px 30px;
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

/* ===== NOTIFICATION TOAST ===== */
.notification-toast {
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

.notification-toast.success {
  border-left-color: #10b981;
  background: #f0fdf4;
}

.notification-toast.error {
  border-left-color: #ef4444;
  background: #fef2f2;
}

.notification-toast.info {
  border-left-color: #624d8f;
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

.notification-toast.success .notification-content i {
  color: #10b981;
}

.notification-toast.error .notification-content i {
  color: #ef4444;
}

.notification-toast.info .notification-content i {
  color: #624d8f;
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

/* ===== MAIN CONTENT ===== */
.main {
  flex: 1;
  width: 100%;
  max-width: 2000px;
  margin: 7rem auto 6rem auto;
  padding: 0 2rem;
  margin-top: 130px;
}

.content-header {
  position: relative;
  margin-bottom: 2rem;
  display: flex;
  flex-direction: column; /* Changed from space-between to column */
  align-items: flex-start; /* Align items to the left */
}

.page-title {
  font-size: 2rem;
  font-weight: 800;
  color: #624d8f;
  margin-bottom: 0.5rem; /* Add margin to separate from subtitle */
  font-family: "Montserrat", sans-serif;
}

.page-subtitle {
  font-size: 1.1rem;
  color: #8f6ca3;
  font-weight: 500;
  margin-bottom: 1rem;
  order: 1;
  margin-top: -20px;
}

/* Notification Header */
.notification-header {
  position: relative;
}

.notification-bell {
  position: relative;
  background: none;
  border: none;
  font-size: 1.5rem;
  color: #624d8f;
  cursor: pointer;
  padding: 0.5rem;
  border-radius: 50%;
  transition: all 0.3s ease;
}

.notification-bell:hover {
  background: rgba(98, 77, 143, 0.1);
  color: #8f6ca3;
}

.notification-badge {
  position: absolute;
  top: 0;
  right: 0;
  background: #ef4444;
  color: white;
  border-radius: 50%;
  width: 20px;
  height: 20px;
  font-size: 0.7rem;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 600;
}

/* Notifications Dropdown */
.notifications-dropdown {
  position: absolute;
  top: 100%;
  right: 0;
  background: white;
  border: 1px solid #e5e7eb;
  border-radius: 12px;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.15);
  width: 400px;
  max-height: 500px;
  overflow-y: auto;
  z-index: 1000;
}

.notifications-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 1.5rem;
  border-bottom: 1px solid #e5e7eb;
  background: #f9fafb;
  border-radius: 12px 12px 0 0;
}

.notifications-header h3 {
  margin: 0;
  color: #624d8f;
  font-size: 1.1rem;
  font-weight: 700;
}

.mark-all-read {
  background: none;
  border: none;
  color: #624d8f;
  font-size: 0.8rem;
  cursor: pointer;
  font-weight: 500;
}

.mark-all-read:hover {
  color: #8f6ca3;
}

.notifications-list {
  max-height: 400px;
  overflow-y: auto;
}

.no-notifications {
  padding: 2rem;
  text-align: center;
  color: #6b7280;
}

.notification-item {
  display: flex;
  align-items: flex-start;
  gap: 1rem;
  padding: 1rem 1.5rem;
  border-bottom: 1px solid #f3f4f6;
  cursor: pointer;
  transition: all 0.3s ease;
}

.notification-item:hover {
  background: #f9fafb;
}

.notification-item.unread {
  background: rgba(98, 77, 143, 0.05);
  border-left: 3px solid #624d8f;
}

.notification-item:last-child {
  border-bottom: none;
}

.notification-icon {
  width: 32px;
  height: 32px;
  border-radius: 8px;
  background: #f3f4f6;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #6b7280;
  font-size: 1rem;
  flex-shrink: 0;
}

.notification-item.unread .notification-icon {
  background: rgba(98, 77, 143, 0.1);
  color: #624d8f;
}

.notification-content {
  flex: 1;
}

.notification-content h4 {
  margin: 0 0 0.25rem 0;
  color: #111827;
  font-size: 0.9rem;
  font-weight: 600;
}

.notification-content p {
  margin: 0 0 0.5rem 0;
  color: #6b7280;
  font-size: 0.8rem;
  line-height: 1.4;
}

.notification-content small {
  color: #9ca3af;
  font-size: 0.7rem;
}

.mark-read-btn {
  background: none;
  border: none;
  color: #9ca3af;
  cursor: pointer;
  padding: 0.25rem;
  border-radius: 4px;
  transition: all 0.3s ease;
  flex-shrink: 0;
}

.mark-read-btn:hover {
  background: #f3f4f6;
  color: #374151;
}

/* ===== LOADING & EMPTY STATES ===== */
.loading-container, .empty-state {
  text-align: center;
  padding: 3rem;
  color: #6b7280;
  background: #ffffff;
  border-radius: 16px;
  font-size: 1.1rem;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
}

.empty-subtitle {
  color: #9ca3af;
  font-size: 0.9rem;
  margin-top: 0.5rem;
}

.error-container {
  background: #ffebee;
  border: 1px solid #f44336;
  border-radius: 12px;
  padding: 2rem;
  text-align: center;
  color: #c62828;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
}

.retry-btn {
  background: #f44336;
  color: white;
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  margin-top: 1rem;
  transition: all 0.3s ease;
}

.retry-btn:hover {
  background: #d32f2f;
  transform: translateY(-2px);
}

/* ===== BOOKINGS CONTAINER ===== */
.bookings-container {
  background: #ffffff;
  border-radius: 16px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
  padding: 2rem;
}

.bookings-list {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.booking-card {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: #f9fafb;
  border: 1px solid #e5e7eb;
  border-radius: 12px;
  padding: 1.5rem;
  transition: all 0.3s ease;
  cursor: pointer;
  position: relative;
}

.booking-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
  border-color: #624d8f;
}

.booking-left {
  flex: 1;
}

.booking-title {
  font-weight: 600;
  color: #1f2937;
  font-size: 1.1rem;
  margin-bottom: 0.5rem;
}

.booking-details, .booking-address, .booking-customer {
  color: #6b7280;
  font-size: 0.85rem;
  margin-bottom: 0.25rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.booking-details i, .booking-address i, .booking-customer i {
  color: #624d8f;
  width: 16px;
}

.booking-right {
  text-align: right;
  display: flex;
  flex-direction: column;
  gap: 8px;
  align-items: flex-end;
}

.status, .payment-status {
  font-size: 0.7rem;
  font-weight: 600;
  text-transform: capitalize;
  padding: 4px 10px;
  border-radius: 9999px;
  min-width: 80px;
  text-align: center;
}

.status.pending {
  background: #fef9c3;
  color: #b45309;
}

.status.approved {
  background: #dcfce7;
  color: #15803d;
}

.status.completed {
  background: #dbeafe;
  color: #1d4ed8;
}

.status.declined {
  background: #fee2e2;
  color: #dc2626;
}

.status.cancelled {
  background: #f3f4f6;
  color: #6b7280;
}

.payment-status.pending {
  background: #fef9c3;
  color: #b45309;
}

.payment-status.paid {
  background: #dcfce7;
  color: #15803d;
}

.payment-status.failed {
  background: #fee2e2;
  color: #dc2626;
}

.payment-status.refunded {
  background: #dbeafe;
  color: #1d4ed8;
}

.price {
  font-size: 1.2rem;
  font-weight: 700;
  color: #624d8f;
  margin: 0;
}

/* New Booking Indicator */
.new-booking-indicator {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin-top: 0.5rem;
  padding: 0.25rem 0.5rem;
  background: rgba(98, 77, 143, 0.1);
  border-radius: 6px;
  border: 1px solid rgba(98, 77, 143, 0.2);
  margin-right: 1450px;
}

.new-badge {
  background: #624d8f;
  color: white;
  padding: 0.1rem 0.4rem;
  border-radius: 4px;
  font-size: 0.7rem;
  font-weight: 600;
}

.new-booking-indicator span:last-child {
  color: #624d8f;
  font-size: 0.8rem;
  font-weight: 500;
}

/* Cancel Booking Section */
.cancel-booking-section {
  margin-top: 0.75rem;
  padding-top: 0.75rem;
  border-top: 1px dashed #e5e7eb;
}

.cancel-booking-btn {
  background: #ef4444;
  color: white;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 6px;
  font-size: 0.8rem;
  cursor: pointer;
  transition: all 0.3s;
  font-weight: 500;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.cancel-booking-btn:hover {
  background: #dc2626;
  transform: translateY(-1px);
}

.cancel-note {
  color: #6b7280;
  font-size: 0.7rem;
  margin-top: 0.25rem;
  margin-bottom: 0;
}

/* Cannot Cancel Message */
.cannot-cancel-message {
  margin-top: 0.75rem;
  padding: 0.5rem;
  background: #fef3c7;
  border-radius: 6px;
  border: 1px solid #f59e0b;
}

.cannot-cancel-message p {
  margin: 0;
  color: #92400e;
  font-size: 0.8rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

/* Feedback Status */
.feedback-status {
  margin-top: 0.5rem;
}

.feedback-given {
  color: #10b981;
  font-size: 0.8rem;
  font-weight: 500;
}

.give-feedback-btn {
  background: #624d8f;
  color: white;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 6px;
  font-size: 0.8rem;
  cursor: pointer;
  transition: all 0.3s;
  font-weight: 500;
}

.give-feedback-btn:hover {
  background: #8f6ca3;
  transform: translateY(-1px);
}

/* Booking Timeline */
.booking-timeline {
  display: flex;
  gap: 0.5rem;
  margin-top: 0.5rem;
}

.timeline-item {
  display: flex;
  align-items: center;
  gap: 0.3rem;
  font-size: 0.7rem;
  color: #9ca3af;
}

.timeline-item.active {
  color: #624d8f;
}

.timeline-item i {
  font-size: 0.8rem;
}

/* ===== MODAL STYLES ===== */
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
  z-index: 2000;
  padding: 2rem;
  backdrop-filter: blur(3px);
}

.modal-content {
  background: #ffffff;
  border-radius: 16px;
  width: 100%;
  max-width: 700px;
  max-height: 90vh;
  overflow-y: auto;
  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.2);
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.5rem 2rem;
  border-bottom: 1px solid #e5e7eb;
  background: #f9fafb;
  border-radius: 16px 16px 0 0;
}

.modal-header h2 {
  margin: 0;
  color: #624d8f;
  font-size: 1.5rem;
  font-weight: 700;
}

.close-btn {
  background: none;
  border: none;
  font-size: 1.5rem;
  cursor: pointer;
  color: #6b7280;
  padding: 0;
  width: 32px;
  height: 32px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  transition: all 0.3s ease;
}

.close-btn:hover {
  color: #374151;
  background: #e5e7eb;
}

.modal-body {
  padding: 2rem;
}

/* Status Alerts */
.status-alert {
  display: flex;
  align-items: flex-start;
  gap: 1rem;
  padding: 1rem;
  border-radius: 8px;
  margin-bottom: 1.5rem;
}

.status-alert.success {
  background: #f0fdf4;
  border: 1px solid #bbf7d0;
  color: #166534;
}

.status-alert.error {
  background: #fef2f2;
  border: 1px solid #fecaca;
  color: #991b1b;
}

.status-alert i {
  font-size: 1.2rem;
  flex-shrink: 0;
}

.status-alert div {
  flex: 1;
}

.status-alert strong {
  display: block;
  margin-bottom: 0.25rem;
}

.status-alert p {
  margin: 0;
  font-size: 0.9rem;
}

/* Detail Sections */
.detail-section {
  margin-bottom: 2rem;
}

.detail-section h3 {
  color: #624d8f;
  font-size: 1.1rem;
  margin-bottom: 1rem;
  padding-bottom: 0.5rem;
  border-bottom: 2px solid #f3f4f6;
  font-weight: 700;
}

.detail-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.75rem 0;
  border-bottom: 1px solid #f3f4f6;
}

.detail-row:last-child {
  border-bottom: none;
}

.total-row {
  font-weight: 700;
  background: #f9fafb;
  margin: 0.5rem -1rem;
  padding: 0.75rem 1rem;
  border-radius: 8px;
  border-bottom: none;
}

.detail-label {
  color: #6b7280;
  font-weight: 500;
}

.detail-value {
  color: #111827;
  font-weight: 400;
  text-align: right;
}

.active-rental {
  color: #059669;
  font-weight: 600;
  background: #d1fae5;
  padding: 0.25rem 0.5rem;
  border-radius: 6px;
  font-size: 0.8rem;
}

/* Cancel Booking Info in Details Modal */
.cancel-booking-info {
  background: #f8fafc;
  padding: 1rem;
  border-radius: 8px;
  border-left: 4px solid #ef4444;
}

.cancel-refund-info {
  margin: 1rem 0;
}

.cancel-refund-info ul {
  margin: 0.5rem 0;
  padding-left: 1.5rem;
}

.cancel-refund-info li {
  margin-bottom: 0.25rem;
  color: #6b7280;
}

/* Cannot Cancel Info */
.cannot-cancel-info {
  background: #fffbeb;
  padding: 1rem;
  border-radius: 8px;
  border-left: 4px solid #f59e0b;
}

.cannot-cancel-info p {
  margin: 0;
  color: #92400e;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

/* Booking Timeline Detailed */
.booking-timeline-detailed {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.timeline-item-detailed {
  display: flex;
  align-items: flex-start;
  gap: 1rem;
}

.timeline-dot {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: #e5e7eb;
  flex-shrink: 0;
  margin-top: 0.25rem;
}

.timeline-item-detailed.active .timeline-dot {
  background: #624d8f;
}

.timeline-content {
  flex: 1;
}

.timeline-content strong {
  display: block;
  font-size: 0.9rem;
  color: #111827;
}

.timeline-content span {
  font-size: 0.8rem;
  color: #6b7280;
}

/* ===== CANCEL BOOKING MODAL ===== */
.cancel-modal {
  max-width: 500px;
}

.booking-info {
  background: #f8fafc;
  padding: 1rem;
  border-radius: 8px;
  margin-bottom: 1.5rem;
  text-align: center;
  border-left: 4px solid #624d8f;
}

.booking-info h4 {
  margin: 0 0 0.5rem 0;
  color: #1f2937;
  font-weight: 600;
}

.booking-info p {
  margin: 0;
  color: #6b7280;
  font-size: 0.9rem;
}

.cancellation-time-info {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  color: #624d8f;
  font-weight: 500;
  margin-top: 0.5rem;
  padding: 0.5rem;
  background: rgba(98, 77, 143, 0.1);
  border-radius: 6px;
}

/* Reason Section */
.reason-section {
  margin-bottom: 1.5rem;
}

.reason-section label {
  display: block;
  margin-bottom: 0.5rem;
  color: #374151;
  font-weight: 500;
}

.reason-section textarea {
  width: 100%;
  padding: 0.75rem;
  border: 1px solid #d1d5db;
  border-radius: 8px;
  font-family: inherit;
  resize: vertical;
  transition: border-color 0.3s;
  font-size: 0.9rem;
}

.reason-section textarea:focus {
  outline: none;
  border-color: #624d8f;
  box-shadow: 0 0 0 3px rgba(98, 77, 143, 0.1);
}

/* Refund Section */
.refund-section {
  margin-bottom: 1.5rem;
  padding: 1rem;
  background: #f8fafc;
  border-radius: 8px;
}

.refund-section h4 {
  margin-top: 0;
  color: #1f2937;
  font-weight: 600;
}

.refund-breakdown {
  margin: 1rem 0;
}

.refund-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.5rem 0;
  border-bottom: 1px solid #e5e7eb;
}

.refund-row:last-child {
  border-bottom: none;
}

.total-refund {
  font-weight: 700;
  background: #f0fdf4;
  margin: 0.5rem -0.5rem;
  padding: 0.5rem;
  border-radius: 6px;
  border: 1px solid #bbf7d0;
}

.refund-label {
  color: #6b7280;
}

.refund-value {
  color: #111827;
  font-weight: 500;
}

.refund-value.fee {
  color: #ef4444;
}

.refund-value.no-fee {
  color: #10b981;
}

.total-refund .refund-value {
  color: #059669;
  font-weight: 700;
}

.refund-note {
  display: flex;
  align-items: flex-start;
  gap: 0.5rem;
  padding: 0.75rem;
  border-radius: 6px;
}

.refund-note.success {
  background: #f0fdf4;
  border: 1px solid #bbf7d0;
  color: #166534;
}

.refund-note.warning {
  background: #fffbeb;
  border: 1px solid #fcd34d;
  color: #92400e;
}

.refund-note i {
  font-size: 1rem;
  flex-shrink: 0;
  margin-top: 0.1rem;
}

.refund-note p {
  margin: 0;
  font-size: 0.85rem;
  line-height: 1.4;
}

/* Cancel Actions */
.cancel-actions {
  display: flex;
  gap: 1rem;
  justify-content: flex-end;
}

.confirm-cancel-btn {
  background: #ef4444;
  color: white;
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s;
}

.confirm-cancel-btn:hover:not(:disabled) {
  background: #dc2626;
  transform: translateY(-2px);
}

.confirm-cancel-btn:disabled {
  background: #9ca3af;
  cursor: not-allowed;
  transform: none;
}

.cancel-btn {
  background: #6b7280;
  color: white;
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s;
}

.cancel-btn:hover {
  background: #4b5563;
  transform: translateY(-2px);
}

/* ===== FEEDBACK MODAL ===== */
.feedback-modal {
  max-width: 500px;
}

/* Rating Section */
.rating-section {
  text-align: center;
  margin-bottom: 1.5rem;
}

.rating-section p {
  margin-bottom: 1rem;
  color: #374151;
  font-weight: 500;
}

.stars-rating {
  display: flex;
  justify-content: center;
  gap: 0.5rem;
  margin-bottom: 0.5rem;
}

.star {
  font-size: 2rem;
  cursor: pointer;
  transition: all 0.2s;
  opacity: 0.6;
}

.star.active {
  opacity: 1;
  transform: scale(1.1);
  color: #ffd700;
}

.star:hover {
  transform: scale(1.2);
}

.rating-label {
  color: #624d8f;
  font-weight: 600;
  margin: 0;
}

/* Comments Section */
.comments-section {
  margin-bottom: 1.5rem;
}

.comments-section label {
  display: block;
  margin-bottom: 0.5rem;
  color: #374151;
  font-weight: 500;
}

.comments-section textarea {
  width: 100%;
  padding: 0.75rem;
  border: 1px solid #d1d5db;
  border-radius: 8px;
  font-family: inherit;
  resize: vertical;
  transition: border-color 0.3s;
  font-size: 0.9rem;
}

.comments-section textarea:focus {
  outline: none;
  border-color: #624d8f;
  box-shadow: 0 0 0 3px rgba(98, 77, 143, 0.1);
}

/* Feedback Actions */
.feedback-actions {
  display: flex;
  gap: 1rem;
  justify-content: flex-end;
}

.submit-feedback-btn {
  background: #624d8f;
  color: white;
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s;
}

.submit-feedback-btn:hover:not(:disabled) {
  background: #8f6ca3;
  transform: translateY(-2px);
}

.submit-feedback-btn:disabled {
  background: #9ca3af;
  cursor: not-allowed;
  transform: none;
}

/* Existing Feedback Display */
.existing-feedback {
  background: rgba(98, 77, 143, 0.05);
  padding: 1rem;
  border-radius: 8px;
  border-left: 4px solid #624d8f;
}

.rating-display {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 0.5rem;
}

.rating-display .stars {
  font-size: 1.2rem;
}

.rating-text {
  font-weight: 600;
  color: #624d8f;
}

.feedback-comment {
  color: #374151;
  margin-bottom: 0.5rem;
  font-style: italic;
  line-height: 1.4;
}

.feedback-date {
  color: #6b7280;
  font-size: 0.8rem;
}

.feedback-prompt {
  text-align: center;
  padding: 1rem;
  background: #f8fafc;
  border-radius: 8px;
}

.feedback-prompt p {
  margin-bottom: 1rem;
  color: #374151;
}

/* ===== FOOTER ===== */
.footer {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  background: #624d8f;
  color: white;
  text-align: center;
  padding: 1.5rem;
  font-size: 0.9rem;
  z-index: 999;
  font-family: "Montserrat", sans-serif;
  font-weight: 500;
}

.burger-menu {
  display: none;
  flex-direction: column;
  background: rgba(255, 255, 255, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 8px;
  cursor: pointer;
  padding: 8px;
  gap: 4px;
  transition: all 0.3s ease;
  backdrop-filter: blur(10px);
}

.burger-menu:hover {
  background: rgba(255, 255, 255, 0.2);
  transform: translateY(-1px);
}

.burger-menu span {
  width: 25px;
  height: 3px;
  background: white;
  border-radius: 2px;
  transition: 0.3s;
}

/* Mobile Styles */
@media (max-width: 900px) {
  .burger-menu {
    display: flex;
  }

  .nav-links {
    position: fixed;
    top: 80px;
    left: 0;
    width: 100%;
    height: 0;
    background: rgba(98, 77, 143, 0.98);
    backdrop-filter: blur(20px);
    -webkit-backdrop-filter: blur(20px);
    overflow: hidden;
    transition: all 0.3s ease;
    z-index: 999;
    box-shadow: 0 5px 15px rgba(0, 0, 0, 0.3);
    flex-direction: column;
    align-items: center;
    justify-content: flex-start;
    padding: 0;
  }

  .nav-links.mobile-open {
    height: auto;
    min-height: 300px;
    padding: 1rem 0;
  }

  /* BOX CONTAINER FOR MOBILE NAV BUTTONS */
  .nav-links.mobile-open {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
  }

  .nav-links.mobile-open .nav-btn {
    width: 280px;
    max-width: 90%;
    text-align: center;
    padding: 15px 20px;
    border-radius: 12px;
    font-size: 1rem;
    font-weight: 600;
    background: rgba(255, 255, 255, 0.15);
    border: 2px solid rgba(255, 255, 255, 0.2);
    color: white;
    transition: all 0.3s ease;
    backdrop-filter: blur(10px);
    margin: 6px 0;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
    position: relative;
  }

  .nav-links.mobile-open .nav-btn:hover {
    background: rgba(255, 255, 255, 0.25);
    border-color: rgba(255, 255, 255, 0.3);
    transform: translateY(-2px);
    box-shadow: 0 6px 20px rgba(0, 0, 0, 0.2);
  }

  .nav-links.mobile-open .nav-btn.active {
    background: rgba(255, 255, 255, 0.3);
    border-color: rgba(255, 255, 255, 0.4);
    box-shadow: 0 4px 15px rgba(255, 255, 255, 0.2);
  }

  /* Adjust main content for mobile */
  .main {
    margin-top: 100px;
    padding: 0 1rem;
  }

  .content-header {
    flex-direction: column;
    align-items: flex-start;
    gap: 1rem;
  }

  .notification-header {
    position: absolute;
    top: 0;
    right: 0;
  }

  .page-title {
    font-size: 1.5rem;
  }

  .page-subtitle {
    font-size: 1rem;
  }

  /* Bookings Container */
  .bookings-container {
    padding: 1rem;
  }

  .booking-card {
    flex-direction: column;
    align-items: flex-start;
    gap: 1rem;
    padding: 1rem;
  }

  .booking-right {
    align-items: flex-start;
    text-align: left;
    width: 100%;
  }

  /* New Booking Indicator */
  .new-booking-indicator {
    margin-right: 0;
    width: 100%;
    justify-content: center;
  }

  /* Modal adjustments */
  .modal-content {
    margin: 1rem;
    max-height: 95vh;
  }

  .modal-body {
    padding: 1rem;
  }

  /* Notifications Dropdown */
  .notifications-dropdown {
    width: 300px;
    right: -50px;
  }

  /* Action buttons */
  .cancel-actions,
  .feedback-actions {
    flex-direction: column;
  }

  /* Detail rows */
  .detail-row {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.25rem;
  }

  .detail-value {
    text-align: left;
  }

  /* Timeline adjustments */
  .booking-timeline {
    flex-wrap: wrap;
    justify-content: flex-start;
  }

  .timeline-item {
    font-size: 0.6rem;
  }
}

/* ===== RESPONSIVE DESIGN ===== */
@media (max-width: 768px) {
  .header {
    padding: 0.6rem 1rem;
  }
  
  .nav-links {
    gap: 0.5rem;
  }
  
  .nav-btn {
    padding: 6px 12px;
    font-size: 0.85rem;
  }
  
  .logout-btn {
    padding: 6px 12px;
    font-size: 0.85rem;
  }
  
  .main {
    padding: 0 1rem;
    margin-top: 120px;
  }
  
  .content-header {
    flex-direction: column;
    align-items: flex-start;
    gap: 1rem;
  }
  
  .notification-header {
    position: absolute;
    top: 0;
    right: 0;
  }
  
  .booking-card {
    flex-direction: column;
    align-items: flex-start;
    gap: 1rem;
  }
  
  .booking-right {
    align-items: flex-start;
    text-align: left;
    width: 100%;
  }
  
  .modal-content {
    margin: 1rem;
    max-height: 95vh;
  }
  
  .modal-body {
    padding: 1rem;
  }
  
  .notifications-dropdown {
    width: 300px;
    right: -50px;
  }
  
  .cancel-actions,
  .feedback-actions {
    flex-direction: column;
  }
  
  .detail-row {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.25rem;
  }
  
  .detail-value {
    text-align: left;
  }
  .notification-toast {
    top: 80px;
    right: 1rem;
    left: 1rem;
    max-width: none;
  }

  .notification-content {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.5rem;
  }
}

/* Improved responsive tables and grids */
@media (max-width: 600px) {
  .refund-breakdown,
  .price-breakdown {
    font-size: 0.8rem;
  }

  .refund-row,
  .breakdown-item {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.25rem;
  }

  .stars-rating {
    gap: 0.25rem;
  }

  .star {
    font-size: 1.5rem;
  }
}

@media (max-width: 480px) {
  .logo-text {
    font-size: 1.3rem;
  }
  
  .logo img {
    height: 50px;
  }
  
  .page-title {
    font-size: 1.5rem;
  }
  
  .bookings-container {
    padding: 1rem;
  }
  
  .booking-card {
    padding: 1rem;
  }
  
  .notifications-dropdown {
    width: 280px;
    right: -80px;
  }
  .header {
    padding: 0.6rem 1rem;
  }

  .logo img {
    height: 60px;
  }

  .logo-text {
    font-size: 1.4rem;
  }

  .nav-links.mobile-open .nav-btn {
    width: 260px;
    padding: 14px 18px;
    font-size: 0.95rem;
  }

  .nav-links.mobile-open {
    min-height: 280px;
  }

  .page-title {
    font-size: 1.3rem;
  }

  .page-subtitle {
    font-size: 0.9rem;
    margin-top: -5px;
  }

  .notifications-dropdown {
    width: 280px;
    right: -80px;
  }

  .booking-title {
    font-size: 1rem;
  }

  .booking-details, .booking-address, .booking-customer {
    font-size: 0.8rem;
  }

  .status, .payment-status {
    font-size: 0.6rem;
    min-width: 70px;
  }

  .price {
    font-size: 1rem;
  }

  /* Modal improvements for small screens */
  .modal-overlay {
    padding: 0.5rem;
  }

  .modal-header {
    padding: 1rem 1.5rem;
  }

  .modal-header h2 {
    font-size: 1.3rem;
  }

  .detail-section h3 {
    font-size: 1rem;
  }

  .detail-label, .detail-value {
    font-size: 0.9rem;
  }
}

/* Tablet devices */
@media (min-width: 901px) and (max-width: 1024px) {
  .nav-btn {
    padding: 10px 20px;
    font-size: 0.9rem;
  }

  .main {
    padding: 0 1.5rem;
  }

  .bookings-container {
    padding: 1.5rem;
  }
}

/* Smooth transitions for all interactive elements */
.nav-btn, .burger-menu {
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

/* Overlay for mobile menu background */
.nav-links::before {
  content: '';
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.5);
  opacity: 0;
  visibility: hidden;
  transition: all 0.3s ease;
  z-index: -1;
}

.nav-links.mobile-open::before {
  opacity: 1;
  visibility: visible;
}


/* Custom Scrollbar */
::-webkit-scrollbar {
  width: 6px;
}

::-webkit-scrollbar-track {
  background: #f1f5f9;
  border-radius: 3px;
}

::-webkit-scrollbar-thumb {
  background: #cbd5e1;
  border-radius: 3px;
}

::-webkit-scrollbar-thumb:hover {
  background: #94a3b8;
}

/* Focus styles for accessibility */
button:focus-visible,
input:focus-visible,
select:focus-visible,
textarea:focus-visible {
  outline: 2px solid #624d8f;
  outline-offset: 2px;
}

/* Animation for loading states */
@keyframes pulse {
  0% {
    opacity: 1;
  }
  50% {
    opacity: 0.5;
  }
  100% {
    opacity: 1;
  }
}

.loading {
  animation: pulse 2s infinite;
}

@media (hover: none) and (pointer: coarse) {
  .nav-btn:hover,
  .booking-card:hover,
  .notification-item:hover {
    transform: none;
  }

  .nav-btn:active,
  .booking-card:active,
  .notification-item:active {
    transform: scale(0.98);
  }

  .star {
    min-width: 44px;
    min-height: 44px;
    display: flex;
    align-items: center;
    justify-content: center;
  }
}

</style>