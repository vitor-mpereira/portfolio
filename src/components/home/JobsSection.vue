<template>
  <section id="jobs" tabindex="-1" class="section-space border-t border-[var(--border)]" aria-labelledby="jobs-title">
    <div class="page-width">
      <h2 id="jobs-title" class="section-title">Projetos para clientes</h2>
      <div id="job-list" class="grid gap-6 sm:grid-cols-2">
        <article v-for="job in visibleJobs" :key="job.id" class="flex min-w-0 flex-col border-t border-[var(--border)] pt-4 sm:pt-5">
          <div v-if="job.image" class="aspect-[2/1] w-full overflow-hidden rounded-lg border border-[var(--border)]">
            <img :src="job.image" :alt="'Captura de tela de ' + job.title" loading="lazy" class="h-full w-full object-contain" />
          </div>
          <div class="flex flex-1 flex-col pt-4">
            <h3 class="mb-3">{{ job.title }}</h3>
            <p class="quiet mb-4">{{ job.description }}</p>
            <a v-if="job.link" :href="job.link" target="_blank" rel="noopener noreferrer" class="text-link action-link mt-auto self-start" :aria-label="'Acessar ' + job.title">
              Acessar projeto <ExternalLink :size="16" aria-hidden="true" />
            </a>
          </div>
        </article>
      </div>
      <button v-if="jobs.length > initialCount" type="button" class="button mt-8" aria-controls="job-list" :aria-expanded="expanded" @click="expanded = !expanded">
        {{ expanded ? 'Ver menos' : 'Ver mais projetos' }}
      </button>
    </div>
  </section>
</template>

<script setup>
import { computed, ref } from 'vue'
import { ExternalLink } from 'lucide-vue-next'

const props = defineProps({ jobs: { type: Array, required: true } })
const initialCount = 3
const expanded = ref(false)
const visibleJobs = computed(() => expanded.value ? props.jobs : props.jobs.slice(0, initialCount))
</script>
