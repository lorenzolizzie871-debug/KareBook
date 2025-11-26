<template>
  <div class="profile-page">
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
          <button class="logout-btn" @click="logout">Logout</button>
        </div>
      </nav>
    </header>

    <!-- ===== MAIN CONTENT ===== -->
    <main class="main">
      <div class="content-header">
        <div class="header-top">
          <div class="header-text">
            <h1 class="page-title">Profile</h1>
            <p class="page-subtitle">Manage your account details and track your loyalty level</p>
          </div>
          
          <!-- System Feedback Button - Moved to top right -->
          <button class="system-feedback-btn" @click="openSystemFeedbackModal">
            <i class="fas fa-comment-dots"></i>
            Send System Feedback
          </button>
        </div>
      </div>

      <div class="profile-container">
        <!-- Profile Information -->
        <div class="card profile-info">
          <div class="card-header">
            <h2 class="card-title">Profile Information</h2>
          </div>
          
          <div class="profile-content">
            <div class="profile-avatar-section">
              <div class="profile-avatar">
                <i class="fas fa-user-circle"></i>
              </div>
              <h3 class="user-name">{{ user.name }}</h3>
              <p class="member-since">Member since {{ formatDate(user.createdAt) }}</p>
            </div>

            <div class="profile-details-grid">
              <div class="detail-item">
                <div class="detail-icon">
                  <i class="fas fa-envelope"></i>
                </div>
                <div class="detail-content">
                  <label>Email Address</label>
                  <p>{{ user.email }}</p>
                </div>
              </div>

              <div class="detail-item">
                <div class="detail-icon">
                  <i class="fas fa-phone"></i>
                </div>
                <div class="detail-content">
                  <label>Phone Number</label>
                  <p>{{ user.phone }}</p>
                </div>
              </div>

              <div class="detail-item">
                <div class="detail-icon">
                  <i class="fas fa-map-marker-alt"></i>
                </div>
                <div class="detail-content">
                  <label>Delivery Address</label>
                  <p>{{ user.address }}</p>
                </div>
              </div>
            </div>

            <div class="edit-btn-container">
              <button class="edit-btn" @click="openEditModal">
                <i class="fas fa-edit"></i> Edit Profile
              </button>
            </div>
          </div>
        </div>

        <!-- Wallet Balance -->
        <div class="card wallet-balance">
          <div class="card-header">
            <h2 class="card-title">Wallet Balance</h2>
            <button class="wallet-history-btn" @click="openWalletHistory">
              <i class="fas fa-history"></i> History
            </button>
          </div>
          
          <div class="wallet-content">
            <div class="balance-display">
              <div class="balance-amount">₱{{ wallet.balance }}</div>
              <p class="balance-label">Available Balance</p>
            </div>
            
            <div class="wallet-stats">
              <div class="wallet-stat">
                <span class="stat-value">₱{{ wallet.totalEarned }}</span>
                <span class="stat-label">Total Earned</span>
              </div>
              <div class="wallet-stat">
                <span class="stat-value">₱{{ wallet.totalSpent }}</span>
                <span class="stat-label">Total Spent</span>
              </div>
            </div>

            <!-- Quick Actions -->
            <div class="wallet-actions">
              <button class="wallet-action-btn" @click="useWalletForBooking">
                <i class="fas fa-shopping-cart"></i>
                Use for Booking
              </button>
              <button class="wallet-action-btn secondary" @click="viewWalletDetails">
                <i class="fas fa-info-circle"></i>
                View Details
              </button>
            </div>
          </div>
        </div>

        <!-- Loyalty Level -->
        <div class="card loyalty-level">
          <h2 class="card-title">Loyalty Level</h2>
          <p class="card-subtitle">Claim your rewards to use them on bookings</p>

          <div class="loyalty-content">
            <div class="loyalty-header">
              <div class="badge" :class="userLoyalty.level.toLowerCase()">
                <i class="fas fa-medal"></i>
              </div>
              <div class="loyalty-info">
                <p class="loyalty-rank">{{ userLoyalty.level }}</p>
                <p class="loyalty-bookings">{{ completedBookings }} Completed Bookings</p>
                
                <!-- ACTIVE DISCOUNT DISPLAY -->
                <div class="discount-breakdown">
                  <p class="loyalty-discount">
                    Active Discount: <strong>{{ userLoyalty.activeDiscount }}%</strong>
                  </p>
                  <div class="discount-sources" v-if="hasMultipleDiscounts">
                    <small>
                      (Loyalty: {{ userLoyalty.loyaltyDiscount }}% 
                      <span v-if="activeVoucher"> + Voucher: {{ activeVoucher.discount }}%</span>)
                    </small>
                  </div>
                </div>

                <!-- CLAIM BUTTON FOR NEXT LEVEL -->
                <div v-if="canClaimNextLevel" class="claim-section">
                  <button class="claim-btn" @click="claimLoyaltyReward">
                    <i class="fas fa-gift"></i> 
                    Claim {{ nextReward.level }} ({{ nextReward.discount }}% Discount)
                  </button>
                  <small class="claim-hint">You've unlocked the next level! Claim your reward.</small>
                </div>
              </div>
            </div>
            
            <div class="progress-section">
              <div class="progress-bar">
                <div
                  class="progress-fill"
                  :style="{ width: userLoyalty.progress + '%' }"
                ></div>
              </div>
              <p class="bookings-left">
                {{ userLoyalty.bookingsLeft }} more bookings to reach {{ userLoyalty.nextLevel }}
              </p>
            </div>

            <div class="loyalty-stats">
              <div class="stat">
                <span class="stat-value">{{ completedBookings }}</span>
                <span class="stat-label">Total Bookings</span>
              </div>
              <div class="stat">
                <span class="stat-value">{{ userLoyalty.activeDiscount }}%</span>
                <span class="stat-label">Active Discount</span>
              </div>
              <div class="stat">
                <span class="stat-value">{{ userLoyalty.bookingsLeft }}</span>
                <span class="stat-label">To Next Level</span>
              </div>
            </div>
          </div>
        </div>

        <!-- Active Discounts -->
        <div class="card active-discounts">
          <h2 class="card-title">Active Discounts</h2>
          <p class="card-subtitle">Discounts that will be applied to your next booking</p>

          <div class="discounts-list">
            <!-- Loyalty Discount -->
            <div class="discount-item loyalty-discount">
              <div class="discount-icon">
                <i class="fas fa-medal"></i>
              </div>
              <div class="discount-details">
                <h4>Loyalty Discount</h4>
                <p class="discount-description">{{ userLoyalty.level }} Member</p>
                <span class="discount-value">{{ userLoyalty.loyaltyDiscount }}% OFF</span>
              </div>
              <div class="discount-status">
                <span class="status-active">Active</span>
              </div>
            </div>

            <!-- Voucher Discount -->
            <div v-if="activeVoucher" class="discount-item voucher-discount">
              <div class="discount-icon">
                <i class="fas fa-ticket-alt"></i>
              </div>
              <div class="discount-details">
                <h4>Voucher: {{ activeVoucher.code }}</h4>
                <p class="discount-description">{{ activeVoucher.description }}</p>
                <span class="discount-value">{{ activeVoucher.discount }}% OFF</span>
                <div class="discount-validity">
                  Valid until {{ formatDate(activeVoucher.validUntil) }}
                </div>
              </div>
              <div class="discount-actions">
                <button class="remove-btn" @click="removeVoucher">
                  <i class="fas fa-times"></i>
                </button>
              </div>
            </div>

            <!-- Total Discount -->
            <div class="discount-total" v-if="hasMultipleDiscounts">
              <div class="total-label">Total Combined Discount</div>
              <div class="total-value">{{ userLoyalty.activeDiscount }}% OFF</div>
              <small>Applied automatically to your bookings</small>
            </div>
          </div>
        </div>

        <!-- Vouchers Section -->
        <div class="card vouchers">
          <div class="card-header">
            <h2 class="card-title">Available Vouchers</h2>
            <button class="add-voucher-btn" @click="openVoucherModal">
              <i class="fas fa-plus"></i> Add Voucher
            </button>
          </div>
          <p class="card-subtitle">Apply voucher codes for additional discounts</p>

          <div class="vouchers-list">
            <!-- Available Vouchers -->
            <div v-for="voucher in availableVouchers" 
                 :key="voucher.id"
                 class="voucher-item available">
              <div class="voucher-icon">
                <i class="fas fa-tag"></i>
              </div>
              <div class="voucher-details">
                <h4>{{ voucher.code }}</h4>
                <p class="voucher-description">{{ voucher.description }}</p>
                <span class="voucher-discount">{{ voucher.discount }}% Discount</span>
                <div class="voucher-validity">
                  Valid until {{ formatDate(voucher.validUntil) }}
                </div>
              </div>
              <div class="voucher-actions">
                <button class="apply-btn" @click="applyVoucher(voucher)">
                  Apply
                </button>
              </div>
            </div>

            <!-- No Vouchers -->
            <div v-if="availableVouchers.length === 0" class="no-vouchers">
              <i class="fas fa-ticket-alt"></i>
              <p>No vouchers available</p>
              <small>Add a voucher code to get extra discounts</small>
            </div>
          </div>
        </div>

        <!-- Rewards Section -->
        <div class="card rewards">
          <h2 class="card-title">Loyalty Rewards</h2>
          <p class="card-subtitle">Claim rewards when you reach new levels</p>

          <div class="rewards-list">
            <div 
              v-for="reward in loyaltyRewards" 
              :key="reward.level"
              class="reward-item"
              :class="{ 
                'active': userLoyalty.level === reward.level,
                'achieved': completedBookings >= reward.bookingsRequired,
                'claimable': completedBookings >= reward.bookingsRequired && !reward.claimed
              }"
            >
              <div class="reward-icon" :class="reward.level.toLowerCase()">
                <i :class="reward.icon"></i>
              </div>
              <div class="reward-details">
                <h4>{{ reward.level }}</h4>
                <p class="reward-requirement">{{ reward.bookingsRequired }} Completed Bookings</p>
                <span class="reward-discount">{{ reward.discount }}% Discount</span>
                <ul class="reward-benefits">
                  <li v-for="benefit in reward.benefits" :key="benefit">
                    {{ benefit }}
                  </li>
                </ul>
              </div>
              <div class="reward-status">
                <!-- Current Level -->
                <span v-if="userLoyalty.level === reward.level" class="current">
                  <i class="fas fa-check"></i> Active
                </span>
                
                <!-- Claimable -->
                <span v-else-if="completedBookings >= reward.bookingsRequired && !reward.claimed" 
                      class="claimable">
                  <button class="claim-reward-btn" @click="claimSpecificReward(reward)">
                    Claim Reward
                  </button>
                </span>
                
                <!-- Achieved but already claimed -->
                <span v-else-if="completedBookings >= reward.bookingsRequired" class="achieved">
                  <i class="fas fa-check-circle"></i> Claimed
                </span>
                
                <!-- Not yet achieved -->
                <span v-else class="pending">
                  Need {{ reward.bookingsRequired - completedBookings }} more bookings
                </span>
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

    <!-- ===== EDIT PROFILE MODAL ===== -->
    <div v-if="showEditModal" class="modal-overlay" @click="closeModal">
      <div class="modal-content" @click.stop>
        <div class="modal-header">
          <h2>Edit Profile</h2>
          <button class="close-btn" @click="closeModal">&times;</button>
        </div>
        
        <div class="modal-body">
          <div class="form-row">
            <div class="form-group">
              <label>First Name</label>
              <input v-model="editData.firstName" placeholder="First Name" />
            </div>
            <div class="form-group">
              <label>Last Name</label>
              <input v-model="editData.lastName" placeholder="Last Name" />
            </div>
          </div>
          
          <div class="form-group">
            <label>Email Address</label>
            <input v-model="editData.email" placeholder="Email" type="email" />
          </div>
          
          <div class="form-group">
            <label>Phone Number</label>
            <input v-model="editData.phone" placeholder="Phone Number" />
          </div>
          
          <div class="form-group">
            <label>Delivery Address</label>
            <textarea v-model="editData.address" placeholder="Complete delivery address" rows="3"></textarea>
          </div>

          <div class="password-section">
            <h4>Change Password</h4>
            <div class="form-row">
              <div class="form-group">
                <label>New Password</label>
                <input
                  type="password"
                  v-model="editData.newPassword"
                  placeholder="New Password"
                />
              </div>
              <div class="form-group">
                <label>Confirm Password</label>
                <input
                  type="password"
                  v-model="editData.confirmPassword"
                  placeholder="Confirm New Password"
                />
              </div>
            </div>
          </div>

          <div class="modal-actions">
            <button class="save-btn" @click="saveProfile">Save Changes</button>
            <button class="cancel-btn" @click="closeModal">Cancel</button>
          </div>
        </div>
      </div>
    </div>

    <!-- ===== ADD VOUCHER MODAL ===== -->
    <div v-if="showVoucherModal" class="modal-overlay" @click="closeVoucherModal">
      <div class="modal-content" @click.stop>
        <div class="modal-header">
          <h2>Add Voucher Code</h2>
          <button class="close-btn" @click="closeVoucherModal">&times;</button>
        </div>
        
        <div class="modal-body">
          <div class="form-group">
            <label>Voucher Code</label>
            <input 
              v-model="voucherCode" 
              placeholder="Enter voucher code" 
              @keyup.enter="validateVoucher"
            />
            <small class="voucher-hint">Enter your voucher code to redeem discount</small>
          </div>

          <div v-if="voucherValidation" class="voucher-validation">
            <div v-if="voucherValidation.valid" class="validation-success">
              <i class="fas fa-check-circle"></i>
              <div class="validation-details">
                <h4>Valid Voucher!</h4>
                <p>{{ voucherValidation.voucher.description }}</p>
                <span class="voucher-discount-badge">
                  {{ voucherValidation.voucher.discount }}% Discount
                </span>
                <small>Valid until {{ formatDate(voucherValidation.voucher.validUntil) }}</small>
              </div>
            </div>
            <div v-else class="validation-error">
              <i class="fas fa-exclamation-circle"></i>
              <div class="validation-details">
                <h4>Invalid Voucher</h4>
                <p>{{ voucherValidation.message }}</p>
              </div>
            </div>
          </div>

          <div class="modal-actions">
            <button 
              class="save-btn" 
              @click="validateVoucher"
              :disabled="!voucherCode"
            >
              Validate Voucher
            </button>
            <button 
              class="apply-btn" 
              @click="applyValidatedVoucher"
              :disabled="!voucherValidation?.valid"
              v-if="voucherValidation"
            >
              Apply Voucher
            </button>
            <button class="cancel-btn" @click="closeVoucherModal">Cancel</button>
          </div>
        </div>
      </div>
    </div>

    <!-- ===== WALLET HISTORY MODAL ===== -->
    <div v-if="showWalletHistory" class="modal-overlay" @click="closeWalletHistory">
      <div class="modal-content wallet-history-modal" @click.stop>
        <div class="modal-header">
          <h2>Wallet History</h2>
          <button class="close-btn" @click="closeWalletHistory">&times;</button>
        </div>
        
        <div class="modal-body">
          <div class="transactions-list">
            <div 
              v-for="transaction in walletTransactions" 
              :key="transaction.id"
              class="transaction-item"
              :class="transaction.type"
            >
              <div class="transaction-icon">
                <i :class="getTransactionIcon(transaction.type)"></i>
              </div>
              <div class="transaction-details">
                <h4>{{ transaction.description }}</h4>
                <p class="transaction-date">{{ formatTimestamp(transaction.createdAt) }}</p>
                <span v-if="transaction.bookingId" class="transaction-booking">
                  Booking: {{ getBookingMachineName(transaction.bookingId) }}
                </span>
              </div>
              <div class="transaction-amount" :class="transaction.type">
                {{ transaction.type === 'refund' ? '+' : '-' }}₱{{ transaction.amount }}
              </div>
            </div>

            <div v-if="walletTransactions.length === 0" class="no-transactions">
              <i class="fas fa-wallet"></i>
              <p>No transactions yet</p>
              <small>Your wallet transactions will appear here</small>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- ===== SYSTEM FEEDBACK MODAL ===== -->
    <div v-if="showSystemFeedbackModal" class="modal-overlay" @click="closeSystemFeedbackModal">
      <div class="modal-content feedback-modal" @click.stop>
        <div class="modal-header">
          <h2>Send System Feedback</h2>
          <button class="close-btn" @click="closeSystemFeedbackModal">&times;</button>
        </div>
        
        <div class="modal-body">
          <div class="feedback-form">
            <div class="user-info">
              <h4>Your Feedback</h4>
              <p>We value your opinion! Help us improve KareBook by sharing your experience.</p>
            </div>

            <!-- Star Rating -->
            <div class="rating-section">
              <p>How would you rate your overall experience with KareBook?</p>
              <div class="stars-rating">
                <span 
                  v-for="star in 5" 
                  :key="star" 
                  class="star"
                  :class="{ active: star <= systemFeedbackRating }"
                  @click="systemFeedbackRating = star"
                >
                  ⭐
                </span>
              </div>
              <p class="rating-label">{{ getSystemRatingLabel(systemFeedbackRating) }}</p>
            </div>

            <!-- Feedback Type -->
            <div class="feedback-type-section">
              <label>Feedback Type</label>
              <div class="type-options">
                <label class="type-option">
                  <input 
                    type="radio" 
                    v-model="systemFeedbackType" 
                    value="suggestion"
                    checked
                  />
                  <span class="type-label">
                    <i class="fas fa-lightbulb"></i>
                    Suggestion
                  </span>
                </label>
                <label class="type-option">
                  <input 
                    type="radio" 
                    v-model="systemFeedbackType" 
                    value="bug"
                  />
                  <span class="type-label">
                    <i class="fas fa-bug"></i>
                    Bug Report
                  </span>
                </label>
                <label class="type-option">
                  <input 
                    type="radio" 
                    v-model="systemFeedbackType" 
                    value="compliment"
                  />
                  <span class="type-label">
                    <i class="fas fa-heart"></i>
                    Compliment
                  </span>
                </label>
                <label class="type-option">
                  <input 
                    type="radio" 
                    v-model="systemFeedbackType" 
                    value="complaint"
                  />
                  <span class="type-label">
                    <i class="fas fa-exclamation-triangle"></i>
                    Complaint
                  </span>
                </label>
              </div>
            </div>

            <!-- Comments -->
            <div class="comments-section">
              <label for="system-feedback-comments">Your Feedback Details</label>
              <textarea 
                id="system-feedback-comments"
                v-model="systemFeedbackComments" 
                :placeholder="getFeedbackPlaceholder()"
                rows="5"
                maxlength="500"
              ></textarea>
              <small class="char-count" :class="{
                'warning': systemFeedbackComments.length > 400,
                'error': systemFeedbackComments.length > 490
              }">{{ systemFeedbackComments.length }}/500 characters</small>
            </div>

            <!-- Submit Button -->
            <div class="feedback-actions">
              <button 
                class="submit-feedback-btn" 
                @click="submitSystemFeedback"
                :disabled="!systemFeedbackRating || !systemFeedbackComments.trim() || submittingSystemFeedback"
              >
                {{ submittingSystemFeedback ? 'Sending...' : 'Send Feedback' }}
              </button>
              <button class="cancel-btn" @click="closeSystemFeedbackModal">Cancel</button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { auth, db } from "../firebase/config";
