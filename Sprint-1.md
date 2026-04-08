# Sprint 1

## Sprint Leader

Sprint Leader: Daniel Charouel

---

## Team Responsibilities

The team distributed responsibilities to ensure balanced workload and successful completion of Sprint 1 deliverables.

**Member 1 -- Daniel Charouel**
- Implemented the initial MVP interface using React
- Created the mobile-style GUI layout
- Added recommendation button
- Verified that the MVP matched the storyboard workflow
- Documented technology decisions

**Member 2 -- **
- Wrote the Challenges section in the Wiki
- Wrote the Implementation Summary section
- Described development difficulties and challenges faced during Sprint 1
- Reviewed documentation for clarity and completeness

**Member 3 -- Alex Crown**
- Confirmed that the diagram still reflects the implemented MVP behavior
- Wrote the Revised Use Case Diagram Sprint 1 section
- Helped define next sprint feature ideas

**Member 4 -- **
- Organized and formatted the GitHub repository
- Uploaded and ensured all files were correctly placed in the repository
- Created and managed GitHub issues and sub-issues
- Updated the project board and sprint timeline

---
## Original Use Case Diagram
<img width="349" height="349" alt="image" src="https://github.com/user-attachments/assets/0e8ff03f-f0c0-4e97-9cba-2d0fd8b17cef" />

---
## Revised Use Case Diagram Sprint 1
<img width="345" height="373" alt="image" src="https://github.com/user-attachments/assets/0a6d2209-8eef-4555-940f-288e476bb986" />

While working through Sprint 1, the use case diagram was updated to match what is being built in the MVP, that means removing actors and use cases that were out of scope: GoogleMapsAPI actor, UniversityDiningSystem actor, and Submit meal feedback. These were cut because the live congestion integration, school account integration, and a feedback loop were all excluded from the MVP, and it was best to match our goals. The MVP is only focused on delivering a simple working recommendation demonstration first, and these removed features require additional infrastructure that takes additional time, which is beyond what can be reasonably described in Sprint 1.

The four use cases reflect the core functionality being created during this sprint, linked to their corresponding features and issues below which will be developed in future sprints.

- Create recommendation request button — #Issue
- Build recommendation result card — #Issue
- Display one-sentence recommendation — #Issue
- Display ranked dining alternatives — #Issue
- Display basic meal detail dropdown — #Issue
- Connect output display to sample recommendation data — #Issue

---

## Technology Decisions

The team selected **React** as the development platform for the SmartDine MVP.

React was chosen because it lets us build interactive user interfaces efficiently and supports component-based development. Choosing React allowed us to be more prepared for when we are required to have our application be developed further and become more complicated.

---

## Implementation Summary

During Sprint 1 ....

---

## Sprint Outcome

Sprint 1 was ....

--- 
## Objectives for the next Sprint

For the next sprint, the team will focus on implementing the main code logic and linking to multiple databases. Student schedule and user information data will be collected through the constraint input and stored in the app’s database, which will be formatted and calculated to the user’s core goals. Menu and nutritional, and dining hall data will be pulled from a dynamic dataset or scrape, and congestion waiting time estimates will come from the Google Maps API. The ranking and filtering logic will then evaluate all these inputs together to return a ranked personalized recommendation to the user, and provide other options that align with the user’s goals.