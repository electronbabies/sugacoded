<script setup lang="ts">
defineProps<{
  project: string
  title: string
  summary: string
  status: string
  stack: string[]
  sections: { id: string, label: string }[]
}>()
</script>

<template>
  <article class="case-study">
    <header class="case-study__hero site-container">
      <NuxtLink
        to="/#work"
        class="case-study__back"
      >← Selected work</NuxtLink>

      <div class="case-study__meta">
        <span class="section-heading__eyebrow">Engineering case study</span>
        <span class="project-status"><strong>{{ status }}</strong></span>
      </div>

      <h1 id="case-study-title">
        {{ project }}
      </h1>
      <p class="case-study__title">
        {{ title }}
      </p>
      <p class="case-study__summary">
        {{ summary }}
      </p>
      <slot name="intro" />

      <ul
        class="case-study__stack"
        aria-label="Technology stack"
      >
        <li
          v-for="technology in stack"
          :key="technology"
        >
          {{ technology }}
        </li>
      </ul>
    </header>

    <div class="case-study__body site-container">
      <nav
        class="case-study__nav"
        aria-label="Case study sections"
      >
        <p>Inside the build</p>
        <ol>
          <li
            v-for="section in sections"
            :key="section.id"
          >
            <a :href="`#${section.id}`">{{ section.label }}</a>
          </li>
        </ol>
      </nav>

      <div class="case-study__content">
        <slot />

        <footer class="case-study__contact">
          <h2>Let’s talk engineering.</h2>
          <p>
            Looking for a senior full-stack/backend engineer? I’m open to employment
            and focused contract opportunities. Get in touch to discuss the work
            or what your team needs.
          </p>
          <a
            href="mailto:hello@sugacoded.app"
            class="button button--primary"
          >Discuss an opportunity <span aria-hidden="true">→</span></a>
          <NuxtLink
            to="/#work"
            class="case-study__back"
          >Back to selected work</NuxtLink>
        </footer>
      </div>
    </div>
  </article>
</template>
