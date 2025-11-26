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
      <div class="shop-header">
        <h1 class="page-title">Owner Dashboard</h1>
        <h2 class="shop-name">
          <span v-if="loading">Loading shop info...</span>
          <span v-else-if="shopName">{{ shopName }}</span>
          <span v-else>No shop info found</span>
        </h2>

        <!-- owner details -->
        <p v-if="ownerData && !loading" class="shop-meta">
          📍 {{ ownerData.shopAddress || 'No address provided' }}<br />
          👤 {{ ownerData.firstName }} {{ ownerData.lastName }}
        </p>
      </div>

      <!-- ===== HORIZONTAL DASHBOARD CARDS ===== -->
      <div class="stats-row">
        <div class="stat-card" v-for="stat in stats" :key="stat.title">
          <div class="stat-icon">{{ stat.icon }}</div>
          <div class="stat-info">
            <h3>{{ stat.title }}</h3>
            <h2>{{ stat.value }}</h2>
            <p :class="{ positive: stat.sub.includes('+') }">
              {{ stat.sub }}
            </p>
          </div>
        </div>
      </div>

      <!-- ===== MACHINE FEEDBACK SECTION ===== -->
      <div class="feedback-section" v-if="machineFeedbacks.length > 0">
        <h3 class="section-title">Machine Ratings & Feedback</h3>
        <p class="section-subtitle">See what customers say about your machines</p>
        
        <div class="machines-feedback-grid">
          <div 
            class="machine-feedback-card" 
            v-for="machine in machineFeedbacks" 
            :key="machine.machineID"
          >
            <div class="machine-header">
              <h4>{{ machine.machineName }}</h4>
              <span class="total-reviews">({{ machine.totalReviews }} reviews)</span>
            </div>
            
            <div class="rating-display">
              <div class="stars">
                <span v-for="star in 5" :key="star">
                  {{ star <= Math.round(machine.averageRating) ? '⭐' : '☆' }}
                </span>
              </div>
              <span class="rating-value">{{ machine.averageRating.toFixed(1) }}</span>
            </div>
            
            <div class="rating-breakdown">
              <div class="breakdown-item" v-for="rating in [5,4,3,2,1]" :key="rating">
                <span class="star-count">{{ rating }}⭐</span>
                <div class="progress-bar">
                  <div 
                    class="progress-fill" 
                    :style="{ width: machine.ratingDistribution[rating] + '%' }"
                  ></div>
                </div>
                <span class="percentage">{{ machine.ratingDistribution[rating] }}%</span>
              </div>
            </div>
            
            <div class="recent-feedback" v-if="machine.recentComments.length > 0">
              <h5>Recent Comments:</h5>
              <div 
                class="comment" 
                v-for="comment in machine.recentComments.slice(0, 2)" 
                :key="comment.id"
              >
                <div class="comment-rating">
                  <span>{{ comment.rating }}.0</span>
                </div>
                <p class="comment-text">"{{ comment.comments }}"</p>
                <span class="comment-date">{{ formatDate(comment.createdAt) }}</span>
              </div>
            </div>
            
            <div class="no-comments" v-else>
              <p>No comments yet</p>
            </div>
          </div>
        </div>
      </div>

      <!-- ===== SHOP LOCATION SECTION ===== -->
      <div class="shop-location-section" v-if="ownerData && !loading">
        <div class="location-header">
          <h3>Shop Location</h3>
          <div class="address-input">
            <label for="shopAddress">📍 Shop Address:</label>
            <input
              id="shopAddress"
              v-model="ownerData.shopAddress"
              type="text"
              placeholder="Enter complete address (e.g., Macatoc, Victoria, Oriental Mindoro, Philippines)"
              class="address-field"
              @blur="updateAddress"
            />
            <p class="address-help">Enter your complete address including barangay, municipality, and province</p>
          </div>
          <p class="coordinates-info" v-if="shopCoords">
            📍 {{ shopCoords.lat.toFixed(6) }}, {{ shopCoords.lng.toFixed(6) }}
          </p>
        </div>
        <div id="map" class="map-container"></div>

        <div class="location-actions">
          <button class="update-location-btn" @click="saveLocation">
             Update Location
          </button>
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
  doc, 
  getDoc, 
  setDoc,
  updateDoc, 
  collection, 
  query, 
  where, 
  getDocs,
  orderBy 
} from "firebase/firestore";
import { getAuth, onAuthStateChanged, signOut } from "firebase/auth";
import L from "leaflet";
import "leaflet/dist/leaflet.css";

// Fix for Leaflet default markers
delete L.Icon.Default.prototype._getIconUrl;
L.Icon.Default.mergeOptions({
  iconRetinaUrl: 'https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.7.1/images/marker-icon-2x.png',
  iconUrl: 'https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.7.1/images/marker-icon.png',
  shadowUrl: 'https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.7.1/images/marker-shadow.png',
});

