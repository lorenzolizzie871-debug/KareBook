<template>
  <div class="admin-users">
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

    <main class="main">
      <div v-if="loading" class="loading-state">
        <i class="fas fa-spinner fa-spin"></i>
        <p>Loading users...</p>
      </div>

      <section v-else class="user-management">
        <div class="header-section">
          <div>
            <h2>User Management</h2>
            <p>Manage all registered users and approved shop owners</p>
          </div>
          <input
            type="text"
            v-model="search"
            placeholder=" Search users"
            class="search-bar"
          />
        </div>

        <!-- Stats Summary -->
        <div class="stats-summary">
          <div class="stat-card">
            <div class="stat-icon total-users">
              <i class="fas fa-users"></i>
            </div>
            <div class="stat-info">
              <h3>{{ totalUsersCount }}</h3>
              <p>Total Users</p>
            </div>
          </div>
          <div class="stat-card">
            <div class="stat-icon regular-users">
              <i class="fas fa-user"></i>
            </div>
            <div class="stat-info">
              <h3>{{ regularUsersCount }}</h3>
              <p>Regular Users</p>
            </div>
          </div>
          <div class="stat-card">
            <div class="stat-icon shop-owners">
              <i class="fas fa-store"></i>
            </div>
            <div class="stat-info">
              <h3>{{ shopOwnersCount }}</h3>
              <p>Approved Owners</p>
            </div>
          </div>
          <div class="stat-card">
            <div class="stat-icon total-bookings">
              <i class="fas fa-calendar-check"></i>
            </div>
            <div class="stat-info">
              <h3>{{ totalBookingsCount }}</h3>
              <p>Total Bookings</p>
            </div>
          </div>
        </div>

        <div v-if="filteredUsers.length === 0" class="empty-state">
          <i class="fas fa-users"></i>
          <h3>No users found</h3>
          <p>No users match your search criteria.</p>
        </div>

        <div
          class="user-card"
          v-for="user in filteredUsers"
          :key="user.id"
        >
          <div class="user-header">
            <div class="user-info">
              <h3>{{ user.name }}</h3>
              <p class="email">Email: {{ user.email }}</p>
              <p class="phone">Contact Number: {{ formatPhoneNumber(user.phone) }}</p>
              <p class="joined">Joined: {{ formatDate(user.createdAt) }}</p>
              <p class="location" v-if="user.address">Location: {{ formatAddress(user.address) }}</p>
              <p class="shop-name" v-if="user.shopName && user.role === 'owner'">
                <strong>Shop:</strong> {{ user.shopName }}
              </p>
              <p class="approval-status" v-if="user.role === 'owner'">
                <strong>Approval:</strong> 
                <span :class="user.shopStatus === 'approved' ? 'approved' : 'pending'">
                  {{ user.shopStatus || 'pending' }}
                </span>
              </p>
            </div>
            <div class="user-stats">
              <div class="rating-display" v-if="user.rating">
                <span class="rating-value">{{ user.rating }}</span>
                <div class="stars">
                  <i v-for="star in 5" :key="star" 
                    class="fas fa-star" 
                    :class="{ 'filled': star <= Math.floor(user.rating || 0), 'half-filled': !Number.isInteger(user.rating) && star === Math.ceil(user.rating || 0) }">
                  </i>
                </div>
              </div>
              <span class="bookings">Total Bookings: {{ user.totalBookings || 0 }}</span>
              <span class="machines" v-if="user.role === 'owner'">Machines: {{ user.machinesCount || 0 }}</span>
              <span class="status" :class="user.status?.toLowerCase() || 'active'">
                {{ formatStatus(user.status) }}
              </span>
            </div>
          </div>

          <div class="user-footer">
            <div class="role-badge" :class="user.role.toLowerCase()">
              <i :class="getRoleIcon(user.role)"></i>
              {{ formatRole(user.role) }}
            </div>
            <div class="actions">
              <button class="view-btn" @click="viewDetails(user)">
                <i class="fas fa-eye"></i> View Details
              </button>
              <button 
                v-if="user.status !== 'suspended'" 
                class="suspend-btn" 
                @click="suspendUser(user)"
              >
                <i class="fas fa-pause"></i> Suspend
              </button>
              <button 
                v-else 
                class="activate-btn" 
                @click="activateUser(user)"
              >
                <i class="fas fa-play"></i> Activate
              </button>
            </div>
          </div>
        </div>
      </section>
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
  query, 
  where 
} from "firebase/firestore";
import { getAuth, onAuthStateChanged, signOut } from "firebase/auth";

