<script setup lang="ts">
const featuredProjects = [
  {
    id: 'langlife',
    number: '01',
    name: 'LangLife',
    category: 'Japanese in context',
    lead: 'Turn a sign you couldn’t read today into words you’ll recognize next time.',
    current: 'In the working build, a learner takes a photo on Android. AI-powered OCR turns the Japanese into text they can study, from a single word to the grammar of a whole sentence.',
    direction: 'Saved vocabulary and sentences come back for personalized review. Broader grammar coverage and public access are planned.',
    image: '/langlife-encounter.webp',
    width: 1448,
    height: 1086,
    alt: 'A phone framing a Japanese shop sign that reads “open for business”.',
    caption: 'Concept illustration · A Japanese shop sign',
    previewUrl: 'https://langlife.sugacoded.app'
  },
  {
    id: 'vimcode',
    number: '02',
    name: 'VimCode',
    category: 'Developer training',
    lead: 'Use AI to become more productive. Use VimCode to keep your skills sharp.',
    current: 'The internal trainer builds Neovim fluency with exercises like renaming a function across files. Developers make the edit, check that unrelated code is untouched and revisit the result in their local history.',
    direction: 'The broader curriculum we’re planning is about engineering judgment: reading unfamiliar code, writing and debugging it, and deciding in review which AI suggestions to keep.',
    image: '/vimcode-neovim-practice.svg',
    width: 512,
    height: 384,
    alt: 'The Neovim cursor rests on forEach in a Vue form. Its busy flag resets before the asynchronous writes finish.',
    caption: 'Lesson concept · Debugging an async Vue form',
    previewUrl: 'https://vimcode.sugacoded.app'
  }
]

const commercialProjects = [
  {
    id: 'social-rotation',
    number: '03',
    name: 'Social Rotation',
    category: 'Social media automation',
    description: 'A scheduling tool for teams that publish recurring content. Organize posts into buckets and rotate them across social platforms without rebuilding the calendar each week.',
    url: 'https://my.socialrotation.app/login',
    linkText: 'Social Rotation sign-in'
  },
  {
    id: 'reviewly',
    number: '04',
    name: 'Reviewly.ai',
    category: 'Review management SaaS',
    description: 'Reviewly.ai connects to Google Business Profile, automates SMS review requests and helps businesses draft replies with AI. Customers can also leave feedback by QR code or NFC tap.',
    url: 'https://reviewly.ai',
    linkText: 'Visit Reviewly.ai'
  }
]
</script>

