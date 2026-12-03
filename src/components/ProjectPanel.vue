<template>
  <div class="project-panel" :aria-busy="isLoading ? 'true' : 'false'">
    <section id="publications" class="page-section" aria-labelledby="publications-heading" tabindex="-1">
      <div class="research-heading">
        <h2 id="publications-heading">Publications</h2>
        <div v-if="!isLoading && allProjects.length" class="filter-toolbar">
          <label class="search-field pill-control" for="research-search">
            <span class="search-label">Search by title, author, venue, or keyword</span>
            <span class="el-icon-search" aria-hidden="true"></span>
            <input id="research-search" v-model.trim="searchQuery" type="search" class="search-input" placeholder="Search research" />
          </label>
          <details ref="categoryMenu" class="category-menu" @keydown.esc.prevent.stop="closeCategoryMenu">
            <summary ref="categoryToggle" class="filter-toggle pill-control" :class="{ active: selectedCategories.length > 0 }">
              Research area <span v-if="selectedCategories.length" class="filter-count">{{ selectedCategories.length }}</span>
              <span class="filter-arrow el-icon-arrow-down" aria-hidden="true"></span>
            </summary>
            <div class="filter-options" role="group" aria-label="Filter by research area">
              <label v-for="category in availableCategories" :key="category" class="filter-option">
                <input v-model="selectedCategories" type="checkbox" :value="category" />
                <span>{{ category }}</span>
              </label>
              <button class="clear-filter-button pill-control" @click="clearCategories">Clear selection</button>
            </div>
          </details>
        </div>
      </div>
      <p v-if="isLoading" class="loading-research" role="status">Loading research…</p>
      <template v-else>
        <div v-if="failedProjects.length" class="status-message" role="alert">
          <p>{{ allProjects.length ? 'Some projects could not be loaded. Available projects are shown below.' : 'Research could not be loaded. Please try again.' }}</p>
          <button class="pill-control" @click="loadAllProjects">Retry loading</button>
        </div>
        <PublicationRow v-for="project in filteredFinishedProjects" :key="project.id" :project="project" />
        <p v-if="allProjects.length && !filteredFinishedProjects.length" class="empty-state">No publication matches the current search or label filters.</p>
      </template>
    </section>
    <section id="projects" class="page-section" aria-labelledby="projects-heading" tabindex="-1">
      <h2 id="projects-heading">Projects</h2>
      <template v-if="!isLoading">
        <PublicationRow v-for="project in filteredOngoingProjects" :key="project.id" :project="project" />
        <p v-if="!filteredOngoingProjects.length" class="empty-state">{{ allProjects.length ? 'No ongoing project matches the current search or label filters.' : 'Projects could not be loaded.' }}</p>
      </template>
    </section>
  </div>
</template>

<script>
import PublicationRow from "@/components/PublicationRow";

export default {
  name: "ProjectPanel",
  components: { PublicationRow },
  created() {
    this.loadAllProjects();
  },
  mounted() {
    document.addEventListener("click", this.handleOutsideClick);
  },
  beforeDestroy() {
    document.removeEventListener("click", this.handleOutsideClick);
  },
  data() {
    return {
      searchQuery: "",
      isLoading: true,
      failedProjects: [],
      selectedCategories: [],
      availableCategories: [
        "AI for communication",
        "AI for learning",
        "AI for assessment",
        "AI for creation",
        "AI for social good"
      ],
      ongoingProjects: [],
      finishedProjects: [],
      projectFolders: [
        "cscw_doctoral_consortium",
        "cyberbullying_mitigation",
        "ai_mediated_communication",
        "AI_personalization",
        "chatlearn",
        "QualCausal",
        "ConvScale",
        "Branchat",
        "timing_matters",
        "AISA",
        "Stigma",
        "VR",
        "Gait",
        "ai_assisted_creation",
        "advancing_communication_between_groups",
        "skill_development",
        "automatic_interview",
        "modeling_human"
      ]
    };
  },
  computed: {
    allProjects() {
      return [...this.finishedProjects, ...this.ongoingProjects];
    },
    filteredFinishedProjects() {
      return this.finishedProjects.filter((project) => this.matchesFilters(project));
    },
    filteredOngoingProjects() {
      return this.ongoingProjects.filter((project) => this.matchesFilters(project));
    }
  },
  methods: {
    handleOutsideClick(event) {
      const menu = this.$refs.categoryMenu;
      if (menu && menu.open && !menu.contains(event.target)) menu.open = false;
    },
    closeCategoryMenu() {
      this.$refs.categoryMenu.open = false;
      this.$refs.categoryToggle.focus();
    },
    clearCategories() {
      this.selectedCategories = [];
    },
    matchesFilters(project) {
      const query = this.searchQuery.toLowerCase();
      const haystack = [
        project.title,
        project.short_title,
        project.author,
        project.abstract,
        project.published,
        project.year,
        ...(project.categories || []),
        ...((project.labels || []).map((label) => label.title))
      ]
          .filter(Boolean)
          .join(" ")
          .toLowerCase();

      const matchesQuery = !query || haystack.includes(query);
      const matchesCategory =
          this.selectedCategories.length === 0 ||
          this.selectedCategories.some((category) => (project.categories || []).includes(category));

      return matchesQuery && matchesCategory;
    },
    async loadAllProjects() {
      this.isLoading = true;
      this.failedProjects = [];
      const loadedProjects = await Promise.all(
          this.projectFolders.map((folder) => this.loadProject(folder))
      );

      const validProjects = loadedProjects.filter((p) => p !== null);

      this.ongoingProjects = validProjects
          .filter((p) => p.status && p.status[0] === "🕒 Ongoing")
          .sort((a, b) => parseInt(b.year, 10) - parseInt(a.year, 10));

      this.finishedProjects = validProjects
          .filter((p) => !p.status || p.status[0] !== "🕒 Ongoing")
          .sort((a, b) => parseInt(b.year, 10) - parseInt(a.year, 10));
      this.isLoading = false;
    },
    async loadProject(folder) {
      try {
        const metaRes = await fetch(`/projects/${folder}/meta.json`);
        if (!metaRes.ok) throw new Error(`Project unavailable: ${folder}`);
        const meta = await metaRes.json();
        return { ...meta, id: folder };
      } catch (error) {
        this.failedProjects.push(folder);
        return null;
      }
    }
  }
};
</script>

