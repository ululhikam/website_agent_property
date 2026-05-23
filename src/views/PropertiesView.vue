<script setup>
import { ref, computed, onMounted } from 'vue'
import { useRoute } from 'vue-router'
import { Search, MapPin, BedDouble, Bath, Maximize, X, Phone, Mail, Award, CheckCircle } from '@lucide/vue'

const route = useRoute()

// Properties Database
const properties = ref([
  {
    id: 1,
    title: 'The Royal Penthouse SCBD',
    type: 'Penthouse',
    location: 'Jakarta Selatan',
    area: 'Senopati, Jakarta Selatan',
    price: 'Rp 24,5 Milyar',
    priceNum: 24.5,
    beds: 4,
    baths: 4,
    size: '320 m²',
    tag: 'Exclusive Listing',
    image: 'https://images.unsplash.com/photo-1512917774080-9991f1c4c750?auto=format&fit=crop&w=800&q=80',
    desc: 'Penthouse tingkat dua yang bertempat di puncak tower prestisius SCBD. Dilengkapi dengan kolam renang infinity pribadi yang menghadap langsung ke panorama pencakar langit kota Jakarta.',
    features: ['Infinity Pool pribadi', 'Private Lift access', 'Smart Home System', 'Balkon 360 derajat', '24-hour Concierge Service', '4 Slot Parkir VIP']
  },
  {
    id: 2,
    title: 'Amarta Hills Tropical Villa',
    type: 'Villa',
    location: 'Bali',
    area: 'Uluwatu, Bali',
    price: 'Rp 18,9 Milyar',
    priceNum: 18.9,
    beds: 5,
    baths: 6,
    size: '450 m²',
    tag: 'Hot Investment',
    image: 'https://images.unsplash.com/photo-1613977257363-707ba9348227?auto=format&fit=crop&w=800&q=80',
    desc: 'Villa bernuansa tropis modern yang bertengger di atas tebing Uluwatu. Menyuguhkan pemandangan Samudra Hindia yang menakjubkan dengan arsitektur terbuka yang memaksimalkan hembusan angin laut.',
    features: ['Ocean Front View', '15m Infinity Pool', 'Fully Furnished Premium', 'Outdoor Pavilion', 'Gated Community Security', 'Akses Pantai Pribadi']
  },
  {
    id: 3,
    title: 'Menteng Executive Residence',
    type: 'Rumah',
    location: 'Jakarta Pusat',
    area: 'Menteng, Jakarta Pusat',
    price: 'Rp 45,0 Milyar',
    priceNum: 45.0,
    beds: 6,
    baths: 7,
    size: '600 m²',
    tag: 'Heritage Luxury',
    image: 'https://images.unsplash.com/photo-1600585154340-be6161a56a0c?auto=format&fit=crop&w=800&q=80',
    desc: 'Hunian prestisius bernilai sejarah tinggi di kawasan terelit Menteng. Menggabungkan arsitektur kolonial klasik yang megah dengan renovasi interior kontemporer berkualitas tinggi.',
    features: ['Taman Luas Depan & Belakang', 'Ruang Kerja Pribadi', 'Marmer Italia Import', 'Kamar Mandi Jacuzzi', 'Genset Cadangan Otomatis', 'Kamar Pembantu Terpisah']
  },
  {
    id: 4,
    title: 'Kemang Modernist Minimalist',
    type: 'Rumah',
    location: 'Jakarta Selatan',
    area: 'Kemang, Jakarta Selatan',
    price: 'Rp 12,5 Milyar',
    priceNum: 12.5,
    beds: 4,
    baths: 3,
    size: '280 m²',
    tag: 'Modern Living',
    image: 'https://images.unsplash.com/photo-1580587771525-78b9dba3b914?auto=format&fit=crop&w=800&q=80',
    desc: 'Rumah bergaya arsitektur Skandinavia-Modernist di jantung kawasan ekspatriat Kemang. Sangat cocok bagi keluarga muda yang mengutamakan privasi dan tata ruang interior berkonsep open-space.',
    features: ['Interior Open-Space', 'Taman Kering / Zen Garden', 'High Ceilings 4.5m', 'Dapur Bersih Kustom', 'Panel Surya Ramah Lingkungan', 'Carport 3 Mobil']
  },
  {
    id: 5,
    title: 'Dago Luxury Panoramic Estate',
    type: 'Villa',
    location: 'Bandung',
    area: 'Dago Pakar, Bandung',
    price: 'Rp 15,2 Milyar',
    priceNum: 15.2,
    beds: 4,
    baths: 5,
    size: '380 m²',
    tag: 'Scenic View',
    image: 'https://images.unsplash.com/photo-1600596542815-ffad4c1539a9?auto=format&fit=crop&w=800&q=80',
    desc: 'Villa eksklusif di dataran tinggi Dago Pakar dengan pemandangan gemerlap kota Bandung yang spektakuler. Dikelilingi hutan pinus yang tenang dengan iklim pegunungan sejuk sepanjang tahun.',
    features: ['City View & Forest View', 'Fire Pit Outdoor', 'Pemanas Air Tenaga Surya', 'Ruang Gym Pribadi', 'Desain Kaca Tempered Lebar', 'Area BBQ Roof Deck']
  },
  {
    id: 6,
    title: 'The Peak Heights Penthouse',
    type: 'Penthouse',
    location: 'Jakarta Selatan',
    area: 'Kuningan, Jakarta Selatan',
    price: 'Rp 32,0 Milyar',
    priceNum: 32.0,
    beds: 3,
    baths: 4,
    size: '260 m²',
    tag: 'Sky Sanctuary',
    image: 'https://images.unsplash.com/photo-1502672260266-1c1ef2d93688?auto=format&fit=crop&w=800&q=80',
    desc: 'Penthouse ultra-eksklusif di kawasan segitiga emas Kuningan. Menawarkan kemudahan mobilitas tanpa batas dipadukan dengan desain interior super-premium berstandar hotel bintang lima.',
    features: ['Private Lift Access', 'Bathtub dengan City View', 'Home Theater Room', 'Dapur Kering & Basah', 'Sistem Filter Air Rumah Tangga', 'Keamanan Fingerprint']
  },
  {
    id: 7,
    title: 'Canggu Modern Oasis Villa',
    type: 'Villa',
    location: 'Bali',
    area: 'Canggu, Bali',
    price: 'Rp 14,8 Milyar',
    priceNum: 14.8,
    beds: 3,
    baths: 4,
    size: '310 m²',
    tag: 'Highly Rated',
    image: 'https://images.unsplash.com/photo-1542314831-068cd1dbfeeb?auto=format&fit=crop&w=800&q=80',
    desc: 'Villa butik mewah modern di Canggu, berjarak hanya 5 menit dari pantai populer. Menawarkan potensi ROI sewa harian yang sangat tinggi melalui perpaduan estetika boho-chic dengan kemewahan modern.',
    features: ['Kolam Renang Berbentuk L', 'Fully Furnished Custom', 'High Occupancy Rate (85%)', 'Desain Kamar Semi-Outdoor', 'Sistem Audio Wi-Fi Sonos', 'Kamera CCTV Keamanan Terpadu']
  },
  {
    id: 8,
    title: 'Pondok Indah Grand Mansion',
    type: 'Rumah',
    location: 'Jakarta Selatan',
    area: 'Pondok Indah, Jakarta Selatan',
    price: 'Rp 68,0 Milyar',
    priceNum: 68.0,
    beds: 7,
    baths: 8,
    size: '950 m²',
    tag: 'Classic Royal Mansion',
    image: 'https://images.unsplash.com/photo-1564013799919-ab600027ffc6?auto=format&fit=crop&w=800&q=80',
    desc: 'Mansion bergaya Mediterania klasik yang berdiri megah di area elit legendaris Pondok Indah. Dilengkapi dengan material bebatuan alam impor, pilar-pilar kokoh, dan fasilitas rekreasi internal yang super lengkap.',
    features: ['Kolam Renang Ukuran Olympic', 'Kamar Bioskop / Cinema Room', 'Basement Muat 8 Mobil', 'Lapangan Basket Mini', 'Lantai Marmer Onyx Mewah', 'Pos Jaga Keamanan Pribadi']
  }
])

