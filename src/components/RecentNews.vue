<template>
  <div class="news-and-awards">
    <div class="news-panel">
      <h2>Recent News</h2>
      <div class="news-scroll" role="region" aria-label="Recent news, scroll for older updates">
        <ol id="news-list" class="news-list updates-list" tabindex="0">
          <li v-for="(news, index) in recentNews" :key="index" class="news-item">
            <details>
              <summary class="update-summary">
                <time :datetime="news.date">{{ news.date }}</time>
                <span class="update-event">
                  <i :class="news.icon" class="news-icon" aria-hidden="true"></i>
                  <span class="update-title">{{ news.summary }}</span>
                  <i class="el-icon-arrow-down update-chevron" aria-hidden="true"></i>
                </span>
              </summary>
              <div class="news-content" v-html="renderMarkdown(news.content)"></div>
            </details>
          </li>
        </ol>
      </div>
    </div>
    <div class="awards-panel">
      <h2>Awards &amp; Honors</h2>
      <ul class="awards-list updates-list" tabindex="0" aria-label="Awards and honors, scroll for more">
        <li v-for="(award, index) in awards" :key="index" class="award-item" :class="'award-' + award.color">
          <details>
            <summary class="update-summary">
              <time :datetime="award.year">{{ award.year }}</time>
              <span class="update-event">
                <i :class="award.icon" class="award-icon" aria-hidden="true"></i>
                <span class="update-title">{{ award.title }}</span>
                <i class="el-icon-arrow-down update-chevron" aria-hidden="true"></i>
              </span>
            </summary>
            <div class="award-desc" v-html="renderMarkdown(award.description)"></div>
          </details>
        </li>
      </ul>
    </div>
  </div>
</template>

<script>
import { marked } from "marked";

