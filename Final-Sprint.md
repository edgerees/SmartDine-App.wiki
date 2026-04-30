# Final Sprint

**Sprint Leader:** Daniel Charouel
**Project Name:** SmartDine – Student Dining Optimization System

---

# Member 1 — Daniel Charouel

## Implementation Work Completed

* Designed and implemented the SmartDine user interface using React
* Built the initial working application from scratch
* Implemented functionality for displaying ranked dining recommendations
* Implemented meal details dropdown functionality for each dining option
* Developed filtering functionality to allow sorting recommendations by:
  * Highest protein
  * Lowest calories
  * Lowest cost

## Diagrams Created

## Layered Architecture Diagram

<img width="653" height="845" alt="Diagram 1" src="https://github.com/user-attachments/assets/e9bd127a-a7a9-4c3c-bf06-880c9482f768" />

## Sequence Diagram (User selects filter → system processes request → results displayed)

<img width="652" height="843" alt="Diagram 2" src="https://github.com/user-attachments/assets/a6017dd8-5cae-4e39-9f85-32c891dad974" />

## Class Diagram (UI, RecommendationService, DiningRepository)

<img width="651" height="527" alt="Diagram 3" src="https://github.com/user-attachments/assets/9456cb3a-5c6b-4b24-8edc-4e4c2a713f10" />

## Flow Diagram (User selects filter → system filters and ranks results → results displayed)

<img width="362" height="839" alt="Diagram 4" src="https://github.com/user-attachments/assets/eefc7763-b614-4b9b-9486-190622ca5ce3" />

## Technology Used

The SmartDine application was developed using the following technologies:

## React
React was used to build the user interface and manage user interactions such as selecting filters and viewing meal details.

## Vite
Vite was used as the development environment to quickly build and run the React application.

## JavaScript
JavaScript was used to implement application logic, including filtering and displaying ranked dining recommendations.

## CSS
CSS was used to style the application interface and ensure the layout fits a mobile-sized screen.

## Git and GitHub
Git and GitHub were used for version control, collaboration, and managing the project repository.

## Layered Architecture
A layered architecture design pattern was used to separate the system into:

* User Interface layer
* Business Logic layer
* Persistence layer

---

# Member 2 — Filtering System & Documentation - Abdulfattah Ahmed

## Implementation Work Completed

Implemented improvements to the SmartDine filtering system within the React MVP interface. Updated the recommendation controls by adding a reset filter feature that allows users to quickly clear selected filters and return the dining recommendations back to the default state. Improved the filtering UI layout to make the recommendation workflow more organized and user-friendly while keeping the implementation lightweight and compatible with the existing front-end structure.

Additionally, reviewed the filtering and recommendation workflow to ensure consistency with the MVP goals and overall user experience defined in previous deliverables.

## Diagrams Created

### Conceptual Class Diagram
<img width="411" height="598" alt="ConceptualClassDiagram" src="https://github.com/user-attachments/assets/6eee757b-9e53-4df9-9212-a7099c1a1b71" />


### Detailed Class Diagram
<img width="650" height="782" alt="DetailedClassDiagram" src="https://github.com/user-attachments/assets/737f70cd-5756-497f-9a7b-78c3dd750aad" />


### Sequence Diagram
<img width="592" height="422" alt="sequencediagram" src="https://github.com/user-attachments/assets/77944f7f-177c-466d-8b12-10ff8ee73950" />


### Component Diagram
<img width="832" height="392" alt="componentdiagram" src="https://github.com/user-attachments/assets/2c2d4792-dab6-48e7-8cb7-ba8a4da1a36d" />

These diagrams were created to model the system structure, interactions between components, filtering workflow behavior, and overall MVP architecture.

## Testing / Integration Work

Tested the updated filtering controls and reset functionality within the React interface to ensure recommendations displayed correctly after user interaction. Verified that resetting filters correctly restored the default recommendation state and cleared previous selections.

Reviewed the integration between the recommendation display, filtering controls, and meal detail dropdowns to confirm that all interface components continued functioning correctly after the implementation updates.

---

# Member 3 - Persistence / Data Layer - Alex Crown

## Implementation Work Completed

During the final sprint, I was responsible for setting up the data layer in SmartDine, which includes the Express backend, the data repository, with the sentence recommendation feature.

