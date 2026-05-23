<script setup>
import { ref } from 'vue'
import { Landmark, Compass, Key, LineChart, Shield, Palette, CheckCircle, ArrowRight, MessageSquare, ShieldCheck, HeartHandshake } from '@lucide/vue'

const services = ref([
  {
    icon: Compass,
    title: 'Pembelian & Kurasi Properti',
    desc: 'Kami mendengarkan aspirasi hunian Anda secara mendalam, menyaring listing pasar, dan mengamankan properti terbaik dengan negosiasi tingkat tinggi.',
    details: [
      'Akses eksklusif properti Off-Market (tidak terpublikasi)',
      'Laporan analisis komparatif harga (CMA) mendalam',
      'Pendampingan visit lokasi pribadi dengan fasilitas VIP transport'
    ]
  },
  {
    icon: Landmark,
    title: 'Penjualan & Pemasaran Eksklusif',
    desc: 'Memasarkan properti Anda dengan strategi pemasaran terpadu berskala internasional untuk mencapai nilai optimal dalam waktu yang efisien.',
    details: [
      'Foto & video profesional menggunakan kamera sinema & drone 4K',
      'Kampanye digital tertarget ke audiens dengan High-Net-Worth (HNWI)',
      'Eksposure properti di pameran luxury nasional & regional'
    ]
  },
  {
    icon: Key,
    title: 'Manajemen Properti & Sewa',
    desc: 'Layanan manajemen properti menyeluruh untuk menjaga kondisi fisik aset Anda sekaligus memaksimalkan rental yield (imbal hasil sewa).',
    details: [
      'Penyaringan ketat calon penyewa premium / ekspatriat',
      'Pemeliharaan teknis & pembersihan rutin berkala',
      'Pengurusan laporan keuangan bulanan & pembayaran pajak sewa'
    ]
  },
  {
    icon: LineChart,
    title: 'Penilaian Aset & Studi Kelayakan',
    desc: 'Menyajikan penilaian properti yang akurat berdasarkan metodologi ilmiah dan tren historis pasar real estate terkini.',
    details: [
      'Studi kelayakan proyek investasi (Feasibility Study)',
      'Penilaian aset resmi untuk keperluan perpajakan / perbankan',
      'Proyeksi ROI sewa & Capital Gain jangka panjang'
    ]
  },
  {
    icon: Shield,
    title: 'Legalitas & Konsultasi Hukum',
    desc: 'Tim legal internal kami mengawal setiap tahapan transaksi untuk menjamin keamanan hukum mutlak bagi pembeli maupun penjual.',
    details: [
      'Pemeriksaan komprehensif keaslian sertifikat & IMB (Due Diligence)',
      'Pengurusan perpindahan hak atas tanah (BPHTB, PPH, AJB)',
      'Penyusunan draf kontrak perjanjian sewa/jual beli kustom'
    ]
  },
  {
    icon: Palette,
    title: 'Luxury Home Staging & Interior',
    desc: 'Membantu pemilik properti mendesain ulang interior agar menarik perhatian pembeli premium kelas atas dengan estetika modern.',
    details: [
      'Konsultasi penataan perabotan estetis (Home Staging)',
      'Rekomendasi arsitek & vendor konstruksi interior bersertifikat',
      'Peningkatan nilai jual visual properti hingga 15-20%'
    ]
  }
])

const steps = [
  {
    number: '01',
    title: 'Konsultasi Perdana',
    desc: 'Diskusi privat untuk mendefinisikan kriteria hunian, anggaran investasi, dan jadwal waktu Anda.'
  },
  {
    number: '02',
    title: 'Kurasi Portofolio',
    desc: 'Kami menyajikan portofolio terkurasi eksklusif yang disesuaikan khusus untuk kenyamanan Anda.'
  },
  {
    number: '03',
    title: 'Negosiasi & Legalitas',
    desc: 'Proses negosiasi terpercaya diikuti dengan pemeriksaan kelengkapan dokumen hukum secara ketat.'
  },
  {
    number: '04',
    title: 'Serah Terima Kunci',
    desc: 'Penyelesaian serah terima kepemilikan dan penyambutan Anda di hunian mahakarya baru Anda.'
  }
]
</script>