// Filter Reactives
const searchQuery = ref('')
const selectedLocation = ref('')
const selectedType = ref('')
const selectedPriceRange = ref('')
const selectedBeds = ref('')

// Initialize filters from query params if exist
onMounted(() => {
  if (route.query.location) selectedLocation.value = route.query.location
  if (route.query.type) selectedType.value = route.query.type
  if (route.query.price) selectedPriceRange.value = route.query.price
})

// Filter Logic
const filteredProperties = computed(() => {
  return properties.value.filter(prop => {
    // Search query match
    const matchesSearch = prop.title.toLowerCase().includes(searchQuery.value.toLowerCase()) || 
                          prop.desc.toLowerCase().includes(searchQuery.value.toLowerCase()) ||
                          prop.area.toLowerCase().includes(searchQuery.value.toLowerCase())
    
    // Location match
    const matchesLocation = !selectedLocation.value || prop.location === selectedLocation.value
    
    // Type match
    const matchesType = !selectedType.value || prop.type === selectedType.value
    
    // Price match
    let matchesPrice = true
    if (selectedPriceRange.value === '10-20') {
      matchesPrice = prop.priceNum >= 10 && prop.priceNum <= 20
    } else if (selectedPriceRange.value === '20-40') {
      matchesPrice = prop.priceNum >= 20 && prop.priceNum <= 40
    } else if (selectedPriceRange.value === '40+') {
      matchesPrice = prop.priceNum >= 40
    }
    
    // Beds match
    let matchesBeds = true
    if (selectedBeds.value) {
      if (selectedBeds.value === '5+') {
        matchesBeds = prop.beds >= 5
      } else {
        matchesBeds = prop.beds === parseInt(selectedBeds.value)
      }
    }

    return matchesSearch && matchesLocation && matchesType && matchesPrice && matchesBeds
  })
})

