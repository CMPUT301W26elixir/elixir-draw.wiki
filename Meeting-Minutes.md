## February 3, 2026
### Attendance
- [x] Jordan
- [x] Ilya
- [x] Ahyan
- [x] Fahad
- [x] Faiz
- [x] Priyanshu

### Discussion Summary
- Went through the project part 2 requirements
- Read the description as a group
- Look into the importance of features and difficulty of implementing
  - Implement most important features first
- Assigned roles for project part 2
  - Jordan, Ilya and Ahyan -> Storyboard
  - Priyanshu, Faiz -> Backlog
  - Fahad -> CRC Cards

### TODO
- Read the description as a group
---
## February 10, 2026
### Attendance
- [x] Jordan
- [x] Ilya
- [x] Ahyan
- [x] Fahad
- [x] Faiz
- [x] Priyanshu

### Discussion Summary
- Cleared up roles further
  - Storyboards -> Group/organize appropriately and keep clear
  - Risk levels can be done without the storyboard
  - Label project checkpoint risk level and acceptance criteria
- Do not add login / credentials / passwords to the app (App is based off of device ID)
- Only use details when trying to update / change information
- Backlogs must have all user stories

### TODO
- Finish Storyboards, backlogs and CRC Cards
---
## February 24, 2026
### Attendance
- [x] Jordan
- [x] Ilya
- [x] Ahyan
- [x] Fahad
- [x] Faiz
- [x] Priyanshu

### Discussion Summary
- Use Google Cloud to help with backend setup
- Set up CI and branch protection on main (require PR + passing checks)
- Do not push the api keys (maps)
  - use environmental vars
  - Store key in github secrets
  - Add secret scanning like gitleaks
- Keep project organized (model, database, UI folders)
- Build Database + Model layer first
  - Methods return objects
  - Convert data to objects and interact through them
- Add javadocs for most stuff will help (model, database, key activities)
- Write 10-15 UI tests for main features
- Create UML diagram (main classes + relationships important)
- Use proper git workflow (feature branches, PRs)

### TODO
- Enable branch protection and setup CI
- Setup github secrets stuff
- Start part 3

## March 3, 2026
### Attendance
- [x] Jordan
- [x] Ilya
- [x] Ahyan
- [x] Fahad
- [x] Faiz
- [x] Priyanshu

### Discussion Summary
- Use Google Cloud to support backend infrastructure
  - Image storage
  - Maps integration
  - Use free student credits
- Complete Organizer/Admin setup before full admin features
- Prioritize Model and Database layer setup first
  - Helps speed up development for everyone
  - Allows UI to build on stabe data structures
- Implement UI layer after model/database is functional
- UML diagram will be created towards the end
  - Focus on major classes and relationships
  - Will not be graded extremely strictly
- Project scope will likely include entrant and organizer roles
  - Joining events
  - Creating events
  - Creating user profiles
  - Lottery functionality
- Event management features may include
  - Event creation
  - Event participation
  - Organizer event management
  - Admin viewing notification logs
  - Admin ability to delete events
- Project deviverables include
  - Roughly half of the user stories
  - 10-15 UI tests for major functionality
  - Unit tests
  - Updates to part 2 deliverables
  - JavaDocs
  - UML diagram
  - Sprint planning documentation

### Sprint Planning
- Front-end Development
  - Jordan
  - Ahyan
  - Fahad
UI Screens for event creation, joining events, and user profiles
Integrate UI with backend models and database

- Database setup
  - Ilya
  - Jordan
Configure the database structure, create collections/tables for users, events, and lottery entries and implement data access methods

- Backend development
  - Faiz
  - Priyanshu
  - Ilya
Implement event logic, lottery system functionality, organizer and entrant roles and API interactions with database

- UML Diagram
  - All
Document major classes and relationships and finalize the diagram new the end of the sprint

### TODO
- Setup Google Cloud services
  - Image storage
  - Maps integration?
  - Attach billing card for credits...
- Build model and database layers
- Implement entrant and organizer functionality
- Implement the event-related features
- Do some Admin features
  - View noti logs
  - Delete events
- Develop UI after backend structure is ready
- 10-15 UI tests
- Unit tests
- Part 2 deliverables updated based on feedback
- Javadocs
- UML Diagram

## March 10, 2026
### Attendance
- [x] Jordan
- [x] Ilya
- [ ] Ahyan
- [x] Fahad
- [x] Faiz
- [x] Priyanshu

### Discussion Summary
- Testing expectations
  - Unit tests should ensure navigation flows correctly between pages
  - UI tests should cover main functionalities
    - Joining an event
    - Leaving an event
    - Basic event interactions
  - Tests do not need to be extremely detailed
  - Under normal/optimal use, the application should function as intended

- Navigation and UI behavior
  - Ensure the app can properly move between different screens/pages
  - Verify page transitions and correct activity loading

- Unit testing focus
  - Model classes
  - Controllers
  - ViewModel / model interactions