<template>
  <div class="services-view">
    <!-- Banner -->
    <section class="page-banner">
      <div class="banner-overlay"></div>
      <div class="container banner-content animate-fade-in-up">
        <span class="banner-subtitle">LAYANAN INTEGRAL</span>
        <h1 class="banner-title text-gradient">Layanan Real Estate Premium</h1>
        <p class="banner-desc">Kami memberikan pendampingan personal berstandar tinggi di setiap langkah perjalanan real estate Anda.</p>
      </div>
    </section>

    <!-- Services Grid -->
    <section class="section-padding container">
      <div class="section-header">
        <span class="subtitle">APA YANG KAMI LAKUKAN</span>
        <h2 class="title text-gradient">Solusi Properti Komprehensif</h2>
        <p class="desc">Setiap layanan didukung oleh para pakar di bidangnya untuk memberikan hasil transaksi terbaik yang aman dan menguntungkan.</p>
      </div>

      <div class="grid-3">
        <div v-for="(svc, idx) in services" :key="idx" class="card service-card animate-fade-in-up">
          <div class="service-header-row">
            <div class="service-icon-box">
              <component :is="svc.icon" class="service-icon" :size="26" />
            </div>
            <h3 class="service-title">{{ svc.title }}</h3>
          </div>
          <p class="service-desc">{{ svc.desc }}</p>
          
          <ul class="service-features-list">
            <li v-for="(feat, fIdx) in svc.details" :key="fIdx">
              <CheckCircle :size="16" class="text-accent" />
              <span>{{ feat }}</span>
            </li>
          </ul>
        </div>
      </div>
    </section>

    <!-- Interactive Workflow Process -->
    <section class="process-section section-padding">
      <div class="container">
        <div class="section-header">
          <span class="subtitle">ALUR KERJA KAMI</span>
          <h2 class="title text-white">4 Langkah Menuju Transaksi Sempurna</h2>
          <p class="desc text-muted-light">Kami menyederhanakan kompleksitas transaksi properti premium agar Anda dapat menikmati perjalanannya dengan tenang.</p>
        </div>

        <div class="process-grid">
          <div v-for="(step, idx) in steps" :key="idx" class="process-card glass-dark animate-fade-in-up">
            <span class="process-num text-gradient">{{ step.number }}</span>
            <h3 class="process-title">{{ step.title }}</h3>
            <p class="process-desc">{{ step.desc }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Trust banner -->
    <section class="trust-banner section-padding container">
      <div class="trust-card glass animate-fade-in-up">
        <div class="trust-content">
          <h2 class="trust-title text-gradient">Siap Memulai Langkah Pertama Anda?</h2>
          <p class="trust-desc">
            Konsultan senior kami selalu tersedia untuk mendiskusikan kebutuhan investasi Anda. Kami menjaga kerahasiaan penuh atas semua diskusi strategis.
          </p>
          <div class="trust-features">
            <span class="trust-badge"><ShieldCheck :size="18" /> Kerahasiaan Terjamin</span>
            <span class="trust-badge"><MessageSquare :size="18" /> Respon Cepat 24 Jam</span>
            <span class="trust-badge"><HeartHandshake :size="18" /> Bebas Biaya Awal</span>
          </div>
        </div>
        <div class="trust-action">
          <router-link to="/contact" class="btn btn-primary btn-lg w-full">
            Jadwalkan Konsultasi Privat <ArrowRight :size="18" />
          </router-link>
        </div>
      </div>
    </section>
  </div>
</template>

<style scoped>
/* Page Banner */
.page-banner {
  position: relative;
  height: 400px;
  background-image: url('https://images.unsplash.com/photo-1600607687920-4e2a09cf159d?auto=format&fit=crop&w=1920&q=80');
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

/* Service Cards */
.service-card {
  padding: 2.5rem;
  text-align: left;
  display: flex;
  flex-direction: column;
  height: 100%;
}

.service-header-row {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 1.25rem;
}

.service-icon-box {
  width: 50px;
  height: 50px;
  border-radius: 12px;
  background-color: rgba(197, 168, 128, 0.12);
  border: 1px solid rgba(197, 168, 128, 0.25);
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  transition: var(--transition-smooth);
}

.service-card:hover .service-icon-box {
  background-color: var(--color-accent);
  box-shadow: 0 8px 20px rgba(197, 168, 128, 0.25);
}

.service-icon {
  color: var(--color-accent);
  transition: var(--transition-smooth);
}

.service-card:hover .service-icon {
  color: var(--color-primary);
}

.service-title {
  font-size: 1.2rem;
  color: var(--color-primary);
  line-height: 1.3;
}

.service-desc {
  color: var(--color-text-muted);
  font-size: 0.95rem;
  line-height: 1.6;
  margin-bottom: 1.5rem;
}

.service-features-list {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  margin-top: auto;
  border-top: 1px solid var(--color-border);
  padding-top: 1.25rem;
}

.service-features-list li {
  display: flex;
  gap: 0.5rem;
  font-size: 0.85rem;
  color: var(--color-text-dark);
  font-weight: 600;
  line-height: 1.4;
}

.service-features-list li span {
  flex: 1;
}

/* Process Section */
.process-section {
  background-color: var(--color-primary);
  background-image: radial-gradient(circle at 90% 10%, rgba(197, 168, 128, 0.04) 0%, transparent 50%);
}

.text-white {
  color: var(--color-text-light);
}

.text-muted-light {
  color: rgba(248, 250, 252, 0.6);
}

.process-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 2rem;
}

@media (max-width: 991px) {
  .process-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 576px) {
  .process-grid {
    grid-template-columns: 1fr;
  }
}

.process-card {
  padding: 2.5rem 2rem;
  border-radius: var(--radius-md);
  text-align: left;
  position: relative;
  height: 100%;
}

.process-num {
  font-size: 3rem;
  font-weight: 800;
  line-height: 1;
  display: block;
  margin-bottom: 1rem;
}

.process-title {
  color: var(--color-text-light);
  font-size: 1.25rem;
  margin-bottom: 0.75rem;
  font-weight: 700;
}

.process-desc {
  color: rgba(248, 250, 252, 0.65);
  font-size: 0.9rem;
  line-height: 1.6;
}

/* Trust Banner */
.trust-banner {
  padding-top: 4rem;
  padding-bottom: 6rem;
}

.trust-card {
  padding: 3.5rem;
  border-radius: var(--radius-lg);
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 4rem;
  box-shadow: var(--shadow-xl);
}

@media (max-width: 991px) {
  .trust-card {
    flex-direction: column;
    padding: 3rem 2rem;
    gap: 2.5rem;
    text-align: center;
  }
}

.trust-content {
  text-align: left;
  flex: 1;
}

@media (max-width: 991px) {
  .trust-content {
    text-align: center;
  }
}

.trust-title {
  font-size: 2rem;
  margin-bottom: 1rem;
}

.trust-desc {
  color: var(--color-text-muted);
  font-size: 1.05rem;
  line-height: 1.6;
  margin-bottom: 1.5rem;
}

.trust-features {
  display: flex;
  gap: 1.5rem;
  flex-wrap: wrap;
}

@media (max-width: 991px) {
  .trust-features {
    justify-content: center;
  }
}

.trust-badge {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  font-size: 0.85rem;
  font-weight: 700;
  color: var(--color-primary);
  background-color: rgba(11, 19, 43, 0.05);
  padding: 0.4rem 0.85rem;
  border-radius: var(--radius-sm);
  border: 1px solid rgba(11, 19, 43, 0.08);
}

.trust-action {
  flex-shrink: 0;
  width: 320px;
}

@media (max-width: 576px) {
  .trust-action {
    width: 100%;
  }
}
</style>
