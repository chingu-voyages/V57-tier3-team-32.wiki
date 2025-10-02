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

## Team Workflow

This workflow is meant to help us collaborate without stepping on each other’s toes, reduce bugs and rework, and ensure that everyone contributes in a way that doesn't slow down the team down.

### Story Development

- Product owner builds a business case and develops user stories and acceptance critera through refinement sessions with UI/UX designer and developers.
- Designer develops initial concepts and explores different solutions, shares a final hi-fi mockup for developmenent handoff
- Developers reviews draft stories, discuss feasibility through research work and define solution(s)

### Weekly Sprint Planning

- PO prepares user stories from a product perspective before planning.
- Tasks
  - Stories should be broken into dev tasks ahead of time through backlog refinement sessions.
  - Tasks must have clear deliverables and acceptance criteria.
  - Tasks should have corresponding design assets before they can be picked.
  - During the meeting, we estimate tasks as we pick them from the backlog.

### Branching & Ticket Assignment

- All work must be tracked via a ticket on the [board](https://github.com/orgs/chingu-voyages/projects/345/views/1).
- Before starting a task, assign yourself and move it to "In Progress".
- Branches must follow this format:
   feat/ fix/ or chore/ + ticket ID + "_" + optional title → e.g. `feat/E1_US1_T1_frontend-pagination`    
- Only start a task if it has clear acceptance criteria. If not, flag it.

### Development & PR creation

- Write small, focused commits tied to the task.
- Regularly **rebase** your feature branch on `dev` to stay up to date → **Do not merge** `dev` into your branch.
- Ensure the task is code-complete, tested locally, and passes linting/tests before opening a PR.
- PR title = ticket ID + short description (similar to branch name).
- PR description must include:
  - A closing keyword linking the PR to the task
  - A brief summary of what the PR does
  - Any useful context or external references
- Assign at least one reviewer.
- Only the PR owner may merge, after all reviews and checks pass.

### Code Review

- PRs cannot be merged unless CI passes.
- Reviewers give clear, constructive feedback based on code quality and our [Definition of Done](https://github.com/chingu-voyages/V57-tier3-team-32/wiki/Team-workflow,-agreements-&-standards#definition-of-done).
- Authors must address all comments before re-requesting review.
- Notify reviewers when ready for another look.

### Weekly Sprint Review & Retro

- Demo and discuss your task progress with the team
- If PO and team agree that task is functional and meets users needs, deploy dev branch to production.
- Share feedback on team workflow in retro. Implement discussed changes in the next sprint. 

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