import { 
  doc, 
  getDoc, 
  updateDoc, 
  collection, 
  query, 
  where, 
  getDocs,
  addDoc,
  setDoc,
  orderBy,
  serverTimestamp
} from "firebase/firestore";
import { updatePassword, updateEmail } from "firebase/auth";

export default {
  name: "UserProfile",
  data() {
    return {
      activePage: "Profile",
      navButtons: [
        { name: "Dashboard", label: "Dashboard", route: "/user-dashboard" },
        { name: "Map View", label: "Map View", route: "/user-mapview" },
        { name: "My Bookings", label: "My Bookings", route: "/user-books" },
        { name: "Notifications", label: "Notifications", route: "/user-notifications" },
        { name: "Profile", label: "Profile", route: "/user-profile" },
      ],
      user: {
        firstName: "",
        lastName: "",
        email: "",
        phone: "",
        address: "",
        name: "",
        createdAt: "",
      },
      currentUserUID: '',
      completedBookings: 0,
      userLoyalty: {
        level: "New Member",
        loyaltyDiscount: 0,
        activeDiscount: 0,
        progress: 0,
        bookingsLeft: 0,
        nextLevel: "Bronze",
        benefits: []
      },
      showEditModal: false,
      editData: {},
      showVoucherModal: false,
      voucherCode: "",
      voucherValidation: null,
      activeVoucher: null,
      availableVouchers: [],
      showWalletHistory: false,
      wallet: {
        balance: 0,
        totalEarned: 0,
        totalSpent: 0
      },
      walletTransactions: [],
      loyaltyRewards: [
        {
          level: "New Member",
          bookingsRequired: 0,
          discount: 0,
          icon: "fas fa-user",
          benefits: ["Welcome to KareBook!", "Standard pricing"],
          claimed: true
        },
        {
          level: "Bronze",
          bookingsRequired: 3,
          discount: 5,
          icon: "fas fa-star",
          benefits: ["5% discount on all bookings", "Priority customer support"],
          claimed: false
        },
        {
          level: "Silver", 
          bookingsRequired: 8,
          discount: 10,
          icon: "fas fa-award",
          benefits: ["10% discount on all bookings", "Free delivery on orders above ₱2000", "Early access to new machines"],
          claimed: false
        },
        {
          level: "Gold",
          bookingsRequired: 15,
          discount: 15,
          icon: "fas fa-crown",
          benefits: ["15% discount on all bookings", "Free delivery on all orders", "Priority booking during peak hours", "Exclusive promotions"],
          claimed: false
        },
        {
          level: "Platinum",
          bookingsRequired: 25,
          discount: 20,
          icon: "fas fa-gem",
          benefits: ["20% discount on all bookings", "Free premium machine upgrades", "Dedicated account manager", "Birthday month special offers"],
          claimed: false
        }
      ],

      // System Feedback Data
      showSystemFeedbackModal: false,
      systemFeedbackRating: 0,
      systemFeedbackComments: '',
      systemFeedbackType: 'suggestion',
      submittingSystemFeedback: false
    };
  },
  computed: {
    hasMultipleDiscounts() {
      return this.userLoyalty.loyaltyDiscount > 0 && this.activeVoucher?.discount > 0;
    },
    canClaimNextLevel() {
      const nextReward = this.loyaltyRewards.find(reward => 
        reward.bookingsRequired > this.completedBookings
      );
      return nextReward && this.completedBookings >= nextReward.bookingsRequired;
    },
    nextReward() {
      return this.loyaltyRewards.find(reward => 
        reward.bookingsRequired > this.completedBookings
      ) || this.loyaltyRewards[this.loyaltyRewards.length - 1];
    }
  },
  async mounted() {
    const currentUser = auth.currentUser;
    if (currentUser) {
      this.currentUserUID = currentUser.uid;
      await this.loadUserData(currentUser.uid);
      await this.calculateLoyaltyLevel(currentUser.uid);
      await this.loadUserVouchers(currentUser.uid);
      await this.loadClaimedRewards(currentUser.uid);
      await this.loadWalletData(currentUser.uid);
      await this.loadWalletTransactions(currentUser.uid);
    }
  },
  methods: {
    navigate(route, name) {
      this.activePage = name;
      this.$router.push(route);
    },
    
    logout() {
      localStorage.removeItem("isLoggedIn");
      localStorage.removeItem("userRole");
      localStorage.removeItem("userUID");
      localStorage.removeItem("uid");
      window.location.href = "/";
    },

    async loadUserData(uid) {
      try {
        const userRef = doc(db, "users", uid);
        const snap = await getDoc(userRef);
        if (snap.exists()) {
          const userData = snap.data();
          this.user = {
            firstName: userData.firstName || "",
            lastName: userData.lastName || "",
            email: userData.email || "",
            phone: userData.phone || "",
            address: userData.address || "",
            name: userData.name || `${userData.firstName || ''} ${userData.lastName || ''}`.trim(),
            createdAt: userData.createdAt || ""
          };
        }
      } catch (err) {
        console.error("Error loading user:", err);
      }
    },

    // WALLET METHODS
    async loadWalletData(uid) {
      try {
        const walletRef = doc(db, "wallets", uid);
        const snap = await getDoc(walletRef);
        
        if (snap.exists()) {
          const walletData = snap.data();
          this.wallet = {
            balance: walletData.balance || 0,
            totalEarned: walletData.totalEarned || 0,
            totalSpent: walletData.totalSpent || 0
          };
        } else {
          // Create wallet if it doesn't exist
          await setDoc(walletRef, {
            userId: uid,
            balance: 0,
            totalEarned: 0,
            totalSpent: 0,
            createdAt: new Date(),
            updatedAt: new Date()
          });
        }
      } catch (err) {
        console.error("Error loading wallet:", err);
      }
    },

    async loadWalletTransactions(uid) {
      try {
        const transactionsQuery = query(
          collection(db, "transactions"),
          where("userId", "==", uid),
          orderBy("createdAt", "desc")
        );

        const snapshot = await getDocs(transactionsQuery);
        this.walletTransactions = snapshot.docs.map(doc => ({
          id: doc.id,
          ...doc.data()
        }));
      } catch (err) {
        console.error("Error loading wallet transactions:", err);
      }
    },

    getTransactionIcon(type) {
      const icons = {
        'refund': 'fas fa-money-bill-wave text-green-500',
        'payment': 'fas fa-shopping-cart text-blue-500',
        'withdrawal': 'fas fa-arrow-right text-red-500'
      };
      return icons[type] || 'fas fa-exchange-alt text-gray-500';
    },

    getBookingMachineName(bookingId) {
      // This would typically fetch from your bookings collection
      // For now, return a placeholder
      return "Videoke Machine";
    },

    openWalletHistory() {
      this.showWalletHistory = true;
    },

    closeWalletHistory() {
      this.showWalletHistory = false;
    },

    useWalletForBooking() {
      this.$router.push('/user-mapview');
    },

    viewWalletDetails() {
      this.openWalletHistory();
    },

    async loadClaimedRewards(uid) {
      try {
        const claimedRewardsRef = doc(db, "claimedRewards", uid);
        const snap = await getDoc(claimedRewardsRef);
        
        if (snap.exists()) {
          const claimedData = snap.data();
          this.loyaltyRewards = this.loyaltyRewards.map(reward => ({
            ...reward,
            claimed: claimedData[reward.level] || false
          }));
        }
      } catch (err) {
        console.error("Error loading claimed rewards:", err);
      }
    },

    async calculateLoyaltyLevel(uid) {
      try {
        const bookingsQuery = query(
          collection(db, "bookings"),
          where("userUID", "==", uid),
          where("status", "==", "completed")
        );

        const querySnapshot = await getDocs(bookingsQuery);
        this.completedBookings = querySnapshot.size;
        
        let currentLevel = this.loyaltyRewards[0];
        let nextLevel = this.loyaltyRewards[1];
        let progress = 0;
        let bookingsLeft = 0;

        // Find current level based on completed bookings and claimed status
        for (let i = this.loyaltyRewards.length - 1; i >= 0; i--) {
          if (this.completedBookings >= this.loyaltyRewards[i].bookingsRequired && 
              this.loyaltyRewards[i].claimed) {
            currentLevel = this.loyaltyRewards[i];
            nextLevel = this.loyaltyRewards[i + 1] || currentLevel;
            break;
          }
        }

        if (nextLevel && nextLevel !== currentLevel) {
          const currentLevelReq = currentLevel.bookingsRequired;
          const nextLevelReq = nextLevel.bookingsRequired;
          bookingsLeft = nextLevelReq - this.completedBookings;
          progress = ((this.completedBookings - currentLevelReq) / (nextLevelReq - currentLevelReq)) * 100;
        } else {
          progress = 100;
          bookingsLeft = 0;
          nextLevel = currentLevel;
        }

        // Calculate active discount (loyalty + voucher)
        const voucherDiscount = this.activeVoucher?.discount || 0;
        const activeDiscount = currentLevel.discount + voucherDiscount;

        this.userLoyalty = {
          level: currentLevel.level,
          loyaltyDiscount: currentLevel.discount,
          activeDiscount: activeDiscount,
          progress: Math.min(Math.max(progress, 0), 100),
          bookingsLeft: bookingsLeft,
          nextLevel: nextLevel.level,
          benefits: currentLevel.benefits
        };

      } catch (err) {
        console.error("Error calculating loyalty level:", err);
      }
    },

    async claimLoyaltyReward() {
      try {
        const nextReward = this.nextReward;
        if (!nextReward) return;

        // Update claimed status in Firestore
        const claimedRewardsRef = doc(db, "claimedRewards", this.currentUserUID);
        const snap = await getDoc(claimedRewardsRef);
        
        const claimedData = snap.exists() ? snap.data() : {};
        claimedData[nextReward.level] = true;

        await setDoc(claimedRewardsRef, claimedData);

        // Update local state
        this.loyaltyRewards = this.loyaltyRewards.map(reward => 
          reward.level === nextReward.level 
            ? { ...reward, claimed: true }
            : reward
        );

        // Recalculate loyalty level
        await this.calculateLoyaltyLevel(this.currentUserUID);

        alert(`🎉 Congratulations! You've claimed ${nextReward.level} level with ${nextReward.discount}% discount!`);

      } catch (err) {
        console.error("Error claiming reward:", err);
        alert("Failed to claim reward. Please try again.");
      }
    },

    async claimSpecificReward(reward) {
      try {
        // Update claimed status in Firestore
        const claimedRewardsRef = doc(db, "claimedRewards", this.currentUserUID);
        const snap = await getDoc(claimedRewardsRef);
        
        const claimedData = snap.exists() ? snap.data() : {};
        claimedData[reward.level] = true;

        await setDoc(claimedRewardsRef, claimedData);

        // Update local state
        this.loyaltyRewards = this.loyaltyRewards.map(r => 
          r.level === reward.level 
            ? { ...r, claimed: true }
            : r
        );

        // Recalculate loyalty level
        await this.calculateLoyaltyLevel(this.currentUserUID);

        alert(`🎉 You've claimed ${reward.level} level with ${reward.discount}% discount!`);

      } catch (err) {
        console.error("Error claiming specific reward:", err);
        alert("Failed to claim reward. Please try again.");
      }
    },

    // VOUCHER METHODS
    async loadUserVouchers(uid) {
      try {
        // Load active voucher
        const activeVoucherQuery = query(
          collection(db, "userVouchers"),
          where("userUID", "==", uid),
          where("isActive", "==", true),
          where("validUntil", ">", new Date())
        );

        const activeSnapshot = await getDocs(activeVoucherQuery);
        if (!activeSnapshot.empty) {
          const voucherDoc = activeSnapshot.docs[0];
          this.activeVoucher = {
            id: voucherDoc.id,
            ...voucherDoc.data()
          };
        }

        // Load available vouchers
        const availableVouchersQuery = query(
          collection(db, "vouchers"),
          where("isActive", "==", true),
          where("validUntil", ">", new Date())
        );

        const availableSnapshot = await getDocs(availableVouchersQuery);
        this.availableVouchers = availableSnapshot.docs.map(doc => ({
          id: doc.id,
          ...doc.data()
        }));

        // Recalculate discount after loading vouchers
        await this.calculateLoyaltyLevel(uid);

      } catch (err) {
        console.error("Error loading vouchers:", err);
      }
    },

    openVoucherModal() {
      this.showVoucherModal = true;
      this.voucherCode = "";
      this.voucherValidation = null;
    },

    closeVoucherModal() {
      this.showVoucherModal = false;
      this.voucherCode = "";
      this.voucherValidation = null;
    },

    async validateVoucher() {
      if (!this.voucherCode.trim()) return;

      try {
        const voucherQuery = query(
          collection(db, "vouchers"),
          where("code", "==", this.voucherCode.toUpperCase()),
          where("isActive", "==", true),
          where("validUntil", ">", new Date())
        );

        const snapshot = await getDocs(voucherQuery);
        
        if (snapshot.empty) {
          this.voucherValidation = {
            valid: false,
            message: "Invalid voucher code or voucher has expired"
          };
          return;
        }

        const voucherDoc = snapshot.docs[0];
        const voucher = {
          id: voucherDoc.id,
          ...voucherDoc.data()
        };

        // Check if user already has this voucher active
        const userVoucherQuery = query(
          collection(db, "userVouchers"),
          where("userUID", "==", this.currentUserUID),
          where("voucherCode", "==", voucher.code),
          where("isActive", "==", true)
        );

        const userVoucherSnapshot = await getDocs(userVoucherQuery);
        
        if (!userVoucherSnapshot.empty) {
          this.voucherValidation = {
            valid: false,
            message: "You already have this voucher active"
          };
          return;
        }

        this.voucherValidation = {
          valid: true,
          voucher: voucher
        };

      } catch (err) {
        console.error("Error validating voucher:", err);
        this.voucherValidation = {
          valid: false,
          message: "Error validating voucher. Please try again."
        };
      }
    },

    async applyValidatedVoucher() {
      if (!this.voucherValidation?.valid) return;

      try {
        const voucher = this.voucherValidation.voucher;
        
        // Deactivate any existing active voucher
        if (this.activeVoucher) {
          await this.removeVoucher();
        }

        // Add user voucher
        const userVoucherRef = await addDoc(collection(db, "userVouchers"), {
          userUID: this.currentUserUID,
          voucherCode: voucher.code,
          voucherId: voucher.id,
          discount: voucher.discount,
          description: voucher.description,
          validUntil: voucher.validUntil,
          isActive: true,
          appliedAt: new Date()
        });

        this.activeVoucher = {
          id: userVoucherRef.id,
          code: voucher.code,
          discount: voucher.discount,
          description: voucher.description,
          validUntil: voucher.validUntil
        };

        // Remove from available vouchers
        this.availableVouchers = this.availableVouchers.filter(v => v.code !== voucher.code);
        
        // Recalculate discounts
        await this.calculateLoyaltyLevel(this.currentUserUID);
        
        this.closeVoucherModal();
        alert("Voucher applied successfully!");

      } catch (err) {
        console.error("Error applying voucher:", err);
        alert("Failed to apply voucher. Please try again.");
      }
    },

    async applyVoucher(voucher) {
      try {
        // Deactivate any existing active voucher
        if (this.activeVoucher) {
          await this.removeVoucher();
        }

        // Add user voucher
        const userVoucherRef = await addDoc(collection(db, "userVouchers"), {
          userUID: this.currentUserUID,
          voucherCode: voucher.code,
          voucherId: voucher.id,
          discount: voucher.discount,
          description: voucher.description,
          validUntil: voucher.validUntil,
          isActive: true,
          appliedAt: new Date()
        });

        this.activeVoucher = {
          id: userVoucherRef.id,
          code: voucher.code,
          discount: voucher.discount,
          description: voucher.description,
          validUntil: voucher.validUntil
        };

        // Remove from available vouchers
        this.availableVouchers = this.availableVouchers.filter(v => v.code !== voucher.code);
        
        // Recalculate discounts
        await this.calculateLoyaltyLevel(this.currentUserUID);
        
        alert("Voucher applied successfully!");

      } catch (err) {
        console.error("Error applying voucher:", err);
        alert("Failed to apply voucher. Please try again.");
      }
    },

    async removeVoucher() {
      if (!this.activeVoucher) return;

      try {
        // Deactivate the voucher
        await updateDoc(doc(db, "userVouchers", this.activeVoucher.id), {
          isActive: false,
          removedAt: new Date()
        });

        // Add back to available vouchers if it's a general voucher
        const voucherQuery = query(
          collection(db, "vouchers"),
          where("code", "==", this.activeVoucher.code)
        );

        const snapshot = await getDocs(voucherQuery);
        if (!snapshot.empty) {
          const voucher = {
            id: snapshot.docs[0].id,
            ...snapshot.docs[0].data()
          };
          this.availableVouchers.push(voucher);
        }

        this.activeVoucher = null;
        
        // Recalculate discounts
        await this.calculateLoyaltyLevel(this.currentUserUID);
        
        alert("Voucher removed successfully!");

      } catch (err) {
        console.error("Error removing voucher:", err);
        alert("Failed to remove voucher. Please try again.");
      }
    },

    // SYSTEM FEEDBACK METHODS
    openSystemFeedbackModal() {
      this.showSystemFeedbackModal = true;
      this.systemFeedbackRating = 0;
      this.systemFeedbackComments = '';
      this.systemFeedbackType = 'suggestion';
      this.submittingSystemFeedback = false;
    },

    closeSystemFeedbackModal() {
      this.showSystemFeedbackModal = false;
      this.systemFeedbackRating = 0;
      this.systemFeedbackComments = '';
      this.systemFeedbackType = 'suggestion';
      this.submittingSystemFeedback = false;
    },

    getSystemRatingLabel(rating) {
      const labels = {
        1: 'Poor - Many issues',
        2: 'Fair - Needs improvement',
        3: 'Good - Satisfactory', 
        4: 'Very Good - Great experience',
        5: 'Excellent - Perfect!'
      };
      return labels[rating] || 'Select rating';
    },

    getFeedbackPlaceholder() {
      const placeholders = {
        'suggestion': 'What features would you like to see improved or added? How can we make KareBook better for you?',
        'bug': 'Please describe the issue you encountered. Include steps to reproduce if possible...',
        'compliment': 'What do you love about KareBook? What features are working well for you?',
        'complaint': 'Please describe the problem you experienced. We\'re here to help and improve...'
      };
      return placeholders[this.systemFeedbackType] || 'Share your feedback...';
    },

    async submitSystemFeedback() {
      if (!this.systemFeedbackRating || !this.systemFeedbackComments.trim()) {
        alert('Please provide both a rating and feedback comments.');
        return;
      }

      if (this.systemFeedbackComments.length > 500) {
        alert('Feedback comments must be 500 characters or less.');
        return;
      }

      try {
        this.submittingSystemFeedback = true;

        const feedbackData = {
          userName: this.user.name || `${this.user.firstName} ${this.user.lastName}`.trim(),
          userEmail: this.user.email,
          userUID: this.currentUserUID,
          rating: this.systemFeedbackRating,
          comments: this.systemFeedbackComments.trim(),
          type: this.systemFeedbackType,
          createdAt: serverTimestamp(),
          status: 'new', // new, reviewed, in-progress, resolved
          version: '1.0.0' // You can track app version if needed
        };

        // Save to systemFeedbacks collection
        await addDoc(collection(db, "systemFeedbacks"), feedbackData);

        // Show success message
        alert('Thank you for your feedback! We appreciate you helping us improve KareBook.');

        // Close modal
        this.closeSystemFeedbackModal();

      } catch (error) {
        console.error('Error submitting system feedback:', error);
        alert('Failed to submit feedback. Please try again.');
      } finally {
        this.submittingSystemFeedback = false;
      }
    },

    openEditModal() {
      this.editData = { 
        ...this.user,
        newPassword: "",
        confirmPassword: ""
      };
      this.showEditModal = true;
    },

    closeModal() {
      this.showEditModal = false;
      this.editData = {};
    },

    async saveProfile() {
      try {
        const currentUser = auth.currentUser;
        if (!currentUser) return;

        if (this.editData.newPassword && this.editData.newPassword !== this.editData.confirmPassword) {
          alert("Passwords don't match!");
          return;
        }

        const userRef = doc(db, "users", currentUser.uid);
        const updatedData = {
          firstName: this.editData.firstName,
          lastName: this.editData.lastName,
          email: this.editData.email,
          phone: this.editData.phone,
          address: this.editData.address,
          name: `${this.editData.firstName} ${this.editData.lastName}`,
        };

        await updateDoc(userRef, updatedData);

        if (this.editData.email !== currentUser.email) {
          await updateEmail(currentUser, this.editData.email);
        }

        if (this.editData.newPassword) {
          await updatePassword(currentUser, this.editData.newPassword);
        }

        await this.loadUserData(currentUser.uid);
        this.showEditModal = false;
        alert("Profile updated successfully!");
        
      } catch (err) {
        console.error("Error updating profile:", err);
        alert("Failed to update profile. Please try again.");
      }
    },

    formatDate(timestamp) {
      if (!timestamp) return 'N/A';
      try {
        if (timestamp.toDate) {
          const date = timestamp.toDate();
          return date.toLocaleDateString('en-US', {
            year: 'numeric',
            month: 'long',
            day: 'numeric'
          });
        }
        return timestamp;
      } catch (error) {
        return timestamp;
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
    }
  },
};
</script>

<style scoped>
/* ===== PAGE BASE ===== */
.profile-page {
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
  padding: 13px 30px;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  font-family: "Poppins", sans-serif;
  backdrop-filter: blur(10px);
}

.logout-btn:hover {
  background: #e05a5a;
  transform: translateY(-1px);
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
  margin-bottom: 2rem;
}

.header-top {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 2rem;
}

.header-text {
  flex: 1;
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
}

/* ===== PROFILE CONTAINER ===== */
.profile-container {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 2rem;
}

/* ===== CARD STYLES ===== */
.card {
  background: #ffffff;
  border-radius: 16px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
  padding: 2rem;
  display: flex;
  flex-direction: column;
  border: 1px solid #e5e7eb;
}

.card-title {
  font-weight: 700;
  font-size: 1.3rem;
  margin-bottom: 0.5rem;
  color: #624d8f;
}

.card-subtitle {
  color: #6b7280;
  font-size: 0.9rem;
  margin-bottom: 1.5rem;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 1.5rem;
}

.card-header .card-title {
  margin-bottom: 0;
}

/* ===== WALLET CARD ===== */
.wallet-balance {
  grid-column: 2;
  grid-row: 1;
}

.wallet-content {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.balance-display {
  text-align: center;
  padding: 1rem;
}

.balance-amount {
  font-size: 2.5rem;
  font-weight: 700;
  color: #059669;
  margin-bottom: 0.5rem;
}

.balance-label {
  color: #6b7280;
  font-size: 0.9rem;
}

.wallet-stats {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
}

.wallet-stat {
  text-align: center;
  padding: 1rem 0.5rem;
  background: #f9fafb;
  border-radius: 8px;
  border: 1px solid #e5e7eb;
}

.wallet-stat .stat-value {
  display: block;
  font-size: 1.1rem;
  font-weight: 700;
  color: #624d8f;
  margin-bottom: 0.25rem;
}

.wallet-stat .stat-label {
  font-size: 0.7rem;
  color: #6b7280;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.wallet-actions {
  display: flex;
  gap: 0.75rem;
  margin-top: auto;
}

.wallet-action-btn {
  flex: 1;
  background: #624d8f;
  color: white;
  border: none;
  padding: 0.75rem 1rem;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  font-size: 0.85rem;
}

.wallet-action-btn:hover {
  background: #8f6ca3;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(98, 77, 143, 0.3);
}

.wallet-action-btn.secondary {
  background: #6b7280;
}

.wallet-action-btn.secondary:hover {
  background: #4b5563;
}

.wallet-history-btn {
  background: transparent;
  color: #624d8f;
  border: 1px solid #624d8f;
  padding: 0.5rem 1rem;
  border-radius: 6px;
  font-size: 0.8rem;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-weight: 500;
}

.wallet-history-btn:hover {
  background: #624d8f;
  color: white;
}

/* ===== PROFILE INFO CARD ===== */
.profile-info {
  grid-column: 1;
}

.profile-content {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
  flex: 1;
}

.profile-avatar-section {
  text-align: center;
  padding: 0.5rem 0;
}

.profile-avatar {
  margin-bottom: 1rem;
}

.profile-avatar i {
  font-size: 4rem;
  color: #624d8f;
}

.user-name {
  font-weight: 600;
  font-size: 1.4rem;
  color: #1f2937;
  margin-bottom: 0.5rem;
}

.member-since {
  color: #6b7280;
  font-size: 0.9rem;
}

.profile-details-grid {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  flex: 1;
}

.detail-item {
  display: flex;
  align-items: flex-start;
  gap: 1rem;
  padding: 1rem;
  background: #f9fafb;
  border-radius: 8px;
  border: 1px solid #e5e7eb;
}

.detail-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 40px;
  height: 40px;
  border-radius: 8px;
  background: rgba(98, 77, 143, 0.1);
  color: #624d8f;
  flex-shrink: 0;
}

.detail-content {
  flex: 1;
}

.detail-content label {
  display: block;
  font-size: 0.75rem;
  color: #6b7280;
  font-weight: 500;
  margin-bottom: 0.25rem;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.detail-content p {
  margin: 0;
  color: #1f2937;
  font-weight: 500;
  font-size: 0.95rem;
  line-height: 1.4;
}

.edit-btn-container {
  margin-top: auto;
  padding-top: 1rem;
  border-top: 1px solid #e5e7eb;
}

.edit-btn {
  background: #624d8f;
  color: #fff;
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  font-size: 0.95rem;
  width: 100%;
}

.edit-btn:hover {
  background: #8f6ca3;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(98, 77, 143, 0.3);
}

/* ===== LOYALTY LEVEL CARD ===== */
.loyalty-level {
  grid-column: 1;
  grid-row: 2;
}

.loyalty-content {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.loyalty-header {
  display: flex;
  align-items: center;
  gap: 1.5rem;
}

.badge {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 70px;
  height: 70px;
  border-radius: 50%;
  flex-shrink: 0;
}

.badge i {
  font-size: 2.2rem;
}

.badge.new { 
  background: rgba(98, 77, 143, 0.1); 
  color: #624d8f; 
}
.badge.bronze { 
  background: rgba(245, 158, 11, 0.1); 
  color: #d97706; 
}
.badge.silver { 
  background: rgba(156, 163, 175, 0.1); 
  color: #6b7280; 
}
.badge.gold { 
  background: rgba(245, 158, 11, 0.1); 
  color: #d97706; 
}
.badge.platinum { 
  background: rgba(37, 99, 235, 0.1); 
  color: #2563eb; 
}

.loyalty-info {
  flex: 1;
}

.loyalty-rank {
  font-weight: 700;
  font-size: 1.3rem;
  color: #1f2937;
  margin-bottom: 0.25rem;
}

.loyalty-bookings {
  color: #6b7280;
  font-size: 0.95rem;
  margin-bottom: 0.25rem;
}

/* Discount Breakdown */
.discount-breakdown {
  margin-top: 0.5rem;
}

.loyalty-discount {
  color: #059669;
  font-weight: 600;
  font-size: 0.95rem;
}

.discount-sources {
  margin-top: 0.25rem;
}

.discount-sources small {
  color: #6b7280;
  font-size: 0.8rem;
}

/* Claim Section */
.claim-section {
  margin-top: 1rem;
  padding: 1rem;
  background: #f0fdf4;
  border-radius: 8px;
  border: 1px solid #bbf7d0;
}

.claim-btn {
  background: #059669;
  color: white;
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  width: 100%;
  justify-content: center;
}

.claim-btn:hover {
  background: #047857;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(5, 150, 105, 0.3);
}

.claim-hint {
  display: block;
  margin-top: 0.5rem;
  color: #059669;
  font-size: 0.8rem;
  text-align: center;
}

/* Progress Section */
.progress-section {
  margin: 1.5rem 0;
}

.progress-bar {
  width: 100%;
  height: 8px;
  background: #e5e7eb;
  border-radius: 8px;
  overflow: hidden;
  margin-bottom: 0.5rem;
}

.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, #624d8f, #8f6ca3);
  transition: width 0.5s ease;
  border-radius: 8px;
}

.bookings-left {
  color: #6b7280;
  font-size: 0.85rem;
  text-align: center;
}

/* Loyalty Stats */
.loyalty-stats {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
  margin-top: 1.5rem;
}

.stat {
  text-align: center;
  padding: 1rem 0.5rem;
  background: #f9fafb;
  border-radius: 8px;
  border: 1px solid #e5e7eb;
}

.stat-value {
  display: block;
  font-size: 1.3rem;
  font-weight: 700;
  color: #624d8f;
  margin-bottom: 0.25rem;
}

.stat-label {
  font-size: 0.75rem;
  color: #6b7280;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

/* ===== ACTIVE DISCOUNTS CARD ===== */
.active-discounts {
  grid-column: 1 / -1;
}

.discounts-list {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 1rem;
}

.discount-item {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1.2rem;
  background: #f9fafb;
  border-radius: 12px;
  border: 2px solid #e5e7eb;
  transition: all 0.3s ease;
}

.discount-item:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.discount-item.loyalty-discount {
  border-color: #624d8f;
  background: rgba(98, 77, 143, 0.05);
}

.discount-item.voucher-discount {
  border-color: #059669;
  background: rgba(5, 150, 105, 0.05);
}

.discount-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 50px;
  height: 50px;
  border-radius: 10px;
  flex-shrink: 0;
}

.discount-item.loyalty-discount .discount-icon {
  background: #624d8f;
  color: white;
}

.discount-item.voucher-discount .discount-icon {
  background: #059669;
  color: white;
}

.discount-details {
  flex: 1;
}

.discount-details h4 {
  margin: 0 0 0.5rem 0;
  color: #1f2937;
  font-size: 1.1rem;
  font-weight: 600;
}

.discount-description {
  margin: 0 0 0.5rem 0;
  color: #6b7280;
  font-size: 0.9rem;
}

.discount-value {
  display: inline-block;
  background: #059669;
  color: white;
  padding: 0.3rem 0.8rem;
  border-radius: 20px;
  font-size: 0.8rem;
  font-weight: 600;
}

.discount-validity {
  color: #6b7280;
  font-size: 0.8rem;
  margin-top: 0.25rem;
}

.discount-status .status-active {
  background: #059669;
  color: white;
  padding: 0.4rem 0.8rem;
  border-radius: 20px;
  font-size: 0.75rem;
  font-weight: 600;
}

.discount-actions {
  display: flex;
  gap: 0.5rem;
}

.remove-btn {
  background: #ef4444;
  color: white;
  width: 32px;
  height: 32px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  border: none;
  cursor: pointer;
  transition: all 0.3s ease;
}

.remove-btn:hover {
  background: #dc2626;
  transform: translateY(-1px);
}

/* Discount Total */
.discount-total {
  grid-column: 1 / -1;
  text-align: center;
  padding: 1.5rem;
  background: linear-gradient(135deg, #624d8f, #8f6ca3);
  color: white;
  border-radius: 12px;
  margin-top: 1rem;
}

.total-label {
  font-size: 1rem;
  margin-bottom: 0.5rem;
  opacity: 0.9;
}

.total-value {
  font-size: 2rem;
  font-weight: 700;
  margin-bottom: 0.5rem;
}

.discount-total small {
  opacity: 0.8;
  font-size: 0.85rem;
}

/* ===== VOUCHERS CARD ===== */
.vouchers {
  grid-column: 1 / -1;
}

.add-voucher-btn {
  background: #624d8f;
  color: white;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 6px;
  font-size: 0.9rem;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-weight: 500;
}

.add-voucher-btn:hover {
  background: #8f6ca3;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(98, 77, 143, 0.3);
}

.vouchers-list {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 1rem;
}

.voucher-item.available {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1.2rem;
  background: rgba(98, 77, 143, 0.05);
  border-radius: 12px;
  border: 2px solid #624d8f;
  transition: all 0.3s ease;
}

.voucher-item.available:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(98, 77, 143, 0.2);
}

.voucher-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 50px;
  height: 50px;
  border-radius: 10px;
  background: #624d8f;
  color: white;
  font-size: 1.2rem;
  flex-shrink: 0;
}

.voucher-details {
  flex: 1;
}

.voucher-details h4 {
  margin: 0 0 0.5rem 0;
  color: #1f2937;
  font-size: 1.1rem;
  font-weight: 600;
}

.voucher-description {
  margin: 0 0 0.5rem 0;
  color: #6b7280;
  font-size: 0.9rem;
}

.voucher-discount {
  display: inline-block;
  background: #624d8f;
  color: white;
  padding: 0.3rem 0.8rem;
  border-radius: 20px;
  font-size: 0.8rem;
  font-weight: 600;
  margin-bottom: 0.5rem;
}

.voucher-validity {
  color: #6b7280;
  font-size: 0.8rem;
}

.voucher-actions {
  display: flex;
  gap: 0.5rem;
}

.apply-btn {
  background: #624d8f;
  color: white;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 6px;
  font-size: 0.8rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
}

.apply-btn:hover {
  background: #8f6ca3;
  transform: translateY(-1px);
}

.no-vouchers {
  grid-column: 1 / -1;
  text-align: center;
  padding: 3rem;
  color: #6b7280;
}

.no-vouchers i {
  font-size: 3rem;
  margin-bottom: 1rem;
  color: #d1d5db;
}

.no-vouchers p {
  margin: 0 0 0.5rem 0;
  font-size: 1.1rem;
}

.no-vouchers small {
  font-size: 0.9rem;
}

/* ===== REWARDS CARD ===== */
.rewards {
  grid-column: 1 / -1;
}

.rewards-list {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 1.2rem;
}

.reward-item {
  padding: 1.5rem;
  background: #f9fafb;
  border-radius: 12px;
  border: 2px solid #e5e7eb;
  transition: all 0.3s ease;
  position: relative;
}

.reward-item.active {
  border-color: #624d8f;
  background: rgba(98, 77, 143, 0.05);
  transform: scale(1.02);
  box-shadow: 0 4px 15px rgba(98, 77, 143, 0.2);
}

.reward-item.achieved:not(.active) {
  border-color: #059669;
  background: rgba(5, 150, 105, 0.05);
}

.reward-item.claimable {
  border-color: #f59e0b;
  background: rgba(245, 158, 11, 0.05);
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0% { transform: scale(1); }
  50% { transform: scale(1.02); }
  100% { transform: scale(1); }
}

.reward-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 50px;
  height: 50px;
  border-radius: 12px;
  margin-bottom: 1rem;
}

