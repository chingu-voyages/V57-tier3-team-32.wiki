# Team Workflow

### 1. Discovery & Definition
**Product Owner leads**
- Writes user story
- Defines acceptance criteria
- Prioritizes in backlog

**Team Collaboration: Story Refinement discussions in Standup channel / refinement calls**

### 2. Design Phase
**Designer leads**
- Researches user needs
- Creates mockups

**Team Collaboration: Story Refinement discussions in Standup channel / refinement calls**
- PO validates mockup against requirements
- Dev checks technical feasibility 

### 3. Development Phase (Elaborate here on dev workflows)
**Developer leads**
- Breaks story into technical tasks
- Writes code and tests
- Deploys to staging environment

**Team Collaboration: Sprint Planning & Daily Standups**

### 4. Testing & Validation (Elaborate here on dev workflows)
**All roles participate**
- Dev conducts code review and integration testing
- Designer verifies design implementation
- PO reviews against acceptance critera

**Team Collaboration: Async discussion during Sprint**

### 5. Release & Monitor
**All roles participate**
- PO reviews demo
- Designer gathers user feedback
- Dev monitors performance
- Deploy to production

**Team Collaboration: Sprint Review**


---


# Team agreements and standards

This is a shared set of agreements and definitions to guide how we work together as a team, ensure quality, and maintain consistency.

## Working agreement

### Culture/Values

- We self-assign tasks to promote autonomy
- We share work early and often even when it’s unfinished, to stay transparent
- We solve problems together without assigning blame, to foster growth
- We celebrate wins, big or small
- We revisit and improve this agreement as needed

### Communication

- Check and use discord daily to stay up to date
- Aim to respond to team pings within a working day
- Share your availabilities at the start of each sprint
- Use `/standup` whenever starting *any type* of work
- Proactively ask for help when stuck, and offer help when available

### Collaboration

- Stick to one task at a time
- Prioritize reviewing PRs over progressing on assigned tasks, unblocking the team comes first
- No unplanned work should be added mid-sprint unless the team agrees
- Use PRs and pairing sessions as opportunities to learn and share knowledge

## Definition of done

- [coding standards](https://github.com/chingu-voyages/V57-tier3-team-32/wiki/Team-agreements-&-standards#coding-standards) are respected
- tests are passing
- deployment is successful
- code is peer reviewed
- documentation is updated
- result is demoed to and validated by the PO

## Coding standards

- docs are updated to reflect changes
- code is linted and formatted
- all tests are passing
- UI is responsive
- errors are properly handled
- input validation is implemented
- variable names are descriptive
- accessibility basics are followed:
  - semantic html is used
  - keyboard navigation makes sense
  - `alt` attribute is present when applicable
  - forms are accessible
    - `label`s are properly used
    - grouped inputs use `fieldset` and `legend`
    - form submission provides user feedback