// Detail Modal state
const selectedPropDetails = ref(null)
const isModalOpen = ref(false)

const openDetailsModal = (prop) => {
  selectedPropDetails.value = prop
  isModalOpen.value = true
}

const closeDetailsModal = () => {
  isModalOpen.value = false
  selectedPropDetails.value = null
}
</script>

<template>
  <div class="properties-view">
    <!-- Header Banner -->
    <section class="page-banner">
      <div class="banner-overlay"></div>
      <div class="container banner-content animate-fade-in-up">
        <span class="banner-subtitle">PORTOFOLIO TERINTEGRASI</span>
        <h1 class="banner-title text-gradient">Koleksi Properti Mewah</h1>
        <p class="banner-desc">Temukan investasi properti idaman Anda dengan navigasi filter tingkat tinggi kami.</p>
      </div>
    </section>

    <!-- Filters Section -->
    <section class="filters-section container">
      <div class="filters-card glass">
        <div class="filters-grid">
          <!-- Text Search -->
          <div class="filter-group-item">
            <label class="filter-label">Cari Nama / Lokasi</label>
            <div class="input-icon-wrapper">
              <Search class="input-icon" :size="16" />
              <input v-model="searchQuery" type="text" placeholder="Kemang, Menteng, Villa..." class="filter-input" />
            </div>
          </div>

          <!-- Location -->
          <div class="filter-group-item">
            <label class="filter-label">Wilayah</label>
            <select v-model="selectedLocation" class="filter-select">
              <option value="">Semua Wilayah</option>
              <option value="Jakarta Selatan">Jakarta Selatan</option>
              <option value="Jakarta Pusat">Jakarta Pusat</option>
              <option value="Bali">Bali</option>
              <option value="Bandung">Bandung</option>
            </select>
          </div>

          <!-- Type -->
          <div class="filter-group-item">
            <label class="filter-label">Tipe Properti</label>
            <select v-model="selectedType" class="filter-select">
              <option value="">Semua Tipe</option>
              <option value="Penthouse">Penthouse</option>
              <option value="Villa">Villa</option>
              <option value="Rumah">Rumah Cluster</option>
              <option value="Apartemen">Apartemen Eksklusif</option>
            </select>
          </div>

          <!-- Price Range -->
          <div class="filter-group-item">
            <label class="filter-label">Kisaran Harga</label>
            <select v-model="selectedPriceRange" class="filter-select">
              <option value="">Semua Harga</option>
              <option value="10-20">Rp 10M - Rp 20M</option>
              <option value="20-40">Rp 20M - Rp 40M</option>
              <option value="40+">Di atas Rp 40M</option>
            </select>
          </div>

          <!-- Beds -->
          <div class="filter-group-item">
            <label class="filter-label">Kamar Tidur</label>
            <select v-model="selectedBeds" class="filter-select">
              <option value="">Semua</option>
              <option value="3">3 Kamar</option>
              <option value="4">4 Kamar</option>
              <option value="5+">5+ Kamar</option>
            </select>
          </div>
        </div>

        <!-- Reset Button -->
        <div class="filter-meta">
          <p class="results-count">Menampilkan <strong>{{ filteredProperties.length }}</strong> Properti Premium</p>
          <button @click="searchQuery = ''; selectedLocation = ''; selectedType = ''; selectedPriceRange = ''; selectedBeds = '';" class="btn-clear">
            Reset Semua Filter
          </button>
        </div>
      </div>
    </section>

    <!-- Properties Grid Section -->
    <section class="section-padding container">
      <div v-if="filteredProperties.length > 0" class="grid-3">
        <div v-for="prop in filteredProperties" :key="prop.id" class="card property-card animate-fade-in-up">
          <div class="property-img-container">
            <img :src="prop.image" :alt="prop.title" class="property-image" />
            <div class="property-tag-badge">{{ prop.tag }}</div>
            <div class="property-type-badge">{{ prop.type }}</div>
          </div>
          
          <div class="property-details">
            <div class="property-loc">
              <MapPin :size="16" class="text-accent" />
              <span>{{ prop.area }}</span>
            </div>
            <h3 class="property-title">{{ prop.title }}</h3>
            <p class="property-price">{{ prop.price }}</p>
            
            <div class="property-specs">
              <span class="spec-item"><BedDouble :size="18" /> {{ prop.beds }} Kamar</span>
              <span class="spec-item"><Bath :size="18" /> {{ prop.baths }} Mandi</span>
              <span class="spec-item"><Maximize :size="18" /> {{ prop.size }}</span>
            </div>
            
            <button @click="openDetailsModal(prop)" class="btn btn-primary w-full">
              Lihat Detail Properti
            </button>
          </div>
        </div>
      </div>

      <!-- Empty State -->
      <div v-else class="empty-state-box card glass animate-fade-in-up">
        <Search :size="48" class="text-accent" />
        <h3>Tidak Ada Properti yang Cocok</h3>
        <p>Silakan sesuaikan filter pencarian Anda atau gunakan kata kunci pencarian lainnya.</p>
        <button @click="searchQuery = ''; selectedLocation = ''; selectedType = ''; selectedPriceRange = ''; selectedBeds = '';" class="btn btn-primary">
          Tampilkan Semua Properti
        </button>
      </div>
    </section>

    <!-- Detail Modal Component (Glassmorphism Modal) -->
    <Transition name="fade">
      <div v-if="isModalOpen && selectedPropDetails" class="modal-overlay" @click="closeDetailsModal">
        <div class="modal-card glass" @click.stop>
          <button class="modal-close-btn" @click="closeDetailsModal" aria-label="Tutup Detail">
            <X :size="24" />
          </button>

          <div class="modal-layout">
            <!-- Modal Left: Image -->
            <div class="modal-image-side">
              <img :src="selectedPropDetails.image" :alt="selectedPropDetails.title" class="modal-main-img" />
              <div class="modal-badges">
                <span class="badge-luxury">{{ selectedPropDetails.tag }}</span>
                <span class="property-type-badge">{{ selectedPropDetails.type }}</span>
              </div>
            </div>

            <!-- Modal Right: Specs & Action -->
            <div class="modal-info-side">
              <span class="modal-sub">{{ selectedPropDetails.type }} Mewah</span>
              <h2 class="modal-title">{{ selectedPropDetails.title }}</h2>
              
              <div class="modal-location">
                <MapPin :size="18" class="text-accent" />
                <span>{{ selectedPropDetails.area }}</span>
              </div>

              <div class="modal-price-box">
                <span class="price-lbl">Harga Penawaran</span>
                <span class="price-val text-gradient">{{ selectedPropDetails.price }}</span>
              </div>

              <div class="modal-specs-grid">
                <div class="modal-spec-cell">
                  <span class="spec-cell-lbl">Kamar Tidur</span>
                  <span class="spec-cell-val"><BedDouble :size="16" /> {{ selectedPropDetails.beds }} Bed</span>
                </div>
                <div class="modal-spec-cell">
                  <span class="spec-cell-lbl">Kamar Mandi</span>
                  <span class="spec-cell-val"><Bath :size="16" /> {{ selectedPropDetails.baths }} Bath</span>
                </div>
                <div class="modal-spec-cell">
                  <span class="spec-cell-lbl">Luas Bangunan</span>
                  <span class="spec-cell-val"><Maximize :size="16" /> {{ selectedPropDetails.size }}</span>
                </div>
              </div>

              <div class="modal-desc-box">
                <h4 class="modal-section-title">Deskripsi Properti</h4>
                <p>{{ selectedPropDetails.desc }}</p>
              </div>

              <div class="modal-features-box">
                <h4 class="modal-section-title">Fasilitas Utama</h4>
                <ul class="features-list">
                  <li v-for="(feat, idx) in selectedPropDetails.features" :key="idx">
                    <CheckCircle :size="16" class="feature-icon" /> {{ feat }}
                  </li>
                </ul>
              </div>

              <div class="modal-actions">
                <a :href="`https://wa.me/622189007654?text=Halo%20LuxeTerra,%20saya%20tertarik%20dengan%20properti%20${encodeURIComponent(selectedPropDetails.title)}`" target="_blank" class="btn btn-accent modal-cta-btn">
                  <Phone :size="18" /> Hubungi Konsultan Ahli (WhatsApp)
                </a>
                <a href="mailto:info@luxeterra.com" class="btn btn-outline modal-cta-btn">
                  <Mail :size="18" /> Email Penawaran Resmi
                </a>
              </div>
            </div>
          </div>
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
  background-image: url('https://images.unsplash.com/photo-1600585154526-990dced4db0d?auto=format&fit=crop&w=1920&q=80');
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