export default {
  name: "RecentNewsPage",
  data() {
    return {
      recentNews: [
        {
          date: "2026-07",
          icon: "el-icon-trophy",
          summary: "Research Achievement Award from NUS Computing",
          content: "In recognition of research contributions."
        },
        {
          date: "2026-06",
          icon: "el-icon-reading",
          summary: "Selected for CSCW 2026 Doctoral Consortium",
          content:
              "[***From Immediate Assistance to Sustained Support: Designing AI-Mediated Communication for Non-Native Speakers' Interaction with Native Speakers***](https://doi.org/10.1145/3785651.3830040)"
        },
        {
          date: "2026-03",
          icon: "el-icon-document-checked",
          summary: "Two papers accepted to CSCW 2026",
          content:
              "- [***Alleviating Linguistic and Interactional Anxiety of Non-Native Speakers in Multilingual Communication***](https://doi.org/10.1145/3816899)\n" +
              "- [***Leveraging AI for Direct Bystander Intervention Against Cyberbullying***](https://doi.org/10.1145/3816963)"
        },
        {
          date: "2026-03",
          icon: "el-icon-medal",
          summary: "CHI 2026 Best Paper Honorable Mention",
          content:
              "***Designing Computational Tools for Exploring Causal Relationships in Qualitative Data***"
        },
        {
          date: "2026-02",
          icon: "el-icon-document-checked",
          summary: "Five contributions accepted to CHI 2026",
          content:
              "- ***AI Personalization Paradox: Reading Highlights for Personalized AI-Assisted Writing Increases Engagement but Undermines Autonomy and Ownership***\n" +
              "- ***ChatLearn: Leveraging Non-Native Speaker Communication Challenges as Language Learning Opportunities***\n" +
              "- ***Designing Computational Tools for Exploring Causal Relationships in Qualitative Data***\n" +
              "- ***ConvScale: Conversational Interviews for Scale-Aligned Measurement***\n" +
              "- ***Branchat: A Tree-Structured Interface for Efficient Revisitation in Long-Horizon LLM Conversations***"
        },
        // {
        //   date: "2026-01",
        //   content:
        //       "🚀 Our startup project successfully cleared the **VIP Three-Month Initial Review**, marking a key milestone and the official start of **Phase II** with continued grant support."
        // },
        // {
        //   date: "2026-01",
        //   content:
        //       "🌟 Participated in [**NUS-Google Workshop: The Future of CS Education in the AI Era**](https://futuredu.student.ai4sg.org/) (student-focused program) as a <u>_Facilitator_</u>"
        // },
        // {
        //   date: "2025-11",
        //   content:
        //       "🌐 Served as a a <u>_Facilitator_</u> at the **[NUS-Google Workshop: Future of CS Education and Curriculum in the AI Era](https://futuredu.ai4sg.org/)** (professor-focused program), which brought together faculty from leading universities worldwide to discuss how computer science education should evolve in the age of AI."
        // },
        {
          date: "2025-09",
          icon: "el-icon-trophy",
          summary: "NUS Venture Initiation Programme award",
          content: "Supporting the development of an **AI-powered evaluation system** that provides scalable, automated **quantitative and qualitative analysis**."
        },
        {
          date: "2025-07",
          icon: "el-icon-trophy",
          summary: "Research Achievement Award from NUS Computing",
          content: "In recognition of research contributions."
        },
        // {
        //   date: "2025-03",
        //   content: "🎉 [first author] Workshop paper <u>_Empowering Bystanders: Leveraging Generative AI to Enhance Direct Cyberbullying Intervention and Support Teen Well-Being_</u> accepted to **CHI 2025 Mobile Technology and Teens workshop**"
        // },
        {
          date: "2025-02",
          icon: "el-icon-document-checked",
          summary: "Two papers accepted to CHI 2025",
          content:
              "- ***Timing Matters: How Using LLMs at Different Timings Influences Writers’ Perceptions and Ideation Outcomes in AI-Assisted Ideation***\n" +
              "- ***Deconstructing Depression Stigma: Integrating AI-driven Data Collection and Analysis with Causal Knowledge Graphs***"
        },
        {
          date: "2025-02",
          icon: "el-icon-document-checked",
          summary: "One paper accepted to CSCW 2025",
          content:
              "- [***AI-Based Speaking Assistant: Supporting Non-Native Speakers’ Speaking in Real-Time Multilingual Communication***](https://doi.org/10.1145/3757455)"
        },
        // { date: "2024-12", content: "🎉 [first author] Workshop paper <u>_Empowering Bystanders: Enhancing Direct Intervention in Cyberbullying with EmojiGen_</u> accepted to [**WABF (World Anti-Bullying Forum) 2025**](https://indico2.uis.no/event/49/contributions/1491/)" },
        {
          date: "2024-05",
          icon: "el-icon-document-checked",
          summary: "One contribution accepted to CHI 2024",
          content:
              "- ***Mitigating Ageism through Virtual Reality: Intergenerational Collaborative Escape Room Design***"
        }
      ],
      awards: [
        {
          icon: "el-icon-trophy",
          color: "yellow",
          title: "Research Achievement Award",
          year: "2026",
          description:
              "Awarded by the **NUS School of Computing** in recognition of sustained research contributions and academic excellence."
        },
        {
          icon: "el-icon-medal",
          color: "blue",
          title: "CSCW 2026 Doctoral Consortium Selection",
          year: "2026",
          description:
              "Selected with [***From Immediate Assistance to Sustained Support: Designing AI-Mediated Communication for Non-Native Speakers' Interaction with Native Speakers***](https://doi.org/10.1145/3785651.3830040)."
        },
        {
          icon: "el-icon-trophy",
          color: "green",
          title: "NUS Venture Initiation Programme (VIP)",
          year: "2025",
          description:
              "Award supporting the development of an AI-powered evaluation system for scalable quantitative and qualitative analysis."
        },
        {
          icon: "el-icon-trophy",
          color: "yellow",
          title: "Research Achievement Award",
          year: "2025",
          description:
              "Awarded by the **NUS School of Computing** in recognition of sustained research contributions and academic excellence."
        },
        {
          icon: "el-icon-medal",
          color: "red",
          title: "CHI 2026 Best Paper Honorable Mention Award",
          year: "2026",
          description:
              "Awarded to ***Designing Computational Tools for Exploring Causal Relationships in Qualitative Data***."
        }
      ]
    };
  },
  methods: {
    renderMarkdown(content) {
      return marked(content.replace(/^(?:🏆|🎉|🏅|🌟|🌐|🚀)\s*/, ""));
    }
  }
};
</script>

