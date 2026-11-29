<template>
  <section id="about" tabindex="-1" class="section-space" aria-labelledby="about-title">
    <div class="page-width">
      <h2 id="about-title" class="section-title">Sobre</h2>
      <p class="quiet mb-8 max-w-[70ch] text-lg">
        Comecei em infraestrutura e suporte de TI, acompanhando de perto a operação de sistemas em produção. Passei ao desenvolvimento com PHP e Laravel em sistemas de seguros, financeiros e educacionais. Hoje, na Gover, desenvolvo funcionalidades para projetos administrativos no Porto de Santos, com foco em backend e experiência também em Vue.js.
      </p>
      <ul class="grid divide-y divide-[var(--border)] md:grid-cols-3 md:divide-x md:divide-y-0">
        <li v-for="skill in skills" :key="skill.title" class="py-5 md:px-6 md:py-0 md:first:pl-0 md:last:pr-0">
          <component :is="skill.icon" class="accent mb-3" :size="24" aria-hidden="true" />
          <h3 class="mb-2">{{ skill.title }}</h3>
          <p class="quiet">{{ skill.description }}</p>
        </li>
      </ul>
      <div class="mt-6 flex flex-wrap items-baseline gap-x-6 gap-y-3 border-t border-[var(--border)] pt-5 md:mt-8">
        <h3 id="technologies-title" class="text-sm font-semibold">Tecnologias</h3>
        <ul aria-labelledby="technologies-title" class="quiet flex flex-wrap gap-x-5 gap-y-3 text-sm">
          <li v-for="technology in technologies" :key="technology.name" class="inline-flex items-center gap-2">
            <component :is="technology.icon" class="accent shrink-0" :size="17" aria-hidden="true" />
            {{ technology.name }}
          </li>
        </ul>
      </div>
    </div>
  </section>
</template>

<script setup>
import { Boxes, Code2, Container, Database, Layers3, Server, ShieldCheck, Zap } from 'lucide-vue-next'

const technologies = [
  { name: 'PHP', icon: Code2 },
  { name: 'Laravel', icon: Boxes },
  { name: 'APIs REST', icon: Server },
  { name: 'PostgreSQL', icon: Database },
  { name: 'Redis', icon: Zap },
  { name: 'Docker', icon: Container }
]

const skills = [
  { title: 'Backend', icon: Server, description: 'APIs REST, integrações e regras de negócio com PHP e Laravel.' },
  { title: 'Arquitetura', icon: Layers3, description: 'Evolução de sistemas legados, modelagem relacional e uso de PostgreSQL, Redis e Docker.' },
  { title: 'Qualidade e Segurança', icon: ShieldCheck, description: 'Testes automatizados, autenticação de APIs e controle de acesso.' }
]
</script>
