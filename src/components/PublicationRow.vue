<template>
  <article class="publication-row">
    <div class="image-wrap">
      <picture v-if="project.image">
        <source :srcset="project.image.replace(/\.png$/, '.webp')" type="image/webp" />
        <img :src="project.image" :alt="project.title.trim() + ' research overview'" class="pub-image" width="200" height="132" loading="lazy" />
      </picture>
      <div v-else class="document-preview" aria-hidden="true"><i class="el-icon-document"></i></div>
    </div>
    <div class="pub-meta">
      <h4 class="pub-title">{{ project.title }}</h4>
      <p v-if="project.award" class="pub-award"><span class="award-icon" aria-hidden="true"><i class="el-icon-trophy"></i></span>{{ project.award }}</p>
      <div class="pub-authors" v-html="authorsHtml"></div>
      <p v-if="venueInfo" class="pub-venue"><em>{{ venueInfo.name }}</em> <strong class="venue-abbreviation" :class="'google-' + venueInfo.color">({{ venueInfo.abbreviation }})</strong></p>
      <div v-if="project.labels && project.labels.length" class="pub-labels">
        <span v-for="(label, index) in project.labels" :key="index" class="project-label">{{ label.title }}</span>
      </div>
      <div class="pub-actions resource-links">
        <a v-if="project.url" :href="project.url" target="_blank" rel="noopener noreferrer" :aria-label="'Read paper: ' + project.title">Paper <i class="el-icon-top-right action-icon" aria-hidden="true"></i></a>
        <a v-else-if="project.arxiv" :href="project.arxiv" target="_blank" rel="noopener noreferrer" :aria-label="'Read on arXiv: ' + project.title">arXiv <i class="el-icon-top-right action-icon" aria-hidden="true"></i></a>
        <button class="abstract-button" :aria-expanded="showAbstract ? 'true' : 'false'" :aria-controls="'abstract-' + project.id" @click="showAbstract = !showAbstract">Abstract <i class="el-icon-arrow-down action-icon" aria-hidden="true"></i></button>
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
        CHI: { name: 'ACM CHI Conference on Human Factors in Computing Systems', color: 'red' },
        'CHI EA': { name: 'Extended Abstracts of the CHI Conference on Human Factors in Computing Systems', color: 'yellow' },
        CSCW: { name: 'ACM Conference on Computer-Supported Cooperative Work and Social Computing', color: 'blue' },
        'CSCW DC': { name: 'ACM Conference on Computer-Supported Cooperative Work and Social Computing · Doctoral Consortium', color: 'blue' },
        JMIR: { name: 'Journal of Medical Internet Research', color: 'green' }
      };
      return match && venues[match[2]] ? { ...venues[match[2]], abbreviation: `${match[2]}${match[1]}` } : null;
    },
    authorsHtml() { return marked(this.project.author || ''); },
    abstractHtml() { return marked(this.project.abstract || 'Abstract not available.'); }
  }
};
</script>

<style scoped>
.publication-row { display: grid; grid-template-columns: 144px minmax(0, 1fr); column-gap: 22px; row-gap: 0; padding: 20px 0; }
.publication-row + .publication-row { border-top: 1px solid rgba(34, 34, 34, .08); }
.image-wrap { align-self: center; }
.image-wrap picture { display: block; }
.pub-image { width: 100%; height: auto; border-radius: 6px; }
.document-preview { display: grid; place-items: center; height: 100px; color: var(--muted); font-size: 34px; }
.pub-meta { display: flex; flex-direction: column; min-width: 0; }
.pub-title { font-family: var(--font-body); font-size: 15px; font-weight: 600; line-height: 1.5; letter-spacing: -.01em; margin: 0 0 6px; text-wrap: pretty; }
.pub-authors { color: var(--muted); font-size: 13px; line-height: 1.65; }
.pub-authors ::v-deep p { margin: 0; }
.pub-authors ::v-deep strong { color: var(--text); font-weight: 600; }
.pub-authors ::v-deep u { text-decoration: none; }
.pub-venue { margin: 4px 0 0; color: var(--muted); font-size: 13px; line-height: 1.5; }
.venue-abbreviation { white-space: nowrap; }
.pub-award { display: flex; align-items: center; gap: 7px; color: var(--google-green); font-size: 13px; font-weight: 500; margin-bottom: 8px; }
.award-icon { display: inline-grid; place-items: center; flex: 0 0 24px; height: 24px; border-radius: 50%; background: #eaf2eb; border: 1px solid #cfe4d2; color: var(--google-green); font-size: 15px; }
.pub-labels { display: flex; flex-wrap: wrap; gap: 5px 14px; margin-top: 8px; font-size: 13px; color: var(--muted); }
.project-label { color: var(--google-blue); font-weight: 500; }
.pub-actions { margin-top: auto; padding-top: 10px; gap: 6px; }
.pub-actions a, .abstract-button { display: inline-flex; align-items: center; justify-content: center; gap: 6px; border: 0; padding: 3px 6px; min-height: 26px; border-radius: var(--control-radius); background: transparent; color: var(--accent); font-size: 12px; line-height: 1.3; font-weight: 500; }
.pub-actions a:hover, .abstract-button:hover { background: var(--surface-soft); text-decoration: none; }
.action-icon { color: var(--muted); font-size: 12px; }
.abstract-button[aria-expanded='true'] .action-icon { transform: rotate(180deg); }
.pub-abstract { grid-column: 2; padding: 14px 18px; border-left: 2px solid var(--accent); margin-top: 12px; background: var(--surface-soft); font-size: 16px; line-height: 1.7; color: var(--muted); overflow-wrap: anywhere; }
.pub-abstract ::v-deep p { margin: 0; }
@media (max-width: 900px) { .publication-row { grid-template-columns: 128px minmax(0, 1fr); column-gap: 20px; } }
@media (max-width: 600px) {
  .publication-row { grid-template-columns: 1fr; gap: 14px; padding: 20px 0; }
  .image-wrap { width: 132px; align-self: start; justify-self: center; }
  .pub-abstract { grid-column: 1; margin-top: 0; padding: 15px; }
  .pub-actions { margin-top: 10px; padding-top: 0; }
}
</style>
