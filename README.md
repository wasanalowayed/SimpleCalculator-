# Simple Calculator

## Table of Contents

- [Introduction](#introduction)
- [Application Idea](#application-idea)
- [Features](#features)
- [Technologies Used](#technologies-used)
- [Advanced Web Concepts](#advanced-web-concepts)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
- [Project Structure](#project-structure)
- [Contributors](#contributors)

## Introduction

A simple web calculator that performs basic arithmetic: addition, subtraction, multiplication, and division. It is built with HTML, CSS, and vanilla JavaScript.

## Application Idea

A calculator is a classic way to practice working with events, the DOM, and layout. The aim of this application is to provide a clean, easy-to-use calculator with large buttons and a clear display.

## Features

- Addition, subtraction, multiplication, and division
- Decimal number support
- Clear (C) button to reset the display
- Read-only display that accepts input only from the on-screen buttons
- "Error" message shown for invalid expressions
- Grid-based button layout with hover and active (pressed) effects
- Operator buttons highlighted in a different color

## Technologies Used

- **HTML5**: Page structure, display input, and calculator buttons.
- **CSS3**: Styling, CSS Grid layout, and hover/active states.
- **JavaScript (ES6)**: Button handling, expression evaluation, and error handling.

## Advanced Web Concepts

1. **CSS Grid layout**
   The keypad uses `display: grid` with `grid-template-columns: repeat(4, 1fr)` to arrange the buttons in four equal columns with consistent spacing.

2. **Inline event handling and DOM updates**
   Each button calls a JavaScript function (`appendToDisplay`, `calculate`, or `clearDisplay`) through its `onclick` attribute. The functions read and update the display's `value` property.

3. **Error handling with `try / catch`**
   The expression is evaluated inside a `try` block. If it is invalid (for example, two operators in a row), the `catch` block shows "Error" instead of breaking the app.

4. **Interactive button states**
   The `:hover` and `:active` pseudo-classes give visual feedback when the user hovers over or presses a button, with a separate color scheme for operator buttons.

## Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Edge, or Safari)
- Optional: Git, to clone the repository

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/yourusername/simple-calculator.git
   ```

2. Navigate to the project folder:

   ```bash
   cd simple-calculator
   ```

3. Open `index.html` in your browser (double-click it, or use an extension like VS Code Live Server).

## Project Structure

```
simple-calculator/
├── index.html
├── style.css
└── script.js
```

## Contributors

- [Wasan Bin Owayed](https://github.com/wasanalowayed)
