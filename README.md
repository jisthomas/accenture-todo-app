# 📝 Accenture Todo App

A modern, responsive todo application built with vanilla JavaScript, featuring a striking black and yellow Accenture-inspired theme.

## Features

✅ **Task Management**
- Add new tasks easily
- Mark tasks as complete/incomplete
- Delete tasks
- Clear all completed tasks at once

✅ **Filtering**
- View all tasks
- Show only active tasks
- Show only completed tasks

✅ **Data Persistence**
- All tasks are saved to browser's local storage
- Tasks persist across browser sessions

✅ **Responsive Design**
- Works seamlessly on desktop, tablet, and mobile devices
- Beautiful animations and transitions
- Smooth user experience

## Design

- **Color Scheme**: Black background with gold/yellow (#ffd700) accents
- **Font**: Segoe UI, Tahoma, Geneva
- **Animations**: Smooth slide-in effects and hover transitions
- **Accessibility**: High contrast for readability

## How to Use

1. **Open** `index.html` in your web browser
2. **Add a Task**: Type your task in the input field and click "Add Task" (or press Enter)
3. **Mark Complete**: Click the checkbox next to a task to mark it as done
4. **Delete Task**: Click the "Delete" button to remove a task
5. **Filter Tasks**: Use the filter buttons to view All, Active, or Completed tasks
6. **Clear Completed**: Click "Clear Completed" to remove all finished tasks

## Files

- `index.html` - Main HTML structure
- `styles.css` - Complete styling with black and yellow theme
- `script.js` - JavaScript application logic using a TodoApp class

## Local Storage

Tasks are automatically saved to your browser's local storage with the key `accenture_todos`. This means:
- Your tasks will be saved even if you close the browser
- Tasks are stored locally on your device
- No server or internet connection required to use the app

## Browser Support

Works on all modern browsers that support:
- ES6 JavaScript
- Local Storage
- CSS Flexbox
- CSS Grid

## Installation

Simply clone or download this repository and open `index.html` in your browser. No dependencies or installation required!

```bash
git clone https://github.com/jisthomas/accenture-todo-app.git
cd accenture-todo-app
# Open index.html in your browser
```

## License

Free to use for personal and commercial projects.

---

**Created with ❤️ using Vanilla JavaScript**