The Express backend was built in server.js using Node.js and Express, and two API endpoints were created; GET /api/dining for fetching locations without distance, and GET /api/dining/location for fetching the locations with a GPS based distance. Then the system estimates the walk time so the user can plan quickly. Three main functions power the backend; getEstimatedWaitTime() adjusts each location's base wait time dynamically based on the current hour of day, and tries to simulate real traffic patterns like breakfast rush, lunch rush, and dinner rush, because accessing the google data requires a paywall. In calculateDistance(), I used the Haversine formula to calculate the distance in miles between the student's GPS coordinates (Will request user) and each dining location. getWalkTime() converts that distance into an estimated walk time using an average walking speed of 20 minutes per mile. 

The data repository was built in DiningRepository, and serves as the bridge between the frontend and the backend. Inside of this class, getDiningLocations() requests the student's GPS location from the browser, then fetches all dining locations from the backend with attached data like dynamic wait times, distance, and walk time. Then, getDiningLocationsByCategory() builds on this by filtering the returned locations by a given category such as dining hall, retail, or cafe. Finally, generateRecommendation() was added to RecommendationService to produce a single sentence describing the top ranked dining option, including its wait time, walk time, filter reason, and payment method. 

## Diagrams Created

### Conceptual Class Diagram
<img width="791" height="545" alt="Screenshot 2026-04-28 at 6 33 38 PM" src="https://github.com/user-attachments/assets/34f098af-fe83-484e-b4ff-47865be8b0f4" />

### Detailed Class Diagram
<img width="552" height="650" alt="Screenshot 2026-04-29 at 6 54 11 PM" src="https://github.com/user-attachments/assets/1ba3afbc-c66f-40c9-a0ed-1df4603bde30" />

### Sequence Diagram
<img width="669" height="602" alt="Screenshot 2026-04-29 at 6 54 22 PM" src="https://github.com/user-attachments/assets/6e89f599-5dad-4323-b73c-0d8963b01499" />

### Architecture Diagram
<img width="777" height="462" alt="Screenshot 2026-04-29 at 7 28 40 PM" src="https://github.com/user-attachments/assets/2c45acea-0cc9-4b97-9388-32104b5bd726" />

## Database / Data Management Work

The original plan when creating this app was to pull the live menu data directly from GMU's dining website, which is powered by Sodexo DineOnCampus. This would have allowed the app to display real time menu items and current availability, which would have been realistic. However, after some research, I found that Sodexo does not provide a public API, and actively restricts third-party access to their data. Any attempt to access the DineOnCampus endpoints returned authentication errors which made live data retrieval impossible without breaking terms.

As a result, a static but semi-realistic dataset was built manually in diningData.json. The file contains 18 real GMU dining locations including all 4 dining halls and 14 retail and cafe locations, each with 3 real menu items, GPS coordinates, base wait times, categories, street addresses, and nutrition information. Each meal includes a name, calorie count, protein content, and cost, where a cost of 0 indicates a meal swipe is required. Although the dataset is not live, the app still behaves dynamically because the backend updates wait times based on the current hour of day, which sort of simulates realistic traffic data (Which I couldn’t do because of a paywall on Google) such as breakfast, lunch, and dinner rush. This kept the system lightweight and reliable for the demo without depending on an external database connection that could fail.

---

# Member 4 — Architecture, Documentation, and Demo Preparation - Edrees Husseini


## Implementation Work Completed

I updated SmartDine so it now feels more like a real decision-support app instead of just a basic dining list. I added demo student profiles with things like age, height, weight, meal swipes, dining dollars, goals, and dietary preferences so the app can give more personalized recommendations. The recommendation system now ranks dining options based on wait time, nutrition, cost, meal swipes, and the student’s goal like maintaining, losing, or gaining weight. I also improved the UI so the demo looks cleaner and shows the student profile, calorie target, best meal match, and reasons for why SmartDine picked that dining option.


## Diagrams Created

### Conceptual Class Diagram
<img width="2882" height="1086" alt="1" src="https://github.com/user-attachments/assets/5cac3342-38f9-4426-8975-ee67222a067a" />