.reward-icon.new { 
  background: rgba(98, 77, 143, 0.1); 
  color: #624d8f; 
}
.reward-icon.bronze { 
  background: rgba(245, 158, 11, 0.1); 
  color: #d97706; 
}
.reward-icon.silver { 
  background: rgba(156, 163, 175, 0.1); 
  color: #6b7280; 
}
.reward-icon.gold { 
  background: rgba(245, 158, 11, 0.1); 
  color: #d97706; 
}
.reward-icon.platinum { 
  background: rgba(37, 99, 235, 0.1); 
  color: #2563eb; 
}

.reward-details h4 {
  margin: 0 0 0.5rem 0;
  color: #1f2937;
  font-size: 1.1rem;
  font-weight: 600;
}

.reward-requirement {
  margin: 0 0 0.75rem 0;
  color: #6b7280;
  font-size: 0.9rem;
  font-weight: 500;
}

.reward-discount {
  display: inline-block;
  background: #624d8f;
  color: white;
  padding: 0.3rem 0.8rem;
  border-radius: 20px;
  font-size: 0.8rem;
  font-weight: 600;
  margin-bottom: 1rem;
}

.reward-benefits {
  list-style: none;
  padding: 0;
  margin: 0;
}

.reward-benefits li {
  padding: 0.2rem 0;
  color: #6b7280;
  font-size: 0.8rem;
  position: relative;
  padding-left: 1rem;
}