export default {
  name: "OwnerDashboard",
  data() {
    return {
      shopName: null,
      ownerData: null,
      loading: true,
      map: null,
      marker: null,
      shopCoords: { lat: 13.404, lng: 121.182 },
      stats: [
        { title: "Total Revenue", value: "₱0", sub: "Loading...", icon: "💰" },
        { title: "Total Bookings", value: "0", sub: "Loading...", icon: "📊" },
        { title: "Active Machines", value: "0/0", sub: "Loading...", icon: "🎵" },
        { title: "Customer Rating", value: "0", sub: "No ratings yet", icon: "⭐" },
      ],
      currentUID: null,
      lastAddress: null,
      machineFeedbacks: [],
      totalCustomerRatings: 0,
      authChecked: false
    };
  },

  methods: {
    goTo(routeName) {
      if (this.$route.name !== routeName) {
        this.$router.push({ name: routeName });
      }
    },
    
    isActive(routeName) {
      return this.$route.name === routeName;
    },
    
    async logout() {
      try {
        const auth = getAuth();
        await signOut(auth);
        
        // Clear ALL storage
        localStorage.clear();
        sessionStorage.clear();
        
        // Redirect to owner landing page
        this.$router.push("/owner");
        
      } catch (error) {
        console.error("Logout error:", error);
        // Force redirect even if there's an error
        this.$router.push("/owner");
      }
    },

    // ✅ FIXED: Load shop info by email instead of UID
    async loadShopInfo(uid) {
      try {
        console.log("🔄 Loading shop info for UID:", uid);
        this.loading = true;

        // Get current user's email from Firebase Auth
        const auth = getAuth();
        const currentUser = auth.currentUser;
        const userEmail = currentUser?.email;

        console.log("📧 Current user email:", userEmail);

        if (!userEmail) {
          throw new Error("No user email found");
        }

        // Query owners collection by email instead of UID
        const ownersQuery = query(
          collection(db, "owners"),
          where("email", "==", userEmail)
        );
        
        const querySnapshot = await getDocs(ownersQuery);
        
        if (!querySnapshot.empty) {
          // Get the first matching document
          const docSnap = querySnapshot.docs[0];
          const data = docSnap.data();
          
          console.log("✅ Owner found by email:", data);
          console.log("📊 Document ID:", docSnap.id);
          console.log("🔑 Stored UID:", data.uid);
          console.log("🔑 Current UID:", uid);
          
          this.ownerData = data;
          this.shopName = data.shopName || `${data.firstName}'s Shop`;
          this.currentUID = docSnap.id; // Use the document ID as current UID

          // Set coordinates
          if (data.latitude && data.longitude) {
            this.shopCoords = { lat: data.latitude, lng: data.longitude };
          } else {
            // Default coordinates for Macatoc, Victoria, Oriental Mindoro
            this.shopCoords = { lat: 13.1775, lng: 121.2781 };
          }

          // Save to localStorage
          localStorage.setItem("ownerData", JSON.stringify(data));
          localStorage.setItem("ownerUID", docSnap.id);

          console.log("💾 Saved ownerData to localStorage");

          // Initialize map
          this.$nextTick(() => {
            this.initMap();
          });

          // Load stats and feedbacks
          await Promise.all([
            this.loadDashboardStats(docSnap.id),
            this.loadMachineFeedbacks(docSnap.id)
          ]);

        } else {
          console.error("❌ No owner found with email:", userEmail);
          await this.handleNoOwnerFound(userEmail, uid);
        }

      } catch (error) {
        console.error("🔥 Error fetching shop data:", error);
        this.handleDataLoadError(error);
      } finally {
        this.loading = false;
      }
    },

    // Handle case when no owner is found
    async handleNoOwnerFound(userEmail, currentUID) {
      console.log("🔄 Checking user in 'users' collection...");
      
      try {
        // Check users collection
        const usersQuery = query(
          collection(db, "users"),
          where("email", "==", userEmail)
        );
        
        const usersSnapshot = await getDocs(usersQuery);
        
        if (!usersSnapshot.empty) {
          const userDoc = usersSnapshot.docs[0];
          const userData = userDoc.data();
          
          console.log("✅ User found in 'users' collection:", userData);
          
          // Create temporary owner data
          this.ownerData = {
            firstName: userData.firstName || 'Owner',
            lastName: userData.lastName || '',
            shopName: userData.shopName || `${userData.firstName}'s Shop`,
            shopAddress: userData.address || 'Macatoc, Victoria, Oriental Mindoro, Philippines',
            email: userData.email,
            role: 'owner',
            status: 'active',
            uid: currentUID
          };
          
          this.shopName = this.ownerData.shopName;
          this.currentUID = currentUID;
          
          // Save to localStorage
          localStorage.setItem("ownerData", JSON.stringify(this.ownerData));
          localStorage.setItem("ownerUID", currentUID);
          
          this.showMapMessage("⚠️ Please complete your shop profile in 'Shop Info' section", "info");
          
        } else {
          console.error("❌ User not found in any collection");
          this.shopName = "Account not found";
          this.showMapMessage("❌ Account data missing. Please contact support.", "error");
        }
      } catch (error) {
        console.error("Error checking users collection:", error);
        this.shopName = "Error loading account";
      }
    },

    // Handle data load errors
    handleDataLoadError(error) {
      console.error("Data load error details:", error);
      
      if (error.code === 'permission-denied') {
        this.shopName = "Access denied";
        this.showMapMessage("❌ Database access denied. Please contact support.", "error");
      } else if (error.code === 'unavailable') {
        this.shopName = "Network error";
        this.showMapMessage("🌐 Network unavailable. Please check connection.", "error");
      } else {
        this.shopName = "Error loading data";
        this.showMapMessage("❌ Failed to load data. Please refresh.", "error");
      }

      // Try to use cached data as fallback
      const cachedData = localStorage.getItem("ownerData");
      if (cachedData) {
        try {
          const parsed = JSON.parse(cachedData);
          this.ownerData = parsed;
          this.shopName = parsed.shopName || `${parsed.firstName}'s Shop`;
          console.log("⚡ Using cached data as fallback");
        } catch (cacheError) {
          console.error("Cache parse error:", cacheError);
        }
      }
    },

    // 🔥 Load machine feedbacks from Firebase
    async loadMachineFeedbacks(ownerUID) {
      try {
        console.log("📊 Loading machine feedbacks for owner:", ownerUID);
        
        // 1. Get all machines for this owner
        const machinesQuery = query(
          collection(db, "videokeMachines"),
          where("ownerUID", "==", ownerUID)
        );
        
        const machinesSnapshot = await getDocs(machinesQuery);
        const machines = machinesSnapshot.docs.map(doc => ({
          id: doc.id,
          ...doc.data()
        }));

        console.log("🎵 Found machines:", machines.length);

        // 2. Get all feedbacks for this owner
        const feedbacksQuery = query(
          collection(db, "feedbacks"),
          where("ownerUID", "==", ownerUID),
          orderBy("createdAt", "desc")
        );

        const feedbacksSnapshot = await getDocs(feedbacksQuery);
        const allFeedbacks = feedbacksSnapshot.docs.map(doc => ({
          id: doc.id,
          ...doc.data()
        }));

        console.log("💬 Found feedbacks for owner:", allFeedbacks.length);

        // 3. Group feedbacks by machine and calculate ratings
        this.machineFeedbacks = machines.map(machine => {
          const machineFeedbacks = allFeedbacks.filter(
            feedback => feedback.machineID === machine.id || 
                       feedback.machineName === machine.name
          );

          // Calculate average rating
          const totalRating = machineFeedbacks.reduce((sum, feedback) => sum + feedback.rating, 0);
          const averageRating = machineFeedbacks.length > 0 ? totalRating / machineFeedbacks.length : 0;

          // Calculate rating distribution
          const ratingDistribution = { 1: 0, 2: 0, 3: 0, 4: 0, 5: 0 };
          machineFeedbacks.forEach(feedback => {
            ratingDistribution[feedback.rating]++;
          });

          // Convert to percentages
          Object.keys(ratingDistribution).forEach(rating => {
            ratingDistribution[rating] = machineFeedbacks.length > 0 
              ? Math.round((ratingDistribution[rating] / machineFeedbacks.length) * 100)
              : 0;
          });

          // Get recent comments
          const recentComments = machineFeedbacks
            .filter(feedback => feedback.comments && feedback.comments.trim() !== '')
            .slice(0, 3)
            .map(feedback => ({
              id: feedback.id,
              rating: feedback.rating,
              comments: feedback.comments,
              createdAt: feedback.createdAt
            }));

          return {
            machineID: machine.id,
            machineName: machine.name,
            averageRating,
            totalReviews: machineFeedbacks.length,
            ratingDistribution,
            recentComments
          };
        });

        // Filter out machines with no feedbacks if you want
        this.machineFeedbacks = this.machineFeedbacks.filter(machine => machine.totalReviews > 0);

        console.log("✅ Machine feedbacks loaded:", this.machineFeedbacks.length);

      } catch (error) {
        console.error("❌ Error loading machine feedbacks:", error);
        this.machineFeedbacks = [];
      }
    },

 // 🔥 FIXED DASHBOARD - Same logic as Owner Payments
async loadDashboardStats(ownerUID) {
  try {
    console.log("📊 Loading dashboard stats for owner:", ownerUID);
    
    // ✅ SAME AS PAYMENTS: Kumuha ng LAHAT ng bookings
    const querySnapshot = await getDocs(collection(db, "bookings"));
    
    console.log("✅ TOTAL BOOKINGS IN DATABASE:", querySnapshot.size);
    
    // ✅ FILTER SA JAVASCRIPT - hindi sa query
    const ownerBookings = querySnapshot.docs
      .map(doc => ({
        id: doc.id,
        ...doc.data()
      }))
      .filter(booking => booking.ownerUID === ownerUID);
    
    console.log("✅ BOOKINGS FOR THIS OWNER:", ownerBookings.length);
    console.log("📋 Owner Bookings Details:", ownerBookings.map(b => ({
      id: b.id,
      customer: b.fullName,
      status: b.status,
      paymentStatus: b.paymentStatus,
      isPaid: b.isPaid
    })));

    let totalRevenue = 0;
    let totalBookings = ownerBookings.length;
    let paidBookings = 0;
    let cancelledWithFeeBookings = 0;
    let refundedBookings = 0;
    let pendingBookings = 0;

    // ✅ SAME REVENUE CALCULATION AS PAYMENTS PAGE
    ownerBookings.forEach(booking => {
      console.log(`🔍 Processing: ${booking.fullName}`, {
        status: booking.status,
        paymentStatus: booking.paymentStatus,
        isPaid: booking.isPaid,
        cancellationFee: booking.cancellationFee,
        netAmount: booking.netAmount
      });

      // 1. REFUNDED - NO REVENUE
      if (booking.refundStatus === 'completed' || booking.paymentStatus === 'refunded') {
        refundedBookings++;
        console.log("🔄 REFUNDED - No revenue");
        return;
      }

      // 2. CANCELLED WITH FEE - ADD CANCELLATION FEE
      if ((booking.status === 'cancelled' || booking.paymentStatus === 'cancelled') && 
          (parseInt(booking.cancellationFee) || 0) > 0) {
        
        const cancellationFee = parseInt(booking.cancellationFee) || 0;
        totalRevenue += cancellationFee;
        cancelledWithFeeBookings++;

        console.log("❌ CANCELLED with Fee:", cancellationFee);
        return;
      }

      // 3. PAID BOOKINGS - ADD NET AMOUNT
      if (booking.paymentStatus === 'paid' || booking.isPaid === true) {
        const netAmount = parseInt(booking.netAmount) || 0;
        totalRevenue += netAmount;
        paidBookings++;

        console.log("💰 PAID Booking:", netAmount);
        return;
      }

      // 4. PENDING - NO REVENUE
      if (booking.status === 'pending' || booking.paymentStatus === 'pending') {
        pendingBookings++;
        console.log("⏳ PENDING - No revenue");
        return;
      }

      // 5. OTHER STATUS
      console.log("⚠️ Other Status - No revenue:", booking.status);
    });

    console.log("💰 FINAL REVENUE BREAKDOWN:", {
      totalBookings,
      paidBookings,
      cancelledWithFeeBookings,
      refundedBookings,
      pendingBookings,
      totalRevenue
    });

    // Get machines count - SAME LOGIC
    const machinesQuery = query(
      collection(db, "videokeMachines"), 
      where("ownerUID", "==", ownerUID)
    );
    const machinesSnapshot = await getDocs(machinesQuery);
    const totalMachines = machinesSnapshot.size;
    const activeMachines = machinesSnapshot.docs.filter(doc => 
      doc.data().status === "available"
    ).length;

    // Get ratings
    const { averageRating, totalRatings } = await this.calculateAverageRatingFromFeedbacks(ownerUID);

    // Update stats
    this.stats = [
      { 
        title: "Total Revenue", 
        value: `₱${totalRevenue.toLocaleString()}`, 
        sub: `${paidBookings} paid + ${cancelledWithFeeBookings} cancelled with fee`, 
        icon: "💰" 
      },
      { 
        title: "Total Bookings", 
        value: totalBookings.toString(), 
        sub: `${paidBookings} paid • ${refundedBookings} refunded • ${cancelledWithFeeBookings} cancelled • ${pendingBookings} pending`, 
        icon: "📊" 
      },
      { 
        title: "Active Machines", 
        value: `${activeMachines}/${totalMachines}`, 
        sub: `${Math.round((activeMachines / totalMachines) * 100)}% utilization`, 
        icon: "🎵" 
      },
      { 
        title: "Customer Rating", 
        value: averageRating > 0 ? averageRating.toFixed(1) : "0", 
        sub: totalRatings > 0 ? `Based on ${totalRatings} ratings` : "No ratings yet", 
        icon: "⭐" 
      },
    ];

  } catch (error) {
    console.error("❌ Error loading stats:", error);
    this.stats = [
      { title: "Total Revenue", value: "₱0", sub: "Error loading data", icon: "💰" },
      { title: "Total Bookings", value: "0", sub: "Error loading data", icon: "📊" },
      { title: "Active Machines", value: "0/0", sub: "Error loading data", icon: "🎵" },
      { title: "Customer Rating", value: "0", sub: "No ratings yet", icon: "⭐" },
    ];
  }
},

    // 📈 Calculate average rating from ALL feedbacks
    async calculateAverageRatingFromFeedbacks(ownerUID) {
      try {
        const feedbacksQuery = query(
          collection(db, "feedbacks"),
          where("ownerUID", "==", ownerUID)
        );
        
        const feedbacksSnapshot = await getDocs(feedbacksQuery);
        let totalRating = 0;
        let ratingCount = 0;

        feedbacksSnapshot.forEach(doc => {
          const feedback = doc.data();
          if (feedback.rating) {
            totalRating += feedback.rating;
            ratingCount++;
          }
        });

        return {
          averageRating: ratingCount > 0 ? totalRating / ratingCount : 0,
          totalRatings: ratingCount
        };
      } catch (error) {
        console.error("Error calculating rating from feedbacks:", error);
        return { averageRating: 0, totalRatings: 0 };
      }
    },

    // 📅 Format date for display
    formatDate(timestamp) {
      if (!timestamp) return 'N/A';
      try {
        const date = timestamp.toDate ? timestamp.toDate() : new Date(timestamp);
        return date.toLocaleDateString('en-US', {
          year: 'numeric',
          month: 'short',
          day: 'numeric'
        });
      } catch (error) {
        return 'Invalid date';
      }
    },

    // 🗺 Initialize the Leaflet Map
    async initMap() {
      try {
        // Hintayin maging available ang DOM
        await this.$nextTick();
        
        const mapContainer = document.getElementById('map');
        if (!mapContainer) {
          console.error('❌ Map container not found, retrying...');
          // Retry after a short delay
          setTimeout(() => this.initMap(), 100);
          return;
        }

        console.log('✅ Map container found, initializing...');

        // Clean up existing map
        if (this.map) {
          this.map.remove();
          this.map = null;
        }

        // Initialize new map
        this.map = L.map("map").setView([this.shopCoords.lat, this.shopCoords.lng], 14);

        L.tileLayer("https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png", {
          attribution: "&copy; OpenStreetMap contributors",
        }).addTo(this.map);

        // Add marker
        this.marker = L.marker([this.shopCoords.lat, this.shopCoords.lng], { 
          draggable: true 
        })
          .addTo(this.map)
          .bindPopup(`<b>${this.shopName}</b><br>${this.shopCoords.lat.toFixed(6)}, ${this.shopCoords.lng.toFixed(6)}<br><small>Drag me to update location</small>`)
          .openPopup();

        // Add drag event
        this.marker.on("dragend", async () => {
          const pos = this.marker.getLatLng();
          this.shopCoords = { lat: pos.lat, lng: pos.lng };
          console.log("📍 Updated coordinates:", this.shopCoords);

          this.marker.setPopupContent(
            `<b>${this.shopName}</b><br>${this.shopCoords.lat.toFixed(6)}, ${this.shopCoords.lng.toFixed(6)}<br><small>Drag me to update location</small>`
          );

          await this.autoSaveLocation();
        });

        console.log('🗺️ Map initialized successfully');

      } catch (error) {
        console.error('❌ Error initializing map:', error);
      }
    },

    // 🔥 Auto-save location when marker is dragged
    async autoSaveLocation() {
      if (!this.currentUID) {
        console.warn("⚠️ User not logged in, cannot save location");
        return;
      }

      try {
        // 🔄 Get address from coordinates (reverse geocoding)
        const newAddress = await this.getAddressFromCoordinates(this.shopCoords.lat, this.shopCoords.lng);
        
        const docRef = doc(db, "owners", this.currentUID);
        await updateDoc(docRef, {
          latitude: this.shopCoords.lat,
          longitude: this.shopCoords.lng,
          shopAddress: newAddress || this.ownerData.shopAddress,
          updatedAt: new Date()
        });

        console.log("✅ Location auto-saved:", this.shopCoords);

        // Update local data
        const updatedData = { 
          ...this.ownerData, 
          latitude: this.shopCoords.lat, 
          longitude: this.shopCoords.lng,
          shopAddress: newAddress || this.ownerData.shopAddress
        };
        
        localStorage.setItem("ownerData", JSON.stringify(updatedData));
        this.ownerData = updatedData;

        this.showMapMessage("📍 Location and address updated successfully!");

      } catch (error) {
        console.error("❌ Error auto-saving location:", error);
        this.showMapMessage("❌ Failed to save location", "error");
      }
    },

    // 🎯 Show map status message
    showMapMessage(text, type = 'success') {
      // Remove existing message if any
      const existingMessage = document.querySelector('.map-message');
      if (existingMessage) {
        existingMessage.remove();
      }

      // Create new message
      const messageDiv = document.createElement('div');
      messageDiv.className = `map-message ${type}`;
      messageDiv.textContent = text;
      messageDiv.style.cssText = `
        position: absolute;
        top: 10px;
        left: 50%;
        transform: translateX(-50%);
        padding: 8px 16px;
        border-radius: 20px;
        font-weight: 600;
        font-size: 0.8rem;
        z-index: 1000;
        background: ${type === 'success' ? '#d1fae5' : type === 'info' ? '#dbeafe' : '#fee2e2'};
        color: ${type === 'success' ? '#065f46' : type === 'info' ? '#1e40af' : '#991b1b'};
        border: 1px solid ${type === 'success' ? '#a7f3d0' : type === 'info' ? '#93c5fd' : '#fecaca'};
        box-shadow: 0 2px 8px rgba(0,0,0,0.1);
      `;

      // Add to map
      if (this.map && this.map.getContainer()) {
        this.map.getContainer().appendChild(messageDiv);
      }

      // Auto remove after 3 seconds
      setTimeout(() => {
        if (messageDiv.parentNode) {
          messageDiv.remove();
        }
      }, 3000);
    },

    // 💾 Save updated coordinates to Firestore
    async saveLocation() {
      if (!this.currentUID) return alert("⚠️ User not logged in");

      try {
        // 🔄 Get address from coordinates (reverse geocoding)
        const newAddress = await this.getAddressFromCoordinates(this.shopCoords.lat, this.shopCoords.lng);
        
        const docRef = doc(db, "owners", this.currentUID);
        await updateDoc(docRef, {
          latitude: this.shopCoords.lat,
          longitude: this.shopCoords.lng,
          shopAddress: newAddress || this.ownerData.shopAddress,
        });
        
        // Update local data
        const updatedData = { 
          ...this.ownerData, 
          latitude: this.shopCoords.lat, 
          longitude: this.shopCoords.lng,
          shopAddress: newAddress || this.ownerData.shopAddress
        };
        
        localStorage.setItem("ownerData", JSON.stringify(updatedData));
        this.ownerData = updatedData;

        this.showMapMessage("✅ Location and address updated!");

      } catch (error) {
        console.error("❌ Error saving location:", error);
        this.showMapMessage("❌ Failed to save location", "error");
      }
    },

    // 🏠 Update address manually and move map marker
    async updateAddress() {
      if (!this.currentUID || !this.ownerData.shopAddress) return;
      
      // Don't update if address hasn't changed
      if (this.ownerData.shopAddress === this.lastAddress) return;
      
      this.lastAddress = this.ownerData.shopAddress;
      
      try {
        this.showMapMessage("🔍 Searching for location...", "info");
        
        // 🔄 Convert address to coordinates
        const coordinates = await this.getCoordinatesFromAddress(this.ownerData.shopAddress);
        
        if (coordinates) {
          this.shopCoords = coordinates;
          
          // Move map marker to new location
          if (this.map && this.marker) {
            this.map.setView([coordinates.lat, coordinates.lng], 16);
            this.marker.setLatLng([coordinates.lat, coordinates.lng]);
            
            this.marker.setPopupContent(
              `<b>${this.shopName}</b><br>${this.shopCoords.lat.toFixed(6)}, ${this.shopCoords.lng.toFixed(6)}<br><small>Drag me to fine-tune location</small>`
            );
          }

          // Save to Firebase
          const updateData = {
            shopAddress: this.ownerData.shopAddress,
            latitude: coordinates.lat,
            longitude: coordinates.lng
          };

          const docRef = doc(db, "owners", this.currentUID);
          await updateDoc(docRef, updateData);
          
          // Update localStorage
          const updatedData = { 
            ...this.ownerData,
            ...updateData
          };
          localStorage.setItem("ownerData", JSON.stringify(updatedData));
          
          this.showMapMessage("✅ Address updated! Map location moved.");
          
        } else {
          // If coordinates not found, still save the address but show warning
          const updateData = {
            shopAddress: this.ownerData.shopAddress
          };

          const docRef = doc(db, "owners", this.currentUID);
          await updateDoc(docRef, updateData);
          
          // Update localStorage
          const updatedData = { 
            ...this.ownerData,
            ...updateData
          };
          localStorage.setItem("ownerData", JSON.stringify(updatedData));
          
          this.showMapMessage("⚠️ Address saved, but location not found. Please drag the marker to the correct position.", "error");
        }
        
      } catch (error) {
        console.error("❌ Error updating address:", error);
        this.showMapMessage("❌ Failed to update address", "error");
      }
    },

    // 🗺 Get coordinates from address using geocoding with better accuracy
    async getCoordinatesFromAddress(address) {
      try {
        console.log("🔍 Searching for address:", address);
        
        const searchQuery = address.includes('Philippines') || address.includes('Phil.') ? address : `${address}, Philippines`;
        
        const response = await fetch(
          `https://nominatim.openstreetmap.org/search?format=json&q=${encodeURIComponent(searchQuery)}&limit=5&countrycodes=ph&addressdetails=1`
        );
        
        if (!response.ok) {
          throw new Error('Geocoding service unavailable');
        }
        
        const data = await response.json();
        
        if (data && data.length > 0) {
          let bestMatch = data[0];
          
          for (const location of data) {
            const displayName = location.display_name.toLowerCase();
            const searchTerms = address.toLowerCase().split(' ');
            
            const matchScore = searchTerms.filter(term => 
              displayName.includes(term) && term.length > 3
            ).length;
            
            if (matchScore > 0 && location.importance > bestMatch.importance) {
              bestMatch = location;
            }
          }
          
          const coordinates = {
            lat: parseFloat(bestMatch.lat),
            lng: parseFloat(bestMatch.lon)
          };
          
          console.log("✅ Using coordinates:", coordinates, "from:", bestMatch.display_name);
          return coordinates;
        } else {
          console.warn("❌ No locations found for:", address);
          return null;
        }
      } catch (error) {
        console.error("❌ Error getting coordinates from address:", error);
        return null;
      }
    },

    // 🏠 Get address from coordinates (reverse geocoding)
    async getAddressFromCoordinates(lat, lng) {
      try {
        const response = await fetch(
          `https://nominatim.openstreetmap.org/reverse?format=json&lat=${lat}&lon=${lng}&zoom=18&addressdetails=1`
        );
        
        if (!response.ok) {
          throw new Error('Reverse geocoding service unavailable');
        }
        
        const data = await response.json();
        
        if (data && data.display_name) {
          console.log("✅ Found address:", data.display_name);
          return data.display_name;
        } else {
          console.warn("❌ No address found for coordinates");
          return null;
        }
      } catch (error) {
        console.error("❌ Error getting address from coordinates:", error);
        return null;
      }
    }
  },

  async mounted() {
    const auth = getAuth();

    onAuthStateChanged(auth, async (user) => {
      this.authChecked = true;
      
      if (user) {
        console.log("👤 FULL USER INFO:", {
          uid: user.uid,
          email: user.email,
          displayName: user.displayName,
          emailVerified: user.emailVerified,
          providerId: user.providerId
        });
        
        this.currentUID = user.uid;
        
        // Try cached data first for faster loading
        const cachedData = localStorage.getItem("ownerData");
        if (cachedData) {
          try {
            const parsed = JSON.parse(cachedData);
            this.ownerData = parsed;
            this.shopName = parsed.shopName || `${parsed.firstName}'s Shop`;
            if (parsed.latitude && parsed.longitude) {
              this.shopCoords = { lat: parsed.latitude, lng: parsed.longitude };
            } else {
              // Default coordinates for Macatoc
              this.shopCoords = { lat: 13.1775, lng: 121.2781 };
            }
            
            console.log("⚡ Loaded cached shop data");
            console.log("💾 Cached UID:", parsed.uid);
            console.log("🔑 Current UID:", user.uid);
            
            // Initialize map with cached data
            this.$nextTick(() => {
              this.initMap();
            });
          } catch (cacheError) {
            console.error("Cache parse error:", cacheError);
            localStorage.removeItem("ownerData");
          }
        }
        
        // Always load fresh data from Firebase
        await this.loadShopInfo(user.uid);
        
      } else {
        console.warn("⚠️ No user logged in");
        this.shopName = "Please log in";
        this.loading = false;
        
        // Redirect to login if no user
        setTimeout(() => {
          this.$router.push("/owner-login");
        }, 2000);
      }
    }, (error) => {
      console.error("Auth state change error:", error);
      this.authChecked = true;
      this.loading = false;
    });

    // Fallback in case auth check takes too long
    setTimeout(() => {
      if (!this.authChecked) {
        console.warn("Auth check timeout, using cached data");
        this.authChecked = true;
        this.loading = false;
      }
    }, 10000);
  },

  beforeUnmount() {
    // Clean up map when component is destroyed
    if (this.map) {
      this.map.remove();
    }
  }
};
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

