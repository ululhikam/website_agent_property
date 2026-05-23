<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import { useRouter, useRoute } from 'vue-router'
import { Menu, X, Building, Phone, Mail, MapPin, ArrowRight, Compass } from '@lucide/vue'

const router = useRouter()
const route = useRoute()

const isScrolled = ref(false)
const isMobileMenuOpen = ref(false)

const handleScroll = () => {
  if (window.scrollY > 50) {
    isScrolled.value = true
  } else {
    isScrolled.value = false
  }
}

const toggleMobileMenu = () => {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

const closeMobileMenu = () => {
  isMobileMenuOpen.value = false
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

<template>
  <div class="app-layout">
    <!-- Premium Header / Navbar -->
    <header :class="['main-header', { 'header-scrolled': isScrolled || isMobileMenuOpen }]">
      <div class="container header-container">
        <!-- Logo -->
        <router-link to="/" class="logo-container" @click="closeMobileMenu">
          <div class="logo-icon">
            <Building class="icon-gold" :size="24" />
          </div>
          <span class="logo-text">Luxe<span class="text-accent">Terra</span></span>
        </router-link>

        <!-- Desktop Navigation -->
        <nav class="desktop-nav">
          <router-link to="/" class="nav-link" active-class="active-link">Beranda</router-link>
          <router-link to="/properties" class="nav-link" active-class="active-link">Properti</router-link>
          <router-link to="/services" class="nav-link" active-class="active-link">Layanan</router-link>
          <router-link to="/about" class="nav-link" active-class="active-link">Tentang Kami</router-link>
          <router-link to="/contact" class="nav-link" active-class="active-link">Kontak</router-link>
        </nav>

        <!-- Desktop Action Button -->
        <div class="desktop-cta">
          <router-link to="/contact" class="btn btn-accent btn-sm-nav">Konsultasi Gratis</router-link>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button class="mobile-toggle" @click="toggleMobileMenu" aria-label="Toggle menu">
          <component :is="isMobileMenuOpen ? X : Menu" :size="24" class="menu-icon" />
        </button>
      </div>
    </header>

    <!-- Mobile Drawer Overlay Menu -->
    <Transition name="fade-slide">
      <div v-if="isMobileMenuOpen" class="mobile-drawer-overlay" @click="closeMobileMenu">
        <div class="mobile-drawer" @click.stop>
          <div class="mobile-drawer-header">
            <span class="logo-text">Luxe<span class="text-accent">Terra</span></span>
            <button class="drawer-close" @click="closeMobileMenu">
              <X :size="24" />
            </button>
          </div>
          <nav class="mobile-nav">
            <router-link to="/" class="mobile-nav-link" active-class="active-link" @click="closeMobileMenu">Beranda</router-link>
            <router-link to="/properties" class="mobile-nav-link" active-class="active-link" @click="closeMobileMenu">Properti</router-link>
            <router-link to="/services" class="mobile-nav-link" active-class="active-link" @click="closeMobileMenu">Layanan</router-link>
            <router-link to="/about" class="mobile-nav-link" active-class="active-link" @click="closeMobileMenu">Tentang Kami</router-link>
            <router-link to="/contact" class="mobile-nav-link" active-class="active-link" @click="closeMobileMenu">Kontak</router-link>
          </nav>
          <div class="mobile-drawer-footer">
            <router-link to="/contact" class="btn btn-accent w-full" @click="closeMobileMenu">Konsultasi Gratis</router-link>
            <div class="mobile-contact-info">
              <p><Phone :size="16" /> +62 21 8900 7654</p>
              <p><Mail :size="16" /> info@luxeterra.com</p>
            </div>
          </div>
        </div>
      </div>
    </Transition>

    <!-- Main Content Area with Routing -->
    <main class="main-content">
      <router-view v-slot="{ Component }">
        <transition name="page-fade" mode="out-in">
          <component :is="Component" />
        </transition>
      </router-view>
    </main>

    <!-- Premium Footer -->
    <footer class="main-footer">
      <div class="container footer-grid section-padding">
        <div class="footer-brand-section">
          <div class="logo-container footer-logo">
            <div class="logo-icon">
              <Building class="icon-gold" :size="24" />
            </div>
            <span class="logo-text text-white">Luxe<span class="text-accent">Terra</span></span>
          </div>
          <p class="brand-desc">
            Penyedia layanan agen properti premium dan terpercaya di Indonesia. Kami membantu Anda menemukan hunian mewah dan investasi properti idaman dengan layanan profesional berstandar internasional.
          </p>
          <div class="social-links">
            <a href="#" class="social-btn" aria-label="Facebook">
              <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M18 2h-3a5 5 0 0 0-5 5v3H7v4h3v8h4v-8h3l1-4h-4V7a1 1 0 0 1 1-1h3z"/></svg>
            </a>
            <a href="#" class="social-btn" aria-label="Instagram">
              <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect width="20" height="20" x="2" y="2" rx="5" ry="5"/><path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z"/><line x1="17.5" x2="17.51" y1="6.5" y2="6.5"/></svg>
            </a>
            <a href="#" class="social-btn" aria-label="Compass"><Compass :size="20" /></a>
          </div>
        </div>

        <div class="footer-links-section">
          <h3 class="footer-title">Tautan Cepat</h3>
          <ul class="footer-links">
            <li><router-link to="/">Beranda</router-link></li>
            <li><router-link to="/properties">Daftar Properti</router-link></li>
            <li><router-link to="/services">Layanan Kami</router-link></li>
            <li><router-link to="/about">Tentang Kami</router-link></li>
            <li><router-link to="/contact">Kontak & Lokasi</router-link></li>
          </ul>
        </div>

        <div class="footer-links-section">
          <h3 class="footer-title">Kategori Properti</h3>
          <ul class="footer-links">
            <li><router-link to="/properties?type=Villa">Villa Mewah & Resort</router-link></li>
            <li><router-link to="/properties?type=Apartemen">Apartemen Eksklusif</router-link></li>
            <li><router-link to="/properties?type=Rumah">Residen Cluster Premium</router-link></li>
            <li><router-link to="/properties?type=Penthouse">Penthouse Eksklusif</router-link></li>
            <li><router-link to="/properties?type=Komersial">Properti Komersial</router-link></li>
          </ul>
        </div>

        <div class="footer-contact-section">
          <h3 class="footer-title">Hubungi Kami</h3>
          <ul class="footer-contact-list">
            <li>
              <MapPin class="contact-icon" :size="20" />
              <span>Sudirman Central Business District (SCBD), Tower Premium Lt. 24, Jakarta Selatan, Indonesia</span>
            </li>
            <li>
              <Phone class="contact-icon" :size="20" />
              <a href="tel:+622189007654">+62 21 8900 7654</a>
            </li>
            <li>
              <Mail class="contact-icon" :size="20" />
              <a href="mailto:info@luxeterra.com">info@luxeterra.com</a>
            </li>
          </ul>
        </div>
      </div>

      <div class="footer-bottom">
        <div class="container footer-bottom-container">
          <p class="copyright">&copy; 2026 LuxeTerra Premium Properties. Hak Cipta Dilindungi.</p>
          <div class="footer-bottom-links">
            <a href="#">Kebijakan Privasi</a>
            <a href="#">Syarat & Ketentuan</a>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>

<style scoped>
/* App Layout Wrapper */
.app-layout {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  background-color: var(--color-bg-light);
}

.main-content {
  flex: 1 0 auto;
}

/* Header & Navbar Styling */
.main-header {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 1000;
  background-color: transparent;
  border-bottom: 1px solid transparent;
  transition: var(--transition-smooth);
  padding: 1.5rem 0;
}

.header-scrolled {
  background: rgba(11, 19, 43, 0.92);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border-bottom: 1px solid rgba(255, 255, 255, 0.08);
  padding: 1rem 0;
  box-shadow: 0 4px 30px rgba(0, 0, 0, 0.1);
}

.header-container {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

/* Logo Design */
.logo-container {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.logo-icon {
  background-color: rgba(197, 168, 128, 0.15);
  border: 1.5px solid var(--color-accent);
  width: 40px;
  height: 40px;
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: var(--transition-smooth);
}

.logo-container:hover .logo-icon {
  background-color: var(--color-accent);
  transform: rotate(360deg);
}

.logo-container:hover .logo-icon .icon-gold {
  color: var(--color-primary);
}

.icon-gold {
  color: var(--color-accent);
  transition: var(--transition-fast);
}

.logo-text {
  font-size: 1.45rem;
  font-weight: 800;
  letter-spacing: -0.5px;
  color: var(--color-text-light);
  /* Fallback dark text when header is transparent and not scrolled, but since hero is dark, white text is standard. We can toggle based on page, but transparent navbar over dark hero looks best with white text. */
  transition: var(--transition-fast);
}

.main-header:not(.header-scrolled) .logo-text {
  /* Dynamic header: white text over hero image, slate-900 when scrolled or on plain white pages. But wait, if they go to plain white pages like /contact, we want light text over scrolled dark glass, which is beautiful! So dark glass is standard for scrolled headers. */
  color: var(--color-text-light);
}

/* Navigation Links */
.desktop-nav {
  display: flex;
  gap: 2.25rem;
}

.nav-link {
  color: rgba(248, 250, 252, 0.8);
  font-weight: 500;
  font-size: 0.95rem;
  position: relative;
  padding: 0.25rem 0;
  transition: var(--transition-fast);
}

.nav-link:hover {
  color: var(--color-accent);
}

.main-header.header-scrolled .nav-link {
  color: rgba(248, 250, 252, 0.85);
}

.main-header.header-scrolled .nav-link:hover {
  color: var(--color-accent);
}

.nav-link::after {
  content: '';
  position: absolute;
  width: 0;
  height: 2px;
  bottom: -4px;
  left: 0;
  background-color: var(--color-accent);
  transition: var(--transition-smooth);
  border-radius: var(--radius-full);
}

.nav-link:hover::after,
.active-link::after {
  width: 100%;
}

.active-link {
  color: var(--color-accent) !important;
  font-weight: 600;
}

.btn-sm-nav {
  padding: 0.6rem 1.25rem;
  font-size: 0.85rem;
  border-radius: 8px;
}

/* Mobile Toggle Hamburger */
.mobile-toggle {
  display: none;
  background: none;
  border: none;
  color: var(--color-text-light);
  cursor: pointer;
}

@media (max-width: 991px) {
  .desktop-nav, .desktop-cta {
    display: none;
  }
  .mobile-toggle {
    display: block;
  }
}

/* Mobile Drawer Styles */
.mobile-drawer-overlay {
  position: fixed;
  inset: 0;
  z-index: 999;
  background-color: rgba(11, 19, 43, 0.5);
  backdrop-filter: blur(8px);
  display: flex;
  justify-content: flex-end;
}

.mobile-drawer {
  width: 320px;
  height: 100%;
  background-color: var(--color-primary);
  border-left: 1px solid rgba(255, 255, 255, 0.08);
  padding: 2rem;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.mobile-drawer-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 3rem;
}

.drawer-close {
  background: none;
  border: none;
  color: var(--color-text-light);
  cursor: pointer;
}

.mobile-nav {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
  flex-grow: 1;
}

.mobile-nav-link {
  color: rgba(248, 250, 252, 0.8);
  font-size: 1.2rem;
  font-weight: 600;
  padding: 0.5rem 0;
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
}

.mobile-drawer-footer {
  margin-top: 2rem;
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.mobile-contact-info {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  color: var(--color-text-muted);
  font-size: 0.85rem;
}

.mobile-contact-info p {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

/* Transitions */
.fade-slide-enter-active,
.fade-slide-leave-active {
  transition: opacity 0.3s ease, transform 0.3s ease;
}

.fade-slide-enter-from,
.fade-slide-leave-to {
  opacity: 0;
}

.fade-slide-enter-from .mobile-drawer,
.fade-slide-leave-to .mobile-drawer {
  transform: translateX(100%);
}

.fade-slide-enter-active .mobile-drawer,
.fade-slide-leave-active .mobile-drawer {
  transition: transform 0.3s cubic-bezier(0.16, 1, 0.3, 1);
}

/* Page transitions */
.page-fade-enter-active,
.page-fade-leave-active {
  transition: opacity 0.3s ease, transform 0.3s ease;
}

.page-fade-enter-from {
  opacity: 0;
  transform: translateY(10px);
}

.page-fade-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}

/* Premium Footer Styling */
.main-footer {
  background-color: var(--color-primary);
  color: rgba(248, 250, 252, 0.7);
  border-top: 1.5px solid var(--color-accent);
}

.footer-grid {
  display: grid;
  grid-template-columns: 2fr 1fr 1.2fr 1.8fr;
  gap: 4rem;
}

@media (max-width: 1024px) {
  .footer-grid {
    grid-template-columns: 1fr 1fr;
    gap: 3rem;
  }
}

@media (max-width: 576px) {
  .footer-grid {
    grid-template-columns: 1fr;
    gap: 2.5rem;
  }
}

.footer-brand-section {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.footer-logo {
  margin-bottom: 0.5rem;
}

.brand-desc {
  font-size: 0.95rem;
  line-height: 1.7;
}

.social-links {
  display: flex;
  gap: 1rem;
}

.social-btn {
  width: 42px;
  height: 42px;
  border-radius: 10px;
  background-color: rgba(255, 255, 255, 0.04);
  border: 1px solid rgba(255, 255, 255, 0.08);
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--color-text-light);
  transition: var(--transition-smooth);
}

.social-btn:hover {
  background-color: var(--color-accent);
  color: var(--color-primary);
  border-color: var(--color-accent);
  transform: translateY(-3px);
}

.footer-title {
  color: var(--color-text-light);
  font-size: 1.15rem;
  font-weight: 700;
  margin-bottom: 1.75rem;
  position: relative;
  padding-bottom: 0.75rem;
}

.footer-title::after {
  content: '';
  position: absolute;
  left: 0;
  bottom: 0;
  width: 35px;
  height: 2px;
  background-color: var(--color-accent);
}

.footer-links {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.footer-links a {
  font-size: 0.95rem;
  transition: var(--transition-fast);
}

.footer-links a:hover {
  color: var(--color-accent);
  padding-left: 5px;
}

.footer-contact-list {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 1.25rem;
}

.footer-contact-list li {
  display: flex;
  gap: 1rem;
  font-size: 0.95rem;
  line-height: 1.6;
}

.contact-icon {
  color: var(--color-accent);
  flex-shrink: 0;
}

.footer-contact-list a {
  transition: var(--transition-fast);
}

.footer-contact-list a:hover {
  color: var(--color-accent);
}

.footer-bottom {
  border-top: 1px solid rgba(255, 255, 255, 0.06);
  padding: 2rem 0;
  font-size: 0.85rem;
  background-color: #080d1e;
}

.footer-bottom-container {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

@media (max-width: 768px) {
  .footer-bottom-container {
    flex-direction: column;
    gap: 1rem;
    text-align: center;
  }
}

.footer-bottom-links {
  display: flex;
  gap: 2rem;
}

.footer-bottom-links a {
  transition: var(--transition-fast);
}

.footer-bottom-links a:hover {
  color: var(--color-accent);
}
</style>
