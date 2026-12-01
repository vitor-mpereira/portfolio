<template>
  <DefaultLayout>
    <HeroSection />
    <AboutSection />
    <ProjectsSection :projects="projects" />
    <XpSection />
    <JobsSection :jobs="jobs" />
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
        title: 'Task Manager Web',
        description: 'Aplicação para criar, organizar e excluir tarefas em um quadro por etapas, com interface Vue.js integrada ao backend Laravel.',
        highlight: 'Dashboard diário, quadro Kanban e relatórios por período.',
        stack: 'Vue.js · Laravel',
        image: import.meta.env.BASE_URL + 'project-screenshots/task-manager-web.png',
        demo: 'https://kanban.vitormariano.dev.br/',
        demoAccess: { name: 'Tester', email: 'tester@teste.com', password: 'password@' },
        github: 'https://github.com/vitor-mpereira/task-manager-web',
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
        id: 3,
        title: 'Task Manager Api',
        description: 'API REST em Laravel que fornece o backend para a aplicação Task Manager Web.',
        highlight: 'Autenticação com Laravel Sanctum para o quadro Kanban.',
        stack: 'PHP · Laravel · Sanctum',
        image: import.meta.env.BASE_URL + 'project-screenshots/task-manager-api.png',
        demo: 'https://kanban.vitormariano.dev.br/api/documentation',
        github: 'https://github.com/vitor-mpereira/task-manager',
      },
      {
        id: 5,
        title: 'Serviço de OCR e Extração de Dados de Comprovantes com IA.',
        description: 'Projeto de estudo em Laravel que usa OCR e interpretação de texto com IA para processar comprovantes bancários.',
        highlight: 'Extração estruturada de dados a partir de imagens e PDFs.',
        stack: 'Laravel · OCR',
        image: import.meta.env.BASE_URL + 'project-screenshots/ocr-comprovantes.png',
        github: 'https://github.com/vitor-mpereira/ia-receipt'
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
      jobs
    }
  }
}
</script>
