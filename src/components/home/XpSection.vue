<template>
  <section id="experience" tabindex="-1" class="section-space border-t border-[var(--border)]" aria-labelledby="experience-title">
    <div class="page-width">
      <h2 id="experience-title" class="section-title">Experiência profissional</h2>
      <ol class="timeline">
        <li v-for="(experience, index) in experiences" :key="experience.company" class="timeline-entry relative min-w-0" :class="{ 'timeline-current': experience.current }">
          <div class="mb-4 grid gap-2 sm:grid-cols-[minmax(0,1fr)_auto] sm:gap-x-6">
            <div>
              <h3 class="mb-1" :class="{ 'current-role': experience.current }">{{ experience.position }}</h3>
              <p class="accent font-medium">{{ experience.company }}</p>
            </div>
            <p class="text-sm sm:text-right" :class="experience.current ? 'accent font-semibold' : 'quiet'">{{ experience.period }}</p>
          </div>
          <p v-if="experience.description" class="quiet mb-4 max-w-[70ch]">
            {{ experience.description }}
          </p>
          <ul :id="'experience-tasks-' + index" class="ml-5 max-w-[70ch] list-disc space-y-2 text-base leading-relaxed">
            <li v-for="(task, taskIndex) in visibleTasks(experience, index)" :key="taskIndex">{{ task }}</li>
          </ul>
          <button
            v-if="experience.tasks.length > 3"
            type="button"
            class="text-link mt-2 min-h-11 text-sm font-semibold"
            :aria-expanded="expanded[index]"
            :aria-controls="'experience-tasks-' + index"
            @click="toggle(index)"
          >
            {{ expanded[index] ? 'Ver menos' : 'Ver mais ' + (experience.tasks.length - 3) + ' atividades' }}
          </button>
          <p v-if="experience.techStack.length" class="quiet mt-4 max-w-[70ch] text-sm leading-relaxed">
            {{ experience.techStack.join(' · ') }}
          </p>
        </li>
      </ol>
    </div>
  </section>
</template>

<script>
import { ref } from 'vue'

export default {
  name: 'XpSection',
  setup() {
    const experiences = [
      {
        company: 'Gover',
        current: true,
        position: 'Desenvolvedor Full Stack',
        period: 'Jun 2026 - Atualmente',
        description: 'Atuação no desenvolvimento e evolução de sistemas corporativos no contexto da Autoridade Portuária de Santos.',
        tasks: [
          'Desenvolvimento de aplicações e APIs REST utilizando PHP, Laravel e Vue.js.',
          'Aplicação de Clean Architecture, SOLID e padrões de projeto.',
          'Desenvolvimento de integrações entre sistemas corporativos.',
          'Evolução e modernização de sistemas legados.',
          'Implementação de testes automatizados, análise estática de código e práticas de segurança.',
          'Melhoria de ambientes containerizados e processos de CI/CD.',
        ],
        techStack: ['PHP', 'Laravel', 'Vue.js', 'PostgreSQL', 'Oracle', 'Docker', 'PHPUnit', 'PHPStan', 'GitLab CI/CD']
      },
      {
        company: 'K.education',
        position: 'Desenvolvedor PHP',
        period: 'Jan 2024 - Jun 2026',
        tasks: [
          'Atuação no desenvolvimento e evolução de uma plataforma educacional de ensino de idiomas com alto volume de acessos.',
          'Desenvolvimento e manutenção de APIs REST consumidas por aplicações web e mobile.',
          'Evolução de módulos de gestão acadêmica, cobrindo fluxos de alunos, turmas, notas, presenças e avaliações.',
          'Criação de dashboards administrativos para apoio à tomada de decisão.',
          'Desenvolvimento de módulo de RH para organização de processos internos.',
          'Participação ativa na migração de plataforma de CRM (RD Station).',
          'Implementação do sistema de aulas ao vivo por videoconferência, utilizando Jitsi Meet com autenticação JWT, controle de presença em tempo real, prevenção de acesso simultâneo duplicado e encerramento automático de salas — solução implantada com infraestrutura dedicada na AWS.'
        ],
        techStack: ['PHP', 'Laravel', 'API REST', 'Jitsi Meet', 'JWT', 'AWS', 'SOLID']
      },
      {
        company: 'PagCorp',
        position: 'Desenvolvedor PHP',
        period: 'Jul 2022 - Jan 2024',
        tasks: [
          'Desenvolvimento e sustentação da plataforma de gestão financeira "Acesso do Gestor", com foco em performance, manutenção e evolução da aplicação.',
          'Migração de funcionalidades legadas para Laravel.',
          'Desenvolvimento de módulos financeiros (extratos, faturas e comprovantes).',
          'Otimizações de performance utilizando Redis.',
          'Correção de bugs e evolução contínua da plataforma.',
          'Trabalho colaborativo em equipe utilizando boas práticas de desenvolvimento.'
        ],
        techStack: ['PHP', 'Laravel', 'SQL Server', 'Redis', 'SOLID']
      },
      {
        company: 'Corretora N&G',
        position: 'Analista de suporte de TI Pleno',
        period: 'Mai 2019 - Jun 2022',
        tasks: [
          'Atuação no suporte e sustentação de sistemas do setor de seguros, contribuindo também com o desenvolvimento de funcionalidades backend em PHP/Laravel.',
          'Suporte técnico e análise de sistemas em produção.',
          'Desenvolvimento e manutenção de funcionalidades backend em PHP/Laravel.',
          'Implementação de melhorias e correção de falhas em aplicações.'
        ],
        techStack: ['PHP', 'Laravel', 'SOLID']
      },
      {
        company: 'TOC Terminais de Operação de Cargas Ltda',
        position: 'Técnico de TI',
        period: 'Out 2016 - Mai 2019',
        tasks: [
          'Atuação na infraestrutura de TI e suporte técnico, garantindo a disponibilidade dos sistemas e o funcionamento do ambiente tecnológico da empresa.',
          'Atendimento de Service Desk e suporte aos usuários.',
          'Administração de servidores Windows e Active Directory.',
          'Gerenciamento de backups e manutenção da infraestrutura.'
        ],
        techStack: []
      }
    ]

    const expanded = ref(experiences.map(() => false))

    const toggle = (index) => { expanded.value[index] = !expanded.value[index] }
    const visibleTasks = (experience, index) =>
      expanded.value[index] ? experience.tasks : experience.tasks.slice(0, 3)

    return {
      experiences,
      expanded,
      toggle,
      visibleTasks
    }
  }
}
</script>

<style scoped>
.timeline { border-left: 1px solid var(--border); padding-left: clamp(16px, 3vw, 32px); }
.timeline-entry { padding-block: 24px; }
.timeline-entry:first-child { padding-top: 0; }
.timeline-entry:last-child { padding-bottom: 0; }
.timeline-entry + .timeline-entry { border-top: 1px solid var(--border); }
.timeline-entry::before {
  content: '';
  position: absolute;
  top: 2rem;
  left: calc(-1 * clamp(16px, 3vw, 32px) - 4.5px);
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: var(--muted);
}
.timeline-entry:first-child::before { top: .5rem; }
.timeline-current::before { background: var(--accent); }
.current-role { font-size: clamp(1.25rem, 2.1vw, 1.5rem); }
</style>
