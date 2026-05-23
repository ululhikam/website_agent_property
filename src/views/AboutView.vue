<script setup>
import { ref } from 'vue'
import { Award, Target, Landmark, ShieldCheck, Mail, Phone, ExternalLink } from '@lucide/vue'

const team = ref([
  {
    name: 'Darmawan Wibisono',
    role: 'Managing Director & Founder',
    experience: '18 Tahun Pengalaman SCBD & Pondok Indah',
    bio: 'Mantan direktur investasi perbankan asing yang mendirikan LuxeTerra untuk menghadirkan standar penasihat real estate premium setaraf global di Indonesia.',
    email: 'darmawan@luxeterra.com',
    phone: '+62 811 123 4567',
    image: 'https://images.unsplash.com/photo-1560250097-0b93528c311a?auto=format&fit=crop&w=400&q=80'
  },
  {
    name: 'Farrah Nabila',
    role: 'Principal Consultant - Bali & Resorts',
    experience: '12 Tahun Pengalaman Luxury Villa & Lands',
    bio: 'Pakar pasar properti komersial pariwisata di Bali. Memiliki keahlian khusus dalam merancang akuisisi lahan pantai privat dan villa komersial dengan ROI tinggi.',
    email: 'farrah@luxeterra.com',
    phone: '+62 812 987 6543',
    image: 'https://images.unsplash.com/photo-1573496359142-b8d87734a5a2?auto=format&fit=crop&w=400&q=80'
  },
  {
    name: 'Renata Santoso, S.H., M.Kn.',
    role: 'Senior Legal & Transaction Counsel',
    experience: '15 Tahun Pengalaman Hukum Real Estate',
    bio: 'Menangani seluruh aspek legalitas hukum pertanahan, due diligence, dan perpajakan untuk memastikan seluruh transaksi LuxeTerra berjalan tanpa resiko hukum.',
    email: 'renata@luxeterra.com',
    phone: '+62 813 555 7788',
    image: 'https://images.unsplash.com/photo-1580489944761-15a19d654956?auto=format&fit=crop&w=400&q=80'
  },
  {
    name: 'Adrian Pratama',
    role: 'Elite Property Advisor - Penthouse & Estates',
    experience: '9 Tahun Pengalaman Apartemen SCBD & Menteng',
    bio: 'Fokus melayani segmen apartemen mewah dan penthouse eksklusif. Dikenal memiliki hubungan sangat dekat dengan kolektor properti papan atas Indonesia.',
    email: 'adrian@luxeterra.com',
    phone: '+62 815 444 3322',
    image: 'https://images.unsplash.com/photo-1519085360753-af0119f7cbe7?auto=format&fit=crop&w=400&q=80'
  }
])

const values = [
  {
    icon: ShieldCheck,
    title: 'Discretion / Kerahasiaan Penuh',
    desc: 'Kami memahami nilai privasi Anda. Setiap detail negosiasi dan data kepemilikan aset klien kami kelola dengan standar keamanan data tertinggi.'
  },
  {
    icon: Award,
    title: 'Uncompromised Excellence',
    desc: 'Kami tidak mengenal kata kompromi untuk kualitas. Dari proses kurasi visual properti hingga draft kontrak hukum, semuanya dipersiapkan secara presisi.'
  },
  {
    icon: Landmark,
    title: 'Local Roots, Global Mindset',
    desc: 'Memiliki pemahaman mendalam tentang tata ruang kota dan dinamika pasar lokal Indonesia, dipadukan dengan standar jaringan profesional internasional.'
  }
]
</script>

