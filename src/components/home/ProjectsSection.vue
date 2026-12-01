<template>
  <section id="projects" tabindex="-1" class="section-space border-t border-[var(--border)]" aria-labelledby="projects-title">
    <div class="page-width">
      <div class="section-title flex flex-wrap items-baseline justify-between gap-3">
        <h2 id="projects-title">Projetos</h2>
        <a v-if="showClientProjects" href="#jobs" class="text-link action-link">Projetos para clientes</a>
      </div>
      <div id="project-list" class="grid gap-5 sm:grid-cols-2">
        <article v-for="project in visibleProjects" :key="project.id" class="panel project-card min-w-0" :class="{ 'project-featured': project.id === featuredProjectId }">
          <div v-if="project.image" class="project-media aspect-video overflow-hidden">
            <img :src="project.image" :alt="'Captura de tela de ' + project.title" loading="lazy" class="h-full w-full object-contain" />
          </div>
          <div class="flex flex-1 flex-col p-4 sm:p-6">
            <h3 class="mb-3">{{ project.title }}</h3>
            <p class="quiet mb-4 max-w-[65ch]">{{ project.description }}</p>
            <p v-if="project.highlight" class="mb-3 border-l-2 border-[var(--accent)] pl-3 text-sm font-medium">{{ project.highlight }}</p>
            <p class="quiet mb-4 text-sm">{{ project.stack }}</p>
            <details v-if="project.demoAccess" class="mb-4 border-l-2 border-[var(--border)] pl-3 text-sm">
              <summary class="cursor-pointer font-medium">Acesso à conta de teste</summary>
              <dl class="mt-2 grid grid-cols-[auto_1fr] gap-x-3 gap-y-1">
                <dt>Usuário</dt><dd>{{ project.demoAccess.name }}</dd>
                <dt>E-mail</dt><dd><code class="break-all">{{ project.demoAccess.email }}</code></dd>
                <dt>Senha</dt><dd><code>{{ project.demoAccess.password }}</code></dd>
              </dl>
            </details>
            <div class="mt-auto flex flex-wrap gap-x-5 gap-y-2 border-t border-[var(--border)] pt-4">
              <a v-if="project.demo" :href="project.demo" target="_blank" rel="noopener noreferrer" class="text-link action-link" :aria-label="'Acessar ' + project.title">
                Acessar <ExternalLink :size="16" aria-hidden="true" />
              </a>
              <a v-if="project.github" :href="project.github" target="_blank" rel="noopener noreferrer" class="text-link action-link" :aria-label="(project.githubLabel || 'GitHub') + ' de ' + project.title">
                {{ project.githubLabel || 'GitHub' }} <Github :size="16" aria-hidden="true" />
              </a>
              <a v-if="project.backendGithub" :href="project.backendGithub" target="_blank" rel="noopener noreferrer" class="text-link action-link" :aria-label="'API de ' + project.title">
                API <Github :size="16" aria-hidden="true" />
              </a>
            </div>
          </div>
        </article>
      </div>
      <button v-if="projects.length > initialCount" type="button" class="button mt-8" aria-controls="project-list" :aria-expanded="expanded" @click="expanded = !expanded">
        {{ expanded ? 'Ver menos' : 'Ver todos os projetos' }}
      </button>
    </div>
  </section>
</template>

<script setup>
import { computed, ref } from 'vue'
import { ExternalLink, Github } from 'lucide-vue-next'

const props = defineProps({
  projects: { type: Array, required: true },
  showClientProjects: Boolean
})
const featuredProjectId = 7
const initialCount = 3
const expanded = ref(false)
const visibleProjects = computed(() => expanded.value ? props.projects : props.projects.slice(0, initialCount))
</script>

<style scoped>
.project-card { display: flex; flex-direction: column; overflow: clip; }
.project-media { background: var(--background); border-bottom: 1px solid var(--border); }

@media (min-width: 640px) {
  .project-featured { grid-column: 1 / -1; }
}

@media (min-width: 768px) {
  .project-featured { display: grid; grid-template-columns: minmax(0, 1.25fr) minmax(0, 1fr); }
  .project-featured .project-media { align-self: center; border-bottom: 0; border-right: 1px solid var(--border); }
}
</style>
