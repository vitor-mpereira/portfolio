<template>
  <header class="site-header">
    <div class="page-width header-row">
      <a href="#hero" class="inline-flex min-h-11 items-center gap-2 font-bold hover:text-[var(--accent)] focus-visible:text-[var(--accent)]" @click="menuOpen = false">
        <img :src="mark" width="36" height="36" alt="" />
        <span>Vitor Mariano</span>
      </a>
      <button
        ref="menuButton"
        type="button"
        class="button md:hidden"
        aria-controls="main-navigation"
        :aria-expanded="menuOpen"
        @click="menuOpen = !menuOpen"
        @keydown.esc="closeMenu"
      >
        Menu <component :is="menuOpen ? X : Menu" :size="18" aria-hidden="true" />
      </button>
      <nav
        id="main-navigation"
        aria-label="Navegação principal"
        class="navigation md:flex"
        :class="menuOpen ? 'flex' : 'hidden'"
        @keydown.esc="closeMenu"
      >
        <a
          v-for="item in links"
          :key="item.href"
          :href="item.href"
          :aria-current="activeHref === item.href ? 'location' : undefined"
          @click="navigate(item.href)"
        >
          {{ item.label }}
        </a>
      </nav>
    </div>
  </header>
</template>

<script setup>
import { onMounted, onUnmounted, ref } from 'vue'
import { Menu, X } from 'lucide-vue-next'
import mark from '@/assets/vm-mark.svg'

const menuOpen = ref(false)
const menuButton = ref(null)
const activeHref = ref(null)
const links = [
  { label: 'Sobre', href: '#about' },
  { label: 'Projetos', href: '#projects' },
  { label: 'Experiência', href: '#experience' },
  { label: 'Contato', href: '#contact' }
]

let sections = []
let header

function updateActiveSection() {
  const boundary = (header?.offsetHeight ?? 64) + 24
  const visible = sections.find(({ element }) => element.getBoundingClientRect().top <= boundary)
  const atPageEnd = Math.ceil(window.scrollY + window.innerHeight) >= document.documentElement.scrollHeight
  activeHref.value = atPageEnd ? '#contact' : visible?.href ?? null
}

onMounted(() => {
  header = menuButton.value?.closest('header')
  sections = links.map(({ href }) => ({ href, element: document.querySelector(href) })).filter(({ element }) => element).reverse()
  updateActiveSection()
  window.addEventListener('scroll', updateActiveSection, { passive: true })
  window.addEventListener('resize', updateActiveSection)
})

onUnmounted(() => {
  window.removeEventListener('scroll', updateActiveSection)
  window.removeEventListener('resize', updateActiveSection)
})

function navigate(href) {
  menuOpen.value = false
  document.querySelector(href)?.focus({ preventScroll: true })
}

function closeMenu() {
  if (menuOpen.value) {
    menuOpen.value = false
    menuButton.value?.focus()
  }
}
</script>

<style scoped>
.site-header {
  position: sticky;
  top: 0;
  z-index: 20;
  background: var(--background);
  border-bottom: 1px solid var(--border);
}
.header-row { position: relative; display: flex; align-items: center; justify-content: space-between; min-height: 64px; }
.navigation { gap: 24px; align-items: center; color: var(--muted); }
.navigation a { display: flex; min-height: 44px; align-items: center; text-underline-offset: 6px; }
.navigation a:is(:hover, :focus-visible),
.navigation a[aria-current] { color: var(--accent); }
.navigation a[aria-current] { text-decoration: underline; }

@media (max-width: 767px) {
  .navigation {
    position: absolute;
    inset: 100% 0 auto;
    flex-direction: column;
    align-items: stretch;
    gap: 0;
    padding: 8px;
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 12px;
  }
  .navigation a { padding: 10px 12px; }
}
</style>
