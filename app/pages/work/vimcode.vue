<script setup lang="ts">
definePageMeta({
  title: 'VimCode engineering case study — SugaCoded',
  description: 'Inside a Neovim-native training platform: immutable submissions, asynchronous local persistence, Laravel/MySQL APIs, Nuxt account isolation, and verified failure recovery.'
})

const sections = [
  { id: 'purpose', label: 'Problem & purpose' },
  { id: 'working', label: 'What works today' },
  { id: 'architecture', label: 'Architecture' },
  { id: 'decisions', label: 'Decisions & tradeoffs' },
  { id: 'security', label: 'Accounts & data' },
  { id: 'verification', label: 'Verification' },
  { id: 'engineering', label: 'Engineering takeaways' },
  { id: 'next', label: 'Still in development' }
]

const stack = ['Neovim / Lua', 'PHP / Laravel', 'MySQL', 'Nuxt 4 / Vue 3', 'TypeScript']
</script>

<template>
  <EngineeringCaseStudy
    project="VimCode"
    title="What should a saved result mean after the code changes?"
    summary="A developer can submit an unsaved buffer and keep editing. VimCode freezes the submission against its challenge revision, so a failed save can be retried without scoring a different edit."
    status="In development"
    :stack="stack"
    :sections="sections"
  >
    <template #intro>
      <p class="case-study__positioning">
        Use AI to become more productive. Use VimCode to keep your skills sharp.
      </p>
      <p class="case-study__snapshot">
        Original engineering snapshot · <time datetime="2026-11-23">23 November 2026</time>
      </p>
    </template>

    <section
      id="purpose"
      class="case-study__section"
      aria-labelledby="purpose-title"
    >
      <h2 id="purpose-title">
        Practice that fits the way developers work.
      </h2>
      <p>
        AI can accelerate delivery while deliberate practice remains valuable.
        VimCode’s purpose is to make that practice concrete: work on real source
        files inside Neovim, preserve what matters, and get feedback grounded in
        what was actually submitted.
      </p>
      <p>
        The product is a game-like, continuous developer training platform. Its
        longer-term goal spans programming comprehension, engineering judgment,
        implementation, Vim editing, and coding-specific keyboard skills. The
        current build establishes the editing and result-history foundation;
        broader learning assessment is still planned.
      </p>
      <div class="case-study__callout">
        <strong>The engineering challenge</strong>
        <p>
          A result should still mean the same thing after the user keeps editing,
          switches challenges, retries a failed save, or returns in another session.
        </p>
      </div>
    </section>

    <section
      id="working"
      class="case-study__section"
      aria-labelledby="working-title"
    >
      <h2 id="working-title">
        What works in the internal build.
      </h2>
      <div class="case-study__cards">
        <div>
          <h3>Native practice</h3>
          <ul>
            <li>Four reviewed, versioned PHP editing challenges in real Neovim.</li>
            <li>Unsaved-buffer submission, exact-text validation, and file-preservation checks.</li>
            <li>Authored hints, alternatives, retries, and Bronze/Silver feedback.</li>
            <li>Asynchronous result saving and history recovered after an editor restart.</li>
          </ul>
        </div>
        <div>
          <h3>Web and API foundation</h3>
          <ul>
            <li>Registration, sign-in, session handling, and account deletion.</li>
            <li>Challenge discovery and exact-revision detail.</li>
            <li>Account-owned uploaded summaries, history, and recorded progress.</li>
            <li>Remote attempt deletion with reconciliation and replay protection.</li>
          </ul>
        </div>
      </div>
      <p>
        Native practice needs no account or remote service. The API accepts selected
        summaries, and the companion displays them. <strong>Automatic native sync
          is not implemented:</strong> signing in does not upload local history.
        API upload and browser flows have been exercised through integration tests.
      </p>

      <figure class="case-study__screenshot">
        <a
          href="/vimcode-recorded-practice.webp"
          target="_blank"
          rel="noopener noreferrer"
          aria-label="Open the VimCode demonstration screenshot at full size in a new tab"
        >
          <img
            src="/vimcode-recorded-practice.webp"
            alt="VimCode web companion displaying two uploaded test attempts and original awards grouped by policy version for a synthetic account."
            width="1440"
            height="950"
            loading="lazy"
            decoding="async"
          >
        </a>
        <figcaption>
          <strong>Actual web companion · Synthetic demonstration account · 23 November 2026.</strong>
          Cropped from a real Laravel/browser integration check. The counters come
          from uploaded test summaries, not measured learner performance or product
          usage. Select the image to view it at full size.
        </figcaption>
      </figure>
    </section>

    <section
      id="architecture"
      class="case-study__section"
      aria-labelledby="architecture-title"
    >
      <h2 id="architecture-title">
        Local practice. A complementary web platform.
      </h2>
      <p>
        Lua integrates with Neovim’s buffers and lifecycle. Laravel handles account
        and catalog operations, MySQL holds relational ownership and immutable
        records, and Nuxt/Vue provides the typed web interface. Shared versioned
        contracts define the boundaries between them.
      </p>

      <figure class="case-diagram">
        <div class="case-diagram__lanes">
          <div class="case-diagram__native">
            <h3>Native practice · Lua</h3>
            <ol>
              <li><strong>Reviewed challenge</strong><span>Versioned content and preservation rules</span></li>
              <li><strong>Real Neovim buffer</strong><span>Edit with your normal workflow</span></li>
              <li><strong>Frozen submission</strong><span>Exact-text validation and original award</span></li>
              <li><strong>Local attempt store</strong><span>Asynchronous save, retry, and restart history</span></li>
            </ol>
          </div>
          <div class="case-diagram__web">
            <h3>Web companion</h3>
            <ol>
              <li><strong>Nuxt 4 / Vue 3 / TypeScript</strong><span>Catalog, accounts, recorded history</span></li>
              <li><strong>Versioned HTTP contract</strong><span>Cookie-authenticated account requests</span></li>
              <li><strong>Laravel / MySQL</strong><span>Account ownership, immutable summaries, deletion</span></li>
            </ol>
          </div>
        </div>
        <p class="case-diagram__boundary">
          <strong>Integration-tested boundary:</strong> a test harness uploads a
          native-produced summary to the API. This is separate from the planned
          end-user native synchronization feature.
        </p>
        <figcaption>
          Implemented component responsibilities. Native validation and local
          persistence operate independently of the web platform.
        </figcaption>
      </figure>

      <h3>Code organized around responsibilities</h3>
      <p>
        The plugin separates package loading, workspaces, snapshot capture,
        validation, assessment, UI, observation, and storage. Laravel separates
        controllers, application services, contract support, and migrations.
        Nuxt uses typed API utilities, account-scoped resources, and reusable
        interface components. The web companion presents results without
        introducing another grading engine.
      </p>
    </section>

    <section
      id="decisions"
      class="case-study__section"
      aria-labelledby="decisions-title"
    >
      <h2 id="decisions-title">
        Decisions that make the results dependable.
      </h2>

      <h3>01 · Freeze the submission, not the editor</h3>
      <p>
        Submission captures a snapshot tied to the exact reviewed challenge revision.
        Later buffer edits do not alter that result. Retrying an exercise creates a
        new attempt; retrying a save retains the original record. Correctness is
        independent of the editing commands used.
      </p>
      <p>
        <strong>Tradeoff:</strong> exact canonical text and file-set validation are
        deterministic and require no PHP runtime during practice. They do not
        establish general semantic equivalence between different implementations.
      </p>

      <h3>02 · Keep correctness separate from save confirmation</h3>
      <p>
        A correct edit can be followed by a failed save. Asynchronous filesystem
        operations and scheduled editor-safe callbacks keep persistence out of the
        editing path. Records publish without replacing an existing attempt;
        acknowledgement follows file and directory synchronization.
      </p>
      <p>
        The interface distinguishes validation from pending, confirmed, or uncertain
        persistence. Repeating the same save can confirm the existing record.
        Conflicting content under the same identity is rejected, and delayed callbacks
        cannot repaint a newer attempt’s view.
      </p>
      <p>
        <strong>Tradeoff:</strong> local history reads validate records and retain a
        bounded page in memory, but scan the stored history rather than using a
        persistent index. Asynchronous I/O is not a claim of constant-time lookup.
      </p>

      <h3>03 · Preserve meaning across versions and retries</h3>
      <p>
        Content, schema, validator, and award-policy versions are distinct. Original
        results keep their historical meaning rather than being silently rescored.
        The API recognizes repeated identical uploads and rejects a different payload
        under the same account/attempt identity.
      </p>
      <p>
        MySQL transactions and account-row locks serialize competing operations.
        Deletion records prevent an older upload from resurrecting a removed attempt;
        synchronization generations require clients to reconcile after deletion.
      </p>
      <p>
        <strong>Tradeoff:</strong> account-level serialization simplifies correctness
        but limits concurrent writes within one account. Versioned contracts also
        require explicit compatibility work as the learning system grows.
      </p>
    </section>

    <section
      id="security"
      class="case-study__section"
      aria-labelledby="security-title"
    >
      <h2 id="security-title">
        Ownership is enforced on both sides of the API.
      </h2>
      <p>
        Laravel’s browser-cookie authentication includes CSRF handling, session
        rotation, logout, and password-confirmed account deletion. The authenticated
        account determines access. Profile or device identifiers inside uploaded
        summaries do not grant authority over another account’s records.
      </p>
      <p>
        The data model separates challenge revisions and catalog membership from
        account-owned attempts, deletion records, and ordered account changes.
        Composite uniqueness protects each account/attempt pair; database guards
        reject ordinary updates to immutable attempt and challenge rows.
      </p>
      <p>
        In Nuxt, account changes invalidate delayed responses and clear private
        views. Private screens use client rendering and no-store responses, and
        authentication does not depend on bearer tokens in browser storage.
        Server authorization still applies to every private request.
      </p>
      <p>
        These controls belong to an internal account foundation. Recovery, email
        verification, and public-service operations remain release work.
      </p>
    </section>

    <section
      id="verification"
      class="case-study__section"
      aria-labelledby="verification-title"
    >
      <h2 id="verification-title">
        Evidence beyond the happy path.
      </h2>
      <p>
        The examples below are a dated verification snapshot from
        <time datetime="2026-11-23">23 November 2026</time>. Native suites were
        independently rerun during the portfolio audit. API and web results come
        from separate component verification reports, with their implementation
        and test definitions reviewed during that audit.
      </p>

      <div class="case-study__evidence">
        <article>
          <span class="case-study__evidence-label">Native · Headless execution</span>
          <h3>A result survives further edits and a restart</h3>
          <p>
            The engine suite checks unsaved submissions, immutable copies, package
            integrity, and invalid edits using a test-double store. Separate catalog
            and real-store suites exercise all four challenges and recover eight
            original attempt records in another Neovim process.
          </p>
        </article>
        <article>
          <span class="case-study__evidence-label">Persistence · Real-store fault injection</span>
          <h3>A failed save does not become a failed challenge</h3>
          <p>
            Injected write and directory-sync failures preserve the original result.
            Retrying confirms the same record without overwriting it. Delayed saves
            and reordered history callbacks cannot replace a newer result view.
          </p>
        </article>
        <article>
          <span class="case-study__evidence-label">API · Recorded MySQL integration</span>
          <h3>Races, replay, and ownership are exercised</h3>
          <p>
            The API report records 31 passing tests and 632 assertions. Scenarios
            include identical/conflicting upload races, a lost acknowledgement,
            deletion versus upload, account isolation, and the exact round trip of
            a real native-produced summary.
          </p>
        </article>
        <article>
          <span class="case-study__evidence-label">Web · Recorded browser integration</span>
          <h3>Real sessions, synthetic practice data</h3>
          <p>
            The web report records 23 unit/component tests, 36 browser tests, and
            one live Laravel/browser integration test passing. The live flow covers
            CSRF, authentication, account switching, history, deletion, and session
            revocation using disposable accounts and selected synthetic summaries.
          </p>
        </article>
      </div>
      <p class="case-study__note">
        These are internal implementation checks. Native export and browser upload
        tests are separate evidence; they do not demonstrate an end-user sync client.
        Automated checks do not establish physical-keyboard behavior or learning
        effectiveness, and no production-scale performance claim is made.
      </p>
    </section>

    <section
      id="engineering"
      class="case-study__section"
      aria-labelledby="engineering-title"
    >
      <h2 id="engineering-title">
        What this demonstrates about the engineering.
      </h2>
      <ul>
        <li><strong>System design:</strong> explicit responsibilities across a native tool, API, database, and typed web application.</li>
        <li><strong>Reliability:</strong> identity, immutability, idempotency, concurrency, and recovery designed into the workflow.</li>
        <li><strong>Security:</strong> server-side ownership plus client-side protection against stale cross-account responses.</li>
        <li><strong>Debugging and verification:</strong> adverse conditions reproduced and tested across actual process boundaries.</li>
        <li><strong>Engineering judgment:</strong> bounded validation and honest evidence instead of unsupported proficiency scores.</li>
      </ul>
    </section>

    <section
      id="next"
      class="case-study__section"
      aria-labelledby="next-title"
    >
      <h2 id="next-title">
        A working foundation, with more to build.
      </h2>
      <p>
        Current Bronze/Silver awards describe completion and recorded in-app
        assistance. Silver does not prove the absence of external help or AI,
        and neither award certifies language mastery, editing efficiency, or
        keyboard proficiency.
      </p>
      <h3>Internal build update · <time datetime="2026-12-07">7 December 2026</time></h3>
      <p>
        The subsequent internal build includes JavaScript comprehension and repair exercises.
        A separate multi-file exercise checks a declared edit across files and verifies that
        protected content is preserved. That bounded check lets a developer navigate a small
        project inside Neovim. It does not establish that arbitrary implementations are equivalent.
      </p>
      <h3>Planned capabilities</h3>
      <ul>
        <li>Automatic native synchronization with an explicit user-controlled connection.</li>
        <li>Broader language and framework coverage, and assessment of engineering reasoning.</li>
        <li>AI-assisted weakness detection and verified challenge generation.</li>
        <li>Context-aware Vim coaching and coding-specific keyboard training.</li>
        <li>Adaptive retention and richer achievements, including calibrated Gold/Platinum progression.</li>
      </ul>
      <p>
        Initial learning contracts and coaching specifications exist, but they are
        not completed runtime support. Human native acceptance, physical configuration
        checks, broader learning evaluation, and public-release work remain open.
      </p>
    </section>
  </EngineeringCaseStudy>
</template>
