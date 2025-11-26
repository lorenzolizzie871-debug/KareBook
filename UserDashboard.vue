<template>
  <div class="user-dashboard">
    <!-- ===== HEADER ===== -->
    <header class="header">
      <nav class="nav">
        <div class="logo">
          <img src="/images/karebook-logo.png" alt="KareBook Logo" />
          <span class="logo-text">KareBook</span>
        </div>

            <button class="burger-menu" @click="toggleMobileMenu">
            <span></span>
            <span></span>
            <span></span>
          </button>


    <div class="nav-links" :class="{ 'mobile-open': showMobileMenu }">
      <button class="nav-btn" :class="{ active: currentPage === 'dashboard' || currentPage === 'browse' }" @click="navigateTo('dashboard')">Dashboard</button>
      <button class="nav-btn" :class="{ active: currentPage === 'mapview' }" @click="navigateTo('mapview')">Map View</button>
      <button class="nav-btn" :class="{ active: currentPage === 'books' }" @click="navigateTo('books')">My Bookings</button>
      <button class="nav-btn" :class="{ active: currentPage === 'notifications' }" @click="navigateTo('notifications')">Notifications</button>
      <button class="nav-btn" :class="{ active: currentPage === 'profile' }" @click="navigateTo('profile')">Profile</button>
    </div>
  </nav>
</header>

    <!-- ===== MAIN CONTENT ===== -->
    <main class="main">
      <!-- SHOP FILTER HEADER - SHOW WHEN COMING FROM MAP VIEW -->
      <div v-if="selectedShopFromMap" class="shop-filter-header">
        <div class="selected-shop-info">
          <h2>📍 {{ selectedShopFromMap.shopName }}</h2>
          <p>{{ selectedShopFromMap.shopAddress }}</p>
          <button @click="clearShopFilter" class="clear-filter-btn">
            View All Shops
          </button>
        </div>
      </div>

      <h2 class="welcome-text">Hello, {{ userName || 'Guest' }}!</h2>
      <h1 class="page-title">Browse Videoke Machines</h1>
      <p class="page-subtitle">Find the perfect videoke machine for your event</p>

      <div class="content-grid">
        <!-- Filters -->
        <div class="filters">
          <h3>Filters</h3>
          
          <!-- Date Filter -->
         <div class="filter-group">
  <label>Check Availability Date</label>
  <input 
    type="date" 
    v-model="availabilityDate" 
    @change="filterByDate" 
    :min="getTodayDate()"
  />
  <small>See machines available on this date</small>
