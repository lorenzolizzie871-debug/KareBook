<template>
  <div class="owner-videoke">
    <!-- ===== HEADER ===== -->
    <header class="header">
      <nav class="nav">
        <div class="logo">
          <img src="/images/karebook-logo.png" alt="KareBook Logo" />
          <span class="logo-text">KareBook</span>
        </div>

        <div class="nav-links">
          <router-link to="/owner-dashboard" class="nav-btn">Dashboard</router-link>
          <router-link to="/owner-bookings" class="nav-btn">Bookings</router-link>
          <router-link to="/owner-videoke" class="nav-btn active">Videoke Machines</router-link>
          <router-link to="/owner-payments" class="nav-btn">Payments</router-link>
          <router-link to="/owner-analytics" class="nav-btn">Analytics</router-link>
          <router-link to="/owner-shop-info" class="nav-btn">Shop Info</router-link>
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
      <div class="top-section">
        <div>
          <h1>Videoke Machines</h1>
          <p>Manage your videoke inventory</p>
          <div class="debug-info" v-if="machines.length > 0">
            <small>Loaded {{ machines.length }} machines • Owner: {{ ownerName }} • Shop: {{ shopName }}</small>
          </div>
        </div>
        <div class="top-buttons">
          <button class="calendar-toggle-btn" @click="toggleCalendar">
             {{ showCalendar ? "Hide Calendar" : "Show Calendar" }}
          </button>
          <button class="add-btn" @click="openAddModal" :disabled="shopStatus !== 'approved'">
            <span>+</span> Add Machine
          </button>
          <!-- 🔥 CREATE INDEX BUTTON -->
          <button class="index-btn" @click="createIndex" v-if="showIndexAlert">
            🔧 Create Index
          </button>
        </div>
      </div>

      <!-- Index Alert -->
      <div v-if="showIndexAlert" class="index-alert">
        <div class="alert-content">
          <i class="fas fa-database"></i>
          <div>
            <h4>Database Index Required</h4>
            <p>Click the "Create Index" button to set up the required database index.</p>
            <small>This is needed for sorting machines by creation date.</small>
          </div>
          <button class="create-index-btn" @click="createIndex">Create Index</button>
        </div>
      </div>

      <!-- Loading State -->
      <div v-if="loading" class="loading-state">
        <i class="fas fa-spinner fa-spin"></i>
        <p>Loading machines...</p>
        <small v-if="indexCreating">Creating database index... This may take a few minutes.</small>
      </div>

      <!-- Error State -->
      <div v-else-if="loadError" class="error-state">
        <i class="fas fa-exclamation-triangle"></i>
        <h3>Error Loading Machines</h3>
        <p>{{ loadError }}</p>
        <div class="error-actions">
          <button class="retry-btn" @click="loadMachines">Retry</button>
          <button class="simple-query-btn" @click="loadMachinesSimple">Load Without Sorting</button>
          <a :href="indexCreationUrl" target="_blank" class="create-index-link" v-if="indexCreationUrl">
            🔧 Create Index in Firebase Console
          </a>
        </div>
      </div>

      <!-- ===== MACHINES GRID ===== -->
      <div v-else class="videoke-grid">
        <div v-for="machine in machines" :key="machine.id" class="videoke-card">
          <img
            v-if="machine.image"
            :src="machine.image"
            alt="Machine Image"
            class="machine-img"
            @error="onImageError($event)"
          />
          <img v-else src="/images/default.png" alt="Default Image" class="machine-img" />

          <div class="card-body">
            <div class="card-header">
              <div class="machine-title-section">
                <h3>{{ machine.name }}</h3>
                <span class="machine-id">ID: {{ machine.machineID || machine.id }}</span>
              </div>
              <span :class="['status', machine.status]">{{ machine.status }}</span>
            </div>
            
            <p class="desc">{{ machine.description }}</p>
            
            <!-- RATING SECTION -->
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
              <span class="branch">📍 {{ machine.shopName || shopName }}</span>
              <span class="owner" v-if="machine.ownerName">👤 {{ machine.ownerName }}</span>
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

            <div class="card-actions">
              <button class="edit-btn" @click="openEditModal(machine)">Edit</button>
              <button class="delete-btn" @click="deleteMachine(machine.id)">Delete</button>
            </div>
          </div>
        </div>

        <p v-if="machines.length === 0 && !loading" class="empty-text">
          No videoke machines added yet. Click "Add Machine" to get started!
        </p>
      </div>

      <!-- ===== CALENDAR SECTION ===== -->
      <section v-if="showCalendar" class="calendar-section">
        <h2>Booking Calendar</h2>
        <vue-cal
          style="height: 600px"
          default-view="month"
          :events="calendarEvents"
          :time="false"
          locale="en"
        ></vue-cal>
      </section>
    </main>

    <!-- ===== ADD MACHINE MODAL ===== -->
    <div v-if="showAddModal" class="modal-overlay" @click.self="closeModal">
      <div class="modal">
        <h2>Add New Videoke Machine</h2>
        <form @submit.prevent="addMachine" class="machine-form">
          <div class="form-group">
            <label>Machine Name *</label>
            <input v-model="newMachine.name" required placeholder="e.g., Karaoke Pro 3000" />
          </div>

          <div class="form-group">
            <label>Description *</label>
            <textarea 
              v-model="newMachine.description" 
              rows="3" 
              required 
              placeholder="Professional-grade videoke machine with massive song library and premium sound system."
            ></textarea>
          </div>

          <div class="form-row">
            <div class="form-group">
              <label>Price per day (₱) *</label>
              <input type="number" v-model="newMachine.price" required placeholder="3500" />
            </div>
            <div class="form-group">
              <label>Status *</label>
              <select v-model="newMachine.status" required>
                <option value="available">Available</option>
                <option value="reserved">Reserved</option>
                <option value="rented">Rented</option>
                <option value="unavailable">Unavailable</option>
              </select>
            </div>
          </div>

          <div class="form-group">
            <label>Machine Type *</label>
            <select v-model="newMachine.type" required>
              <option value="basic">Basic</option>
              <option value="premium">Premium</option>
              <option value="deluxe">Deluxe</option>
              <option value="ultimate">Ultimate</option>
            </select>
          </div>

          <!-- FEATURES SECTION -->
          <div class="form-group">
            <label>Features (Max 5)</label>
            <div class="features-inputs">
              <div 
                v-for="(feature, index) in newMachine.features" 
                :key="index" 
                class="feature-input-row"
              >
                <input 
                  v-model="newMachine.features[index]" 
                  :placeholder="`Feature ${index + 1} (e.g., Dual Wireless Mics)`"
                  maxlength="30"
                />
                <button 
                  type="button" 
                  class="remove-feature-btn" 
                  @click="removeFeature(index)"
                  :disabled="newMachine.features.length <= 1"
                >
                  ✕
                </button>
              </div>
            </div>
            <button 
              type="button" 
              class="add-feature-btn" 
              @click="addFeature"
              :disabled="newMachine.features.length >= 5"
            >
              + Add Feature
            </button>
            <small>Add key features that will be displayed on the machine card</small>
          </div>

          <div class="form-group">
            <label>Image URL</label>
            <input 
              v-model="newMachine.imageUrl" 
              type="url" 
              placeholder="https://example.com/image.jpg" 
            />
            <small>Leave empty for default image</small>
          </div>

          <div v-if="newMachine.imageUrl" class="preview">
            <p>Image Preview:</p>
            <img :src="newMachine.imageUrl" alt="Preview" @error="onPreviewError" />
          </div>

          <div class="modal-actions">
            <button type="submit" class="save-btn" :disabled="uploading">
              {{ uploading ? "Saving..." : "Add Machine" }}
            </button>
            <button type="button" class="cancel-btn" @click="closeModal">Cancel</button>
          </div>
        </form>
      </div>
    </div>

    <!-- ===== EDIT MACHINE MODAL ===== -->
    <div v-if="showEditModal" class="modal-overlay" @click.self="closeEditModal">
      <div class="modal">
        <h2>Edit Videoke Machine</h2>
        <form @submit.prevent="updateMachine" class="machine-form">
          <div class="form-group">
            <label>Machine Name *</label>
            <input v-model="editMachineData.name" required />
          </div>

          <div class="form-group">
            <label>Description *</label>
            <textarea v-model="editMachineData.description" rows="3" required></textarea>
          </div>

          <div class="form-row">
            <div class="form-group">
              <label>Price per day (₱) *</label>
              <input type="number" v-model="editMachineData.price" required />
            </div>
            <div class="form-group">
              <label>Status *</label>
              <select v-model="editMachineData.status" required>
                <option value="available">Available</option>
                <option value="reserved">Reserved</option>
                <option value="rented">Rented</option>
                <option value="unavailable">Unavailable</option>
              </select>
            </div>
          </div>

          <div class="form-group">
            <label>Machine Type *</label>
            <select v-model="editMachineData.type" required>
              <option value="basic">Basic</option>
              <option value="premium">Premium</option>
              <option value="deluxe">Deluxe</option>
              <option value="ultimate">Ultimate</option>
            </select>
          </div>

          <!-- FEATURES SECTION -->
          <div class="form-group">
            <label>Features (Max 5)</label>
            <div class="features-inputs">
              <div 
                v-for="(feature, index) in editMachineData.features" 
                :key="index" 
                class="feature-input-row"
              >
                <input 
                  v-model="editMachineData.features[index]" 
                  :placeholder="`Feature ${index + 1}`"
                  maxlength="30"
                />
                <button 
                  type="button" 
                  class="remove-feature-btn" 
                  @click="removeEditFeature(index)"
                  :disabled="editMachineData.features.length <= 1"
                >
                  ✕
                </button>
              </div>
            </div>
            <button 
              type="button" 
              class="add-feature-btn" 
              @click="addEditFeature"
              :disabled="editMachineData.features.length >= 5"
            >
              + Add Feature
            </button>
            <small>Add key features that will be displayed on the machine card</small>
          </div>

          <div class="form-group">
            <label>Image URL</label>
            <input v-model="editMachineData.image" type="url" />
            <small>Leave empty for default image</small>
          </div>

          <div v-if="editMachineData.image" class="preview">
            <p>Image Preview:</p>
            <img :src="editMachineData.image" alt="Preview" @error="onPreviewError" />
          </div>

          <div class="modal-actions">
            <button type="submit" class="save-btn" :disabled="uploading">
              {{ uploading ? "Updating..." : "Update Machine" }}
            </button>
            <button type="button" class="cancel-btn" @click="closeEditModal">Cancel</button>
          </div>
        </form>
      </div>
    </div>

    <!-- ===== FOOTER ===== -->
    <footer class="footer">
      <div class="footer-content">
        <p>© 2025 KareBook. All rights reserved.</p>
      </div>
    </footer>
  </div>