<template>
  <div class="about-view">
    <!-- Banner -->
    <section class="page-banner">
      <div class="banner-overlay"></div>
      <div class="container banner-content animate-fade-in-up">
        <span class="banner-subtitle">REPUTASI TERUJI</span>
        <h1 class="banner-title text-gradient">Tentang LuxeTerra</h1>
        <p class="banner-desc">Kemitraan tepercaya dalam perjalanan mengamankan mahakarya real estate bernilai tinggi Anda.</p>
      </div>
    </section>

    <!-- Company Story Section -->
    <section class="section-padding container">
      <div class="grid-2 align-center">
        <div class="story-text-side animate-fade-in-up">
          <span class="sub-label text-gradient">SEJARAH & FILOSOFI</span>
          <h2 class="section-heading">Menghubungkan Keindahan Estetika Dengan Kepastian Investasi</h2>
          <p class="story-p">
            Didirikan pada tahun 2014, LuxeTerra lahir dari visi untuk merevolusi tata cara transaksi real estate premium di Indonesia. Kami melihat adanya kesenjangan antara agen properti konvensional dengan kebutuhan spesifik pembeli kelas atas yang menginginkan transparansi legal, efisiensi waktu, dan kurasi estetis yang tajam.
          </p>
          <p class="story-p">
            Hari ini, LuxeTerra telah tumbuh menjadi agensi butik terdepan yang dipercaya oleh para tokoh bisnis, ekspatriat terkemuka, dan korporasi multinasional. Kami membatasi jumlah listing aktif yang kami pegang demi memberikan fokus penuh 1-on-1 pada setiap klien setia kami.
          </p>
          <div class="founder-quote glass">
            <p class="quote-text">"Properti mewah bukan sekadar tentang luas tanah atau ornamen marmer; ini adalah wujud nyata dari pencapaian hidup dan perlindungan privasi keluarga Anda."</p>
            <span class="quote-author">— Darmawan Wibisono, Founder</span>
          </div>
        </div>
        
        <div class="story-image-side animate-fade-in-up">
          <div class="image-frame-gold">
            <img src="https://images.unsplash.com/photo-1600607687939-ce8a6c25118c?auto=format&fit=crop&w=800&q=80" alt="LuxeTerra Premium Meeting Room" class="story-img" />
          </div>
        </div>
      </div>
    </section>

    <!-- Vision & Mission Section -->
    <section class="vision-mission-section section-padding">
      <div class="container">
        <div class="grid-2">
          <!-- Vision -->
          <div class="vision-card glass-dark animate-fade-in-up">
            <div class="vm-icon-box">
              <Target :size="32" class="vm-icon" />
            </div>
            <h3 class="vm-title">Visi Kami</h3>
            <p class="vm-desc">
              Menjadi barometer utama agensi real estate premium butik di Asia Tenggara yang paling dihormati dalam hal kepiawaian hukum, ketajaman kurasi estetika, serta komitmen absolut pada kerahasiaan klien.
            </p>
          </div>
          <!-- Mission -->
          <div class="vision-card glass-dark animate-fade-in-up">
            <div class="vm-icon-box">
              <Award :size="32" class="vm-icon" />
            </div>
            <h3 class="vm-title">Misi Kami</h3>
            <p class="vm-desc">
              Memberikan pengalaman transaksional kelas dunia melalui pendampingan konsultatif personal, melindungi aset berharga klien dengan uji tuntas legalitas yang sempurna, dan memaksimalkan ROI jangka panjang bagi setiap investor kami.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- Core Values Section -->
    <section class="section-padding container">
      <div class="section-header">
        <span class="subtitle">NILAI-NILAI INTI KAMI</span>
        <h2 class="title text-gradient">Fondasi Reputasi LuxeTerra</h2>
        <p class="desc">Nilai-nilai dasar yang dipegang teguh oleh setiap penasihat kami dalam melayani urusan properti dan investasi Anda.</p>
      </div>

      <div class="grid-3">
        <div v-for="(val, idx) in values" :key="idx" class="card value-card animate-fade-in-up">
          <div class="value-icon-box">
            <component :is="val.icon" class="value-icon" :size="28" />
          </div>
          <h3 class="value-title">{{ val.title }}</h3>
          <p class="value-desc">{{ val.desc }}</p>
        </div>
      </div>
    </section>

    <!-- Team Section -->
    <section class="team-section section-padding">
      <div class="container">
        <div class="section-header">
          <span class="subtitle">TIM REPRESENTATIF KAMI</span>
          <h2 class="title text-white">Konsultan Ahli & Penasihat Tepercaya</h2>
          <p class="desc text-muted-light">Para profesional berdedikasi tinggi dengan jam terbang solid siap mendampingi perjalanan transaksi Anda.</p>
        </div>

        <div class="grid-4">
          <div v-for="member in team" :key="member.name" class="card team-card animate-fade-in-up">
            <div class="member-img-box">
              <img :src="member.image" :alt="member.name" class="member-img" />
              <div class="member-overlay-hover">
                <a :href="`mailto:${member.email}`" class="member-social-icon" aria-label="Kirim Email"><Mail :size="18" /></a>
                <a :href="`https://wa.me/${member.phone.replace(/[^0-9]/g, '')}`" target="_blank" class="member-social-icon" aria-label="WhatsApp"><Phone :size="18" /></a>
              </div>
            </div>
            
            <div class="member-details">
              <h3 class="member-name">{{ member.name }}</h3>
              <span class="member-role">{{ member.role }}</span>
              <span class="member-exp">{{ member.experience }}</span>
              <p class="member-bio">{{ member.bio }}</p>
              
              <div class="member-quick-contact">
                <a :href="`https://wa.me/${member.phone.replace(/[^0-9]/g, '')}`" target="_blank" class="contact-link">
                  <Phone :size="14" /> {{ member.phone }}
                </a>
              </div>
            </div>
          </div>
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
  background-image: url('https://images.unsplash.com/photo-1600607687939-ce8a6c25118c?auto=format&fit=crop&w=1920&q=80');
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

/* Company Story Section */
.align-center {
  align-items: center;
}

.story-text-side {
  text-align: left;
}

.sub-label {
  font-size: 0.85rem;
  font-weight: 800;
  letter-spacing: 2px;
  margin-bottom: 0.75rem;
  display: block;
}

.section-heading {
  font-size: 2.25rem;
  color: var(--color-primary);
  line-height: 1.3;
  margin-bottom: 1.5rem;
}

.story-p {
  color: var(--color-text-muted);
  font-size: 1rem;
  line-height: 1.7;
  margin-bottom: 1.5rem;
}