.reward-benefits li:before {
  content: "•";
  color: #624d8f;
  position: absolute;
  left: 0;
  font-weight: bold;
}

.reward-status {
  margin-top: 1rem;
  text-align: center;
}

.reward-status .current,
.reward-status .achieved,
.reward-status .pending {
  padding: 0.4rem 0.8rem;
  border-radius: 20px;
  font-size: 0.75rem;
  font-weight: 600;
  display: inline-block;
}

.reward-status .current {
  background: #624d8f;
  color: white;
}

.reward-status .achieved {
  background: #059669;
  color: white;
}

.reward-status .pending {
  background: #6b7280;
  color: white;
}

.claim-reward-btn {
  background: #f59e0b;
  color: white;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 20px;
  font-size: 0.75rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
}

.claim-reward-btn:hover {
  background: #d97706;
  transform: translateY(-1px);
}

/* ===== WALLET HISTORY STYLES ===== */
.wallet-history-modal {
  max-width: 600px;
}

.transactions-list {
  max-height: 400px;
  overflow-y: auto;
}

.transaction-item {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1rem;
  border-radius: 8px;
  border: 1px solid #e5e7eb;
  margin-bottom: 0.75rem;
  transition: all 0.3s ease;
}

.transaction-item:hover {
  background: #f9fafb;
  transform: translateY(-1px);
}

