<script setup>
import { ref } from 'vue'
import { MapPin, Phone, Mail, Clock, Send, ShieldAlert, CheckCircle, ExternalLink, RefreshCw } from '@lucide/vue'

// Form State
const name = ref('')
const email = ref('')
const whatsapp = ref('')
const subject = ref('')
const message = ref('')

const isSubmitting = ref(false)
const showSuccessModal = ref(false)

const submitForm = () => {
  if (!name.value || !email.value || !whatsapp.value || !message.value) {
    alert('Harap lengkapi semua field formulir.')
    return
  }

  isSubmitting.value = true
  
  // Mock API call transition
  setTimeout(() => {
    isSubmitting.value = false
    showSuccessModal.value = true
    
    // Clear Form inputs
    name.value = ''
    email.value = ''
    whatsapp.value = ''
    subject.value = ''
    message.value = ''
  }, 1500)
}

const closeSuccessModal = () => {
  showSuccessModal.value = false
}
</script>

<template>
  <div class="contact-view">
    <!-- Banner -->
    <section class="page-banner">
      <div class="banner-overlay"></div>
      <div class="container banner-content animate-fade-in-up">
        <span class="banner-subtitle">RESERVASI PRIVATE CONSULTATION</span>
        <h1 class="banner-title text-gradient">Hubungi LuxeTerra</h1>
        <p class="banner-desc">Jadwalkan pertemuan konsultasi privat secara eksklusif dengan tim penasihat senior kami.</p>
      </div>
    </section>

    <!-- Contact Grid Content -->
    <section class="section-padding container">
      <div class="contact-layout-grid">
        
        <!-- Left Side: Office Info & Map -->
        <div class="info-side animate-fade-in-up">
          <span class="info-subtitle text-gradient">SALURAN KOMUNIKASI RESMI</span>
          <h2 class="info-title">Kantor Representasi Utama</h2>
          <p class="info-desc">
            Untuk diskusi yang memerlukan kerahasiaan penuh, kami menyarankan pertemuan privat di ruang pertemuan eksklusif kami di Jakarta Selatan. Silakan membuat janji temu terlebih dahulu.
          </p>

          <!-- Contact details cards -->
          <div class="contact-info-cards">
            <!-- Address -->
            <div class="info-card glass">
              <div class="info-card-icon-box">
                <MapPin :size="20" class="info-card-icon" />
              </div>
              <div class="info-card-text">
                <h4>Kantor Pusat SCBD</h4>
                <p>Sudirman Central Business District (SCBD), Tower Premium Lt. 24, Jakarta Selatan, 12190, Indonesia</p>
              </div>
            </div>

            <!-- Phone -->
            <div class="info-card glass">
              <div class="info-card-icon-box">
                <Phone :size="20" class="info-card-icon" />
              </div>
              <div class="info-card-text">
                <h4>Telepon / WhatsApp Resmi</h4>
                <p class="contact-links-inline">
                  <a href="tel:+622189007654">+62 21 8900 7654</a> (Office) <br>
                  <a href="https://wa.me/622189007654" target="_blank">+62 811 8900 7654</a> (Exclusive WA)
                </p>
              </div>
            </div>

            <!-- Email -->
            <div class="info-card glass">
              <div class="info-card-icon-box">
                <Mail :size="20" class="info-card-icon" />
              </div>
              <div class="info-card-text">
                <h4>Email Korespondensi</h4>
                <p class="contact-links-inline">
                  <a href="mailto:info@luxeterra.com">info@luxeterra.com</a> (Umum) <br>
                  <a href="mailto:listing@luxeterra.com">listing@luxeterra.com</a> (Penawaran Aset)
                </p>
              </div>
            </div>

            <!-- Hours -->
            <div class="info-card glass">
              <div class="info-card-icon-box">
                <Clock :size="20" class="info-card-icon" />
              </div>
              <div class="info-card-text">
                <h4>Jam Operasional Layanan</h4>
                <p>Senin - Jumat: 08:30 - 18:00 WIB <br> Sabtu - Minggu: Hanya Janji Temu Terlebih Dahulu</p>
              </div>
            </div>
          </div>

          <!-- Mock Map (Extremely Premium Design) -->
          <div class="mock-map-box glass">
            <div class="map-visual-placeholder">
              <div class="radar-pulse"></div>
              <div class="map-marker-pin">
                <MapPin :size="28" class="pin-active-gold" />
              </div>
              <div class="map-coordinates">6.2238° S, 106.8115° E</div>
              <span class="map-area-name">Tower Premium Lt. 24, SCBD</span>
            </div>
            <div class="map-actions-panel">
              <a href="https://maps.google.com/?q=SCBD+Jakarta" target="_blank" class="btn btn-outline btn-sm w-full map-external-link">
                Petunjuk Arah Google Maps <ExternalLink :size="14" />
              </a>
            </div>
          </div>
        </div>

        <!-- Right Side: Contact Form -->
        <div class="form-side card animate-fade-in-up">
          <div class="form-header">
            <h3 class="form-title">Kirimkan Formulir Penyelidikan</h3>
            <p class="form-subtitle">Konsultan representatif kami akan menghubungi Anda kembali dalam kurun waktu kurang dari 2 jam.</p>
          </div>

          <form @submit.prevent="submitForm" class="contact-form">
            <!-- Name -->
            <div class="form-group">
              <label for="name" class="form-label">Nama Lengkap Anda</label>
              <input v-model="name" type="text" id="name" required placeholder="Contoh: Alexander Wibowo" class="form-control" />
            </div>

            <!-- Grid: Email & WA -->
            <div class="form-row-grid">
              <div class="form-group">
                <label for="email" class="form-label">Alamat Email Resmi</label>
                <input v-model="email" type="email" id="email" required placeholder="alex@wibowo.com" class="form-control" />
              </div>

              <div class="form-group">
                <label for="whatsapp" class="form-label">Nomor WhatsApp Aktif</label>
                <input v-model="whatsapp" type="tel" id="whatsapp" required placeholder="0812XXXXXXXX" class="form-control" />
              </div>
            </div>

            <!-- Subject -->
            <div class="form-group">
              <label for="subject" class="form-label">Tujuan Penyelidikan</label>
              <select v-model="subject" id="subject" required class="form-control">
                <option value="">-- Pilih Kategori Pembahasan --</option>
                <option value="Cari Hunian">Saya mencari Hunian Mewah baru</option>
                <option value="Titip Jual">Saya ingin menjual properti saya (Titip Jual)</option>
                <option value="Penilaian Aset">Saya memerlukan penilaian kelayakan investasi</option>
                <option value="Kemitraan">Penawaran kemitraan / Bisnis lainnya</option>
              </select>
            </div>

            <!-- Message -->
            <div class="form-group">
              <label for="message" class="form-label">Deskripsikan Kebutuhan Anda</label>
              <textarea v-model="message" id="message" required placeholder="Jelaskan sespesifik mungkin kriteria properti atau pembahasan yang Anda inginkan..." class="form-control"></textarea>
            </div>

            <!-- Disclaimer alert block -->
            <div class="disclaimer-block">
              <ShieldAlert :size="18" class="text-accent" />
              <p>LuxeTerra menjamin kerahasiaan 100% atas seluruh informasi yang Anda kirimkan berdasarkan aturan privasi internal kami.</p>
            </div>

            <!-- Submit Button -->
            <button type="submit" :disabled="isSubmitting" class="btn btn-primary w-full btn-submit">
              <template v-if="isSubmitting">
                <RefreshCw class="animate-spin" :size="18" /> Memproses Penyelidikan...
              </template>
              <template v-else>
                Kirim Permintaan Konsultasi <Send :size="18" />
              </template>
            </button>
          </form>
        </div>

      </div>
    </section>

    <!-- Submission Success Popup Modal -->
    <Transition name="fade">
      <div v-if="showSuccessModal" class="modal-overlay" @click="closeSuccessModal">
        <div class="modal-card success-modal-card glass" @click.stop>
          <div class="success-icon-container">
            <div class="success-icon-ring"></div>
            <CheckCircle :size="56" class="success-check-icon" />
          </div>
          
          <h2 class="success-title text-gradient">Penyelidikan Terkirim!</h2>
          <p class="success-desc">
            Terima kasih atas ketertarikan Anda kepada <strong>LuxeTerra</strong>. Tim konsultan senior kami saat ini telah menerima detail data Anda dan sedang menyiapkan berkas rekomendasi properti yang relevan.
          </p>

          <div class="success-summary-box">
            <p><strong>Konsultan Pendamping:</strong> Adrian Pratama (SCBD Advisor)</p>
            <p><strong>Waktu Hubung Balik:</strong> &lt; 2 Jam (via WhatsApp / Telpon)</p>
          </div>

          <button @click="closeSuccessModal" class="btn btn-primary success-close-btn">
            Tutup & Kembali Ke Halaman
          </button>
        </div>
      </div>
    </Transition>
  </div>