.founder-quote {
  border-left: 3px solid var(--color-accent);
  padding: 1.5rem 2rem;
  margin-top: 2rem;
  border-radius: 0 var(--radius-md) var(--radius-md) 0;
  background-color: var(--color-bg-white);
}

.quote-text {
  font-size: 1.05rem;
  font-style: italic;
  color: var(--color-text-dark);
  line-height: 1.6;
  margin-bottom: 0.5rem;
}

.quote-author {
  font-size: 0.85rem;
  font-weight: 700;
  color: var(--color-accent-hover);
}

.story-image-side {
  display: flex;
  justify-content: center;
}

.image-frame-gold {
  border: 2px solid var(--color-accent);
  padding: 1rem;
  border-radius: var(--radius-lg);
  max-width: 480px;
  width: 100%;
}

.story-img {
  width: 100%;
  height: auto;
  border-radius: var(--radius-md);
  display: block;
}

/* Vision & Mission Section */
.vision-mission-section {
  background-color: var(--color-primary);
  background-image: radial-gradient(circle at 10% 90%, rgba(197, 168, 128, 0.05) 0%, transparent 40%);
}

.vision-card {
  padding: 3rem;
  border-radius: var(--radius-lg);
  text-align: left;
  height: 100%;
}

.vm-icon-box {
  width: 64px;
  height: 64px;
  border-radius: var(--radius-md);
  background-color: rgba(197, 168, 128, 0.15);
  border: 1.5px solid var(--color-accent);
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 1.75rem;
}

.vm-icon {
  color: var(--color-accent);
}

.vm-title {
  color: var(--color-text-light);
  font-size: 1.45rem;
  margin-bottom: 1rem;
  font-weight: 700;
}

.vm-desc {
  color: rgba(248, 250, 252, 0.7);
  font-size: 1rem;
  line-height: 1.7;
}

/* Core Values Cards */
.value-card {
  padding: 2.5rem;
  text-align: left;
}

.value-icon-box {
  width: 50px;
  height: 50px;
  border-radius: 12px;
  background-color: rgba(11, 19, 43, 0.05);
  border: 1px solid rgba(11, 19, 43, 0.08);
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 1.5rem;
}

.value-icon {
  color: var(--color-primary);
}

.value-title {
  font-size: 1.15rem;
  color: var(--color-primary);
  margin-bottom: 0.75rem;
  font-weight: 700;
}

.value-desc {
  color: var(--color-text-muted);
  font-size: 0.9rem;
  line-height: 1.6;
}

/* Team Section Styling */
.team-section {
  background-color: var(--color-primary);
  background-image: radial-gradient(circle at 90% 90%, rgba(197, 168, 128, 0.04) 0%, transparent 50%);
}

.text-white {
  color: var(--color-text-light);
}

.text-muted-light {
  color: rgba(248, 250, 252, 0.6);
}

.team-card {
  height: 100%;
  display: flex;
  flex-direction: column;
}

.member-img-box {
  height: 250px;
  position: relative;
  overflow: hidden;
  background-color: #080d1e;
}

.member-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.6s cubic-bezier(0.16, 1, 0.3, 1);
}

.team-card:hover .member-img {
  transform: scale(1.08);
}

.member-overlay-hover {
  position: absolute;
  inset: 0;
  background: rgba(11, 19, 43, 0.85);
  backdrop-filter: blur(4px);
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 1rem;
  opacity: 0;
  transition: var(--transition-smooth);
}

.team-card:hover .member-overlay-hover {
  opacity: 1;
}

.member-social-icon {
  width: 44px;
  height: 44px;
  border-radius: var(--radius-full);
  background-color: rgba(255, 255, 255, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.2);
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--color-text-light);
  transition: var(--transition-smooth);
}

.member-social-icon:hover {
  background-color: var(--color-accent);
  color: var(--color-primary);
  border-color: var(--color-accent);
  transform: translateY(-3px);
}

.member-details {
  padding: 1.5rem;
  text-align: left;
  display: flex;
  flex-direction: column;
  flex-grow: 1;
}

.member-name {
  font-size: 1.15rem;
  font-weight: 700;
  color: var(--color-primary);
  margin-bottom: 0.25rem;
}

.member-role {
  font-size: 0.85rem;
  color: var(--color-accent-hover);
  font-weight: 700;
  margin-bottom: 0.25rem;
}

.member-exp {
  font-size: 0.75rem;
  color: var(--color-text-muted);
  font-weight: 600;
  margin-bottom: 1rem;
  display: block;
}

.member-bio {
  font-size: 0.85rem;
  color: var(--color-text-muted);
  line-height: 1.6;
  margin-bottom: 1.5rem;
}

.member-quick-contact {
  margin-top: auto;
  border-top: 1px solid var(--color-border);
  padding-top: 1rem;
}

.contact-link {
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
  font-size: 0.8rem;
  font-weight: 700;
  color: var(--color-primary);
}

.contact-link:hover {
  color: var(--color-accent-hover);
}
</style>