.transaction-item.refund {
  border-left: 4px solid #059669;
}

.transaction-item.payment {
  border-left: 4px solid #3b82f6;
}

.transaction-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 40px;
  height: 40px;
  border-radius: 8px;
  background: #f3f4f6;
  flex-shrink: 0;
}

.transaction-details {
  flex: 1;
}

.transaction-details h4 {
  margin: 0 0 0.25rem 0;
  color: #1f2937;
  font-size: 0.95rem;
  font-weight: 600;
}

.transaction-date {
  margin: 0 0 0.25rem 0;
  color: #6b7280;
  font-size: 0.8rem;
}

.transaction-booking {
  color: #624d8f;
  font-size: 0.75rem;
  font-weight: 500;
}

.transaction-amount {
  font-weight: 700;
  font-size: 1.1rem;
}

.transaction-amount.refund {
  color: #059669;
}

.transaction-amount.payment {
  color: #ef4444;
}

.no-transactions {
  text-align: center;
  padding: 3rem;
  color: #6b7280;
}

.no-transactions i {
  font-size: 3rem;
  margin-bottom: 1rem;
  color: #d1d5db;
}

.no-transactions p {
  margin: 0 0 0.5rem 0;
  font-size: 1.1rem;
}

.no-transactions small {
  font-size: 0.9rem;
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
  max-width: 500px;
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

/* Form Styles */
.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
}