<template>
  <div class="home">
    <section class="hero">
      <div class="site-container hero__inner">
        <div class="hero__content">
          <span class="hero__eyebrow">Independent software company</span>

          <h1 class="hero__title">
            Software should solve problems,
            <em>not create new ones.</em>
          </h1>

          <p class="hero__description">
            SugaCoded builds tools for learning and for the work people do every day.
            We care as much about the person using the software as the person
            who will have to maintain it.
          </p>

          <div class="hero__actions">
            <a
              href="#work"
              class="button button--primary"
            >
              See the work
            </a>

            <a
              href="#contact"
              class="button button--text"
            >
              Get in touch
              <span aria-hidden="true">→</span>
            </a>
          </div>
        </div>

        <div
          class="hero__mark"
          aria-hidden="true"
        >
          <img
            src="/brush-stroke-s-1200.webp"
            width="1200"
            height="800"
            alt=""
          >
        </div>
      </div>
    </section>
    <section
      id="work"
      class="work"
    >
      <div class="site-container">
        <header class="section-heading">
          <span class="section-heading__eyebrow">Selected work</span>

          <h2 class="section-heading__title">
            Built around the problem,
            <em>not the pitch.</em>
          </h2>
        </header>

        <article
          v-for="project in featuredProjects"
          :id="project.id"
          :key="project.id"
          class="featured-project"
        >
          <figure class="featured-project__preview">
            <img
              :src="project.image"
              :alt="project.alt"
              :width="project.width"
              :height="project.height"
              loading="lazy"
              decoding="async"
              class="featured-project__image"
            >
            <figcaption>{{ project.caption }}</figcaption>
          </figure>

          <div class="featured-project__content">
            <div class="featured-project__meta">
              <span>{{ project.number }} / {{ project.category }}</span>
              <span>In development</span>
            </div>

            <h3>{{ project.name }}</h3>

            <p class="featured-project__lead">
              {{ project.lead }}
            </p>

            <p class="featured-project__description">
              {{ project.current }}
            </p>

            <p class="featured-project__description">
              {{ project.direction }}
            </p>

            <a
              v-if="project.previewUrl"
              :href="project.previewUrl"
              target="_blank"
              rel="noopener noreferrer"
              class="project-link"
            >
              View {{ project.name }} preview
              <span aria-hidden="true">→</span>
            </a>
          </div>
        </article>
        <div class="project-list">
          <article
            v-for="project in commercialProjects"
            :id="project.id"
            :key="project.id"
            class="project-card"
          >
            <div class="project-card__meta">
              <span>{{ project.number }}</span>
              <span>{{ project.category }}</span>
            </div>

            <h3>{{ project.name }}</h3>
            <p>{{ project.description }}</p>

            <div class="project-card__footer">
              <div class="project-status">
                <Icon
                  name="i-lucide-circle-check"
                  aria-hidden="true"
                />
                <strong>Live Product</strong>
              </div>

              <a
                :href="project.url"
                target="_blank"
                rel="noopener noreferrer"
                class="project-link"
              >
                {{ project.linkText }}
                <span aria-hidden="true">→</span>
              </a>
            </div>
          </article>
        </div>
      </div>
    </section>
    <section
      id="about"
      class="about"
    >
      <div class="site-container about__inner">
        <div class="about__heading">
          <span class="section-heading__eyebrow">About SugaCoded</span>

          <h2>
            Good software gets
            <em>out of the way.</em>
          </h2>
        </div>

        <div class="about__content">
          <p class="about__lead">
            A good tool leaves the person using it more capable. Sometimes that
            means recognizing a word without reaching for a translation.
            Sometimes it means spotting the flaw in a suggested fix.
          </p>

          <p>
            We welcome AI in that process. Getting a quick answer is useful.
            Being able to explain it, question it and apply it somewhere new
            is the part we design for.
          </p>

          <p>
            The same care goes into the engineering. We choose technology for the
            problem in front of us and keep the design simple enough to understand,
            reliable enough to depend on, and straightforward to change.
          </p>
        </div>
      </div>
    </section>
    <section
      id="services"
      class="capabilities"
    >
      <div class="site-container">
        <div class="capabilities__header">
          <h2 class="section-heading__eyebrow">
            Capabilities
          </h2>
        </div>

        <div class="capabilities__grid">
          <div class="capability">
            <span class="capability__number">01</span>
            <h3>Product Development</h3>
            <p>
              From initial ideas to production applications — architecture, backend
              systems, interfaces, APIs, integrations, deployment, and the pieces
              required to turn a concept into software people can actually use.
            </p>
          </div>

          <div class="capability">
            <span class="capability__number">02</span>
            <h3>Systems Integration</h3>
            <p>
              APIs, authentication, messaging, payments, third-party platforms,
              background processing, automation, and the infrastructure connecting
              them — built with security, reliability, and maintainability in mind.
            </p>
          </div>

          <div class="capability">
            <span class="capability__number">03</span>
            <h3>Existing Software</h3>
            <p>
              Feature development, debugging, modernization, performance work, and
              extending mature applications without introducing unnecessary
              complexity.
            </p>
          </div>

          <div class="capability">
            <span class="capability__number">04</span>
            <h3>Focused Business Sites</h3>
            <p>
              Polished responsive websites for service businesses that need to explain
              their offer, establish trust, and turn visits into useful inquiries
              without unnecessary product complexity.
            </p>
          </div>
        </div>
      </div>
    </section>
    <section
      id="contact"
      class="contact"
    >
      <div class="site-container contact__inner">
        <div>
          <span class="contact__eyebrow">Have something to build?</span>

          <h2>
            Build something
            <em>useful.</em>
          </h2>
        </div>

        <div class="contact__action">
          <p>
            Tell us what you’re trying to build, or where the software you
            already use is getting in the way.
          </p>

          <a
            href="mailto:hello@sugacoded.app"
            class="contact__link"
          >
            Get in touch
            <span aria-hidden="true">→</span>
          </a>
        </div>
      </div>
    </section>
  </div>
</template>
