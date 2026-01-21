# **2. Requirements**

This section outlines the functional requirements for the **Campus Guide** application, organized as a prioritized **Backlog** of **User Stories**. These requirements have been analyzed to ensure they meet the needs of our diverse student and faculty population.

## **2.1 Backlog**

We use **GitHub Projects** to organize our backlog and manage sprint planning. All requirements have been converted into **User Stories** by the end of **Sprint #1** to ensure clear communication with the **Product Owner**.

**Direct link to User Story Issues:**
[**GitHub User Story Backlog**](https://github.com/RobertMounsef/soen390Project/issues?q=is%3Aissue%20state%3Aopen%20label%3Auser-story)



### **User Story Standards**
Every user story in our backlog adheres to the following mandatory structure:
> **As a** [user description], **I want to** [functionality], **so that** [goal/benefit].

Furthermore, each story is supported by **Acceptance Criteria** that are crystal clear and non-ambiguous to facilitate successful acceptance testing with the **Product Owner**.

### **Organization & ID System**
**User stories** are grouped into **EPICs**, which represent the general features of the software. We utilize an incremental **ID system** for traceability:
* **EPIC ID**: Assigned a whole number (e.g., **EPIC #1**).
* **User Story ID**: Assigned an increment ID (e.g., **US-1.1**).

---

## **EPIC #1: Explore the campus map**
**Description:** Covers all functionality related to exploring and viewing campus maps for both SGW and Loyola campuses.

* **US-1.1: Support both SGW and Loyola campus maps**
    * **Story**: **As a student**, I want to view both **SGW** and **Loyola** campus maps, so that I can navigate to any location on either campus.
    * **Acceptance Criteria**:
        * The application displays a map interface.
        * Users can view the SGW and Loyola campus maps.
        * Both maps are accurate, up-to-date, and load without errors.
        * Maps are interactive and allow zooming and panning.
* **US-1.2: Make shapes for the campus buildings**
    * **Story**: **As a student**, I want campus buildings to have **distinct shapes**, so that I can easily distinguish them from city buildings.
    * **Acceptance Criteria**:
        * Campus buildings are displayed with distinct shapes/outlines.
        * Buildings are visually different from surrounding city buildings at all zoom levels.
* **US-1.3: Switch between campuses (toggle button)**
    * **Story**: **As a student**, I want to easily switch between campuses using a **toggle button**, so that I can quickly navigate between locations.
    * **Acceptance Criteria**:
        * A toggle button is visible and functional in the UI.
        * Clicking the toggle switches between SGW and Loyola views smoothly.
* **US-1.4: Show the building I am currently located in**
    * **Story**: **As a student**, I want to see which building I am **currently located in**, so that I can orient myself.
    * **Acceptance Criteria**:
        * Uses device location services to highlight/mark the current building on the map.
        * Location updates in real-time as the user moves.
* **US-1.5: Show additional information for each building**
    * **Story**: **As a student**, I want to see **pop-up information** about buildings, so that I can learn about facilities and departments.
    * **Acceptance Criteria**:
        * Tapping a building displays a modal with relevant details (name, departments, facilities).
        * Information is accurate and displays correctly on different screen sizes.

---

## **EPIC #2: Outdoor directions**
**Description:** Covers all functionality related to getting outdoor directions between buildings and locations using the **Google Maps API**.

* **US-2.1: Select start and destination building**
    * **Story**: **As a student**, I want to select buildings by **clicking or typing**, so that I can get directions to my desired location.
    * **Acceptance Criteria**:
        * Users can click on the map or use a search field with autocomplete to select buildings.
* **US-2.2: Use current location as start**
    * **Story**: **As a student**, I want to use my **current location** as the starting point, so that I can quickly plan my route.
    * **Acceptance Criteria**:
        * A 'Use Current Location' option automatically sets the GPS position as the start point.
* **US-2.3: Show directions on the map (using Google API)**
    * **Story**: **As a student**, I want turn-by-turn directions displayed as a **route overlay**, so that I can navigate efficiently.
    * **Acceptance Criteria**:
        * Route is clearly visible with distance and estimated travel time provided via Google Maps API.
* **US-2.4: Support directions from SGW to Loyola and vice versa**
    * **Story**: **As a student**, I want to get directions **between campuses**, so that I can navigate between different campus locations.
    * **Acceptance Criteria**:
        * Directions are calculated correctly for inter-campus travel in both directions.
* **US-2.5: Support multiple transportation ways**
    * **Story**: **As a student**, I want to choose between **Walk, Car, and Public transportation**, so that I can match my travel preference.
    * **Acceptance Criteria**:
        * Provides routes and estimated times for all three modes.
* **US-2.6: Support for the Concordia Shuttle Service**
    * **Story**: **As a student**, I want to see **shuttle service** options, so that I can use the shuttle when traveling between campuses.
    * **Acceptance Criteria**:
        * Shuttle schedule is integrated, showing next available times and stop locations.

---

## **EPIC #3: Directions to my next class (Google Calendar)**
**Description:** Functionality to automatically get directions by connecting to **Google Calendar**.
*Note: This is an alternative to Epic #4; only one will be implemented.*

* **US-3.1: Connect to my Google Calendar**
    * **Story**: **As a student**, I want to connect my **Google account**, so the app can access my course schedule.
    * **Acceptance Criteria**: Secure OAuth2 implementation for connection and data access.
* **US-3.2: Select among multiple calendars**
    * **Story**: **As a student**, I want to **choose specific calendars**, so that I can pick the one with my course schedule.
    * **Acceptance Criteria**: UI displays a list of available calendars for user selection.
* **US-3.3: Find classroom location from next Event**
    * **Story**: **As a student**, I want the app to **identify the classroom** from my next event automatically.
    * **Acceptance Criteria**: Correctly parses building and room information from event details.
* **US-3.4: Generate directions to my next class**
    * **Story**: **As a student**, I want **automated directions** based on current time, so I can navigate there without manual entry.
    * **Acceptance Criteria**: Automatically sets classroom as destination and generates route from current location.

---

## **EPIC #4: Directions to my next class (Open Data API)**
**Description:** Alternative implementation using the **Concordia Open Data API**.

* **US-4.1: Connect to Concordia Open Data API**
    * **Story**: **As a student**, I want to connect to the **Open Data API**, so the app can access my schedule data.
    * **Acceptance Criteria**: Successfully authenticates and parses API responses.
* **US-4.2: Find schedules and classrooms**
    * **Story**: **As a student**, I want the app to retrieve my **course schedules**, so it knows my classroom locations.
    * **Acceptance Criteria**: Room numbers and building data are correctly parsed and cached.
* **US-4.3: Generate directions (based on current time)**
    * **Story**: **As a student**, I want **automated directions** based on schedule data, so I can find my next class.
    * **Acceptance Criteria**: Sets classroom as destination and generates path from current location.

---

## **EPIC #5: Indoor directions**
**Description:** Critical and challenging functionality for **indoor navigation** and accessibility within buildings.



* **US-5.1: Locate rooms in Indoor maps**
    * **Story**: **As a student**, I want to locate rooms on **indoor floor maps**, so I can set them as navigation points.
    * **Acceptance Criteria**: Indoor maps for specific floors are available and searchable by room number.
* **US-5.2: Show shortest path directions**
    * **Story**: **As a student**, I want to see the **shortest path** indoors, so I can navigate buildings efficiently.
    * **Acceptance Criteria**: Algorithm calculates and displays the best indoor route while avoiding obstacles.
* **US-5.3: Show directions for students with disabilities**
    * **Story**: **As a student with disabilities**, I want **accessible routes**, so I can navigate using elevators and ramps.
    * **Acceptance Criteria**: Accessibility mode prioritizes elevators/ramps and explicitly avoids all stairs.
* **US-5.4: Highlight indoor points of interest**
    * **Story**: **As a student**, I want to see **washrooms, water fountains, and elevators** highlighted on the map.
    * **Acceptance Criteria**: Essential facilities are marked with intuitive, recognizable icons on floor plans.
* **US-5.5: Show directions between different floors**
    * **Story**: **As a student**, I want directions **between floors**, so I can navigate multi-floor buildings.
    * **Acceptance Criteria**: Path includes floor transitions with clear indicators on how to change levels.
* **US-5.6: Indoor cross-building/cross-campus directions**
    * **Story**: **As a student**, I want **complex routes** spanning buildings and campuses, combining indoor and outdoor segments.
    * **Acceptance Criteria**: Seamlessly transitions between indoor and outdoor segments for a comprehensive route.

---

## **EPIC #6: Outdoor Points of interest**
**Description:** Discovery and navigation to nearby amenities like restaurants and coffee shops.

* **US-6.1: Show nearest outdoor points of interest**
    * **Story**: **As a student**, I want to see **nearby amenities** by range or count, so I can discover local services.
    * **Acceptance Criteria**: Categorized POIs are displayed, sorted by distance, and filterable by type.
* **US-6.2: Show directions to a selected POI**
    * **Story**: **As a student**, I want directions to a **selected POI**, so I can navigate to a chosen amenity.
    * **Acceptance Criteria**: Generates and displays a route from current location to the selected destination.

---

## **Summary**
* **Total Epics**: 6
* **Total User Stories**: 26