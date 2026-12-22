---
# Leave the homepage title empty to use the site title
title:
date: 2022-10-24
type: landing

sections:
  # - block: hero
  #   content:
  #     title: 
  #     image:
  #       filename:
  #     cta:
  #       label: 
  #       url: 
  #     cta_alt:
  #       label: 
  #       url: 
  #     cta_note:
  #       label:        
  #     text: 
  #   design:
  #     background:
  #       gradient_end: 
  #       gradient_start: 
  #       text_color_light: true
  - block: about.biography
    id: about
    content:
      # title: Biography
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: admin
  # - block: features
  #   content:
  #     title: Skills
  #     items:
  #       - name: R
  #         description: 90%
  #         icon: r-project
  #         icon_pack: fab
  #       - name: Statistics
  #         description: 100%
  #         icon: chart-line
  #         icon_pack: fas
  #       - name: Photography
  #         description: 10%
  #         icon: camera-retro
  #         icon_pack: fas
  - block: experience
    id: experience
    content:
      title: Experience
      # Date format for experience
      #   Refer to https://wowchemy.com/docs/customization/#date-format
      date_format: Jan 2006
      # Experiences.
      #   Add/remove as many `experience` items below as you like.
      #   Required fields are `title`, `company`, and `date_start`.
      #   Leave `date_end` empty if it's your current employer.
      #   Begin multi-line descriptions with YAML's `|2-` multi-line prefix.
      items:
        - title: Software Engineering Intern
          company: Google
          company_url: 'https://about.google/'
          company_logo: google-logo
          location: Mountain View, California
          date_start: '2026-06-01'
          date_end: '2026-08-28'
          description: |1-
              Integrated vLLM into KerasHub to serve CausalLM models for TPU inference.
              
        - title: Gen AI Intern
          company: Scale AI
          company_url: 'https://scale.com/'
          company_logo: scale-ai-logo
          location: New York, New York
          date_start: '2025-06-26'
          date_end: '2025-12-26'
          description: |2-
              Designed domain-specific and adversarial evaluations for frontier LLMs; performed failure-mode analyses and delivered recommendations adopted in model updates.
              
              Oversaw end-to-end training and fine-tuning of a code-reasoning LLM; developed C++/Python solutions for top-3% Olympiad problems, applied LoRA/PEFT to enhance chain-of-thought, and benchmarked Olympiad-level reasoning to surface failure modes that informed architecture improvements.


        - title: Graduate Research Assistant & Teaching Fellow
          company: Yale University
          company_url: 'https://www.yale.edu/'
          company_logo: yale-logo-blue
          location: New Haven, Connecticut
          date_start: '2021-08-26'
          date_end: ''
          # description: |2-
          #     Responsibilities include:

          #     * Analysing
          #     * Modelling
          #     * Deploying
          description: |2-
              Research Assistant:
              * Member of [Computer Architecture and Security (CASLAB) Lab.](https://caslab.io/)

              Teaching Assistant:
              * EENG 200--Introduction to Electronics ([Jung Han](https://engineering.yale.edu/research-and-faculty/faculty-directory/jung-han))
              * EENG 201--Introduction to Computer Engineering ([Jakub Szefer](https://caslab.io/jakub/))

        - title: Undergraduate Research Assistant
          company: Villanova University
          company_url: 'https://www1.villanova.edu/'
          company_logo: villanova-logo
          location: Villanova, Pennsylvania
          date_start: '2018-03-01'
          date_end: '2021-05-31'
          # description: Taught electronic engineering and researched semiconductor physics.
    design:
      columns: '2'
  - block: selected_research
    id: research
    content:
      title: Selected Research
    design:
      columns: '1'
  - block: collection
    id: publications
    content:
      title: Publications
      text: |-
        {{% callout note %}}
        See the [complete publication list](./publication/), including peer-reviewed papers and preprints.
        {{% /callout %}}
      filters:
        folders:
          - publication
        exclude_featured: false
    design:
      columns: '2'
      view: citation
  # - block: collection
  #   id: featured
  #   content:
  #     title: Featured Publications
  #     filters:
  #       folders:
  #         - publication
  #       featured_only: true
  #   design:
  #     columns: '2'
  #     view: card
  # - block: collection
  #   id: posts
  #   content:
  #     title: Recent Posts
  #     subtitle: ''
  #     text: ''
  #     # Choose how many pages you would like to display (0 = all pages)
  #     count: 5
  #     # Filter on criteria
  #     filters:
  #       folders:
  #         - post
  #       author: ""
  #       category: ""
  #       tag: ""
  #       exclude_featured: false
  #       exclude_future: false
  #       exclude_past: false
  #       publication_type: ""
  #     # Choose how many pages you would like to offset by
  #     offset: 0
  #     # Page order: descending (desc) or ascending (asc) date.
  #     order: desc
  #   design:
  #     # Choose a layout view
  #     view: compact
  #     columns: '2'
  - block: collection
    id: talks
    content:
      title: Talks
      archive:
        text: See all talks
      filters:
        folders:
          - event
    design:
      columns: '2'
      view: compact
  - block: collection
    id: service
    content:
      title: Academic Service
      # Show every service entry on the homepage (0 = no limit).
      count: 0
      filters:
        folders:
          - service
    design:
      columns: '2'
      view: list
  - block: accomplishments
    id: awards
    content:
      # Note: `&shy;` is used to add a 'soft' hyphen in a long heading.
      title: 'Awards'
      subtitle:
      # Date format: https://wowchemy.com/docs/customization/#date-format
      date_format: Jan 2006
      # Accomplishments.
      #   Add/remove as many `item` blocks below as you like.
      #   `title`, `organization`, and `date_start` are the required parameters.
      #   Leave other parameters empty if not required.
      #   Begin multi-line descriptions with YAML's `|2-` multi-line prefix.
      items:
        - certificate_url: 
          date_end: ''
          date_start: '2026-05-06'
          description: ''
          organization: IEEE International Symposium on Hardware Oriented Security and Trust (HOST)
          organization_url: https://host.conferences.computer.org/2026/
          title: Best Student Paper Award
          url: ''
        - certificate_url: 
          date_end: ''
          date_start: '2021-05-01'
          description: ''
          organization: Villanova University
          organization_url: https://www1.villanova.edu/
          title: Dean’s Award for Academic Excellence
          url: ''
        - certificate_url: 
          date_end: ''
          date_start: '2021-05-01'
          description: ''
          organization: Villanova University
          organization_url: https://www1.villanova.edu/
          title: Dean’s Award for Meritorious Service
          url: ''

        # - certificate_url: https://www.coursera.org
        #   date_end: ''
        #   date_start: '2021-01-25'
        #   description: ''
        #   organization: Coursera
        #   organization_url: https://www.coursera.org
        #   title: Neural Networks and Deep Learning
        #   url: ''
        # - certificate_url: https://www.edx.org
        #   date_end: ''
        #   date_start: '2021-01-01'
        #   description: Formulated informed blockchain models, hypotheses, and use cases.
        #   organization: edX
        #   organization_url: https://www.edx.org
        #   title: Blockchain Fundamentals
        #   url: https://www.edx.org/professional-certificate/uc-berkeleyx-blockchain-fundamentals
        # - certificate_url: https://www.datacamp.com
        #   date_end: '2020-12-21'
        #   date_start: '2020-07-01'
        #   description: ''
        #   organization: DataCamp
        #   organization_url: https://www.datacamp.com
        #   title: 'Object-Oriented Programming in R'
        #   url: ''
    design:
      columns: '2'
  # - block: portfolio
  #   id: projects
  #   content:
  #     title: Projects
  #     filters:
  #       folders:
  #         - project
  #     # Default filter index (e.g. 0 corresponds to the first `filter_button` instance below).
  #     default_button_index: 0
  #     # Filter toolbar (optional).
  #     # Add or remove as many filters (`filter_button` instances) as you like.
  #     # To show all items, set `tag` to "*".
  #     # To filter by a specific tag, set `tag` to an existing tag name.
  #     # To remove the toolbar, delete the entire `filter_button` block.
  #     buttons:
  #       - name: All
  #         tag: '*'
  #       - name: Deep Learning
  #         tag: Deep Learning
  #       - name: Other
  #         tag: Demo
  #   design:
  #     # Choose how many columns the section has. Valid values: '1' or '2'.
  #     columns: '1'
  #     view: showcase
  #     # For Showcase view, flip alternate rows?
  #     flip_alt_rows: false
  # - block: markdown
  #   content:
  #     title: Gallery
  #     subtitle: ''
  #     text: |-
  #       {{< gallery album="demo" >}}
  #   design:
  #     columns: '1'
  # - block: tag_cloud
  #   content:
  #     title: Popular Topics
  #   design:
  #     columns: '2'
  - block: contact
    id: contact
    content:
      title: Contact
      # subtitle:
      # text: |-
      #   Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nam mi diam, venenatis ut magna et, vehicula efficitur enim.
      # Contact (add or remove contact options as necessary)
      email: anthony.etim@yale.edu
      # phone: 888 888 88 88
      # appointment_url: 'https://calendly.com'
      address:
        street: 10 Hillhouse Avenue
        city: New Haven
        region: CT
        postcode: '06520'
        country: United States
        country_code: US
      directions: 5th Floor, Dunham Laboratory
      # Choose a map provider in `params.yaml` to show a map from these coordinates
      coordinates:
        latitude: '41.3123'
        longitude: '-72.9244' 
      # office_hours:
      #   - 'Monday 10:00 to 13:00'
      #   - 'Wednesday 09:00 to 10:00'
      # contact_links:
      #   - icon: twitter
      #     icon_pack: fab
      #     name: DM Me
      #     link: 'https://twitter.com/Twitter'
      #   - icon: skype
      #     icon_pack: fab
      #     name: Skype Me
      #     link: 'skype:echo123?call'
      #   - icon: video
      #     icon_pack: fas
      #     name: Zoom Me
      #     link: 'https://zoom.com'
      # Automatically link email and phone or display as text?
      autolink: true
      # Email form provider
      # form:
      #   provider: netlify
      #   formspree:
      #     id:
      #   netlify:
      #     # Enable CAPTCHA challenge to reduce spam?
      #     captcha: false
    design:
      columns: '2'
---

<!-- <iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d2996.841158586838!2d-72.9270589242399!3d41.312319000648586!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x89e7d9b642fc7fc3%3A0xac0f89b6ff8adee2!2sDunham%20Laboratory%2C%2010%20Hillhouse%20Ave%2C%20New%20Haven%2C%20CT%2006511!5e0!3m2!1sen!2sus!4v1690060037768!5m2!1sen!2sus" width="600" height="450" style="border:0;" allowfullscreen="" loading="lazy" referrerpolicy="no-referrer-when-downgrade"></iframe> -->