</template>

<script>
import VueCal from "vue-cal";
import "vue-cal/dist/vuecal.css";
import { db } from "@/firebase/config";
import {
  collection,
  addDoc,
  getDocs,
  query,
  where,
  updateDoc,
  doc,
  deleteDoc,
  orderBy,
  getDoc,
  onSnapshot,
} from "firebase/firestore";
import { getAuth, onAuthStateChanged } from "firebase/auth";

export default {
  name: "OwnerVideoke",
  components: { VueCal },
  data() {
    return {
      showAddModal: false,
      showEditModal: false,
      uploading: false,
      showCalendar: false,
      shopStatus: "pending",
      currentUID: null,
      ownerName: "",
      shopName: "",
      ownerFirstName: "",
      ownerLastName: "",
      machines: [],
      calendarEvents: [],
      loading: true,
      loadError: null,
      showNotification: false,
      notificationMessage: "",
      notificationType: "success",
      notificationIcon: "",
      showIndexAlert: false,
      indexCreationUrl: "",
      indexCreating: false,
      newMachine: {
        name: "",
        description: "",
        price: "",
        status: "available",
        type: "basic",
        imageUrl: "",
        features: ["50,000 Songs", "Dual Wireless Mics", "Echo Effect", "LED Display"]
      },
      editMachineData: {
        features: []
      },
      machineFeedbacks: [],
      machineCounter: 1
    };
  },

  methods: {
    // 🔥 NOTIFICATION SYSTEM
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

    toggleCalendar() {
      this.showCalendar = !this.showCalendar;
    },

    logout() {
      localStorage.removeItem("isLoggedIn");
      localStorage.removeItem("userRole");
      window.location.href = "/";
    },

    openAddModal() {
      if (this.shopStatus !== "approved") {
        this.showNotificationMessage("Your shop is still pending approval. You can add machines once approved.", "error");
        return;
      }
      this.showAddModal = true;
    },

    closeModal() {
      this.showAddModal = false;
      this.newMachine = {
        name: "",
        description: "",
        price: "",
        status: "available",
        type: "basic",
        imageUrl: "",
        features: ["50,000 Songs", "Dual Wireless Mics", "Echo Effect", "LED Display"]
      };
    },

    openEditModal(machine) {
      this.editMachineData = { 
        ...machine,
        features: machine.features || ["50,000 Songs", "Dual Wireless Mics", "Echo Effect", "LED Display"]
      };
      this.showEditModal = true;
    },

    closeEditModal() {
      this.showEditModal = false;
      this.editMachineData = {
        features: []
      };
    },

    // Feature Management
    addFeature() {
      if (this.newMachine.features.length < 5) {
        this.newMachine.features.push("");
      }
    },

    removeFeature(index) {
      if (this.newMachine.features.length > 1) {
        this.newMachine.features.splice(index, 1);
      }
    },

    addEditFeature() {
      if (this.editMachineData.features.length < 5) {
        this.editMachineData.features.push("");
      }
    },

    removeEditFeature(index) {
      if (this.editMachineData.features.length > 1) {
        this.editMachineData.features.splice(index, 1);
      }
    },

    onImageError(e) {
      e.target.src = "/images/default.png";
    },

    onPreviewError(e) {
      e.target.style.display = 'none';
      e.target.nextElementSibling?.remove();
    },

    // 🔥 GENERATE MACHINE ID
    generateMachineID() {
      const existingIDs = this.machines.map(machine => {
        if (machine.machineID) {
          const match = machine.machineID.match(/VM-(\d+)/);
          return match ? parseInt(match[1]) : 0;
        }
        return 0;
      }).filter(id => id > 0);
      
      const maxID = existingIDs.length > 0 ? Math.max(...existingIDs) : 0;
      const newID = maxID + 1;
      return `VM-${newID.toString().padStart(3, '0')}`;
    },

    // 🔥 CREATE INDEX - OPEN FIREBASE CONSOLE
    createIndex() {
      if (this.indexCreationUrl) {
        window.open(this.indexCreationUrl, '_blank');
        this.indexCreating = true;
        this.showNotificationMessage("Opening Firebase Console... Please create the index and wait a few minutes for it to build.", 'info');
        
        // Check again after 30 seconds
        setTimeout(() => {
          this.indexCreating = false;
          this.loadMachines();
        }, 30000);
      }
    },

    // 🔥 SIMPLE QUERY WITHOUT SORTING (TEMPORARY FIX)
    async loadMachinesSimple() {
      try {
        console.log("🟡 Loading machines without sorting...");
        this.loading = true;
        this.loadError = null;
        this.showIndexAlert = false;
        
        if (!this.currentUID) {
          throw new Error("No user ID found. Please log in again.");
        }

        // SIMPLE QUERY - NO ORDERBY to avoid index requirement
        const machinesQuery = query(
          collection(db, "videokeMachines"), 
          where("ownerUID", "==", this.currentUID)
        );

        const snapshot = await getDocs(machinesQuery);
        console.log("📦 Simple query successful. Documents found:", snapshot.size);
        
        const loadedMachines = [];
        
        snapshot.forEach((doc) => {
          const data = doc.data();
          loadedMachines.push({ 
            id: doc.id, 
            ...data,
            features: data.features || ["50,000 Songs", "Dual Wireless Mics", "Echo Effect", "LED Display"],
            averageRating: data.averageRating || 0,
            totalReviews: data.totalReviews || 0,
            machineID: data.machineID || `VM-${doc.id.substring(0, 4).toUpperCase()}`
          });
        });

        // Manual sorting by createdAt
        loadedMachines.sort((a, b) => {
          const dateA = a.createdAt?.toDate?.() || new Date(0);
          const dateB = b.createdAt?.toDate?.() || new Date(0);
          return dateB - dateA;
        });

        console.log("🎉 Successfully loaded machines:", loadedMachines.length);
        this.machines = loadedMachines;
        
        // Update machine counter
        if (this.machines.length > 0) {
          const maxID = Math.max(...this.machines.map(m => {
            if (m.machineID) {
              const match = m.machineID.match(/VM-(\d+)/);
              return match ? parseInt(match[1]) : 0;
            }
            return 0;
          }));
          this.machineCounter = maxID + 1;
        }
        
        await this.loadMachineFeedbacks();
        await this.loadBookings();
        
        this.showNotificationMessage(`✅ Loaded ${this.machines.length} machines successfully (without sorting)`, 'success');
        
      } catch (error) {
        console.error("❌ Error loading machines:", error);
        this.loadError = error.message;
        this.showNotificationMessage(`Error loading machines: ${error.message}`, 'error');
      } finally {
        this.loading = false;
      }
    },

    // 🔥 MAIN MACHINE LOADING WITH INDEX HANDLING
    async loadMachines() {
      try {
        console.log("🟡 Starting to load machines with sorting...");
        this.loading = true;
        this.loadError = null;
        this.showIndexAlert = false;
        
        if (!this.currentUID) {
          throw new Error("No user ID found. Please log in again.");
        }

        // TRY THE ORIGINAL QUERY WITH ORDERBY
        const machinesQuery = query(
          collection(db, "videokeMachines"), 
          where("ownerUID", "==", this.currentUID),
          orderBy("createdAt", "desc")
        );

        const snapshot = await getDocs(machinesQuery);
        console.log("📦 Query with sorting successful. Documents found:", snapshot.size);
        
        const loadedMachines = [];
        
        snapshot.forEach((doc) => {
          const data = doc.data();
          loadedMachines.push({ 
            id: doc.id, 
            ...data,
            features: data.features || ["50,000 Songs", "Dual Wireless Mics", "Echo Effect", "LED Display"],
            averageRating: data.averageRating || 0,
            totalReviews: data.totalReviews || 0,
            machineID: data.machineID || `VM-${doc.id.substring(0, 4).toUpperCase()}`
          });
        });

        console.log("🎉 Successfully loaded machines with sorting:", loadedMachines.length);
        this.machines = loadedMachines;
        
        // Update machine counter
        if (this.machines.length > 0) {
          const maxID = Math.max(...this.machines.map(m => {
            if (m.machineID) {
              const match = m.machineID.match(/VM-(\d+)/);
              return match ? parseInt(match[1]) : 0;
            }
            return 0;
          }));
          this.machineCounter = maxID + 1;
        }
        
        await this.loadMachineFeedbacks();
        await this.loadBookings();
        
        this.showNotificationMessage(`✅ Loaded ${this.machines.length} machines successfully`, 'success');
        
      } catch (error) {
        console.error("❌ Error with sorted query:", error);
        
        // Check if it's an index error
        if (error.message.includes('index') || error.code === 'failed-precondition') {
          this.indexCreationUrl = "https://console.firebase.google.com/v1/r/project/karebook-beda2/firestore/indexes?create_composite=ClZwcm9qZWN0cy9rYXJlYm9vay1iZWRhMi9kYXRhYmFzZXMvKGRlZmF1bHQpL2NvbGxlY3Rpb25Hcm91cHMvdmlkZW9rZU1hY2hpbmVzL2luZGV4ZXMvXxABGgwKCG93bmVyVUlEEAEaDQoJY3JlYXRlZEF0EAIaDAoIX19uYW1lX18QAg";
          this.showIndexAlert = true;
          this.loadError = "Database index required for sorting. Click 'Load Without Sorting' for now, or create the index for better performance.";
          this.showNotificationMessage("Index required. Using simple query instead.", 'info');
          
          // Fallback to simple query
          await this.loadMachinesSimple();
        } else {
          this.loadError = error.message;
          this.showNotificationMessage(`Error loading machines: ${error.message}`, 'error');
        }
      } finally {
        this.loading = false;
      }
    },

    // 🔥 LOAD MACHINE FEEDBACKS
    async loadMachineFeedbacks() {
      try {
        if (!this.currentUID || this.machines.length === 0) return;

        const feedbacksQuery = query(
          collection(db, "feedbacks"),
          where("ownerUID", "==", this.currentUID)
        );

        const feedbacksSnapshot = await getDocs(feedbacksQuery);
        const allFeedbacks = feedbacksSnapshot.docs.map(doc => ({
          id: doc.id,
          ...doc.data()
        }));

        // Update machines with rating data
        this.machines = this.machines.map(machine => {
          const machineFeedbacks = allFeedbacks.filter(
            feedback => feedback.machineID === machine.id || 
                       feedback.machineName === machine.name
          );

          const totalRating = machineFeedbacks.reduce((sum, feedback) => sum + (feedback.rating || 0), 0);
          const averageRating = machineFeedbacks.length > 0 ? totalRating / machineFeedbacks.length : 0;

          return {
            ...machine,
            averageRating: averageRating,
            totalReviews: machineFeedbacks.length
          };
        });

      } catch (error) {
        console.error("❌ Error loading machine feedbacks:", error);
      }
    },

    // 🔥 ADD MACHINE
    async addMachine() {
      try {
        this.uploading = true;
        
        const filteredFeatures = this.newMachine.features.filter(feature => feature.trim() !== "");
        const machineID = this.generateMachineID();
        
        // Use the proper owner name format (firstName + lastName)
        const fullOwnerName = `${this.ownerFirstName} ${this.ownerLastName}`.trim();
        
        const machineData = {
          name: this.newMachine.name.trim(),
          description: this.newMachine.description.trim(),
          price: parseFloat(this.newMachine.price),
          status: this.newMachine.status,
          type: this.newMachine.type,
          image: this.newMachine.imageUrl.trim() || "/images/default.png",
          ownerUID: this.currentUID,
          ownerName: fullOwnerName, // Now uses firstName + lastName
          shopName: this.shopName, // Uses businessName from Firebase
          features: filteredFeatures.length > 0 ? filteredFeatures : ["50,000 Songs", "Dual Wireless Mics", "Echo Effect", "LED Display"],
          machineID: machineID,
          createdAt: new Date(),
          averageRating: 0,
          totalReviews: 0
        };
        
        await addDoc(collection(db, "videokeMachines"), machineData);
        await this.loadMachinesSimple(); // Use simple query after add to avoid index issues
        
        this.showNotificationMessage(`✅ Machine added successfully! Machine ID: ${machineID}`, 'success');
        this.closeModal();
      } catch (err) {
        console.error("❌ Error adding machine:", err);
        this.showNotificationMessage("Failed to add machine. Please try again.", 'error');
      } finally {
        this.uploading = false;
      }
    },

    async updateMachine() {
      try {
        this.uploading = true;
        
        const filteredFeatures = this.editMachineData.features.filter(feature => feature.trim() !== "");
        
        const docRef = doc(db, "videokeMachines", this.editMachineData.id);
        await updateDoc(docRef, {
          name: this.editMachineData.name.trim(),
          description: this.editMachineData.description.trim(),
          price: parseFloat(this.editMachineData.price),
          status: this.editMachineData.status,
          type: this.editMachineData.type,
          image: this.editMachineData.image.trim() || "/images/default.png",
          features: filteredFeatures.length > 0 ? filteredFeatures : ["50,000 Songs", "Dual Wireless Mics", "Echo Effect", "LED Display"],
        });
        
        await this.loadMachinesSimple(); // Use simple query after update
        this.showNotificationMessage("✅ Machine updated successfully!", 'success');
        this.closeEditModal();
      } catch (err) {
        console.error("❌ Error updating machine:", err);
        this.showNotificationMessage("Failed to update machine. Please try again.", 'error');
      } finally {
        this.uploading = false;
      }
    },

    async deleteMachine(id) {
      if (!confirm("Are you sure you want to delete this machine?")) return;
      try {
        await deleteDoc(doc(db, "videokeMachines", id));
        this.machines = this.machines.filter((m) => m.id !== id);
        this.showNotificationMessage("🗑️ Machine deleted successfully!", 'success');
      } catch (err) {
        console.error("❌ Error deleting machine:", err);
        this.showNotificationMessage("Failed to delete machine. Please try again.", 'error');
      }
    },

    // 🔥 FIXED: IMPROVED CALENDAR - CANCELLED BOOKINGS ARE AUTOMATICALLY REMOVED
    async loadBookings() {
      try {
        console.log("📅 Loading bookings for calendar...");
        
        const bookingsQuery = query(
          collection(db, "bookings"),
          where("ownerUID", "==", this.currentUID)
        );
        
        const snapshot = await getDocs(bookingsQuery);
        const today = new Date();
        today.setHours(0, 0, 0, 0); // Reset time to start of day
        this.calendarEvents = [];

        console.log("📊 Total bookings found:", snapshot.size);

        for (const docSnap of snapshot.docs) {
          const booking = docSnap.data();
          const bookingId = docSnap.id;
          
          // 🔥 CRITICAL FIX: ENHANCED CANCELLATION FILTERING
          const isCancelled = 
            booking.status?.toLowerCase() === 'cancelled' || 
            booking.isCancelled === true ||
            booking.status?.toLowerCase().includes('cancel') ||
            booking.paymentStatus?.toLowerCase() === 'cancelled' ||
            booking.bookingStatus?.toLowerCase() === 'cancelled';

          if (isCancelled) {
            console.log("❌ Skipping cancelled booking:", booking.machineName, "Status:", booking.status);
            continue; // COMPLETELY SKIP - DON'T ADD TO CALENDAR
          }
          
          // Also skip completed bookings that are in the past
          if (booking.status === 'completed' || booking.paymentStatus === 'completed') {
            console.log("✅ Skipping completed booking:", booking.machineName);
            continue;
          }

          // Skip rejected or failed bookings
          if (booking.status === 'rejected' || booking.paymentStatus === 'failed') {
            console.log("🚫 Skipping rejected/failed booking:", booking.machineName);
            continue;
          }
          
          if (!booking.startDate) {
            console.log("⏭️ Skipping booking without start date:", bookingId);
            continue;
          }

          // 🔥 PROPER DATE PARSING - NO EXTRA DAYS
          let startDate, endDate;
          
          try {
            // Handle both string and timestamp formats
            startDate = booking.startDate?.toDate?.() || new Date(booking.startDate);
            endDate = booking.endDate?.toDate?.() || new Date(booking.endDate) || startDate;
            
            // Reset times to start of day for accurate comparison
            startDate.setHours(0, 0, 0, 0);
            endDate.setHours(0, 0, 0, 0);
            
            // Validate dates
            if (isNaN(startDate.getTime()) || isNaN(endDate.getTime())) {
              console.error("❌ Invalid dates for booking:", bookingId);
              continue;
            }
            
            console.log(`📅 Booking: ${booking.machineName} | ${startDate.toDateString()} - ${endDate.toDateString()} | Status: ${booking.status}`);
            
          } catch (dateError) {
            console.error("❌ Error parsing dates:", bookingId, dateError);
            continue;
          }

          // 🔥 CHECK IF BOOKING IS IN THE PAST (including today if end date is today)
          if (today > endDate) {
            console.log("⏰ Skipping past booking:", booking.machineName, "End date:", endDate.toDateString());
            continue;
          }

          // DETERMINE BOOKING STATUS FOR CALENDAR DISPLAY
          let status = "available";
          let colorClass = "available";

          // Check payment and approval status
          const isPaid = booking.isPaid === true || booking.paymentStatus === 'paid' || booking.paymentStatus === 'completed';
          const isApproved = booking.approvedAt || booking.status === 'approved' || booking.status === 'confirmed';

          if (isApproved && isPaid) {
            if (today >= startDate && today <= endDate) {
              status = "rented";
              colorClass = "rented";
            } else if (today < startDate) {
              status = "reserved";
              colorClass = "reserved";
            }
          } else if (isApproved && !isPaid) {
            status = "reserved";
            colorClass = "reserved";
          } else {
            // Pending approval - show as tentative
            status = "pending";
            colorClass = "unavailable";
          }

          // UPDATE MACHINE STATUS (only for active bookings)
          if (booking.machineID && status !== 'pending') {
            try {
              const machineRef = doc(db, "videokeMachines", booking.machineID);
              await updateDoc(machineRef, { status: status });
              console.log(`🔄 Updated machine ${booking.machineID} status to: ${status}`);
            } catch (err) {
              console.warn("⚠️ Machine status update failed:", err);
            }
          }

          // 🔥 CREATE CALENDAR EVENT WITH EXACT DATE RANGE
          const event = {
            start: startDate,
            end: endDate, // 🔥 NO EXTRA DAY ADDED
            title: `${booking.machineName || 'Machine'} - ${booking.fullName || 'Customer'}`,
            class: colorClass,
            bookingId: bookingId,
            content: `
              <div class="vuecal__event-content">
                <strong>${booking.machineName || 'Machine'}</strong><br>
                <small>Customer: ${booking.fullName || 'N/A'}</small><br>
                <small>Status: ${status.toUpperCase()}</small><br>
                <small>${startDate.toLocaleDateString()} - ${endDate.toLocaleDateString()}</small>
                <small>Payment: ${isPaid ? 'Paid' : 'Pending'}</small>
              </div>
            `
          };

          this.calendarEvents.push(event);
          console.log(`✅ Added event: ${booking.machineName} | ${startDate.toDateString()} - ${endDate.toDateString()} | Calendar Status: ${status}`);
        }

        console.log("🎉 Calendar events loaded:", this.calendarEvents.length);
        
        // Debug: Show what bookings were included
        console.log("📋 Final calendar events:", this.calendarEvents.map(e => ({
          title: e.title,
          dates: `${e.start.toDateString()} - ${e.end.toDateString()}`,
          class: e.class
        })));
        
      } catch (error) {
        console.error("❌ Error loading bookings:", error);
      }
    },

    // 🔥 ADD THIS METHOD FOR REAL-TIME UPDATES
    async setupBookingsListener() {
      try {
        const bookingsQuery = query(
          collection(db, "bookings"),
          where("ownerUID", "==", this.currentUID)
        );

        // Real-time listener for booking changes
        onSnapshot(bookingsQuery, (snapshot) => {
          console.log("🔄 Real-time booking update detected!");
          this.loadBookings(); // Reload calendar when bookings change
        });
      } catch (error) {
        console.error("Error setting up bookings listener:", error);
      }
    }
  },

  async mounted() {
    const auth = getAuth();
    onAuthStateChanged(auth, async (user) => {
      if (user) {
        this.currentUID = user.uid;
        console.log("👤 User authenticated:", this.currentUID);
        
        try {
          // Try to fetch owner data directly from Firestore first
          const ownerDoc = await getDoc(doc(db, "users", this.currentUID));
          if (ownerDoc.exists()) {
            const ownerData = ownerDoc.data();
            console.log("📋 Owner data from Firestore:", ownerData);
            
            this.shopStatus = ownerData.status || "pending";
            this.shopName = ownerData.businessName || ownerData.shopName || "My Shop";
            this.ownerFirstName = ownerData.firstName || "";
            this.ownerLastName = ownerData.lastName || "";
            this.ownerName = `${this.ownerFirstName} ${this.ownerLastName}`.trim();
            
            // Save to localStorage for future use
            localStorage.setItem("ownerData", JSON.stringify(ownerData));
          } else {
            // Fallback to localStorage if Firestore document doesn't exist
            const ownerData = JSON.parse(localStorage.getItem("ownerData"));
            if (ownerData) {
              console.log("📋 Owner data from localStorage:", ownerData);
              this.shopStatus = ownerData.shopStatus || ownerData.status || "pending";
              this.shopName = ownerData.businessName || ownerData.shopName || "My Shop";
              this.ownerFirstName = ownerData.firstName || "";
              this.ownerLastName = ownerData.lastName || "";
              this.ownerName = `${this.ownerFirstName} ${this.ownerLastName}`.trim();
            } else {
              // Final fallback - use empty values
              console.warn("⚠️ No owner data found in Firestore or localStorage");
              this.shopName = "My Shop";
              this.ownerName = "";
            }
          }
        } catch (error) {
          console.error("❌ Error fetching owner data:", error);
          // Fallback to localStorage on error
          const ownerData = JSON.parse(localStorage.getItem("ownerData"));
          if (ownerData) {
            this.shopStatus = ownerData.shopStatus || "pending";
            this.shopName = ownerData.businessName || ownerData.shopName || "My Shop";
            this.ownerFirstName = ownerData.firstName || "";
            this.ownerLastName = ownerData.lastName || "";
            this.ownerName = `${this.ownerFirstName} ${this.ownerLastName}`.trim();
          }
        }

        console.log("🏪 Final shop name:", this.shopName);
        console.log("👤 Final owner name:", this.ownerName);
        
        await this.loadMachines();
        await this.setupBookingsListener(); // 🔥 ADD THIS LINE
        
      } else {
        console.log("❌ No user found, redirecting to login");
        window.location.href = "/login";
      }
    });
  }
};
</script>

