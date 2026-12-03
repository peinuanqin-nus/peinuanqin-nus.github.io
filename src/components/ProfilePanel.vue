<template>
  <div class="profile">
    <div class="hero">
      <div class="profile-identity">
        <div class="portrait">
          <img src="/images/peinuan-960.webp" srcset="/images/peinuan-480.webp 480w, /images/peinuan-960.webp 960w" sizes="(max-width: 600px) 80px, (max-width: 900px) 132px, 150px" width="960" height="1302" alt="Peinuan Qin standing on a city street, with the original streetscape in the background" fetchpriority="high" />
        </div>
        <div class="social-links" aria-label="Social and contact links">
          <a v-for="link in socialLinks" :key="link.name" :href="link.url" target="_blank" rel="noopener noreferrer" :aria-label="link.name" :title="link.name">
            <img :src="link.icon" width="18" height="18" alt="" />
          </a>
        </div>
      </div>
      <div class="hero-copy">
        <div class="about-content">
          <div v-if="aboutMe" class="about-me" v-html="aboutMe"></div>
          <p v-else-if="loadError" role="alert">The biography couldn't be loaded. <button class="text-button" @click="getMarkdown">Try again</button></p>
          <p v-else role="status">Loading biography…</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { marked } from 'marked';

export default {
  name: 'ProfilePanel',
  data() {
    return {
      socialLinks: [
        { name: 'Google Scholar', url: 'https://scholar.google.com.au/citations?user=hi0tKAkAAAAJ', icon: '/icons/googlescholar.svg' },
        { name: 'GitHub', url: 'https://github.com/peinuanqin-nus', icon: '/icons/github.svg' },
        { name: 'Email', url: 'mailto:e1322754@u.nus.edu', icon: '/icons/gmail.svg' },
        { name: 'LinkedIn', url: 'https://www.linkedin.com/in/peinuan-qin-2759301b3/', icon: '/icons/linkedin.svg' }
      ],
      aboutMe: '',
      loadError: false
    };
  },
  mounted() { this.getMarkdown(); },
  methods: {
    async getMarkdown() {
      this.loadError = false;
      try {
        const response = await fetch('/aboutme.md');
        if (!response.ok) throw new Error('Biography unavailable');
        this.aboutMe = marked(await response.text());
      } catch (error) {
        this.loadError = true;
      }
    }
  }
};
</script>

<style scoped>
.profile { padding-top: 36px; margin-bottom: var(--section-gap); }
.hero { display: grid; grid-template-columns: 150px minmax(0, 1fr); gap: 32px; align-items: start; }
.profile-identity { min-width: 0; }
.hero-copy { min-width: 0; grid-column: 2; grid-row: 1; }
.social-links { display: flex; justify-content: center; gap: 2px; margin-top: 10px; }
.social-links a { display: grid; place-items: center; flex: 0 1 36px; height: 40px; border-radius: var(--control-radius); }
.social-links a:hover { background: var(--surface-soft); transform: translateY(-2px); }
.social-links img { opacity: .82; }
.portrait { border-radius: var(--radius); overflow: hidden; aspect-ratio: 5 / 6; background: var(--surface-soft); }
.portrait img { width: 100%; height: 100%; object-fit: cover; }
.about-content { font-size: 15px; line-height: 1.75; }
.about-me ::v-deep p { margin-bottom: 14px; }
.about-me ::v-deep a { text-decoration: underline; text-decoration-color: var(--line); text-underline-offset: 3px; }
.about-me ::v-deep p:last-child { margin-bottom: 0; }
@media (max-width: 900px) {
  .profile { padding-top: 32px; }
  .hero { grid-template-columns: 132px minmax(0, 1fr); gap: 26px; }
}
@media (max-width: 768px) {
  .hero { grid-template-columns: minmax(0, 1fr); gap: 24px; }
  .profile-identity { width: 132px; margin-inline: auto; }
  .hero-copy { grid-column: 1; grid-row: 2; }
}
@media (max-width: 600px) {
  .profile { padding-top: 24px; }
  .profile-identity { width: 150px; }
  .portrait { width: 80px; max-width: 100%; margin-inline: auto; }
}
</style>