export default {
  name: "AdminUsers",
  data() {
    return {
      loading: true,
      search: "",
      users: []
    };
  },
  computed: {
    filteredUsers() {
      return this.users.filter(user =>
        user.name?.toLowerCase().includes(this.search.toLowerCase()) ||
        user.email?.toLowerCase().includes(this.search.toLowerCase()) ||
        user.phone?.toLowerCase().includes(this.search.toLowerCase()) ||
        user.address?.toLowerCase().includes(this.search.toLowerCase()) ||
        (user.shopName && user.shopName.toLowerCase().includes(this.search.toLowerCase()))
      );
    },
    totalUsersCount() {
      return this.users.length;
    },
    regularUsersCount() {
      return this.users.filter(user => user.role === 'user').length;
    },
    shopOwnersCount() {
      return this.users.filter(user => user.role === 'owner').length;
    },
    totalBookingsCount() {
      return this.users.reduce((total, user) => total + (user.totalBookings || 0), 0);
    }
  },
  methods: {
    async loadUsers() {
      try {
        console.log("🔄 Loading users from Firebase...");
        this.loading = true;

        const usersData = [];

        // Load regular users (all users from "users" collection)
        const usersSnapshot = await getDocs(collection(db, "users"));
        for (const userDoc of usersSnapshot.docs) {
          const userData = userDoc.data();
          
          // Load bookings for this user
          const bookingsQuery = query(
            collection(db, "bookings"),
            where("userUID", "==", userDoc.id)
          );
          const bookingsSnapshot = await getDocs(bookingsQuery);
          const totalBookings = bookingsSnapshot.size;

          // Load reviews and calculate rating for users
          const reviewsQuery = query(
            collection(db, "feedbacks"), // Changed from "reviews" to "feedbacks"
            where("userUID", "==", userDoc.id)
          );
          const reviewsSnapshot = await getDocs(reviewsQuery);
          const reviews = reviewsSnapshot.docs.map(doc => doc.data());
          const reviewsCount = reviews.length;
          
          let averageRating = 0;
          if (reviewsCount > 0) {
            const totalRating = reviews.reduce((sum, review) => sum + (review.rating || 0), 0);
            averageRating = Math.round((totalRating / reviewsCount) * 10) / 10;
          }

          const user = {
            id: userDoc.id,
            name: `${userData.firstName || ''} ${userData.lastName || ''}`.trim() || 'Unknown User',
            email: userData.email,
            phone: userData.phone || userData.phoneNumber,
            address: userData.address,
            role: 'user',
            status: userData.status || 'active',
            rating: averageRating,
            totalBookings: totalBookings,
            createdAt: userData.createdAt,
            reviewsCount: reviewsCount
          };

          usersData.push(user);
        }

        // 🔥 BAGO: Load ONLY APPROVED shop owners
        const ownersQuery = query(
          collection(db, "owners"),
          where("shopStatus", "==", "approved") // 🎯 FILTER FOR APPROVED OWNERS ONLY
        );
        
        const ownersSnapshot = await getDocs(ownersQuery);
        console.log("✅ Approved owners found:", ownersSnapshot.size);
        
        for (const ownerDoc of ownersSnapshot.docs) {
          const ownerData = ownerDoc.data();
          
          // Double check na approved talaga
          if (ownerData.shopStatus !== 'approved') {
            console.log("⏭️ Skipping non-approved owner:", ownerData.shopName);
            continue;
          }
          
          // Load bookings for this owner
          const bookingsQuery = query(
            collection(db, "bookings"),
            where("ownerUID", "==", ownerDoc.id)
          );
          const bookingsSnapshot = await getDocs(bookingsQuery);
          const totalBookings = bookingsSnapshot.size;

          // Load machines for this owner
          const machinesQuery = query(
            collection(db, "videokeMachines"),
            where("ownerUID", "==", ownerDoc.id)
          );
          const machinesSnapshot = await getDocs(machinesQuery);
          const machinesCount = machinesSnapshot.size;

          // Load reviews and calculate rating for owners
          const reviewsQuery = query(
            collection(db, "feedbacks"), // Changed from "reviews" to "feedbacks"
            where("ownerUID", "==", ownerDoc.id)
          );
          const reviewsSnapshot = await getDocs(reviewsQuery);
          const reviews = reviewsSnapshot.docs.map(doc => doc.data());
          const reviewsCount = reviews.length;
          
          let averageRating = 0;
          if (reviewsCount > 0) {
            const totalRating = reviews.reduce((sum, review) => sum + (review.rating || 0), 0);
            averageRating = Math.round((totalRating / reviewsCount) * 10) / 10;
          }

          const ownerName = ownerData.firstName && ownerData.lastName 
            ? `${ownerData.firstName} ${ownerData.lastName}`
            : ownerData.ownerName || 'Unknown Owner';

          const owner = {
            id: ownerDoc.id,
            name: ownerName,
            email: ownerData.email,
            phone: ownerData.phone || ownerData.phoneNumber,
            address: ownerData.shopAddress || ownerData.address,
            role: 'owner',
            status: ownerData.status || 'active',
            shopStatus: ownerData.shopStatus, // Store approval status
            rating: averageRating,
            totalBookings: totalBookings,
            machinesCount: machinesCount,
            createdAt: ownerData.createdAt,
            reviewsCount: reviewsCount,
            shopName: ownerData.shopName
          };

          usersData.push(owner);
        }

        this.users = usersData.sort((a, b) => new Date(b.createdAt) - new Date(a.createdAt));
        
        console.log("✅ Users loaded:", this.users.length);
        console.log("📋 All users data:", this.users);
        
        this.loading = false;

      } catch (error) {
        console.error("❌ Error loading users:", error);
        this.loading = false;
        
        // Fallback: Try to load all owners and filter manually
        if (error.message.includes('index') || error.code === 'failed-precondition') {
          console.log("🔄 Falling back to manual filtering for owners...");
          await this.loadAllOwnersAndFilter(usersData);
        }
      }
    },

    // Fallback method kung may index error
    async loadAllOwnersAndFilter(existingUsers) {
      try {
        const ownersSnapshot = await getDocs(collection(db, "owners"));
        const usersData = [...existingUsers];
        
        for (const ownerDoc of ownersSnapshot.docs) {
          const ownerData = ownerDoc.data();
          
          // MANUAL FILTERING: Tanging approved owners lang
          if (ownerData.shopStatus !== 'approved') {
            continue;
          }
          
          // ... rest of the owner loading logic same as above
          const bookingsQuery = query(
            collection(db, "bookings"),
            where("ownerUID", "==", ownerDoc.id)
          );
          const bookingsSnapshot = await getDocs(bookingsQuery);
          const totalBookings = bookingsSnapshot.size;

          const machinesQuery = query(
            collection(db, "videokeMachines"),
            where("ownerUID", "==", ownerDoc.id)
          );
          const machinesSnapshot = await getDocs(machinesQuery);
          const machinesCount = machinesSnapshot.size;

          const reviewsQuery = query(
            collection(db, "feedbacks"),
            where("ownerUID", "==", ownerDoc.id)
          );
          const reviewsSnapshot = await getDocs(reviewsQuery);
          const reviews = reviewsSnapshot.docs.map(doc => doc.data());
          const reviewsCount = reviews.length;
          
          let averageRating = 0;
          if (reviewsCount > 0) {
            const totalRating = reviews.reduce((sum, review) => sum + (review.rating || 0), 0);
            averageRating = Math.round((totalRating / reviewsCount) * 10) / 10;
          }

          const ownerName = ownerData.firstName && ownerData.lastName 
            ? `${ownerData.firstName} ${ownerData.lastName}`
            : ownerData.ownerName || 'Unknown Owner';

          const owner = {
            id: ownerDoc.id,
            name: ownerName,
            email: ownerData.email,
            phone: ownerData.phone || ownerData.phoneNumber,
            address: ownerData.shopAddress || ownerData.address,
            role: 'owner',
            status: ownerData.status || 'active',
            shopStatus: ownerData.shopStatus,
            rating: averageRating,
            totalBookings: totalBookings,
            machinesCount: machinesCount,
            createdAt: ownerData.createdAt,
            reviewsCount: reviewsCount,
            shopName: ownerData.shopName
          };

          usersData.push(owner);
        }

        this.users = usersData.sort((a, b) => new Date(b.createdAt) - new Date(a.createdAt));
        console.log("✅ Users loaded (manual filter):", this.users.length);
        
      } catch (fallbackError) {
        console.error("❌ Error in fallback loading:", fallbackError);
      }
    },

    async suspendUser(user) {
      try {
        if (confirm(`Are you sure you want to suspend ${user.name}? This will prevent them from using the platform.`)) {
          const collectionName = user.role === 'owner' ? 'owners' : 'users';
          const userRef = doc(db, collectionName, user.id);
          await updateDoc(userRef, {
            status: "suspended",
            suspendedAt: new Date()
          });

          // Update local state
          user.status = "suspended";
          
          alert(`✅ ${user.name} has been suspended.`);
        }
      } catch (error) {
        console.error("❌ Error suspending user:", error);
        alert("Error suspending user. Please try again.");
      }
    },

    async activateUser(user) {
      try {
        if (confirm(`Are you sure you want to activate ${user.name}?`)) {
          const collectionName = user.role === 'owner' ? 'owners' : 'users';
          const userRef = doc(db, collectionName, user.id);
          await updateDoc(userRef, {
            status: "active",
            activatedAt: new Date()
          });

          // Update local state
          user.status = "active";
          
          alert(`✅ ${user.name} has been activated.`);
        }
      } catch (error) {
        console.error("❌ Error activating user:", error);
        alert("Error activating user. Please try again.");
      }
    },

    viewDetails(user) {
      console.log("Viewing user details:", user);
      const userType = user.role === 'owner' ? 'Shop Owner' : 'Regular User';
      const shopInfo = user.shopName ? `\nShop: ${user.shopName}` : '';
      const approvalInfo = user.role === 'owner' ? `\nApproval Status: ${user.shopStatus || 'pending'}` : '';
      
      alert(`User Details:\n\nName: ${user.name}\nEmail: ${user.email}\nPhone: ${user.phone}\nType: ${userType}${shopInfo}${approvalInfo}\nAddress: ${user.address || 'Not provided'}\nBookings: ${user.totalBookings}\nRating: ${user.rating || 'N/A'} ⭐\nStatus: ${user.status}\nJoined: ${this.formatDate(user.createdAt)}`);
    },

    // Formatting helper methods
    formatAddress(address) {
      if (!address) return 'Address not provided';
      return address.length > 50 ? address.substring(0, 50) + '...' : address;
    },

    formatPhoneNumber(phone) {
      if (!phone) return 'Phone not provided';
      return phone;
    },

    formatDate(date) {
      if (!date) return 'Unknown date';
      try {
        if (date.toDate) {
          return date.toDate().toLocaleDateString();
        }
        return new Date(date).toLocaleDateString();
      } catch (error) {
        return 'Invalid date';
      }
    },

    formatStatus(status) {
      if (!status) return 'Active';
      return status.charAt(0).toUpperCase() + status.slice(1);
    },

    formatRole(role) {
      return role === 'owner' ? 'Shop Owner' : 'Regular User';
    },

    getRoleIcon(role) {
      return role === 'owner' ? 'fas fa-store' : 'fas fa-user';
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
        this.$router.push("/");
      });
    }
  },

  async mounted() {
    const auth = getAuth();
    
    onAuthStateChanged(auth, async (user) => {
      if (user) {
        await this.loadUsers();
      } else {
        this.$router.push("/");
      }
    });
  }
};
</script>