<style scoped>
/* ===== GLOBAL ===== */
.owner-videoke {
  background: linear-gradient(135deg, #f8fafc 0%, #e2e8f0 100%);
  min-height: 100vh;
  font-family: "Inter", sans-serif;
  color: #1e293b;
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

/* ===== MAIN CONTENT ===== */
.main {
  flex: 1;
  max-width: 1800px;
  margin: 120px auto 80px;
  padding: 0 2rem;
  width: 100%;
}

.top-section {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2rem;
}

.top-section h1 {
  font-size: 2rem;
  font-weight: 800;
  color: #624d8f;
  margin-bottom: 0.5rem;
  font-family: "Montserrat", sans-serif;
}

.top-section p {
  font-size: 1.1rem;
  color: #8f6ca3;
  font-weight: 500;
}

.top-buttons {
  display: flex;
  gap: 1rem;
  align-items: center;
}

.calendar-toggle-btn {
  background: #8f6ca3;
  color: #fff;
  border: none;
  padding: 10px 16px;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: 0.3s;
}
.calendar-toggle-btn:hover {
  background: #7d5ba1;
}

.add-btn {
  background: #624d8f;
  color: #fff;
  border: none;
  padding: 10px 18px;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: 0.3s;
}
.add-btn:hover:not(:disabled) {
  background: #7d5ba1;
  transform: translateY(-1px);
}
.add-btn:disabled {
  background: #9ca3af;
  cursor: not-allowed;
  opacity: 0.7;
}

/* ===== CARD GRID ===== */
.videoke-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: 25px;
}

.videoke-card {
  background: rgba(255, 255, 255, 0.9);
  backdrop-filter: blur(10px);
  border-radius: 16px;
  overflow: hidden;
  box-shadow: 0 8px 25px rgba(98, 77, 143, 0.1);
  transition: all 0.3s ease;
  border: 1px solid rgba(255, 255, 255, 0.5);
}
.videoke-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 12px 35px rgba(98, 77, 143, 0.15);
}

