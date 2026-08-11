# CommUnity — Modern Community Platform

CommUnity is a complete, professional, and fully responsive **Community Webpage / Community Chat Interface** frontend application. Built using modern design standards and vanilla technologies, it features rich visual elements, micro-interactions, dark mode capabilities, and LocalStorage client-persistence. It is ideal for portfolio showcases, student assignments, and frontend resume highlights.

[![HTML5 Badge](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3 Badge](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![Bootstrap 5 Badge](https://img.shields.io/badge/Bootstrap_5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)](https://getbootstrap.com/)
[![JavaScript Badge](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![LocalStorage Badge](https://img.shields.io/badge/LocalStorage-Persisted-blue?style=for-the-badge)](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage)

---

## 🌟 Features

- **Responsive Grid Layout:** Standard 3-column layout (Sidebar, Community List, and Chat Window) on desktop, transitioning gracefully to a single-column layout with back buttons and overlay navigation menus on mobile screens.
- **Dynamic Theming:** Seamless support for Light and Dark Modes, persistent across sessions using browser LocalStorage.
- **Interactive Chat Interface:** Send and receive message simulation in real-time. Includes standard reaction buttons, quick emoji picker, and custom scroll locks.
- **Community Management:** Select, join, or leave communities with responsive state updates (e.g. member count, toggle join/leave buttons). Add custom communities using a Modal interface.
- **Comprehensive Directories:** Directory search functionality filters both communities list and member panels instantly.
- **User Profile Management:** View profiles, edit user details (name, username, bio, email), and watch joined tags adjust based on community operations.
- **Notifications Hub:** Dynamic list of notifications showing read/unread indicators, toast message indicators, and notification center offcanvas panels.
- **Zero Server Dependencies:** Operates completely on the frontend. Can be run locally by simply opening the entry HTML file.

---

## 📂 Project Structure

```text
community-webpage/
│
├── index.html          # Main HTML structure containing containers, modals, and offcanvas items
│
├── css/
│   └── style.css       # Core design tokens, layout variables, animations, and custom overrides
│
├── js/
│   └── script.js       # Core logic, dummy datasets, search queries, and LocalStorage drivers
│
└── README.md           # Professional project documentation
```

### File Details:
- **`index.html`:** Uses Bootstrap 5 CDN grid structures and handles page elements semantically (`<aside>`, `<main>`, `<nav>`). Provides accessibility headers, unique identification attributes, and loads modal dialog panels asynchronously.
- **`css/style.css`:** Implements CSS Variables for colors, transitions, and theme states. Provides mobile breakpoints, hover effects, letter-initial avatar circles, custom scrollbar tracks, and dark mode overrides.
- **`js/script.js`:** Powers the single-page application. Handles event listeners, searches, DOM renders, and triggers LocalStorage saves on text entries, joining decisions, profile changes, and read ticks.

---

## 🚀 How to Run

1. Clone or download this project workspace repository folder.
2. Navigate into the root directory.
3. Open `index.html` in any web browser of choice:
   - Double-click `index.html` on your desktop/finder.
   - Or run a local dev server (e.g., Live Server extension in VS Code) for live updates.
4. No node installation, databases, or configuration packages are needed!

---

## 📸 Interface Preview Placeholders

Below are placeholder layouts demonstrating visual representation states:

#### 🖥️ Desktop Dashboard (Light Theme)
```text
 -------------------------------------------------------------------------------------
 | Logo         |   Communities [Search]      |   Web Developers (1,245 mems • 124 online)
 |              |   + Create Community        |   ------------------------------------
 | Home         |   ------------------------- |   [Sathish] Hey everyone! CSS Grid!
 | Communities  |   [💻 Web Developers]       |   [You] It is a game changer!
 | Messages     |   [☕ Java Programming]      |   ------------------------------------
 | Notifications|   [🎨 UI/UX Designers]      |   [Emoji] [File] [Type a message...] >
 -------------------------------------------------------------------------------------
```

#### 📱 Mobile Navigation (Collapsible Sidebar Overlay)
```text
 =====================================
 |  🍔  |  CommUnity      |  🌙 / ☀️  |   <-- Mobile fixed top header
 =====================================
 | [💻 Web Developers]               |
 | [☕ Java Programming]              |   <-- Active main panel (Communities list)
 | [🎨 UI/UX Designers]               |
 =====================================
```

---

## 🧠 Behind the Code & Developer Concept

### Technical Implementation

1. **How HTML and Bootstrap Communicate:** Bootstrap provides the layout structure using grid classes (e.g., `row`, `d-flex`, `dropdown`, `modal`), utility helper selectors, and offcanvas templates. The custom markup references these classes to form components while attaching specific structural IDs.
2. **How Custom CSS Stylings are Wired:** CSS Variables are defined on `:root` and overridden under `[data-theme="dark"]`. Custom properties drive color properties on cards, borders, scrollbar heads, and text fonts so that switches require only a body attribute toggling. Media Queries control layouts (`@media (max-width: 768px)`) by collapsing grid tracks and hiding secondary panels.
3. **How JavaScript Handles Application Operations:** JavaScript binds events on inputs and actions. Sending a message constructs a message metadata payload, appends the HTML to the chat area, and runs `scrollIntoView()` equivalents. Profile saving checks values and writes straight to memory keys.
4. **How LocalStorage Simulates Database Transactions:** Functions `saveToStorage()` and `loadFromStorage()` parse JSON string formats. When a user creates communities or switches themes, the values are written instantly. On loading, the script merges user-submitted keys on top of hardcoded constants.

---

## 🔮 Future Roadmap (Potential Backend Integrations)

To transition this from a frontend demonstration to a production platform:
1. **Server Architecture:** Build a Node.js server powered by Express.js.
2. **Real-time Engine:** Integrate Socket.IO/WebSockets for full two-way communication tunnels.
3. **Database Layer:** Implement MongoDB or PostgreSQL to save global channels, messages, and user records.
4. **User Security:** Integrate JWT (JSON Web Tokens) or OAuth (Google/Github login protocols).
5. **Storage System:** Add AWS S3 or Cloudinary APIs for processing file uploads and real-time avatar resizing.
6. **Push Engine:** Setup service workers and web push managers.

👨‍💻 Author

Sathish P

B.E. Computer Science and Engineering

GitHub: @mrsathish18

LinkedIn: @mrsathish18

📄 License

This project is created for educational and portfolio purposes.
