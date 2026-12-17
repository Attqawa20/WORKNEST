# 05 — Information Architecture and User Flows

## 5.1 Public website structure

```text
Public Website
├── Home
├── Services
│   └── Service Detail
├── About
│   └── Consultant Profile
├── Portfolio
│   └── Case Study Detail
├── Testimonials
├── Insights
│   └── Article Detail
└── Contact
    └── Consultation Enquiry
        └── Confirmation
```

Primary navigation: Services, About, Portfolio, Testimonials, Insights and Contact. The primary call to action is Book a Consultation.

## 5.2 Admin dashboard structure

```text
Admin Dashboard
├── Overview
├── Leads
│   └── Lead Detail
├── Follow-ups
├── Consultations
│   ├── Scheduled
│   └── Completed
├── Services
├── Portfolio
├── Testimonials
├── Insights
└── Settings
```

The admin structure separates operational work (leads, follow-ups and consultations) from public-content maintenance (services, portfolio, testimonials and insights).

## 5.3 Consultation enquiry flow

```mermaid
flowchart TD
    A[Visitor lands on website] --> B[Explores services and credibility content]
    B --> C[Selects Book a Consultation]
    C --> D[Completes enquiry form]
    D --> E{Input valid?}
    E -- No --> F[Show validation feedback]
    F --> D
    E -- Yes --> G[Submit enquiry]
    G --> H[Show confirmation state]
```

The diagram describes the intended experience. Actual data submission and notification delivery require implementation.

## 5.4 Lead follow-up flow

```mermaid
flowchart TD
    A[Administrator opens dashboard] --> B[Views lead list]
    B --> C[Selects a lead]
    C --> D[Reviews lead details]
    D --> E[Checks status and follow-up]
    E --> F[Records next action or updates status]
    F --> G[Returns to lead overview]
```

## 5.5 Navigation principles

- Keep high-frequency destinations easy to reach.
- Use page titles and active states to orient the user.
- Keep public navigation distinct from admin navigation.
- Use consistent patterns for list, detail and edit experiences.
- On mobile, prioritise the most important destinations and actions.

## 5.6 Figma source

[Open the WORKNEST Figma file](https://www.figma.com/design/OFBbhgv9awLglWVtZvPpnf/WORKNEST)
