# 4. Architecture

## 4.1 Overview of the Architecture
The **Debugging Demons** team has adopted a **Client-Server architectural style** for the Campus Guide application. 

* **Client**: A high-performance, cross-platform mobile application developed using **React Native** (JavaScript/TypeScript) to ensure compatibility with both iOS and Android devices.
* **Server**: A **Node.js** backend responsible for handling complex logic, such as the Concordia shuttle service timings and indoor point-of-interest (POI) data.

**Justification:**
This style facilitates a clean separation of concerns. The mobile client handles intensive UI rendering and user map interactions, while the Node.js server offloads data-heavy operations and manages third-party API orchestrations. This architecture is essential for delivering the "seamless navigation experience" required for multi-floor and multi-campus indoor mapping.

---

## 4.2 Domain Model
*(Information currently missing; leave blank for diagram upload)*

## 4.3 Component Diagram
*(Information currently missing; leave blank for diagram upload)*

## 4.4 ER Diagram
*(Information currently missing; applicable if the Node.js backend uses a database to persist POI or user schedule data)*

## 4.5 Class Diagram
*(Information currently missing; follow the principle of designing classes to depend on abstractions to reduce system coupling)*

---

## 4.6 Design Patterns
The following design patterns are implemented to ensure the system remains decoupled and extensible:

* **Component Pattern (Framework-specific)**: Utilized via React Native to create reusable UI elements for map overlays, campus toggles, and pop-up info boxes.
* **Strategy Pattern**: Applied to handle different routing algorithms, such as switching between the "Shortest Path" and "Accessibility-focused" (disability-friendly) routing.
* **Observer Pattern**: Used for managing asynchronous data streams from external sources like the Google Calendar API and Concordia Open Data API.

---

## 4.7 External Libraries
The selection of libraries is based on technical performance, cross-platform stability, and team familiarity.

| Functionality | Investigated Libraries | Selected Library | Justification |
| :--- | :--- | :--- | :--- |
| **Mobile Framework** | React Native, Flutter | **React Native** | High-performance, cross-platform support, and established team proficiency. |
| **Unit Testing** | Jest, Mocha | **Jest** | Industry standard for React Native; used to validate logic like shortest-path algorithms. |
| **UI Testing** | RNTL, Detox | **React Native Testing Library (RNTL)** | Efficient for verifying component rendering and response to user input. |
| **E2E Testing** | Appium, Maestro | **Maestro** | Lightweight, easy to set up, and uses YAML-based flows for automating user journeys. |
| **Navigation UX** | Google Maps, Concept3D, MazeMap | **Google Maps API** | Provides a standard reference for outdoor navigation patterns and interactions. |
| **Indoor Mapping** | IndoorAtlas, MazeMap | **MazeMap** | Directly relevant to multi-floor navigation and indoor POI search. |