.machine-img {
  width: 100%;
  height: 200px;
  object-fit: cover;
}

.card-body {
  padding: 1.5rem;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 1rem;
}

.machine-title-section {
  flex: 1;
  margin-right: 10px;
}

.card-header h3 {
  font-size: 1.3rem;
  font-weight: 700;
  color: #624d8f;
  margin: 0 0 4px 0;
}

.machine-id {
  font-size: 0.75rem;
  color: #8f6ca3;
  font-weight: 600;
  background: rgba(98, 77, 143, 0.1);
  padding: 2px 8px;
  border-radius: 6px;
}

.status {
  padding: 6px 12px;
  border-radius: 20px;
  font-size: 0.75rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  color: #fff;
}
.status.available {
  background: #10b981;
}
.status.rented {
  background: #ef4444;
}
.status.reserved {
  background: #f59e0b;
}
.status.unavailable {
  background: #6b7280;
}

.desc {
  color: #6b7280;
  margin-bottom: 1rem;
  line-height: 1.5;
  font-size: 0.9rem;
}

/* RATING SECTION */
.rating-branch {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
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

.branch, .owner {
  color: #374151;
  font-weight: 500;
  font-size: 0.85rem;
}

.owner {
  color: #624d8f;
}

/* HORIZONTAL FEATURES STYLES */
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

.price-section {
  background: rgba(98, 77, 143, 0.05);
  padding: 12px;
  border-radius: 8px;
  margin-bottom: 1rem;
  border: 1px solid rgba(98, 77, 143, 0.1);
}
.price-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-weight: 600;
}
.price {
  color: #059669;
  font-size: 1.2rem;
  font-weight: 700;
}

