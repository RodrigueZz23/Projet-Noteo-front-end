<template>
  <div class="admin-container">
    <!-- SVG pour les icônes -->
    <svg xmlns="http://www.w3.org/2000/svg" class="d-none">
      <symbol id="user-plus" viewBox="0 0 24 24">
        <path d="M19 21V19C19 17.9391 18.5786 16.9217 17.8284 16.1716C17.0783 15.4214 16.0609 15 15 15H9C7.93913 15 6.92172 15.4214 6.17157 16.1716C5.42143 16.9217 5 17.9391 5 19V21" stroke="currentColor" stroke-width="2"/>
        <path d="M12 11C14.2091 11 16 9.20914 16 7C16 4.79086 14.2091 3 12 3C9.79086 3 8 4.79086 8 7C8 9.20914 9.79086 11 12 11Z" stroke="currentColor" stroke-width="2"/>
        <path d="M17 11H23M20 8V14" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
      </symbol>
      <symbol id="note-plus" viewBox="0 0 24 24">
        <path d="M14 2H6C5.46957 2 4.96086 2.21071 4.58579 2.58579C4.21071 2.96086 4 3.46957 4 4V20C4 20.5304 4.21071 21.0391 4.58579 21.4142C4.96086 21.7893 5.46957 22 6 22H18C18.5304 22 19.0391 21.7893 19.4142 21.4142C19.7893 21.0391 20 20.5304 20 20V8L14 2Z" stroke="currentColor" stroke-width="2"/>
        <path d="M14 2V8H20" stroke="currentColor" stroke-width="2"/>
        <path d="M12 18V12M9 15H15" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
      </symbol>
      <symbol id="trash" viewBox="0 0 24 24">
        <path d="M3 6H5H21" stroke="currentColor" stroke-width="2"/>
        <path d="M19 6V20C19 20.5304 18.7893 21.0391 18.4142 21.4142C18.0391 21.7893 17.5304 22 17 22H7C6.46957 22 5.96086 21.7893 5.58579 21.4142C5.21071 21.0391 5 20.5304 5 20V6M8 6V4C8 3.46957 8.21071 2.96086 8.58579 2.58579C8.96086 2.21071 9.46957 2 10 2H14C14.5304 2 15.0391 2.21071 15.4142 2.58579C15.7893 2.96086 16 3.46957 16 4V6" stroke="currentColor" stroke-width="2"/>
        <path d="M10 11V17M14 11V17" stroke="currentColor" stroke-width="2"/>
      </symbol>
    </svg>

    <!-- Header avec navigation -->
    <header class="admin-header">
      <div class="container">
        <div class="header-content">
          <div class="brand">
            
            <div class="header-text">
              <h1 class="app-title">Tableau de bord Administrateur</h1>
              <p class="page-subtitle">Gestion des étudiants et des notes</p>
            </div>
          </div>
          <div class="admin-info">
            <span class="welcome-text">Connecté en tant qu'<strong>Administrateur</strong></span>
            <button @click="logout" class="logout-btn">
              <svg width="18" height="18" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
                <path d="M9 21H5C4.46957 21 3.96086 20.7893 3.58579 20.4142C3.21071 20.0391 3 19.5304 3 19V5C3 4.46957 3.21071 3.96086 3.58579 3.58579C3.96086 3.21071 4.46957 3 5 3H9" stroke="currentColor" stroke-width="2"/>
                <path d="M16 17L21 12L16 7" stroke="currentColor" stroke-width="2"/>
                <path d="M21 12H9" stroke="currentColor" stroke-width="2"/>
              </svg>
              Déconnexion
            </button>
          </div>
        </div>
      </div>
    </header>

    <div class="container main-content">
      <!-- Section des actions rapides -->
      <div class="quick-actions">
       
        <div class="actions-grid">
          <button class="action-card primary" @click="showRegisterStudent = true">
            <div class="action-icon">
              <svg width="24" height="24">
                <use xlink:href="#user-plus"/>
              </svg>
            </div>
            <div class="action-content">
              <h3>Inscrire un étudiant</h3>
              <p>Ajouter un nouvel étudiant au système</p>
            </div>
            <div class="action-arrow">→</div>
          </button>
          
          <button class="action-card success" @click="showAddNote = true">
            <div class="action-icon">
              <svg width="24" height="24">
                <use xlink:href="#note-plus"/>
              </svg>
            </div>
            <div class="action-content">
              <h3>Ajouter une note</h3>
              <p>Attribuer une note à un étudiant</p>
            </div>
            <div class="action-arrow">→</div>
          </button>
          
          <button class="action-card danger" @click="deleteAllNotes">
            <div class="action-icon">
              <svg width="24" height="24">
                <use xlink:href="#trash"/>
              </svg>
            </div>
            <div class="action-content">
              <h3>Supprimer toutes les notes</h3>
              <p>Effacer toutes les données de notes</p>
            </div>
            <div class="action-arrow">→</div>
          </button>
        </div>
      </div>

      <!-- Statistiques -->
      <div class="stats-grid" v-if="users.length > 0">
        <div class="stat-card">
          <div class="stat-icon students">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
              <path d="M17 21V19C17 17.9391 16.5786 16.9217 15.8284 16.1716C15.0783 15.4214 14.0609 15 13 15H5C3.93913 15 2.92172 15.4214 2.17157 16.1716C1.42143 16.9217 1 17.9391 1 19V21" stroke="currentColor" stroke-width="2"/>
              <path d="M9 11C11.2091 11 13 9.20914 13 7C13 4.79086 11.2091 3 9 3C6.79086 3 5 4.79086 5 7C5 9.20914 6.79086 11 9 11Z" stroke="currentColor" stroke-width="2"/>
              <path d="M23 21V19C22.9993 18.1137 22.7044 17.2528 22.1614 16.5523C21.6184 15.8519 20.8581 15.3516 20 15.13" stroke="currentColor" stroke-width="2"/>
              <path d="M16 3.13C16.8604 3.35031 17.623 3.85071 18.1676 4.55232C18.7122 5.25392 19.0078 6.11683 19.0078 7.005C19.0078 7.89318 18.7122 8.75608 18.1676 9.45769C17.623 10.1593 16.8604 10.6597 16 10.88" stroke="currentColor" stroke-width="2"/>
            </svg>
          </div>
          <div class="stat-content">
            <h3>{{ stats.totalStudents }}</h3>
            <p>Étudiants inscrits</p>
          </div>
        </div>
        <div class="stat-card">
          <div class="stat-icon notes">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
              <path d="M14 2H6C5.46957 2 4.96086 2.21071 4.58579 2.58579C4.21071 2.96086 4 3.46957 4 4V20C4 20.5304 4.21071 21.0391 4.58579 21.4142C4.96086 21.7893 5.46957 22 6 22H18C18.5304 22 19.0391 21.7893 19.4142 21.4142C19.7893 21.0391 20 20.5304 20 20V8L14 2Z" stroke="currentColor" stroke-width="2"/>
              <path d="M14 2V8H20" stroke="currentColor" stroke-width="2"/>
              <path d="M16 13H8" stroke="currentColor" stroke-width="2"/>
              <path d="M16 17H8" stroke="currentColor" stroke-width="2"/>
              <path d="M10 9H9H8" stroke="currentColor" stroke-width="2"/>
            </svg>
          </div>
          <div class="stat-content">
            <h3>{{ stats.totalNotes }}</h3>
            <p>Notes enregistrées</p>
          </div>
        </div>
        <div class="stat-card">
          <div class="stat-icon validated">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
              <path d="M9 12L11 14L15 10" stroke="currentColor" stroke-width="2"/>
              <path d="M21 12C21 16.9706 16.9706 21 12 21C7.02944 21 3 16.9706 3 12C3 7.02944 7.02944 3 12 3C16.9706 3 21 7.02944 21 12Z" stroke="currentColor" stroke-width="2"/>
            </svg>
          </div>
          <div class="stat-content">
            <h3>{{ stats.validatedNotes }}</h3>
            <p>Modules validés</p>
          </div>
        </div>
        <div class="stat-card">
          <div class="stat-icon failed">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
              <path d="M18 6L6 18" stroke="currentColor" stroke-width="2"/>
              <path d="M6 6L18 18" stroke="currentColor" stroke-width="2"/>
            </svg>
          </div>
          <div class="stat-content">
            <h3>{{ stats.failedNotes }}</h3>
            <p>Modules échoués</p>
          </div>
        </div>
      </div>

      <!-- Liste des étudiants avec notes -->
      <div class="users-section" v-if="users.length > 0">
      
        <div class="search-bar">
          <div class="search-input">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
              <path d="M21 21L15 15M17 10C17 13.866 13.866 17 10 17C6.13401 17 3 13.866 3 10C3 6.13401 6.13401 3 10 3C13.866 3 17 6.13401 17 10Z" stroke="#64748b" stroke-width="2"/>
            </svg>
            <input 
              v-model="searchQuery" 
              type="text" 
              placeholder="Rechercher un étudiant..."
              class="search-field"
            >
          </div>
        </div>

        <div class="users-grid">
          <div v-for="user in filteredUsers" :key="user.id" class="user-card">
            <div class="user-header">
              <div class="user-avatar">
                {{ user.name.charAt(0).toUpperCase() }}
              </div>
              <div class="user-info">
                <h3 class="user-name">
  {{ user.name }}
  <span class="niveau-badge">{{ user.niveau }}</span>
