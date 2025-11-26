<template>
  <div class="notifications-page">
    <!-- ===== HEADER ===== -->
    <header class="header">
      <nav class="nav">
        <div class="logo">
          <img src="/images/karebook-logo.png" alt="KareBook Logo" class="logo-img" />
          <span class="logo-text">KareBook</span>
        </div>

        <!-- Burger Menu Button (Mobile Only) -->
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

    <!-- ===== MAIN CONTENT ===== -->
    <main class="main">
      <div class="content-header">
        <h1 class="page-title">Notifications</h1>
        <p class="page-subtitle">Stay updated with your bookings</p>
      </div>

      <!-- Loading State -->
      <div v-if="loading" class="loading-container">
        <i class="fas fa-spinner fa-spin"></i>
        <p>Loading notifications...</p>
      </div>

      <!-- Notifications List -->
      <div v-else class="notifications-container">
        <!-- Filter Tabs -->
        <div class="filter-tabs">
          <button 
            class="filter-tab" 
            :class="{ active: currentFilter === 'all' }"
            @click="currentFilter = 'all'"
          >
            All ({{ notifications.length }})
          </button>
          <button 
            class="filter-tab" 
            :class="{ active: currentFilter === 'booking' }"
            @click="currentFilter = 'booking'"
          >
            Bookings ({{ bookingNotificationsCount }})
          </button>
          <button 
            class="filter-tab" 
            :class="{ active: currentFilter === 'payment' }"
            @click="currentFilter = 'payment'"
          >
            Payments ({{ paymentNotificationsCount }})
          </button>
        </div>

        <div class="notifications-list">
          <div
            v-for="notification in filteredNotifications"
            :key="notification.id"
            class="notification-card"
            :class="{
              'unread': !notification.isRead,
              [notification.type]: true
            }"
          >
            <div class="notification-icon" :class="notification.type">
              <i :class="getNotificationIcon(notification.type)"></i>
            </div>
            
            <div class="notification-content">
              <div class="notification-header">
                <h3 class="notification-title">{{ notification.title }}</h3>
                <span class="notification-time">{{ formatTimeAgo(notification.createdAt) }}</span>
              </div>
              
              <p class="notification-message">{{ notification.message }}</p>
              
              <div class="notification-meta">
                <span class="notification-booking" v-if="notification.bookingId">
                  Booking #{{ notification.bookingId.slice(-6) }}
                </span>
                <span class="notification-type-badge" :class="notification.type">
                  {{ formatNotificationType(notification.type) }}
                </span>
              </div>

              <!-- Payment Details (if available) -->
              <div v-if="notification.paymentData" class="payment-preview">
                <div class="payment-info">
                  <strong>Amount: ₱{{ notification.paymentData.amount }}</strong>
                  <span v-if="notification.paymentData.adminFee">Fee: ₱{{ notification.paymentData.adminFee }}</span>
                </div>
                <div class="payment-machine" v-if="notification.paymentData.machineName">
                  {{ notification.paymentData.machineName }}
                </div>
              </div>

              <!-- Booking Details (if available) -->
              <div v-if="notification.bookingData" class="booking-preview">
                <div class="booking-info">
                  <strong>{{ notification.bookingData.machineName }}</strong>
                  <span>₱{{ notification.bookingData.totalPrice }}</span>
                </div>
                <div class="booking-dates" v-if="notification.bookingData.startDate">
                  {{ formatDate(notification.bookingData.startDate) }} - {{ formatDate(notification.bookingData.endDate) }}
                </div>
              </div>
            </div>

            <div class="notification-actions">
              <button 
                class="delete-btn" 
                @click.stop="deleteNotification(notification)"
                title="Delete notification"
              >
                <i class="fas fa-times"></i>
              </button>
            </div>
          </div>

          <!-- Empty State -->
          <div v-if="filteredNotifications.length === 0" class="empty-state">
            <div class="empty-icon">
              <i class="fas fa-bell-slash"></i>
            </div>
            <h3>No notifications</h3>
            <p class="empty-subtitle">
              {{
                currentFilter === 'all' 
                  ? "You're all caught up! No notifications yet." 
                  : `No ${currentFilter} notifications found.`
              }}
            </p>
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
  orderBy,
  onSnapshot,
  updateDoc,
  doc,
  deleteDoc,
  writeBatch
} from 'firebase/firestore';
import { getAuth, onAuthStateChanged } from 'firebase/auth';