.card-actions {
  display: flex;
  gap: 10px;
  margin-top: 12px;
}
.edit-btn,
.delete-btn {
  border: none;
  padding: 8px 16px;
  border-radius: 8px;
  cursor: pointer;
  font-weight: 600;
  flex: 1;
  transition: all 0.3s ease;
  font-size: 0.85rem;
}
.edit-btn {
  background: #3b82f6;
  color: white;
}
.edit-btn:hover {
  background: #2563eb;
  transform: translateY(-1px);
}
.delete-btn {
  background: #ef4444;
  color: white;
}
.delete-btn:hover {
  background: #dc2626;
  transform: translateY(-1px);
}

/* ===== MODAL ===== */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.6);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 2000;
  backdrop-filter: blur(4px);
}
.modal {
  background: #fff;
  padding: 2rem;
  border-radius: 16px;
  width: 500px;
  max-height: 90vh;
  overflow-y: auto;
  box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.5);
}
.modal h2 {
  margin-bottom: 1.5rem;
  color: #624d8f;
  font-size: 1.5rem;
  font-weight: 700;
  text-align: center;
  font-family: "Montserrat", sans-serif;
}

.machine-form {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.form-group label {
  font-weight: 600;
  color: #624d8f;
  font-size: 0.9rem;
}

.form-group input,
.form-group textarea,
.form-group select {
  padding: 0.75rem;
  border: 2px solid rgba(98, 77, 143, 0.2);
  border-radius: 8px;
  font-size: 0.95rem;
  transition: all 0.3s ease;
  background: rgba(255, 255, 255, 0.9);
}

.form-group input:focus,
.form-group textarea:focus,
.form-group select:focus {
  outline: none;
  border-color: #624d8f;
  box-shadow: 0 0 0 3px rgba(98, 77, 143, 0.1);
  background: white;
}

.form-group small {
  color: #8f6ca3;
  font-size: 0.8rem;
  margin-top: 0.25rem;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
}

/* FEATURES INPUT STYLES */
.features-inputs {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.feature-input-row {
  display: flex;
  gap: 0.5rem;
  align-items: center;
}

.feature-input-row input {
  flex: 1;
  padding: 0.6rem;
  border: 2px solid rgba(98, 77, 143, 0.2);
  border-radius: 6px;
  font-size: 0.9rem;
  background: rgba(255, 255, 255, 0.9);
}

.remove-feature-btn {
  background: #ef4444;
  color: white;
  border: none;
  width: 32px;
  height: 32px;
  border-radius: 6px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.8rem;
  transition: 0.3s;
}

.remove-feature-btn:hover:not(:disabled) {
  background: #dc2626;
  transform: translateY(-1px);
}

.remove-feature-btn:disabled {
  background: #9ca3af;
  cursor: not-allowed;
}

.add-feature-btn {
  background: #10b981;
  color: white;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 6px;
  cursor: pointer;
  font-size: 0.9rem;
  font-weight: 500;
  transition: 0.3s;
  align-self: flex-start;
}

.add-feature-btn:hover:not(:disabled) {
  background: #059669;
  transform: translateY(-1px);
}

.add-feature-btn:disabled {
  background: #9ca3af;
  cursor: not-allowed;
}

.preview {
  margin-top: 0.5rem;
}
.preview p {
  font-size: 0.9rem;
  color: #8f6ca3;
  margin-bottom: 0.5rem;
}
.preview img {
  width: 100%;
  max-height: 200px;
  object-fit: cover;
  border-radius: 8px;
  border: 1px solid rgba(98, 77, 143, 0.2);
}

.modal-actions {
  display: flex;
  gap: 12px;
  margin-top: 1rem;
}
.save-btn {
  background: #624d8f;
  color: #fff;
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  flex: 1;
  transition: all 0.3s ease;
}
.save-btn:hover:not(:disabled) {
  background: #7d5ba1;
  transform: translateY(-1px);
}
.save-btn:disabled {
  background: #9ca3af;
  cursor: not-allowed;
}
.cancel-btn {
  background: #8f6ca3;
  color: #fff;
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  flex: 1;
  transition: all 0.3s ease;
}
.cancel-btn:hover {
  background: #7d5ba1;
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

.empty-text {
  text-align: center;
  color: #8f6ca3;
  font-size: 1.1rem;
  margin-top: 3rem;
  grid-column: 1 / -1;
}

/* Calendar event colors */
.vuecal__event.available {
  background: #10b981;
  color: white;
}
.vuecal__event.reserved {
  background: #f59e0b;
  color: black;
}
.vuecal__event.rented {
  background: #ef4444;
  color: white;
}
.vuecal__event.unavailable {
  background: #6b7280;
  color: white;
}

/* Organized calendar events */
.vuecal__event.event-grouped {
  margin: 1px 0;
  font-size: 0.8rem;
}

.calendar-section {
  margin-top: 50px;
  background: rgba(255, 255, 255, 0.9);
  backdrop-filter: blur(10px);
  padding: 2rem;
  border-radius: 16px;
  box-shadow: 0 8px 25px rgba(98, 77, 143, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.5);
}
</style>