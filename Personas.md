# Personas

This section defines the personas representing potential users of the Campus Guide application and describes the tasks they will perform on the system. Each persona includes considerations for accessibility and equity to ensure the software is usable by diverse users.

## Persona 1: Alex - First-Year Student

### Demographics
- **Age:** 18
- **Year:** First-year undergraduate student
- **Technical Proficiency:** High (grew up with smartphones)
- **Campus Knowledge:** Low (new to Concordia)
- **Primary Device:** iPhone (iOS)

### Goals and Motivations
- Navigate between classes efficiently without getting lost
- Find buildings and rooms quickly
- Learn the campus layout
- Arrive on time to classes

### Tasks on the System
1. **Explore Campus Maps**
   - View SGW and Loyola campus maps
   - Switch between campuses using toggle
   - Identify which building they're currently in
   - View building information pop-ups

2. **Get Directions to Classes**
   - Use "Directions to my next class" feature
   - Follow outdoor directions between buildings
   - Use indoor directions to find specific classrooms
   - Navigate between different floors

3. **Discover Points of Interest**
   - Find nearest coffee shops between classes
   - Locate washrooms and water fountains
   - Find study spaces

### Accessibility Considerations
- **Visual:** Needs clear, high-contrast map markers and text
- **Cognitive:** Benefits from simple, intuitive interface as a new user
- **Language:** Comfortable with English, but may benefit from clear visual cues

### UI Variations
- Larger touch targets for easier interaction
- Clear visual feedback when interacting with map elements
- Prominent "Current Location" indicator
- Step-by-step guidance for first-time users

---

## Persona 2: Sam - Student with Visual Impairment

### Demographics
- **Age:** 22
- **Year:** Third-year undergraduate student
- **Technical Proficiency:** High (uses screen readers regularly)
- **Campus Knowledge:** Moderate (familiar with main buildings)
- **Primary Device:** iPhone with VoiceOver enabled

### Goals and Motivations
- Navigate campus independently
- Access building and room information through assistive technology
- Get accurate directions that account for accessible routes
- Find accessible facilities (elevators, accessible washrooms)

### Tasks on the System
1. **Accessible Navigation**
   - Use screen reader to explore campus maps
   - Get audio directions for outdoor navigation
   - Receive indoor directions that prioritize accessible routes
   - Identify accessible entrances and elevators

2. **Building Information**
   - Access building information through screen reader
   - Find accessible facilities (washrooms, elevators)
   - Get information about building accessibility features

3. **Class Navigation**
   - Connect calendar to get directions to next class
   - Receive accessible route instructions
   - Navigate multi-floor buildings using accessible paths

### Accessibility Considerations
- **Visual Impairment:** Requires full screen reader support (VoiceOver/TalkBack)
- **Navigation:** Needs audio descriptions of routes and landmarks
- **Accessibility Routes:** Must prioritize elevators over stairs, accessible entrances
- **Color:** Cannot rely on color alone for information (must use patterns, text, icons)

### UI Variations
- Full VoiceOver/TalkBack compatibility
- High contrast mode option
- Audio route descriptions
- Text-based alternatives to visual map elements
- Clear labeling of all interactive elements
- Accessibility-focused route options (elevators, ramps, accessible entrances)

---

## Persona 3: Jordan - Student with Mobility Impairment (Wheelchair User)

### Demographics
- **Age:** 20
- **Year:** Second-year undergraduate student
- **Technical Proficiency:** Moderate
- **Campus Knowledge:** Moderate (knows some buildings)
- **Primary Device:** Android smartphone
- **Mobility:** Uses manual wheelchair

### Goals and Motivations
- Find accessible routes that avoid stairs
- Locate elevators and accessible entrances
- Get accurate travel time estimates for wheelchair navigation
- Find accessible washrooms and facilities
- Navigate between campuses using accessible transportation

### Tasks on the System
1. **Accessible Route Planning**
   - Get directions that avoid stairs
   - Find elevator locations in buildings
   - Identify accessible building entrances
   - Plan routes that account for wheelchair navigation time

2. **Campus Navigation**
   - Navigate between SGW and Loyola using accessible routes
   - Use shuttle service information (accessible shuttle options)
   - Find accessible outdoor points of interest
   - Get directions that prioritize smooth, accessible paths

3. **Indoor Navigation**
   - Navigate multi-floor buildings using elevators
   - Find accessible washrooms and facilities
   - Get indoor directions that avoid obstacles
   - Locate accessible study spaces