.form-group {
  margin-bottom: 1.5rem;
}

.form-group label {
  display: block;
  margin-bottom: 0.5rem;
  color: #374151;
  font-weight: 500;
  font-size: 0.9rem;
}

.form-group input,
.form-group textarea {
  width: 100%;
  padding: 0.75rem;
  border: 1px solid #d1d5db;
  border-radius: 8px;
  font-size: 1rem;
  transition: all 0.3s ease;
  font-family: inherit;
}

.form-group input:focus,
.form-group textarea:focus {
  outline: none;
  border-color: #624d8f;
  box-shadow: 0 0 0 3px rgba(98, 77, 143, 0.1);
}

.password-section {
  margin-top: 2rem;
  padding-top: 2rem;
  border-top: 1px solid #e5e7eb;
}

.password-section h4 {
  margin-bottom: 1rem;
  color: #374151;
  font-size: 1.1rem;
  font-weight: 600;
}

.modal-actions {
  display: flex;
  gap: 1rem;
  justify-content: flex-end;
  margin-top: 2rem;
}

.save-btn {
  background: #624d8f;
  color: white;
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  min-width: 120px;
}

.save-btn:hover {
  background: #8f6ca3;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(98, 77, 143, 0.3);
}

.cancel-btn {
  background: #6b7280;
  color: white;
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  min-width: 120px;
}

