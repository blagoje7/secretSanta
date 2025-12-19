<template>
  <div class="container">
    <h1>🎅 Secret Santa 🎄</h1>
    <p class="subtitle">Enter your name to discover who you got!</p>
    
    <div class="participants">
      <h3>Participants:</h3>
      <ul>
        <li v-for="name in participants" :key="name">{{ name }}</li>
      </ul>
    </div>

    <div class="input-group">
      <label for="name">Your Name:</label>
      <input 
        id="name"
        v-model="inputName" 
        type="text" 
        placeholder="Enter your name..."
        @keyup.enter="revealSecretSanta"
      />
    </div>

    <button @click="revealSecretSanta" :disabled="!inputName.trim()">
      Reveal My Secret Santa 🎁
    </button>

    <div v-if="error" class="error">
      {{ error }}
    </div>

    <div v-if="assignment" class="result">
      <h2>You got:</h2>
      <p>{{ assignment }} 🎉</p>
    </div>
  </div>
</template>

<script>
import { ref } from 'vue'
import CryptoJS from 'crypto-js'

export default {
  name: 'App',
  setup() {
    const participants = ['Marko', 'Mirka', 'Blagoje', 'Tamara', 'Ivan']
    
    // Pre-generated encrypted assignments
    // Each person's assignment is encrypted with their name as the key
    const encryptedAssignments = {
      'Marko': 'U2FsdGVkX19IiAkrDGKF0ORLo2iOKKP2afjgqE+4nrU=',
      'Mirka': 'U2FsdGVkX1+YXEK69x3SxgjJIi+y3XMrCZQwpnbtjQo=',
      'Blagoje': 'U2FsdGVkX1/Qz5RSIXR3eYJif76C7aMQ2As4koaCAOo=',
      'Tamara': 'U2FsdGVkX1/cn0HNr8YDIDR03ywsjvOdvjgf5prQdcA=',
      'Ivan': 'U2FsdGVkX18t8FFP1t/w4BlRrThssErEgmeg/OIpoSU='
    }

    const inputName = ref('')
    const assignment = ref('')
    const error = ref('')

    const revealSecretSanta = () => {
      assignment.value = ''
      error.value = ''
      
      const name = inputName.value.trim()
      
      // Check if name exists in participants (case-insensitive)
      const foundName = participants.find(p => p.toLowerCase() === name.toLowerCase())
      
      if (!foundName) {
        error.value = `Name "${name}" not found. Please enter one of the participant names.`
        return
      }

      try {
        // Decrypt the assignment using the person's name as the key
        const encrypted = encryptedAssignments[foundName]
        const decrypted = CryptoJS.AES.decrypt(encrypted, foundName).toString(CryptoJS.enc.Utf8)
        
        if (decrypted) {
          assignment.value = decrypted
        } else {
          error.value = 'Decryption failed. Please check your name.'
        }
      } catch (e) {
        error.value = 'An error occurred. Please try again.'
      }
    }

    return {
      participants,
      inputName,
      assignment,
      error,
      revealSecretSanta
    }
  }
}
</script>
