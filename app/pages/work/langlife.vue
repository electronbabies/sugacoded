<script setup lang="ts">
definePageMeta({
  title: 'LangLife engineering case study — SugaCoded',
  description: 'How an Android capture client and a Laravel API recover a photo upload when the connection drops after the server accepts it.'
})

const stack = ['Android / Kotlin', 'WorkManager', 'PHP / Laravel', 'MySQL', 'Nuxt / Vue']
const sections = [
  { id: 'capture', label: 'The missing acknowledgement' },
  { id: 'replay', label: 'How a retry works' },
  { id: 'ownership', label: 'Deletion and paid work' },
  { id: 'verification', label: 'What the tests cover' }
]
</script>

<template>
  <EngineeringCaseStudy
    project="LangLife"
    title="When a photo uploads but the acknowledgement never arrives"
    summary="I’m building LangLife so I can turn Japanese I encounter in daily life into study material. A photo of a sign should survive a dropped connection, even if I put the phone away before I see a confirmation."
    status="In development"
    :stack="stack"
    :sections="sections"
  >
    <template #intro>
      <p class="case-study__snapshot">
        Implementation reviewed <time datetime="2026-12-07">7 December 2026</time>
        · <a href="https://langlife.sugacoded.app/">Product preview</a>
      </p>
    </template>

    <section
      id="capture"
      class="case-study__section"
      aria-labelledby="capture-title"
    >
      <h2 id="capture-title">Two different outcomes look identical on the phone</h2>
      <p>
        A timeout might mean the image never reached the API. It might also mean the API accepted
        the image and its reply never reached the phone. Starting a new upload with a fresh identity
        in the second case could turn one photograph into two captures.
      </p>
      <p>
        The client keeps the original image and its request identity in a durable local record.
        WorkManager can resume delivery after the app restarts. The pending record belongs to the
        account that created it, so switching accounts does not silently transfer a queued photo.
      </p>
    </section>

    <section
      id="replay"
      class="case-study__section"
      aria-labelledby="replay-title"
    >
      <h2 id="replay-title">A retry asks about the same photograph</h2>
      <ol>
        <li>The phone writes the image and its identity locally before attempting delivery.</li>
        <li>The API accepts the upload. The response is lost before the phone can record it.</li>
        <li>After restart, the client sends the original bytes, metadata and request key again.</li>
        <li>The server recognizes the request and returns the receipt for that capture. The phone can now record the confirmed outcome.</li>
      </ol>
      <p>
        The cost of this design is keeping enough local state to recover. In return, the user can
        leave the capture screen without having to decide whether to take the same picture again.
      </p>
    </section>

    <section
      id="ownership"
      class="case-study__section"
      aria-labelledby="ownership-title"
    >
      <h2 id="ownership-title">Deleting a capture and authorizing OCR are separate decisions</h2>
      <p>
        OCR can incur a provider charge. The API tracks spending reservations and checks the
        available budget before it dispatches paid work. Looking up a previous outcome does
        not itself authorize another provider call.
      </p>
      <p>
        Deletion has to account for work already in flight. The server coordinates deletion with
        publication of the capture and its recognition results. Keeping the external provider call
        outside a database transaction also avoids holding database locks while waiting on the network.
      </p>
    </section>

    <section
      id="verification"
      class="case-study__section"
      aria-labelledby="verification-title"
    >
      <h2 id="verification-title">How I check the failure cases</h2>
      <ul>
        <li><strong>Android.</strong> A test loses the upload acknowledgement, reopens the local store, and compares the image, request key and metadata on the retry.</li>
        <li><strong>API.</strong> Tests exercise deletion while capture work is being published and check the transaction state at the provider boundary.</li>
        <li><strong>Web.</strong> Browser fixtures deliver a late response after a study suggestion is cancelled and exercise recovery from a lost creation response.</li>
      </ul>
      <p>
        These checks cover specific failure cases in a development system. Production reliability
        and learner outcomes would require measurements from actual use.
      </p>
    </section>
  </EngineeringCaseStudy>
</template>
