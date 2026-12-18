# 🦖 Dino Stapps — Visual Telegram Bot Builder

A **visual, no-code/low-code tool** for building Telegram bots using drag-and-drop blocks. Built with Python (Flask) and Blockly.



---

## ✨ Features

- **Visual Block Programming** - Drag and drop blocks to build bot logic
- **300+ Pre-built Blocks** - Events, actions, logic, loops, API calls, and more
- **Custom Block Builder** - Create your own blocks with custom Python code
- **Block Store** - Install community-created block packages (OpenAI, Firebase, etc.)
- **Live Preview** - Run and test your bot instantly
- **Project Management** - Save, load, and export projects
- **Python Library Manager** - Install/uninstall pip packages from the UI
- **Export to Python** - Get clean, production-ready Python code
- **SQLite Database** - Built-in persistent storage for your bots
- **Desktop App** - Optional Electron wrapper for standalone use

---

## 🚀 Quick Start

### Prerequisites
- Python 3.8+
- pip

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/telegram-bot-builder.git
   cd telegram-bot-builder
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the application**
   ```bash
   python app.py
   ```

4. **Open your browser**
   ```
   http://localhost:5000
   ```

---

## 📖 Documentation

- [Installation Guide](docs/INSTALLATION.md)
- [Creating Custom Blocks](docs/CREATING_BLOCKS.md)
- [Block Store Guide](docs/BLOCK_STORE.md)
- [API Reference](docs/API_REFERENCE.md)

---

## 🧩 Block Categories

| Category | Description |
|----------|-------------|
| **Bot Setup** | Initialize your bot with token |
| **Events** | Commands, messages, callbacks, media |
| **Actions** | Reply, send media, edit, delete messages |
| **Logic & Loops** | If/else, for loops, while loops |
| **Variables** | Create and manipulate variables |
| **Lists & Dicts** | Data structure operations |
| **Database** | SQLite read/write operations |
| **API & Network** | HTTP requests, JSON parsing |
| **Utilities** | Logging, regex, file operations |

---

## 🛒 Block Store

Install community packages to extend functionality:

- **OpenAI Suite** - ChatGPT and DALL-E integration
- **Firebase** - Realtime database connectivity
- *More coming soon...*

---

## 🤝 Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- [Blockly](https://developers.google.com/blockly) - Visual programming library
- [python-telegram-bot](https://python-telegram-bot.org/) - Telegram Bot API wrapper
- [Flask](https://flask.palletsprojects.com/) - Web framework
- [Tailwind CSS](https://tailwindcss.com/) - Styling

---

## 📬 Contact

- **Issues**: [GitHub Issues](https://github.com/yourusername/telegram-bot-builder/issues)
- **Discussions**: [GitHub Discussions](https://github.com/yourusername/telegram-bot-builder/discussions)

---

Made with ❤️ for the Telegram bot community



## Dino Stapps / Telegram Mini App

The workspace page (`/workspace`) initializes the official Telegram WebApp SDK, expands the Mini App, applies available Telegram theme colors, and includes responsive workspace/editor layouts. Generated Python bots add the clickable `made by dino stapps` attribution to `/start` replies and provide a default `/start` handler when no start block exists.

### Deployment note

This repository is a Flask application, not a frontend-only static site. Project persistence, custom-block loading, bot execution, library management, and exports depend on Flask routes and a Python runtime. Deploy the Flask app to a Python-capable host (such as Vercel with a Python function or another Flask host). Uploading only HTML/CSS/JS to GitHub Pages will not preserve the full feature set.