.owner-dashboard::before {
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

/* ===== MAIN CONTENT ===== */
.main {
  flex: 1;
  max-width: 1800px;
  margin: 150px auto 80px; /* Adjusted for debug header */
  padding: 0 2rem;
  width: 100%;
}

.shop-header {
  margin-bottom: 2.5rem;
  text-align: left;
}

.page-title {
  font-size: 2rem;
  font-weight: 800;
  color: #624d8f;
  margin-bottom: 0.5rem;
  margin-top: -30px;
  font-family: "Montserrat", sans-serif;
}

.shop-name {
  font-size: 1rem;
  color: #8f6ca3;
  font-weight: 500;
  margin-bottom: 1rem;
}

.shop-meta {
  font-size: 1rem;
  color: #666;
  margin-top: 0.5rem;
  line-height: 1.6;
}

/* ===== STATS ===== */
.stats-row {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 1.2rem;
  margin-bottom: 3rem;
}

.stat-card {
  background: rgba(255, 255, 255, 0.9);
  backdrop-filter: blur(10px);
  border-radius: 12px;
  padding: 1.2rem;
  box-shadow: 0 4px 15px rgba(98, 77, 143, 0.1);
  transition: all 0.3s ease;
  border: 1px solid rgba(255, 255, 255, 0.5);
  position: relative;
  overflow: hidden;
  text-align: center;
}

.stat-card:hover {
  transform: translateY(-3px);
  box-shadow: 0 8px 25px rgba(98, 77, 143, 0.15);
  background: rgba(255, 255, 255, 0.95);
}

.stat-info h3 {
  font-size: 0.9rem;
  color: #666;
  margin: 0 0 0.5rem 0;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.stat-info h2 {
  font-size: 1.8rem;
  font-weight: 800;
  color: #624d8f;
  margin: 0.3rem 0;
  font-family: "Montserrat", sans-serif;
}

.stat-info p {
  font-size: 0.8rem;
  color: #888;
  margin: 0.3rem 0 0 0;
  line-height: 1.3;
}

.stat-info p.positive {
  color: #10b981;
  font-weight: 600;
}

/* ===== FEEDBACK SECTION ===== */
.feedback-section {
  background: rgba(255, 255, 255, 0.9);
  backdrop-filter: blur(10px);
  border-radius: 16px;
  padding: 2rem;
  box-shadow: 0 8px 25px rgba(98, 77, 143, 0.1);
  margin-bottom: 2rem;
  border: 1px solid rgba(255, 255, 255, 0.5);
}

.section-title {
  font-size: 1.6rem;
  font-weight: 800;
  color: #624d8f;
  margin-bottom: 0.5rem;
  font-family: "Montserrat", sans-serif;
}

.section-subtitle {
  color: #8f6ca3;
  font-size: 1rem;
  margin-bottom: 2rem;
  font-weight: 500;
}

.machines-feedback-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: 1.5rem;
}

.machine-feedback-card {
  background: rgba(255, 255, 255, 0.8);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.6);
  border-radius: 12px;
  padding: 1.5rem;
  transition: all 0.3s ease;
  position: relative;
  overflow: hidden;
}

