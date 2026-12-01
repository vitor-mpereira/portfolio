<template>
  <DefaultLayout>
    <HeroSection />
    <AboutSection />
    <ProjectsSection :projects="projects" :show-client-projects="showClientProjects" />
    <XpSection />
    <JobsSection v-if="showClientProjects" :jobs="jobs" />
  </DefaultLayout>
</template>

<script>
import DefaultLayout from '@/layouts/DefaultLayout.vue'
import HeroSection from '@/components/home/HeroSection.vue'
import XpSection from '@/components/home/XpSection.vue'
import ProjectsSection from '@/components/home/ProjectsSection.vue'
import AboutSection from '@/components/home/AboutSection.vue'
import JobsSection from '@/components/home/JobsSection.vue'


export default {
  name: 'HomeView',
  components: {
    DefaultLayout,
    HeroSection,
    AboutSection,
    ProjectsSection,
    XpSection,
    JobsSection
  },
  setup() {
    const projects = [
      {
        id: 7,
        title: 'MetaVaga - Gerenciador de Estudos',
        description: 'Plataforma gamificada para organizar ciclos de estudo e acompanhar o edital de concursos, com conquistas e modo escuro nativo.',
        highlight: 'Métricas por questão e histórico de progresso.',
        stack: 'Laravel 12 · Tailwind CSS v4 · Alpine.js',
        image: import.meta.env.BASE_URL + 'metavaga.png',
        demo: 'https://concurso-tracker.vitormariano.dev.br/login',
        demoAccess: { name: 'Tester', email: 'tester@metavaga.example', password: 'tester@teste123' },
        github: 'https://github.com/VitorMariano-hub/concurso-tracker'
      },
      {
        id: 1,
        title: 'Task Manager',
        description: 'Kanban diário para organizar tarefas, acompanhar o progresso e consultar o histórico. A interface Vue 3 consome uma API REST em Laravel com autenticação Sanctum.',
        highlight: 'Dashboard diário, quadro Kanban e relatórios por período.',
        stack: 'Vue.js · Laravel',
        image: import.meta.env.BASE_URL + 'project-screenshots/task-manager-web.png',
        demo: 'https://kanban.vitormariano.dev.br/',
        demoAccess: { name: 'Tester', email: 'tester@teste.com', password: 'password@' },
        github: 'https://github.com/vitor-mpereira/task-manager-web',
        githubLabel: 'Frontend',
        backendGithub: 'https://github.com/vitor-mpereira/task-manager',
      },
      {
        id: 2,
        title: 'Sistema de Enquetes',
        description: 'Sistema de votação pública com resultados por opção e painel administrativo para publicar e moderar enquetes.',
        highlight: 'Votação sem cadastro, com confirmação do voto e resultados em porcentagem.',
        stack: 'Laravel',
        image: import.meta.env.BASE_URL + 'project-screenshots/sistema-de-enquetes.png',
        demo: 'https://polls.vitormariano.dev.br/',
        github: 'https://github.com/vitor-mpereira/polls-system-web',
      },
      {
        id: 6,
        title: 'Wildbeast',
        description: 'Site criado para apresentar o conceito visual Wildbeast.',
        highlight: 'Layout responsivo em uma página.',
        stack: 'HTML · CSS',
        image: import.meta.env.BASE_URL + 'project-screenshots/wildbeast.png',
        demo: 'https://vitormariano-hub.github.io/Wildbeast',
        github: 'https://github.com/vitor-mpereira/Wildbeast'
      },
    ]

    const jobs = [
       {
        id: 1,
        title: 'Loja Virtual - Vanilla Store',
        description: 'Configuração e personalização completa da loja virtual na plataforma Nuvemshop, incluindo registro de domínio, integração com sistemas de pagamento e frete, ajustes de design, otimizações de SEO e performance, além de melhorias na experiência do usuário. Suporte nas configurações da loja para uma operação eficiente e segura.',
        link: 'https://www.storevanilla.com.br/',
        image: import.meta.env.BASE_URL + 'project-screenshots/vanilla-store.png',
      },
      {
        id: 2,
        title: 'Site Institucional - WM Express',
        description: 'Projeto completo realizado de ponta a ponta: desenvolvimento do site responsivo, registro de domínio, configuração de hospedagem, deploy, SEO on-page, integração com Google Meu Negócio e suporte inicial em campanhas Google Ads. Foco total em performance, usabilidade e presença digital.',
        link: 'https://wmexpress.com.br/',
        image: import.meta.env.BASE_URL + 'project-screenshots/wm-express.png',
      }
    ];

    return {
      projects,
      jobs,
      showClientProjects: import.meta.env.VITE_SHOW_CLIENT_PROJECTS === 'true'
    }
  }
}
</script>
