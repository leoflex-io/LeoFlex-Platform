---
layout: page
title: LeoFlex
description: "Benutzerhandbuch und user guide für LeoFlex, die Module für das apaleo PMS: vom Anmelden bis zu den Einstellungen jedes Moduls, auf Deutsch und English."
---

<script setup>
import { onMounted } from 'vue'
import { useRouter } from 'vitepress'

// The guide has no content of its own at the root: it sends the reader to the language their browser asks for
// first, German for any German locale, English otherwise. The two links below stay for a reader without script.
const router = useRouter()

onMounted(() => {
  const preferred = (navigator.languages && navigator.languages[0]) || navigator.language || 'en'
  router.go(preferred.toLowerCase().startsWith('de') ? '/de/' : '/en/')
})
</script>

<div class="guide-language-choice">

# LeoFlex

- [Benutzerhandbuch auf Deutsch](/de/)
- [User guide in English](/en/)

</div>

<style>
.guide-language-choice {
  margin: 4rem auto;
  max-width: 32rem;
  padding: 0 1.5rem;
}
</style>