.machine-feedback-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 3px;
  background: linear-gradient(135deg, #624d8f 0%, #8f6ca3 100%);
}

.machine-feedback-card:hover {
  transform: translateY(-3px);
  box-shadow: 0 8px 20px rgba(98, 77, 143, 0.15);
  background: rgba(255, 255, 255, 0.9);
  border-color: rgba(98, 77, 143, 0.3);
}

.machine-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
}

.machine-header h4 {
  font-size: 1.2rem;
  font-weight: 700;
  color: #624d8f;
  margin: 0;
  font-family: "Montserrat", sans-serif;
}

.total-reviews {
  font-size: 0.8rem;
  color: #8f6ca3;
  background: rgba(98, 77, 143, 0.1);
  padding: 0.3rem 0.6rem;
  border-radius: 10px;
  font-weight: 600;
}

.rating-display {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 1.2rem;
}

.rating-display .stars {
  font-size: 1.3rem;
}

.rating-value {
  font-size: 1.2rem;
  font-weight: 800;
  color: #f59e0b;
  font-family: "Montserrat", sans-serif;
}

.rating-breakdown {
  margin-bottom: 1.2rem;
}

.breakdown-item {
  display: flex;
  align-items: center;
  gap: 0.6rem;
  margin-bottom: 0.6rem;
}

