# 5. User Interface Design

## 5.1 Personas
To ensure the Campus Guide meets the diverse needs of the Concordia community, the following personas have been identified to represent our primary user groups:

# Personas

This section defines the personas representing potential users of the Campus Guide application and describes the tasks they will perform on the system. Each persona includes considerations for accessibility to ensure the software is usable by diverse users.

## Persona 1: Alex - First-Year Student

### Profile
- **Year:** First-year undergraduate student
- **Campus Knowledge:** Low (new to Concordia)
- **Technical Proficiency:** High

### Goals
- Navigate between classes efficiently
- Find buildings and rooms quickly
- Learn the campus layout

### Tasks on the System
1. View SGW and Loyola campus maps and switch between them
2. Identify current building location
3. View building information pop-ups
4. Get directions to next class (using calendar integration)
5. Follow outdoor directions between buildings
6. Use indoor directions to find specific classrooms
7. Navigate between different floors in buildings
8. Find nearest coffee shops and points of interest

### UI Considerations
- Simple, intuitive interface for new users
- Clear visual feedback on map interactions
- Prominent current location indicator

---

## Persona 2: Sam - Student with Visual Impairment

### Profile
- **Year:** Third-year undergraduate student
- **Campus Knowledge:** Moderate
- **Technical Proficiency:** High (uses screen readers regularly)
- **Accessibility Need:** Visual impairment (uses VoiceOver/TalkBack)

### Goals
- Navigate campus independently using assistive technology
- Get accurate directions with audio descriptions
- Find accessible facilities (elevators, accessible washrooms)

### Tasks on the System
1. Use screen reader to explore campus maps
2. Get audio directions for outdoor and indoor navigation
3. Receive indoor directions that prioritize accessible routes (elevators, ramps)
4. Access building information through screen reader
5. Connect calendar to get directions to next class
6. Navigate multi-floor buildings using accessible paths

### Accessibility Requirements
- Full screen reader support (VoiceOver/TalkBack)
- Audio descriptions of routes and landmarks
- Text-based alternatives to visual map elements
- Cannot rely on color alone (must use patterns, icons, text labels)
- Accessibility mode that prioritizes elevators over stairs

---

## Persona 3: Jordan - Student with Mobility Impairment

### Profile
- **Year:** Second-year undergraduate student
- **Campus Knowledge:** Moderate
- **Technical Proficiency:** Moderate
- **Accessibility Need:** Uses manual wheelchair

### Goals
- Find accessible routes that avoid stairs
- Locate elevators and accessible entrances
- Get accurate travel time estimates for wheelchair navigation
- Navigate between campuses using accessible transportation

### Tasks on the System
1. Get outdoor directions that prioritize accessible paths
2. Get indoor directions that avoid stairs and use elevators
3. Find elevator locations in buildings
4. Identify accessible building entrances
5. Navigate between SGW and Loyola using accessible routes
6. Use shuttle service information (accessible shuttle options)
7. Find accessible washrooms and facilities on indoor maps

### Accessibility Requirements
- Accessibility mode toggle that filters routes to avoid stairs
- Prominent display of elevators and accessible facilities on maps
- Accurate time estimates for wheelchair navigation
- Clear indication of accessible vs. non-accessible routes
- Accessible transportation options highlighted

---

## Persona 4: Maria - International Student (ESL)

### Profile
- **Year:** Second-year graduate student
- **Campus Knowledge:** Low (recently arrived)
- **Technical Proficiency:** Moderate
- **Language:** English as second language

### Goals
- Navigate campus confidently despite language barriers
- Understand building and room naming conventions
- Find essential services (food, washrooms)

### Tasks on the System
1. Use visual map interface to navigate (less reliance on text)
2. Get directions with clear visual indicators
3. Find buildings using visual recognition
4. View building information with simple language
5. Find points of interest using visual cues

### UI Considerations
- Icon-based navigation where possible
- Simple, clear language in all text
- Visual map markers and building shapes
- Minimal use of technical jargon

---

## Persona 5: Taylor - Color-Blind Student

### Profile
- **Year:** First-year undergraduate student
- **Campus Knowledge:** Low
- **Technical Proficiency:** High
- **Accessibility Need:** Deuteranopia (red-green color blindness)

### Goals
- Navigate campus using map interface
- Distinguish between different map elements
- Understand route directions clearly

### Tasks on the System
1. Distinguish between campus and city buildings on map
2. Identify different types of points of interest
3. Follow route directions on map
4. Understand map legend and markers
5. Identify different transportation modes

### Accessibility Requirements
- Cannot rely on color alone to convey information
- Needs patterns, shapes, icons, and text labels in addition to color
- Color-blind friendly color palette
- High contrast between different map elements

---

## Design Principles for Accessibility

### Universal Design
- Interface works for users with and without disabilities
- Features benefit all users (e.g., clear visual indicators help everyone)

### Multiple Input/Output Modalities
- Visual, auditory feedback
- Screen reader support
- Text-based alternatives to visual elements

### Flexible Interface
- High contrast mode option
- Accessibility mode toggle
- Multiple ways to access information

### Clear Communication
- Simple, jargon-free language
- Visual cues in addition to text
- Clear error messages

### Inclusive Navigation
- Accessible route options (elevators, ramps)
- Multiple transportation modes
- Clear indication of accessible facilities
- Accurate time estimates for different mobility needs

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


(make mockup and put here)