<style scoped>
.loading-research { margin: 0; }
.status-message { margin-bottom: 14px; }
.status-message p { margin-bottom: 4px; }
.research-heading { display: grid; grid-template-columns: max-content minmax(0, 450px); align-items: center; justify-content: space-between; gap: 20px; margin-bottom: 22px; }
.research-heading h2 { margin: 0; }
.filter-toolbar { display: flex; align-items: center; gap: 12px; }
.search-label { position: absolute; width: 1px; height: 1px; padding: 0; overflow: hidden; clip-path: inset(50%); white-space: nowrap; }
.search-field { flex: 1; min-width: 0; min-height: 40px; padding-block: 0; border-color: var(--control-border); background: var(--surface); color: var(--text); cursor: text; }
@media (hover: hover) {
  .search-field:hover { background: var(--surface-soft); border-color: var(--muted); }
}
.search-field > span { color: var(--muted); font-size: 17px; }
.search-field:focus-within { border-color: var(--accent); outline: 2px solid var(--accent); outline-offset: 2px; }
.search-input { width: 100%; min-width: 0; height: 35px; padding: 0; border: 0; background: transparent; color: var(--text); font-size: 15px; }
.search-input:focus-visible { outline: none; }
.search-input::-webkit-search-cancel-button { cursor: pointer; filter: grayscale(1); opacity: .7; }
.search-input::placeholder { color: var(--muted); opacity: 1; }
.category-menu { position: relative; flex-shrink: 0; }
.filter-toggle { min-height: 40px; list-style: none; }
.filter-toggle::-webkit-details-marker { display: none; }
.filter-count { font-weight: 600; font-variant-numeric: tabular-nums; }
.filter-arrow { font-size: 12px; }
.category-menu[open] .filter-arrow { transform: rotate(180deg); }
.filter-options { position: absolute; top: calc(100% + 6px); right: 0; z-index: 5; width: 224px; padding: 8px; border: 1px solid var(--line); border-radius: 18px; background: var(--surface); box-shadow: var(--hover-shadow); }
.filter-option { display: flex; align-items: center; gap: 8px; min-height: 34px; padding: 4px 10px; border-radius: var(--control-radius); color: var(--text); font-size: 14px; cursor: pointer; }
.filter-option:hover { background: var(--surface-soft); }
.filter-option input { width: 16px; height: 16px; margin: 0; flex-shrink: 0; accent-color: var(--accent); cursor: pointer; }
.clear-filter-button { width: 100%; margin-top: 6px; }
@media (prefers-reduced-motion: no-preference) { .filter-arrow { transition: transform .2s ease; } }
.empty-state { margin: 0; padding: 12px 0; font-size: 16px; }
@media (max-width: 760px) {
  .research-heading { grid-template-columns: minmax(0, 1fr); gap: 12px; }
}
@media (max-width: 600px) {
  .filter-toolbar { gap: 8px; }
  .search-input { height: 39px; font-size: 16px; }
  .filter-toggle, .filter-option, .clear-filter-button { min-height: 40px; }
}
@media (max-width: 360px) {
  .filter-toolbar { flex-wrap: wrap; }
  .search-field { flex-basis: 100%; }
  .filter-options { left: 0; right: auto; }
}
</style>
