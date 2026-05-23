<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import { Search, MapPin, Home, DollarSign, ArrowRight, Star, Award, ShieldCheck, TrendingUp, Users, BedDouble, Bath, Maximize } from '@lucide/vue'

const router = useRouter()

// Mock Search Filters
const filterLocation = ref('')
const filterType = ref('')
const filterPrice = ref('')

const searchProperties = () => {
  // Navigate to properties page with query parameters
  router.push({
    path: '/properties',
    query: {
      location: filterLocation.value,
      type: filterType.value,
      price: filterPrice.value
    }
  })
}

// Curated Luxury Properties Mock Data
const featuredProperties = ref([
  {
    id: 1,
    title: 'The Royal Penthouse SCBD',
    type: 'Penthouse',
    location: 'Senopati, Jakarta Selatan',
    price: 'Rp 24,5 Milyar',
    beds: 4,
    baths: 4,
    size: '320 m²',
    tag: 'Exclusive Listing',
    image: 'https://images.unsplash.com/photo-1512917774080-9991f1c4c750?auto=format&fit=crop&w=800&q=80'
  },
  {
    id: 2,
    title: 'Amarta Hills Tropical Villa',
    type: 'Villa',
    location: 'Uluwatu, Bali',
    price: 'Rp 18,9 Milyar',
    beds: 5,
    baths: 6,
    size: '450 m²',
    tag: 'Hot Investment',
    image: 'https://images.unsplash.com/photo-1613977257363-707ba9348227?auto=format&fit=crop&w=800&q=80'
  },
  {
    id: 3,
    title: 'Menteng Executive Residence',
    type: 'Rumah',
    location: 'Menteng, Jakarta Pusat',
    price: 'Rp 45,0 Milyar',
    beds: 6,
    baths: 7,
    size: '600 m²',
    tag: 'Heritage Luxury',
    image: 'https://images.unsplash.com/photo-1600585154340-be6161a56a0c?auto=format&fit=crop&w=800&q=80'
  }
])

const advantages = [
  {
    icon: Award,
    title: 'Reputasi Internasional',
    desc: 'Melayani lebih dari 1,200 transaksi premium dengan nilai kepuasan nasabah mencapai 99.4%.'
  },
  {
    icon: ShieldCheck,
    title: 'Legalitas & Keamanan 100%',
    desc: 'Setiap berkas hukum dan perizinan diteliti secara komprehensif oleh tim legal internal kami.'
  },
  {
    icon: TrendingUp,
    title: 'Analisis Proyeksi Investasi',
    desc: 'Memberikan laporan mendalam mengenai capital gain dan yield tahunan untuk setiap investasi Anda.'
  },
  {
    icon: Users,
    title: 'Konsultan Pribadi Dedikatif',
    desc: 'Satu agen khusus akan ditugaskan untuk mendampingi Anda di setiap proses pencarian hingga serah terima.'
  }
]

const testimonials = ref([
  {
    name: 'Alexander Wibowo',
    role: 'CEO & Investor Properti',
    comment: 'LuxeTerra memberikan pengalaman transaksi properti termulus yang pernah saya rasakan. Pengetahuan mendalam mereka tentang area SCBD membantu saya mendapatkan penthouse impian dalam waktu singkat.',
    rating: 5
  },
  {
    name: 'dr. Sarah Hutagalung',
    role: 'Praktisi Medis',
    comment: 'Sebagai pembeli rumah pertama kali di segmen luxury, saya sangat terbantu dengan transparansi hukum LuxeTerra. Mereka menjelaskan setiap aspek legal dengan sabar dan detail.',
    rating: 5
  }
])
</script>