<style scoped>
.admin-users {
  background: linear-gradient(135deg, rgba(248, 246, 255, 0.95) 0%, rgba(240, 237, 255, 0.9) 100%);
  min-height: 100vh;
  font-family: "Inter", sans-serif;
  color: #222;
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
  padding: 8px 16px;
  border-radius: 9999px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s;
}

.logout-btn:hover {
  background: #e05a5a;
}

.main {
  flex: 1;
  max-width: 1900px;
  margin: 100px auto 80px;
  padding: 0 2rem;
  width: 100%;
}

.loading-state {
  text-align: center;
  padding: 3rem;
  color: white;
}

.loading-state i {
  font-size: 2rem;
  margin-bottom: 1rem;
  color: #a855f7;
}

.stats-summary {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1.5rem;
  margin-bottom: 2rem;
}

.stat-card {
  background: white;
  border-radius: 16px;
  padding: 1.5rem;
  display: flex;
  align-items: center;
  gap: 1rem;
  box-shadow: 0 6px 15px rgba(0, 0, 0, 0.1);
  transition: all 0.3s ease;
  border: 1px solid #e5e7eb;
  min-height: 100px;
}

.stat-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 12px 25px rgba(0, 0, 0, 0.15);
}

.stat-icon {
  width: 60px;
  height: 60px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.5rem;
  flex-shrink: 0;
}

