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

**Member 2 -- Abdulfattah Ahmed**
- Wrote the Challenges section in the Wiki
- Wrote the Implementation Summary section
- Described development difficulties and challenges faced during Sprint 1
- Reviewed documentation for clarity and completeness

**Member 3 -- Alex Crown**
- Confirmed that the diagram still reflects the implemented MVP behavior
- Wrote the Revised Use Case Diagram Sprint 1 section
- Helped define next sprint feature ideas

**Member 4 -- Edrees Husseini**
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

During Sprint 1, the SmartDine MVP was implemented as a front-end React application that simulates the dining recommendation workflow based on our storyboard.

The main application structure was built using React components to represent each part of the user interaction. The interface includes a recommendation request button, a result display card, and a ranked list of dining options. When the user clicks the recommendation button, the system displays a one-sentence recommendation along with alternative options, matching the behavior defined in our storyboard.

Since this sprint focused only on the MVP interface, mock/sample data was used to simulate dining locations, wait times, and nutritional information instead of integrating real APIs. This allowed the team to demonstrate the full user flow without requiring backend or database functionality.

Overall, the implementation successfully reflects the core feature of SmartDine by showing how a user can request and receive a dining recommendation in a simple and intuitive interface.

---

## Challenges

During Sprint 1, the team faced several challenges while developing the SmartDine MVP, particularly in translating the storyboard into a working user interface.

One of the main challenges was implementing the **UI flow in React** to match the storyboard. While the storyboard clearly showed how the user would interact with the system, translating that into components and ensuring smooth transitions between actions (such as clicking the recommendation button and displaying results) required additional planning and adjustments.

Another challenge was **working without real backend or API integration**. Since features like Google Maps congestion data and dining hall APIs were out of scope for this sprint, the team had to rely on mock data. This limited the ability to test real-world scenarios and required careful structuring of sample data to still reflect realistic outputs.

The team also faced challenges in **ensuring consistency across all deliverables**, including the use case diagram, user stories, and MVP implementation. Adjustments had to be made to remove features that were not included in the sprint to keep everything aligned.

Overall, these challenges helped the team better understand the importance of iterative development and keeping the system scope realistic within a sprint.

---

## Development Difficulties

During development, the team encountered difficulties related to both technical implementation and coordination.

A key difficulty was **breaking down the feature into smaller React components** that could be developed independently and then combined into a single interface. Ensuring that each component worked together correctly required debugging and adjustments during integration.

Another difficulty was **simulating system behavior without backend logic**. Since the recommendation system is meant to process multiple inputs, simplifying that behavior using static data required making assumptions about outputs and structuring the UI accordingly.

Additionally, the team experienced some challenges with **time management and task coordination within the sprint**. Since multiple team members were working on different parts of the UI, it required communication and updates to ensure everything aligned with the final MVP.

These difficulties highlighted the importance of modular design, clear task division, and frequent communication within the team.

---

## Addressing Technical Challenges

To address the challenges encountered during Sprint 1, the team applied several practical solutions.

To manage the UI complexity, the system was divided into smaller React components, allowing each team member to focus on a specific part of the interface. These components were then integrated to form the complete user workflow.

To overcome the lack of real data, the team used **mock/sample data** to simulate dining recommendations, wait times, and nutritional information. This allowed the MVP to demonstrate expected system behavior without requiring full backend implementation.

The team also improved coordination by using GitHub issues and clear task assignments to track progress and ensure all parts of the feature were completed on time. Regular communication helped resolve issues quickly and maintain consistency across the project.

These approaches allowed the team to successfully deliver a working MVP within the sprint constraints.

---

## Sprint Outcome

Sprint 1 was successful in delivering a working MVP that demonstrates the core functionality of the SmartDine system.

The team was able to implement a functional user interface that aligns with the storyboard and allows users to request a dining recommendation and view ranked alternatives. All key UI components, including the recommendation button, result display, and meal detail dropdown, were completed and connected using sample data.

Additionally, the team ensured that the MVP remained consistent with the defined use cases and features by refining the use case diagram and removing out-of-scope components such as external APIs and feedback systems.

While the system does not yet include backend logic or real-time data integration, the MVP successfully proves the concept of the application and provides a strong foundation for future development in the next sprint.

--- 
## Objectives for the next Sprint

For the next sprint, the team will focus on implementing the main code logic and linking to multiple databases. Student schedule and user information data will be collected through the constraint input and stored in the app’s database, which will be formatted and calculated to the user’s core goals. Menu and nutritional, and dining hall data will be pulled from a dynamic dataset or scrape, and congestion waiting time estimates will come from the Google Maps API. The ranking and filtering logic will then evaluate all these inputs together to return a ranked personalized recommendation to the user, and provide other options that align with the user’s goals.