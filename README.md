# Chouzz's Blog Writer

A personalized blog writing assistant [plugin](https://code.claude.com/docs/en/plugins) for [Claude Code](https://code.anthropic.com) that helps transform technical practice snippets into well-structured, progressive blog posts.

## Features

- **Interactive workflow** - Asks questions before generating, doesn't write in isolation
- **Language selection** - Support for English and Chinese blogs
- **Multiple article structures** - Problem-solution, tutorial, exploration, experience-based
- **Incremental writing** - Writes one section at a time with feedback loops
- **Code organization** - Standards for displaying code with explanations
- **Readability helpers** - Screenshot reminders, formatting guidance

## Installation

Add the marketplace and install the plugin:

```bash
/plugin marketplace add chouzz/chouzz-blog-writer
/plugin install chouzz-blog-writer@chouzz-plugins
```

Restart Claude Code after installation to load the plugin.

## Usage

Once installed, simply say:

- "Help me write a blog post about..."
- "Turn this code snippet into an article"
- "Organize my practice notes into a blog"

The skill will automatically activate and guide you through an interactive process to create a well-structured blog post suitable for platforms like Medium, Dev.to, Zhihu, or Juejin.

## Workflow

1. **Understand source material** - Identify key code, problems, solutions
2. **Choose language** - English or Chinese
3. **Determine outline** - Select structure type and review draft outline
4. **Style positioning** - Choose writing style (pragmatic, narrative, tutorial, reflective)
5. **Incremental writing** - Write one section at a time with your feedback
6. **Code organization** - Format code blocks with proper explanations
7. **Final review** - Check for typos, formatting, and publishing readiness

## Plugin Structure

```
chouzz-blog-writer/
├── .claude-plugin/
│   ├── plugin.json         # Plugin manifest
│   └── marketplace.json    # Marketplace configuration
├── skills/
│   └── chouzz-blog-writer/
│       ├── SKILL.md        # Main skill definition and workflow
│       └── references/
│           ├── STYLE_GUIDE.md    # Title, opening, and ending patterns
│           └── QA_PATTERNS.md    # Common blog writing scenarios
└── README.md               # This file
```

## License

MIT
