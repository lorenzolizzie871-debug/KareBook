<template>
  <div class="map-view">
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
          </button>
        </div>
      </nav>
    </header>

    <!-- ===== MAIN CONTENT ===== -->
    <main class="main">
      <!-- SHOP/MAP VIEW -->
      <div>
        <h1 class="page-title">Shop Locations in Victoria</h1>
        <p class="page-subtitle">Find videoke rental shops in Victoria</p>

        <div class="map-layout">
          <!-- ===== LEFT MAP ===== -->
          <div class="map-section">
            <div id="map" class="map-box"></div>
          </div>

          <!-- ===== RIGHT PANEL ===== -->
          <div class="right-panel">
            <div class="panel-content">
              <h3 class="list-title">All Shops</h3>
              <p class="list-subtitle">Click a shop marker or select below</p>

              <div
                v-for="shop in shops"
                :key="shop.id"
                class="shop-card"
                :class="{ active: selectedShop && selectedShop.id === shop.id }"
                @click="selectShop(shop)"
              >
                <h4 class="shop-name">{{ shop.shopName }}</h4>
                <div class="shop-rating">⭐ {{ shop.rating || 0 }}</div>
                <p class="shop-address">📍 {{ shop.shopAddress }}</p>
                <span class="machine-count">{{ shop.videokes.length }} machines</span>
              </div>

              <div v-if="selectedShop" class="selected-shop">
                <h3>{{ selectedShop.shopName }}</h3>
                <p>{{ selectedShop.shopAddress }}</p>
                <p>⭐ {{ selectedShop.rating || 0 }}</p>
                <button class="view-btn" @click="showMachines">View Machines</button>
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
import { db, auth } from "@/firebase/config";
import { collection, getDocs } from "firebase/firestore";
import L from "leaflet";
import "leaflet/dist/leaflet.css";

export default {
  name: "UserMapView",
  data() {
    return {
      activePage: "Map View",
      showMobileMenu: false,
      navButtons: [
        { name: "Dashboard", label: "Dashboard", route: "/user-dashboard" },
        { name: "Map View", label: "Map View", route: "/user-mapview" },
        { name: "My Bookings", label: "My Bookings", route: "/user-books" },
        { name: "Notifications", label: "Notifications", route: "/user-notifications" },
        { name: "Profile", label: "Profile", route: "/user-profile" },
      ],
      map: null,
      shops: [],
      markers: [],
      selectedShop: null,
      currentUser: null,
    };
  },
  methods: {
    // ✅ ADD THIS NAVIGATE METHOD
    navigate(route, name) {
      this.showMobileMenu = false;
      this.activePage = name;
      this.$router.push(route);
    },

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
    
    logout() {
      localStorage.removeItem("isLoggedIn");
      localStorage.removeItem("userRole");
      this.$router.push("/");
    },
    
    async loadShops() {
      try {
        console.log("🟡 Loading shops and machines from Firebase...");
        
        // Get current user
        auth.onAuthStateChanged((user) => {
          if (user) {
            this.currentUser = user;
          }
        });

        const ownersSnapshot = await getDocs(collection(db, "owners"));
        const shopsMap = new Map();

        for (const docSnap of ownersSnapshot.docs) {
          const data = docSnap.data();
          
          // ✅ ADDED: Check if shop is approved before adding to map
          if (data.latitude && data.longitude && data.shopName && data.shopStatus === "approved") {
            shopsMap.set(data.shopName, {
              id: docSnap.id,
              ...data,
              videokes: []
            });
            console.log(`✅ Approved shop: ${data.shopName}`);
          } else if (data.shopStatus === "pending") {
            console.log(`⏳ Pending shop (not shown on map): ${data.shopName}`);
          } else if (!data.latitude || !data.longitude) {
            console.log(`❌ Shop missing coordinates: ${data.shopName}`);
          }
        }

        const machinesSnapshot = await getDocs(collection(db, "videokeMachines"));
        console.log(`🟢 Found ${machinesSnapshot.size} machines in videokeMachines`);

        machinesSnapshot.forEach((docSnap) => {
          const machineData = docSnap.data();
          
          // Add default features if not present
          if (!machineData.features) {
            machineData.features = ["50,000 Songs", "Dual Wireless Mics", "Echo Effect", "LED Display"];
          }
          
          if (machineData.shopName) {
            if (shopsMap.has(machineData.shopName)) {
              const shop = shopsMap.get(machineData.shopName);
              shop.videokes.push({
                id: docSnap.id,
                ...machineData
              });
            } else {
              // ✅ ADDED: Only create auto-shop if the original shop is approved
              console.log(`⚠️ Machine found for shop not in approved list: ${machineData.shopName}`);
            }
          }
        });

        this.shops = Array.from(shopsMap.values());
        console.log(`✅ Final APPROVED shops data: ${this.shops.length} shops`, this.shops);

        this.initMap();
      } catch (error) {
        console.error("❌ Error loading shops:", error);
      }
    },
    
    initMap() {
      if (this.map) this.map.remove();
      this.map = L.map("map").setView([13.1724, 121.2782], 16);
      L.tileLayer("https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png", {
        attribution: "&copy; OpenStreetMap",
      }).addTo(this.map);

      this.markers = [];

      const approvedShops = this.shops.filter(shop => 
        shop.latitude && 
        shop.longitude && 
        shop.shopStatus === "approved"
      );

      console.log(`📍 Adding ${approvedShops.length} approved shops to map`);

      approvedShops.forEach((shop) => {
        const marker = L.marker([shop.latitude, shop.longitude])
          .addTo(this.map)
          .bindPopup(`
            <div style="text-align: center; padding: 8px;">
              <b style="color: #624d8f;">${shop.shopName}</b><br>
              <small>${shop.shopAddress}</small><br>
              <span style="color: ${shop.videokes.length > 0 ? '#22c55e' : '#ef4444'}; font-weight: bold;">
                ${shop.videokes.length} machine(s) available
              </span>
              <br>
              <small style="color: #10b981;">✅ Approved Shop</small>
            </div>
          `)
          .on("click", () => this.selectShop(shop));
        this.markers.push(marker);
      });

      // Auto-select first shop if available
      if (approvedShops.length > 0) {
        this.selectShop(approvedShops[0]);
      } else {
        console.log("ℹ️ No approved shops found to display on map");
        this.selectedShop = null;
      }
    },

    selectShop(shop) {
      this.selectedShop = shop;
      this.map.setView([shop.latitude, shop.longitude], 17);
    },

    showMachines() {
      if (this.selectedShop && this.selectedShop.videokes && this.selectedShop.videokes.length > 0) {
        const shopData = {
          id: this.selectedShop.id,
          shopName: this.selectedShop.shopName,
          shopAddress: this.selectedShop.shopAddress,
          videokesCount: this.selectedShop.videokes.length
        };
        
        localStorage.setItem('selectedShopFromMap', JSON.stringify(shopData));
        console.log('📍 Saved shop to localStorage:', shopData);
        
        // Redirect to User Dashboard
        this.$router.push('/user-dashboard');
      } else {
        alert("No machines available for this shop");
      }
    },
  },
  
  mounted() {
    this.loadShops();
    // Add click outside listener for mobile menu
    document.addEventListener('click', this.closeMobileMenuOnClickOutside);
  },
  
  beforeUnmount() {
    // Remove event listener when component is destroyed
    document.removeEventListener('click', this.closeMobileMenuOnClickOutside);
  }
};
</script>