</template>

<style scoped>
/* Page Banner */
.page-banner {
  position: relative;
  height: 400px;
  background-image: url('https://images.unsplash.com/photo-1600585154340-be6161a56a0c?auto=format&fit=crop&w=1920&q=80');
  background-size: cover;
  background-position: center;
  display: flex;
  align-items: center;
  padding-top: 100px;
  text-align: center;
}

.banner-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(to bottom, rgba(11, 19, 43, 0.8) 0%, rgba(11, 19, 43, 0.9) 100%);
}

.banner-content {
  position: relative;
  z-index: 10;
}

.banner-subtitle {
  font-size: 0.85rem;
  font-weight: 800;
  letter-spacing: 2px;
  color: var(--color-accent);
  margin-bottom: 0.75rem;
  display: block;
}

.banner-title {
  font-size: 2.75rem;
  color: var(--color-text-light);
  margin-bottom: 1rem;
}

.banner-desc {
  color: rgba(248, 250, 252, 0.8);
  max-width: 600px;
  margin: 0 auto;
  font-size: 1.05rem;
}

/* Layout Grid */
.contact-layout-grid {
  display: grid;
  grid-template-columns: 1fr 1.2fr;
  gap: 4rem;
}

@media (max-width: 991px) {
  .contact-layout-grid {
    grid-template-columns: 1fr;
    gap: 3rem;
  }
}

