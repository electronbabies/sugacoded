<template>
  <div
    id="top"
    class="site-shell"
  >
    <a
      href="#main-content"
      class="skip-link"
    >Skip to content</a>

    <header class="site-header">
      <div class="site-container site-header__inner">
        <a
          href="/#top"
          class="site-brand"
        >
          <img
            src="/brush-stroke-s-1200.webp"
            alt=""
            class="site-brand__logo"
          >

          <span>SugaCoded</span>
        </a>

        <nav
          class="site-nav"
          aria-label="Primary navigation"
        >
          <NuxtLink to="/#work">Work</NuxtLink>
          <NuxtLink to="/#services">Capabilities</NuxtLink>
          <NuxtLink to="/#about">About</NuxtLink>
          <NuxtLink to="/#contact">Contact</NuxtLink>
        </nav>
      </div>
    </header>

    <main
      id="main-content"
      tabindex="-1"
    >
      <slot />
    </main>

    <footer class="site-footer">
      <div class="site-container">
        <div class="site-footer__main">
          <div class="site-footer__identity">
            <a
              href="/#top"
              class="site-footer__brand"
            >
              <img
                src="/brush-stroke-s-1200.webp"
                alt=""
                class="site-footer__logo"
              >

              <span>SugaCoded</span>
            </a>

            <p class="site-footer__tagline">
              The independent practice of a senior full-stack/backend engineer.
            </p>
          </div>

          <nav
            class="site-footer__nav"
            aria-label="Footer navigation"
          >
            <a href="/#work">Work</a>
            <a href="/#services">Capabilities</a>
            <a href="/#about">About</a>
            <a href="mailto:hello@sugacoded.app">Contact</a>
          </nav>

          <div class="site-footer__social">
            <a
              href="https://github.com/electronbabies"
              aria-label="GitHub"
              target="_blank"
              rel="noopener noreferrer"
            >GitHub</a>
            <a
              href="https://www.linkedin.com/company/sugacoded-llc"
              aria-label="LinkedIn"
              target="_blank"
              rel="noopener noreferrer"
            >LinkedIn</a>
          </div>
        </div>

        <div class="site-footer__bottom">
          <span>© {{ new Date().getFullYear() }} SugaCoded LLC</span>
          <span>Software built with care.</span>
        </div>
      </div>
    </footer>
  </div>
</template>