<style scoped>
.news-and-awards { --updates-list-height: 270px; display: grid; grid-template-columns: minmax(0, 1.2fr) minmax(0, 1fr); gap: clamp(28px, 4vw, 52px); }
ol, ul { list-style: none; padding: 0; margin: 0; }
.updates-list { max-height: var(--updates-list-height); overflow-y: auto; padding-right: 6px; scrollbar-gutter: stable; scrollbar-width: thin; scrollbar-color: #c8c8c8 transparent; }
.updates-list:focus-visible { outline: 2px solid var(--accent); outline-offset: 4px; }
.updates-list::-webkit-scrollbar { width: 5px; }
.updates-list::-webkit-scrollbar-track { background: transparent; }
.updates-list::-webkit-scrollbar-thumb { background: #c8c8c8; border-radius: 999px; }
.updates-list::-webkit-scrollbar-thumb:hover { background: #999; }
.updates-list > li + li { margin-top: 5px; }
.update-summary { display: grid; grid-template-columns: 48px minmax(0, 1fr); min-height: 40px; align-items: baseline; gap: 8px; padding-block: 8px; list-style: none; cursor: pointer; }
.update-summary::-webkit-details-marker { display: none; }
.update-summary:focus-visible { outline: 2px solid var(--accent); outline-offset: -2px; }
time { color: var(--muted); font-size: 12px; font-weight: 500; font-variant-numeric: tabular-nums; }
.update-event { display: grid; grid-template-columns: 16px minmax(0, 1fr) 12px; gap: 8px; align-items: start; }
.news-icon { color: var(--accent); font-size: 17px; line-height: 1.45; }
.update-title { color: var(--text); font-family: var(--font-body); font-size: 15px; font-weight: 500; line-height: 1.5; }
.update-chevron { color: var(--muted); font-size: 12px; line-height: 2; transition: transform 160ms ease; }
details[open] .update-chevron { transform: rotate(180deg); }
@media (hover: hover) {
  .update-summary:hover .update-title { color: var(--accent); }
}
.news-content, .award-desc { color: var(--muted); font-size: 14px; line-height: 1.55; margin: 4px 20px 12px 80px; }
.news-content ::v-deep p { margin: 0 0 8px; }
.news-content ::v-deep p:last-child { margin-bottom: 0; }
.news-content ::v-deep ul { list-style: disc; padding-left: 18px; margin: 8px 0 0; }
.news-content ::v-deep li { padding-left: 2px; margin-bottom: 7px; }
.news-content ::v-deep li:last-child { margin-bottom: 0; }
.news-content ::v-deep strong { color: var(--text); font-weight: 600; }
.news-content ::v-deep em { font-style: italic; }
.news-content ::v-deep em strong { font-weight: 600; }
.news-content ::v-deep a { color: var(--accent); text-decoration: none; }
.news-content ::v-deep a:hover { opacity: .72; }
.award-yellow { --award-color: var(--google-yellow); }
.award-blue { --award-color: var(--google-blue); }
.award-green { --award-color: var(--google-green); }
.award-red { --award-color: var(--google-red); }
.award-icon { color: var(--award-color); font-size: 17px; }
.award-desc ::v-deep p { margin: 0; }
.award-desc ::v-deep strong { font-weight: 600; }
@media (max-width: 760px) {
  .news-and-awards { grid-template-columns: minmax(0, 1fr); gap: 28px; }
}
@media (max-width: 600px) {
  .news-and-awards { --updates-list-height: 244px; }
  .news-content, .award-desc { margin-inline: 14px; }
}
</style>
