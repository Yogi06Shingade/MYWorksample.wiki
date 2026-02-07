# Problem Statement

Read the case study below and answer the following questions:
1. As a business analyst, what role do you think you play here?
2. How would you apply the business analysis core concept model to this challenge?

**Introduction**

XYZ Imaging Labs is a specialist network of healthcare centers stationed across the country. Each clinic partners with local Universities and maintains rare and ultra-specialised scanning and imaging equipment used for pre-surgery scans, complex diagnostics cases, and for medical research.

**Current State**
For many years, XYZ Imaging Labs has been a leader in the industry, having a unique bond with Universities and having access to rare equipment. However, this position has lead to the company falling behind the potential competition in terms of customer experience and quality of auxiliary services, such as self-service, online access to imaging results, procedure booking system, etc.
Presently, the company has a web portal and a call center line that allows partner university members and clinics to book the equipment or view the test results. The web portal was built over a decade ago, it requires a separate login for each user, and lacks in functionality based on the recent customer satisfaction report. E.g. the users would love to be able to book or amend an appointment from within their clinic or university internal systems, without the need to log into a separate system. They would also love to link the imaging results with the patient records in their system. Both actions require an application programming interface that would allow for the integration to happen - which is not available for the current implementation of the portal.
Other features requested by the customers include an ability to see available timeslots for a particular piece of equipment for at least 6 months ahead (at the moment they can only book for as far as 2 months in advance), understand the costs of booking a particular type of appointment, and make changes to appointments in bulk - some universities book hundreds of appointments as a part of  a single research project.
All of these, plus a desire to be a leading provider not only in the quality of equipment, but also in customer experience, has convinced the top management of XYZ Imaging Labs to consider an investment into a new solution.

**Desired Future State**
XYZ Imaging Labs management knows the importance of addressing this business need. They have asked the internal PMO to address this issue while considering the following:
- Cost consciousness (Justify the investment and consider the ROI)
- Taking advantage of existing capabilities
- Concern for efficiency
- Short turnaround/delivery time
Imagine the PMO has appointed you as a Business Analyst.

Perform the following tasks:
1. Evaluate the business need and the solution scope, determine the organization’s existing capabilities and what expertise and resources can be leveraged. 
2. Consider the possibility of engaging a third-party vendor to implement the solution. 
3. Given the urgency mandated by management, you need to also plan or determine the activities that need to take place if this proposed development project proceeds.

# Analysis and Proposed Solution

1. As a business analyst, what role do you think you play here?

**Role of the Business Analyst**

As a Business Analyst in this case, my role is to act as the bridge between business needs and technical solutions. The role includes specifically:

* Elicit and analyze the requirements from stakeholders (SME, product owners, management, universities, clinics, and researchers).
* Assess current state vs. desired future state to identify gaps in functionality, usability, and integration.
* Clarify what features and integrations are essential and based on this, define the solution scope (for example, APIs, booking enhancements, and cost transparency).
* Evaluate options (internal development vs. third-party vendor) considering cost, ROI, efficiency, and delivery timelines.
* Coordinate communication between the PMO, IT teams, vendors, and end users to ensure alignment.
* Support decision-making by providing structured analysis, feasibility studies, and prioritization of requirements.

2. How would you apply the business analysis core concept model to this challenge?

**Applying the Business Analysis Core Concept Model (BACCM)**

The BACCM comprises six core concepts, as described in the following table:

| Core Concepts     | Application to XYZ Imaging Labs |
|------------------ |-----------|
| Change |  Transition from outdated portal to a modern, integrated solution with APIs, better booking, and improved customer experience.   |   
|  Need |  Customers require seamless integration with their systems, bulk booking, cost transparency, and extended scheduling. Project manager requires efficiency, ROI, and quick delivery.| 
| Solution |  Suggested a new or upgraded platform with API capabilities, enhanced booking features, cost visibility, and user-friendly design. The system could involve third-party vendor implementation.| 
| Stakeholder |  Internal stakeholders: PMO, Project Manager, IT staff. External Stakeholder: Universities, clinics, researchers, patients. Vendors may also be stakeholders if engaged. |
| Value |  Improved customer satisfaction, operational efficiency, and justified ROI.| 
| Context |  Healthcare industry with specialized equipment, academic partnerships, cost-conscious environment, and urgency for modernization.| 

**Activities to Plan:**

* Stakeholder workshops to refine requirements and prioritize features.
* Capability assessment of current IT systems and staff expertise.
* Vendor evaluation (RFP process, demos, cost-benefit analysis).
* Business case development to justify investment and ROI.
* Implementation roadmap balancing quick wins (e.g., extended booking window) with long-term goals (API integrations).
* Change management plan to ensure adoption across universities and clinics.

## BACCM Evaluation

1. Business Need and Solution Scope

**Business Need**

* Enhancing the customer experience: The current portal is outdated, lacks integration, and frustrates users.
* Operational efficiency: Bulk booking, extended scheduling, and cost transparency are critical for universities and clinics.
* Competitive positioning: To remain a leader in the respective market, XYZ must match equipment excellence with service excellence.
* ROI justification: Investment must demonstrate measurable improvements in satisfaction, efficiency, and revenue.

**Solution Scope**

* Core features: 
> * API integration with university/clinic systems.
> * Extended booking horizon (approx. 6 months).
> * Bulk booking functionality.
> * Cost transparency.
> * Enhanced authentication process (single sign-on).

* Enhancements: 
> * Redesigned portal with improved UX.
> * Mobile-friendly access.
> * Reporting dashboards.

2. Existing Capabilities and Resources

**Current Capabilities**

* Rare equipment and strong university partnerships (core differentiator).
* Existing IT infrastructure: Legacy portal and call center.
* Internal PMO and IT staff: Experienced in managing projects, but limited in modern web/API development.

**Resources to Leverage**

* Domain expertise: Deep knowledge of imaging workflows and university collaboration.
* Existing portal data: Can be migrated or integrated into new systems.
* University IT teams:  Collaborators for integration testing.

3. Considering Third-Party Vendor Engagement: Engaging a third-party vendor may involve the following benefits and risks.

**Benefits**

* Faster delivery using pre-built healthcare IT solutions.
* Access to specialized expertise in APIs, healthcare compliance, and UX.
* Reduced risk of technical debt compared to internal custom build.

**Risks**

* Higher upfront cost.
* Potential need for customization to fit XYZ’s unique workflows.
* Vendor dependency for future upgrades.
Recommendation: Engage a vendor for core platform development while retaining internal staff for customization, integration, and ongoing support.

4. Activities to Plan (Given Urgency)

Phase 1: Initiation (0–2 months)
* Stakeholder workshops to refine requirements.
* Capability assessment of current IT systems.
* Business case development (ROI, efficiency gains).
* Vendor evaluation (RFP, demos, cost-benefit analysis).

Phase 2: Quick Wins (2–6 months)
* Extend booking horizon to 6 months.
* Add cost visibility to portal.
* Begin bulk booking functionality.

Phase 3: Core Implementation (6–12 months)
* API development/integration with university systems.
* Portal redesign with modern UX and authentication.
* Pilot testing with select universities.

Phase 4: Full Rollout (12–18 months)
* Mobile-friendly access.
* Reporting dashboards.
* Change management and training for adoption.