/* Filters Card */
.filters-section {
  margin-top: -60px;
  position: relative;
  z-index: 20;
}

.filters-card {
  padding: 2rem;
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-xl);
}

.filters-grid {
  display: grid;
  grid-template-columns: 1.2fr 1fr 1fr 1fr 0.8fr;
  gap: 1.5rem;
}

@media (max-width: 991px) {
  .filters-grid {
    grid-template-columns: 1fr 1fr;
    gap: 1.25rem;
  }
}

@media (max-width: 576px) {
  .filters-grid {
    grid-template-columns: 1fr;
  }
}

.filter-group-item {
  display: flex;
  flex-direction: column;
  text-align: left;
}

.filter-label {
  font-size: 0.8rem;
  font-weight: 700;
  color: var(--color-primary);
  margin-bottom: 0.5rem;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.input-icon-wrapper {
  position: relative;
  display: flex;
  align-items: center;
}

.input-icon {
  position: absolute;
  left: 1rem;
  color: var(--color-text-muted);
}

.filter-input {
  width: 100%;
  padding: 0.75rem 1rem 0.75rem 2.5rem;
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  font-weight: 500;
  font-size: 0.9rem;
  color: var(--color-text-dark);
  transition: var(--transition-fast);
}

.filter-input:focus, .filter-select:focus {
  border-color: var(--color-accent);
  box-shadow: 0 0 0 3px rgba(197, 168, 128, 0.1);
  background-color: var(--color-bg-white);
}

.filter-select {
  width: 100%;
  padding: 0.75rem 1rem;
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  font-weight: 500;
  font-size: 0.9rem;
  color: var(--color-text-dark);
  background-color: var(--color-bg-white);
  cursor: pointer;
  transition: var(--transition-fast);
}

.filter-meta {
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-top: 1px solid rgba(226, 232, 240, 0.6);
  padding-top: 1.25rem;
  margin-top: 1.5rem;
}

@media (max-width: 576px) {
  .filter-meta {
    flex-direction: column;
    gap: 1rem;
    align-items: flex-start;
  }
}

.results-count {
  font-size: 0.9rem;
  color: var(--color-text-muted);
}

.results-count strong {
  color: var(--color-primary);
}

.btn-clear {
  background: none;
  border: none;
  color: var(--color-accent-hover);
  font-weight: 700;
  font-size: 0.85rem;
  cursor: pointer;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  transition: var(--transition-fast);
}

.btn-clear:hover {
  color: var(--color-primary);
  text-decoration: underline;
}

/* Empty State */
.empty-state-box {
  padding: 4rem;
  text-align: center;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1.25rem;
  max-width: 600px;
  margin: 0 auto;
}

.empty-state-box h3 {
  font-size: 1.5rem;
  color: var(--color-primary);
}

.empty-state-box p {
  color: var(--color-text-muted);
  font-size: 0.95rem;
}

/* Modal Styling */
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
  overflow-y: auto;
}

