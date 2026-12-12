---
title: ''
summary: 'Freelance penetration testing and offensive security services by Nicolas Cartier, Penbeast.'
date: 2026-12-12
type: landing

sections:
  - block: dev-hero
    id: hero
    content:
      username: me
      greeting: "Hello, I'm"
      show_status: true
      show_scroll_indicator: true
      typewriter:
        enable: true
        prefix: "I help organizations"
        strings:
          - "test their web applications"
          - "challenge their infrastructure"
          - "understand their security exposure"
          - "prioritize practical remediation"
        type_speed: 65
        delete_speed: 35
        pause_time: 2200
      cta_buttons:
        - text: View Services
          url: "#services"
          icon: arrow-down
        - text: Contact Nicolas
          url: "#contact"
          icon: envelope
    design:
      style: centered
      avatar_shape: circle
      animations: true
      background:
        color:
          light: "#f7faf9"
          dark: "#09100d"
      spacing:
        padding: ["6rem", "0", "4rem", "0"]

  - block: tech-stack
    id: services
    content:
      title: "Penetration Testing Services"
      subtitle: "Independent offensive security assessments focused on real risk and actionable results"
      categories:
        - name: Application Security
          items:
            - name: Web Applications
            - name: APIs
            - name: Mobile Backends
            - name: Authentication
        - name: Infrastructure
          items:
            - name: External Assessments
            - name: Internal Assessments
            - name: Active Directory
            - name: Network Security
        - name: Advisory & Remediation
          items:
            - name: Secure Code Review
            - name: Threat Modeling
            - name: Security Retesting
            - name: Remediation Support
    design:
      style: grid
      show_levels: false
      background:
        color:
          light: "#ffffff"
          dark: "#0d1712"
      spacing:
        padding: ["4rem", "0", "4rem", "0"]

  - block: resume-experience
    id: experience
    content:
      title: "Experience"
      date_format: "Jan 2006"
      items:
        - title: "Founder & CEO"
          company: "Penbeast"
          company_url: "https://penbeast.fr"
          location: "France"
          date_start: "2025-01-01"
          date_end: ""
          description: |-
            * Lead offensive security engagements from scoping through remediation follow-up
            * Perform web application, REST API, and Active Directory penetration testing
            * Deliver technical reports and executive summaries aligned with business risk
            * Manage client relationships, vulnerability tracking, and security improvement initiatives
        - title: "Senior Application Security Engineer"
          company: "Accor"
          company_url: ""
          location: "France"
          date_start: "2022-09-01"
          date_end: ""
          description: |-
            * Assess applications, APIs, Active Directory environments, and business-critical infrastructures
            * Perform secure code reviews and support engineering teams through remediation
            * Validate fixes through retesting and communicate risk to technical and business stakeholders
            * Improve penetration testing methodologies, tooling, automation, and testing playbooks
        - title: "Penetration Tester"
          company: "CGI Business Consulting"
          company_url: ""
          location: "La Défense, France"
          date_start: "2020-03-01"
          date_end: "2021-10-31"
          description: |-
            * Delivered web and API penetration tests across multiple industries
            * Managed client engagements, reporting, retesting, and remediation coordination
            * Applied OWASP, PTES, and risk-based vulnerability prioritization
    design:
      columns: "1"
      background:
        color:
          light: "#f3f6f4"
          dark: "#09100d"
      spacing:
        padding: ["4rem", "0", "4rem", "0"]

  - block: contact-info
    id: contact
    content:
      title: "Discuss a Security Engagement"
      subtitle: "Planning a penetration test or security assessment?"
      text: |-
        Tell Nicolas about the scope, systems, and objectives of your assessment.
        For availability and engagement enquiries, email nicolas@penbeast.fr or connect through LinkedIn.
      email: "nicolas@penbeast.fr"
      autolink: true
    design:
      columns: "1"
      background:
        color:
          light: "#ffffff"
          dark: "#0d1712"
      spacing:
        padding: ["4rem", "0", "4rem", "0"]

  - block: cta-card
    content:
      title: "Open for Penetration Testing Engagements"
      text: |-
        Work directly with Nicolas Cartier through **Penbeast** for focused, practical offensive security testing.
      button:
        text: "Connect on LinkedIn"
        url: "https://www.linkedin.com/in/nicolas-cartier01/"
        new_tab: true
    design:
      card:
        css_class: 'bg-gradient-to-br from-primary-200 via-primary-100 to-secondary-200 dark:from-primary-600 dark:via-primary-700 dark:to-secondary-700'
        text_color: dark
      background:
        color:
          light: "#f3f6f4"
          dark: "#09100d"
      spacing:
        padding: ["4rem", "0", "6rem", "0"]
---
