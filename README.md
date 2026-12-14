# Personal Portfolio Website

A responsive, single-page developer portfolio for **Pavalan Ganesan**, a Computer Science student and MERN stack developer. It presents his skills, projects and education in one place, lets visitors send feedback straight to his inbox, and includes an AI chatbot module that answers questions about the portfolio.

Built with plain HTML, CSS and JavaScript, so there is no build step and no framework to install.

---

## Features

- **Responsive design** with a mobile hamburger menu and smooth in-page navigation.
- **Five clear sections:** Home, About, Skills, Projects and Contact.
- **Typing animation** in the hero section, powered by Typed.js.
- **Scroll-reveal animations** on every section, powered by ScrollReveal.
- **Animated skill bars** that fill when they scroll into view, using the Intersection Observer API.
- **Project showcase** with a short description, the tech stack, a live demo link and a GitHub link for each project.
- **Downloadable CV** straight from the hero section.
- **Contact form** with client-side validation (required fields and email format) and live status messages.
- **Email delivery** through EmailJS, with an automatic FormSubmit fallback when EmailJS is not configured.
- **AI chatbot module** that answers visitor questions using only the data in `portfolio-data.js`, so it does not invent skills or experience. It supports Gemini, Ollama, OpenAI, Claude and Groq.

---

## Tech Stack

| Area | Technologies |
|---|---|
| Structure and styling | HTML5, CSS3 |
| Logic | Vanilla JavaScript (ES6+) |
| Libraries | Typed.js, ScrollReveal, Font Awesome |
| Email | EmailJS, FormSubmit |
| AI chatbot | Google Gemini API, Ollama (local), optional OpenAI / Claude / Groq via a backend proxy |

---

## Projects Showcased

| Project | Description | Stack |
|---|---|---|
| **Fi-Pi Tracker** | Tracks daily expenses against the user's income. | React, Node.js, Express, MongoDB, TailwindCSS, Clerk authentication |
| **Blog-Day Application** | Lets users post daily activities and share them publicly. | React, Node.js, Express, MongoDB, TailwindCSS |
| **TechNotes Application** | Role-based task management where an owner assigns work to users. | React, Node.js, Express, MongoDB, TailwindCSS, RTK Query |

---

## Project Structure

```
Personal-Portfolio-Website/
├── index.html              # Main page (all sections)
├── style.css               # Global styles
├── script.js               # Menu, animations, skill bars, form validation
├── emailJS.html            # EmailJS-related page
├── chatbot/
│   ├── ai-service.js       # Multi-provider AI service (Gemini, Ollama, etc.)
│   ├── chatbot.js          # Chat widget logic
│   ├── chatbot.css         # Chat widget styles
│   └── portfolio-data.js   # Portfolio data the chatbot is allowed to use
├── contact/
│   └── emailjs-contact.js  # Contact form email sending
└── src/                    # Images and resume PDF
```

---

## Getting Started

No installation is required.

```bash
# 1. Clone the repository
git clone https://github.com/Pavalanganesan2368/Personal-Portfolio-Website.git

# 2. Open the project folder
cd Personal-Portfolio-Website

# 3. Open index.html in your browser
#    or use a local server, for example the VS Code "Live Server" extension
```

---

## Configuration

### Contact form

Open `contact/emailjs-contact.js` and fill in your EmailJS details:

```js
const EMAILJS_CONFIG = {
  publicKey:  "YOUR_PUBLIC_KEY",
  serviceId:  "YOUR_SERVICE_ID",
  templateId: "YOUR_TEMPLATE_ID",
  targetEmail: "your-email@example.com"
};
```

If these are left as placeholders, the form falls back to FormSubmit. The first submission sends an activation email that must be confirmed once.

### AI chatbot

1. Edit `chatbot/portfolio-data.js` with your own name, skills, projects, education and contact details.
2. Choose a provider in `chatbot/ai-service.js` by setting `AI_CONFIG.provider` to `"gemini"`, `"ollama"`, `"openai"`, `"claude"` or `"groq"`.
3. Make sure the chatbot scripts are loaded in `index.html`, before `</body>`:

   ```html
   <script src="./chatbot/portfolio-data.js"></script>
   <script src="./chatbot/ai-service.js"></script>
   <script src="./chatbot/chatbot.js"></script>
   ```

> **Security note:** Never commit a real API key to a public repository. Anything in front-end JavaScript is visible to every visitor. For a live site, send requests through a small backend proxy that holds the key, or at minimum restrict the key to your site's domain in Google AI Studio. Use the Ollama provider for fully local testing with no key.

---

## Customising the Portfolio

| What to change | Where |
|---|---|
| Name, intro text, education | `index.html` |
| Typing animation text | `autoTypeFunction` in `script.js` |
| Skill levels | `data-percent` values in the Skills section of `index.html` |
| Projects | Project cards in `index.html` |
| Profile photo and CV | Replace the files in `src/` |
| Colours and layout | `style.css` |

---

## Author

**Pavalan Ganesan**, BE Computer Science and Engineering, Anna University

- GitHub: [@Pavalanganesan2368](https://github.com/Pavalanganesan2368)
- LinkedIn: [linkedin.com/in/pavalanganesan](https://linkedin.com/in/pavalanganesan)
- Email: pavalanganesan2368@gmail.com

---

## License

This project is open source. Add a `LICENSE` file (for example MIT) to state how others may use it.

If you like this project, consider giving it a ⭐
