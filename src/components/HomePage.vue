<template>
  <div class="portfolio">
    <button class="skip-link pill-control" @click="scrollToSection('profile')">Skip to content</button>
    <header ref="header" class="site-header">
      <div class="nav-bar page-width">
        <button class="brand" aria-label="Peinuan Qin, back to profile" @click="scrollToSection('profile')">
          <span>Qin Peinuan</span>
        </button>
        <nav aria-label="Main navigation">
          <button
              v-for="section in sections"
              class="nav-tab"
              :key="section.id"
              :aria-current="activeSection === section.id ? 'location' : null"
              @click="scrollToSection(section.id)"
          >{{ section.label }}</button>
        </nav>
      </div>
    </header>

    <main class="page-width">
      <section id="profile" class="page-section" aria-label="Profile" tabindex="-1">
        <ProfilePanel />
      </section>
      <section id="recent_news" v-reveal class="page-section" aria-label="Recent News" tabindex="-1">
        <RecentNews />
      </section>
      <ProjectPanel />
      <section id="collaborators" v-reveal class="page-section" aria-label="Collaborators" tabindex="-1">
        <CollaboratorPanel />
      </section>
    </main>
  </div>
</template>

<script>
import ProfilePanel from '@/components/ProfilePanel';
import RecentNews from '@/components/RecentNews';
import ProjectPanel from '@/components/ProjectPanel';
import CollaboratorPanel from '@/components/CollaboratorPanel';
import reveal from '@/directives/reveal';

export default {
  name: 'PersonalHomepage',
  components: { CollaboratorPanel, ProjectPanel, RecentNews, ProfilePanel },
  directives: { reveal },
  data() {
    return {
      activeSection: 'profile',
      sections: [
        { id: 'profile', label: 'Profile' },
        { id: 'recent_news', label: 'Recent News' },
        { id: 'publications', label: 'Publications' },
        { id: 'projects', label: 'Projects' },
        { id: 'collaborators', label: 'Collaborators' }
      ]
    };
  },
  mounted() {
    this.updateActiveSection();
    window.addEventListener('scroll', this.updateActiveSection, { passive: true });
    window.addEventListener('resize', this.updateActiveSection);
  },
  beforeDestroy() {
    window.removeEventListener('scroll', this.updateActiveSection);
    window.removeEventListener('resize', this.updateActiveSection);
  },
  methods: {
    updateActiveSection() {
      const page = document.documentElement;
      if (window.scrollY > 0 && Math.ceil(window.scrollY + page.clientHeight) >= page.scrollHeight) {
        this.activeSection = this.sections[this.sections.length - 1].id;
        return;
      }
      const headerBottom = this.$refs.header.getBoundingClientRect().bottom;
      const section = this.sections.find(({ id }) => document.getElementById(id).getBoundingClientRect().bottom > headerBottom);
      if (section) this.activeSection = section.id;
    },
    scrollToSection(id) {
      const section = document.getElementById(id);
      if (!section) return;
      this.activeSection = id;
      section.focus({ preventScroll: true });
      section.scrollIntoView({ behavior: window.matchMedia('(prefers-reduced-motion: reduce)').matches ? 'auto' : 'smooth' });
    }
  }
};
</script>

<style src="@/assets/portfolio.css"></style>
