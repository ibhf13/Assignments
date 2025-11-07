## 📝 FE Assignment2: To-Do List App in the Dom

### 🎯 **Objective**

Create a simple interactive **To-Do List** web app using **HTML, CSS, and JavaScript**.

The goal is to practice DOM manipulation, event handling, and basic JavaScript logic.

---

### 📋 **Requirements**

1. **Add Tasks**
    - The page should have an input field and an **“Add”** button.
    - When the user types a task and clicks “Add,” the task appears in a list.
2. **Display Tasks**
    - Each new task should appear as a list item (`<li>`).
    - Each task should include:
        - The task text
        - A **“Delete”** button next to it
3. **Delete Tasks**
    - Clicking the **“Delete”** button next to a task should remove only that specific task from the list.
4. **Design**
    - Style it neatly using basic CSS.
    - Make sure the layout is easy to read and use.

---

### 💡 **Hints / Guidance**

- Use `document.createElement()` to build list items dynamically.
- Use `appendChild()` to add new tasks to the `<ul>`.
- Use `.remove()` to delete a specific task.
- Use `.classList.toggle()` to mark tasks as done.
- Validate input (don’t add empty tasks).

---

### **Bonus Challenges (Optional)**

- Save tasks in `localStorage` so they stay after refresh.
- Add an “Edit” button to modify a task.


### ❤️ Happy Coding!
