<template>
  <section ref="experience" id="experience" class="py-20 bg-[#0A0A0A] relative overflow-hidden">
    <!-- Background element for visual interest -->
    <div class="absolute top-0 right-0 w-96 h-96 bg-[#00FFFF] opacity-5 rounded-full blur-3xl -translate-y-1/2 translate-x-1/2"></div>
    <div class="absolute bottom-0 left-0 w-64 h-64 bg-[#39FF14] opacity-5 rounded-full blur-3xl translate-y-1/2 -translate-x-1/2"></div>

    <div class="container mx-auto px-4 relative z-10">
      <h3 class="text-3xl md:text-4xl font-bold mb-16 text-[#00FFFF] text-center uppercase tracking-widest relative inline-block left-1/2 -translate-x-1/2">
        Experiência Profissional
        <span class="absolute -bottom-2 left-0 w-full h-1 bg-gradient-to-r from-[#00FFFF] to-[#39FF14]"></span>
      </h3>

      <div class="max-w-3xl mx-auto relative">
        <!-- Vertical Timeline Line -->
        <div class="absolute left-6 top-2 bottom-2 w-0.5 bg-gradient-to-b from-[#00FFFF] via-[#39FF14]/40 to-transparent"></div>

        <div class="space-y-10">
          <div
            v-for="(experience, index) in experiences"
            :key="experience.company"
            class="relative pl-20 group"
            data-aos="fade-up"
            :data-aos-delay="index * 60"
          >
            <!-- Icon Marker -->
            <div
              class="absolute left-0 top-0 w-12 h-12 rounded-xl flex items-center justify-center border-2 z-10 transition-all duration-300"
              :class="isCurrent(experience)
                ? 'border-[#39FF14] bg-[#39FF14]/10 shadow-[0_0_16px_rgba(57,255,20,0.5)]'
                : 'border-[#00FFFF]/30 bg-[#0A0A0A] group-hover:border-[#39FF14]/60'"
            >
              <span v-if="isCurrent(experience)" class="absolute -inset-1 bg-[#39FF14]/30 rounded-xl animate-ping -z-10"></span>
              <Briefcase class="w-5 h-5" :class="isCurrent(experience) ? 'text-[#39FF14]' : 'text-[#00FFFF]'" />
            </div>

            <!-- Content Card -->
            <div class="bg-[#2C2C2C]/30 backdrop-blur-md p-6 rounded-xl border border-[#333] hover:border-[#00FFFF]/30 transition-all duration-300 hover:shadow-[0_0_20px_rgba(0,255,255,0.06)]">
              <div class="flex flex-wrap items-start justify-between gap-3 mb-4">
                <div class="text-left">
                  <h4 class="text-xl font-bold text-white">{{ experience.company }}</h4>
                  <p class="text-[#39FF14] font-medium">{{ experience.position }}</p>
                </div>
                <div class="flex items-center gap-2 shrink-0">
                  <span
                    v-if="isCurrent(experience)"
                    class="px-2 py-1 text-[10px] font-bold uppercase tracking-wider text-[#39FF14] border border-[#39FF14]/40 bg-[#39FF14]/10 rounded-full"
                  >
                    Atual
                  </span>
                  <span class="px-3 py-1 text-xs font-semibold text-[#00FFFF] border border-[#00FFFF]/30 bg-[#00FFFF]/10 rounded-full whitespace-nowrap">
                    {{ experience.period }}
                  </span>
                </div>
              </div>

              <ul class="space-y-2 mb-2">
                <li
                  v-for="(task, tIndex) in visibleTasks(experience, index)"
                  :key="tIndex"
                  class="flex items-start text-left text-sm text-gray-300 leading-relaxed"
                >
                  <span class="text-[#00FFFF] mr-2 mt-1 shrink-0">▹</span>
                  <span>{{ task }}</span>
                </li>
              </ul>

              <button
                v-if="experience.tasks.length > 3"
                @click="toggle(index)"
                class="text-xs font-bold uppercase tracking-widest text-[#39FF14] hover:text-[#00FFFF] border-b border-[#39FF14] hover:border-[#00FFFF] pb-0.5 transition-all mb-4"
              >
                {{ expanded[index] ? 'Ver menos' : `+${experience.tasks.length - 3} atividades` }}
              </button>

              <div v-if="experience.techStack.length" class="flex flex-wrap gap-2 mt-4">
                <span
                  v-for="tech in experience.techStack"
                  :key="tech"
                  class="px-2 py-1 text-xs font-mono text-[#00FFFF] border border-[#00FFFF]/20 rounded bg-[#00FFFF]/5 hover:bg-[#00FFFF]/15 transition-colors"
                >
                  {{ tech }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
import { ref } from 'vue'
import { Briefcase } from 'lucide-vue-next'

export default {
  name: 'XpSection',
  components: { Briefcase },
  setup() {
    const experiences = [
      {
        company: 'Gover',
        position: 'Desenvolvedor Full Stack',
        period: 'Jun 2026 - Atualmente',
        tasks: [
          'Atuação dentro do Porto de Santos em projetos administrativos.',
          'Desenvolvimento backend em PHP/Laravel e frontend em Vue.js.',
        ],
        techStack: ['PHP', 'Laravel', 'Vue.js', 'Oracle', 'PostgreSQL']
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

    const isCurrent = (experience) => experience.period.includes('Atualmente')
    const toggle = (index) => { expanded.value[index] = !expanded.value[index] }
    const visibleTasks = (experience, index) =>
      expanded.value[index] ? experience.tasks : experience.tasks.slice(0, 3)

    return {
      experiences,
      expanded,
      isCurrent,
      toggle,
      visibleTasks
    }
  }
}
</script>

<style scoped>
/* Optional: Add custom scrollbar for the timeline container if needed */
</style>
