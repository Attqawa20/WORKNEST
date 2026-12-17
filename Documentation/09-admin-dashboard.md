# 09 — Admin Dashboard

## 9.1 Purpose

The admin dashboard supports the internal work behind the public consultancy website. Its structure groups enquiry operations and content maintenance into a central workspace.

## 9.2 Main areas

| Area | Intended purpose |
|---|---|
| Overview | Provide a starting point and summary of admin activity |
| Leads | Review prospective client enquiries |
| Follow-ups | Track next actions and communication progress |
| Consultations | Review scheduled and completed consultations |
| Services | Maintain service information |
| Portfolio | Maintain project and case-study content |
| Testimonials | Maintain client feedback content |
| Insights | Maintain articles and editorial content |
| Settings | Manage configuration and account-related options |

## 9.3 Lead workflow

The design connects a lead list to a detail view where an administrator can review information, status and follow-up context. The exact data model, role permissions and audit trail remain implementation decisions.

## 9.4 Consultation management

The design includes scheduled and completed consultation views. A production system should define ownership, time zone handling, cancellation/rescheduling rules, reminders and calendar integration.

## 9.5 Content management

The dashboard separates content types so administrators can locate and maintain the relevant public-facing information. A production build should include validation, preview, draft/publish states, version history and permission controls.

## 9.6 Responsive admin design

On smaller screens, navigation and dense data views need careful prioritisation. A mobile implementation should expose the most important record information and actions without relying on a horizontally compressed desktop table.

## 9.7 Scope notes

The Figma work includes multiple admin interface states and responsive navigation explorations. Prototype navigation should not be confused with a live data-management system. Persistent create, read, update and delete operations require backend implementation.

## 9.8 Source

[WORKNEST Figma file](https://www.figma.com/design/OFBbhgv9awLglWVtZvPpnf/WORKNEST) — Admin Dashboard page.