</h3>
<p class="user-email">{{ user.email || 'email@example.com' }}</p>

              </div>
              <div class="user-actions">
                <button @click="editUser(user)" class="btn-icon edit">
                  <svg width="16" height="16" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
                    <path d="M11 4H4C3.46957 4 2.96086 4.21071 2.58579 4.58579C2.21071 4.96086 2 5.46957 2 6V20C2 20.5304 2.21071 21.0391 2.58579 21.4142C2.96086 21.7893 3.46957 22 4 22H18C18.5304 22 19.0391 21.7893 19.4142 21.4142C19.7893 21.0391 20 20.5304 20 20V13" stroke="currentColor" stroke-width="2"/>
                    <path d="M18.5 2.5C18.8978 2.10217 19.4374 1.87868 20 1.87868C20.5626 1.87868 21.1022 2.10217 21.5 2.5C21.8978 2.89782 22.1213 3.43739 22.1213 4C22.1213 4.56261 21.8978 5.10217 21.5 5.5L12 15L8 16L9 12L18.5 2.5Z" stroke="currentColor" stroke-width="2"/>
                  </svg>
                </button>
                <button @click="deleteUser(user.id)" class="btn-icon delete">
                  <svg width="16" height="16" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
                    <path d="M3 6H5H21" stroke="currentColor" stroke-width="2"/>
                    <path d="M19 6V20C19 20.5304 18.7893 21.0391 18.4142 21.4142C18.0391 21.7893 17.5304 22 17 22H7C6.46957 22 5.96086 21.7893 5.58579 21.4142C5.21071 21.0391 5 20.5304 5 20V6M8 6V4C8 3.46957 8.21071 2.96086 8.58579 2.58579C8.96086 2.21071 9.46957 2 10 2H14C14.5304 2 15.0391 2.21071 15.4142 2.58579C15.7893 2.96086 16 3.46957 16 4V6" stroke="currentColor" stroke-width="2"/>
                    <path d="M10 11V17M14 11V17" stroke="currentColor" stroke-width="2"/>
                  </svg>
                </button>
              </div>
            </div>
            
            <div class="user-notes" v-if="user.notes && user.notes.length > 0">
              <div class="notes-summary">
                <span class="summary-item">
                  <span class="count">{{ user.notes.length }}</span> notes
                </span>
                <span class="summary-item">
                  <span class="count validated">{{ user.notes.filter(n => n.resultat === 'Admis').length }}</span> validés
                </span>
              </div>
              
              <div class="table-container">
                <table class="notes-table">
                  <thead>
                    <tr>
                      <th>Module</th>
                      <th>Moyenne</th>
                      <th>Résultat</th>
                      <th>Actions</th>
                    </tr>
                  </thead>
                  <tbody>
                    <tr v-for="note in user.notes" :key="note.id">
                      <td class="module-cell">
                        <input v-model="note.module" class="editable-input" @change="updateNote(note)" />
                      </td>
                      <td class="average-cell">
                        <input v-model="note.moyenne" type="number" step="0.01" class="editable-input number" @change="updateNote(note)" />
                      </td>
                      <td class="result-cell">
                        <select v-model="note.resultat" class="editable-select" @change="updateNote(note)">
                          <option value="Admis">Admis</option>
                          <option value="Refusé">Refusé</option>
                        </select>
                      </td>
                      <td class="actions-cell">
                        <button @click="updateNote(note)" class="btn-small success">
                          ✓
                        </button>
                        <button @click="deleteNote(note.id)" class="btn-small danger">
                          ×
                        </button>
                      </td>
                    </tr>
                  </tbody>
                </table>
              </div>
            </div>
            <div v-else class="empty-notes">
              <p>Aucune note pour cet étudiant</p>
              <button @click="addNoteToUser(user)" class="btn-small primary">
                + Ajouter une note
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- Message si aucun utilisateur -->
      <div v-else class="empty-state">
        <div class="empty-icon">
          <svg width="64" height="64" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
            <path d="M17 21V19C17 17.9391 16.5786 16.9217 15.8284 16.1716C15.0783 15.4214 14.0609 15 13 15H5C3.93913 15 2.92172 15.4214 2.17157 16.1716C1.42143 16.9217 1 17.9391 1 19V21" stroke="currentColor" stroke-width="2"/>
            <path d="M9 11C11.2091 11 13 9.20914 13 7C13 4.79086 11.2091 3 9 3C6.79086 3 5 4.79086 5 7C5 9.20914 6.79086 11 9 11Z" stroke="currentColor" stroke-width="2"/>
          </svg>
        </div>
        <h3>Aucun étudiant trouvé</h3>
        <p>Commencez par inscrire un étudiant.</p>
        <button @click="showRegisterStudent = true" class="btn-pdf">
          <svg width="18" height="18">
            <use xlink:href="#user-plus"/>
          </svg>
          Inscrire un étudiant
        </button>
      </div>
    </div>

    <!-- Modal d'inscription étudiant -->
    <div v-if="showRegisterStudent" class="modal-overlay" @click="showRegisterStudent = false">
      <div class="modal-content" @click.stop>
        <div class="modal-header">
          <h3>Inscrire un nouvel étudiant</h3>
          <button @click="showRegisterStudent = false" class="modal-close">×</button>
        </div>
        <div class="modal-body">
          <div class="form-group">
            <label>Nom complet</label>
            <input v-model="newStudent.name" type="text" placeholder="John Doe" class="form-input">
          </div>
          <div class="form-group">
            <label>Email</label>
            <input v-model="newStudent.email" type="email" placeholder="john@example.com" class="form-input">
          </div>
          <div class="form-group">
            <label>Mot de passe</label>
            <input v-model="newStudent.password" type="password" placeholder="••••••••" class="form-input">
          </div>
        </div>
        <div class="modal-footer">
          <button @click="showRegisterStudent = false" class="btn-secondary">Annuler</button>
          <button @click="registerStudent" class="btn-primary">Inscrire</button>
        </div>
      </div>
    </div>

    <!-- Modal d'ajout de note -->
    <div v-if="showAddNote" class="modal-overlay" @click="showAddNote = false">
      <div class="add-note-modal" @click.stop>
        <div class="simple-card">
          <div class="modal-header">
            <h2 class="simple-title">Ajouter une note</h2>
            <button @click="showAddNote = false" class="modal-close">
              <svg width="20" height="20" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
                <path d="M18 6L6 18" stroke="currentColor" stroke-width="2"/>
                <path d="M6 6L18 18" stroke="currentColor" stroke-width="2"/>
              </svg>
            </button>
          </div>

          <form @submit.prevent="createNote" class="simple-form">
            <!-- Étudiant -->
            <div class="form-group">
              <label>Étudiant</label>
              <select v-model="selectedUserId" class="simple-select" required>
                <option value="" disabled>Choisir un étudiant</option>
                <option v-for="user in userIds" :key="user.id" :value="user.id">
                  {{ user.id }} - {{ user.name }}
                </option>
              </select>
            </div>

            <!-- Module -->
            <div class="form-group">
              <label>Module</label>
              <select v-model="module" class="simple-select" required>
                <option value="" disabled>Choisir un module</option>
                <option value="Math-sup">Math-sup</option>
                <option value="Anglais">Anglais</option>
                <option value="Physique">Physique</option>
                <option value="Théorie des signaux">Théorie des signaux</option>
                <option value="Introduction au management">Introduction au management</option>
                <option value="Initialisation au marketing">Initialisation au marketing</option>
                <option value="Finance">Finance</option>
                <option value="Transport-logistique">Transport-logistique</option>
                <option value="Initialisation à git">Initialisation à git</option>
                <option value="Développement web et mobile 1">Développement web et mobile 1</option>
                <option value="Développement web et mobile 2">Développement web et mobile 2</option>
                <option value="Programmation orientée objet java">Programmation orientée objet java</option>
                <option value="Programmation orientée objet python">Programmation orientée objet python</option>
                <option value="Algorithme avancé">Algorithme avancé</option>
                <option value="Sql server">Sql server</option>
              </select>
            </div>

            <!-- Notes -->
            <div class="notes-row">
              <div class="form-group">
                <label>Devoir (40%)</label>
                <input
                  type="number"
                  v-model="devoir"
                  placeholder="Note /20"
                  min="0"
                  max="20"
                  step="0.01"
                  class="simple-input"
                  required
                >
              </div>

              <div class="form-group">
                <label>Examen (60%)</label>
                <input
                  type="number"
                  v-model="examen"
                  placeholder="Note /20"
                  min="0"
                  max="20"
                  step="0.01"
                  class="simple-input"
                  required
                >
              </div>

              <div class="form-group">
                <label>Moyenne</label>
                <input
                  type="text"
                  v-model="moyenne"
                  placeholder="Calcul automatique"
                  class="simple-input calculated"
                  readonly
                >
              </div>
            </div>

            <!-- Informations académiques -->
            <div class="form-row">
              <div class="form-group">
                <label>Crédit</label>
                <select v-model="credit" class="simple-select" required>
                  <option value="" disabled>Crédit</option>
                  <option v-for="n in 10" :key="n" :value="n">{{ n }}</option>
                </select>
              </div>

              <div class="form-group">
                <label>Semestre</label>
                <select v-model="semestre" class="simple-select" required>
                  <option value="" disabled>Semestre</option>
                  <option value="1">1</option>
                  <option value="2">2</option>
                </select>
              </div>

              <div class="form-group">
                <label>Niveau</label>
                <select v-model="niveau" class="simple-select" required>
                  <option value="" disabled>Niveau</option>
                  <option value="B1SI">B1SI</option>
                  <option value="B2SI">B2SI</option>
                  <option value="B3SI">B3SI</option>
                  <option value="B1M">B1M</option>
                  <option value="B2M">B2M</option>
                  <option value="B3M">B3M</option>
                  <option value="M1SI">M1SI</option>
                  <option value="M2SI">M2SI</option>
                  <option value="M1M">M1M</option>
                  <option value="M2M">M2M</option>
                </select>
              </div>
            </div>

            <!-- Résultat et Année -->
            <div class="form-row">
              <div class="form-group">
                <label>Résultat</label>
                <select v-model="resultat" class="simple-select" required>
                  <option value="" disabled>Résultat</option>
                  <option value="Admis">Admis</option>
                  <option value="Refusé">Refusé</option>
                </select>
              </div>

              <div class="form-group">
                <label>Année scolaire</label>
                <select v-model="annee" class="simple-select" required>
                  <option value="" disabled>Année</option>
                  <option value="2024-2025">2024-2025</option>
                </select>
              </div>
            </div>

            <!-- Boutons -->
            <div class="form-actions">
              <button type="submit" class="btn-submit" :disabled="isSubmitting">
                <span v-if="!isSubmitting">Ajouter la note</span>
                <span v-else class="loading">Ajout en cours...</span>
              </button>

              <button type="button" @click="resetNoteForm" class="btn-reset">
                Réinitialiser
              </button>
            </div>

            <!-- Message d'erreur -->
            <div v-if="errorMessage" class="error-message">
              {{ errorMessage }}
            </div>
          </form>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, watch, onMounted } from 'vue';