</div>
          <div class="filter-group">
            <label>Search</label>
            <input type="text" v-model="searchQuery" placeholder="Search machines..." />
          </div>
          
          <div class="filter-group">
            <label>Category</label>
            <select v-model="category">
              <option value="">All Categories</option>
              <option value="basic">Basic</option>
              <option value="premium">Premium</option>
              <option value="deluxe">Deluxe</option>
              <option value="ultimate">Ultimate</option>
            </select>
          </div>
          
          <div class="filter-group">
            <label>Price Range (per day)</label>
            <input type="range" v-model="priceRange" min="0" max="5000" step="100" />
            <p class="price-range">₱0 — ₱{{ priceRange }}</p>
          </div>

          <div class="filter-group">
            <label>Minimum Rating</label>
            <select v-model="minRating">
              <option value="0">Any Rating</option>
              <option value="4">⭐ 4.0 & above</option>
              <option value="3">⭐ 3.0 & above</option>
              <option value="2">⭐ 2.0 & above</option>
              <option value="1">⭐ 1.0 & above</option>
            </select>
          </div>

          <button class="reset-btn" @click="resetFilters">Reset Filters</button>

          <!-- Date Status Info - ONLY SHOW WHEN DATE FILTER IS ACTIVE -->
          <div v-if="availabilityDate" class="date-status-info">
            <h4>Availability for {{ formatDisplayDate(availabilityDate) }}</h4>
            <div class="status-legend">
              <div class="legend-item">
                <span class="status-dot available"></span>
                <span>Available</span>
              </div>
              <div class="legend-item">
                <span class="status-dot reserved"></span>
                <span>Reserved</span>
              </div>
              <div class="legend-item">
                <span class="status-dot rented"></span>
                <span>Rented</span>
              </div>
            </div>
          </div>
        </div>

        <!-- Machines -->
        <div class="machines">
          <div class="machine-card" v-for="machine in filteredMachines" :key="machine.id">
            <div class="machine-image">
              <img :src="getValidImage(machine.image)" :alt="machine.name" />
              <!-- STATUS BADGE - ONLY SHOW WHEN DATE FILTER IS ACTIVE -->
              <span
                v-if="availabilityDate"
                class="status-badge"
                :class="{
                  available: machine.dateStatus === 'available',
                  unavailable: machine.dateStatus === 'unavailable',
                  reserved: machine.dateStatus === 'reserved',
                  rented: machine.dateStatus === 'rented'
                }"
              >
                {{ getStatusDisplay(machine) }}
              </span>
            </div>

            <div class="machine-info">
              <!-- Machine ID Badge -->
              <div class="machine-id-badge" v-if="machine.machineID">
                ID: {{ machine.machineID }}
              </div>
              
              <div class="card-header">
                <div class="title-wrapper">
                  <h2>{{ machine.name }}</h2>
                </div>
              </div>
              
              <p class="desc">{{ machine.description }}</p>
              
              <!-- RATING DISPLAY -->
              <div class="rating-branch">
                <div class="rating-display">
                  <div class="stars">
                    <span v-for="star in 5" :key="star">
                      {{ star <= Math.round(machine.averageRating || 0) ? '⭐' : '☆' }}
                    </span>
                  </div>
                  <span class="rating-text">
                    {{ (machine.averageRating || 0).toFixed(1) }} ({{ machine.totalReviews || 0 }} reviews)
                  </span>
                </div>
                <span class="branch">📍 {{ machine.shopName }}</span>
              </div>

              <!-- HORIZONTAL FEATURES -->
              <div class="features-horizontal">
                <span 
                  v-for="(feature, index) in machine.features" 
                  :key="index" 
                  class="feature-box"
                >
                  {{ feature }}
                </span>
              </div>

              <div class="price-section">
                <div class="price-row">
                  <span>Daily Rate</span>
                  <span class="price">₱{{ machine.price }}</span>
                </div>
              </div>

              <!-- Date Status Info - ONLY SHOW WHEN DATE FILTER IS ACTIVE -->
              <div v-if="availabilityDate && machine.dateStatus !== 'available'" class="date-info">
                <small class="date-note">
                  📅 {{ getDateStatusMessage(machine) }}
                </small>
              </div>

              <div class="card-actions">
                <button class="book-btn" @click="openBooking(machine)">
                  Book Now
                </button>
                <button class="view-btn" @click="viewDetails(machine)">View</button>
              </div>
            </div>
          </div>

          <!-- No Results -->
          <div v-if="filteredMachines.length === 0" class="no-results">
            <p>No machines found matching your criteria.</p>
            <button @click="resetFilters" class="reset-filters-btn">Reset Filters</button>
          </div>
        </div>
      </div>
    </main>

    <!-- ===== BOOKING MODAL ===== -->
    <div v-if="showBooking" class="modal-overlay" @click.self="closeBooking">
      <div class="modal booking-modal">
        <button class="close-btn" @click="closeBooking">×</button>

        <div class="modal-header">
          <div class="modal-title-section">
            <h2>Book {{ selectedMachine.name }}</h2>
            <div class="machine-id-display" v-if="selectedMachine.machineID">
              Machine ID: {{ selectedMachine.machineID }}
            </div>
          </div>
          <p class="muted">Fill in your details to reserve this videoke package</p>
        </div>

        <!-- LOYALTY DISCOUNT DISPLAY -->
        <div v-if="userLoyalty.activeDiscount > 0" class="loyalty-discount-banner">
          <div class="discount-info">
            <i class="fas fa-medal"></i>
            <div class="discount-details">
              <h4>🎉 Loyalty Discount Applied!</h4>
              <p>You're getting <strong>{{ userLoyalty.activeDiscount }}% OFF</strong> as a {{ userLoyalty.level }} member</p>
              <small>Discount will be automatically applied to your total</small>
            </div>
          </div>
        </div>

        <!-- WALLET BALANCE DISPLAY -->
        <div v-if="userWallet.balance > 0" class="wallet-balance-banner">
          <div class="wallet-info">
            <i class="fas fa-wallet"></i>
            <div class="wallet-details">
              <h4>💰 Wallet Balance Available!</h4>
              <p>You have <strong>₱{{ userWallet.balance }}</strong> in your wallet</p>
              <div class="wallet-usage">
                <label class="wallet-toggle">
                  <input 
                    type="checkbox" 
                    v-model="useWalletBalance" 
                    @change="calculateFinalPrice"
                  />
                  <span class="toggle-slider"></span>
                  Use wallet balance for this booking
                </label>
                <small v-if="useWalletBalance">
                  ₱{{ Math.min(userWallet.balance, totalPriceAfterDiscount) }} will be deducted from your wallet
                </small>
              </div>
            </div>
          </div>
        </div>

        <!-- AVAILABILITY STATUS IN BOOKING FORM -->
        <div v-if="booking.startDate && booking.endDate" class="booking-status-alert">
          <div class="status-indicator" :class="bookingMachineStatus">
            <span class="status-icon">
              {{ bookingMachineStatus === 'available' ? '✅' : 
                 bookingMachineStatus === 'reserved' ? '⚠️' : '❌' }}
            </span>
            <span class="status-message">
              {{ getBookingStatusMessage() }}
            </span>
          </div>
        </div>

        <form class="booking-form" @submit.prevent="handleBookingSubmit">
          <div class="form-grid">
            <!-- Personal Information (left) -->
            <div class="personal-col">
              <h3 class="form-section-title">Personal Information</h3>

              <div class="form-row">
                <div class="form-group">
                  <label>Full Name *</label>
                  <input v-model="booking.fullName" placeholder="Enter your full name" required />
                </div>

                <div class="form-group">
                  <label>Phone Number *</label>
                  <input v-model="booking.phone" placeholder="09123450789" required />
                </div>
              </div>

              <div class="form-group">
                <label>Email Address *</label>
                <input v-model="booking.email" type="email" placeholder="your.email@example.com" required />
              </div>

              <!-- DELIVERY ADDRESS -->
              <div class="form-group">
                <label>Delivery Address *</label>
                <input 
                  v-model="booking.address" 
                  placeholder="Enter your complete address including barangay and municipality" 
                  required 
                  @input="calculateDeliveryFee"
                />
                <small class="address-hint">Enter complete address for delivery fee calculation</small>
              </div>

              <!-- Shop Location Info -->
              <div class="form-group" v-if="ownerDetails?.shopAddress">
                <label>📍 Shop Location</label>
                <div class="shop-location-info">
                  {{ ownerDetails.shopAddress }}
                </div>
              </div>

              <!-- DELIVERY INFORMATION -->
              <div class="form-group" v-if="booking.address && booking.deliveryOption === 'Delivery'">
                <label>📍 Delivery Information</label>
                
                <!-- Loading State -->
                <div class="delivery-area-info calculating" v-if="calculatingDelivery">
                  <div class="calculating-delivery">
                    ⏳ Calculating delivery fee...
                  </div>
                </div>
                
                <!-- Calculated Fee -->
                <div class="delivery-area-info" v-else-if="deliveryFeeCalculated && deliveryFee > 0">
                  <div class="delivery-fee">Delivery Fee: ₱{{ deliveryFee }}</div>
                  <div class="distance-info" v-if="calculatedDistance">
                  </div>
                  <div class="area-classification">
                    {{ getDeliveryAreaClassification() }}
                  </div>
                </div>
                
                <!-- Same Location (Free Delivery) -->
                <div class="delivery-area-info free" v-else-if="deliveryFeeCalculated && deliveryFee === 0">
                  <div class="delivery-fee">🎉 Free Delivery (Same Location)</div>
                </div>
                
                <!-- Ready to Calculate -->
                <div class="delivery-area-info ready" v-else>
                  <div class="calculating-delivery">
                    💡 Enter complete address to calculate delivery fee
                  </div>
                </div>
              </div>
            </div>

            <!-- Booking Details + Payment (right) -->
            <div class="details-col">
              <h3 class="form-section-title">Booking Details</h3>

              <div class="form-group">
                <label>Start Date *</label>
                <div class="date-input-group">
                  <input 
                    type="date" 
                    v-model="booking.startDate" 
                    :min="getTodayDate()"
                    @change="checkMachineAvailability"
                    required 
                  />
                  <button type="button" class="calendar-btn" @click="showCalendar = true">
                    📅
                  </button>
                </div>
              </div>

              <div class="form-group">
                <label>End Date *</label>
                <input 
                  type="date" 
                  v-model="booking.endDate" 
                  :min="booking.startDate || getTodayDate()"
                  @change="checkMachineAvailability"
                  required 
                />
              </div>

              <!-- DELIVERY OPTION -->
              <div class="form-group">
                <label>Delivery Option *</label>
                <select v-model="booking.deliveryOption" required @change="calculateDeliveryFee">
                  <option value="Delivery">Delivery</option>
                  <option value="Pickup">Pick-up</option>
                </select>
              </div>

              <div class="form-group">
                <label>Select Payment Method *</label>
                <select v-model="booking.paymentMethod" required @change="handlePaymentMethodChange">
                  <option value="">Choose payment method</option>
                  <option value="COD">Cash on Delivery/Pickup</option>
                  <option value="PayPal">PayPal</option>
                </select>
              </div>

              <!-- PayPal Payment Details -->
              <div v-if="booking.paymentMethod === 'PayPal'" class="paypal-section">
                <div class="paypal-info">
                  <h4>💳 PayPal Payment</h4>
                  <p><strong>Amount to Pay:</strong> ₱{{ finalAmountToPay }}</p>
                  
                  <!-- PayPal Button Container -->
                  <div id="paypal-button-container" class="paypal-button-container"></div>
                  
                  <div class="paypal-note">
                    <small>🔒 Secure payment processed by PayPal. You can pay with credit/debit card or PayPal balance.</small>
                  </div>
                </div>
              </div>

              <div class="form-group">
                <label>Special Requests (Optional)</label>
                <textarea 
                  v-model="booking.suggestions" 
                  placeholder="Any special requirements or song requests?"
                  rows="4"
                ></textarea>
              </div>

              <!-- Price box -->
              <div class="package-price">
                <h3>Package Price: <span class="big">₱{{ selectedMachine.price }} / day</span></h3>
                <p>Rental days: <strong>{{ totalDays }}</strong></p>
                
                <!-- Price Breakdown -->
                <div class="price-breakdown">
                  <div class="breakdown-item">
                    <span>Subtotal ({{ totalDays }} days × ₱{{ selectedMachine.price }})</span>
                    <span>₱{{ subtotal }}</span>
                  </div>
                  
                  <!-- Loyalty Discount -->
                  <div v-if="userLoyalty.activeDiscount > 0" class="breakdown-item discount">
                    <span>Loyalty Discount ({{ userLoyalty.activeDiscount }}%)</span>
                    <span>-₱{{ loyaltyDiscountAmount }}</span>
                  </div>

                  <!-- Delivery Fee Breakdown -->
                  <div v-if="booking.deliveryOption === 'Delivery'" class="breakdown-item">
                    <div>
                      <span>Delivery fee</span>
                      <div v-if="calculatingDelivery">
                        <small>⏳ Calculating...</small>
                      </div>
                      <div v-else-if="deliveryFeeCalculated && deliveryFee > 0">
                        <small>📍 {{ calculatedDistance }} km - {{ getDeliveryAreaClassification() }}</small>
                      </div>
                      <div v-else-if="deliveryFeeCalculated && deliveryFee === 0">
                        <small>🎉 Same Location</small>
                      </div>
                    </div>
                    <span>₱{{ deliveryFee }}</span>
                  </div>
                  <div v-else class="breakdown-item">
                    <span>Delivery fee</span>
                    <span>₱0 (Pick-up)</span>
                  </div>

                  <!-- ADMIN FEE INFO -->
                  <div class="breakdown-item admin-fee-info">
                    <div>
                      <span>Admin Fee (10%)</span>
                      <small>Platform service fee (included in total)</small>
                    </div>
                    <span>₱{{ adminFee }}</span>
                  </div>

                  <!-- Wallet Deduction -->
                  <div v-if="useWalletBalance && userWallet.balance > 0" class="breakdown-item wallet-deduction">
                    <div>
                      <span>Wallet Balance Used</span>
                      <small>💰 From your available balance</small>
                    </div>
                    <span>-₱{{ Math.min(userWallet.balance, totalPriceAfterDiscount) }}</span>
                  </div>
                </div>
                
                <!-- Total Price -->
                <div class="total-price">
                  <div class="final-amount">
                    <strong>Final Amount to Pay: ₱{{ finalAmountToPay }}</strong>
                  </div>
                  <div class="admin-fee-note">
                    <small>💼 Includes ₱{{ adminFee }} admin fee (10% service charge)</small>
                  </div>
                  <div v-if="userLoyalty.activeDiscount > 0" class="savings-info">
                    <small>You saved ₱{{ loyaltyDiscountAmount }} with your loyalty discount! 🎉</small>
                  </div>
                  <div v-if="useWalletBalance && userWallet.balance > 0" class="wallet-savings">
                    <small>💰 ₱{{ Math.min(userWallet.balance, totalPriceAfterDiscount) }} deducted from wallet</small>
                  </div>
                </div>
                
                <p class="muted" style="font-size:0.85rem; margin-top:6px;">
                  Final price includes rental duration, delivery option, loyalty discounts, and wallet balance
                </p>
              </div>
            </div>
          </div>

          <!-- TERMS AND CONDITIONS -->
          <div class="terms-section">
            <h3 class="form-section-title">Terms & Conditions</h3>
            <div class="terms-content">
              <p><strong>Important: Please read carefully before proceeding</strong></p>
              <ul>
                <li>✅ The customer is responsible for any damages to the equipment during the rental period</li>
                <li>✅ A penalty fee of ₱500 will be charged for damaged microphones</li>
                <li>✅ A penalty fee of ₱2,000 will be charged for damaged main unit or screen</li>
                <li>✅ Late returns will incur additional daily charges</li>
                <li>✅ Full payment must be settled before equipment release</li>
                <li>✅ Cancellations must be made 24 hours before scheduled pickup/delivery</li>
              </ul>
              <p class="terms-link">
                <a href="#" @click.prevent="showTermsModal = true">📄 View Full Terms and Conditions</a>
              </p>
            </div>
            
            <div class="agreement-checkbox">
              <input 
                type="checkbox" 
                id="agreeTerms" 
                v-model="booking.agreeTerms" 
                required
              />
              <label for="agreeTerms">
                I have read and agree to the Terms and Conditions *
              </label>
            </div>
          </div>

          <div class="modal-actions" style="margin-top: 1rem;">
            <button type="button" class="cancel-btn" @click="closeBooking">Cancel</button>
            
            <!-- ✅ FIXED: SIMPLIFIED SUBMIT BUTTON -->
            <button 
              type="button" 
              class="submit-btn" 
              :disabled="!isFormValid || loadingBooking"
              @click="handleBookingSubmit" 
            >
              {{ 
                loadingBooking ? '⏳ Processing...' : 
                !isFormValid ? 'Please Complete Form' :
                bookingMachineStatus === 'rented' ? 'Machine Not Available' : 
                'Submit Booking Request'
              }}
            </button>
          </div>
        </form>
      </div>
    </div>

    <!-- TERMS AND CONDITIONS MODAL -->
    <div v-if="showTermsModal" class="modal-overlay" @click="showTermsModal = false">
      <div class="modal-content terms-modal" @click.stop>
        <button class="close-btn" @click="showTermsModal = false">×</button>
        <div class="terms-modal-content">
          <h2>Terms and Conditions</h2>
          
          <div class="terms-sections">
            <div class="terms-section-item">
              <h3>1. Equipment Responsibility</h3>
              <p>The customer assumes full responsibility for the rented equipment from the time of receipt until its return. Any damages, loss, or theft will be charged to the customer.</p>
            </div>

            <div class="terms-section-item">
              <h3>2. Damage Penalties</h3>
              <ul>
                <li>Damaged Microphones: ₱500 per unit</li>
                <li>Damaged Main Unit/Screen: ₱1,000 - 2,000 above based on damage</li>
                <li>Missing Accessories: Replacement cost + 20% service fee</li>
              </ul>
            </div>

            <div class="terms-section-item">
              <h3>3. Late Returns</h3>
              <p>Late returns will incur additional charges equivalent to 50% of the daily rate for each day overdue.</p>
            </div>

            <div class="terms-section-item">
              <h3>4. Payment Terms</h3>
              <p>Full payment must be made before videoke machine release. We accept cash and PayPal.</p>
            </div>

            <div class="terms-section-item">
              <h3>5. Cancellation Policy</h3>
              <p>Cancellations must be made at least 24 hours before the scheduled pickup/delivery. Late cancellations may incur a 20% service fee.</p>
            </div>

            <div class="terms-section-item">
              <h3>6. Delivery Terms</h3>
              <p>Delivery fees are calculated based on distance from our shop. Exact delivery time may vary based on traffic conditions.</p>
            </div>
          </div>

          <div class="terms-actions">
            <button class="agree-terms-btn" @click="showTermsModal = false">
              I Understand
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- CALENDAR MODAL -->
    <div v-if="showCalendar" class="modal-overlay" @click="showCalendar = false">
      <div class="modal-content calendar-modal" @click.stop>
        <button class="close-btn" @click="showCalendar = false">×</button>
        <div class="calendar-modal-content">
          <h2>📅 Available Dates for {{ selectedMachine.name }}</h2>
          <div class="calendar-info">
            <p>This calendar shows available dates for booking. Please avoid dates that are marked as unavailable.</p>
            <div class="calendar-legend">
              <div class="legend-item">
                <span class="status-dot available"></span>
                <span>Available</span>
              </div>
              <div class="legend-item">
                <span class="status-dot rented"></span>
                <span>Rented</span>
              </div>
              <div class="legend-item">
                <span class="status-dot reserved"></span>
                <span>Reserved</span>
              </div>
              <div class="legend-item">
                <span class="status-dot past"></span>
                <span>Past Date</span>
              </div>
            </div>
          </div>
          <div class="month-navigation">
            <button @click="previousMonth">←</button>
            <h3>{{ currentMonthName }}</h3>
            <button @click="nextMonth">→</button>
          </div>
          <div class="calendar">
            <div class="calendar-header">
              <div v-for="day in ['Sun', 'Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat']" :key="day" class="calendar-day-header">
                {{ day }}
              </div>
            </div>
            <div class="calendar-body">
              <div 
                v-for="day in calendarDays" 
                :key="day.date"
                class="calendar-day"
                :class="{
                  'other-month': !day.isCurrentMonth,
                  'available': day.status === 'available',
                  'rented': day.status === 'rented',
                  'reserved': day.status === 'reserved',
                  'today': day.isToday,
                  'past': day.isPast
                }"
                @click="selectCalendarDate(day)"
              >
                <span class="day-number">{{ day.day }}</span>
                <span class="day-status" v-if="day.status && day.isCurrentMonth && !day.isPast">
                  {{ day.status === 'available' ? '✓' : day.status === 'rented' ? '✗' : '!' }}
                </span>
                <span class="day-status past" v-else-if="day.isPast">✗</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- ===== VIEW DETAILS MODAL ===== -->
    <div v-if="showDetails" class="modal-overlay" @click.self="closeDetails">
      <div class="modal modal-wide">
        <button class="close-btn" @click="closeDetails">×</button>

        <div class="detail-image-container" @click="openFullImage(selectedMachine.image)">
          <img :src="getValidImage(selectedMachine.image)" class="detail-image-full" />
        </div>

        <div class="detail-content">
          <div class="detail-header">
            <div class="title-section">
              <h2 class="detail-title">{{ selectedMachine.name }}</h2>
              <div class="machine-id-display" v-if="selectedMachine.machineID">
                Machine ID: {{ selectedMachine.machineID }}
              </div>
            </div>
          </div>
          
          <p class="detail-desc">{{ selectedMachine.description }}</p>

          <!-- RATING IN DETAILS -->
          <div class="rating-branch">
            <div class="rating-display">
              <div class="stars">
                <span v-for="star in 5" :key="star">
                  {{ star <= Math.round(selectedMachine.averageRating || 0) ? '⭐' : '☆' }}
                </span>
              </div>
              <span class="rating-text">
                {{ (selectedMachine.averageRating || 0).toFixed(1) }} ({{ selectedMachine.totalReviews || 0 }} reviews)
              </span>
            </div>
            <span class="branch">📍 {{ selectedMachine.shopName }}</span>
          </div>

          <!-- HORIZONTAL FEATURES IN DETAILS MODAL -->
          <div class="features-horizontal">
            <span 
              v-for="(feature, index) in selectedMachine.features" 
              :key="index" 
              class="feature-box"
            >
              {{ feature }}
            </span>
          </div>

          <div class="detail-info">
            <p><strong>Shop:</strong> {{ ownerDetails?.shopName || selectedMachine.shopName || 'Not specified' }}</p>

            <p v-if="ownerDetails?.shopAddress">
              <strong>📍 Location:</strong>
              <a
                :href="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(ownerDetails.shopAddress)}`"
                target="_blank"
                rel="noopener noreferrer"
                class="location-link"
              >
                {{ ownerDetails.shopAddress }}
              </a>
            </p>
            <p v-else>
              <strong>📍 Location:</strong> Not specified
            </p>

            <p><strong>Owner:</strong> {{ ownerDetails ? ownerDetails.firstName + ' ' + ownerDetails.lastName : selectedMachine.ownerName || 'Unknown' }}</p>
            <p><strong>Phone:</strong> {{ ownerDetails?.phone || 'N/A' }}</p>
            <p><strong>Price:</strong> ₱{{ selectedMachine.price }}/day</p>
            <p><strong>Type:</strong> <span class="type-tag" :class="selectedMachine.type?.toLowerCase()">{{ selectedMachine.type || 'Uncategorized' }}</span></p>
          </div>

          <!-- Date Status in Details - ONLY SHOW WHEN DATE FILTER IS ACTIVE -->
          <div v-if="availabilityDate && selectedMachine.dateStatus !== 'available'" class="date-info-detail">
            <div class="date-alert">
              <span class="alert-icon">📅</span>
              <span>{{ getDateStatusMessage(selectedMachine) }}</span>
            </div>
          </div>

          <div class="detail-actions">
            <button class="book-btn" @click="openBooking(selectedMachine)">
              Book Now
            </button>
          </div>
        </div>

        <!-- COMMENTS SECTION -->
        <div class="comments-section">
          <h3>💬 Customer Reviews</h3>
          <div v-if="machineFeedbacks.length > 0" class="comment-list">
            <div v-for="feedback in machineFeedbacks" :key="feedback.id" class="comment-item">
              <div class="comment-header">
                <div class="comment-user-rating">
                  <p class="comment-user">👤 {{ feedback.userName || 'Anonymous' }}</p>
                  <div class="comment-stars">
                    <span v-for="star in 5" :key="star">
                      {{ star <= feedback.rating ? '⭐' : '☆' }}
                    </span>
                  </div>
                </div>
                <small class="comment-date">{{ formatDate(feedback.createdAt) }}</small>
              </div>
              <p class="comment-text">{{ feedback.comments || 'No comment provided' }}</p>
            </div>
          </div>
          <div v-else class="no-comments">
            <p>No reviews yet for this machine.</p>
          </div>
        </div>
      </div>
    </div>

    <!-- FULL IMAGE PREVIEW -->
    <div v-if="showFullImage" class="full-image-overlay" @click="closeFullImage">
      <button class="close-full-image-btn" @click="closeFullImage">×</button>
      <img :src="getValidImage(fullImageUrl)" class="full-image-view" />
    </div>

    <!-- RECEIPT MODAL -->
