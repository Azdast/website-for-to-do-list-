# ✅ Todo App

A clean, modern, and fully functional Todo application built with HTML, CSS, and vanilla JavaScript. Tasks are saved in your browser's `localStorage`, so they persist across page reloads.

![Todo App Screenshot](screenshot.png)  
*(Replace `screenshot.png` with your own image – see the **Adding an Image** section below)*

## 🚀 Features

- Add new tasks with a single click or by pressing `Enter`
- Mark tasks as completed using custom animated checkboxes
- Delete individual tasks with a trash button
- Persistent storage – your todos remain after closing the browser
- Fully responsive design (mobile friendly)
- Modern dark theme with neon green accent
- Accessible and clean UI

## 📚 What I Learned from This Project

Building this Todo app helped me understand and practice several core web development concepts:

- **DOM Manipulation** – Dynamically creating, updating, and deleting HTML elements with JavaScript.
- **Event Handling** – Responding to form submissions, clicks on delete buttons, and checkbox changes.
- **CSS Custom Properties (Variables)** – Using `:root` to define a consistent color scheme (`--background`, `--accent-color`, etc.).
- **Flexbox Layout** – Aligning items horizontally and vertically (e.g., the todo item row with checkbox, text, and delete button).
- **Responsive Design** – Writing a `@media` query to adjust font sizes and button layout on small screens.
- **Local Storage API** – Saving and loading the todo list as a JSON string so data persists between browser sessions.
- **Form Submission Prevention** – Using `preventDefault()` to avoid page reloads when adding a todo.
- **SVG Icons** – Embedding inline SVG for the checkmark and trash icons, and styling them with CSS.
- **CSS Transitions** – Adding smooth hover effects (e.g., delete button turning red, checkbox fill animation).
- **Custom Checkboxes** – Hiding the native checkbox and creating a styled one with pure CSS using the `:checked` pseudo-class and sibling selectors (`~`).
- **Array Methods** – Using `forEach()` to render todos, `filter()` to delete a specific item, and `push()` to add new ones.
- **String Methods** – Using `trim()` to prevent empty or whitespace-only todos.
- **Data Modeling** – Representing each todo as an object (`{ text, completed }`) and managing an array of these objects.

This project was a great hands-on way to strengthen my JavaScript fundamentals and see how HTML, CSS, and JS work together to create an interactive user interface.

## 📁 File Structure