.info-side {
  text-align: left;
}

.info-subtitle {
  font-size: 0.85rem;
  font-weight: 800;
  letter-spacing: 1.5px;
  margin-bottom: 0.75rem;
  display: block;
}

.info-title {
  font-size: 2.25rem;
  color: var(--color-primary);
  margin-bottom: 1rem;
}

.info-desc {
  color: var(--color-text-muted);
  font-size: 1rem;
  line-height: 1.7;
  margin-bottom: 2.5rem;
}

.contact-info-cards {
  display: flex;
  flex-direction: column;
  gap: 1.25rem;
  margin-bottom: 3rem;
}

.info-card {
  display: flex;
  gap: 1.25rem;
  padding: 1.5rem;
  border-radius: var(--radius-md);
  align-items: flex-start;
}

.info-card-icon-box {
  width: 44px;
  height: 44px;
  border-radius: 10px;
  background-color: rgba(197, 168, 128, 0.12);
  border: 1px solid rgba(197, 168, 128, 0.2);
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.info-card-icon {
  color: var(--color-accent);
}

.info-card-text h4 {
  font-size: 1rem;
  font-weight: 700;
  color: var(--color-primary);
  margin-bottom: 0.25rem;
}

.info-card-text p {
  font-size: 0.9rem;
  color: var(--color-text-muted);
  line-height: 1.5;
}

.contact-links-inline a {
  font-weight: 600;
  color: var(--color-primary);
  transition: var(--transition-fast);
}

.contact-links-inline a:hover {
  color: var(--color-accent-hover);
  text-decoration: underline;
}

/* Premium Mock Map */
.mock-map-box {
  border-radius: var(--radius-md);
  overflow: hidden;
  box-shadow: var(--shadow-md);
}

.map-visual-placeholder {
  height: 220px;
  background-color: #0b132b;
  background-image: 
    radial-gradient(circle at 50% 50%, transparent 120px, rgba(197, 168, 128, 0.05) 120px),
    linear-gradient(rgba(255, 255, 255, 0.02) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255, 255, 255, 0.02) 1px, transparent 1px);
  background-size: cover, 20px 20px, 20px 20px;
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
}

.radar-pulse {
  position: absolute;
  width: 80px;
  height: 80px;
  border-radius: var(--radius-full);
  background-color: rgba(197, 168, 128, 0.15);
  border: 1px dashed var(--color-accent);
  animation: radarScale 2.5s infinite linear;
}

@keyframes radarScale {
  0% {
    transform: scale(0.5);
    opacity: 1;
  }
  100% {
    transform: scale(1.8);
    opacity: 0;
  }
}

.map-marker-pin {
  z-index: 10;
  position: relative;
  animation: bouncePin 1.5s infinite alternate ease-in-out;
}

@keyframes bouncePin {
  0% {
    transform: translateY(0);
  }
  100% {
    transform: translateY(-8px);
  }
}