<!-- RECEIPT MODAL -->
<div v-if="showReceipt" class="modal-overlay" @click.self="closeReceipt">
  <div class="modal receipt-modal">
    <button class="close-btn" @click="closeReceipt">×</button>
    <div class="receipt-content">
      <div class="receipt-header">
        <h2>🎉 Booking Confirmed!</h2>
        <p class="receipt-date">{{ formatDate(new Date()) }}</p>
        <div class="booking-reference">
          <strong>Booking Reference:</strong> {{ bookingReference }}
        </div>
      </div>
      
      <div class="receipt-details">
        <div class="receipt-section">
          <h3>Booking Information</h3>
          <div class="receipt-row">
            <span>Machine:</span>
            <span>{{ selectedMachine.name }}</span>
          </div>
          <div class="receipt-row">
            <span>Machine ID:</span>
            <span>{{ selectedMachine.machineID }}</span>
          </div>
          <div class="receipt-row">
            <span>Booking Dates:</span>
            <span>{{ booking.startDate }} to {{ booking.endDate }}</span>
          </div>
          <div class="receipt-row">
            <span>Total Days:</span>
            <span>{{ totalDays }}</span>
          </div>
          <div class="receipt-row">
            <span>Delivery Option:</span>
            <span>{{ booking.deliveryOption }}</span>
          </div>
        </div>

        <div class="receipt-section">
          <h3>Customer Information</h3>
          <div class="receipt-row">
            <span>Name:</span>
            <span>{{ booking.fullName }}</span>
          </div>
          <div class="receipt-row">
            <span>Email:</span>
            <span>{{ booking.email }}</span>
          </div>
          <div class="receipt-row">
            <span>Phone:</span>
            <span>{{ booking.phone }}</span>
          </div>
          <div v-if="booking.deliveryOption === 'Delivery'" class="receipt-row">
            <span>Delivery Address:</span>
            <span class="address">{{ booking.address }}</span>
          </div>
        </div>

        <div class="receipt-section">
          <h3>Payment Details</h3>
          <div class="receipt-row">
            <span>Payment Method:</span>
            <span>{{ booking.paymentMethod }}</span>
          </div>
          <div v-if="booking.paymentMethod === 'PayPal'" class="receipt-row">
            <span>Transaction ID:</span>
            <span class="transaction-id">{{ paypalTransactionId }}</span>
          </div>
          <div class="receipt-row">
            <span>Payment Date:</span>
            <span>{{ formatDate(new Date()) }}</span>
          </div>
          <div class="receipt-row">
            <span>Payment Status:</span>
            <span class="status-confirmed">✅ Confirmed</span>
          </div>
        </div>

        <div class="receipt-section">
          <h3>Amount Breakdown</h3>
          <div class="receipt-row">
            <span>Subtotal ({{ totalDays }} days):</span>
            <span>₱{{ subtotal }}</span>
          </div>
          <div v-if="userLoyalty.activeDiscount > 0" class="receipt-row discount">
            <span>Loyalty Discount ({{ userLoyalty.activeDiscount }}%):</span>
            <span>-₱{{ loyaltyDiscountAmount }}</span>
          </div>
          <div class="receipt-row">
            <span>Delivery Fee:</span>
            <span>₱{{ deliveryFee }}</span>
          </div>
          <div class="receipt-row">
            <span>Admin Fee (10%):</span>
            <span>₱{{ adminFee }}</span>
          </div>
          <div v-if="useWalletBalance && userWallet.balance > 0" class="receipt-row wallet">
            <span>Wallet Deduction:</span>
            <span>-₱{{ Math.min(userWallet.balance, totalPriceAfterDiscount) }}</span>
          </div>
          <div class="receipt-row total">
            <span><strong>Total Amount:</strong></span>
            <span><strong>₱{{ finalAmountToPay }}</strong></span>
          </div>
        </div>
      </div>

      <div class="receipt-actions">
        <button class="save-receipt-btn" @click="saveReceipt">
          💾 Save Receipt
        </button>
        <button class="close-receipt-btn" @click="closeReceipt">
          👍 Got It!
        </button>
      </div>

      <div class="receipt-footer">
        <p>📞 The shop owner will contact you to confirm delivery/pickup details.</p>
        <p v-if="booking.paymentMethod === 'COD'" class="cod-reminder">
          💵 <strong>Reminder:</strong> Please prepare exact amount (₱{{ finalAmountToPay }}) for {{ booking.deliveryOption.toLowerCase() }}.
        </p>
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
import { auth, db } from "../firebase/config";
import { onAuthStateChanged, signOut } from "firebase/auth";
import { 
  collection, 
  getDocs, 
  doc, 
  getDoc, 
  addDoc, 
  serverTimestamp,
  query,
  where,
  updateDoc,
  increment
} from "firebase/firestore";

// PAYPAL SDK LOADER
const loadScript = (src) => {
  return new Promise((resolve, reject) => {
    const script = document.createElement('script');
    script.src = src;
    script.onload = resolve;
    script.onerror = reject;
    document.head.appendChild(script);
  });
};

