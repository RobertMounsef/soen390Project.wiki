# Architecture

## 4.1 Overview of the architecture

**Status:** To be completed

Describe the architectural style adopted for the Campus Guide application and justify the decision.

**Resources:**
- [Software Architecture Styles](https://en.wikipedia.org/wiki/Software_architecture#Architectural_styles_and_patterns)

---

## 4.2 Domain Model

**Status:** To be completed

Domain model diagram representing the core entities and their relationships in the Campus Guide application.

**Key entities to consider:**
- Campus (SGW, Loyola)
- Building
- Room
- User/Student
- Route/Directions
- Point of Interest (POI)
- Calendar Event
- Shuttle Service

---

## 4.3 Component Diagram

**Status:** To be completed

Component diagram showing the high-level architecture and how different components interact.

**Components to consider:**
- Map Display Component
- Navigation Service
- Calendar Integration Service
- Indoor Navigation Engine
- Location Service
- API Integration Layer

---

## 4.4 ER Diagram

**Status:** To be completed (if database is used)

Entity-Relationship diagram applicable only if the software uses a database to persist data.

**Note:** This section will be completed if we decide to use a database for storing user preferences, cached data, or other persistent information.

---

## 4.5 Class Diagram

**Status:** To be completed

Class diagram showing the object-oriented design of the application. The design should include abstraction wherever needed and classes should depend on abstractions to make the design easier to extend and reduce system coupling.

**Note:** Can be split into smaller sub-diagrams based on package/component structure.

---

## 4.6 Design Patterns

**Status:** To be completed

Documentation of design patterns implemented in the design, including:
- Gang of Four patterns
- Concurrency patterns
- Security patterns
- Framework-specific patterns (React Native patterns)

For each pattern, justify its use and explain what extension mechanisms it provides.

**Resources:**
- [Software Design Patterns](https://en.wikipedia.org/wiki/Software_design_pattern)
- [Security Patterns](https://en.wikipedia.org/wiki/Security_pattern)

---

## 4.7 External Libraries

This section provides an analysis of external libraries and frameworks that will be used in the Campus Guide application, including justification for their selection based on pros and cons.

### Map and Navigation Libraries

#### React Native Maps (react-native-maps)

**Purpose:** Core mapping functionality for displaying campus maps and outdoor navigation.

**Pros:**
- Native performance for both iOS and Android
- Well-maintained with active community support
- Extensive documentation and examples
- Supports custom markers, polygons, and overlays
- Built on native map SDKs (Google Maps for Android, Apple Maps for iOS)
- Good performance for rendering large map areas

**Cons:**
- Requires native module linking
- Platform-specific configuration needed
- Larger app bundle size
- Some advanced features require additional setup

**Justification:** Essential for displaying campus maps. React Native Maps is the industry standard for React Native mapping applications and provides the best balance of features, performance, and community support.

---

#### Google Maps JavaScript API / Google Maps SDK

**Purpose:** Outdoor navigation, route calculation, and directions between buildings.

**Pros:**
- Comprehensive routing algorithms
- Real-time traffic data
- Multiple transportation modes (walking, driving, transit)
- Well-documented API
- Reliable and accurate directions
- Supports directions between SGW and Loyola campuses

**Cons:**
- Requires API key and usage quotas
- Potential costs at scale
- Requires internet connection
- Rate limiting considerations

**Justification:** Google Maps provides the most reliable and feature-rich outdoor navigation solution. It's essential for cross-campus directions and supports all required transportation modes including public transit.

---

### Calendar Integration Libraries

#### Google Calendar API (googleapis)

**Purpose:** Connect to user's Google Calendar to retrieve class schedules and generate directions to next class.

**Pros:**
- Official Google API client library
- OAuth2 authentication support
- Access to multiple calendars
- Well-documented with examples
- Handles API rate limiting
- TypeScript support available

**Cons:**
- Requires OAuth2 setup and user authentication
- API quota limits
- Requires internet connection
- Privacy considerations (user data access)

**Justification:** This is the official and most reliable way to integrate with Google Calendar. It provides secure authentication and access to all calendar features needed for the "Directions to my next class" feature.

**Alternative Considered:** 
- **Concordia Open Data API** (see below) - Alternative approach that doesn't require user authentication but may have different data availability.

---

#### Concordia Open Data API

**Purpose:** Alternative approach to retrieve course schedules and classroom information without requiring user calendar access.

**Pros:**
- No user authentication required
- Official university data source
- Potentially more accurate classroom information
- No privacy concerns with user data
- Direct integration with university systems

**Cons:**
- May require student ID or authentication for personal schedules
- API availability and documentation may be limited
- May not include all course information
- Less flexible than calendar integration

**Justification:** This is the alternative implementation for Epic #4. It provides a different approach that may be more suitable if Google Calendar integration proves challenging or if users prefer not to connect their calendars. Both approaches should be researched for feasibility.

---

### Navigation and Routing Libraries

#### React Navigation

**Purpose:** Screen navigation and routing within the React Native application.

**Pros:**
- Industry standard for React Native navigation
- Excellent TypeScript support
- Stack, Tab, and Drawer navigators
- Deep linking support
- Active community and frequent updates
- Good performance

**Cons:**
- Learning curve for complex navigation patterns
- Some features require additional packages
- Configuration can be verbose

**Justification:** React Navigation is the de facto standard for React Native apps. It provides all necessary navigation patterns and is well-maintained.

---

### Indoor Mapping Solutions

#### Custom Indoor Mapping Solution

**Purpose:** Indoor navigation, shortest path algorithms, and multi-floor navigation.

**Approach:** We will likely need to build a custom solution or use a combination of:
- Floor plan images/vector graphics
- Graph-based pathfinding algorithms (Dijkstra's algorithm)
- Custom React Native components for rendering indoor maps

**Libraries to Consider:**

##### react-native-svg
**Purpose:** Render vector-based floor plans and indoor maps.

**Pros:**
- Lightweight and performant
- Supports complex shapes and paths
- Good for custom floor plan rendering
- Active maintenance

**Cons:**
- Requires manual floor plan data creation
- No built-in navigation features

**Justification:** Essential for rendering custom indoor floor plans. We'll need to create our own floor plan data and use SVG for rendering.

##### Graph algorithms (custom implementation or library like graph-data-structure)

**Purpose:** Calculate shortest paths for indoor navigation.

**Pros:**
- Full control over algorithm
- Can optimize for accessibility routes
- No external API dependencies
- Works offline

**Cons:**
- Requires significant development effort
- Need to create graph data for all buildings/floors
- Maintenance of graph data as buildings change

**Justification:** Indoor navigation is the most critical and challenging feature. We'll need custom pathfinding algorithms that can handle multi-floor navigation and accessibility considerations.

---

### Testing Libraries

#### Jest

**Purpose:** Unit and integration testing framework.

**Pros:**
- Built-in with React Native
- Excellent mocking capabilities
- Snapshot testing support
- Fast execution
- Good TypeScript support

**Cons:**
- Some React Native features require additional setup
- Mocking native modules can be complex

**Justification:** Jest is the standard testing framework for React Native and comes pre-configured. It's perfect for testing business logic, algorithms, and component behavior.

---

#### React Native Testing Library (RNTL)

**Purpose:** Component and UI testing.

**Pros:**
- Encourages testing from user perspective
- Simple and intuitive API
- Good documentation
- Works well with Jest
- Accessibility testing support

**Cons:**
- Less suitable for testing implementation details
- Some edge cases may require additional setup

**Justification:** RNTL promotes best practices by testing components as users interact with them. It's essential for validating UI components like pop-ups, campus switching, and map overlays.

---

#### Maestro

**Purpose:** End-to-end (E2E) testing automation.

**Pros:**
- Lightweight and easy to set up
- YAML-based test definitions (easy to write)
- Fast test execution
- Good for complete user journeys
- Cross-platform testing support

**Cons:**
- Newer tool (less community resources)
- May have limitations with complex interactions
- Requires physical devices or emulators

**Justification:** Maestro is chosen for its simplicity and YAML-based approach, making it easier for the team to write and maintain E2E tests. It's well-suited for testing complete user flows like selecting destinations, generating directions, and indoor navigation.

---

### Backend Libraries

#### Node.js / Express (if backend API needed)

**Purpose:** Backend server for shuttle service timings and indoor POI data management.

**Pros:**
- JavaScript/TypeScript consistency with frontend
- Large ecosystem of packages
- Good performance for I/O operations
- Easy to deploy
- Team familiarity

**Cons:**
- Additional infrastructure to maintain
- May not be needed if using client-side only approach

**Justification:** If we need a backend for managing shuttle schedules or indoor POI data, Node.js provides consistency with our React Native stack and leverages team expertise.

---

### Code Coverage and CI/CD

#### CodeCov

**Purpose:** Test code coverage reporting and tracking.

**Pros:**
- Free for open source projects
- GitHub integration
- Historical coverage tracking
- Good visualization
- Supports multiple languages

**Cons:**
- Requires setup in CI pipeline
- May need configuration for React Native

**Justification:** CodeCov is the standard tool for tracking test coverage. It integrates well with GitHub Actions and provides the visibility needed to maintain high code coverage (target: 80%+).

---

### Summary

The selected libraries provide:
- **Cross-platform compatibility** (React Native ecosystem)
- **Proven reliability** (industry-standard tools)
- **Team familiarity** (JavaScript/TypeScript stack)
- **Comprehensive feature support** (maps, navigation, testing)
- **Active maintenance** (well-supported libraries)

The most challenging aspect will be the **indoor navigation solution**, which will require custom development using graph algorithms and custom rendering components, as there is no off-the-shelf solution that fully meets our requirements for multi-floor, accessibility-aware indoor navigation.