### Accessibility Considerations
- **Mobility:** Requires routes that avoid stairs, prioritize elevators
- **Time:** Wheelchair navigation may take longer - needs accurate time estimates
- **Physical Access:** Must identify accessible entrances, elevators, washrooms
- **Transportation:** Needs information about accessible shuttle service

### UI Variations
- Accessibility mode toggle that filters routes
- Prominent display of elevators and accessible facilities
- Accurate time estimates for wheelchair navigation
- Clear indication of accessible vs. non-accessible routes
- Accessible transportation options highlighted
- Visual indicators for accessible facilities on maps

---

## Persona 4: Maria - International Student (ESL)

### Demographics
- **Age:** 21
- **Year:** Second-year graduate student
- **Technical Proficiency:** Moderate
- **Campus Knowledge:** Low (recently arrived in Canada)
- **Primary Device:** Android smartphone
- **Language:** English as second language, comfortable but not fluent

### Goals and Motivations
- Navigate campus confidently despite language barriers
- Understand building and room naming conventions
- Find essential services (food, washrooms)
- Get clear, simple directions

### Tasks on the System
1. **Simple Navigation**
   - Use visual map interface (less reliance on text)
   - Get directions with clear visual indicators
   - Find buildings using visual recognition
   - Use icons and symbols to understand features

2. **Information Access**
   - View building information with simple language
   - Understand room numbering systems
   - Find services using visual cues
   - Get directions with minimal text complexity

### Accessibility Considerations
- **Language:** Benefits from visual interfaces over text-heavy content
- **Cultural:** May be unfamiliar with local naming conventions
- **Cognitive:** Needs simple, clear interface without jargon
- **Visual:** Relies heavily on visual cues and icons

### UI Variations
- Icon-based navigation where possible
- Simple, clear language in all text
- Visual map markers and building shapes
- Minimal use of technical jargon
- Clear visual feedback for all actions
- Support for visual learning styles

---

## Persona 5: Taylor - Color-Blind Student

### Demographics
- **Age:** 19
- **Year:** First-year undergraduate student
- **Technical Proficiency:** High
- **Campus Knowledge:** Low
- **Primary Device:** iPhone
- **Visual:** Deuteranopia (red-green color blindness)

### Goals and Motivations
- Navigate campus using map interface
- Distinguish between different map elements
- Understand route directions clearly
- Identify buildings and points of interest

### Tasks on the System
1. **Map Navigation**
   - Distinguish between campus and city buildings
   - Identify different types of points of interest
   - Follow route directions on map
   - Understand map legend and markers

2. **Information Access**
   - Read building information
   - Understand route instructions
   - Identify different transportation modes
   - Distinguish between different UI elements

### Accessibility Considerations
- **Color Vision:** Cannot rely on color alone to convey information
- **Visual:** Needs patterns, shapes, icons, and text labels in addition to color
- **Contrast:** Requires sufficient contrast between elements

### UI Variations
- Color-blind friendly color palette
- Use of patterns, shapes, and icons in addition to color
- Text labels on all color-coded elements
- High contrast between different map elements
- Alternative visual indicators (shapes, patterns, icons)
- Color-blind mode option that adjusts color scheme

---

## Equity and Accessibility Considerations

### Design Principles Applied Across All Personas

1. **Universal Design**
   - Interface works for users with and without disabilities
   - Features benefit all users (e.g., clear visual indicators help everyone)

2. **Multiple Input/Output Modalities**
   - Visual, auditory, and haptic feedback
   - Screen reader support
   - Voice commands (where feasible)

3. **Flexible Interface**
   - Customizable text sizes
   - High contrast mode
   - Accessibility mode toggle
   - Multiple ways to access information

4. **Clear Communication**
   - Simple, jargon-free language
   - Visual cues in addition to text
   - Clear error messages
   - Multiple ways to convey the same information

5. **Inclusive Navigation**
   - Accessible route options
   - Multiple transportation modes
   - Clear indication of accessible facilities
   - Accurate time estimates for different mobility needs

### Testing Considerations

Each persona should be considered during:
- **Usability Testing:** Recruit users matching these personas
- **Accessibility Testing:** Test with screen readers, high contrast modes, etc.
- **UI Design:** Ensure all personas can complete core tasks
- **Feature Development:** Validate that features work for all personas

### Future Personas to Consider

- **Deaf/Hard of Hearing Students:** May need visual notifications and captions
- **Students with Cognitive Disabilities:** May need simplified interfaces and clear instructions
- **Students with Temporary Injuries:** May need accessibility features temporarily
- **Elderly Users (Continuing Education):** May have different technical proficiency and visual needs
- **Students with Limited Data Plans:** May need offline functionality
