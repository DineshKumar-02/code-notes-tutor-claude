# Web Dev Tutor (Claude Skill)

A token-optimized personal coding tutor plugin for Claude Code that teaches **HTML, CSS, JavaScript, Python, and Java** in concise **Tanglish** using structured study notes, real-life analogies, visual ASCII diagrams, and an active-recall feedback loop.

## Key Features

- **Concise Tanglish Explanations:** Short, high-density bullet points without fluff or long paragraphs.
- **Visual-First Learning:** Uses ASCII flowcharts, architecture diagrams, and **Before vs. After box layouts** for CSS properties.
- **Real-Life Analogies:** Connects every technical concept to a simple everyday example.
- **Progressive Reference Routing:** Loads only the relevant study note file (`html.md`, `css.md`, `javascript.md`, `python.md`, or `java.md`) on demand to minimize token usage.
- **Active-Recall Feedback Loop:** Prompts you to explain topics in your own words, confirms what you got right, and corrects misconceptions.

## Repository Structure

```text
code-notes-tutor-claude/
├── .claude-plugin/
│   └── plugin.json
├── README.md
└── skills/
    └── web-dev-tutor/
        ├── SKILL.md
        └── references/
            ├── html.md
            ├── css.md
            ├── javascript.md
            ├── python.md
            └── java.md
```

## Installation

Add this plugin to Claude Code via the plugin marketplace:

```bash
/plugin marketplace add DineshKumar-02/code-notes-tutor-claude
/plugin install web-dev-tutor
```

## How It Works

1. **Ask a Question (Mode 1):** Claude opens only the matching `references/*.md` file and responds with **Core Idea**, **Real-Life Example**, **ASCII Visual**, **Minimal Code Snippet**, and a **Your Turn** prompt.
2. **Share Your Understanding (Mode 2):** Reply in your own words, and Claude highlights **What You Got Right** and fixes **What Needs Correction**.

## Example Prompts

- `"Explain CSS Box Model"`
- `"Show how justify-content: space-between moves items in CSS"`
- `"What is async/await in JS?"`
- `"Python dictionaries eppadi work aagum?"`
- `"My understanding: display: flex puts items in a column by default and gap adds outside margin."`
