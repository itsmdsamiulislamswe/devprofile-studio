# Contributing to GitHub Random Dev Quote

We love your input! We want to make contributing to **GitHub Random Dev Quote** as easy, welcoming, and transparent as possible—whether it's:

- Adding a new inspiring, humorous, or classic developer quote
- Reporting a bug or SVG rendering issue
- Proposing new color themes or UI improvements on the customizer site
- Submitting a code fix
- Improving documentation

## Before you contribute

Our goal is to **keep it simple, fast, and lightweight**. Unlike complex APIs, **GitHub Random Dev Quote requires no GitHub API tokens, database keys, or `.env` configuration** to run locally.

Please review the project structure below, so you know where everything lives before making changes.

## How to Contribute

1. First up, you need to fork (make a copy of) this repository to your GitHub account.

2. Clone (download) your fork to your local machine (choose **HTTPS** or **SSH**):
 - Using HTTPS To git clone (replace <your-username><your-repository-name> with your GitHub username & GitHub Repository name)
   ```bash
   https://github.com/your-username/your-repository-name.git
   ```
 - Or using SSH To git clone (replace <your-username><your-repository-name> with your GitHub username & GitHub Repository name)
   ```bash
   git@github.com:your-username/your-repository-name.git
   ```

3. Set your upstream remote so you can sync your local clone with the original repository (to get the latest updates):

   ```bash
   git remote add upstream https://github.com/itsmdsamiulislamswe/github-random-dev-quote-api.git
   git pull upstream main
   ```

   *(The above 2 commands will synchronize your forked version of the project with the actual repository.)*

4. Create a new branch from `main` before making any changes (e.g., `feat/add-quotes` or `fix/svg-layout`):

   ```bash
   git checkout -b name
   ```

5. Install the project dependencies and start the local Vercel development server:

   ```bash
   npm install
   npx vercel dev
   ```

   *(Note: **GitHub Random Dev Quote** requires no GitHub personal access token or `.env` file to run locally.)*

   Open `http://localhost:3000` in your browser to preview the customizer website, or visit `http://localhost:3000/api/quote` (with query parameters like `?theme=pulse` or `?bg=0d1117&accent=22c55e`) to inspect the dynamic SVG quote card.

   Before you open a Pull Request, make sure these checks pass:

   - `node scripts/validate-quotes.js` (validates `data/quotes.json` syntax and checks for duplicates)
   - `npm run format` (formats the code cleanly with Prettier)

6. Get a screenshot of your finished work (if there are any UI or SVG visual changes). Try to crop it cleanly so reviewers can easily preview your changes inside the Pull Request.

7. Pull from the upstream again before you commit your changes as you did in step 3. This ensures your branch is up to date with the latest code:

   ```bash
   git pull upstream main
   ```
8. If you see an error like:

   ```text
   error: Your local changes to the following files would be overwritten by merge. Please commit your changes or stash them before you merge.
   ```

   when using `git pull upstream main`, temporarily save your changes and pull the latest updates using:

   ```bash
   git stash
   git pull upstream main
   git stash pop
   ```

   For more info on this, visit the official [Git Stash Documentation](https://git-scm.com/docs/git-stash).
9. **Commit and push** your branch to your fork:
   ```bash
   git add .
   git commit -m "feat: add new developer quotes"
   git push origin feat/your-feature-name
   ```
10. **Open a Pull Request** against the `main` branch. Every PR automatically triggers a **Vercel Preview Deployment**, allowing maintainers to test your live SVG endpoint and UI changes directly in the browser.

---

### Folder Structure

```bash

├── ...
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── add-quote.md               # Issue template for suggesting a new quote
│   │   └── bug-report.md              # Issue template for reporting bugs
│   ├── workflows/
│   │   └── validate-quotes.yml        # CI check to validate quotes.json syntax on PRs
│   └── PULL_REQUEST_TEMPLATE.md       # Pull request checklist
├── api/
│   └── quote.js                       # Vercel Serverless Function returning dynamic SVG cards
├── data/
│   └── quotes.json                    # Main database of developer quotes, authors & tags
├── public/
│   ├── assets/
│   │   ├── logo.svg                   # DevQuote Pulse circular vector logo
│   │   └── favicon.ico                # Browser tab icon
├── scripts/
│   └── validate-quotes.js             # Script to check quotes.json formatting & duplicates
├── utils/
│   ├── themes.js                      # Preset color themes (e.g., dark, pulse, dracula)
│   ├── textWrapper.js                 # Line-wrapping helper for long quotes inside SVG
│   └── svgRenderer.js                 # Core SVG quote card template generator
├── .gitignore                         # Ignored files (node_modules, .vercel, etc.)
├── .prettierrc.json                   # Code formatting rules
├── CONTRIBUTING.md                    # Contribution guidelines
├── CODE-OF-CONDUCT.md                 # Rules, Policies, and Crisis-Related Guidelines
├── LICENSE                            # MIT License
├── index.html                         # Landing page & live hex/theme customizer
├── styles.css                         # Dark theme (#0d1117) & emerald/cyan accent styles
├── script.js                          # Live preview updater & Markdown/HTML copy logic
├── package-lock.json                  # Fixed version lock for established packages
├── package.json                       # Project dependencies & scripts
├── README.md                          # Main documentation & usage examples
└── vercel.json                        # Vercel routing & cache header configuration

```

## Reporting Bugs

We use [GitHub Issues](../../issues) to track bugs and feature requests. Great bug reports include:

- A brief summary of the issue
- Steps to reproduce (including the exact `/api/quote?...` URL and query parameters used)
- Expected behavior vs. actual behavior
- Screenshots of the broken SVG rendering or browser console errors (if applicable)

---

## Coding Style

- Write clean, modern **JavaScript (ES6+)**—keep the project dependency-light for fast Vercel cold starts.
- Follow the formatting rules defined in `.prettierrc.json`.
- Avoid major architectural changes unless discussed first in an issue.

---

## License

By contributing to **GitHub Random Dev Quote**, you agree that your contributions will be licensed under the project's [MIT License](./LICENSE).
