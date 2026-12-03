<template>
  <article class="publication-row hover-item">
    <div class="image-wrap">
      <picture v-if="project.image">
        <source :srcset="project.image.replace(/\.png$/, '.webp')" type="image/webp" />
        <img :src="project.image" :alt="project.title.trim() + ' research overview'" class="pub-image" width="200" height="132" loading="lazy" />
      </picture>
      <div v-else class="document-preview" aria-hidden="true"><i class="el-icon-document"></i></div>
    </div>
    <div class="pub-meta">
      <h3 class="pub-title">{{ project.title }}</h3>
      <p v-if="project.award" class="pub-award"><span class="award-icon" aria-hidden="true"><i class="el-icon-trophy"></i></span>{{ project.award }}</p>
      <div class="pub-authors" v-html="authorsHtml"></div>
      <p v-if="venueInfo" class="pub-venue"><em>{{ venueInfo.name }}</em> <span class="venue-abbreviation">({{ venueInfo.abbreviation }})</span></p>
      <div v-if="project.labels && project.labels.length" class="pub-labels">
        <span v-for="(label, index) in project.labels" :key="index" class="project-label">{{ label.title }}</span>
      </div>
      <div class="pub-actions">
        <a v-if="project.url || project.arxiv" class="pill-control" :href="project.url || project.arxiv" target="_blank" rel="noopener noreferrer" :title="project.url ? 'Read paper' : 'Read on arXiv'" :aria-label="(project.url ? 'Read paper: ' : 'Read on arXiv: ') + project.title">
          <svg class="action-icon" viewBox="0 0 24 24" aria-hidden="true" focusable="false">
            <path d="M14 3H6a1 1 0 0 0-1 1v16a1 1 0 0 0 1 1h12a1 1 0 0 0 1-1V8z M14 3v5h5 M8.5 12h7 M8.5 16h5" />
          </svg>
          {{ project.url ? 'Paper' : 'arXiv' }}
        </a>
        <button class="abstract-button pill-control" :title="showAbstract ? 'Hide abstract' : 'Show abstract'" :aria-label="'Abstract: ' + project.title" :aria-expanded="showAbstract ? 'true' : 'false'" :aria-controls="'abstract-' + project.id" @click="showAbstract = !showAbstract">
          <svg class="action-icon" viewBox="0 0 24 24" aria-hidden="true" focusable="false">
            <path d="M4 6h16 M4 10h11 M4 14h16 M4 18h8" />
          </svg>
          Abstract
        </button>
      </div>
    </div>
    <div v-show="showAbstract" :id="'abstract-' + project.id" class="pub-abstract" v-html="abstractHtml"></div>
  </article>
</template>

<script>
import { marked } from 'marked';

export default {
  name: 'PublicationRow',
  props: { project: { type: Object, required: true } },
  data() { return { showAbstract: false }; },
  computed: {
    venueInfo() {
      const match = (this.project.year || '').match(/^(\d{4})\s+(.+)$/);
      const venues = {
        CHI: 'ACM CHI Conference on Human Factors in Computing Systems',
        'CHI EA': 'Extended Abstracts of the CHI Conference on Human Factors in Computing Systems',
        CSCW: 'ACM Conference on Computer-Supported Cooperative Work and Social Computing',
        'CSCW DC': 'ACM Conference on Computer-Supported Cooperative Work and Social Computing · Doctoral Consortium',
        JMIR: 'Journal of Medical Internet Research'
      };
      return match && venues[match[2]] ? { name: venues[match[2]], abbreviation: `${match[2]}${match[1]}` } : null;
    },
    authorsHtml() { return marked(this.project.author || ''); },
    abstractHtml() { return marked(this.project.abstract || 'Abstract not available.'); }
  }
};
</script>

<style scoped>
.publication-row { position: relative; display: grid; grid-template-columns: 136px minmax(0, 1fr); column-gap: 22px; padding: 16px 12px; }
.publication-row + .publication-row::before { content: ''; position: absolute; inset: 0 12px auto; height: 1px; background: var(--line); pointer-events: none; }
.image-wrap { align-self: center; }
.image-wrap picture { display: block; }
.pub-image { width: 100%; height: auto; border-radius: 6px; }
.document-preview { display: grid; place-items: center; aspect-ratio: 3 / 2; color: var(--muted); font-size: 34px; }
.pub-meta { display: flex; flex-direction: column; min-width: 0; }
.pub-title { font-family: var(--font-body); font-size: 1rem; font-weight: 600; line-height: 1.5; margin: 0 0 5px; text-wrap: pretty; }
.pub-authors { color: var(--muted); font-size: 14px; line-height: 1.5; }
.pub-authors ::v-deep p { margin: 0; }
.pub-authors ::v-deep strong { color: var(--text); font-weight: 600; }
.pub-authors ::v-deep u { text-decoration: none; }
.pub-venue { margin: 2px 0 0; color: var(--muted); font-size: 14px; line-height: 1.5; }
.venue-abbreviation { white-space: nowrap; }
.pub-award { display: flex; align-items: center; gap: 5px; color: var(--muted); font-size: 13px; font-weight: 500; margin: 0 0 3px; }
.award-icon { display: inline-flex; color: var(--google-yellow); font-size: 15px; }
.pub-labels { display: flex; flex-wrap: wrap; gap: 2px 10px; margin-top: 3px; font-size: 13px; color: var(--muted); }
.project-label { color: var(--text); font-weight: 500; }
.pub-actions { display: flex; flex-wrap: wrap; align-items: center; margin-top: 6px; gap: 8px; }
.pub-actions .pill-control { min-width: 44px; min-height: 32px; padding: 4px 10px; }
.action-icon { width: 19px; height: 19px; fill: none; stroke: currentColor; stroke-width: 1.8; stroke-linecap: round; stroke-linejoin: round; }
.pub-abstract { grid-column: 2; padding-left: 12px; border-left: 2px solid var(--line); margin-top: 6px; font-size: 16px; line-height: 1.6; color: var(--muted); overflow-wrap: anywhere; }
.pub-abstract ::v-deep p { margin: 0; }
@media (max-width: 900px) { .publication-row { grid-template-columns: 112px minmax(0, 1fr); } }
@media (max-width: 600px) {
  .publication-row { display: flow-root; }
  .image-wrap { float: right; width: 80px; margin: 3px 0 8px 14px; }
  .pub-meta { display: block; }
  .pub-abstract { clear: both; }
  .pub-actions .pill-control { min-height: 40px; }
}
</style>
