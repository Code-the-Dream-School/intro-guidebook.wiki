| Week | Topic | Learning Objectives | Key Resources |
|-------|-------|--------------------|-------------|
| 16 | Node, NPM, and Packages | Students will be able to provide an explanation of how Node and NPM work, how to install packages, and what the package.json file is and does. | Week 16 Slides |

# Overview

## Node.js

### What is Node.js?
- JavaScript runtime that allows running JavaScript outside the browser
- Enables using JavaScript for server-side development
- Provides additional functionality not found in browser-based JavaScript (e.g., file system access, network connections)

### Event-driven and Asynchronous
- Node.js is designed to handle tasks asynchronously
- Uses an event-driven architecture to handle multiple processes simultaneously
- Relies on callbacks to handle the completion of asynchronous tasks
- Allows for efficient and non-blocking execution of code

### A Word of Advice
- It's not recommended to use frontend frameworks (e.g., React) right away in this course
- Follow the course as written to learn the necessary topics before integrating Node.js with frontend frameworks

## npm (Node Package Manager)

### What is npm?
- World's largest software registry
- Contains over 800,000 code packages
- Used by open-source developers to share software
- Also used by organizations for private development

### Using npm
- Free to use
- Can download public software packages without registration or login
- Includes a Command Line Client (CLI) for downloading and installing packages

### Installing npm
- npm is installed with Node.js
- Download Node.js from the official website (https://nodejs.org)

## package.json
- All npm packages are defined in files called package.json
- Content must be written in JSON format
- Requires at least two fields: name and version

### Managing Dependencies
- npm can manage project dependencies
- Dependencies are defined in package.json
- Can install all project dependencies with a single command

### Sharing and Publishing Packages
- Sign in at https://www.npmjs.com to share your own software
- Publish any directory with a package.json file
- Check if npm is installed and logged in
- Navigate to your project directory and run `npm publish`

# Guidance for Mentors

Potential trouble spots for students: 
* Difficulty understanding the existing code structure and flow
* Identifying the specific locations in the code where bugs need to be fixed
* Using the browser developer tools effectively to debug JavaScript code
* Correctly implementing the logic for comparing the guessed number with the target number
* Handling edge cases, such as preventing invalid input or updating the message for singular/plural "guess(es)"
* Managing the state of the game, including disabling the input field and button when appropriate
* Properly resetting the game state when the "reset" button is clicked
* Forgetting to stage, commit, and push changes to the GitHub repository
* Accidentally making changes on the main branch instead of creating a new branch for debugging

# Assignment Rubric

## Open API Project Assignment Rubric

### Project Progress
- [ ] Started digging deeper into displaying content for one or both data points
- [ ] Began implementing basic styling
- [ ] Built the second fetch for the second data point or adjusted code to update the fetch based on navigation link clicks

## Debugging Assignment Rubric

### Setup and Organization
- [ ] Forked the provided GitHub repository
- [ ] Cloned the repository to the local machine
- [ ] Created a new branch named "debugging" for making changes
- [ ] Reviewed the code and added comments to understand the existing functionality

### Debugging Tasks
- [ ] No errors in the browser console
- [ ] "Reset" button and all "messages" are hidden at the start
- [ ] Able to type a number into the input field and submit the form
- [ ] Upon form submission, the following messages are displayed:
  - [ ] The number that was entered
  - [ ] The number of tries remaining (starts at 5 and decrements by 1)
  - [ ] A description of the guess (too low, too high, etc.)
- [ ] A "reset" button is displayed to restart the game
- [ ] If the guessed number is BELOW the target, the message says "too low"
- [ ] If the guessed number is ABOVE the target, the message says "too high"
- [ ] If the guessed number is the SAME as the target:
  - [ ] The input field and "Submit Guess" button are disabled
  - [ ] The message says "guessed correctly"
- [ ] If the guessed number is not the same AND all 5 tries have been used:
  - [ ] The input field and "Submit Guess" button are disabled
  - [ ] The message says "0 guesses remaining"
- [ ] Clicking the "reset" button returns the form to its initial state (not disabled)

### Git and GitHub
- [ ] Staged changes using `git add`
- [ ] Committed changes with a meaningful commit message using `git commit`
- [ ] Pushed changes to the GitHub repository using `git push`

### Stretch Goals (Optional)
- [ ] Prevented submitting a guessed number lower than 1
- [ ] Prevented submitting a guessed number higher than 99
- [ ] Displayed "guess" (singular) instead of "guesses" (plural) when only one guess is left