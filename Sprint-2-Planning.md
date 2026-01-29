# Sprint 2 Planning

## Sprint Overview

**Sprint:** Sprint 2  
**Duration:** January 26 – February 8  
**Release:** Release 1  

**Sprint Goal:**  
The goal of Sprint 2 is to implement the foundational campus map exploration features, allowing users to view both SGW and Loyola campuses, distinguish campus buildings visually, switch between campuses, and access building-specific information.

---

## Inputs to Sprint Planning

Sprint 2 planning was conducted based on the following inputs:

- Completion of Sprint 1 project setup (repository, CI pipeline, project structure)
- Core Campus Guide requirements related to campus map exploration
- Team capacity and technical complexity of map rendering and geospatial data
- Dependency on Google Maps API configuration and availability of campus data

---

## Selected User Stories for Sprint 2

The following user stories were selected and committed for Sprint 2:

| User Story ID | Title | Story Points | Rationale |
|--------------|------|--------------|-----------|
| US-1.1 | Support both SGW and Loyola campus maps | 3 | Required to enable multi-campus map exploration |
| US-1.2 | Make shapes for the campus buildings | 3 | Allows campus buildings to be visually distinguished from surrounding structures |
| US-1.3 | Switch between campuses (toggle button) | 2 | Improves usability by allowing quick campus switching |
| US-1.4 | Show the building I am currently located in | 3 | Core feature enabling location-aware map interaction |
| US-1.5 | Show additional information for each building (pop-up) | 3 | Provides contextual building information to users |

**Total Planned Story Points:** 14

---

## Technical Breakdown (Sub-Issues)

User stories were decomposed into technical sub-issues to facilitate implementation and parallel work. Examples include:

**US-1.2 – Make shapes for the campus buildings**
- Research and define building coordinates
- GeoJSON data acquisition
- Custom polygon rendering on the map
- Data binding between map elements and building metadata
- Performance optimization for map rendering

**US-1.4 – Show current building**
- Geolocation integration
- Spatial query logic
- State change integration
- UI feedback for detected building

---

## Dependencies and Risks

### Dependencies
- Google Maps API setup and configuration (US-0.1)
- Availability and accuracy of SGW and Loyola campus geospatial data

### Risks and Mitigations
- **Risk:** Complexity or incompleteness of GeoJSON data  
  **Mitigation:** Start with a limited subset of buildings and iterate incrementally
- **Risk:** Inaccurate geolocation, especially indoors  
  **Mitigation:** Limit detection to approximate building-level positioning

---

## Sprint Commitment

The team commits to completing all selected user stories within Sprint 2, subject to the identified dependencies and risks. Any changes to scope will be discussed with the Product Owner and documented accordingly.

---

## Definition of Done

A user story is considered **DONE** when all of the following conditions are met:

- Functionality is implemented and merged via a Pull Request
- Code has been reviewed by at least one team member
- All CI checks and unit tests pass successfully
- Acceptance criteria are met and validated by the Product Owner

---