.cancel-btn:hover {
  background: #4b5563;
  transform: translateY(-2px);
}

/* Voucher Modal Styles */
.voucher-hint {
  color: #6b7280;
  font-size: 0.8rem;
  margin-top: 0.25rem;
  display: block;
}

.voucher-validation {
  margin: 1.5rem 0;
  padding: 1.5rem;
  border-radius: 12px;
  border: 2px solid;
}

.validation-success {
  border-color: #059669;
  background: #f0fdf4;
  display: flex;
  align-items: flex-start;
  gap: 1rem;
}

.validation-error {
  border-color: #ef4444;
  background: #fef2f2;
  display: flex;
  align-items: flex-start;
  gap: 1rem;
}

.validation-success i {
  color: #059669;
  font-size: 1.5rem;
  margin-top: 0.25rem;
}

.validation-error i {
  color: #ef4444;
  font-size: 1.5rem;
  margin-top: 0.25rem;
}

.validation-details {
  flex: 1;
}

.validation-details h4 {
  margin: 0 0 0.5rem 0;
  color: #1f2937;
  font-weight: 600;
}

.validation-details p {
  margin: 0 0 0.75rem 0;
  color: #6b7280;
}

.voucher-discount-badge {
  display: inline-block;
  background: #059669;
  color: white;
  padding: 0.4rem 1rem;
  border-radius: 20px;
  font-size: 0.9rem;
  font-weight: 600;
  margin-bottom: 0.5rem;
}

