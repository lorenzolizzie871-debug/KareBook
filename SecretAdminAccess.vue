<template>
  <div class="secret-admin-page">
    <div class="secret-card">
      <h1>🔒 Administrative Access</h1>
      <p>Enter secret key to continue</p>
      
      <input 
        type="password" 
        v-model="secretKey" 
        placeholder="Enter secret key"
        @keyup.enter="checkSecretKey"
      />
      <button @click="checkSecretKey">Access Admin Login</button>
      
      <div v-if="error" class="error">{{ error }}</div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      secretKey: '',
      error: ''
    }
  },
  methods: {
    checkSecretKey() {
      const validKeys = ['KareBook2025!', 'AdminAccess123', 'VictoriaMindoro'];
      
      if (validKeys.includes(this.secretKey)) {
        window.location.href = '/admin-login';
      } else {
        this.error = 'Invalid secret key';
      }
    }
  }
}
</script>