export default {
  name: "UserDashboard",
  data() {
    return {
      userName: "",
      currentPage: "browse",
      searchQuery: "",
      category: "",
      priceRange: 5000,
      minRating: 0,
      availabilityDate: "",
      machines: [],
      allBookings: [],
       showMobileMenu: false,
    showReceipt: false,
    receiptData: null,
    bookingReference: null,
      machineFeedbacks: [],
      showBooking: false,
      showDetails: false,
      showFullImage: false,
      showTermsModal: false,
      showCalendar: false,
      showReceipt: false,
      fullImageUrl: "",
      selectedMachine: {},
      ownerDetails: null,
      booking: {
        fullName: "",
        phone: "",
        email: "",
        address: "",
        deliveryOption: "Delivery",
        startDate: "",
        endDate: "",
        paymentMethod: "",
        suggestions: "",
        agreeTerms: false
      },
      loadingBooking: false,
      bookingMachineStatus: "checking",
      currentMonth: new Date(),
      calendarDays: [],
      deliveryFee: 0,
      calculatedDistance: 0,
      deliveryFeeCalculated: false,
      calculatingDelivery: false,
      shops: [],
      selectedShopFromMap: null,
      filters: {
        shop: ''
      },
      userLoyalty: {
        level: "New Member",
        activeDiscount: 0,
        loyaltyDiscount: 0,
        progress: 0,
        bookingsLeft: 0,
        nextLevel: "Bronze"
      },
      userWallet: {
        balance: 0,
        totalEarned: 0,
        totalSpent: 0
      },
      useWalletBalance: false,
      paypalLoaded: false,
      processingPayPal: false,
      paypalTransactionId: null,
      receiptData: null
    };
  },

  computed: {
    filteredMachines() {
      let filtered = this.machines;

      if (this.selectedShopFromMap) {
        filtered = filtered.filter(machine => 
          machine.shopName === this.selectedShopFromMap.shopName
        );
      } else if (this.filters.shop) {
        const shop = this.shops.find(s => s.id === this.filters.shop);
        if (shop) {
          filtered = filtered.filter(machine => 
            machine.shopName === shop.shopName
          );
        }
      }

      return filtered.filter(
        (m) =>
          m.price <= this.priceRange &&
          (this.category === "" || m.type === this.category) &&
          (this.searchQuery === "" || m.name.toLowerCase().includes(this.searchQuery.toLowerCase())) &&
          (this.minRating === 0 || (m.averageRating || 0) >= this.minRating)
      );
    },

    totalDays() {
      const s = this.booking.startDate ? new Date(this.booking.startDate) : null;
      const e = this.booking.endDate ? new Date(this.booking.endDate) : null;
      if (!s || !e || isNaN(s) || isNaN(e)) return 0;
      
      const diffMs = e - s;
      const days = Math.ceil(diffMs / (1000 * 60 * 60 * 24));
      return days >= 0 ? days : 0;
    },

    subtotal() {
      const days = this.totalDays || 0;
      const pricePerDay = Number(this.selectedMachine.price || 0);
      return pricePerDay * days;
    },

    loyaltyDiscountAmount() {
      return Math.round(this.subtotal * (this.userLoyalty.activeDiscount / 100));
    },

    adminFee() {
      const rentalAmount = this.subtotal - this.loyaltyDiscountAmount;
      return Math.round(rentalAmount * 0.10);
    },

    totalPriceAfterDiscount() {
      const rentalAmount = this.subtotal - this.loyaltyDiscountAmount;
      return rentalAmount + this.deliveryFee;
    },

    finalAmountToPay() {
      const baseAmount = this.totalPriceAfterDiscount;
      
      if (this.useWalletBalance && this.userWallet.balance > 0) {
        const walletDeduction = Math.min(this.userWallet.balance, baseAmount);
        return baseAmount - walletDeduction;
      }
      return baseAmount;
    },

    currentMonthName() {
      return this.currentMonth.toLocaleDateString('en-US', { 
        month: 'long', 
        year: 'numeric' 
      });
    },

    isFormValid() {
      const basicValid = this.booking.fullName && 
           this.booking.phone && 
           this.booking.email && 
           this.booking.address && 
           this.booking.startDate && 
           this.booking.endDate && 
           this.booking.paymentMethod && 
           this.booking.agreeTerms &&
           this.bookingMachineStatus !== 'rented' &&
           !this.calculatingDelivery;

      // For Delivery, ensure fee is calculated
      if (this.booking.deliveryOption === 'Delivery') {
        return basicValid && this.deliveryFeeCalculated;
      }

      return basicValid;
    }
  },

  methods: {
    // ✅ CHECK IF COMING FROM MAP VIEW
    checkMapViewRedirect() {
      const selectedShopData = localStorage.getItem('selectedShopFromMap');
      
      if (selectedShopData) {
        try {
          const shop = JSON.parse(selectedShopData);
          this.selectedShopFromMap = shop;
          console.log('📍 Loaded shop from map view:', shop.shopName);
          localStorage.removeItem('selectedShopFromMap');
        } catch (error) {
          console.error('Error parsing shop data from map:', error);
        }
      }
    },

      showBookingReceipt(bookingRef, paymentMethod, transactionId = null) {
    this.bookingReference = bookingRef;
    this.receiptData = {
      bookingRef: bookingRef,
      paymentMethod: paymentMethod,
      transactionId: transactionId,
      machineName: this.selectedMachine.name,
      machineID: this.selectedMachine.machineID,
      dates: `${this.booking.startDate} to ${this.booking.endDate}`,
      totalDays: this.totalDays,
      subtotal: this.subtotal,
      loyaltyDiscount: this.loyaltyDiscountAmount,
      deliveryFee: this.deliveryFee,
      adminFee: this.adminFee,
      walletDeduction: this.useWalletBalance ? Math.min(this.userWallet.balance, this.totalPriceAfterDiscount) : 0,
      finalAmount: this.finalAmountToPay,
      userName: this.booking.fullName,
      userEmail: this.booking.email,
      userPhone: this.booking.phone,
      deliveryOption: this.booking.deliveryOption,
      address: this.booking.address
    };
    
    // Show receipt modal
    this.showReceipt = true;
    this.showBooking = false;
  },

  // ✅ UPDATE BOOKING SUBMISSION TO INCLUDE RECEIPT
  async submitBookingToFirebase() {
    const user = auth.currentUser;
    if (!user) {
      this.showNotificationMessage('User not authenticated. Please log in again.', 'error');
      return;
    }

    // Calculate amounts
    const rentalAmount = this.subtotal - this.loyaltyDiscountAmount;
    const adminFee = Math.round(rentalAmount * 0.10);
    const totalPrice = rentalAmount + this.deliveryFee;
    const finalAmount = this.useWalletBalance && this.userWallet.balance > 0 ? 
      totalPrice - Math.min(this.userWallet.balance, totalPrice) : 
      totalPrice;

    // Process wallet deduction
    let walletDeduction = 0;
    if (this.useWalletBalance && this.userWallet.balance > 0) {
      walletDeduction = Math.min(this.userWallet.balance, totalPrice);
      if (walletDeduction > 0) {
        await this.updateWalletBalance(walletDeduction);
      }
    }

    // Set payment status
    let paymentStatus = 'pending';
    let transactionId = null;
    let paypalVerified = false;

    if (this.booking.paymentMethod === 'PayPal') {
      paymentStatus = 'pending_admin_approval';
      transactionId = this.paypalTransactionId;
      paypalVerified = true;
    } else if (this.booking.paymentMethod === 'COD') {
      paymentStatus = 'pending';
    }

    // Prepare booking data
    const bookingData = {
      machineID: this.selectedMachine.id,
      machineName: this.selectedMachine.name,
      machineImage: this.selectedMachine.image,
      ownerUID: this.selectedMachine.ownerUID || null,
      userUID: user.uid,
      userName: this.booking.fullName,
      
      // Personal Information
      fullName: this.booking.fullName,
      phone: this.booking.phone,
      email: this.booking.email,
      address: this.booking.address,
      
      // Booking Details
      deliveryOption: this.booking.deliveryOption,
      deliveryFee: this.deliveryFee,
      deliveryDistance: this.calculatedDistance,
      startDate: this.booking.startDate,
      endDate: this.booking.endDate,
      totalDays: this.totalDays,
      
      // Pricing
      pricePerDay: Number(this.selectedMachine.price || 0),
      subtotal: this.subtotal,
      adminFee: adminFee,
      adminFeePercentage: 10,
      loyaltyDiscount: this.userLoyalty.activeDiscount,
      loyaltyDiscountAmount: this.loyaltyDiscountAmount,
      
      // Payment
      walletUsed: this.useWalletBalance,
      walletDeduction: walletDeduction,
      finalAmount: Number(finalAmount),
      paymentMethod: this.booking.paymentMethod,
      paymentStatus: paymentStatus,
      transactionId: transactionId,
      paypalVerified: paypalVerified,
      paypalTransactionId: transactionId,
      
      // Additional Info
      suggestions: this.booking.suggestions || "",
      status: "pending",
      createdAt: serverTimestamp(),
      updatedAt: serverTimestamp()
    };

    console.log('📦 Submitting booking data:', bookingData);

    // Submit to Firebase
    const bookingRef = await addDoc(collection(db, "bookings"), bookingData);
    
    console.log("✅ Booking submitted successfully. ID:", bookingRef.id);

    // ✅ SHOW RECEIPT AFTER SUCCESSFUL BOOKING
    this.showBookingReceipt(bookingRef.id, this.booking.paymentMethod, transactionId);
    
    // Refresh data
    await this.loadAllBookings();
    await this.filterByDate();
  },

  // ✅ MOBILE MENU TOGGLE
  toggleMobileMenu() {
    this.showMobileMenu = !this.showMobileMenu;
  },

  // ✅ CLOSE MOBILE MENU WHEN NAVIGATING
  navigateTo(p) {
    this.showMobileMenu = false;
    const r = {
      mapview: "/user-mapview",
      books: "/user-books",
      notifications: "/user-notifications",
      profile: "/user-profile",
    };
    if (r[p]) window.location.href = r[p];
  },

    // ✅ CLEAR SHOP FILTER
    clearShopFilter() {
      this.selectedShopFromMap = null;
      this.filters.shop = '';
      console.log('🗺️ Cleared shop filter - showing all shops');
      this.fetchMachines();
    },

    // ✅ FIXED: SIMPLIFIED BOOKING SUBMISSION
    async handleBookingSubmit() {
      console.log('🔄 Starting booking submission...');
      
      // Basic validation
      if (!this.isFormValid) {
        this.showNotificationMessage('Please complete all required fields correctly.', 'error');
        return;
      }

      // For PayPal, ensure payment is completed
      if (this.booking.paymentMethod === 'PayPal' && !this.paypalTransactionId) {
        this.showNotificationMessage('Please complete PayPal payment first.', 'info');
        return;
      }

      this.loadingBooking = true;

      try {
        await this.submitBookingToFirebase();
      } catch (error) {
        console.error('❌ Booking submission failed:', error);
        this.showNotificationMessage('Error submitting booking. Please try again.', 'error');
      } finally {
        this.loadingBooking = false;
      }
    },

    // ✅ FIXED: SINGLE BOOKING SUBMISSION METHOD
    async submitBookingToFirebase() {
      const user = auth.currentUser;
      if (!user) {
        this.showNotificationMessage('User not authenticated. Please log in again.', 'error');
        return;
      }

      // Calculate amounts
      const rentalAmount = this.subtotal - this.loyaltyDiscountAmount;
      const adminFee = Math.round(rentalAmount * 0.10);
      const totalPrice = rentalAmount + this.deliveryFee;
      const finalAmount = this.useWalletBalance && this.userWallet.balance > 0 ? 
        totalPrice - Math.min(this.userWallet.balance, totalPrice) : 
        totalPrice;

      // Process wallet deduction
      let walletDeduction = 0;
      if (this.useWalletBalance && this.userWallet.balance > 0) {
        walletDeduction = Math.min(this.userWallet.balance, totalPrice);
        if (walletDeduction > 0) {
          await this.updateWalletBalance(walletDeduction);
        }
      }

      // Set payment status
      let paymentStatus = 'pending';
      let transactionId = null;
      let paypalVerified = false;

      if (this.booking.paymentMethod === 'PayPal') {
        paymentStatus = 'pending_admin_approval';
        transactionId = this.paypalTransactionId;
        paypalVerified = true;
      } else if (this.booking.paymentMethod === 'COD') {
        paymentStatus = 'pending';
      }

      // Prepare booking data
      const bookingData = {
        machineID: this.selectedMachine.id,
        machineName: this.selectedMachine.name,
        machineImage: this.selectedMachine.image,
        ownerUID: this.selectedMachine.ownerUID || null,
        userUID: user.uid,
        userName: this.booking.fullName,
        
        // Personal Information
        fullName: this.booking.fullName,
        phone: this.booking.phone,
        email: this.booking.email,
        address: this.booking.address,
        
        // Booking Details
        deliveryOption: this.booking.deliveryOption,
        deliveryFee: this.deliveryFee,
        deliveryDistance: this.calculatedDistance,
        startDate: this.booking.startDate,
        endDate: this.booking.endDate,
        totalDays: this.totalDays,
        
        // Pricing
        pricePerDay: Number(this.selectedMachine.price || 0),
        subtotal: this.subtotal,
        adminFee: adminFee,
        adminFeePercentage: 10,
        loyaltyDiscount: this.userLoyalty.activeDiscount,
        loyaltyDiscountAmount: this.loyaltyDiscountAmount,
        
        // Payment
        walletUsed: this.useWalletBalance,
        walletDeduction: walletDeduction,
        finalAmount: Number(finalAmount),
        paymentMethod: this.booking.paymentMethod,
        paymentStatus: paymentStatus,
        transactionId: transactionId,
        paypalVerified: paypalVerified,
        paypalTransactionId: transactionId,
        
        // Additional Info
        suggestions: this.booking.suggestions || "",
        status: "pending",
        createdAt: serverTimestamp(),
        updatedAt: serverTimestamp()
      };

      console.log('📦 Submitting booking data:', bookingData);

      // Submit to Firebase
      const bookingRef = await addDoc(collection(db, "bookings"), bookingData);
      
      console.log("✅ Booking submitted successfully. ID:", bookingRef.id);

      // Show success message
      let successMessage = '🎉 Booking submitted successfully!';
      successMessage += `\n\n📋 Booking Reference: ${bookingRef.id}`;
      
      if (this.userLoyalty.activeDiscount > 0) {
        successMessage += `\n🎉 You saved ₱${this.loyaltyDiscountAmount} with your ${this.userLoyalty.level} loyalty discount!`;
      }
      
      if (walletDeduction > 0) {
        successMessage += `\n💳 ₱${walletDeduction} was deducted from your wallet.`;
      }
      
      if (this.booking.paymentMethod === 'COD') {
        successMessage += '\n\n💵 **Cash on Delivery/Pickup Selected**';
        successMessage += '\n💰 Please prepare exact amount upon delivery/pickup:';
        successMessage += `\n💸 Total Amount: ₱${finalAmount}`;
      }
      
      if (this.bookingMachineStatus === 'reserved') {
        successMessage += '\n\n⚠️ Note: Your booking is pending due to existing reservations. The owner will review and confirm availability.';
      }
      
      successMessage += '\n👨‍💼 The owner will contact you to confirm your booking.';
      
      this.showNotificationMessage(successMessage, 'success');
      
      // Close modal and reset
      this.showBooking = false;
      this.resetBookingForm();
      
      // Refresh data
      await this.loadAllBookings();
      await this.filterByDate();
    },

    // ✅ FIXED: NOTIFICATION METHOD
    showNotificationMessage(message, type = 'info') {
      // Simple alert version for now
      const icon = {
        success: '✅',
        error: '❌', 
        info: '💡',
        warning: '⚠️'
      }[type];
      
      alert(`${icon} ${message}`);
    },

    // ✅ DELIVERY FEE CALCULATION
    async calculateDeliveryFee() {
      if (this.booking.deliveryOption === "Pickup") {
        this.deliveryFee = 0;
        this.calculatedDistance = 0;
        this.deliveryFeeCalculated = true;
        return;
      }

      if (!this.booking.address || !this.ownerDetails?.shopAddress) {
        this.deliveryFee = 0;
        this.calculatedDistance = 0;
        this.deliveryFeeCalculated = false;
        return;
      }

      this.calculatingDelivery = true;
      this.deliveryFeeCalculated = false;

      try {
        await new Promise(resolve => setTimeout(resolve, 1000));
        
        const distance = this.calculateSimpleDistance(
          this.ownerDetails.shopAddress,
          this.booking.address
        );

        this.calculatedDistance = distance;
        this.deliveryFee = this.calculateFeeByDistance(distance);
        this.deliveryFeeCalculated = true;

        console.log('🚚 Delivery fee calculated:', {
          distance: distance,
          fee: this.deliveryFee,
          from: this.ownerDetails.shopAddress,
          to: this.booking.address
        });

      } catch (error) {
        console.error("Error calculating delivery fee:", error);
        this.fallbackDistanceCalculation();
      } finally {
        this.calculatingDelivery = false;
      }
    },

    // ✅ SIMPLE DISTANCE CALCULATION
    calculateSimpleDistance(shopAddress, userAddress) {
      const shopLower = shopAddress.toLowerCase();
      const userLower = userAddress.toLowerCase();
      
      console.log('📍 Calculating distance between:');
      console.log('📍 Shop:', shopLower);
      console.log('📍 User:', userLower);

      // SAME EXACT ADDRESS
      if (shopLower === userLower) {
        console.log('📍 Same exact address - 0.5 km');
        return 0.5;
      }

      // MACATOC TO BAGONG SILANG - EXACT DISTANCE
      if ((shopLower.includes('macatoc') && userLower.includes('bagong silang')) || 
          (shopLower.includes('bagong silang') && userLower.includes('macatoc'))) {
        console.log('📍 Macatoc to Bagong Silang - 4.2 km');
        return 4.2;
      }

      // CHECK FOR SAME BARANGAY IN VICTORIA
      const victoriaBarangays = ['macatoc', 'poblacion', 'bagong silang', 'bambanin', 'caniwan'];
      
      let shopBarangay = '';
      let userBarangay = '';
      
      for (const barangay of victoriaBarangays) {
        if (shopLower.includes(barangay)) shopBarangay = barangay;
        if (userLower.includes(barangay)) userBarangay = barangay;
      }

      // SAME BARANGAY
      if (shopBarangay && userBarangay && shopBarangay === userBarangay) {
        console.log('📍 Same barangay:', shopBarangay, '- 0.5-2 km');
        return Math.random() * 1.5 + 0.5;
      }

      // DIFFERENT BARANGAYS BUT SAME MUNICIPALITY
      if (shopBarangay && userBarangay) {
        console.log('📍 Different barangays in Victoria:', shopBarangay, 'to', userBarangay);
        
        const barangayDistances = {
          'macatoc-poblacion': 3,
          'macatoc-bambanin': 3.5,
          'macatoc-caniwan': 4.8,
          'poblacion-bagong silang': 5.8,
          'poblacion-bambanin': 6,
          'poblacion-caniwan': 4.1,
          'bagong silang-bambanin': 2.1,
          'bagong silang-caniwan': 3.2,
        };

        const route1 = `${shopBarangay}-${userBarangay}`;
        const route2 = `${userBarangay}-${shopBarangay}`;

        if (barangayDistances[route1]) {
          console.log('📍 Known distance:', barangayDistances[route1], 'km');
          return barangayDistances[route1];
        }
        if (barangayDistances[route2]) {
          console.log('📍 Known distance (reverse):', barangayDistances[route2], 'km');
          return barangayDistances[route2];
        }

        console.log('📍 Unknown barangay combination - estimating 3-8 km');
        return Math.random() * 5 + 3;
      }

      // SAME MUNICIPALITY (VICTORIA) BUT UNKNOWN BARANGAYS
      if (shopLower.includes('victoria') && userLower.includes('victoria')) {
        console.log('📍 Same municipality (Victoria) - 2-10 km');
        return Math.random() * 8 + 5;
      }

      // DIFFERENT MUNICIPALITIES
      console.log('📍 Different municipalities - 10-30 km');
      return Math.random() * 20 + 10;
    },

    // ✅ AFFORDABLE DELIVERY FEE CALCULATION
    calculateFeeByDistance(distance) {
      if (distance <= 1) return 0;
      if (distance <= 3) return 20;
      if (distance <= 5) return 30;
      if (distance <= 8) return 40;
      if (distance <= 12) return 60;
      if (distance <= 18) return 80;
      if (distance <= 25) return 100;
      return 120;
    },

    // ✅ FALLBACK DISTANCE CALCULATION
    fallbackDistanceCalculation() {
      this.calculatedDistance = 5 + Math.random() * 10;
      this.deliveryFee = this.calculateFeeByDistance(this.calculatedDistance);
      this.deliveryFeeCalculated = true;
      console.log('🔄 Using fallback delivery calculation');
    },

    // ✅ DELIVERY AREA CLASSIFICATION
    getDeliveryAreaClassification() {
      const distance = this.calculatedDistance;
      if (distance <= 1) return "Same Location 🎉 FREE";
      if (distance <= 3) return "Same Barangay";
      if (distance <= 8) return "Nearby Area";
      if (distance <= 15) return "Within Town";
      if (distance <= 25) return "Adjacent Municipality";
      return "Distant Area";
    },

    // ✅ CALCULATE FINAL PRICE
    calculateFinalPrice() {
      console.log('💰 Recalculating final price with wallet:', this.useWalletBalance);
    },

    // PAYPAL INTEGRATION
    async initializePayPal() {
      try {
        if (window.paypal) {
          this.paypalLoaded = true;
          console.log('✅ PayPal already loaded');
          return;
        }

        await loadScript('https://www.paypal.com/sdk/js?client-id=AaZhKx1Hvkme-7veZn6QT2EqPstbz2yePoKm8qFJQNwl3SCMYvP5xkU5zxjmrBJv_VqpL0k-N3OYz8me&currency=PHP');
        
        this.paypalLoaded = true;
        console.log('✅ PayPal SDK loaded successfully');
        
      } catch (error) {
        console.error('❌ Failed to load PayPal SDK:', error);
        this.paypalLoaded = false;
      }
    },

    // ✅ FIXED: PAYPAL BUTTON INITIALIZATION
    initializePayPalButton() {
      if (!this.paypalLoaded || this.booking.paymentMethod !== 'PayPal') {
        return;
      }

      try {
        const container = document.getElementById('paypal-button-container');
        if (!container) return;

        container.innerHTML = '';

        window.paypal.Buttons({
          style: {
            layout: 'vertical',
            color: 'blue',
            shape: 'rect',
            label: 'paypal'
          },
          
          createOrder: (data, actions) => {
            return actions.order.create({
              purchase_units: [{
                amount: {
                  value: (this.finalAmountToPay).toFixed(2),
                  currency_code: 'PHP'
                },
                description: `Videoke Booking: ${this.selectedMachine.name}`
              }]
            });
          },

          onApprove: async (data, actions) => {
            this.processingPayPal = true;
            this.loadingBooking = true;
            
            try {
              const details = await actions.order.capture();
              console.log('✅ PayPal payment successful:', details);
              this.paypalTransactionId = details.id;
              
              // Auto-submit booking after PayPal payment
              await this.submitBookingToFirebase();
              
            } catch (error) {
              console.error('❌ PayPal capture error:', error);
              this.showNotificationMessage('Payment failed: ' + error.message, 'error');
            } finally {
              this.processingPayPal = false;
              this.loadingBooking = false;
            }
          },

          onError: (err) => {
            console.error('❌ PayPal error:', err);
            this.showNotificationMessage('Payment failed. Please try again or use Cash on Delivery.', 'error');
          },

          onCancel: () => {
            console.log('⚠️ PayPal payment cancelled by user');
            this.showNotificationMessage('Payment cancelled. You can try again or use Cash on Delivery.', 'info');
          }

        }).render('#paypal-button-container');

      } catch (error) {
        console.error('❌ PayPal button initialization failed:', error);
      }
    },

    // ✅ FIXED: PAYMENT METHOD CHANGE
    handlePaymentMethodChange() {
      this.paypalTransactionId = null;
      
      if (this.booking.paymentMethod === 'PayPal') {
        this.$nextTick(() => {
          setTimeout(() => {
            this.initializePayPalButton();
          }, 500);
        });
      }
    },

    // ✅ FIXED: RESET BOOKING FORM
    resetBookingForm() {
      this.booking = {
        fullName: "",
        phone: "",
        email: "",
        address: "",
        deliveryOption: "Delivery",
        startDate: this.availabilityDate || this.getTodayDate(),
        endDate: "",
        paymentMethod: "",
        suggestions: "",
        agreeTerms: false
      };
      this.deliveryFee = 0;
      this.calculatedDistance = 0;
      this.deliveryFeeCalculated = false;
      this.calculatingDelivery = false;
      this.useWalletBalance = false;
      this.bookingMachineStatus = "checking";
      this.paypalTransactionId = null;
    },

    // RECEIPT METHODS
    closeReceipt() {
      this.showReceipt = false;
      this.showBooking = false;
      this.paypalTransactionId = null;
    },

    async saveReceipt() {
      try {
        const receiptContent = document.querySelector('.receipt-content').innerHTML;
        const printWindow = window.open('', '_blank');
        printWindow.document.write(`
          <!DOCTYPE html>
          <html>
          <head>
            <title>KareBook Receipt</title>
            <style>
              body { font-family: Arial, sans-serif; padding: 20px; }
              .receipt-header { text-align: center; margin-bottom: 20px; }
              .receipt-section { margin: 15px 0; }
              .receipt-row { display: flex; justify-content: space-between; margin: 5px 0; }
              .total { border-top: 2px solid #000; padding-top: 10px; margin-top: 10px; }
              .transaction-id { font-family: monospace; font-size: 12px; }
            </style>
          </head>
          <body>
            ${receiptContent}
          </body>
          </html>
        `);
        printWindow.document.close();
        printWindow.print();
        
        await this.saveReceiptToNotifications();
        
      } catch (error) {
        console.error('Error saving receipt:', error);
        alert('Error saving receipt. Please try printing instead.');
      }
    },

    async saveReceiptToNotifications() {
      try {
        const user = auth.currentUser;
        if (!user) return;

        const notificationData = {
          type: 'receipt',
          title: 'Payment Receipt - PayPal',
          message: `Payment completed for ${this.selectedMachine.name}`,
          bookingId: this.receiptData.bookingId,
          amount: this.finalAmountToPay,
          transactionId: this.paypalTransactionId,
          date: new Date(),
          userId: user.uid,
          read: false,
          createdAt: serverTimestamp()
        };

        await addDoc(collection(db, "notifications"), notificationData);
        console.log('✅ Receipt saved to notifications');
        
      } catch (error) {
        console.error('Error saving receipt to notifications:', error);
      }
    },

    // WALLET MANAGEMENT
    async loadUserWallet(uid) {
      try {
        const walletRef = doc(db, "wallets", uid);
        const walletSnap = await getDoc(walletRef);
        if (walletSnap.exists()) {
          const walletData = walletSnap.data();
          this.userWallet = {
            balance: walletData.balance || 0,
            totalEarned: walletData.totalEarned || 0,
            totalSpent: walletData.totalSpent || 0
          };
        } else {
          await this.createUserWallet(uid);
        }
      } catch (error) {
        console.error("Error loading user wallet:", error);
        this.userWallet = { balance: 0, totalEarned: 0, totalSpent: 0 };
      }
    },

    async createUserWallet(uid) {
      try {
        const walletRef = doc(db, "wallets", uid);
        await updateDoc(walletRef, {
          userId: uid,
          balance: 0,
          totalEarned: 0,
          totalSpent: 0,
          createdAt: new Date(),
          updatedAt: new Date()
        }, { merge: true });
      } catch (error) {
        console.error("Error creating user wallet:", error);
      }
    },

    async updateWalletBalance(amount) {
      try {
        const user = auth.currentUser;
        if (!user) return;

        const walletRef = doc(db, "wallets", user.uid);
        await updateDoc(walletRef, {
          balance: increment(-amount),
          totalSpent: increment(amount),
          updatedAt: new Date()
        });

        this.userWallet.balance -= amount;
        this.userWallet.totalSpent += amount;

        console.log(`💰 Wallet updated: -₱${amount}`);

      } catch (error) {
        console.error("Error updating wallet balance:", error);
        throw error;
      }
    },

    // LOYALTY SYSTEM
    async loadUserLoyalty(uid) {
      try {
        const loyaltyRef = doc(db, "loyalty", uid);
        const loyaltySnap = await getDoc(loyaltyRef);
        if (loyaltySnap.exists()) {
          const loyaltyData = loyaltySnap.data();
          this.userLoyalty = {
            level: loyaltyData.level || "New Member",
            activeDiscount: loyaltyData.activeDiscount || 0,
            loyaltyDiscount: loyaltyData.loyaltyDiscount || 0,
            progress: loyaltyData.progress || 0,
            bookingsLeft: loyaltyData.bookingsLeft || 0,
            nextLevel: loyaltyData.nextLevel || "Bronze"
          };
        }
      } catch (error) {
        console.error("Error loading user loyalty:", error);
      }
    },

    async detectUser() {
      onAuthStateChanged(auth, async (user) => {
        if (!user) {
          window.location.href = "/";
          return;
        }
        try {
          const userRef = doc(db, "users", user.uid);
          const userSnap = await getDoc(userRef);
          this.userName = userSnap.exists()
            ? userSnap.data().firstName
            : user.displayName || user.email.split("@")[0];
          
          await this.loadUserLoyalty(user.uid);
          await this.loadUserWallet(user.uid);
        } catch (err) {
          console.error("Error detecting user:", err);
          this.userName = "Guest";
        }
      });
    },

    async fetchMachines() {
      try {
        const querySnapshot = await getDocs(collection(db, "videokeMachines"));
        this.machines = querySnapshot.docs.map((d) => ({ 
          id: d.id,
          machineID: d.data().machineID || d.id,
          ...d.data(),
          features: d.data().features || ["50,000 Songs", "Dual Wireless Mics", "Echo Effect", "LED Display"],
          averageRating: 0,
          totalReviews: 0,
        }));
        
        await this.loadMachineRatings();
        await this.loadAllBookings();
        await this.loadShops();
        this.checkMapViewRedirect();
      } catch (err) {
        console.error("Error fetching machines:", err);
      }
    },

    async loadShops() {
      try {
        const ownersSnapshot = await getDocs(collection(db, "owners"));
        this.shops = ownersSnapshot.docs
          .filter(doc => doc.data().shopStatus === "approved")
          .map(doc => ({
            id: doc.id,
            ...doc.data()
          }));
        console.log('🏪 Loaded shops:', this.shops.length);
      } catch (error) {
        console.error("Error loading shops:", error);
      }
    },

    // LOAD MACHINE RATINGS FROM FEEDBACKS
    async loadMachineRatings() {
      try {
        const feedbacksSnapshot = await getDocs(collection(db, "feedbacks"));
        const allFeedbacks = feedbacksSnapshot.docs.map(doc => ({
          id: doc.id,
          ...doc.data()
        }));

        this.machines = this.machines.map(machine => {
          const machineFeedbacks = allFeedbacks.filter(
            feedback => feedback.machineID === machine.id || 
                       feedback.machineName === machine.name
          );

          const totalRating = machineFeedbacks.reduce((sum, feedback) => sum + feedback.rating, 0);
          const averageRating = machineFeedbacks.length > 0 ? totalRating / machineFeedbacks.length : 0;

          return {
            ...machine,
            averageRating,
            totalReviews: machineFeedbacks.length
          };
        });

      } catch (error) {
        console.error("Error loading machine ratings:", error);
      }
    },

    // LOAD ALL BOOKINGS FOR DATE FILTERING
    async loadAllBookings() {
      try {
        const bookingsSnapshot = await getDocs(collection(db, "bookings"));
        this.allBookings = bookingsSnapshot.docs.map(doc => ({
          id: doc.id,
          ...doc.data()
        }));
      } catch (error) {
        console.error("Error loading bookings:", error);
      }
    },

    // REAL-TIME AVAILABILITY CHECK FROM FIREBASE
    async checkMachineAvailability() {
      if (!this.booking.startDate || !this.booking.endDate || !this.selectedMachine) {
        this.bookingMachineStatus = "checking";
        return;
      }

      const startDate = new Date(this.booking.startDate);
      const endDate = new Date(this.booking.endDate);

      try {
        this.bookingMachineStatus = "checking";
        
        const conflictQuery = query(
          collection(db, "bookings"),
          where("machineID", "==", this.selectedMachine.id),
          where("status", "in", ["pending", "approved", "confirmed"]),
          where("startDate", "<=", endDate),
          where("endDate", ">=", startDate)
        );

        const conflictingBookings = await getDocs(conflictQuery);
        
        if (!conflictingBookings.empty) {
          console.log('❌ Found conflicting bookings:', conflictingBookings.docs.map(d => ({
            id: d.id,
            status: d.data().status,
            dates: `${d.data().startDate} to ${d.data().endDate}`
          })));
          
          const confirmedConflict = conflictingBookings.docs.find(doc => 
            doc.data().status === 'confirmed' || doc.data().paymentStatus === 'paid'
          );
          
          const approvedConflict = conflictingBookings.docs.find(doc => 
            doc.data().status === 'approved'
          );
          
          const pendingConflict = conflictingBookings.docs.find(doc => 
            doc.data().status === 'pending'
          );
          
          if (confirmedConflict || approvedConflict) {
            this.bookingMachineStatus = 'rented';
          } else if (pendingConflict) {
            this.bookingMachineStatus = 'reserved';
          }
        } else {
          this.bookingMachineStatus = 'available';
        }
      } catch (error) {
        console.error("Error checking availability:", error);
        this.bookingMachineStatus = "error";
        this.fallbackLocalAvailabilityCheck();
      }
    },

    // FALLBACK LOCAL CHECKING
    fallbackLocalAvailabilityCheck() {
      if (!this.booking.startDate || !this.booking.endDate || !this.selectedMachine) {
        this.bookingMachineStatus = "checking";
        return;
      }

      const startDate = new Date(this.booking.startDate);
      const endDate = new Date(this.booking.endDate);

      const machineBookings = this.allBookings.filter(
        booking => booking.machineID === this.selectedMachine.id && 
                  booking.status !== 'cancelled'
      );

      let status = 'available';

      for (const booking of machineBookings) {
        const bookingStart = new Date(booking.startDate);
        const bookingEnd = new Date(booking.endDate);
        
        const hasOverlap = startDate <= bookingEnd && endDate >= bookingStart;
        
        if (hasOverlap) {
          if (booking.status === 'confirmed' || booking.paymentStatus === 'paid' || booking.status === 'approved') {
            status = 'rented';
            break;
          } else if (booking.status === 'pending') {
            status = 'reserved';
          }
        }
      }

      this.bookingMachineStatus = status;
    },

    getBookingStatusMessage() {
      switch (this.bookingMachineStatus) {
        case 'available':
          return '✅ This machine is available for your selected dates';
        case 'reserved':
          return '⚠️ This machine has pending reservations for your selected dates. Please choose different dates or contact the shop.';
        case 'rented':
          return '❌ This machine is already rented for your selected dates. Please choose different dates.';
        case 'checking':
          return '⏳ Checking availability...';
        case 'error':
          return '❓ Unable to check availability. Please try again.';
        default:
          return '📅 Select dates to check availability';
      }
    },

    // FILTER MACHINES BY DATE AVAILABILITY
    async filterByDate() {
      if (!this.availabilityDate) {
        this.machines = this.machines.map(machine => ({
          ...machine,
          dateStatus: undefined
        }));
        return;
      }

      const selectedDate = new Date(this.availabilityDate);
      
      this.machines = this.machines.map(machine => {
        const machineBookings = this.allBookings.filter(
          booking => booking.machineID === machine.id && 
                    booking.status !== 'cancelled'
        );

        let dateStatus = 'available';

        for (const booking of machineBookings) {
          const startDate = new Date(booking.startDate);
          const endDate = new Date(booking.endDate);
          
          if (selectedDate >= startDate && selectedDate <= endDate) {
            if (booking.status === 'confirmed' || booking.paymentStatus === 'paid' || booking.status === 'approved') {
              dateStatus = 'rented';
              break;
            } else if (booking.status === 'pending') {
              dateStatus = 'reserved';
            }
          }
        }

        return {
          ...machine,
          dateStatus
        };
      });
    },

    // CALENDAR METHODS
    generateCalendar() {
      const year = this.currentMonth.getFullYear();
      const month = this.currentMonth.getMonth();
      const today = new Date();
      today.setHours(0, 0, 0, 0);
      
      const firstDay = new Date(year, month, 1);
      const lastDay = new Date(year, month + 1, 0);
      const startDate = new Date(firstDay);
      startDate.setDate(startDate.getDate() - firstDay.getDay());
      
      const endDate = new Date(lastDay);
      endDate.setDate(endDate.getDate() + (6 - lastDay.getDay()));
      
      this.calendarDays = [];
      const currentDate = new Date(startDate);
      
      while (currentDate <= endDate) {
        const dateStr = currentDate.toISOString().split('T')[0];
        const isCurrentMonth = currentDate.getMonth() === month;
        const isToday = currentDate.toDateString() === today.toDateString();
        const isPast = currentDate < today;
        
        let status = 'available';
        if (isCurrentMonth && this.selectedMachine && !isPast) {
          const machineBookings = this.allBookings.filter(
            booking => booking.machineID === this.selectedMachine.id && 
                      booking.status !== 'cancelled'
          );

          for (const booking of machineBookings) {
            const startDate = new Date(booking.startDate);
            const endDate = new Date(booking.endDate);
            
            if (currentDate >= startDate && currentDate <= endDate) {
              if (booking.status === 'confirmed' || booking.paymentStatus === 'paid' || booking.status === 'approved') {
                status = 'rented';
                break;
              } else if (booking.status === 'pending') {
                status = 'reserved';
              }
            }
          }
        }
        
        this.calendarDays.push({
          date: dateStr,
          day: currentDate.getDate(),
          isCurrentMonth,
          isToday,
          isPast,
          status: isCurrentMonth && !isPast ? status : null
        });
        
        currentDate.setDate(currentDate.getDate() + 1);
      }
    },

    previousMonth() {
      this.currentMonth = new Date(this.currentMonth.getFullYear(), this.currentMonth.getMonth() - 1, 1);
      this.generateCalendar();
    },

    nextMonth() {
      this.currentMonth = new Date(this.currentMonth.getFullYear(), this.currentMonth.getMonth() + 1, 1);
      this.generateCalendar();
    },

    selectCalendarDate(day) {
      if (day.isCurrentMonth && !day.isPast && day.status === 'available') {
        this.booking.startDate = day.date;
        this.showCalendar = false;
        this.checkMachineAvailability();
      }
    },

    // GET MACHINE FEEDBACKS FOR DETAILS VIEW
    async fetchMachineFeedbacks(machineId, machineName) {
      try {
        const feedbacksQuery = query(
          collection(db, "feedbacks"),
          where("machineID", "==", machineId)
        );
        
        const feedbacksSnapshot = await getDocs(feedbacksQuery);
        this.machineFeedbacks = feedbacksSnapshot.docs.map(doc => ({
          id: doc.id,
          ...doc.data()
        }));

        if (this.machineFeedbacks.length === 0) {
          const feedbacksByNameQuery = query(
            collection(db, "feedbacks"),
            where("machineName", "==", machineName)
          );
          
          const feedbacksByNameSnapshot = await getDocs(feedbacksByNameQuery);
          this.machineFeedbacks = feedbacksByNameSnapshot.docs.map(doc => ({
            id: doc.id,
            ...doc.data()
          }));
        }

      } catch (error) {
        console.error("Error fetching machine feedbacks:", error);
        this.machineFeedbacks = [];
      }
    },

    getValidImage(img) {
      if (!img || img.startsWith("blob:") || img.includes("127.0.0.1"))
        return "/images/default.png";
      return img;
    },

    getStatusDisplay(machine) {
      if (this.availabilityDate && machine.dateStatus) {
        return machine.dateStatus;
      }
      return '';
    },

    getDateStatusMessage(machine) {
      if (machine.dateStatus === 'rented') {
        return `This machine is rented on ${this.formatDisplayDate(this.availabilityDate)}`;
      } else if (machine.dateStatus === 'reserved') {
        return `This machine has pending reservation on ${this.formatDisplayDate(this.availabilityDate)}`;
      }
      return '';
    },

    formatDisplayDate(dateString) {
      const date = new Date(dateString);
      return date.toLocaleDateString('en-US', { 
        weekday: 'long', 
        year: 'numeric', 
        month: 'long', 
        day: 'numeric' 
      });
    },

    getTodayDate() {
      return new Date().toISOString().split('T')[0];
    },

    async openBooking(machine) {
      this.selectedMachine = machine;
      
      const ownerUID = machine.ownerUID;
      if (ownerUID) {
        try {
          const oRef = doc(db, "owners", ownerUID);
          const oSnap = await getDoc(oRef);
          this.ownerDetails = oSnap.exists() ? oSnap.data() : null;
        } catch (err) {
          console.error("Error fetching owner details:", err);
          this.ownerDetails = null;
        }
      } else {
        this.ownerDetails = null;
      }

      this.booking = {
        fullName: "",
        phone: "",
        email: "",
        address: "",
        deliveryOption: "Delivery",
        startDate: this.availabilityDate || this.getTodayDate(),
        endDate: "",
        paymentMethod: "",
        suggestions: "",
        agreeTerms: false
      };
      this.showBooking = true;
      this.showDetails = false;
      this.bookingMachineStatus = "checking";
      
      this.deliveryFee = 0;
      this.calculatedDistance = 0;
      this.deliveryFeeCalculated = false;
      this.calculatingDelivery = false;
      
      this.useWalletBalance = false;
      
      this.currentMonth = new Date();
      this.generateCalendar();
    },

    closeBooking() {
      this.showBooking = false;
      this.resetBookingForm();
    },

    async viewDetails(machine) {
      this.selectedMachine = machine;
      this.showDetails = true;
      
      await this.fetchMachineFeedbacks(machine.id, machine.name);

      const ownerUID = machine.ownerUID;
      if (ownerUID) {
        try {
          const oRef = doc(db, "owners", ownerUID);
          const oSnap = await getDoc(oRef);
          this.ownerDetails = oSnap.exists() ? oSnap.data() : null;
        } catch (err) {
          console.error("Error fetching owner details:", err);
          this.ownerDetails = null;
        }
      } else {
        this.ownerDetails = null;
      }
    },

    closeDetails() {
      this.showDetails = false;
      this.machineFeedbacks = [];
    },

    openFullImage(imageUrl) {
      this.fullImageUrl = imageUrl;
      this.showFullImage = true;
    },

    closeFullImage() {
      this.showFullImage = false;
    },

    formatDate(d) {
      if (!d) return "";
      const date = d.toDate ? d.toDate() : new Date(d);
      return date.toLocaleDateString('en-US', { 
        year: 'numeric', 
        month: 'short', 
        day: 'numeric' 
      });
    },

    resetFilters() {
      this.searchQuery = "";
      this.category = "";
      this.priceRange = 5000;
      this.minRating = 0;
      this.availabilityDate = "";
      this.filters.shop = "";
      this.selectedShopFromMap = null;
      this.machines = this.machines.map(machine => ({
        ...machine,
        dateStatus: undefined
      }));
    },

    async logout() {
      try {
        await signOut(auth);
      } catch (err) {
        console.error("Logout error:", err);
      }
      localStorage.clear();
      window.location.href = "/";
    },

    navigateTo(p) {
      const r = {
        mapview: "/user-mapview",
        books: "/user-books",
        notifications: "/user-notifications",
        profile: "/user-profile",
      };
      if (r[p]) window.location.href = r[p];
    },
  },

  async mounted() {
    try {
      await Promise.all([
        this.detectUser(),
        this.fetchMachines()
      ]);
      
      setTimeout(() => {
        this.initializePayPal();
      }, 1000);
      
    } catch (error) {
      console.error('Error loading dashboard:', error);
    }
  }
};
</script>