import { useRouter } from 'vue-router';
import axios from 'axios';

export default {
  name: 'AdminDashboard',
  
  setup() {
    const router = useRouter();
    
    // Variables réactives
    const users = ref([]);
    const searchQuery = ref('');
    const showRegisterStudent = ref(false);
    const showAddNote = ref(false);
    const newStudent = ref({
      name: '',
      email: '',
      password: ''
    });
    
    // Variables pour le formulaire de note
    const selectedUserId = ref('');
    const devoir = ref('');
    const module = ref('');
    const resultat = ref('');
    const niveau = ref('');
    const semestre = ref('');
    const examen = ref('');
    const moyenne = ref('');
    const credit = ref('');
    const annee = ref('2024-2025');
    const userIds = ref([]);
    const errorMessage = ref('');
    const isSubmitting = ref(false);

    // Calcul automatique de la moyenne
    watch([devoir, examen], () => {
      const d = parseFloat(devoir.value) || 0;
      const e = parseFloat(examen.value) || 0;
      const calculated = (d * 0.4) + (e * 0.6);
      moyenne.value = calculated.toFixed(2);
      
      // Mise à jour automatique du résultat
      if (!isNaN(calculated)) {
        resultat.value = calculated >= 10 ? 'Admis' : 'Refusé';
      }
    });

    // Fonction pour obtenir les headers d'authentification
    const getAuthHeaders = () => {
      const token = localStorage.getItem('token');
      return {
        headers: {
          Authorization: `Bearer ${token}`
        }
      };
    };

    // Récupérer les utilisateurs avec leurs notes
    const fetchUsers = async () => {
      try {
        const res = await axios.get(
          'http://127.0.0.1:8000/api/users-with-notes',
          getAuthHeaders()
        );
        users.value = res.data;
      } catch (error) {
        console.error('Erreur lors de la récupération des utilisateurs:', error);
        if (error.response?.status === 401) {
          logout();
        }
      }
    };

    // Récupérer les IDs des utilisateurs
    const fetchUserIds = async () => {
      try {
        const response = await axios.get('http://127.0.0.1:8000/api/users-ids', getAuthHeaders());
        userIds.value = response.data.user_ids;
      } catch (error) {
        console.error('Erreur lors de la récupération des user_ids:', error);
        errorMessage.value = "Impossible de récupérer les utilisateurs.";
      }
    };

    // Réinitialiser le formulaire de note
    const resetNoteForm = () => {
      selectedUserId.value = '';
      devoir.value = '';
      module.value = '';
      resultat.value = '';
      niveau.value = '';
      semestre.value = '';
      examen.value = '';
      moyenne.value = '';
      credit.value = '';
      annee.value = '2024-2025';
      errorMessage.value = '';
    };

    // Ajouter une nouvelle note
    const createNote = async () => {
      if (!selectedUserId.value || !devoir.value || !module.value ||
          !niveau.value || !semestre.value || !examen.value || 
          !credit.value) {
        errorMessage.value = "Tous les champs sont requis";
        return;
      }

      isSubmitting.value = true;
      errorMessage.value = '';

      try {
        await axios.post('http://127.0.0.1:8000/api/notes', {
          user_id: selectedUserId.value,
          devoir: devoir.value,
          module: module.value,
          resultat: resultat.value,
          niveau: niveau.value,
          semestre: semestre.value,
          credit: credit.value,
          examen: examen.value,
          moyenne: moyenne.value,
          annee: annee.value,
        }, getAuthHeaders());

        alert('Note ajoutée avec succès ');
        resetNoteForm();
        showAddNote.value = false;
        fetchUsers();

      } catch (error) {
        errorMessage.value = error.response?.data?.message || "Erreur lors de l'ajout de la note";
        console.error('Erreur:', error);
      } finally {
        isSubmitting.value = false;
      }
    };

    // Inscrire un nouvel étudiant
    const registerStudent = async () => {
      if (!newStudent.value.name || !newStudent.value.email || !newStudent.value.password) {
        alert('Veuillez remplir tous les champs');
        return;
      }

      try {
        await axios.post(
          'http://127.0.0.1:8000/api/create',
          newStudent.value,
          getAuthHeaders()
        );
        alert('Étudiant inscrit avec succès ');
        showRegisterStudent.value = false;
        newStudent.value = { name: '', email: '', password: '' };
        fetchUsers();
      } catch (error) {
        alert('Erreur lors de l\'inscription: ' + (error.response?.data?.message || error.message));
      }
    };

    // Mettre à jour une note
    const updateNote = async (note) => {
      try {
        await axios.put(
          `http://127.0.0.1:8000/api/notes/${note.id}`,
          note,
          getAuthHeaders()
        );
      } catch (error) {
        alert('Erreur lors de la mise à jour: ' + (error.response?.data?.message || error.message));
      }
    };

    // Supprimer une note
    const deleteNote = async (id) => {
      if (!confirm('Supprimer cette note ?')) return;
      try {
        await axios.delete(
          `http://127.0.0.1:8000/api/notes/${id}`,
          getAuthHeaders()
        );
        fetchUsers();
      } catch (error) {
        alert('Erreur lors de la suppression');
      }
    };

    // Supprimer un utilisateur
    const deleteUser = async (id) => {
      if (!confirm('Supprimer cet étudiant et toutes ses notes ?')) return;
      try {
        await axios.delete(
          `http://127.0.0.1:8000/api/users/${id}`,
          getAuthHeaders()
        );
        fetchUsers();
      } catch (error) {
        alert('Erreur lors de la suppression');
      }
    };

    // Modifier un utilisateur
    // Modifier un utilisateur (nom + email)
const editUser = async (user) => {
  const newName = prompt('Nouveau nom :', user.name);
  if (!newName) return;

  const newEmail = prompt('Nouvel email :', user.email);
  if (!newEmail) return;

  try {
    await axios.put(
      `http://127.0.0.1:8000/api/users/${user.id}`,
      {
        name: newName,
        email: newEmail
      },
      getAuthHeaders()
    );

    fetchUsers(); // rafraîchir la liste
  } catch (error) {
    console.error(error);
    alert('Erreur lors de la modification');
  }
};


    // Ajouter une note à un utilisateur spécifique
    const addNoteToUser = (user) => {
      selectedUserId.value = user.id;
      showAddNote.value = true;
    };

    // Supprimer toutes les notes
    const deleteAllNotes = async () => {
      if (!confirm('Supprimer TOUTES les notes ? Cette action est irréversible.')) return;
      try {
        await axios.delete(
          'http://127.0.0.1:8000/api/notes',
          getAuthHeaders()
        );
        fetchUsers();
        alert('Toutes les notes ont été supprimées');
      } catch (error) {
        alert('Erreur lors de la suppression');
      }
    };
    
    
    // Déconnexion
    const logout = () => {
      localStorage.removeItem('token');
      localStorage.removeItem('userName');
      localStorage.removeItem('userNotes');
      router.push('/');
    };

    // Calculer les statistiques
    const stats = computed(() => {
      const totalStudents = users.value.length;
      const totalNotes = users.value.reduce((sum, user) => sum + (user.notes?.length || 0), 0);
      const validatedNotes = users.value.reduce((sum, user) => 
        sum + (user.notes?.filter(n => n.resultat === 'Admis').length || 0), 0);
      const failedNotes = users.value.reduce((sum, user) => 
        sum + (user.notes?.filter(n => n.resultat === 'Refusé').length || 0), 0);

      return {
        totalStudents,
        totalNotes,
        validatedNotes,
        failedNotes
      };
    });

    // Filtrer les utilisateurs par recherche
    const filteredUsers = computed(() => {
    return users.value
    
    .filter(user => user.name.toLowerCase() !== 'admin')
   
    .filter(user => {
      if (!searchQuery.value) return true;
      const query = searchQuery.value.toLowerCase();
      return (
        user.name.toLowerCase().includes(query) ||
        user.email?.toLowerCase().includes(query)
      );
    });
});

    // Charger les données au montage du composant
    onMounted(() => {
      fetchUsers();
      fetchUserIds();
    });

    // Retourner toutes les variables et méthodes
    return {
      users,
      searchQuery,
      showRegisterStudent,
      showAddNote,
      newStudent,
      selectedUserId,
      devoir,
      module,
      resultat,
      niveau,
      semestre,
      examen,
      moyenne,
      credit,
      annee,
      userIds,
      errorMessage,
      isSubmitting,
      stats,
      filteredUsers,
      registerStudent,
      updateNote,
      deleteNote,
      deleteUser,
      editUser,
      addNoteToUser,
      deleteAllNotes,
      logout,
      createNote,
      resetNoteForm
    };
  }
};
</script>