<style scoped>
/* ===== GLOBAL STYLES ===== */
.map-view {
  background: linear-gradient(135deg, rgba(248, 246, 255, 0.95) 0%, rgba(240, 237, 255, 0.9) 100%);
  min-height: 100vh;
  font-family: "Inter", sans-serif;
  color: #2d3748;
  display: flex;
  flex-direction: column;
  position: relative;
  width: 100%;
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
  z-index: 1002; /* Increased z-index */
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

/* ===== MAIN CONTENT ===== */
.main {
  flex: 1;
  max-width: 90%;
  margin: 8rem auto 6rem;
  padding: 0 2rem;
  width: 90%;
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
  margin-bottom: 1.5rem;
}

/* ===== MAP LAYOUT ===== */
.map-layout {
  display: grid;
  grid-template-columns: 3fr 1fr;
  gap: 1.5rem;
  min-height: 100vh;
  width: 100%;
}

.map-section {
  width: 100%;
  position: relative;
}

.map-box {
  height: 650px;
  border-radius: 12px;
  overflow: hidden;
  width: 100%;
  position: relative;
}

/* Fix for Leaflet map z-index */
.map-box :deep(.leaflet-control-zoom) {
  z-index: 1 !important; /* Lower z-index for map controls */
}

.map-box :deep(.leaflet-control) {
  z-index: 1 !important;
}

.map-box :deep(.leaflet-popup) {
  z-index: 2 !important;
}

/* ===== RIGHT PANEL ===== */
.right-panel {
  background: white;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
  overflow-y: auto;
  max-height: 650px;
  width: 100%;
}

.panel-content {
  padding: 1.5rem;
}

.list-title {
  font-size: 1.3rem;
  font-weight: 700;
  color: #624d8f;
  margin-bottom: 0.5rem;
}

.list-subtitle {
  color: #6b7280;
  font-size: 0.9rem;
  margin-bottom: 1.5rem;
}

/* SHOP CARD */
.shop-card {
  border: 1px solid #e5e7eb;
  border-radius: 10px;
  padding: 1rem;
  margin-bottom: 1rem;
  transition: all 0.3s ease;
  cursor: pointer;
  position: relative;
}

.shop-card.active,
.shop-card:hover {
  background: rgba(98, 77, 143, 0.05);
  border-color: #624d8f;
}

.shop-name {
  font-weight: 600;
  color: #111827;
  margin-bottom: 0.3rem;
}

.shop-rating {
  color: #f59e0b;
  font-size: 0.9rem;
  margin-bottom: 0.25rem;
}

.shop-address {
  color: #6b7280;
  font-size: 0.85rem;
  margin-bottom: 0.5rem;
}

.machine-count {
  font-size: 0.8rem;
  color: #624d8f;
  font-weight: 600;
}

.selected-shop {
  margin-top: 1rem;
  padding-top: 1rem;
  border-top: 1px solid #e5e7eb;
}

.selected-shop h3 {
  color: #624d8f;
  margin-bottom: 0.5rem;
}

.view-btn {
  margin-top: 1rem;
  background: #624d8f;
  color: white;
  border: none;
  padding: 0.8rem 1.5rem;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.3s;
  font-size: 0.95rem;
  width: 100%;
}

.view-btn:hover {
  background: #8f6ca3;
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

  /* Mobile Navigation - HIGHER Z-INDEX */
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
    z-index: 1003; /* Higher than map controls */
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
    z-index: 1004; /* Even higher for buttons */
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
    text-align: left;
    margin-top: 20px;
  }

  .page-subtitle {
    font-size: 1rem;
    text-align: left;
    margin-top: -5px;
  }

  /* Map Layout for Mobile */
  .map-layout {
    grid-template-columns: 1fr;
    gap: 1rem;
  }

  .map-box {
    height: 400px;
    border-radius: 8px;
  }

  /* Ensure map controls are below mobile menu */
  .map-box :deep(.leaflet-control-zoom) {
    z-index: 1 !important;
  }

  .map-box :deep(.leaflet-control) {
    z-index: 1 !important;
  }

  .right-panel {
    max-height: 400px;
    border-radius: 8px;
  }

  .panel-content {
    padding: 1rem;
  }

  .list-title {
    font-size: 1.1rem;
  }

  .list-subtitle {
    font-size: 0.85rem;
  }

  .shop-card {
    padding: 0.8rem;
    margin-bottom: 0.8rem;
  }

  .shop-name {
    font-size: 0.95rem;
  }

  .shop-address {
    font-size: 0.8rem;
  }

  .view-btn {
    padding: 0.7rem 1rem;
    font-size: 0.9rem;
  }
}

