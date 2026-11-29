<template>
  <footer id="contact" tabindex="-1" class="section-space border-t border-[var(--border)]" aria-labelledby="contact-title">
    <div class="page-width">
      <div class="panel grid gap-6 p-5 sm:p-8 lg:grid-cols-[minmax(0,1fr)_auto] lg:items-center">
        <div>
          <h2 id="contact-title" class="mb-3">Contato</h2>
          <p class="quiet max-w-[56ch] text-lg">Vamos conversar sobre oportunidades, APIs e sistemas corporativos?</p>
        </div>
        <ul class="flex flex-wrap items-center gap-x-5 gap-y-2">
          <li v-for="channel in channels" :key="channel.href">
            <a :class="channel.primary ? 'button button-primary' : 'text-link action-link'" :href="channel.href" :target="channel.target" rel="noopener noreferrer">
              <component :is="channel.icon" :size="18" aria-hidden="true" /> {{ channel.label }}
            </a>
          </li>
        </ul>
      </div>
      <p class="quiet mt-8 border-t border-[var(--border)] pt-4 text-sm">© {{ new Date().getFullYear() }} Vitor Mariano. Todos os direitos reservados.</p>
    </div>
  </footer>
</template>

<script setup>
import { Github, Linkedin, Mail, MessageCircle } from 'lucide-vue-next'

const message = encodeURIComponent('Olá! Gostaria de saber mais sobre seus projetos.')
const channels = [
  { label: 'LinkedIn', primary: true, icon: Linkedin, href: 'https://www.linkedin.com/in/vitor-mariano-developer/', target: '_blank' },
  { label: 'GitHub', icon: Github, href: 'https://github.com/vitor-mpereira', target: '_blank' },
  { label: 'E-mail', icon: Mail, href: 'mailto:vitorma1992@gmail.com' },
  { label: 'WhatsApp', icon: MessageCircle, href: `https://wa.me/5513981977083?text=${message}`, target: '_blank' }
]
</script>