<style scoped>
/* Importation de la police Outfit depuis Google Fonts */
@import url('https://fonts.googleapis.com/css2?family=Outfit:wght@100..900&display=swap');

* {
  font-family: "Outfit", sans-serif;
}

.admin-container {
  min-height: 100vh;
  /* Background qui ne se répète pas et couvre tout l'écran */
  background-image: url('../assets/images/Background.jpg');
  background-size: cover; /* L'image couvre tout le conteneur */
  background-repeat: no-repeat; /* Pas de répétition */
  background-position: center center; /* Centrée */
  background-attachment: fixed; /* Fixe pendant le scroll */
  
  position: relative;
  overflow-x: hidden;
  background-color: #ffffff; /* Couleur de secours */
}

/* Animation optionnelle pour donner un effet de flottement léger */
@keyframes backgroundFloat {
  0%, 100% { 
    background-position: center center; 
  }
  50% { 
    /* Déplacement très léger pour l'animation */
    background-position: calc(50% + 5px) calc(50% + 5px); 
  }
}

.admin-container {
  animation: backgroundFloat 120s ease-in-out infinite;
}

/* ASTUCE : Pour que le contenu reste bien lisible par-dessus le background */
.main-content {
  position: relative;
  z-index: 2;
}

/* Overlay semi-transparent pour améliorer la lisibilité si nécessaire */
.admin-container::before {
  content: '';
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(255, 255, 255, 0.7);
  z-index: 1;
  pointer-events: none;
}