.stat-info {
  flex: 1;
  text-align: left;
}

.stat-info h3 {
  font-size: 2.5rem;
  font-weight: 800;
  margin: 0 0 0.5rem 0;
  color: #111827;
  justify-content: center;
  margin-left: 90px;
}

.stat-info p {
  margin: 0;
  color: #6b7280;
  font-size: 0.9rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  margin-left: 50px;
}

.empty-state {
  text-align: center;
  padding: 3rem;
  background: white;
  border-radius: 12px;
  color: #6b7280;
  margin-top: 2rem;
}

.empty-state i {
  font-size: 3rem;
  margin-bottom: 1rem;
  color: #9ca3af;
}

.empty-state h3 {
  margin-bottom: 0.5rem;
  color: #4b5563;
  font-size: 1.5rem;
}

.empty-state p {
  color: #6b7280;
  font-size: 1rem;
}

.user-management h2 {
  font-size: 2rem;
  font-weight: 800;
  color: #624d8f;
  margin-bottom: 1rem;
  font-family: "Montserrat", sans-serif;
  margin-top: 20px;
}

.user-management > .header-section > div > p {
  font-size: 1.1rem;
  color: #8f6ca3;
  font-weight: 500;
  margin-top: -5px;
}

.header-section {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2rem;
  flex-wrap: wrap;
  gap: 1rem;
}

