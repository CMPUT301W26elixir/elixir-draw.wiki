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