.action-card, .stat-card, .user-card, .table-container {
  /* On force un fond blanc légèrement opaque pour le contraste */
  background: rgba(255, 255, 255, 0.95) !important;
  backdrop-filter: blur(8px); /* Effet de flou sur le background derrière les cartes */
  border: 1px solid rgba(226, 232, 240, 0.9) !important;
  box-shadow: 0 10px 20px -5px rgba(0, 0, 0, 0.08) !important;
}

/* Header */
.admin-header {
  /* On utilise une couleur solide ou quasi-opaque pour bloquer le motif du fond */
  background: #1e293b; /* Une base sombre solide (Slate 900) */
  background: linear-gradient(135deg, #0f172a, #1e293b); /* Dégradé très sombre */
  
  color: white;
  padding: 1rem 0;
  
  /* L'élément clé : on le place au-dessus de tout le reste */
  position: sticky; /* Ou relative/absolute selon votre besoin */
  top: 0;
  z-index: 1000; /* Très important pour passer devant l'overlay de l'admin-container */
  
  /* Ombre plus prononcée pour détacher le header du fond */
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.3);
  
  /* Un flou plus fort pour masquer les lignes de background qui passeraient dessous */
  backdrop-filter: blur(15px);
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}


.container {
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 1rem;
}

.header-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.brand {
  display: flex;
  align-items: center;
  gap: 16px;
}