.search-bar {
  background: #fff;
  border: 2px solid #e5e7eb;
  border-radius: 12px;
  padding: 0.75rem 1rem;
  width: 300px;
  outline: none;
  font-size: 1rem;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  transition: all 0.3s ease;
}

.search-bar:focus {
  border-color: #a855f7;
  box-shadow: 0 0 0 3px rgba(168, 85, 247, 0.2);
  transform: translateY(-1px);
}

/* ===== USER CARD ===== */
.user-card {
  background: #fff;
  border-radius: 16px;
  padding: 1.5rem;
  margin-bottom: 1.5rem;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  transition: all 0.3s ease;
  border: 1px solid #f3f4f6;
}

.user-card:hover {
  transform: translateY(-3px);
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.15);
}

.user-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 1rem;
  flex-wrap: wrap;
  gap: 1rem;
}

.user-info {
  flex: 1;
  min-width: 300px;
}

.user-info h3 {
  font-size: 1.4rem;
  margin-bottom: 0.75rem;
  color: #111827;
  font-weight: 700;
}

.user-info .email,
.user-info .phone,
.user-info .joined,
.user-info .location,
.user-info .shop-name,
.user-info .approval-status {
  color: #6b7280;
  font-size: 0.9rem;
  margin-bottom: 0.25rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.user-info .approval-status .approved {
  color: #059669;
  font-weight: 600;
}

.user-info .approval-status .pending {
  color: #d97706;
  font-weight: 600;
}

.user-stats {
  text-align: right;
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 0.75rem;
  min-width: 200px;
}

.rating-display {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 0.25rem;
  padding: 0.5rem;
  background: #f8fafc;
  border-radius: 8px;
}

.rating-value {
  font-size: 1.1rem;
  font-weight: 700;
  color: #f59e0b;
}

.stars {
  display: flex;
  gap: 2px;
}

.stars .fas.fa-star {
  color: #d1d5db;
  font-size: 0.8rem;
}

.stars .fas.fa-star.filled {
  color: #f59e0b;
}

.stars .fas.fa-star.half-filled {
  background: linear-gradient(90deg, #f59e0b 50%, #d1d5db 50%);
  background-clip: text;
  -webkit-text-fill-color: transparent;
}

.bookings, .machines {
  color: #6b7280;
  font-size: 0.9rem;
  font-weight: 500;
  padding: 0.4rem 0.8rem;
  background: #f3f4f6;
  border-radius: 8px;
}

.status {
  background: #e5e7eb;
  color: #111827;
  padding: 0.5rem 1rem;
  border-radius: 20px;
  font-size: 0.8rem;
  font-weight: 700;
  text-transform: capitalize;
  letter-spacing: 0.5px;
}

.status.active {
  background: #dcfce7;
  color: #166534;
  border: 1px solid #bbf7d0;
}

.status.suspended {
  background: #fee2e2;
  color: #dc2626;
  border: 1px solid #fecaca;
}

.user-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 1rem;
  border-top: 2px solid #e5e7eb;
  flex-wrap: wrap;
  gap: 1rem;
}

.role-badge {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.5rem 1rem;
  border-radius: 20px;
  font-size: 0.9rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.role-badge.user {
  background: #dbeafe;
  color: #2563eb;
  border: 1px solid #bfdbfe;
}

.role-badge.owner {
  background: #dcfce7;
  color: #16a34a;
  border: 1px solid #bbf7d0;
}

.actions {
  display: flex;
  gap: 0.75rem;
  flex-wrap: wrap;
}

.view-btn, .suspend-btn, .activate-btn, .analytics-btn {
  border: none;
  padding: 0.6rem 1rem;
  border-radius: 8px;
  cursor: pointer;
  font-size: 0.9rem;
  font-weight: 600;
  transition: all 0.3s;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.view-btn {
  background: #6d28d9;
  color: white;
}

.view-btn:hover {
  background: #5b21b6;
  transform: translateY(-1px);
}

.suspend-btn {
  background: #e11d48;
  color: white;
}

.suspend-btn:hover {
  background: #be123c;
  transform: translateY(-1px);
}

.activate-btn {
  background: #059669;
  color: white;
}

.activate-btn:hover {
  background: #047857;
  transform: translateY(-1px);
}

.analytics-btn {
  background: #7c3aed;
  color: white;
}

.analytics-btn:hover {
  background: #6d28d9;
  transform: translateY(-1px);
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
  .header-section {
    flex-direction: column;
    align-items: flex-start;
  }
  
  .search-bar {
    width: 100%;
  }
  
  .user-header {
    flex-direction: column;
    align-items: flex-start;
  }
  
  .user-stats {
    text-align: left;
    align-items: flex-start;
    width: 100%;
  }
  
  .rating-display {
    align-items: flex-start;
  }
  
  .user-footer {
    flex-direction: column;
    align-items: flex-start;
  }
  
  .actions {
    width: 100%;
    justify-content: space-between;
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
  
  .stats-summary {
    grid-template-columns: 1fr 1fr;
    gap: 1rem;
  }
  
  .stat-card {
    padding: 1rem;
  }
  
  .stat-info h3 {
    font-size: 1.5rem;
    margin-left: 0;
    text-align: center;
  }
  
  .stat-info p {
    margin-left: 0;
    text-align: center;
  }
}

@media (max-width: 480px) {
  .main {
    margin: 80px auto 60px;
    padding: 0 1rem;
  }
  
  .user-card {
    padding: 1rem;
  }
  
  .stats-summary {
    grid-template-columns: 1fr;
  }
  
  .stat-card {
    flex-direction: column;
    text-align: center;
    gap: 0.75rem;
  }
  
  .stat-info {
    text-align: center;
  }
  
  .actions {
    flex-direction: column;
  }
  
  .actions button {
    width: 100%;
    justify-content: center;
  }
}
</style>