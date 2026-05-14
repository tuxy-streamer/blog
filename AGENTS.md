# AGENTS.md

This file contains guidelines and commands for agentic coding agents working in this Hugo blog repository.

## Project Overview

This is a Hugo static site blog using the PaperMod theme, deployed to GitHub Pages. The blog contains technical posts about programming, productivity, and personal interests.

## Build Commands

```bash
# Install Hugo (if not already installed)
snap install hugo

# Install Dart Sass (for theme styling)
snap install dart-sass

# Install Node.js dependencies (for PostCSS)
npm install

# Build the site for production
hugo --minify --baseURL "https://tuxy-streamer.github.io/blog/"

# Build and serve locally (development)
hugo server -D

# Clean build cache
hugo --gc --cleanDestinationDir
```

## Testing Commands

```bash
# There are no formal test suites in this Hugo blog
# Testing is done by:
# 1. Building the site locally: hugo server -D
# 2. Checking for build errors
# 3. Previewing changes before deployment
```

## Linting Commands

```bash
# Check for Hugo build errors
hugo check

# Validate front matter and content
hugo config

# Check for broken links (requires installation)
hugo --buildDrafts --buildFuture --buildExpired
```

## Code Style Guidelines

### Front Matter Structure
- Use YAML format with three dashes at top and bottom
- Required fields: `title`, `description`, `date`
- Optional fields: `categories` (array), `tags` (array), `draft` (boolean)
- Date format: `YYYY-MM-DDTHH:MM:SS+05:30` (Indian Standard Time)
- Categories should be specific topics (e.g., "Productivity", "Code Editor")
- Tags should be specific keywords (e.g., "vim motions", "setup", "efficiency")

### Content Formatting
- Use Markdown with proper heading hierarchy (##, ###, ####)
- Use backticks for inline code: `code`
- Use triple backticks for code blocks with language specification:
  ```bash
  echo "Hello World"
  ```
- Use blockquotes for quotes: `> This is a quote`
- Use unordered lists for items: `- Item 1`
- Use ordered lists when sequence matters: `1. First item`

### File Organization
- Posts go in `content/posts/` with descriptive filenames
- Use kebab-case for filenames: `getting-started-with-nvim.md`
- Keep drafts in `draft: true` until ready for publication
- Use `content/me.md` for About page
- Use `content/archive.md` for archive page

### Theme Configuration
- Theme: PaperMod (configured in hugo.toml)
- Features enabled: table of contents, reading time, code copy buttons
- Comments: Giscus integration (configured in hugo.toml)
- Social features: RSS feed, search, share icons

### Deployment
- Automated via GitHub Actions (.github/workflows/hugo.yml)
- Deployed to GitHub Pages on push to master branch
- Uses Node.js dependencies for PostCSS processing
- Minified output for production

### Best Practices
- Always check build with `hugo server -D` before committing
- Use descriptive titles and descriptions
- Include relevant categories and tags
- Test links and images before publishing
- Keep content focused and well-structured
- Use proper Markdown formatting for readability
- Follow the existing content style and tone

### Common Issues to Avoid
- Missing or malformed front matter
- Broken internal links
- Missing images or assets
- Incorrect date formats
- Missing required fields in front matter
- Using relative URLs that break in production

## Development Workflow

1. Create new post: `hugo new posts/your-post.md`
2. Edit content in Markdown
3. Test locally: `hugo server -D`
4. Check for build errors
5. Update front matter as needed
6. Commit changes
7. Push to trigger deployment

## Theme Customization

- Theme files are in `themes/PaperMod/`
- Custom CSS can be added to `static/css/`
- Configuration is in `hugo.toml`
- Do not modify theme files directly - use Hugo's customization features

## Content Guidelines

- Focus on technical topics (programming, tools, productivity)
- Personal reflections and interests are welcome
- Use clear, concise language
- Include practical examples and code snippets
- Provide context and background information
- Link to external resources when relevant
- Keep posts focused on a single topic
- Use proper attribution for external content

This blog follows a minimalist, content-focused approach with emphasis on readability and technical accuracy.