/* Small Mobile Devices */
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

  .map-box {
    height: 350px;
  }

  .right-panel {
    max-height: 350px;
  }

  .shop-card {
    padding: 0.7rem;
  }

  .shop-name {
    font-size: 0.9rem;
  }

  .shop-rating {
    font-size: 0.8rem;
  }

  .shop-address {
    font-size: 0.75rem;
  }

  .machine-count {
    font-size: 0.75rem;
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

  .map-layout {
    grid-template-columns: 2fr 1fr;
  }

  .map-box {
    height: 550px;
  }

  .right-panel {
    max-height: 550px;
  }
}

/* Large Desktop Screens */
@media (min-width: 1400px) {
  .map-layout {
    grid-template-columns: 4fr 1fr;
  }
  
  .main {
    max-width: 95%;
    padding: 0 3rem;
  }
}

@media (min-width: 1600px) {
  .map-layout {
    grid-template-columns: 5fr 1fr;
  }
  
  .main {
    max-width: 98%;
  }
}

/* Touch-friendly Improvements */
@media (hover: none) and (pointer: coarse) {
  .nav-btn:hover,
  .shop-card:hover {
    transform: none;
  }

  .nav-btn:active,
  .shop-card:active {
    transform: scale(0.98);
  }

  .view-btn {
    min-height: 44px;
    display: flex;
    align-items: center;
    justify-content: center;
  }
}

/* Smooth transitions */
.nav-btn, .burger-menu, .shop-card {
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
  z-index: 1001; /* Below mobile menu but above map */
}

.nav-links.mobile-open::before {
  opacity: 1;
  visibility: visible;
}

/* Additional fix for Leaflet controls */
:deep(.leaflet-top) {
  z-index: 1 !important;
}

:deep(.leaflet-bottom) {
  z-index: 1 !important;
}

:deep(.leaflet-control) {
  z-index: 1 !important;
}
</style>