@media (max-width: 768px) {
  .modal-overlay {
    padding: 1rem;
  }
}

.modal-card {
  width: 100%;
  max-width: 1100px;
  max-height: 90vh;
  border-radius: var(--radius-lg);
  box-shadow: 0 40px 80px rgba(0, 0, 0, 0.4);
  position: relative;
  overflow-y: auto;
  padding: 3rem;
  animation: modalScale 0.4s cubic-bezier(0.16, 1, 0.3, 1);
}

@media (max-width: 768px) {
  .modal-card {
    padding: 2rem 1.25rem;
    max-height: 95vh;
  }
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

.modal-close-btn {
  position: absolute;
  top: 1.5rem;
  right: 1.5rem;
  background-color: rgba(11, 19, 43, 0.05);
  border: 1px solid rgba(11, 19, 43, 0.1);
  color: var(--color-primary);
  width: 40px;
  height: 40px;
  border-radius: var(--radius-full);
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  z-index: 10;
  transition: var(--transition-fast);
}

.modal-close-btn:hover {
  background-color: var(--color-primary);
  color: var(--color-text-light);
  transform: rotate(90deg);
}

.modal-layout {
  display: grid;
  grid-template-columns: 1fr 1.2fr;
  gap: 3.5rem;
}

@media (max-width: 991px) {
  .modal-layout {
    grid-template-columns: 1fr;
    gap: 2rem;
  }
}

.modal-image-side {
  position: relative;
  border-radius: var(--radius-md);
  overflow: hidden;
  height: 450px;
  background-color: var(--color-primary);
}

@media (max-width: 576px) {
  .modal-image-side {
    height: 250px;
  }
}

.modal-main-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.modal-badges {
  position: absolute;
  top: 1.5rem;
  left: 1.5rem;
  display: flex;
  gap: 0.75rem;
}

.modal-info-side {
  text-align: left;
}

.modal-sub {
  color: var(--color-accent);
  font-size: 0.85rem;
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 2px;
  display: block;
  margin-bottom: 0.5rem;
}

.modal-title {
  font-size: 2rem;
  color: var(--color-primary);
  margin-bottom: 0.75rem;
}

.modal-location {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  font-weight: 600;
  color: var(--color-text-muted);
  margin-bottom: 1.5rem;
}

.modal-price-box {
  background-color: rgba(197, 168, 128, 0.08);
  border: 1px solid rgba(197, 168, 128, 0.2);
  padding: 1.25rem 1.75rem;
  border-radius: var(--radius-md);
  margin-bottom: 2rem;
  display: flex;
  flex-direction: column;
}

.price-lbl {
  font-size: 0.8rem;
  color: var(--color-text-muted);
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.price-val {
  font-size: 2.25rem;
  font-weight: 800;
}

.modal-specs-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
  margin-bottom: 2rem;
}

.modal-spec-cell {
  background-color: var(--color-bg-light);
  border: 1px solid var(--color-border);
  padding: 1rem;
  border-radius: var(--radius-md);
  text-align: center;
}

.spec-cell-lbl {
  font-size: 0.75rem;
  color: var(--color-text-muted);
  display: block;
  margin-bottom: 0.25rem;
  font-weight: 600;
}

.spec-cell-val {
  font-size: 1rem;
  font-weight: 700;
  color: var(--color-primary);
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.4rem;
}

.modal-section-title {
  font-size: 1.1rem;
  font-weight: 700;
  color: var(--color-primary);
  margin-bottom: 0.75rem;
  border-bottom: 1.5px solid var(--color-border);
  padding-bottom: 0.5rem;
}

.modal-desc-box {
  margin-bottom: 2rem;
  color: var(--color-text-dark);
  font-size: 0.95rem;
}

.modal-features-box {
  margin-bottom: 2.5rem;
}

.features-list {
  list-style: none;
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 0.75rem;
}

@media (max-width: 576px) {
  .features-list {
    grid-template-columns: 1fr;
  }
}

.features-list li {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.9rem;
  color: var(--color-text-dark);
  font-weight: 500;
}

.feature-icon {
  color: var(--color-success);
}

.modal-actions {
  display: flex;
  gap: 1.25rem;
}

@media (max-width: 576px) {
  .modal-actions {
    flex-direction: column;
  }
}

.modal-cta-btn {
  flex: 1;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 1rem 1.5rem;
}

/* Transitions */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
