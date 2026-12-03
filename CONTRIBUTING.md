# Contrimuting to GitHub Random Dev Quote Api

We love your input! We want to make contributing to **GitHub Random Dev Quote Api** as easy, welcoming, and transparent as possible—whether it's:

- Adding a new inspiring, humorous, or classic developer quote
- Reporting a bug or SVG rendering issue
- Proposing new color themes or UI improvements on the customizer site
- Submitting a code fix
- Improving documentation

## Before you contribute

Our goal is to **keep it simple, fast, and lightweight**. Unlike complex APIs, **GitHub Random Dev Quote Api requires no GitHub API tokens, database keys, or `.env` configuration** to run locally.

Please review the project structure below so you know where everything lives before making changes.

## How to Contrimute

1. To get started, create your own copy of this repository by forking it to your personal GitHub account.

2. Clone (download) your fork to your computer

3. Configure your upstream remote so you can easily keep your local copy up to date with the latest changes from the main repository.

   - `git remote add upstream https://github.com/itsmdsamiulislamswe/github-random-dev-quote-api`
   - `git pull upstream main`
   - Running these two commands will pull the latest updates from the parent repository and bring your fork in sync.

4. Create a branch `git checkout -b name`.

### Folder Structure


```

github-random-dev-quote-api/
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
├── LICENSE                            # MIT License
├── index.html                         # Landing page & live hex/theme customizer
├── styles.css                         # Dark theme (#0d1117) & emerald/cyan accent styles
├── script.js                          # Live preview updater & Markdown/HTML copy logic
├── package.json                       # Project dependencies & scripts
├── README.md                          # Main documentation & usage examples
└── vercel.json                        # Vercel routing & cache header configuration

```







---

## Coding Style

- Write clean, modern **JavaScript (ES6+)**—keep the project dependency-light for fast Vercel cold starts.
- Follow the formatting rules defined in `.prettierrc.json`.
- Avoid major architectural changes unless discussed first in an issue.

---
## License

By contributing to **GitHub Random Dev Quote Api**, you agree that your contributions will be licensed under the project's [MIT License](./LICENSE).