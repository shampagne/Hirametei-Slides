# Hirametei-Slides

Presentation slides built with [Claude Slides Template](https://github.com/shampagne/Claude-Slides-Template)

## Usage

```bash
# Install dependencies
npm install

# Create slides in input/
vim input/presentation.md

# Generate HTML and PDF
npm run build
```

## Update Template

```bash
git submodule update --remote .template
git add .template
git commit -m "update: Pull latest template changes"
```
