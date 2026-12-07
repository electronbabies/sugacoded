<script setup lang="ts">
definePageMeta({
  title: 'SugaCoded — Senior full-stack & backend engineer',
  description: 'The independent practice of a senior full-stack/backend engineer with 20+ years of experience. PHP, Laravel, MySQL, JavaScript, Vue, Nuxt and TypeScript. Open to employment and contract opportunities.'
})
</script>

<template>
  <div class="home">
    <section class="hero">
      <div class="site-container hero__inner">
        <div class="hero__content">
          <span class="hero__eyebrow">Senior full-stack / backend engineer</span>

          <h1 class="hero__title">
            Software should solve problems,
            <em>not create new ones.</em>
          </h1>

          <p class="hero__description">
            I’m the engineer behind SugaCoded, with <strong>20+ years of software
              development experience</strong>. I architect, build, debug, and maintain
            substantial applications — from databases and APIs to the interfaces
            people use.
          </p>

          <p class="hero__stack">
            <span>Core stack</span>
            PHP · Laravel · MySQL · JavaScript · Vue · Nuxt · TypeScript
          </p>

          <p class="hero__availability">
            Available for senior engineering employment and focused contract opportunities.
          </p>

          <div class="hero__actions">
            <a
              href="#work"
              class="button button--primary"
            >
              Explore engineering work
            </a>

            <a
              href="#contact"
              class="button button--text"
            >
              Discuss an opportunity
              <span aria-hidden="true">→</span>
            </a>
          </div>
        </div>

        <div
          class="hero__mark"
          aria-hidden="true"
        >
          <img
            src="/brush-stroke-s.png"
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

        <nav
          class="project-index"
          aria-label="Jump to a project"
        >
          <a href="#langlife">
            <strong>LangLife <span aria-hidden="true">↓</span></strong>
            <span>Android, API &amp; study interface</span>
            <small>In development · Case study available</small>
          </a>
          <a href="#vimcode">
            <strong>VimCode <span aria-hidden="true">↓</span></strong>
            <span>Native tooling &amp; reliability</span>
            <small>In development · Case study available</small>
          </a>
          <a href="#reviewly">
            <strong>Reviewly.ai <span aria-hidden="true">↓</span></strong>
            <span>Review-management SaaS</span>
            <small>Live product</small>
          </a>
        </nav>

        <article
          id="langlife"
          class="featured-project"
        >
          <figure class="featured-project__preview">
            <div class="featured-project__visual featured-project__visual--image">
              <img
                src="/langlife_main_pic.png"
                alt="LangLife concept illustration of capturing a Japanese shop sign for language study"
                width="1448"
                height="1086"
                loading="lazy"
                decoding="async"
                class="featured-project__image"
              >

              <span class="featured-project__number">01</span>
            </div>

            <figcaption>Product concept illustration</figcaption>
          </figure>

          <div class="featured-project__content">
            <div class="featured-project__meta">
              <span>Contextual Japanese Learning</span>
            </div>

            <h3>LangLife</h3>

            <p class="featured-project__lead">
              Turn the Japanese you encounter in real life into something
              you can actually learn from.
            </p>

            <p class="featured-project__description">
              A Japanese-learning product in development, bringing together Android
              photo capture, OCR processing, and a web study interface. Designed to
              turn captured sentences, vocabulary, and comprehension gaps into
              personalized review.
            </p>

            <div class="project-card__footer">
              <div class="project-status">
                <Icon name="i-lucide-rocket" />
                <strong>In Development</strong>
              </div>

              <div class="project-card__tags">
                <span>
                  <Icon name="i-simple-icons-laravel" />
                  Laravel
                </span>

                <span>
                  <Icon name="i-simple-icons-nuxtdotjs" />
                  Nuxt
                </span>

                <span>
                  <Icon name="i-simple-icons-android" />
                  Android
                </span>

                <span>
                  <Icon name="i-lucide-scan-text" />
                  OCR
                </span>

                <span>
                  <Icon name="i-lucide-languages" />
                  Japanese NLP
                </span>
              </div>

              <NuxtLink
                to="/work/langlife"
                class="project-link"
              >
                Read LangLife case study <span aria-hidden="true">→</span>
              </NuxtLink>

              <a
                href="https://langlife.sugacoded.app"
                target="_blank"
                rel="noopener noreferrer"
                class="project-link"
                aria-label="View product preview for LangLife"
              >
                View product preview
                <span aria-hidden="true">→</span>
              </a>
            </div>
          </div>
        </article>
        <article
          id="vimcode"
          class="project-card project-card--vimcode"
        >
          <div class="project-card__content">
            <div class="project-card__meta">
              <span class="project-number">02</span>
            </div>

            <h3>VimCode</h3>

            <p class="project-card__lead">
              Use AI to become more productive. Use VimCode to keep your skills sharp.
            </p>

            <p class="project-card__description">
              A Neovim-native developer training platform in active development.
              The working internal build offers four PHP editing challenges,
              validates submitted code, and saves local results with Bronze/Silver
              feedback and challenge history.
            </p>

            <p class="project-card__description">
              A Laravel/MySQL API and Nuxt web companion provide accounts,
              challenge discovery, and progress reporting from uploaded summaries.
              Native practice works independently of the web platform.
            </p>

            <div class="project-card__footer">
              <div class="project-status">
                <Icon name="i-lucide-rocket" />
                <strong>In Development</strong>
              </div>

              <div class="project-card__tags">
                <span>
                  <Icon name="i-simple-icons-neovim" />
                  Neovim / Lua
                </span>

                <span>
                  <Icon name="i-simple-icons-laravel" />
                  Laravel
                </span>

                <span>
                  <Icon name="i-simple-icons-mysql" />
                  MySQL
                </span>

                <span>
                  <Icon name="i-simple-icons-nuxtdotjs" />
                  Nuxt 4 / Vue 3
                </span>

                <span>
                  <Icon name="i-simple-icons-typescript" />
                  TypeScript
                </span>
              </div>

              <NuxtLink
                to="/work/vimcode"
                class="project-link"
              >
                Read VimCode case study
                <span aria-hidden="true">→</span>
              </NuxtLink>
            </div>

            <details class="project-engineering">
              <summary>Explore VimCode engineering</summary>

              <h4>The engineering problem</h4>
              <p>
                Keep practice inside the real editor while making results reliable
                across further edits, failed saves, and restarts. This brings
                together editor lifecycle management, persistence, API design,
                and an authenticated web interface.
              </p>

              <h4>Decisions that matter</h4>
              <ul>
                <li>
                  Validate a frozen submission against a versioned challenge.
                  The current validator checks exact text and preserved files,
                  independently of the editing commands used.
                </li>
                <li>
                  Save asynchronously and distinguish a correct result from a
                  confirmed save. Retries retain the original attempt rather
                  than grading newer edits.
                </li>
                <li>
                  Use shared contracts across Lua, PHP, and TypeScript. The API
                  scopes records to the authenticated account and preserves
                  original results and award policies.
                </li>
              </ul>

              <h4>Verification</h4>
              <p>
                Native validation, four-challenge catalog, and real-store restart
                checks passed on 23 November 2026, including injected save failures
                and delayed callbacks. Separate API/web verification reports record
                MySQL concurrency tests and real-browser authentication, history,
                account isolation, and deletion checks.
              </p>

              <h4>Still in development</h4>
              <p>
                Automatic native sync, language and framework mastery, comprehension
                and engineering-judgment assessment, AI-assisted weakness detection
                and challenge generation, context-aware Vim coaching, coding-specific
                keyboard training, adaptive retention, and richer achievements are
                planned. Current awards describe task completion and recorded
                in-app assistance; they do not establish proficiency.
              </p>
            </details>
          </div>

          <div class="project-card__preview">
            <div class="project-card__meta project-card__meta--subtitle">
              <span>Neovim-native developer practice</span>
            </div>

            <figure class="vimcode-architecture">
              <div class="vimcode-architecture__native">
                <span class="vimcode-architecture__label">Local practice · Lua</span>
                <h4>Real Neovim. Your editing workflow.</h4>
                <ol>
                  <li>Choose a versioned challenge</li>
                  <li>Edit and validate a frozen submission</li>
                  <li>Save the result and revisit local history</li>
                </ol>
              </div>

              <div class="vimcode-architecture__companion">
                <span class="vimcode-architecture__label">Web companion · Internal foundation</span>
                <p><strong>Nuxt 4 / Vue 3 / TypeScript</strong><br>Challenge discovery, accounts, recorded progress</p>
                <p class="vimcode-architecture__boundary">
                  <span aria-hidden="true">↕</span> Versioned HTTP contract
                </p>
                <p><strong>Laravel API / MySQL</strong><br>Authentication, account-scoped history, deletion</p>
              </div>

              <p class="vimcode-architecture__note">
                Web/API integration is implemented. Automatic synchronization
                from Neovim is planned; signing in does not upload local history.
              </p>

              <figcaption>Architecture overview · In-development implementation</figcaption>
            </figure>
          </div>
        </article>
        <div class="project-list">
          <article
            id="social-rotation"
            class="project-card"
          >
            <div class="project-card__meta">
              <span class="project-number">03</span>
              <span>Social Media Automation</span>
            </div>

            <h3>Social Rotation</h3>

            <p>
              A social media SaaS for scheduling and rotating recurring content across
              multiple platforms, with content buckets, automated publishing, custom
              branding, and performance analytics.
            </p>

            <div class="project-card__footer">
              <div class="project-status">
                <Icon name="i-lucide-circle-check" />
                <strong>Live Product</strong>
              </div>

              <div class="project-card__tags">
                <span>
                  <Icon name="i-simple-icons-laravel" />
                  Laravel
                </span>

                <span>
                  <Icon name="i-lucide-share-2" />
                  Social APIs
                </span>

                <span>
                  <Icon name="i-lucide-repeat-2" />
                  Automation
                </span>

                <span>
                  <Icon name="i-lucide-image" />
                  Content Workflows
                </span>
              </div>

              <a
                href="https://my.socialrotation.app/login"
                target="_blank"
                rel="noopener noreferrer"
                class="project-link"
                aria-label="Product sign-in for Social Rotation"
              >
                Product sign-in
                <span aria-hidden="true">→</span>
              </a>
            </div>
          </article>

          <article
            id="reviewly"
            class="project-card"
          >
            <div class="project-card__meta">
              <span class="project-number">04</span>
              <span>Review Management SaaS</span>
            </div>

            <h3>Reviewly.ai</h3>

            <p>
              A Google review-management SaaS with SMS feedback requests, QR and NFC
              collection, AI-assisted review and response workflows, and performance
              tracking for businesses.
            </p>

            <div class="project-card__footer">
              <div class="project-status">
                <Icon name="i-lucide-circle-check" />
                <strong>Live Product</strong>
              </div>

              <div class="project-card__tags">
                <span>
                  <Icon name="i-simple-icons-laravel" />
                  Laravel
                </span>

                <span>
                  <Icon name="i-lucide-message-square-text" />
                  Twilio
                </span>

                <span>
                  <Icon name="i-simple-icons-google" />
                  Google Business
                </span>

                <span>
                  <Icon name="i-lucide-qr-code" />
                  QR &amp; NFC
                </span>
              </div>

              <a
                href="https://reviewly.ai"
                target="_blank"
                rel="noopener noreferrer"
                class="project-link"
                aria-label="Visit product site for Reviewly.ai"
              >
                Visit product site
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
            SugaCoded is my independent engineering practice, built around a simple
            idea: understand the problem first, then write the software.
          </p>

          <p>
            Across 20+ years of software development, my work spans PHP and Laravel
            backends, MySQL and relational data design, JavaScript, Vue, Nuxt and
            TypeScript interfaces, APIs, authentication, third-party integrations,
            background processing, and Linux infrastructure.
          </p>

          <p>
            The approach is straightforward: build software that's understandable, maintainable, and useful. Avoid unnecessary complexity. Choose technology because it fits the problem, not because it's fashionable.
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
          <span class="section-heading__eyebrow">Capabilities</span>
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
          <span class="contact__eyebrow">A role to fill? A product to build?</span>

          <h2>
            Build something
            <em>useful.</em>
          </h2>
        </div>

        <div class="contact__action">
          <p>
            I’m available for senior full-stack/backend engineering employment and
            focused contract opportunities. Let’s talk about your team, your product,
            or the system you need to improve.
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
