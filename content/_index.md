---
# Leave the homepage title empty to use the site title
title: ''
summary: ''
date: 2022-10-24
type: landing

design:
  # Default section spacing
  spacing: '6rem'

sections:
  - block: resume-biography-3
    content:
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: me
      text: ''
      # Show a call-to-action button under your biography? (optional)
      button:
        text: Скачать CV
        url: uploads/resume.pdf
      headings:
        about: 'О себе'
        education: 'Образование'
        interests: 'Интересы'
    design:
      # Use the new Gradient Mesh which automatically adapts to the selected theme colors
      background:
        gradient_mesh:
          enable: true

      # Name heading sizing to accommodate long or short names
      name:
        size: md # Options: xs, sm, md, lg (default), xl

      # Avatar customization
      avatar:
        size: medium # Options: small (150px), medium (200px, default), large (320px), xl (400px), xxl (500px)
        shape: circle # Options: circle (default), square, rounded
  - block: markdown
    content:
      title: '🏒📊 Моя траектория: спорт + данные'
      subtitle: ''
      text: |-
        Привет! Я **Платон**, первокурсник Академии труда и социальных отношений (АТИ) при РУДН. Учусь на IT / Data Science, а в свободное время — на льду и на паркете: играю в хоккей и баскетбол.

        Моя цель — стать **аналитиком данных** в спортивной или финансовой сфере. Уже сейчас учусь применять Python, SQL и визуализацию к игровой статистике, чтобы видеть то, что скрыто от глаз.

        Люблю задавать вопросы данным: почему одна команда выигрывает, а другая — нет? Как метрики игрока влияют на результат? Хочу строить модели, которые помогают принимать решения — на корте, на льду или в бизнесе.

        Если у тебя есть проект на стыке спорта и анализа данных — давай обсуждать! 🤝🔥
    design:
      columns: '1'
  - block: collection
    id: papers
    content:
      title: Избранные проекты / Публикации
      filters:
        folders:
          - publications
        featured_only: true
    design:
      view: article-grid
      columns: 2
  - block: collection
    content:
      title: Последние наработки
      text: ''
      filters:
        folders:
          - publications
        exclude_featured: false
    design:
      view: citation
  - block: collection
    id: talks
    content:
      title: События и выступления
      filters:
        folders:
          - events
    design:
      view: card
  - block: collection
    id: news
    content:
      title: Последние новости
      subtitle: ''
      text: ''
      # Page type to display. E.g. post, talk, publication...
      page_type: blog
      # Choose how many pages you would like to display (0 = all pages)
      count: 10
      # Filter on criteria
      filters:
        author: ''
        category: ''
        tag: ''
        exclude_featured: false
        exclude_future: false
        exclude_past: false
        publication_type: ''
      # Choose how many pages you would like to offset by
      offset: 0
      # Page order: descending (desc) or ascending (asc) date.
      order: desc
    design:
      # Choose a layout view
      view: card
      # Reduce spacing
      spacing:
        padding: [0, 0, 0, 0]
  - block: cta-card
    demo: true # Only display this section in the HugoBlox Kit demo site
    content:
      title: 👉 Тоже хочешь сделать сайт как у меня?
      text: |-
        Сайт собран на HugoBlox Kit — бесплатном конструкторе для академических сайтов.
      button:
        text: Вдохновляться
        url: https://hugoblox.com/templates/
    design:
      card:
        # Card background color (CSS class)
        css_class: 'bg-primary-300 dark:bg-primary-700'
        css_style: ''
