<template>
  <section id="hero" class="hero section-space" aria-labelledby="hero-title">
    <div class="page-width hero-content">
      <div>
        <p class="role accent">Backend Developer</p>
        <h1 id="hero-title" class="mb-4">Vitor Mariano</h1>
        <p class="hero-subtitle mb-4">Desenvolvimento backend, arquitetura de software e sistemas corporativos.</p>
        <p class="quiet mb-6 max-w-prose">
          Desenvolvo APIs REST, integrações e regras de negócio para aplicações em produção.
        </p>
        <div class="flex flex-wrap items-center gap-x-4 gap-y-3">
          <a href="#projects" class="button button-primary">Conheça meus projetos <ArrowDown :size="18" aria-hidden="true" /></a>
          <a href="https://github.com/vitor-mpereira" target="_blank" rel="noopener noreferrer" class="button">
            <Github :size="18" aria-hidden="true" /> GitHub
          </a>
          <DownloadPdfButton
            pdf-url="https://github.com/vitor-mpereira/Curriculo/raw/main/Vitor_Mariano_Desenvolvedor_Web_PHP.pdf"
            pdf-file-name="Vitor_Mariano-Desenvolvedor.pdf"
          />
        </div>
      </div>
      <img :src="profile" alt="Retrato de Vitor Mariano" width="720" height="720" class="portrait" fetchpriority="high" />
    </div>
  </section>
</template>

<script setup>
import { ArrowDown, Github } from 'lucide-vue-next'
import DownloadPdfButton from '@/components/DownloadPdfButton.vue'
import profile from '@/assets/profile-hero.jpg'
</script>

<style scoped>
.hero {
  position: relative;
  isolation: isolate;
  border-bottom: 1px solid var(--border);
}
.hero::before {
  content: '';
  position: absolute;
  inset: 0;
  z-index: -1;
  background-image:
    linear-gradient(color-mix(in srgb, var(--accent) 9%, transparent) 1px, transparent 1px),
    linear-gradient(90deg, color-mix(in srgb, var(--accent) 9%, transparent) 1px, transparent 1px);
  background-size: 48px 48px;
  mask-image: radial-gradient(ellipse at 65% 35%, black, transparent 80%);
}
.hero-content { display: grid; align-items: center; gap: clamp(32px, 6vw, 96px); }
.role { margin-bottom: 16px; font-size: .875rem; font-weight: 600; letter-spacing: .16em; text-transform: uppercase; }
.hero-subtitle { max-width: 36ch; font-size: 1.25rem; font-weight: 600; line-height: 1.35; }
.portrait {
  width: min(100%, 320px);
  aspect-ratio: 1;
  object-fit: cover;
  padding: 4px;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 16px;
}

@media (min-width: 768px) {
  .hero-content { grid-template-columns: minmax(0, 1fr) clamp(280px, 26vw, 320px); }
  .hero-subtitle { font-size: clamp(1.5rem, 2vw, 1.75rem); }
  .portrait { justify-self: end; }
}
</style>