.pin-active-gold {
  color: var(--color-accent);
  filter: drop-shadow(0 4px 10px rgba(197, 168, 128, 0.6));
}

.map-coordinates {
  position: absolute;
  bottom: 1rem;
  left: 1rem;
  font-family: monospace;
  font-size: 0.75rem;
  color: rgba(248, 250, 252, 0.5);
  background-color: rgba(11, 19, 43, 0.5);
  padding: 0.2rem 0.5rem;
  border-radius: 4px;
}

.map-area-name {
  position: absolute;
  top: 1rem;
  right: 1rem;
  font-size: 0.75rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  color: var(--color-accent);
  background-color: rgba(11, 19, 43, 0.5);
  padding: 0.2rem 0.5rem;
  border-radius: 4px;
}

.map-actions-panel {
  padding: 1rem;
  background-color: var(--color-bg-white);
  border-top: 1px solid var(--color-border);
}

/* Contact Form Card */
.form-side {
  padding: 3rem;
  text-align: left;
}

@media (max-width: 576px) {
  .form-side {
    padding: 2rem 1.25rem;
  }
}

.form-header {
  margin-bottom: 2rem;
  border-bottom: 1px solid rgba(226, 232, 240, 0.6);
  padding-bottom: 1.25rem;
}

.form-title {
  font-size: 1.45rem;
  color: var(--color-primary);
  margin-bottom: 0.5rem;
}

.form-subtitle {
  font-size: 0.85rem;
  color: var(--color-text-muted);
  line-height: 1.5;
}

.form-row-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1.25rem;
}

@media (max-width: 576px) {
  .form-row-grid {
    grid-template-columns: 1fr;
    gap: 0;
  }
}

.disclaimer-block {
  display: flex;
  gap: 0.75rem;
  padding: 1rem;
  background-color: rgba(197, 168, 128, 0.05);
  border: 1px solid rgba(197, 168, 128, 0.15);
  border-radius: var(--radius-md);
  margin-bottom: 2rem;
  align-items: flex-start;
}

.disclaimer-block p {
  font-size: 0.8rem;
  color: var(--color-text-dark);
  font-weight: 500;
  line-height: 1.4;
}

.btn-submit {
  padding: 1rem 1.5rem;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  font-size: 1rem;
}

.animate-spin {
  animation: spin 1s infinite linear;
}

@keyframes spin {
  100% {
    transform: rotate(360deg);
  }
}

/* Success Modal Styles */
.success-modal-card {
  max-width: 520px !important;
  text-align: center;
  padding: 3.5rem 2.5rem !important;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1.5rem;
}

.success-icon-container {
  position: relative;
  width: 90px;
  height: 90px;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 0.5rem;
}

.success-icon-ring {
  position: absolute;
  width: 100%;
  height: 100%;
  border-radius: var(--radius-full);
  background-color: rgba(16, 185, 129, 0.08);
  border: 1.5px dashed var(--color-success);
  animation: spin 8s infinite linear;
}

.success-check-icon {
  color: var(--color-success);
  z-index: 10;
  filter: drop-shadow(0 4px 10px rgba(16, 185, 129, 0.3));
}

.success-title {
  font-size: 1.75rem;
  font-weight: 800;
  color: var(--color-primary);
}

.success-desc {
  font-size: 0.95rem;
  color: var(--color-text-muted);
  line-height: 1.6;
}

.success-summary-box {
  width: 100%;
  background-color: var(--color-bg-light);
  border: 1px solid var(--color-border);
  padding: 1.25rem;
  border-radius: var(--radius-md);
  text-align: left;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.success-summary-box p {
  font-size: 0.85rem;
  color: var(--color-text-dark);
}

.success-close-btn {
  width: 100%;
  padding: 0.95rem 1.5rem;
}

/* Modal Styling from Properties page handles standard modal-overlay, card, fade-transition */
.modal-overlay {
  position: fixed;
  inset: 0;
  z-index: 2000;
  background-color: rgba(11, 19, 43, 0.65);
  backdrop-filter: blur(10px);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem;
}

.modal-card {
  width: 100%;
  border-radius: var(--radius-lg);
  box-shadow: 0 40px 80px rgba(0, 0, 0, 0.4);
  position: relative;
  animation: modalScale 0.4s cubic-bezier(0.16, 1, 0.3, 1);
}

@keyframes modalScale {
  from {
    transform: scale(0.95);
    opacity: 0;
  }
  to {
    transform: scale(1);
    opacity: 1;
  }
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