<style scoped>
/* ===== GLOBAL STYLES ===== */
.user-dashboard {
  background: linear-gradient(135deg, rgba(248, 246, 255, 0.95) 0%, rgba(240, 237, 255, 0.9) 100%);
  min-height: 100vh;
  font-family: "Inter", sans-serif;
  color: #2d3748;
  display: flex;
  flex-direction: column;
  position: relative;
}

.user-dashboard::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: 
    radial-gradient(circle at 20% 80%, rgba(168, 85, 247, 0.1) 0%, transparent 50%),
    radial-gradient(circle at 80% 20%, rgba(139, 92, 246, 0.1) 0%, transparent 50%),
    radial-gradient(circle at 40% 40%, rgba(124, 58, 237, 0.05) 0%, transparent 50%);
  z-index: -1;
}

/* ===== HEADER STYLES ===== */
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

/* Navigation Links - SAME DIMENSIONS */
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

/* ===== MAIN CONTENT ===== */
.main {
  flex: 1;
  max-width: 2000px;
  margin: 7rem auto 6rem;
  padding: 0 2rem;
  margin-top: 130px;
}

.welcome-text {
  font-size: 1.25rem;
  font-weight: 600;
  color: #624d8f;
  margin-bottom: 1rem;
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

/* ===== SHOP FILTER HEADER ===== */
.shop-filter-header {
  background: linear-gradient(135deg, #624d8f, #8f6ca3);
  color: white;
  padding: 1.5rem;
  border-radius: 12px;
  margin-bottom: 2rem;
  max-width: 2000px;
}

.selected-shop-info h2 {
  margin: 0 0 0.5rem 0;
  font-size: 1.5rem;
}

.clear-filter-btn {
  background: rgba(255, 255, 255, 0.2);
  color: white;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 6px;
  cursor: pointer;
  margin-top: 0.5rem;
  transition: background 0.3s;
}

.clear-filter-btn:hover {
  background: rgba(255, 255, 255, 0.3);
}

/* ===== CONTENT GRID ===== */
.content-grid {
  display: grid;
  grid-template-columns: 280px 1fr;
  gap: 2rem;
}

/* ===== FILTERS SECTION ===== */
.filters {
  background: #fff;
  padding: 1.5rem;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
  width: 100%;
  max-width: 400px;
  height: auto;
  align-self: start;
}

.filters h3 {
  font-weight: 700;
  margin-bottom: 1rem;
  color: #624d8f;
  padding-bottom: 0;
  border-bottom: none;
}

.filter-group {
  margin-bottom: 1.5rem;
  display: flex;
  flex-direction: column;
}

.filter-group input,
.filter-group select {
  padding: 0.6rem 0.8rem;
  border-radius: 8px;
  border: 1px solid #ddd;
}

.price-range {
  font-weight: 600;
  color: #624d8f;
  margin-top: 0.5rem;
  text-align: center;
}

/* ===== MACHINES GRID ===== */
.machines {
  display: grid;
  gap: 1.5rem;
  grid-template-columns: repeat(2, 1fr);
}

.machine-card {
  background: #fff;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
  transition: transform 0.2s ease;
  position: relative;
}

.machine-card:hover {
  transform: translateY(-3px);
}

.machine-image {
  height: 220px;
  overflow: hidden;
  position: relative;
}

.machine-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.machine-info {
  padding: 1.5rem;
  position: relative;
}

/* Machine ID Badge */
.machine-id-badge {
  position: absolute;
  top: -10px;
  right: 10px;
  background: #6b7280;
  color: white;
  padding: 4px 8px;
  border-radius: 6px;
  font-size: 0.7rem;
  font-weight: 600;
  z-index: 2;
}

/* Card Header */
.card-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 0.8rem;
}

.card-header h2 {
  font-size: 1.3rem;
  font-weight: 700;
  color: #1f2937;
  margin: 0;
  flex: 1;
  margin-right: 10px;
}

/* Status Badge */
.status-badge {
  position: absolute;
  top: 15px;
  left: 15px;
  padding: 4px 12px;
  border-radius: 8px;
  font-size: 12px;
  color: #fff;
  text-transform: capitalize;
  font-weight: 600;
  z-index: 2;
}

.status-badge.available {
  background: #16a34a;
}

.status-badge.reserved {
  background: #f59e0b;
}

.status-badge.rented,
.status-badge.unavailable {
  background: #f43f5e;
}

/* Description */
.desc {
  color: #6b7280;
  margin-bottom: 1rem;
  line-height: 1.5;
}

/* Rating and Branch */
.rating-branch {
  display: flex;
  justify-content: space-between;
  margin-bottom: 1rem;
  font-size: 0.9rem;
}

.rating-display {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.rating-display .stars {
  font-size: 1rem;
}

.rating-text {
  color: #f59e0b;
  font-weight: 600;
  font-size: 0.85rem;
}

.branch {
  color: #624d8f;
  font-weight: 500;
}

/* Horizontal Features */
.features-horizontal {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  margin-bottom: 1.2rem;
}

.feature-box {
  font-size: 0.75rem;
  color: #624d8f;
  background: rgba(98, 77, 143, 0.1);
  padding: 4px 8px;
  border-radius: 6px;
  border: 1px solid rgba(98, 77, 143, 0.2);
  font-weight: 500;
  white-space: nowrap;
  line-height: 1.2;
}

/* Price Section */
.price-section {
  background: #f8fafc;
  padding: 12px;
  border-radius: 8px;
  margin-bottom: 1rem;
}

.price-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-weight: 600;
}

.price {
  color: #624d8f;
  font-size: 1.2rem;
}

/* Card Actions */
.card-actions {
  display: flex;
  gap: 10px;
  margin-top: 12px;
}

.book-btn, .view-btn {
  border: none;
  padding: 8px 16px;
  border-radius: 6px;
  cursor: pointer;
  font-weight: 600;
  flex: 1;
  transition: 0.3s;
}

.book-btn {
  background: #624d8f;
  color: white;
}

.book-btn:hover {
  background: #8f6ca3;
}

.view-btn {
  background: #ff6ec7;
  color: white;
}

.view-btn:hover {
  background: #e834a3;
}

/* Type Tags */
.type-tag {
  font-size: 0.75rem;
  padding: 4px 8px;
  border-radius: 6px;
  font-weight: 600;
  color: white;
  text-transform: capitalize;
}

.type-tag.basic {
  background: #6c0973;
}

.type-tag.premium {
  background: #45447a;
}

.type-tag.deluxe {
  background: #8b5cf6;
}

.type-tag.ultimate {
  background: #ec81e7;
}

/* ===== MODALS ===== */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0,0,0,0.6);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 2000;
  backdrop-filter: blur(3px);
  padding: 20px;
}

