# skills-copilot-codespaces-vscode

A starter toolkit and documentation for using **GitHub Copilot** with **GitHub Codespaces** and **Visual Studio Code**.

---

## 🚀 Getting Started

### Prerequisites

- A [GitHub account](https://github.com/join)
- [Visual Studio Code](https://code.visualstudio.com/) installed locally (optional if using Codespaces)
- An active [GitHub Copilot](https://github.com/features/copilot) subscription or free trial

---

## 📦 Option 1 – Open in GitHub Codespaces

[GitHub Codespaces](https://github.com/features/codespaces) gives you a full VS Code development environment in the browser — no local setup required.

1. Click the green **Code** button at the top of this repository.
2. Select the **Codespaces** tab.
3. Click **Create codespace on main** (or your target branch).
4. Wait for the environment to build — VS Code opens automatically in your browser.
5. GitHub Copilot is pre-enabled in Codespaces if your account has an active subscription.

---

## 💻 Option 2 – Open Locally in VS Code

1. **Clone the repository**

   ```bash
   git clone https://github.com/dozceo/skills-copilot-codespaces-vscode.git
   cd skills-copilot-codespaces-vscode
   ```

2. **Open in VS Code**

   ```bash
   code .
   ```

3. **Install the GitHub Copilot extension**

   - Open the Extensions view (`Ctrl+Shift+X` / `Cmd+Shift+X`).
   - Search for **GitHub Copilot**.
   - Click **Install**.

4. **Sign in to GitHub**

   - After installation, VS Code will prompt you to sign in to your GitHub account.
   - Follow the authentication flow in your browser.

---

## 🤖 Using GitHub Copilot

| Action | Shortcut |
|---|---|
| Accept inline suggestion | `Tab` |
| Dismiss suggestion | `Esc` |
| See next suggestion | `Alt+]` / `Option+]` |
| See previous suggestion | `Alt+[` / `Option+[` |
| Open Copilot Chat | `Ctrl+Shift+I` / `Cmd+Shift+I` |
| Trigger inline suggestion manually | `Alt+\` / `Option+\` |

### Tips

- Start typing a comment describing what you want — Copilot will suggest the implementation.
- In Copilot Chat, use `/explain`, `/fix`, `/tests`, or `/doc` slash commands to get targeted help.
- Press `Ctrl+Enter` to open the **Copilot Completions Panel** and see multiple suggestions at once.

---

## 🗂️ Project Structure

```
skills-copilot-codespaces-vscode/
├── README.md          # This file – start here
└── .github/           # GitHub-specific configuration (workflows, etc.)
```

---

## 📚 Resources

- [GitHub Copilot Docs](https://docs.github.com/en/copilot)
- [GitHub Codespaces Docs](https://docs.github.com/en/codespaces)
- [VS Code Docs](https://code.visualstudio.com/docs)
- [GitHub Skills](https://skills.github.com/)

---

## 🤝 Contributing

1. Fork this repository.
2. Create a new branch: `git checkout -b feature/your-feature`.
3. Commit your changes: `git commit -m "Add your feature"`.
4. Push to your fork: `git push origin feature/your-feature`.
5. Open a Pull Request.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