.header-text {
  display: flex;
  flex-direction: column;
}

.app-title {
  font-size: 1.5rem;
  font-weight: 700;
  margin: 0;
}

.page-subtitle {
  color: #cbd5e1;
  font-size: 0.875rem;
  margin: 0.25rem 0 0 0;
}

.admin-info {
  display: flex;
  align-items: center;
  gap: 20px;
}

.welcome-text {
  font-size: 1rem;
  color: #cbd5e1;
}

.logout-btn {
  background: rgba(239, 68, 68, 0.2);
  color: #fecaca;
  border: 1px solid rgba(239, 68, 68, 0.3);
  padding: 8px 16px;
  border-radius: 8px;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 8px;
  transition: all 0.3s ease;
  font-size: 0.875rem;
}

.logout-btn:hover {
  background: rgba(239, 68, 68, 0.3);
}

/* Main Content */
.main-content {
  padding: 2rem 1rem;
}

/* Quick Actions */
.quick-actions {
  margin-bottom: 2rem;
}

.section-title {
  font-size: 1.5rem;
  font-weight: 700;
  color: #1e293b;
  margin-bottom: 1rem;
}

.actions-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 1.5rem;
  margin-bottom: 2rem;
}

.action-card {
  background: white;
  border-radius: 16px;
  padding: 1.5rem;
  display: flex;
  align-items: center;
  gap: 1rem;
  cursor: pointer;
  border: 2px solid transparent;
  transition: all 0.3s ease;
  text-align: left;
  width: 100%;
}

.action-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 16px rgba(0, 0, 0, 0.1);
}

.action-card.primary {
  border-color: #3b82f6;
}

.action-card.success {
  border-color: #10b981;
}

.action-card.danger {
  border-color: #ef4444;
}

.action-icon {
  width: 48px;
  height: 48px;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.action-card.primary .action-icon {
  background: #dbeafe;
  color: #3b82f6;
}

.action-card.success .action-icon {
  background: #d1fae5;
  color: #10b981;
}

.action-card.danger .action-icon {
  background: #fee2e2;
  color: #ef4444;
}

.action-content {
  flex: 1;
}

.action-content h3 {
  margin: 0 0 0.25rem 0;
  font-size: 1.125rem;
  font-weight: 600;
  color: #1e293b;
}

.action-content p {
  margin: 0;
  color: #64748b;
  font-size: 0.875rem;
}

.action-arrow {
  color: #64748b;
  font-size: 1.25rem;
}

/* Stats Grid */
.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1.5rem;
  margin-bottom: 3rem;
}