.modal {
  background: #ffffff;
  width: 100%;
  max-width: 900px;
  padding: 1.6rem;
  border-radius: 12px;
  box-shadow: 0 10px 30px rgba(0,0,0,0.2);
  position: relative;
  max-height: 92vh;
  overflow-y: auto;
}

.booking-modal {
  max-width: 950px;
  padding: 1.2rem 1.4rem;
}

.modal-wide {
  max-width: 800px;
}

/* Loyalty Discount Banner */
.loyalty-discount-banner {
  background: linear-gradient(135deg, #ffd700, #ffed4e);
  border: 2px solid #fbbf24;
  border-radius: 12px;
  padding: 1.5rem;
  margin: 1rem 0;
  box-shadow: 0 4px 15px rgba(251, 191, 36, 0.3);
}

.discount-info {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.discount-info i {
  font-size: 2rem;
  color: #d97706;
}

.discount-details h4 {
  margin: 0 0 0.5rem 0;
  color: #92400e;
  font-size: 1.1rem;
}

.discount-details p {
  margin: 0 0 0.5rem 0;
  color: #92400e;
  font-weight: 600;
}

.discount-details small {
  color: #b45309;
  font-size: 0.85rem;
}

/* Modal Header */
.modal-header h2 {
  margin: 0;
  font-size: 1.25rem;
}

.modal-header .muted {
  color: #666;
  font-size: 0.9rem;
  margin-top: 6px;
}

/* Detail Modal Header */
.detail-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 1rem;
}

.detail-title {
  font-size: 1.5rem;
  font-weight: 700;
  color: #1f2937;
  margin: 0;
  flex: 1;
  margin-right: 10px;
}

.detail-desc {
  color: #6b7280;
  margin-bottom: 1rem;
  line-height: 1.5;
}

/* Booking Form Layout */
.booking-form {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.form-grid {
  display: grid;
  grid-template-columns: 1fr 360px;
  gap: 16px;
  align-items: start;
}

.personal-col, .details-col {
  background: transparent;
}

/* Form Elements */
.form-section-title {
  font-size: 1rem;
  font-weight: 700;
  margin-bottom: 8px;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 6px;
  margin-bottom: 6px;
}

.form-group input,
.form-group select,
.form-group textarea {
  padding: 0.6rem 0.8rem;
  border-radius: 8px;
  border: 1px solid #d1d5db;
}

.form-group textarea {
  min-height: 88px;
  resize: vertical;
}

/* Package Price Box */
.package-price {
  background: #f9fafb;
  border-radius: 8px;
  padding: 1.5rem;
  border: 1px solid #e5e7eb;
  margin-top: 10px;
}

.package-price .big {
  font-size: 1.05rem;
  color: #111;
  margin-left: 6px;
}

/* Price Breakdown */
.price-breakdown {
  margin: 1rem 0;
  padding: 1rem;
  background: white;
  border-radius: 6px;
  border: 1px solid #e5e7eb;
}

.breakdown-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.5rem 0;
  border-bottom: 1px solid #f3f4f6;
}

.breakdown-item:last-child {
  border-bottom: none;
}

.breakdown-item.discount {
  color: #10b981;
  font-weight: 600;
}

.total-price {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 0;
  border-top: 2px solid #e5e7eb;
  font-size: 1.2rem;
  font-weight: 700;
  color: #1f2937;
}

.savings-info {
  width: 100%;
  text-align: center;
  margin-top: 0.5rem;
  padding: 0.5rem;
  background: #f0fdf4;
  border-radius: 6px;
  border: 1px solid #bbf7d0;
}

.savings-info small {
  color: #059669;
  font-weight: 600;
}

/* Modal Actions */
.modal-actions {
  display: flex;
  gap: 12px;
  justify-content: flex-end;
  margin-top: 8px;
}

.cancel-btn, .submit-btn {
  padding: 0.9rem 1rem;
  border-radius: 8px;
  font-weight: 700;
  border: none;
  cursor: pointer;
}

.cancel-btn {
  background: #e5e7eb;
  color: #333;
}

.submit-btn {
  background: #624d8f;
  color: #fff;
}

.submit-btn[disabled] {
  opacity: 0.6;
  cursor: not-allowed;
}

/* Detail Actions */
.detail-actions {
  margin: 1.5rem 0;
}

.detail-actions .book-btn {
  width: 100%;
  padding: 12px;
  font-size: 1rem;
  font-weight: 600;
}

/* Small Utilities */
.muted {
  color: #6b7280;
  font-size: 0.9rem;
}

.close-btn {
  position: absolute;
  top: 12px;
  right: 12px;
  background: none;
  border: none;
  font-size: 1.5rem;
  cursor: pointer;
  color: #444;
  width: 32px;
  height: 32px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  transition: background-color 0.3s;
}

.close-btn:hover {
  background-color: #f3f4f6;
}

.location-link {
  color: #2563eb;
  text-decoration: underline;
}

.detail-image-container {
  width: 100%;
  max-height: 400px;
  overflow: hidden;
  border-radius: 12px;
  margin-bottom: 1rem;
  cursor: pointer;
}

.detail-image-full {
  width: 100%;
  height: 100%;
  display: block;
  object-fit: contain;
  background: #f8fafc;
}

/* Full Image Preview */
.full-image-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.9);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 3000;
  padding: 20px;
}