.star-count {
  font-size: 0.8rem;
  color: #624d8f;
  min-width: 30px;
  font-weight: 600;
}

.progress-bar {
  flex: 1;
  height: 6px;
  background: #e5e7eb;
  border-radius: 6px;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  background: #f59e0b;
  border-radius: 6px;
  transition: width 0.3s ease;
}

.percentage {
  font-size: 0.8rem;
  color: #624d8f;
  min-width: 30px;
  text-align: right;
  font-weight: 600;
}

.recent-feedback h5 {
  font-size: 0.95rem;
  color: #624d8f;
  margin-bottom: 0.8rem;
  font-weight: 700;
  font-family: "Montserrat", sans-serif;
}

.comment {
  background: rgba(255, 255, 255, 0.6);
  padding: 0.8rem;
  border-radius: 8px;
  margin-bottom: 0.8rem;
  border-left: 3px solid #624d8f;
}

.comment-rating {
  font-size: 0.85rem;
  margin-bottom: 0.3rem;
  color: #f59e0b;
  font-weight: 600;
}

.comment-text {
  font-size: 0.85rem;
  color: #555;
  margin: 0.3rem 0;
  font-style: italic;
  line-height: 1.4;
}

.comment-date {
  font-size: 0.75rem;
  color: #8f6ca3;
  font-weight: 500;
}

