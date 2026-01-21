# 5. User Interface Design

## 5.1 Personas
[cite_start]To ensure the Campus Guide meets the diverse needs of the Concordia community, the following personas have been identified to represent our primary user groups[cite: 96, 107]:

* [cite_start]**Jessica (Junior Student)**: A first-year student unfamiliar with the large, multi-campus layout[cite: 107].
    * [cite_start]**Tasks**: Needs to find classroom locations from upcoming calendar events and requires step-by-step directions to stay on schedule[cite: 854, 856].
* [cite_start]**Ashwin (Senior Student)**: An experienced student who frequently moves between SGW and Loyola for different labs and lectures[cite: 107].
    * [cite_start]**Tasks**: Uses the toggle button to switch campus views and relies on the Concordia Shuttle Service integration for efficient inter-campus travel[cite: 835, 850].
* [cite_start]**Jacob (Student with Disability)**: A student requiring accessible routes that avoid stairs and utilize elevators or ramps[cite: 107].
    * [cite_start]**Tasks**: Specifically filters for "accessible routing" when generating indoor directions between different floors[cite: 866, 869].
* [cite_start]**Katherine (Visitor)**: A guest attending a campus event or meeting[cite: 107].
    * [cite_start]**Tasks**: Searches for building names and explores outdoor points of interest like nearby coffee shops or restaurants[cite: 840, 871].

---

## 5.2 Equity
[cite_start]Our research focuses on making the software accessible to a broad spectrum of users, including those with physical, sensory, or cognitive impairments[cite: 98, 99, 100]:

* [cite_start]**Visual Accessibility**: Implementing high-contrast themes and color-blind friendly building shapes to ensure university buildings are easily distinguished from city structures[cite: 832, 100].
* [cite_start]**Mobility & Physical Disabilities**: Prioritizing indoor directions that highlight elevators and ramps over stairs for users with hand injuries or mobility limitations[cite: 867, 100].
* [cite_start]**Marginalized & Illiterate Users**: Using intuitive iconography for points of interest (e.g., standard symbols for washrooms and water fountains) to reduce reliance on complex text[cite: 867, 100].
* [cite_start]**Cognitive Ease**: Designing a "seamless navigation experience" that minimizes context switching between indoor and outdoor views[cite: 878].

---

## 5.3 Mockups
[cite_start]The UI design follows a requirement-first approach, with a dedicated mockup for every user story planned for the current sprint[cite: 101, 102].



### Mockup Guidelines
* [cite_start]**Annotations**: All buttons (e.g., campus toggle, floor selector), inputs, and outputs are clearly labeled to explain their specific functionality[cite: 103, 115].
* [cite_start]**Persona Variations**: Mockups include variations for different personas, such as the "Accessible Route" view for Jacob or the "Upcoming Class" view for Jessica[cite: 103].
* [cite_start]**Iterative Design**: We maintain a list of UI updates based on direct feedback from the Product Owner to ensure alignment with user expectations[cite: 103].
* [cite_start]**Example Integration**: Following the "GuideMe" sample, our mockups—such as the **Indoors Hall View**—allow users to zoom into buildings to automatically trigger an indoor floor plan with floor selectors and blue-dot tracking[cite: 104, 105, 122, 126].

| Mockup ID | Related User Story | Status |
| :--- | :--- | :--- |
| **M-1.1** | US-1.1 (Multi-Campus Support) | Initial Design |
| **M-1.3** | US-1.3 (Campus Toggle) | Updated based on PO Feedback |
| **M-4.1** | US-4.1 (Indoor Room Search) | In Progress |