.stat-card {
  background: white;
  border-radius: 16px;
  padding: 1.5rem;
  display: flex;
  align-items: center;
  gap: 1rem;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
  border: 1px solid #e2e8f0;
  transition: transform 0.3s ease;
}

.stat-card:hover {
  transform: translateY(-4px);
}

.stat-icon {
  width: 48px;
  height: 48px;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.stat-icon.students {
  background: #e0f2fe;
  color: #0ea5e9;
}

.stat-icon.notes {
  background: #f3e8ff;
  color: #8b5cf6;
}

.stat-icon.validated {
  background: #d1fae5;
  color: #10b981;
}

.stat-icon.failed {
  background: #fee2e2;
  color: #ef4444;
}

.stat-content h3 {
  margin: 0;
  font-size: 1.75rem;
  font-weight: 700;
  color: #1e293b;
}

.stat-content p {
  margin: 0.25rem 0 0 0;
  color: #64748b;
  font-size: 0.875rem;
}

/* Users Section */
.users-section {
  margin-bottom: 3rem;
}

.search-bar {
  margin-bottom: 1.5rem;
}

.search-input {
  display: flex;
  align-items: center;
  gap: 12px;
  background: white;
  border-radius: 12px;
  padding: 12px 16px;
  border: 1px solid #e2e8f0;
  max-width: 400px;
}

.search-field {
  border: none;
  outline: none;
  font-size: 1rem;
  width: 100%;
  color: #1e293b;
}

.search-field::placeholder {
  color: #94a3b8;
}

/* Users Grid */
.users-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(400px, 1fr));
  gap: 1.5rem;
}

.user-card {
  background: white;
  border-radius: 16px;
  padding: 1.5rem;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
  border: 1px solid #e2e8f0;
  transition: transform 0.3s ease;
}

.user-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 12px rgba(0, 0, 0, 0.1);
}

.user-header {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 1rem;
  padding-bottom: 1rem;
  border-bottom: 1px solid #e2e8f0;
}

.user-avatar {
  width: 48px;
  height: 48px;
  border-radius: 50%;
  background: #71ad15;
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 700;
  font-size: 1.25rem;
}

.user-info {
  flex: 1;
}

.user-name {
  margin: 0 0 0.25rem 0;
  font-size: 1.125rem;
  font-weight: 600;
  color: #1e293b;
}

.user-email {
  margin: 0;
  color: #64748b;
  font-size: 0.875rem;
}

.user-actions {
  display: flex;
  gap: 8px;
}

.btn-icon {
  width: 32px;
  height: 32px;
  border-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  border: 1px solid #e2e8f0;
  background: white;
  cursor: pointer;
  transition: all 0.2s ease;
}

.btn-icon.edit:hover {
  background: #dbeafe;
  color: #3b82f6;
  border-color: #3b82f6;
}

.btn-icon.delete:hover {
  background: #fee2e2;
  color: #ef4444;
  border-color: #ef4444;
}

/* Notes Summary */
.notes-summary {
  display: flex;
  gap: 1.5rem;
  margin-bottom: 1rem;
}

.summary-item {
  display: flex;
  align-items: center;
  gap: 6px;
  color: #64748b;
  font-size: 0.875rem;
}

.count {
  font-weight: 700;
  color: #1e293b;
}

.count.validated {
  color: #10b981;
}

/* Table */
.table-container {
  background: #f8fafc;
  border-radius: 12px;
  overflow: hidden;
  border: 1px solid #e2e8f0;
}

.notes-table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.875rem;
}

.notes-table th {
  background: #f1f5f9;
  padding: 12px 16px;
  text-align: left;
  font-weight: 600;
  color: #475569;
  border-bottom: 1px solid #e2e8f0;
}

.notes-table td {
  padding: 12px 16px;
  border-bottom: 1px solid #e2e8f0;
}

.notes-table tr:last-child td {
  border-bottom: none;
}

.editable-input {
  width: 100%;
  padding: 6px 8px;
  border-radius: 6px;
  border: 1px solid #e2e8f0;
  background: white;
  font-size: 0.875rem;
  color: #1e293b;
  transition: border-color 0.2s ease;
}

.editable-input:focus {
  outline: none;
  border-color: #3b82f6;
}

.editable-input.number {
  width: 80px;
}

.editable-select {
  width: 100%;
  padding: 6px 8px;
  border-radius: 6px;
  border: 1px solid #e2e8f0;
  background: white;
  font-size: 0.875rem;
  color: #1e293b;
}

.actions-cell {
  display: flex;
  gap: 4px;
}

.btn-small {
  width: 28px;
  height: 28px;
  border-radius: 6px;
  border: none;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.875rem;
  font-weight: 700;
  transition: all 0.2s ease;
}

.btn-small.success {
  background: #d1fae5;
  color: #10b981;
}

.btn-small.success:hover {
  background: #a7f3d0;
}

.btn-small.danger {
  background: #fee2e2;
  color: #ef4444;
}

.btn-small.danger:hover {
  background: #fecaca;
}

.btn-small.primary {
  background: #dbeafe;
  color: #3b82f6;
  padding: 6px 12px;
  width: auto;
}

.btn-small.primary:hover {
  background: #bfdbfe;
}

.empty-notes {
  text-align: center;
  padding: 2rem;
  color: #64748b;
}

/* Empty State */
.empty-state {
  text-align: center;
  padding: 4rem 2rem;
  background: white;
  border-radius: 16px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
}

.empty-icon {
  color: #cbd5e1;
  margin-bottom: 1.5rem;
}

.empty-state h3 {
  color: #1e293b;
  margin-bottom: 0.5rem;
}

.empty-state p {
  color: #64748b;
  margin-bottom: 1.5rem;
}

/* Modals */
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
  z-index: 1000;
  padding: 1rem;
}

