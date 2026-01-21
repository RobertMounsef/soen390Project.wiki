# 5. User Interface Design

## 5.1 Personas
To ensure the Campus Guide meets the diverse needs of the Concordia community, the following personas have been identified to represent our primary user groups:

* **Jessica (Junior Student)**: A first-year student unfamiliar with the large, multi-campus layout.
    * **Tasks**: Needs to find classroom locations from upcoming calendar events and requires step-by-step directions to stay on schedule.
* **Ashwin (Senior Student)**: An experienced student who frequently moves between SGW and Loyola for different labs and lectures.
    * **Tasks**: Uses the toggle button to switch campus views and relies on the Concordia Shuttle Service integration for efficient inter-campus travel.
* **Jacob (Student with Disability)**: A student requiring accessible routes that avoid stairs and utilize elevators or ramps.
    * **Tasks**: Specifically filters for "accessible routing" when generating indoor directions between different floors.
* **Katherine (Visitor)**: A guest attending a campus event or meeting.
    * **Tasks**: Searches for building names and explores outdoor points of interest like nearby coffee shops or restaurants.

---

## 5.2 Equity
Our research focuses on making the software accessible to a broad spectrum of users, including those with physical, sensory, or cognitive impairments:

* **Visual Accessibility**: Implementing high-contrast themes and color-blind friendly building shapes to ensure university buildings are easily distinguished from city structures.
* **Mobility & Physical Disabilities**: Prioritizing indoor directions that highlight elevators and ramps over stairs for users with hand injuries or mobility limitations.
* **Marginalized & Illiterate Users**: Using intuitive iconography for points of interest (e.g., standard symbols for washrooms and water fountains) to reduce reliance on complex text.
* **Cognitive Ease**: Designing a "seamless navigation experience" that minimizes context switching between indoor and outdoor views.

---

## 5.3 Mockups
The UI design follows a requirement-first approach, with a dedicated mockup for every user story planned for the current sprint. 



### Mockup Guidelines
* **Annotations**: All buttons (e.g., campus toggle, floor selector), inputs, and outputs are clearly labeled to explain their specific functionality.
* **Persona Variations**: Mockups include variations for different personas, such as the "Accessible Route" view for Jacob or the "Upcoming Class" view for Jessica.
* **Iterative Design**: We maintain a list of UI updates based on direct feedback from the Product Owner to ensure alignment with user expectations.
* **Example Integration**: Following the "GuideMe" sample, our mockups—such as the **Indoors Hall View**—allow users to zoom into buildings to automatically trigger an indoor floor plan with floor selectors and blue-dot tracking.

| Mockup ID | Related User Story | Status |
| :--- | :--- | :--- |
| **M-1.1** | US-1.1 (Multi-Campus Support) | Initial Design |
| **M-1.3** | US-1.3 (Campus Toggle) | Updated based on PO Feedback |
| **M-4.1** | US-4.1 (Indoor Room Search) | In Progress |