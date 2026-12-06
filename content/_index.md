---
# Leave the homepage title empty to use the site title
title: ""
date: 2022-10-24
type: landing

design:
  # Default section spacing
  spacing: "4rem"

sections:
  - block: research-profile
    id: about
    content:
      username: admin
    design:
      spacing:
        padding: ['3rem', '0', '3rem', '0']
  - block: collection
    id: projects
    content:
      title: Selected Research
      text: "Research connecting agent learning, social collaboration, and real-world sensing."
      count: 0
      sort_by: weight
      sort_ascending: true
      filters:
        folders:
          - publication
        featured_only: true
      archive:
        enable: true
        text: Explore all publications →
        link: /publication/
    design:
      view: publication-card
      fill_image: false
      columns: 2
  - block: markdown
    id: papers
    content:
      title: A connected research agenda
      text: |-
        **Agents that collaborate.** [MASCOT](/publication/mascot/) aligns individual personas with group-level dialogue. [CompanionCast](/publication/companioncast/) and [CultivAgents](/publication/cultivagents/) bring multiple agents into shared viewing and personalized gardening. [Science Utopia](/publication/science-utopia/) and [AgentReview](/publication/emnlp24_agentreview/) examine their behavior in scientific communities.

        **Models that learn from experience.** [UniSD](/publication/unisd/) studies self-distillation across training objectives and feedback strategies. Related collaborations investigate [learning from knowledge sources](/publication/sourcelearn/), [on-policy distillation in vision-language models](/publication/on-policy-distillation/), and [prompt optimization](/publication/textreg/).

        **AI grounded in people's needs.** [PersonaCUABench](/publication/personacuabench/) evaluates computer-use agents serving diverse users. [PuffEM](/publication/wang-puff-em-ecigarette-sleeve-2025/), [FireFair](/publication/firefair/), and [Inductus](/publication/inductus/) connect sensing and AI with health and social good.

        Browse the [publication archive](/publication/) for paper details and BibTeX, or [Google Scholar](https://scholar.google.com/citations?user=wdYlNXwAAAAJ&hl=en) for citations.
    design:
      columns: '1'
      spacing:
        padding: ['2rem', '0', '4rem', '0']
  - block: collection
    id: news
    content:
      title: Recent News
      subtitle: ''
      text: ''
      # Page type to display. E.g. post, talk, publication...
      page_type: post
      # Choose how many pages you would like to display (0 = all pages)
      count: 6
      # Filter on criteria
      filters:
        author: ""
        category: ""
        tag: ""
        exclude_featured: false
        exclude_future: false
        exclude_past: false
        publication_type: ""
      # Choose how many pages you would like to offset by
      offset: 0
      # Page order: descending (desc) or ascending (asc) date.
      order: desc
    design:
      # Choose a layout view
      view: date-title-summary
      # Reduce spacing
      spacing:
        padding: ['3rem', '0', '3rem', '0']

  - block: resume-experience
    id: experience
    content:
      username: admin
    design:
      date_format: 'Jan 2006'
      is_education_first: false
  - block: markdown
    id: service
    content:
      title: Research community
      text: |-
        I contribute to the research community through reviewing, teaching, and service. Recent reviewing includes **NeurIPS 2026**, **UIST 2026**, **CHI 2026**, and the **COLM 2026 Workshop on Agent Behavior**, alongside service for journals and conferences in AI, HCI, and health sensing.

        At Georgia Tech, I designed the syllabus and curriculum and taught **100 students** as a graduate TA for **Designing and Building User Interfaces**. I have also served as head graduate TA for Health Sensing and Interventions.

        [Teaching →](/teaching/) · [Awards and full background →](/experience/)
    design:
      columns: '1'
      spacing:
        padding: ['2rem', '0', '3rem', '0']
  - block: markdown
    id: visitors
    content:
      title: Visitors
      text: |-
        {{< displayVisitors >}}
    design:
      columns: '1'
---