### Detailed Class Diagram
<img width="2538" height="2580" alt="2" src="https://github.com/user-attachments/assets/5433202f-f563-4dff-afa2-9cb339ede70e" />

### Sequence Diagram
<img width="4005" height="2178" alt="3" src="https://github.com/user-attachments/assets/d5254ec0-5854-400b-9af7-d17497bcde99" />


### Architecture Diagram
<img width="871" height="2742" alt="4" src="https://github.com/user-attachments/assets/e9c16bfa-fc61-4f37-98e2-6700ff7f160a" />


...

## Documentation and Wiki Updates

I updated the project documentation and wiki to clearly reflect the system architecture, design decisions, and how the different layers interact. I also refined the diagrams and descriptions to ensure they accurately represent the current implementation and added details for new features like swipe tracking and enhanced recommendations. These updates help make the project easier to understand, maintain, and extend.

## Demo Preparation

To prepare for the demo, I reviewed the app’s core functionality and practiced explaining how user input flows through the system to generate recommendations. I focused on clearly demonstrating key features like filtering by time and traffic, as well as displaying swipe balance and detailed recommendation messages. This preparation helped ensure a smooth and confident walkthrough of the app during the presentation.

Run Frontend:
npm install
npm run dev

Run Backend:
cd backend
npm install
npm start
---

# Software Reuse

## Reused Elements

During the development of SmartDine we reused several existing tools and libraries, as well as included formulas to help develop and improve reliability of our design.

* Express.js was used to build the backend server, and the Express documentation was referenced frequently for setting up routes, middleware, and handling HTTP requests. Reusing Express saved significant time compared to building a custom server from scratch. 

* The Haversine formula was used as the basis for the calculateDistance() function in server.js, because it is a well-known mathematical formula used in navigation software to calculate the distance in miles between two GPS coordinates using the Earth's radius. [Reference:](https://en.wikipedia.org/wiki/Haversine_formula)

* The Browser Geolocation API was used in DiningRepository.js via navigator.geolocation.getCurrentPosition() to retrieve the student's current GPS location. This is a built-in browser API that required no external library, and requests the user to access their location with a popup. [Reference:](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API)

* React useState Hook was used throughout App.jsx to manage the component state which includes the filter selection, location results, and UI visibility. This is the standard React pattern for state management. [Reference:](https://react.dev/reference/react/useState)

## Was Reuse Beneficial?

Reuse was very beneficial in most cases but had small limitations in others. The Express.js and the React useState hook were straightforward reuses that saved time and worked exactly as expected. The Browser Geolocation API was also particularly valuable because it gave the app access to GPS coordinates with a single function call which made the entire distance and walk time feature possible without building any custom location infrastructure.

The Haversine formula was reused from a mathematical reference rather than a library, so this meant it had to be manually implemented and tested. This gave our team full control over how the calculation worked and avoided importing libraries or packages, even though this took more effort.

The biggest limitation of reuse in this project was the inability to reuse Sodexo's DineOnCampus data. Had that API been accessible, the entire dataset could have been pulled automatically instead of being built manually. This was the one area where reuse would have saved the most time but was not possible due to the access restrictions.

---

# Final Sprint Summary

The SmartDine system allows users to receive ranked dining recommendations, view meal details, and apply filtering options based on nutritional and cost related.

The system demonstrates a layered architecture consisting of:

* User Interface layer
* Business Logic layer
* Data layer

---

# Change Log

## Sprint 1
- Created the initial SmartDine React application.
- Implemented the basic mobile-style user interface.
- Added the "Get Recommendation" button.
- Added ranked dining recommendation placeholders.
- Added meal details dropdowns for each recommendation.

## Final Sprint
- Added a layered architecture structure with separate UI, business logic, and data layers.
- Integrated the React frontend with the backend dining data.
- Added filtering functionality for highest protein, lowest calories, and lowest cost.
- Updated filtering logic so restaurants are ranked based on all available meals instead of only the first meal.
- Updated meal display order so meals are sorted based on the selected filter.

## Requirement / Design Changes
- The original MVP only displayed hard-coded recommendations.
- During the final sprint, the system was updated to retrieve dining data through the backend and apply filtering logic through the service layer.
- The team accommodated this change by separating responsibilities across the UI layer, business logic layer, and data layer.