- Input validation
  - If inputs are simple strings and validated manually (e.g., calendar input)
  - Android provides built-in components (such as calendar pickers) that handle validation automatically

- UML expectations
  - UML does not need to be extremely detailed
  - Main requirement is that it should not be blatantly incorrect
  - Focus on representing the core classes and relationships correctly

- Development priority
  - Functionality first
  - Part 3 mainly focuses on producing a working application

### Sprint Planning
- UML Diagram
  - Fahad
  - Ahyan
  - Create and organize UML structure for the system

- Backend Development
  - Ilya
  - Priyanshu
  - Faiz
  - Continue backend implementation
  - Complete remaining entrant functionality (approximately half already implemented)
  - After entrant functionality is complete, shift focus to organizer functionality

- Admin Features
  - Implement admin functions
    - Viewing all events
    - Basic administrative controls
  - Features are relatively simple and build on existing event functionality

- Frontend Integration
  - Jordan
  - Connect backend logic with frontend UI
  - Implement XML layouts and integrate with controllers/models

- Development Scope
  - Complete 23 user stories during this phase

### TODO
- Implement unit tests for models and controllers
- Implement UI tests for major user actions
  - Joining events
  - Leaving events
  - Basic navigation
- Complete entrant functionality
- Begin organizer functionality implementation
- Implement basic admin features
  - View all events
- Connect frontend UI with backend logic
- Finalize UML diagram
- Ensure the app works correctly under normal use

## March 17, 2026
### Attendance
- [x] Jordan  
- [x] Ilya  
- [x] Ahyan  
- [x] Fahad  
- [x] Faiz  
- [x] Priyanshu  

### Discussion Summary
- UI / UX Improvements
  - Make buttons more visually clear when clickable
  - Change heart icon to red
  - Ensure login screen is not the first screen shown
  - Require users to sign up when joining an event

- Development Approach
  - Focus on finishing all user stories first
  - Add “wow factor” features after core functionality is complete

- Feedback & Code Quality
  - Address all feedback based on errors
  - Each member responsible for fixing issues in their own work

- Backend / Data Structure
  - Implement comments as a nested subcollection
  - Store top-level comments as root documents
  - Include replies as an array within each comment

### Sprint Planning
- Admin Features
  - Faiz
  - Implement admin functionality

- UI Tests / Profile Features
  - Ilya
  - Work on profile picture features
  - Implement UI tests

- QR Code / CSV / Storyboards
  - Jordan
  - Implement QR code functionality
  - Work on CSV export
  - Continue storyboard development (in progress)

- Backend Development
  - Priyanshu
  - Implement backend for new user stories

- UML + Frontend
  - Fahad
  - Finalize UML diagram
  - Continue frontend implementation

- UML / Documentation / Full Stack
  - Ahyan
  - Work on UML
  - Complete Javadocs
  - Assist with frontend and backend

### TODO
- Improve button clarity for clickable states  
- Update heart icon to red  
- Adjust login flow (not first screen)  
- Require signup before joining events  
- Complete all remaining user stories  
- Address all code feedback and errors  
- Implement nested comment structure  
- Finalize UML diagram  
- Continue frontend and backend implementation  
- Complete QR code and CSV features  
- Finish and refine storyboards

## March 24, 2026
### Attendance
- [x] Jordan  
- [x] Ilya  
- [x] Ahyan  
- [ ] Fahad  
- [x] Faiz  
- [x] Priyanshu  

### Discussion Summary
- Work on admin events UI  
- Work on profile UI  
- Update storyboards  
- Research auto-complete prediction with the thing jonathan sent

### Spring Planning
- Ahyan
  - Notifications / finishing up lottery features
- Faiz
  - Continue admin implementation
- Ilya
  - Profile pictures 😭
- Priyanshu
  - Comments
- Fahad
 - Search filters
- Jordan
  - CSV / Maps / UI improvements

### TODO
- Finish up a majority of the remaining backlogs
- Clean up any features that may have issues
- Update storyboards
- Add profile pictures

## March 31, 2026
### Attendance
- [x] Jordan  
- [ ] Ilya  
- [x] Ahyan  
- [x] Fahad  
- [x] Faiz  
- [x] Priyanshu  

### Discussion Summary
- Last run through of code to see if everythings going well
- Final questions about presentation, implementations, changes

### Spring Planning
- Ahyan
  - Finish up notifications and UML
- Fahad
  - Draw Replacement fixes and UML, Notis
- Faiz
  - Admin fixes
- Jordan
  - UI Tests, Unit Tests, UI updates, Storyboards
- Ilya
  - UML, UI tests, Unit Tests
- Priyanshu
  - Javadocs, UML, UI tests, Final organizer features

### TODO
- Complete the final backlogs
- Test app to ensure everything works
- Notification fixes
- Javadocs
- UI/UNIT tests
- Update Storyboards
- UML Updates
