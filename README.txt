# 🚀 HabitFlow — Personal Habit Tracker

\<p align="center">
&#x20; \<strong>Build Better Habits. Track Your Progress. Stay Consistent.\</strong>
\</p>

\<p align="center">
&#x20; A simple, responsive and interactive habit-tracking web application designed to help users build better routines and stay productive.
\</p>

\<p align="center">
&#x20; \<img src="assets/habitflow-preview\.png" width="100%" alt="HabitFlow Application Preview">
\</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge\&logo=html5\&logoColor=white)" alt="HTML5">
&#x20; \<img src="[https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge\&logo=css3\&logoColor=white)" alt="CSS3">
&#x20; \<img src="[https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge\&logo=javascript\&logoColor=black)" alt="JavaScript">
&#x20; \<img src="[https://img.shields.io/badge/LocalStorage-Browser_Storage-6A5ACD?style=for-the-badge](https://img.shields.io/badge/LocalStorage-Browser_Storage-6A5ACD?style=for-the-badge)" alt="LocalStorage">
\</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Status-Completed-success?style=flat-square](https://img.shields.io/badge/Status-Completed-success?style=flat-square)" alt="Project Status">
&#x20; \<img src="[https://img.shields.io/badge/Responsive-Yes-blue?style=flat-square](https://img.shields.io/badge/Responsive-Yes-blue?style=flat-square)" alt="Responsive">
&#x20; \<img src="[https://img.shields.io/badge/Backend-Not_Required-lightgrey?style=flat-square](https://img.shields.io/badge/Backend-Not_Required-lightgrey?style=flat-square)" alt="No Backend">
\</p>

---

## 📌 1. About the Project

**HabitFlow** is a personal habit-tracking web application that helps users organize their daily routines, monitor progress and develop consistency.

The application provides an interactive monthly habit grid, progress visualization, completion statistics and streak tracking in a clean and responsive dashboard.

It uses browser LocalStorage to save user data without requiring a backend server or external database.

### 🎯 Project Objectives

- Encourage consistency and productivity.
- Make daily habit tracking simple.
- Visualize progress through statistics and progress bars.
- Help users monitor monthly goals.
- Provide a simple interface for managing personal habits.

---

## ✨ 2. Key Features

| Feature                 | Description                                 |
| ----------------------- | ------------------------------------------- |
| 📅 Monthly Habit Grid   | Track habits across the month               |
| ➕ Add Habits            | Create new personal habits                  |
| ✏️ Edit Habits          | Update existing habits                      |
| 🗑️ Delete Habits       | Remove unwanted habits                      |
| ☑️ Daily Tracking       | Mark habits as completed                    |
| 🎯 Monthly Goals        | Set and monitor monthly targets             |
| 📊 Progress Bars        | Visualize completion progress               |
| 📈 Statistics Dashboard | View completion and goal statistics         |
| 🔥 Streak Tracking      | Monitor current and best streaks            |
| ◀️ Month Navigation     | Navigate between months                     |
| 🌙 Dark Mode            | Switch between light and dark themes        |
| 💾 LocalStorage         | Save data in the browser                    |
| 📱 Responsive UI        | Adapt to desktop, tablet and mobile screens |

---

## 🖥️ 3. Application Preview

\<p align="center">
&#x20; \<img src="assets/habitflow-preview\.png" width="100%" alt="HabitFlow Dashboard Screenshot">
\</p>

*The screenshot above shows the HabitFlow application interface.*

---

## 🛠️ 4. Technologies, Languages & Tools

### Programming Languages

| Language          | Usage                                           |
| ----------------- | ----------------------------------------------- |
| HTML5             | Structure and content of the application        |
| CSS3              | Styling, layout, themes and responsive design   |
| JavaScript (ES6+) | Application logic and interactive functionality |

### Web Technologies

| Technology               | Purpose                                 |
| ------------------------ | --------------------------------------- |
| DOM Manipulation         | Update application elements dynamically |
| CSS Flexbox & Grid       | Create dashboard layouts                |
| CSS Media Queries        | Support different screen sizes          |
| Browser LocalStorage API | Persist habit data locally              |

### Development Tools

| Tool               | Purpose                                    |
| ------------------ | ------------------------------------------ |
| Visual Studio Code | Code editing and development               |
| Git                | Version control                            |
| GitHub             | Source code hosting and project management |
| Web Browser        | Running and testing the application        |

*The tools listed above describe the development workflow; add or remove any item that you did not actually use.*

---

## 🏗️ 5. Project Architecture

HabitFlow follows a simple frontend architecture:

```text
             USER
               |
               v
       HTML User Interface
               |
               v
        CSS Presentation
               |
               v
      JavaScript Application
               |
               v
       LocalStorage API
               |
               v
       Saved Habit Data
```

### How It Works

1. HTML provides the application structure.
2. CSS controls the visual appearance and responsive layout.
3. JavaScript handles habit management and user interactions.
4. LocalStorage stores habit information in the browser.
5. The dashboard displays updated progress and statistics.

---

## 📂 6. Project Structure

```text
HabitFlow/
│
├── index.html              # Main application structure
├── style.css               # Styling and responsive design
├── script.js               # Application logic
│
├── assets/
│   └── habitflow-preview.png  # Application screenshot
│
└── README.md               # Project documentation
```

---

## ⚙️ 7. Installation & Setup

### Requirements

- Windows, macOS or Linux.
- A modern web browser.
- Visual Studio Code (recommended).
- Git (optional).

### Run the Project Locally

**Step 1 — Clone the Repository**

```bash
git clone YOUR_REPOSITORY_URL
```

**Step 2 — Navigate to the Project Folder**

```bash
cd HabitFlow
```

**Step 3 — Open the Project**

Open `index.html` in your web browser.

Alternatively, open the project in VS Code and use the Live Server extension if you prefer.

**No Node.js installation, backend server or database setup is required.**

---

## 💾 8. Data Storage

HabitFlow uses the browser's built-in **LocalStorage API**.

- Habit information is saved locally.
- Data remains available when the browser is reopened.
- No login or account is required.
- No external database is required.
- Data is specific to the browser and device.
- Clearing browser site data can delete saved information.

**Note:** Habit data is not automatically synchronized between devices.

---

## 📚 9. Skills Demonstrated

This project demonstrates practical experience in:

- Frontend Web Development
- HTML Structure and Semantic Elements
- CSS Styling and Responsive Design
- JavaScript Programming
- DOM Manipulation
- Event Handling
- Browser Storage Management
- User Interface Design
- Dashboard Development
- Problem Solving

---

## 🔮 10. Future Improvements

Possible enhancements for future versions:

- User authentication and personal accounts.
- Cloud-based data synchronization.
- Habit reminders and notifications.
- Weekly and yearly analytics.
- Export and backup functionality.
- Multiple dashboard themes.

---

## 🤝 11. Contributing

Contributions, suggestions and improvements are welcome!

1. Fork the repository.
2. Create a new branch.
3. Make your changes.
4. Commit your changes.
5. Submit a pull request.

---

## 👨‍💻 12. Developer

\<p align="center">   \<strong>Aman Kumar\</strong>\<br>   Computer Science Engineering Student | Web Developer \</p>

\<p align="center">   \<a href="[https://github.com/aman1kumarcs2025-code](https://github.com/aman1kumarcs2025-code)">GitHub\</a> •   \<a href="[https://www.linkedin.com/in/aman-kumar-87149a368](https://www.linkedin.com/in/aman-kumar-87149a368)">LinkedIn\</a> \</p>

---

\<p align="center">
&#x20; ⭐ If you find HabitFlow useful, consider giving this repository a star!
\</p>

\<p align="center">
&#x20; \<strong>Build Better Habits. One Day at a Time. 🚀\</strong>
\</p>