.full-image-view {
  max-width: 90%;
  max-height: 90%;
  object-fit: contain;
}

.close-full-image-btn {
  position: absolute;
  top: 20px;
  right: 20px;
  background: rgba(255, 255, 255, 0.2);
  border: none;
  color: white;
  font-size: 2rem;
  cursor: pointer;
  width: 50px;
  height: 50px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background-color 0.3s;
}

.close-full-image-btn:hover {
  background: rgba(255, 255, 255, 0.3);
}

/* Comments Section */
.comments-section {
  margin-top: 1rem;
  border-top: 1px solid #eee;
  padding-top: 12px;
}

.comment-item {
  background: #f9f9f9;
  padding: 8px;
  border-radius: 8px;
  margin-bottom: 8px;
}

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
}

/* Reset Button Styles */
.reset-btn {
  background: #000000;
  color: white;
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: 6px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  width: 100%;
  font-size: 0.9rem;
  font-family: "Inter", sans-serif;
}

.reset-btn:hover {
  background: #4b5563;
  transform: translateY(-1px);
}

.reset-btn:active {
  transform: translateY(0);
}

/* Date Status Info */
.date-status-info {
  margin-top: 1rem;
  padding: 1rem;
  background: #f8fafc;
  border-radius: 8px;
  border: 1px solid #e5e7eb;
}

.date-status-info h4 {
  margin: 0 0 0.5rem 0;
  font-size: 0.9rem;
  color: #374151;
}

