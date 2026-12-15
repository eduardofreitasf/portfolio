<template>
  <SectionWrapper id="projects">
    <div class="section-header">
      <h2>Projects</h2>
      <span class="swipe-hint" aria-hidden="true">Swipe &rarr;</span>
    </div>
    <div class="grid">
      <ProjectCard v-for="p in projects" :key="p.id" :project="p" />
    </div>
  </SectionWrapper>
</template>

<script setup>
import SectionWrapper from "../SectionWrapper.vue";
import ProjectCard from "../ProjectCard.vue";
import { projects } from "../../data/projects.js";
</script>

<style scoped>
.section-header {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 0.75rem;
}

.swipe-hint {
  display: none;
  font-size: 0.75rem;
  font-weight: 600;
  color: var(--color-text-muted);
  letter-spacing: 0.02em;
}

.grid {
  display: grid;
  gap: 1.5rem;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
}

@media (max-width: 768px) {
  .swipe-hint {
    display: inline;
  }

  .grid {
    display: flex;
    overflow-x: auto;
    scroll-snap-type: x mandatory;
    gap: 0.875rem;
    padding: 0.25rem 0 0.75rem;
    -webkit-overflow-scrolling: touch;
    scrollbar-width: none;
  }

  .grid::-webkit-scrollbar {
    display: none;
  }

  .grid > * {
    flex: 0 0 84%;
    scroll-snap-align: start;
  }
}
</style>