export default {
  name: "UserNotifications",
  data() {
    return {
      activePage: "Notifications",
      showMobileMenu: false,
      navButtons: [
        { name: "Dashboard", label: "Dashboard", route: "/user-dashboard" },
        { name: "Map View", label: "Map View", route: "/user-mapview" },
        { name: "My Bookings", label: "My Bookings", route: "/user-books" },
        { name: "Notifications", label: "Notifications", route: "/user-notifications" },
        { name: "Profile", label: "Profile", route: "/user-profile" },
      ],
      notifications: [],
      loading: true,
      currentUser: null,
      currentFilter: 'all',
      unsubscribe: null,
      // Track viewed notifications by ID
      viewedNotifications: {
        bookings: new Set(),
        payments: new Set()
      }
    };
  },
  computed: {
    filteredNotifications() {
      let filtered = this.notifications;

      switch (this.currentFilter) {
        case 'booking':
          filtered = filtered.filter(n => this.isBookingNotification(n));
          break;
        case 'payment':
          filtered = filtered.filter(n => this.isPaymentNotification(n));
          break;
      }

      return filtered.sort((a, b) => {
        const timeA = this.getTimestamp(a.createdAt);
        const timeB = this.getTimestamp(b.createdAt);
        return timeB - timeA;
      });
    },

    // Unread booking notifications that haven't been viewed
    unreadBookingsCount() {
      return this.notifications.filter(n => 
        this.isBookingNotification(n) && 
        !this.viewedNotifications.bookings.has(n.id)
      ).length;
    },

    // Unread payment notifications that haven't been viewed
    unreadPaymentsCount() {
      return this.notifications.filter(n => 
        this.isPaymentNotification(n) && 
        !this.viewedNotifications.payments.has(n.id)
      ).length;
    },

    // Total booking notifications (for filter tab count)
    bookingNotificationsCount() {
      return this.notifications.filter(n => this.isBookingNotification(n)).length;
    },

    // Total payment notifications (for filter tab count)
    paymentNotificationsCount() {
      return this.notifications.filter(n => this.isPaymentNotification(n)).length;
    }
  },
  async mounted() {
    await this.initializeUser();
    this.loadViewedNotifications();
    this.setupRealTimeListener();
    
    // Add click outside listener for mobile menu
    document.addEventListener('click', this.closeMobileMenuOnClickOutside);
    
    // Auto-mark all as viewed when opening notifications page
    this.markAllNotificationsAsViewed();
  },
  methods: {
    // ✅ MOBILE MENU METHODS
    toggleMobileMenu() {
      this.showMobileMenu = !this.showMobileMenu;
    },

    closeMobileMenuOnClickOutside(event) {
      if (this.showMobileMenu && 
          !event.target.closest('.nav-links') && 
          !event.target.closest('.burger-menu')) {
        this.showMobileMenu = false;
      }
    },

    navigate(route, name) {
      this.showMobileMenu = false;
      this.activePage = name;
      
      // Mark notifications as viewed when navigating to specific pages
      if (name === 'My Bookings') {
        this.markBookingsAsViewed();
      } else if (name === 'Payments') {
        this.markPaymentsAsViewed();
      }
      
      this.$router.push(route);
    },

    async initializeUser() {
      return new Promise((resolve) => {
        const auth = getAuth();
        onAuthStateChanged(auth, (user) => {
          if (user) {
            this.currentUser = user;
            console.log('✅ User initialized:', {
              uid: user.uid,
              email: user.email
            });
          } else {
            console.log('❌ No authenticated user');
            const storedUser = JSON.parse(localStorage.getItem('user'));
            if (storedUser) {
              this.currentUser = storedUser;
              console.log('🔄 Using stored user:', storedUser);
            }
          }
          resolve();
        });
      });
    },

    // Check if notification is a booking type
    isBookingNotification(notification) {
      return notification.type.includes('booking') || 
             notification.title.toLowerCase().includes('booking') ||
             notification.type === 'approved' || 
             notification.type === 'declined' ||
             notification.type === 'completed' ||
             (notification.bookingId && !this.isPaymentNotification(notification));
    },

    // Check if notification is a payment type
    isPaymentNotification(notification) {
      return notification.type.includes('payment') || 
             notification.title.toLowerCase().includes('payment') ||
             notification.type === 'paid' ||
             notification.type === 'marked_as_paid' ||
             notification.paymentData;
    },

    loadViewedNotifications() {
      // Load viewed notifications from localStorage
      const viewed = localStorage.getItem('viewedNotifications');
      if (viewed) {
        const parsed = JSON.parse(viewed);
        this.viewedNotifications = {
          bookings: new Set(parsed.bookings || []),
          payments: new Set(parsed.payments || [])
        };
        console.log('📖 Loaded viewed notifications:', this.viewedNotifications);
      }
    },

    saveViewedNotifications() {
      // Save viewed notifications to localStorage
      const dataToSave = {
        bookings: [...this.viewedNotifications.bookings],
        payments: [...this.viewedNotifications.payments]
      };
      localStorage.setItem('viewedNotifications', JSON.stringify(dataToSave));
      console.log('💾 Saved viewed notifications:', dataToSave);
    },

    setupRealTimeListener() {
      try {
        if (!this.currentUser) {
          console.error('No user available for notifications');
          this.loading = false;
          return;
        }

        console.log('Setting up notifications listener for:', {
          uid: this.currentUser.uid,
          email: this.currentUser.email
        });
        
        const notificationsQuery = query(
          collection(db, 'notifications'),
          orderBy('createdAt', 'desc')
        );

        this.unsubscribe = onSnapshot(notificationsQuery, 
          (snapshot) => {
            console.log('All notifications snapshot received:', snapshot.docs.length);
            
            const allNotifications = snapshot.docs.map(doc => {
              const data = doc.data();
              return {
                id: doc.id,
                ...data,
                isRead: data.isRead === true
              };
            });

            this.notifications = allNotifications.filter(notification => {
              const matchesUID = notification.userId === this.currentUser.uid;
              const matchesEmail = notification.userId === this.currentUser.email;
              return matchesUID || matchesEmail;
            });

            console.log('✅ Filtered notifications loaded:', this.notifications.length);
            
            // Auto-mark all as read in Firebase
            this.markAllAsRead();
            
            this.loading = false;
            this.updateTabTitle();
            this.updateNotificationCounts();

          },
          (error) => {
            console.error('❌ Error in notifications listener:', error);
            this.loading = false;
            this.notifications = [];
          }
        );

      } catch (error) {
        console.error('💥 Error setting up notifications listener:', error);
        this.loading = false;
      }
    },

    updateNotificationCounts() {
      // Update localStorage with current counts for other components to read
      const notificationData = {
        bookings: this.unreadBookingsCount,
        payments: this.unreadPaymentsCount,
        lastUpdated: new Date().toISOString()
      };
      localStorage.setItem('notificationCounts', JSON.stringify(notificationData));
      
      console.log('📊 Notification counts updated:', notificationData);
    },

    updateTabTitle() {
      const totalUnread = this.unreadBookingsCount + this.unreadPaymentsCount;
      if (totalUnread > 0) {
        document.title = `(${totalUnread}) Notifications - KareBook`;
      } else {
        document.title = 'Notifications - KareBook';
      }
    },

    markAllNotificationsAsViewed() {
      // Mark all current notifications as viewed
      this.notifications.forEach(notification => {
        if (this.isBookingNotification(notification)) {
          this.viewedNotifications.bookings.add(notification.id);
        }
        if (this.isPaymentNotification(notification)) {
          this.viewedNotifications.payments.add(notification.id);
        }
      });
      this.saveViewedNotifications();
      this.updateNotificationCounts();
      console.log('👀 Marked all notifications as viewed');
    },

    getNotificationIcon(type) {
      const icons = {
        'booking_created': 'fas fa-calendar-plus',
        'booking_confirmed': 'fas fa-check-circle',
        'booking_declined': 'fas fa-times-circle',
        'payment_confirmed': 'fas fa-credit-card',
        'delivery_started': 'fas fa-truck',
        'booking_completed': 'fas fa-flag-checkered',
        'marked_as_paid': 'fas fa-money-bill-wave',
        'approved': 'fas fa-check-circle',
        'declined': 'fas fa-times-circle',
        'paid': 'fas fa-credit-card',
        'completed': 'fas fa-flag-checkered',
        'reminder': 'fas fa-bell',
        'info': 'fas fa-info-circle',
        'success': 'fas fa-check-circle',
        'error': 'fas fa-exclamation-circle'
      };
      return icons[type] || 'fas fa-bell';
    },

    formatNotificationType(type) {
      const types = {
        'booking_created': 'Booking',
        'booking_confirmed': 'Confirmation',
        'booking_declined': 'Update',
        'payment_confirmed': 'Payment',
        'delivery_started': 'Delivery',
        'booking_completed': 'Completion',
        'marked_as_paid': 'Payment',
        'approved': 'Approval',
        'declined': 'Update',
        'paid': 'Payment',
        'completed': 'Completion',
        'reminder': 'Reminder',
        'info': 'Information',
        'success': 'Success',
        'error': 'Alert'
      };
      return types[type] || 'Notification';
    },

    async markAllAsRead() {
      try {
        const unreadNotifications = this.notifications.filter(n => !n.isRead);
        
        if (unreadNotifications.length === 0) return;

        const batch = writeBatch(db);
        
        unreadNotifications.forEach(notification => {
          const notificationRef = doc(db, 'notifications', notification.id);
          batch.update(notificationRef, { isRead: true });
        });

        await batch.commit();

        // Update local state
        this.notifications.forEach(notification => {
          if (!notification.isRead) {
            notification.isRead = true;
          }
        });

        console.log(`✅ Marked ${unreadNotifications.length} notifications as read`);

      } catch (error) {
        console.error('Error marking all notifications as read:', error);
      }
    },

    async deleteNotification(notification) {
      try {
        if (confirm('Are you sure you want to delete this notification?')) {
          await deleteDoc(doc(db, 'notifications', notification.id));
          
          // Remove from local state and viewed sets
          this.notifications = this.notifications.filter(n => n.id !== notification.id);
          this.viewedNotifications.bookings.delete(notification.id);
          this.viewedNotifications.payments.delete(notification.id);
          this.saveViewedNotifications();
          this.updateNotificationCounts();
          
          console.log('🗑️ Notification deleted:', notification.id);
        }
      } catch (error) {
        console.error('Error deleting notification:', error);
      }
    },

    markBookingsAsViewed() {
      console.log('📘 Marking all booking notifications as viewed...');
      
      // Add all current booking notifications to viewed set
      this.notifications.forEach(notification => {
        if (this.isBookingNotification(notification)) {
          this.viewedNotifications.bookings.add(notification.id);
        }
      });
      
      this.saveViewedNotifications();
      this.updateNotificationCounts();
      
      console.log('✅ Bookings marked as viewed. Count:', this.viewedNotifications.bookings.size);
      console.log('📊 Current unread bookings count:', this.unreadBookingsCount);
    },

    markPaymentsAsViewed() {
      console.log('💰 Marking all payment notifications as viewed...');
      
      // Add all current payment notifications to viewed set
      this.notifications.forEach(notification => {
        if (this.isPaymentNotification(notification)) {
          this.viewedNotifications.payments.add(notification.id);
        }
      });
      
      this.saveViewedNotifications();
      this.updateNotificationCounts();
      
      console.log('✅ Payments marked as viewed. Count:', this.viewedNotifications.payments.size);
      console.log('📊 Current unread payments count:', this.unreadPaymentsCount);
    },

    getTimestamp(timestamp) {
      if (!timestamp) return new Date(0).getTime();
      if (timestamp.toDate) return timestamp.toDate().getTime();
      if (typeof timestamp === 'string') return new Date(timestamp).getTime();
      return new Date(timestamp).getTime();
    },

    formatTimeAgo(timestamp) {
      if (!timestamp) return 'Recently';
      
      try {
        const date = this.getTimestamp(timestamp);
        const now = new Date().getTime();
        const diffInSeconds = Math.floor((now - date) / 1000);
        
        if (diffInSeconds < 60) return 'Just now';
        if (diffInSeconds < 3600) {
          const mins = Math.floor(diffInSeconds / 60);
          return `${mins} minute${mins > 1 ? 's' : ''} ago`;
        }
        if (diffInSeconds < 86400) {
          const hours = Math.floor(diffInSeconds / 3600);
          return `${hours} hour${hours > 1 ? 's' : ''} ago`;
        }
        if (diffInSeconds < 604800) {
          const days = Math.floor(diffInSeconds / 86400);
          return `${days} day${days > 1 ? 's' : ''} ago`;
        }
        
        const notificationDate = new Date(date);
        return notificationDate.toLocaleDateString('en-US', {
          month: 'short',
          day: 'numeric',
          year: notificationDate.getFullYear() !== new Date().getFullYear() ? 'numeric' : undefined
        });
        
      } catch (error) {
        return 'Recently';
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

    logout() {
      if (this.unsubscribe) {
        this.unsubscribe();
      }
      localStorage.removeItem("isLoggedIn");
      localStorage.removeItem("userRole");
      localStorage.removeItem("userUID");
      localStorage.removeItem("uid");
      localStorage.removeItem("userId");
      localStorage.removeItem("notificationCounts");
      localStorage.removeItem("viewedNotifications");
      window.location.href = "/";
    },
  },

  beforeUnmount() {
    if (this.unsubscribe) {
      this.unsubscribe();
    }
    // Remove event listener when component is destroyed
    document.removeEventListener('click', this.closeMobileMenuOnClickOutside);
    document.title = 'KareBook';
  }
};
</script>

<style scoped>
/* ===== GLOBAL STYLES ===== */
.notifications-page {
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

.logo-img {
  height: 80px;
}

.logo-text {
  font-family: "Montserrat", sans-serif;
  color: #fff;
  font-size: 1.8rem;
  font-weight: 700;
}

/* ===== BURGER MENU ===== */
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
  z-index: 1002;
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

/* ===== NAVIGATION LINKS ===== */
.nav-links {
  display: flex;
  align-items: center;
  gap: 0.8rem;
}

.nav-btn {
  position: relative;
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

/* ===== NOTIFICATION BADGES IN NAVIGATION ===== */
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
  font-weight: bold;
  display: flex;
  align-items: center;
  justify-content: center;
  border: 2px solid #624d8f;
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0% {
    transform: scale(1);
    box-shadow: 0 0 0 0 rgba(239, 68, 68, 0.7);
  }
  50% {
    transform: scale(1.05);
    box-shadow: 0 0 0 5px rgba(239, 68, 68, 0);
  }
  100% {
    transform: scale(1);
    box-shadow: 0 0 0 0 rgba(239, 68, 68, 0);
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
  flex-direction: column;
  align-items: flex-start;
}

.page-title {
  font-size: 2rem;
  font-weight: 800;
  color: #624d8f;
  margin-bottom: 0.5rem;
  font-family: "Montserrat", sans-serif;
}

.page-subtitle {
  font-size: 1.1rem;
  color: #8f6ca3;
  font-weight: 500;
  margin-bottom: 1rem;
  order: 1;
}

/* ===== LOADING & EMPTY STATES ===== */
.loading-container {
  text-align: center;
  padding: 3rem;
  color: #6b7280;
  background: #ffffff;
  border-radius: 16px;
  font-size: 1.1rem;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
  border: 1px solid #e5e7eb;
}

.loading-container i {
  font-size: 2rem;
  margin-bottom: 1rem;
  color: #624d8f;
}

.empty-state {
  text-align: center;
  padding: 3rem;
  color: #6b7280;
  background: #ffffff;
  border-radius: 16px;
  border: 2px dashed #e5e7eb;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
}

.empty-icon {
  font-size: 3rem;
  color: #d1d5db;
  margin-bottom: 1rem;
}

.empty-state h3 {
  color: #6b7280;
  margin-bottom: 0.5rem;
  font-weight: 600;
}

.empty-subtitle {
  color: #9ca3af;
  font-size: 0.9rem;
  margin-top: 0.5rem;
}

/* ===== NOTIFICATIONS CONTAINER ===== */
.notifications-container {
  background: #fff;
  border-radius: 16px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
  overflow: hidden;
  border: 1px solid #e5e7eb;
}

/* ===== FILTER TABS ===== */
.filter-tabs {
  display: flex;
  padding: 1.5rem 1.5rem 0;
  border-bottom: 1px solid #e5e7eb;
  gap: 0.5rem;
  flex-wrap: wrap;
  background: #f9fafb;
}

.filter-tab {
  position: relative;
  padding: 0.75rem 1.25rem;
  border: 1px solid #e5e7eb;
  background: white;
  border-radius: 8px;
  cursor: pointer;
  font-size: 0.85rem;
  font-weight: 500;
  color: #6b7280;
  transition: all 0.3s ease;
}

.filter-tab.active {
  background: #624d8f;
  color: white;
  border-color: #624d8f;
}

.filter-tab:hover:not(.active) {
  background: #f9fafb;
  border-color: #d1d5db;
  transform: translateY(-1px);
}

/* ===== NOTIFICATIONS LIST ===== */
.notifications-list {
  max-height: 600px;
  overflow-y: auto;
}

/* ===== NOTIFICATION CARD ===== */
.notification-card {
  display: flex;
  align-items: flex-start;
  gap: 1rem;
  padding: 1.5rem;
  border-bottom: 1px solid #f3f4f6;
  transition: all 0.3s ease;
  cursor: pointer;
  position: relative;
}

.notification-card:hover {
  background: #f9fafb;
  transform: translateY(-1px);
}

.notification-card.unread {
  background: rgba(98, 77, 143, 0.05);
  border-left: 4px solid #624d8f;
}

.notification-card:last-child {
  border-bottom: none;
}

/* Notification Icon */
.notification-icon {
  width: 48px;
  height: 48px;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.2rem;
  flex-shrink: 0;
}

/* Notification Types */
.notification-card.booking_created .notification-icon {
  background: rgba(245, 158, 11, 0.1);
  color: #d97706;
}

.notification-card.booking_confirmed .notification-icon,
.notification-card.approved .notification-icon {
  background: rgba(5, 150, 105, 0.1);
  color: #059669;
}

.notification-card.booking_declined .notification-icon,
.notification-card.declined .notification-icon {
  background: rgba(220, 38, 38, 0.1);
  color: #dc2626;
}

.notification-card.payment_confirmed .notification-icon,
.notification-card.paid .notification-icon,
.notification-card.marked_as_paid .notification-icon {
  background: rgba(37, 99, 235, 0.1);
  color: #1d4ed8;
}

.notification-card.delivery_started .notification-icon {
  background: rgba(124, 58, 237, 0.1);
  color: #7c3aed;
}

.notification-card.booking_completed .notification-icon,
.notification-card.completed .notification-icon {
  background: rgba(190, 24, 93, 0.1);
  color: #be185d;
}

.notification-card.reminder .notification-icon {
  background: rgba(245, 158, 11, 0.1);
  color: #d97706;
}

.notification-card.info .notification-icon {
  background: rgba(98, 77, 143, 0.1);
  color: #624d8f;
}

.notification-card.success .notification-icon {
  background: rgba(5, 150, 105, 0.1);
  color: #059669;
}

.notification-card.error .notification-icon {
  background: rgba(220, 38, 38, 0.1);
  color: #dc2626;
}

/* Notification Content */
.notification-content {
  flex: 1;
  min-width: 0;
}

.notification-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 0.5rem;
  gap: 1rem;
}

.notification-title {
  font-weight: 600;
  color: #1f2937;
  font-size: 1rem;
  margin: 0;
  line-height: 1.4;
}

.notification-time {
  color: #9ca3af;
  font-size: 0.8rem;
  font-weight: 500;
  white-space: nowrap;
}

.notification-message {
  color: #6b7280;
  font-size: 0.9rem;
  line-height: 1.5;
  margin-bottom: 0.75rem;
}

.notification-meta {
  display: flex;
  gap: 0.75rem;
  align-items: center;
  flex-wrap: wrap;
}

.notification-booking {
  color: #6b7280;
  font-size: 0.8rem;
  background: #f3f4f6;
  padding: 0.25rem 0.5rem;
  border-radius: 6px;
  font-weight: 500;
}

.notification-type-badge {
  font-size: 0.7rem;
  padding: 0.2rem 0.5rem;
  border-radius: 12px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

/* Type-specific badge colors */
.notification-card.booking_created .notification-type-badge,
.notification-card.booking_confirmed .notification-type-badge,
.notification-card.approved .notification-type-badge {
  background: rgba(5, 150, 105, 0.1);
  color: #065f46;
}

.notification-card.booking_declined .notification-type-badge,
.notification-card.declined .notification-type-badge {
  background: rgba(220, 38, 38, 0.1);
  color: #991b1b;
}

.notification-card.payment_confirmed .notification-type-badge,
.notification-card.paid .notification-type-badge {
  background: rgba(37, 99, 235, 0.1);
  color: #1e40af;
}

.notification-card.delivery_started .notification-type-badge {
  background: rgba(124, 58, 237, 0.1);
  color: #6b21a8;
}

.notification-card.booking_completed .notification-type-badge,
.notification-card.completed .notification-type-badge {
  background: rgba(190, 24, 93, 0.1);
  color: #9d174d;
}

.notification-card.info .notification-type-badge {
  background: rgba(98, 77, 143, 0.1);
  color: #624d8f;
}

/* Payment Preview */
.payment-preview {
  background: rgba(37, 99, 235, 0.05);
  border: 1px solid rgba(37, 99, 235, 0.2);
  border-radius: 8px;
  padding: 0.75rem;
  margin-top: 0.75rem;
}

.payment-info {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 0.25rem;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.payment-info strong {
  color: #1e40af;
  font-size: 0.9rem;
}

.payment-info span {
  color: #2563eb;
  font-weight: 500;
  font-size: 0.8rem;
}

.payment-machine {
  color: #475569;
  font-size: 0.8rem;
  font-weight: 500;
}

/* Booking Preview */
.booking-preview {
  background: rgba(98, 77, 143, 0.05);
  border: 1px solid rgba(98, 77, 143, 0.2);
  border-radius: 8px;
  padding: 0.75rem;
  margin-top: 0.75rem;
}

.booking-info {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 0.25rem;
}

.booking-info strong {
  color: #624d8f;
  font-size: 0.9rem;
}

.booking-info span {
  color: #059669;
  font-weight: 600;
  font-size: 0.9rem;
}

.booking-dates {
  color: #6b7280;
  font-size: 0.8rem;
}

/* Notification Actions */
.notification-actions {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.delete-btn {
  width: 32px;
  height: 32px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s ease;
  opacity: 0;
  background: #ef4444;
  color: white;
}

.notification-card:hover .delete-btn {
  opacity: 1;
}

.delete-btn:hover {
  background: #dc2626;
  transform: scale(1.1);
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

/* ===== RESPONSIVE DESIGN ===== */

/* Tablet and Mobile Styles */
@media (max-width: 900px) {
  .header {
    padding: 0.6rem 1rem;
  }

  /* Burger Menu */
  .burger-menu {
    display: flex;
  }

  /* Mobile Navigation */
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
    z-index: 1003;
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

  /* Box Layout for Mobile Nav */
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
    margin: 8px 0;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
    cursor: pointer;
    z-index: 1004;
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

  /* Main Content Adjustments */
  .main {
    margin-top: 100px;
    padding: 0 1rem;
    max-width: 100%;
    width: 100%;
  }

  .page-title {
    font-size: 1.5rem;
    text-align: center;
    margin-top: 20px;
  }

  .page-subtitle {
    font-size: 1rem;
    text-align: center;
    margin-top: -5px;
  }

  /* Filter Tabs */
  .filter-tabs {
    padding: 1rem 1rem 0;
    justify-content: center;
  }

  .filter-tab {
    padding: 0.6rem 1rem;
    font-size: 0.8rem;
  }

  /* Notification Card */
  .notification-card {
    padding: 1rem;
    gap: 0.75rem;
  }

  .notification-header {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.5rem;
  }

  .notification-title {
    font-size: 0.95rem;
  }

  .notification-message {
    font-size: 0.85rem;
  }

  .notification-icon {
    width: 40px;
    height: 40px;
    font-size: 1rem;
  }

  /* Payment and Booking Previews */
  .payment-info,
  .booking-info {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.25rem;
  }

  .delete-btn {
    opacity: 1; /* Always show on mobile for better UX */
  }
}

/* Small Mobile Devices */
@media (max-width: 480px) {
  .header {
    padding: 0.6rem 1rem;
  }

  .logo-img {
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

  .main {
    margin-top: 90px;
    padding: 0 0.5rem;
  }

  .page-title {
    font-size: 1.3rem;
  }

  .page-subtitle {
    font-size: 0.9rem;
    margin-top: -5px;
  }

  /* Filter Tabs */
  .filter-tabs {
    flex-direction: column;
    align-items: center;
    gap: 0.5rem;
  }

  .filter-tab {
    width: 200px;
    text-align: center;
  }

  /* Notification Card */
  .notification-card {
    flex-direction: column;
    gap: 0.75rem;
  }

  .notification-icon {
    align-self: flex-start;
  }

  .notification-actions {
    flex-direction: row;
    align-self: flex-end;
    width: 100%;
    justify-content: flex-end;
  }

  .notification-meta {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.5rem;
  }

  /* Empty State */
  .empty-state {
    padding: 2rem 1rem;
  }

  .empty-icon {
    font-size: 2.5rem;
  }

  .footer {
    padding: 1rem;
    font-size: 0.8rem;
  }
}

/* Tablet Devices */
@media (min-width: 901px) and (max-width: 1024px) {
  .nav-btn {
    padding: 10px 20px;
    font-size: 0.9rem;
  }

  .main {
    padding: 0 1.5rem;
  }

  .notifications-list {
    max-height: 500px;
  }
}

/* Large Desktop Screens */
@media (min-width: 1400px) {
  .main {
    max-width: 95%;
    padding: 0 3rem;
  }
}

@media (min-width: 1600px) {
  .main {
    max-width: 98%;
  }
}

/* Touch-friendly Improvements */
@media (hover: none) and (pointer: coarse) {
  .nav-btn:hover,
  .notification-card:hover,
  .filter-tab:hover {
    transform: none;
  }

  .nav-btn:active,
  .notification-card:active,
  .filter-tab:active {
    transform: scale(0.98);
  }

  .delete-btn {
    min-width: 44px;
    min-height: 44px;
  }
}

/* Smooth transitions */
.nav-btn, .burger-menu, .notification-card, .filter-tab, .delete-btn {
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
button:focus-visible {
  outline: 2px solid #624d8f;
  outline-offset: 2px;
}
</style>