.status-legend {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.legend-item {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.8rem;
  color: #6b7280;
}

.status-dot {
  width: 12px;
  height: 12px;
  border-radius: 50%;
}

.status-dot.available {
  background: #16a34a;
}

.status-dot.reserved {
  background: #f59e0b;
}

.status-dot.rented {
  background: #f43f5e;
}

.status-dot.past {
  background: #9ca3af;
}

/* Date Info in Cards */
.date-info {
  margin: 0.5rem 0;
}

.date-note {
  color: #dc2626;
  font-style: italic;
}

/* Date Info in Details */
.date-info-detail {
  margin: 1rem 0;
  padding: 0.75rem;
  background: #fef2f2;
  border: 1px solid #fecaca;
  border-radius: 8px;
}

.date-alert {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  color: #dc2626;
  font-weight: 500;
}

.alert-icon {
  font-size: 1.1rem;
}

/* Updated Rating Display */
.rating-display {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.rating-display .stars {
  font-size: 1rem;
}

.rating-text {
  color: #f59e0b;
  font-weight: 600;
  font-size: 0.85rem;
}

/* Comment Styles */
.comment-user-rating {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.comment-stars {
  font-size: 0.8rem;
}

.comment-user {
  font-weight: 600;
  margin: 0;
  color: #374151;
}

.comment-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 0.5rem;
}

.comment-date {
  color: #6b7280;
}

.comment-text {
  color: #4b5563;
  margin: 0;
  line-height: 1.4;
}

/* No Results */
.no-results {
  grid-column: 1 / -1;
  text-align: center;
  padding: 3rem;
  color: #6b7280;
}

.reset-filters-btn {
  background: #000;
  color: white;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 6px;
  cursor: pointer;
  margin-top: 1rem;
}

.reset-filters-btn:hover {
  background: #374151;
}

/* Disabled Button Styles */
.book-btn:disabled {
  background: #9ca3af !important;
  cursor: not-allowed;
  transform: none !important;
}

.booking-status-alert {
  margin: 1rem 0;
  padding: 1rem;
  border-radius: 8px;
  background: #f8fafc;
  border: 1px solid #e5e7eb;
}

.status-indicator {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  font-weight: 600;
}

.status-indicator.available {
  color: #16a34a;
}

.status-indicator.reserved {
  color: #f59e0b;
}

.status-indicator.rented {
  color: #dc2626;
}

.status-indicator.checking {
  color: #6b7280;
}

.status-icon {
  font-size: 1.2rem;
}

.status-message {
  flex: 1;
}

/* Address Hint */
.address-hint {
  color: #6b7280;
  font-size: 0.8rem;
  margin-top: 0.25rem;
}

/* Delivery Calculation States */
.delivery-area-info.calculating {
  background: #fffbeb;
  border: 1px solid #fef3c7;
  border-left: 4px solid #f59e0b;
}

.delivery-area-info.ready {
  background: #f0f9ff;
  border: 1px solid #bae6fd;
  border-left: 4px solid #0ea5e9;
}

.delivery-area-info.free {
  background: #f0fdf4;
  border: 1px solid #bbf7d0;
  border-left: 4px solid #16a34a;
}

.delivery-area-info {
  padding: 0.75rem;
  border-radius: 6px;
  margin: 0.5rem 0;
}

.calculating-delivery {
  text-align: center;
  padding: 0.5rem;
  font-weight: 600;
}

.delivery-area-info.calculating .calculating-delivery {
  color: #d97706;
}

.delivery-area-info.ready .calculating-delivery {
  color: #0369a1;
}

.delivery-area-info.free .delivery-fee {
  color: #16a34a;
  text-align: center;
  font-size: 1rem;
}

/* Shop Location Info */
.shop-location-info {
  padding: 0.75rem;
  background: #f0f9ff;
  border-radius: 6px;
  font-weight: 600;
  color: #0369a1;
  border: 1px solid #bae6fd;
  border-left: 4px solid #0ea5e9;
  margin-top: 0.5rem;
}

.delivery-fee {
  font-weight: 700;
  color: #16a34a;
  font-size: 1.1rem;
  margin-bottom: 0.5rem;
}

.distance-info {
  color: #059669;
  font-weight: 600;
  margin-bottom: 0.25rem;
}

.area-classification {
  color: #047857;
  font-size: 0.9rem;
  font-style: italic;
}

/* Date Input with Calendar Button */
.date-input-group {
  display: flex;
  gap: 0.5rem;
  align-items: center;
}

.date-input-group input {
  flex: 1;
}

/* Admin Fee Styling */
.breakdown-item.admin-fee {
  background: #f2f2f2;
  border-radius: 6px;
  margin: 0.5rem 0;
  padding: 0.75rem;
}

.breakdown-item.admin-fee span:first-child {
  color: #0c0a08;
  font-weight: 600;
}

.breakdown-item.admin-fee small {
  color: #080706;
  font-weight: 500;
}

.calendar-btn {
  background: #f3f4f6;
  border: 1px solid #d1d5db;
  border-radius: 6px;
  padding: 0.6rem;
  cursor: pointer;
  font-size: 1.1rem;
  transition: background 0.3s;
}

.calendar-btn:hover {
  background: #e5e7eb;
}

/* Terms Modal */
.terms-modal {
  max-width: 850px;
  max-height: 90vh;
}

.terms-modal-content {
  padding: 1.5rem 1rem;
  background-color: white;
}

.terms-sections {
  max-height: 400px;
  overflow-y: auto;
  margin: 1.5rem 0;
}

.terms-section-item {
  margin-bottom: 1.5rem;
  padding-bottom: 1.5rem;
  border-bottom: 1px solid #e5e7eb;
}

.terms-section-item:last-child {
  border-bottom: none;
  margin-bottom: 0;
}

.terms-section-item h3 {
  color: #1f2937;
  margin-bottom: 0.5rem;
  font-size: 1.1rem;
}

.terms-section-item p {
  color: #6b7280;
  line-height: 1.5;
}

.terms-section-item ul {
  color: #6b7280;
  padding-left: 1.5rem;
}

.terms-section-item li {
  margin-bottom: 0.25rem;
}

.terms-actions {
  display: flex;
  justify-content: center;
  margin-top: 1.5rem;
}

.agree-terms-btn {
  background: #16a34a;
  color: white;
  border: none;
  padding: 0.75rem 2rem;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.3s;
}

.agree-terms-btn:hover {
  background: #15803d;
}

/* Calendar Modal */
.calendar-modal {
  max-width: 600px;
}

.calendar-modal-content {
  padding: 1rem 0;
}

.calendar-info {
  margin-bottom: 1.5rem;
  padding: 1rem;
  background: #f8fafc;
  border-radius: 8px;
}

.calendar-legend {
  display: flex;
  gap: 1rem;
  margin-top: 0.5rem;
  flex-wrap: wrap;
}

.month-navigation {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
}

.month-navigation button {
  background: #f3f4f6;
  border: 1px solid #d1d5db;
  border-radius: 6px;
  padding: 0.5rem 1rem;
  cursor: pointer;
  transition: background 0.3s;
}

.month-navigation button:hover {
  background: #e5e7eb;
}

.month-navigation h3 {
  margin: 0;
  color: #1f2937;
}

.calendar {
  border: 1px solid #e5e7eb;
  border-radius: 8px;
  overflow: hidden;
}

.calendar-header {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  background: #f8fafc;
  border-bottom: 1px solid #e5e7eb;
}

.calendar-day-header {
  padding: 0.75rem;
  text-align: center;
  font-weight: 600;
  color: #374151;
  font-size: 0.9rem;
}

.calendar-body {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
}

.calendar-day {
  padding: 0.75rem;
  text-align: center;
  border: 1px solid #f3f4f6;
  cursor: pointer;
  transition: background 0.3s;
  min-height: 60px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}

.calendar-day.other-month {
  color: #9ca3af;
  background: #f9fafb;
  cursor: not-allowed;
}

.calendar-day.available:hover {
  background: #dcfce7;
}

.calendar-day.rented {
  background: #fef2f2;
  color: #dc2626;
  cursor: not-allowed;
}

.calendar-day.reserved {
  background: #fffbeb;
  color: #d97706;
  cursor: not-allowed;
}

.calendar-day.today {
  background: #dbeafe;
  font-weight: 600;
}

.calendar-day.past {
  background: #f9fafb;
  color: #9ca3af;
  cursor: not-allowed;
}

.day-number {
  font-size: 0.9rem;
  margin-bottom: 0.25rem;
}

.day-status {
  font-size: 0.8rem;
  font-weight: 600;
}

.day-status.past {
  color: #9ca3af;
}

/* Terms Section in Booking Form */
.terms-section {
  margin: 2rem 0;
  padding: 1.5rem;
  background: #f8fafc;
  border-radius: 8px;
  border: 1px solid #e5e7eb;
}

.terms-content {
  margin-bottom: 1.5rem;
}

.terms-content ul {
  margin: 1rem 0;
  padding-left: 1.5rem;
}

.terms-content li {
  margin-bottom: 0.5rem;
  color: #4b5563;
}

.terms-link {
  margin-top: 1rem;
}

.terms-link a {
  color: #2563eb;
  text-decoration: underline;
}

.agreement-checkbox {
  display: flex;
  align-items: flex-start;
  gap: 0.75rem;
  padding: 1rem;
  background: white;
  border-radius: 6px;
  border: 1px solid #d1d5db;
}

.agreement-checkbox input[type="checkbox"] {
  margin-top: 0.2rem;
  accent-color: #16a34a;
}

.agreement-checkbox label {
  font-weight: 600;
  color: #374151;
  line-height: 1.4;
}

/* Machine ID Display Styles */
.machine-id-display {
  background: #f3f4f6;
  color: #4b5563;
  padding: 4px 8px;
  border-radius: 4px;
  font-size: 0.8rem;
  font-weight: 600;
  display: inline-block;
  margin-top: 4px;
}

.title-section {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

/* PayPal Section */
.paypal-section {
  margin: 1rem 0;
  padding: 1rem;
  background: #f0f9ff;
  border-radius: 8px;
  border: 1px solid #bae6fd;
}

.paypal-info h4 {
  margin: 0 0 0.5rem 0;
  color: #0369a1;
}

.paypal-details {
  margin-top: 0.5rem;
  padding: 0.75rem;
  background: white;
  border-radius: 6px;
  border: 1px solid #e5e7eb;
}

.paypal-details p {
  margin: 0.25rem 0;
  color: #374151;
}

.wallet-balance-banner {
  background: linear-gradient(135deg, #10b981, #34d399);
  border: 2px solid #059669;
  border-radius: 12px;
  padding: 1.5rem;
  margin: 1rem 0;
  box-shadow: 0 4px 15px rgba(16, 185, 129, 0.3);
  color: white;
}

.wallet-info {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.wallet-info i {
  font-size: 2rem;
  color: #d1fae5;
}

.wallet-details h4 {
  margin: 0 0 0.5rem 0;
  font-size: 1.1rem;
}

.wallet-details p {
  margin: 0 0 1rem 0;
  font-weight: 600;
}

.wallet-usage {
  background: rgba(255, 255, 255, 0.2);
  padding: 1rem;
  border-radius: 8px;
  backdrop-filter: blur(10px);
}

.wallet-toggle {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  cursor: pointer;
  font-weight: 600;
  margin-bottom: 0.5rem;
}

.wallet-toggle input[type="checkbox"] {
  display: none;
}

.toggle-slider {
  width: 50px;
  height: 24px;
  background: rgba(255, 255, 255, 0.3);
  border-radius: 12px;
  position: relative;
  transition: background 0.3s;
}

.toggle-slider::before {
  content: '';
  position: absolute;
  width: 20px;
  height: 20px;
  background: white;
  border-radius: 50%;
  top: 2px;
  left: 2px;
  transition: transform 0.3s;
}

.wallet-toggle input[type="checkbox"]:checked + .toggle-slider {
  background: #fbbf24;
}

.wallet-toggle input[type="checkbox"]:checked + .toggle-slider::before {
  transform: translateX(26px);
}

.wallet-usage small {
  display: block;
  font-size: 0.85rem;
  opacity: 0.9;
}

/* WALLET DEDUCTION IN PRICE BREAKDOWN */
.breakdown-item.wallet-deduction {
  color: #10b981;
  font-weight: 600;
  background: #f0fdf4;
  border-radius: 6px;
  margin: 0.5rem 0;
  padding: 0.75rem;
}

.wallet-deduction small {
  color: #059669;
  font-weight: 500;
}

/* FINAL AMOUNT STYLING */
.final-amount {
  color: #1f2937;
  font-size: 1.3rem;
}

.wallet-savings {
  width: 100%;
  text-align: center;
  margin-top: 0.5rem;
  padding: 0.5rem;
  background: #f0fdf4;
  border-radius: 6px;
  border: 1px solid #bbf7d0;
}

.wallet-savings small {
  color: #059669;
  font-weight: 600;
}

/* PayPal Button Styles */
.paypal-button-container {
  margin: 1rem 0;
  min-height: 50px;
  display: flex;
  justify-content: center;
  align-items: center;
}

.paypal-note {
  margin-top: 0.5rem;
  padding: 0.5rem;
  background: #f8f9fa;
  border-radius: 4px;
  text-align: center;
}

.paypal-note small {
  color: #6c757d;
}

/* RECEIPT MODAL STYLES */
.receipt-modal {
  max-width: 500px;
}

.receipt-content {
  padding: 1rem;
}

.receipt-header {
  text-align: center;
  margin-bottom: 1.5rem;
  border-bottom: 2px solid #e5e7eb;
  padding-bottom: 1rem;
}

.receipt-header h2 {
  margin: 0 0 0.5rem 0;
  color: #16a34a;
}

.receipt-date {
  color: #6b7280;
  margin: 0;
}

.receipt-section {
  margin-bottom: 1.5rem;
}

.receipt-section h3 {
  margin: 0 0 0.75rem 0;
  color: #374151;
  font-size: 1rem;
  border-bottom: 1px solid #e5e7eb;
  padding-bottom: 0.5rem;
}

.receipt-row {
  display: flex;
  justify-content: space-between;
  margin-bottom: 0.5rem;
  padding: 0.25rem 0;
}

.receipt-row.total {
  border-top: 2px solid #374151;
  padding-top: 0.75rem;
  margin-top: 0.75rem;
  font-size: 1.1rem;
}

.transaction-id {
  font-family: monospace;
  font-size: 0.8rem;
  background: #f3f4f6;
  padding: 2px 4px;
  border-radius: 3px;
}

.receipt-actions {
  display: flex;
  gap: 1rem;
  justify-content: center;
  margin-top: 1.5rem;
}

.save-receipt-btn, .close-receipt-btn {
  padding: 0.75rem 1.5rem;
  border-radius: 6px;
  font-weight: 600;
  cursor: pointer;
  border: none;
  transition: all 0.3s;
}

.save-receipt-btn {
  background: #10b981;
  color: white;
}

.save-receipt-btn:hover {
  background: #059669;
}

.close-receipt-btn {
  background: #6b7280;
  color: white;
}

.close-receipt-btn:hover {
  background: #4b5563;
}

.burger-menu {
  display: none;
  flex-direction: column;
  background: none;
  border: none;
  cursor: pointer;
  padding: 5px;
  gap: 4px;
}

.burger-menu span {
  width: 25px;
  height: 3px;
  background: white;
  border-radius: 2px;
  transition: 0.3s;
}

/* Responsive Tweaks */
@media (max-width: 900px) {
  .form-grid {
    grid-template-columns: 1fr;
  }
  .details-col {
    order: 2;
  }
  .personal-col {
    order: 1;
  }
  .package-price {
    margin-top: 12px;
  }
  .machines {
    grid-template-columns: 1fr;
  }
  .content-grid {
    grid-template-columns: 1fr;
  }
  .filters {
    max-width: 100%;
  }
  
   .burger-menu {
    display: flex;
  }

    .welcome-text {
    margin-top: 30px;
    font-size: 1.1rem;
  }

  .nav-links {
    position: fixed;
    top: 80px;
    left: 0;
    width: 100%;
    background: rgba(98, 77, 143, 0.98);
    backdrop-filter: blur(10px);
    flex-direction: column;
    padding: 1rem;
    gap: 0.5rem;
    transform: translateY(-100%);
    opacity: 0;
    transition: all 0.3s ease;
    z-index: 999;
  }

  .nav-links.mobile-open {
    transform: translateY(0);
    opacity: 1;
  }

  .nav-btn {
    width: 100%;
    text-align: center;
    padding: 12px 20px;
  }

  /* Adjust main content for mobile */
  .main {
    margin-top: 100px;
    padding: 0 1rem;
  }

  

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

  .content-grid {
    grid-template-columns: 1fr;
    gap: 1rem;
  }

  .filters {
    max-width: 100%;
  }

  .machines {
    grid-template-columns: 1fr;
  }

  /* Form adjustments */
  .form-grid {
    grid-template-columns: 1fr;
  }

  .form-row {
    grid-template-columns: 1fr;
  }

  /* Modal adjustments */
  .modal {
    margin: 10px;
    padding: 1rem;
  }

  .booking-modal {
    max-width: 95%;
  }

  .content-grid {
    grid-template-columns: 1fr;
    gap: 1rem;
  }

  .filters {
    max-width: 100%;
  }

  .machines {
    grid-template-columns: 1fr;
  }

  /* Form adjustments */
  .form-grid {
    grid-template-columns: 1fr;
  }

  .form-row {
    grid-template-columns: 1fr;
  }

  /* Modal adjustments */
  .modal {
    margin: 10px;
    padding: 1rem;
  }

  .booking-modal {
    max-width: 95%;
  }

    .logo img {
      margin-left: -30px;
    height: 80px;
  }

  .logo-text {
    font-size: 1.8rem;
  }
    .page-title {
    font-size: 1.4rem;
  }

  .page-subtitle {
    font-size: 1rem;
  }

}

/* Small mobile devices */
@media (max-width: 480px) {
  .header {
    padding: 0.6rem 1rem;
  }

  .logo img {
    height: 60px;
  }

  .logo-text {
    font-size: 1.4rem;
  }

  .page-title {
    font-size: 1.4rem;
  }

  .welcome-text {
    margin-top: 80px;
    font-size: 1.1rem;
  }

  .nav-links.mobile-open .nav-btn {
    width: 260px;
    padding: 14px 18px;
    font-size: 0.95rem;
  }

  .nav-links.mobile-open {
    min-height: 280px;
  }


/* RECEIPT STYLES ENHANCEMENT */
.status-confirmed {
  color: #16a34a;
  font-weight: 600;
}

.receipt-footer {
  margin-top: 1.5rem;
  padding: 1rem;
  background: #f0f9ff;
  border-radius: 8px;
  border-left: 4px solid #0ea5e9;
}

.cod-reminder {
  color: #dc2626;
  font-weight: 600;
  margin-top: 0.5rem;
}

.booking-reference {
  background: #f3f4f6;
  padding: 0.5rem;
  border-radius: 6px;
  margin: 0.5rem 0;
  font-family: monospace;
  text-align: center;
}

.address {
  max-width: 200px;
  word-break: break-word;
  text-align: right;
}
  .discount-info {
    flex-direction: column;
    text-align: center;
  }
  
  .price-breakdown {
    padding: 0.75rem;
  }
  
  .breakdown-item {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.25rem;
  }
  
  .breakdown-item span:last-child {
    align-self: flex-end;
  }
  
  .receipt-actions {
    flex-direction: column;
  }
}

@media (min-width: 901px) and (max-width: 1024px) {
  /* Keep desktop navigation style for tablets */
  .nav-btn {
    padding: 12px 20px;
    font-size: 0.9rem;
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

/* RECEIPT STYLES ENHANCEMENT */
.status-confirmed {
  color: #16a34a;
  font-weight: 600;
}

.receipt-footer {
  margin-top: 1.5rem;
  padding: 1rem;
  background: #f0f9ff;
  border-radius: 8px;
  border-left: 4px solid #0ea5e9;
}

.cod-reminder {
  color: #dc2626;
  font-weight: 600;
  margin-top: 0.5rem;
}

.booking-reference {
  background: #f3f4f6;
  padding: 0.5rem;
  border-radius: 6px;
  margin: 0.5rem 0;
  font-family: monospace;
  text-align: center;
}

.address {
  max-width: 200px;
  word-break: break-word;
  text-align: right;
}

.discount-info {
  flex-direction: column;
  text-align: center;
}

.price-breakdown {
  padding: 0.75rem;
}

.breakdown-item {
  flex-direction: column;
  align-items: flex-start;
  gap: 0.25rem;
}

.breakdown-item span:last-child {
  align-self: flex-end;
}

.receipt-actions {
  flex-direction: column;
}
</style>