.no-comments {
  text-align: center;
  padding: 1.2rem;
  color: #8f6ca3;
  font-size: 0.9rem;
}

/* ===== LOCATION SECTION ===== */
.shop-location-section {
  background: rgba(255, 255, 255, 0.9);
  backdrop-filter: blur(10px);
  border-radius: 16px;
  padding: 2rem;
  box-shadow: 0 8px 25px rgba(98, 77, 143, 0.1);
  margin-top: 2rem;
  border: 1px solid rgba(255, 255, 255, 0.5);
}

.location-header h3 {
  font-size: 1.4rem;
  font-weight: 800;
  color: #624d8f;
  margin-bottom: 1rem;
  font-family: "Montserrat", sans-serif;
}

.address-input {
  margin: 1.5rem 0;
}

.address-input label {
  display: block;
  font-weight: 700;
  color: #624d8f;
  margin-bottom: 0.8rem;
  font-size: 1rem;
}

.address-field {
  width: 100%;
  padding: 12px 16px;
  border: 2px solid rgba(98, 77, 143, 0.2);
  border-radius: 8px;
  font-size: 1rem;
  transition: all 0.3s ease;
  background: rgba(255, 255, 255, 0.8);
  font-family: "Poppins", sans-serif;
}

.address-field:focus {
  outline: none;
  border-color: #624d8f;
  background: rgba(255, 255, 255, 0.95);
  box-shadow: 0 0 0 3px rgba(98, 77, 143, 0.1);
}