<template>
  <div class="home-view">
    <!-- Premium Hero Section -->
    <section class="hero-section">
      <div class="hero-background"></div>
      <div class="hero-overlay"></div>
      
      <div class="container hero-content animate-fade-in-up">
        <span class="hero-subtitle">WELCOME TO LUXETERRA PREMIUM</span>
        <h1 class="hero-title">Temukan Mahakarya Hunian <br><span class="text-accent">Eksklusif & Mewah</span> Anda</h1>
        <p class="hero-desc">
          Portofolio terkurasi dari properti ultra-luxury di lokasi paling prestisius di Indonesia. Didesain untuk Anda yang menghargai keindahan estetika dan kenyamanan tiada tara.
        </p>

        <!-- Search Form Component (Glassmorphism) -->
        <div class="search-box glass">
          <div class="search-grid">
            <div class="search-field">
              <label class="search-label"><MapPin :size="16" class="lbl-icon" /> Lokasi</label>
              <select v-model="filterLocation" class="search-select">
                <option value="">Semua Lokasi</option>
                <option value="Jakarta Selatan">Jakarta Selatan</option>
                <option value="Jakarta Pusat">Jakarta Pusat</option>
                <option value="Bali">Bali</option>
                <option value="Bandung">Bandung</option>
              </select>
            </div>
            
            <div class="search-field border-left">
              <label class="search-label"><Home :size="16" class="lbl-icon" /> Tipe Properti</label>
              <select v-model="filterType" class="search-select">
                <option value="">Semua Tipe</option>
                <option value="Penthouse">Penthouse</option>
                <option value="Villa">Villa</option>
                <option value="Rumah">Rumah Cluster</option>
                <option value="Apartemen">Apartemen Eksklusif</option>
              </select>
            </div>

            <div class="search-field border-left">
              <label class="search-label"><DollarSign :size="16" class="lbl-icon" /> Kisaran Harga</label>
              <select v-model="filterPrice" class="search-select">
                <option value="">Semua Harga</option>
                <option value="10-20">Rp 10M - Rp 20M</option>
                <option value="20-40">Rp 20M - Rp 40M</option>
                <option value="40+">Di atas Rp 40M</option>
              </select>
            </div>

            <div class="search-action">
              <button @click="searchProperties" class="btn btn-accent btn-search w-full">
                <Search :size="18" /> Cari Properti
              </button>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Company Stats bar -->
    <section class="stats-section">
      <div class="container stats-grid glass">
        <div class="stat-item">
          <span class="stat-number">12+</span>
          <span class="stat-label">Tahun Pengalaman</span>
        </div>
        <div class="stat-divider"></div>
        <div class="stat-item">
          <span class="stat-number">1.2K+</span>
          <span class="stat-label">Properti Terjual</span>
        </div>
        <div class="stat-divider"></div>
        <div class="stat-item">
          <span class="stat-number">99.4%</span>
          <span class="stat-label">Kepuasan Klien</span>
        </div>
        <div class="stat-divider"></div>
        <div class="stat-item">
          <span class="stat-number">Rp 15T+</span>
          <span class="stat-label">Total Transaksi</span>
        </div>
      </div>
    </section>

    <!-- Featured Properties Section -->
    <section class="section-padding">
      <div class="container">
        <div class="section-header">
          <span class="subtitle">TERKURASI UNTUK ANDA</span>
          <h2 class="title text-gradient">Properti Unggulan Pilihan</h2>
          <p class="desc">
            Jelajahi koleksi hunian mewah terpopuler kami yang baru saja ditambahkan di pasar properti eksklusif.
          </p>
        </div>

        <div class="grid-3">
          <div v-for="prop in featuredProperties" :key="prop.id" class="card property-card">
            <div class="property-img-container">
              <img :src="prop.image" :alt="prop.title" class="property-image" />
              <div class="property-tag-badge">{{ prop.tag }}</div>
              <div class="property-type-badge">{{ prop.type }}</div>
            </div>
            
            <div class="property-details">
              <div class="property-loc">
                <MapPin :size="16" class="text-accent" />
                <span>{{ prop.location }}</span>
              </div>
              <h3 class="property-title">{{ prop.title }}</h3>
              <p class="property-price">{{ prop.price }}</p>
              
              <div class="property-specs">
                <span class="spec-item"><BedDouble :size="18" /> {{ prop.beds }} Bed</span>
                <span class="spec-item"><Bath :size="18" /> {{ prop.baths }} Bath</span>
                <span class="spec-item"><Maximize :size="18" /> {{ prop.size }}</span>
              </div>
              
              <router-link :to="`/properties?id=${prop.id}`" class="btn btn-outline w-full property-btn">
                Lihat Detail Properti <ArrowRight :size="16" />
              </router-link>
            </div>
          </div>
        </div>

        <div class="view-all-container">
          <router-link to="/properties" class="btn btn-primary">
            Lihat Semua Koleksi Properti <ArrowRight :size="18" />
          </router-link>
        </div>
      </div>
    </section>

    <!-- Advantages / Why Us Section -->
    <section class="advantages-section section-padding">
      <div class="container">
        <div class="section-header">
          <span class="subtitle">MENGAPA LUXETERRA</span>
          <h2 class="title text-white">Standar Layanan Real Estate Tertinggi</h2>
          <p class="desc text-muted-light">
            Kami menggabungkan profesionalisme lokal dengan relasi global untuk memberikan hasil pencarian properti terbaik.
          </p>
        </div>

        <div class="grid-4">
          <div v-for="(adv, idx) in advantages" :key="idx" class="adv-card glass-dark">
            <div class="adv-icon-box">
              <component :is="adv.icon" class="adv-icon" :size="28" />
            </div>
            <h3 class="adv-title">{{ adv.title }}</h3>
            <p class="adv-desc">{{ adv.desc }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Testimonials Section -->
    <section class="section-padding">
      <div class="container">
        <div class="section-header">
          <span class="subtitle">TESTIMONI KLIEN</span>
          <h2 class="title text-gradient">Apa Kata Kolektor Properti Kami</h2>
          <p class="desc">
            Ulasan jujur dari pengusaha, ekspatriat, dan keluarga terhormat yang telah mempercayakan transaksi hunian mereka kepada kami.
          </p>
        </div>

        <div class="grid-2">
          <div v-for="(testi, idx) in testimonials" :key="idx" class="card testimonial-card">
            <div class="rating-stars">
              <Star v-for="star in testi.rating" :key="star" class="star-active" :size="18" />
            </div>
            <p class="testimonial-comment">"{{ testi.comment }}"</p>
            <div class="testimonial-user">
              <div class="user-avatar-placeholder">
                {{ testi.name.charAt(0) }}
              </div>
              <div class="user-info">
                <h4 class="user-name">{{ testi.name }}</h4>
                <span class="user-role">{{ testi.role }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Call to Action (CTA) Section -->
    <section class="cta-section section-padding">
      <div class="container">
        <div class="cta-card glass-dark">
          <div class="cta-text">
            <h2 class="cta-title">Ingin Memasarkan Properti Premium Anda?</h2>
            <p class="cta-desc">
              LuxeTerra memiliki akses langsung ke jaringan pembeli elit dan investor potensial tingkat nasional maupun internasional. Hubungi tim representasi eksklusif kami hari ini.
            </p>
          </div>
          <div class="cta-buttons">
            <router-link to="/contact" class="btn btn-accent btn-lg">Titip Jual Properti</router-link>
            <router-link to="/services" class="btn btn-outline-white btn-lg">Pelajari Layanan Kami</router-link>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<style scoped>
/* Hero Section Styling */
.hero-section {
  position: relative;
  min-height: 95vh;
  display: flex;
  align-items: center;
  padding-top: 140px;
  padding-bottom: 80px;
  background-color: var(--color-primary);
  overflow: hidden;
}

.hero-background {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-image: url('https://images.unsplash.com/photo-1600607687939-ce8a6c25118c?auto=format&fit=crop&w=1920&q=80');
  background-size: cover;
  background-position: center;
  transform: scale(1.05);
  transition: transform 10s ease;
}

.hero-section:hover .hero-background {
  transform: scale(1);
}

.hero-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(to bottom, rgba(11, 19, 43, 0.8) 0%, rgba(11, 19, 43, 0.9) 100%);
}

.hero-content {
  position: relative;
  z-index: 10;
  text-align: center;
}

.hero-subtitle {
  font-size: 0.9rem;
  font-weight: 800;
  letter-spacing: 3px;
  color: var(--color-accent);
  margin-bottom: 1.5rem;
  display: block;
}

.hero-title {
  font-size: 3.5rem;
  color: var(--color-text-light);
  line-height: 1.2;
  margin-bottom: 1.5rem;
  letter-spacing: -1px;
}

@media (max-width: 768px) {
  .hero-title {
    font-size: 2.25rem;
  }
}

.hero-desc {
  max-width: 750px;
  margin: 0 auto 3.5rem;
  color: rgba(248, 250, 252, 0.8);
  font-size: 1.15rem;
  line-height: 1.7;
}

/* Glassmorphic Search Box */
.search-box {
  max-width: 1000px;
  margin: 0 auto;
  padding: 1.75rem;
  border-radius: var(--radius-lg);
  box-shadow: 0 30px 60px -15px rgba(0, 0, 0, 0.3);
}

.search-grid {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr 0.8fr;
  gap: 1.5rem;
  align-items: center;
}

@media (max-width: 991px) {
  .search-grid {
    grid-template-columns: 1fr 1fr;
    gap: 1.25rem;
  }
}

@media (max-width: 576px) {
  .search-grid {
    grid-template-columns: 1fr;
    gap: 1rem;
  }
}

.search-field {
  display: flex;
  flex-direction: column;
  text-align: left;
}

.border-left {
  border-left: 1px solid rgba(255, 255, 255, 0.15);
  padding-left: 1.5rem;
}

@media (max-width: 991px) {
  .border-left {
    border-left: none;
    padding-left: 0;
  }
}

.search-label {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  font-size: 0.85rem;
  font-weight: 700;
  color: var(--color-accent);
  margin-bottom: 0.5rem;
}

.lbl-icon {
  opacity: 0.8;
}

.search-select {
  background: transparent;
  border: none;
  color: var(--color-text-light);
  font-size: 1rem;
  font-weight: 600;
  padding: 0.4rem 0;
  width: 100%;
  cursor: pointer;
}

.search-select option {
  background-color: var(--color-primary);
  color: var(--color-text-light);
  padding: 0.5rem;
}

.btn-search {
  padding: 0.95rem 1.5rem;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
}

/* Stats Section */
.stats-section {
  position: relative;
  margin-top: -50px;
  z-index: 20;
}

.stats-grid {
  display: flex;
  align-items: center;
  justify-content: space-around;
  padding: 2.25rem;
  border-radius: var(--radius-md);
  box-shadow: var(--shadow-xl);
}

@media (max-width: 768px) {
  .stats-grid {
    flex-direction: column;
    gap: 2rem;
    text-align: center;
  }
  .stat-divider {
    display: none;
  }
}

.stat-item {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
  align-items: center;
}

.stat-number {
  font-size: 2.25rem;
  font-weight: 800;
  color: var(--color-primary);
  line-height: 1.1;
  background: linear-gradient(135deg, var(--color-primary) 50%, var(--color-accent) 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.stat-label {
  font-size: 0.85rem;
  font-weight: 600;
  color: var(--color-text-muted);
  text-transform: uppercase;
  letter-spacing: 1px;
}

.stat-divider {
  width: 1px;
  height: 50px;
  background-color: var(--color-border);
}

/* Property Cards */
.property-card {
  height: 100%;
  display: flex;
  flex-direction: column;
}

.property-img-container {
  position: relative;
  height: 240px;
  overflow: hidden;
  background-color: var(--color-primary);
}

.property-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.8s cubic-bezier(0.16, 1, 0.3, 1);
}

.property-card:hover .property-image {
  transform: scale(1.1) rotate(1deg);
}

.property-tag-badge {
  position: absolute;
  top: 1.25rem;
  left: 1.25rem;
  background: rgba(11, 19, 43, 0.8);
  backdrop-filter: blur(8px);
  color: var(--color-accent);
  border: 1px solid var(--color-accent);
  padding: 0.3rem 0.75rem;
  border-radius: var(--radius-sm);
  font-size: 0.75rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.property-type-badge {
  position: absolute;
  bottom: 1.25rem;
  right: 1.25rem;
  background-color: var(--color-accent);
  color: var(--color-primary);
  padding: 0.25rem 0.6rem;
  border-radius: 4px;
  font-size: 0.75rem;
  font-weight: 700;
}

.property-details {
  padding: 1.75rem;
  display: flex;
  flex-direction: column;
  flex-grow: 1;
}

.property-loc {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  font-size: 0.85rem;
  color: var(--color-text-muted);
  font-weight: 500;
  margin-bottom: 0.75rem;
}

.property-title {
  font-size: 1.25rem;
  font-weight: 700;
  margin-bottom: 0.5rem;
  color: var(--color-primary);
  line-height: 1.4;
}

.property-price {
  font-size: 1.45rem;
  font-weight: 800;
  color: var(--color-primary);
  margin-bottom: 1.25rem;
}

.property-specs {
  display: flex;
  justify-content: space-between;
  border-top: 1px solid var(--color-border);
  padding-top: 1rem;
  margin-bottom: 1.5rem;
  color: var(--color-text-muted);
  font-size: 0.85rem;
  font-weight: 600;
}

.spec-item {
  display: flex;
  align-items: center;
  gap: 0.4rem;
}

.property-btn {
  margin-top: auto;
}

.view-all-container {
  text-align: center;
  margin-top: 3.5rem;
}

/* Why Us Section */
.advantages-section {
  background-color: var(--color-primary);
  position: relative;
  background-image: radial-gradient(circle at 10% 20%, rgba(197, 168, 128, 0.05) 0%, transparent 40%);
}

.text-white {
  color: var(--color-text-light);
}

.text-muted-light {
  color: rgba(248, 250, 252, 0.6);
}

.adv-card {
  padding: 2.25rem;
  border-radius: var(--radius-md);
  text-align: left;
  height: 100%;
  transition: var(--transition-smooth);
}

.adv-card:hover {
  transform: translateY(-5px);
  border-color: var(--color-accent);
}

.adv-icon-box {
  width: 56px;
  height: 56px;
  border-radius: 14px;
  background-color: rgba(197, 168, 128, 0.15);
  border: 1px solid rgba(197, 168, 128, 0.3);
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 1.5rem;
  transition: var(--transition-smooth);
}

.adv-card:hover .adv-icon-box {
  background-color: var(--color-accent);
  box-shadow: 0 8px 20px rgba(197, 168, 128, 0.3);
}

.adv-icon {
  color: var(--color-accent);
  transition: var(--transition-smooth);
}

.adv-card:hover .adv-icon {
  color: var(--color-primary);
}

.adv-title {
  color: var(--color-text-light);
  font-size: 1.15rem;
  font-weight: 700;
  margin-bottom: 0.75rem;
}

.adv-desc {
  color: rgba(248, 250, 252, 0.65);
  font-size: 0.9rem;
  line-height: 1.6;
}

/* Testimonial Section */
.testimonial-card {
  padding: 2.5rem;
  text-align: left;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  gap: 1.5rem;
}

.rating-stars {
  display: flex;
  gap: 0.25rem;
}

.star-active {
  color: #fbbf24;
  fill: #fbbf24;
}

.testimonial-comment {
  font-size: 1.05rem;
  font-style: italic;
  color: var(--color-text-dark);
  line-height: 1.7;
}

.testimonial-user {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.user-avatar-placeholder {
  width: 48px;
  height: 48px;
  border-radius: var(--radius-full);
  background: linear-gradient(135deg, var(--color-primary) 0%, var(--color-secondary) 100%);
  color: var(--color-text-light);
  font-weight: 700;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.1rem;
}

.user-name {
  font-size: 1rem;
  font-weight: 700;
  color: var(--color-primary);
}

.user-role {
  font-size: 0.8rem;
  color: var(--color-text-muted);
}

/* Call to Action */
.cta-section {
  padding-top: 2rem;
  padding-bottom: 6rem;
}

.cta-card {
  padding: 4rem;
  border-radius: var(--radius-lg);
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 4rem;
  box-shadow: var(--shadow-xl);
  background-image: radial-gradient(circle at 90% 80%, rgba(197, 168, 128, 0.08) 0%, transparent 60%);
}

@media (max-width: 991px) {
  .cta-card {
    flex-direction: column;
    padding: 3rem 2rem;
    gap: 2rem;
    text-align: center;
  }
}

.cta-text {
  max-width: 600px;
  text-align: left;
}

@media (max-width: 991px) {
  .cta-text {
    text-align: center;
  }
}

.cta-title {
  color: var(--color-text-light);
  font-size: 2rem;
  margin-bottom: 1rem;
}

.cta-desc {
  color: rgba(248, 250, 252, 0.7);
  font-size: 1.05rem;
  line-height: 1.6;
}

.cta-buttons {
  display: flex;
  gap: 1rem;
  flex-shrink: 0;
}

@media (max-width: 576px) {
  .cta-buttons {
    flex-direction: column;
    width: 100%;
  }
}
</style>
