# GEMINI.md

## Project Overview
This project is a personal portfolio website for **Sai Zaw Lin Phyo**, a Full-Stack Web Developer. It highlights his technical stack, key projects (such as a Telegram Attendance Bot and Real-Time Chatroom), educational background, and professional experience.

### Main Technologies
- **HTML5 & CSS3**: Core structure and advanced styling.
- **Tailwind CSS**: Utility-first CSS framework (integrated via CDN).
- **jQuery**: Handles DOM manipulation, interactive components, and navigation sync.
- **Font Awesome**: Comprehensive icon set.
- **Google Fonts (Inter)**: Primary typography for a modern look.

## Project Structure & Architecture
- **`index.html`**: The main entry point containing the site structure, Tailwind configuration, and section definitions.
- **`assets/css/style.css`**: Custom styles for neon glow effects, floating background orbs, and glassmorphism components.
- **`assets/js/app.js`**: Client-side logic for the typewriter effect, mobile navigation, scroll-based navigation highlighting, and a simulated live chat demo.
- **`docs/`**: Contains the professional CV (`devszlpcv.pdf`).

## Building and Running
This is a static web project and does not require a build process or server-side environment.

### How to Run
1. **Directly**: Open `index.html` in any modern web browser.
2. **Local Server**: For a better experience (handling paths and potential future features), use a local server:
   - **VS Code**: Use the "Live Server" extension.
   - **Python**: Run `python -m http.server` in the root directory.
   - **Node.js**: Use `npx serve`.

### Testing
- **Visual Testing**: Verify responsiveness across mobile, tablet, and desktop views (utilizing Tailwind's responsive breakpoints).
- **Interactivity**: Ensure the navigation links scroll to the correct sections and the "Live Chat" simulation works as intended.

## Development Conventions
- **Styling**: Leverage Tailwind CSS for the majority of layout and styling needs. Use `assets/css/style.css` for custom animations (`@keyframes`), orb effects, and specific neon styling that exceeds Tailwind's default capabilities.
- **Scripting**: Follow the existing jQuery-based pattern for event handling and UI updates in `assets/js/app.js`.
- **Theming**: Maintain the "Neon/Dark" aesthetic using the primary cyan (`#22d3ee`) and purple (`#c084fc`) accents.
- **Accessibility**: Ensure `aria-label` and `role` attributes are maintained for interactive elements like the navigation toggle and chat widget.