.validation-details small {
  color: #6b7280;
  font-size: 0.8rem;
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

/* ===== SYSTEM FEEDBACK BUTTON ===== */
.system-feedback-btn {
  background: #8f6ca3;
  color: white;
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.95rem;
  box-shadow: 0 4px 12px rgba(98, 77, 143, 0.3);
  white-space: nowrap;
  flex-shrink: 0;
  margin-top:10px;
}

.system-feedback-btn:hover {
  background: linear-gradient(135deg, #8f6ca3, #624d8f);
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(98, 77, 143, 0.4);
}

.system-feedback-btn:active {
  transform: translateY(0);
}

/* ===== SYSTEM FEEDBACK MODAL STYLES ===== */
.feedback-modal {
  max-width: 500px;
}

.user-info {
  text-align: center;
  margin-bottom: 1.5rem;
  padding: 1rem;
  background: #f8fafc;
  border-radius: 8px;
  border-left: 4px solid #624d8f;
}

.user-info h4 {
  margin: 0 0 0.5rem 0;
  color: #624d8f;
  font-weight: 600;
}

.user-info p {
  margin: 0;
  color: #6b7280;
  font-size: 0.9rem;
  line-height: 1.4;
}

/* Rating Section */
.rating-section {
  text-align: center;
  margin-bottom: 1.5rem;
  padding: 1rem;
  background: #f9fafb;
  border-radius: 8px;
  border: 1px solid #e5e7eb;
}

.rating-section p {
  margin-bottom: 1rem;
  color: #374151;
  font-weight: 500;
  font-size: 1rem;
}

.stars-rating {
  display: flex;
  justify-content: center;
  gap: 0.5rem;
  margin-bottom: 0.5rem;
}

.star {
  font-size: 2.5rem;
  cursor: pointer;
  transition: all 0.2s;
  opacity: 0.6;
  filter: grayscale(1);
}

.star.active {
  opacity: 1;
  filter: grayscale(0);
  transform: scale(1.1);
  color: #ffd700;
}

.star:hover {
  transform: scale(1.2);
  filter: grayscale(0.5);
}

.rating-label {
  color: #624d8f;
  font-weight: 600;
  margin: 0;
  font-size: 0.9rem;
  min-height: 1.2rem;
}

/* Feedback Type Section */
.feedback-type-section {
  margin-bottom: 1.5rem;
}

.feedback-type-section label {
  display: block;
  margin-bottom: 0.75rem;
  color: #374151;
  font-weight: 500;
  font-size: 0.9rem;
}

.type-options {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0.75rem;
}

.type-option {
  display: flex;
  align-items: center;
  padding: 0.75rem;
  background: #f9fafb;
  border: 2px solid #e5e7eb;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.type-option:hover {
  border-color: #624d8f;
  background: rgba(98, 77, 143, 0.05);
}

.type-option input[type="radio"] {
  display: none;
}

.type-option input[type="radio"]:checked + .type-label {
  color: #624d8f;
  font-weight: 600;
}

.type-option input[type="radio"]:checked + .type-label::before {
  content: "✓ ";
  color: #624d8f;
  font-weight: bold;
}

.type-label {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  color: #6b7280;
  font-size: 0.85rem;
  transition: all 0.3s ease;
  width: 100%;
}

.type-label i {
  font-size: 1rem;
  width: 16px;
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
  font-size: 0.9rem;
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
  line-height: 1.4;
}

.comments-section textarea:focus {
  outline: none;
  border-color: #624d8f;
  box-shadow: 0 0 0 3px rgba(98, 77, 143, 0.1);
}

.char-count {
  display: block;
  text-align: right;
  color: #6b7280;
  font-size: 0.8rem;
  margin-top: 0.25rem;
}

.char-count.warning {
  color: #f59e0b;
}

.char-count.error {
  color: #ef4444;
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
  transition: all 0.3s ease;
  min-width: 140px;
}

.submit-feedback-btn:hover:not(:disabled) {
  background: #8f6ca3;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(98, 77, 143, 0.3);
}

.submit-feedback-btn:disabled {
  background: #9ca3af;
  cursor: not-allowed;
  transform: none;
  box-shadow: none;
}

.cancel-btn {
  background: #6b7280;
  color: white;
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s ease;
  min-width: 100px;
}

.cancel-btn:hover {
  background: #4b5563;
  transform: translateY(-2px);
}

/* ===== RESPONSIVE DESIGN ===== */
@media (max-width: 768px) {
  .profile-container {
    grid-template-columns: 1fr;
  }
  
  .profile-info,
  .loyalty-level,
  .wallet-balance {
    grid-column: 1;
  }
  
  .wallet-balance {
    grid-row: 2;
  }
  
  .loyalty-level {
    grid-row: 3;
  }
  
  .main {
    margin-top: 120px;
    padding: 0 1rem;
  }
  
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
  
  .rewards-list,
  .discounts-list,
  .vouchers-list {
    grid-template-columns: 1fr;
  }
  
  .form-row {
    grid-template-columns: 1fr;
  }
  
  .loyalty-header {
    flex-direction: column;
    text-align: center;
    gap: 1rem;
  }
  
  .loyalty-stats {
    grid-template-columns: repeat(2, 1fr);
  }
  
  .modal-actions {
    flex-direction: column;
  }
  
  .modal-actions button {
    width: 100%;
  }
  
  .card {
    padding: 1.5rem;
  }
  
  .wallet-actions {
    flex-direction: column;
  }

  .header-top {
    flex-direction: column;
    gap: 1rem;
  }

  .system-feedback-btn {
    width: 100%;
    justify-content: center;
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
  
  .loyalty-stats {
    grid-template-columns: 1fr;
  }
  
  .wallet-stats {
    grid-template-columns: 1fr;
  }

  .type-options {
    grid-template-columns: 1fr;
  }

  .feedback-actions {
    flex-direction: column;
  }

  .feedback-actions button {
    width: 100%;
  }

  .stars-rating {
    gap: 0.25rem;
  }

  .star {
    font-size: 2rem;
  }

  .system-feedback-btn {
    font-size: 0.85rem;
    padding: 0.6rem 1rem;
  }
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

/* Animation for modal */
.feedback-modal {
  animation: slideInUp 0.3s ease;
}

@keyframes slideInUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Focus styles for accessibility */
.type-option:focus-within {
  outline: 2px solid #624d8f;
  outline-offset: 2px;
}

.star:focus {
  outline: 2px solid #624d8f;
  outline-offset: 2px;
  border-radius: 4px;
}
</style>