.modal-content, .add-note-modal {
  background: white;
  border-radius: 16px;
  width: 100%;
  max-width: 500px;
  max-height: 90vh;
  overflow-y: auto;
  box-shadow: 0 20px 25px rgba(0, 0, 0, 0.1);
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.5rem;
  border-bottom: 1px solid #e2e8f0;
}

.modal-header h3 {
  margin: 0;
  color: #1e293b;
  font-size: 1.25rem;
  font-weight: 600;
}

.modal-close {
  background: none;
  border: none;
  font-size: 1.5rem;
  color: #64748b;
  cursor: pointer;
  width: 32px;
  height: 32px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 6px;
  transition: background 0.2s ease;
}

.modal-close:hover {
  background: #f1f5f9;
}

.modal-body {
  padding: 1.5rem;
}

.form-group {
  margin-bottom: 1rem;
}

.form-group label {
  display: block;
  margin-bottom: 0.5rem;
  color: #475569;
  font-weight: 500;
  font-size: 0.875rem;
}

.form-input {
  width: 100%;
  padding: 10px 12px;
  border-radius: 8px;
  border: 1px solid #e2e8f0;
  font-size: 1rem;
  color: #1e293b;
  transition: border-color 0.2s ease;
}

.form-input:focus {
  outline: none;
  border-color: #3b82f6;
}

.modal-footer {
  display: flex;
  justify-content: flex-end;
  gap: 1rem;
  padding: 1.5rem;
  border-top: 1px solid #e2e8f0;
}

.btn-secondary {
  padding: 10px 20px;
  border-radius: 8px;
  border: 1px solid #e2e8f0;
  background: white;
  color: #475569;
  cursor: pointer;
  font-weight: 500;
  transition: all 0.2s ease;
}

.btn-secondary:hover {
  background: #f8fafc;
}

.btn-primary {
  padding: 10px 20px;
  border-radius: 8px;
  border: none;
  background: linear-gradient(135deg, #4F46E5, #7C3AED);
  color: white;
  cursor: pointer;
  font-weight: 500;
  transition: all 0.2s ease;
}

.btn-primary:hover {
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(124, 58, 237, 0.3);
}

.btn-pdf {
  background: linear-gradient(135deg, #4F46E5, #7C3AED);
  color: white;
  border: none;
  padding: 12px 24px;
  border-radius: 12px;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 8px;
  font-weight: 600;
  transition: all 0.3s ease;
  box-shadow: 0 4px 6px rgba(37, 99, 235, 0.2);
  margin: 0 auto;
}

.btn-pdf:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 12px rgba(37, 99, 235, 0.3);
}

/* Styles spécifiques pour le modal d'ajout de note */
.add-note-modal {
  max-width: 600px;
  background: white;
  border-radius: 12px;
}

.add-note-modal .simple-card {
  padding: 30px;
  background: white;
  border-radius: 12px;
  box-shadow: none;
}

.add-note-modal .simple-title {
  text-align: center;
  color: #2c3e50;
  margin-bottom: 30px;
  font-size: 24px;
  font-weight: 600;
}

.add-note-modal .simple-form {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.add-note-modal .form-group {
  display: flex;
  flex-direction: column;
}

.add-note-modal .form-group label {
  font-weight: 500;
  color: #555;
  margin-bottom: 8px;
  font-size: 14px;
}

.add-note-modal .simple-input,
.add-note-modal .simple-select {
  padding: 12px;
  border: 2px solid #e1e5e9;
  border-radius: 8px;
  font-size: 14px;
  transition: border-color 0.3s ease;
  background: white;
}

.add-note-modal .simple-input:focus,
.add-note-modal .simple-select:focus {
  outline: none;
  border-color: #3498db;
}

.add-note-modal .simple-input.calculated {
  background-color: #f8f9fa;
  color: #666;
  font-weight: 500;
}

.add-note-modal .notes-row {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  gap: 15px;
}

.add-note-modal .form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 15px;
}

.add-note-modal .form-actions {
  display: flex;
  gap: 15px;
  margin-top: 10px;
}

.add-note-modal .btn-submit {
  flex: 2;
  background: #27ae60;
  color: white;
  border: none;
  padding: 14px;
  border-radius: 8px;
  font-size: 16px;
  font-weight: 500;
  cursor: pointer;
  transition: background-color 0.3s ease;
}

.add-note-modal .btn-submit:hover:not(:disabled) {
  background: #219a52;
}

.add-note-modal .btn-submit:disabled {
  background: #95a5a6;
  cursor: not-allowed;
}

.add-note-modal .btn-reset {
  flex: 1;
  background: #e74c3c;
  color: white;
  border: none;
  padding: 14px;
  border-radius: 8px;
  font-size: 16px;
  font-weight: 500;
  cursor: pointer;
  transition: background-color 0.3s ease;
}

.add-note-modal .btn-reset:hover {
  background: #c0392b;
}

.add-note-modal .loading {
  display: inline-block;
}

.add-note-modal .error-message {
  background: #fee;
  color: #c33;
  padding: 12px;
  border-radius: 6px;
  border: 1px solid #fcc;
  text-align: center;
  font-size: 14px;
  margin-top: 10px;
}

/* Responsive */
@media (max-width: 768px) {
  .header-content {
    flex-direction: column;
    gap: 1rem;
    text-align: center;
  }

  .actions-grid {
    grid-template-columns: 1fr;
  }

  .users-grid {
    grid-template-columns: 1fr;
  }

  .modal-content, .add-note-modal {
    margin: 1rem;
  }

  .notes-summary {
    flex-direction: column;
    gap: 0.5rem;
  }

  .add-note-modal .notes-row {
    grid-template-columns: 1fr;
  }

  .add-note-modal .form-row {
    grid-template-columns: 1fr;
  }

  .add-note-modal .form-actions {
    flex-direction: column;
  }
}
</style>