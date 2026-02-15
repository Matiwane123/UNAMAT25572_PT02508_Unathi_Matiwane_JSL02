# JSL02 Project Brief: Task Input and Status Validation System

## My Setup and Prerequisite

1.       I’ve already corrected my HTML and CSS foundation from the previous project to ensure consistency.
2.       I reviewed the user stories for this project so I know exactly what features I need to deliver.

## Project Overview

This project is a simple JavaScript-driven system that lets me enter two tasks with full details. It validates the input, enforces consistent formatting, and ensures only valid statuses are accepted. The goal is to make the interaction smooth, logical, and reliable.

## Technologies Used

• HTML – for structuring the page and linking the script.
• CSS – for styling and maintaining a consistent layout.
• JavaScript (ES6) – for logic, user interaction, and validation.

## Key Objectives

### Logic & User Interaction

- Ensure the JavaScript file is correctly linked to the HTML document.
- Prompt the user to enter details (title, description, status) for two separate tasks and store them in variables.
- Convert all status inputs to lowercase automatically for consistency.
- Validate the status input to allow only "todo", "doing", or "done" and repeatedly prompt the user until a valid status is entered.
- Display the title and status of completed tasks (status: "done") in the console.
- If no tasks are marked as "done", show a motivational message in the console: "No tasks completed, let's get to work!".

## Code Quality & Maintainability

- Use descriptive variable names to enhance readability and maintainability.
- Include clear comments explaining complex logic and functionality for easier understanding.

## Expected Outcome

By the end, I’ll have a working task entry system that:
• Collects accurate data.
• Validates user input.
• Outputs structured results in the console.
• Keeps the code clean and easy to extend later.

**Prompt Input Example**

- The program must prompt users for task 1 title, descrition and status inputs, it must do the same for task 2 information

  ![title prompt](./explainer-images/title%20prompt.png)

**Invalid status**

- If the user enters a status other than `todo`, `doing` or `done`, the program must alert the user of this and return to prompting them to enter a status.

  ![invalid status](./explainer-images/invalid%20status.png)

**Console log**

- When there is a completed task:

  ![invalid status](./explainer-images/completed%20task%20log.png)

- When there are no completed tasks:

  ![invalid status](./explainer-images/no%20completed%20tasks%20log.png)
