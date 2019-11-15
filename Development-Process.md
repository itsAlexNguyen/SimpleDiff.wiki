# Development Process
## Version Control
Team members are expected to use the git repo hosted at `https://github.com/itsAlexNguyen/SimpleDiff`
They will submit their code in the form of pull requests from feature branches to the master branch.
Each pull request must be approved by at least one other team member before being merged into master.

Documents will be hosted either on Google Docs or Overleaf, depending on the level of formatting required.

## Process Workflow
Action items will be stored on the `Capstone Board` Project on the Github repo.
`Capstone Board` should contain all known items that are required to be implemented for the project.
This may change over time as more details are worked out, issues discovered, requirements updated, etc.
`Capstone Board` has 4 stages for each item to move through: `Backlog`, `In Progress`, `Testing`, and `Done`.
Each item should move through the 4 stages as it is implemented.
Sufficiently old completed items can be deleted.
Complicated items may be promoted to Github Issues to facilitate extra discussion and documentation.
If necessary, we will use tags to categorize Issues, and distinguish missing features from bugs.

Bugs will be stored as Github Issues.

## Documentation
Important project information not captured in a course deliverable (such as build instructions) should be placed either in a Github wiki page or the project's `README.md`.

## Tooling
As mentioned above, Github, Google Docs, and Overleaf will be used for project storage.
Facebook Messenger will be used for team communication, and team audio-calls will be done through Messenger when required.
Team members are free to use any editor they want to, but the code style is the default IntelliJ style.
We will ensure that the project builds and runs on both Windows and Mac OSX.

## Testing
As soon as possible, automated tests will be set up to verify that changes have not broken the project.
We will then set up an automated test pipeline to run whenever a pull request is opened or merged and prevent breaking changes from reaching the master branch.