.coordinates-info {
  font-size: 0.9rem;
  color: #8f6ca3;
  margin-top: 1rem;
  font-family: monospace;
  background: rgba(98, 77, 143, 0.1);
  padding: 0.8rem 1rem;
  border-radius: 8px;
  display: inline-block;
  font-weight: 600;
  margin-top: -30px;
  margin-bottom: 20px;
}

.map-container {
  height: 350px; /* Dapat may fixed height */
  border-radius: 12px;
  overflow: hidden;
  margin-bottom: 1.5rem;
  border: 1px solid rgba(98, 77, 143, 0.2);
  box-shadow: 0 4px 15px rgba(98, 77, 143, 0.1);
  position: relative; /* Idagdag ito */
  z-index: 1; /* Idagdag ito */
}

.location-actions {
  display: flex;
  justify-content: center;
}

.update-location-btn {
  background: linear-gradient(135deg, #624d8f 0%, #8f6ca3 100%);
  color: white;
  border: none;
  padding: 12px 24px;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  width: 60%;
  max-width: 260px;
  font-family: "Poppins", sans-serif;
  font-size: 1rem;
  box-shadow: 0 4px 15px rgba(98, 77, 143, 0.3);
}

.update-location-btn:hover {
  background: linear-gradient(135deg, #553c8b 0%, #7d5ba1 100%);
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(98, 77, 143, 0.4);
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

.address-help {
  font-size: 0.85rem;
  color: #8f6ca3;
  margin-top: 0.5rem;
  font-style: italic;
}

/* ===== RESPONSIVE DESIGN ===== */
@media (max-width: 1024px) {
  .nav-links {
    gap: 0.6rem;
  }
  
  .nav-btn {
    padding: 8px 16px;
    font-size: 0.9rem;
  }
  
  .stats-row {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 768px) {
  .header {
    padding: 0.8rem 1.5rem;
  }
  
  .logo-text {
    font-size: 1.4rem;
  }
  
  .nav-links {
    gap: 0.4rem;
  }
  
  .nav-btn {
    padding: 6px 12px;
    font-size: 0.8rem;
  }
  
  .main {
    margin: 140px auto 80px; /* Adjusted for debug header */
    padding: 0 1rem;
  }
  
  .stats-row {
    grid-template-columns: repeat(2, 1fr);
    gap: 1rem;
  }
  
  .stat-card {
    padding: 1rem;
  }
  
  .stat-info h2 {
    font-size: 1.6rem;
  }
  
  .machines-feedback-grid {
    grid-template-columns: 1fr;
  }
  
  .machine-feedback-card {
    padding: 1.2rem;
  }
  
  .feedback-section,
  .shop-location-section {
    padding: 1.5rem;
  }
}

@media (max-width: 480px) {
  .header {
    padding: 0.6rem 1rem;
  }
  
  .logo img {
    height: 50px;
  }
  
  .logo-text {
    font-size: 1.2rem;
  }
  
  .nav-links {
    flex-wrap: wrap;
    justify-content: center;
    gap: 0.3rem;
  }
  
  .nav-btn {
    padding: 5px 10px;
    font-size: 0.75rem;
  }
  
  .logout-btn {
    padding: 6px 12px;
    font-size: 0.75rem;
  }
  
  .page-title {
    font-size: 1.8rem;
  }
  
  .shop-name {
    font-size: 1.2rem;
  }
  
  .stats-row {
    grid-template-columns: 1fr;
  }
  
  .stat-info h2 {
    font-size: 1.8rem;
  }
}
</style>