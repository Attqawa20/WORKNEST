# 03 — Product Requirements

## 3.1 Product requirements

Requirements below describe the intended design behaviour. They are not evidence of a functioning production backend.

### Public website

| ID | Requirement | Priority |
|---|---|---|
| WEB-01 | Present the consultancy and its value proposition clearly | Must |
| WEB-02 | Provide navigation to Services, About, Portfolio, Testimonials, Insights and Contact | Must |
| WEB-03 | Provide a visible Book a Consultation action | Must |
| WEB-04 | Allow visitors to review service details | Must |
| WEB-05 | Present portfolio/case-study content | Should |
| WEB-06 | Present testimonials and insights content | Should |
| WEB-07 | Provide a contact/consultation enquiry form | Must |
| WEB-08 | Show a clear confirmation or feedback state after form submission | Must |
| WEB-09 | Adapt layout and navigation for desktop, tablet and mobile | Must |

### Administration dashboard

| ID | Requirement | Priority |
|---|---|---|
| ADM-01 | Provide an overview of key admin areas | Must |
| ADM-02 | Provide a lead-management view | Must |
| ADM-03 | Support lead detail and follow-up workflows in the design | Must |
| ADM-04 | Provide consultation views, including scheduled and completed states | Must |
| ADM-05 | Provide content-management areas for services and portfolio | Should |
| ADM-06 | Provide management areas for testimonials and insights | Should |
| ADM-07 | Provide settings and account-related screens | Should |
| ADM-08 | Provide responsive admin navigation | Must |

## 3.2 Non-functional design requirements

- **Consistency:** repeated components should use consistent spacing, typography and states.
- **Responsiveness:** key tasks should remain accessible at common viewport sizes.
- **Clarity:** labels and actions should use familiar language.
- **Feedback:** interactive controls should communicate selected, success, error or disabled states where relevant.
- **Accessibility:** contrast, keyboard access, focus visibility, semantics and screen-reader behaviour must be validated in implementation.
- **Maintainability:** reusable components and tokens should reduce visual drift.

## 3.3 Key user stories

**Prospective client**
- As a visitor, I want to understand the consultancy's services so I can decide whether they fit my needs.
- As a visitor, I want to review relevant work and testimonials so I can evaluate credibility.
- As a visitor, I want to request a consultation so I can discuss my situation.
- As a visitor, I want confirmation after submitting an enquiry so I know what happened.

**Administrator**
- As an administrator, I want to see incoming leads so I can prioritise follow-up.
- As an administrator, I want to open a lead record so I can understand its details.
- As an administrator, I want to review scheduled and completed consultations.
- As an administrator, I want to update website content from organised sections.

## 3.4 Acceptance criteria examples

**Consultation enquiry**
- The visitor can locate the consultation action.
- The form presents understandable field labels.
- Required fields are distinguishable.
- Validation and confirmation states are represented in the design.
- The flow is usable at mobile widths.

**Lead review**
- The admin can reach the lead list from the dashboard navigation.
- A lead can be opened to review its detail view.
- Follow-up information and status are visually identifiable.
- The layout preserves access to primary actions on smaller screens.

## 3.5 Assumptions and dependencies

- The consultancy has approved service descriptions and brand content.
- Admin users have permission to access management screens.
- A future implementation will provide secure authentication and persistent data.
- Actual notification, email and calendar behaviour will require integration decisions.
