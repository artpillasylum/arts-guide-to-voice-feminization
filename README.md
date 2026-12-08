# Art's Guide to Voice Feminization

This is the source for a book created with mdBook. The book is automatically built and published to GitHub Pages whenever changes are pushed to the `main` branch.

## Quick Start

### Prerequisites

You only need **Visual Studio Code** and **Docker Desktop** to get started. Everything else will be automatically set up.

#### Install Visual Studio Code
1. Go to https://code.visualstudio.com
2. Download and install VS Code for your operating system
3. Launch VS Code

#### Install Docker Desktop
1. Go to https://www.docker.com/products/docker-desktop
2. Download and install Docker Desktop for your operating system
3. Launch Docker Desktop and keep it running

### Opening the Project in VS Code

1. Open VS Code
2. Click **File** → **Open Folder**
3. Select the `arts-guide-to-voice-feminization` folder
4. VS Code will show a notification asking about "Reopen in Container" - **click this button**
5. Wait for the container to load (this may take a few minutes the first time)

That's it :3 All the tools you need (mdbook and cargo) are now ready to use.

## Editing Your Book

### File Structure

- **`src/SUMMARY.md`** - This file defines the structure of your book. Add chapters here.
- **`src/`** - Put your chapter markdown files here (`.md` files)
- **`book.toml`** - Configuration file for the book (you usually don't need to change this)
- **`book/`** - This folder contains the built HTML output (created automatically, ignored by Git)

### Writing Chapters

1. Create a new `.md` file in the `src/` folder (for example: `src/chapter-1.md`)
2. Write your content using Markdown:
   ```markdown
   # Chapter Title

   This is a paragraph. You can write as much as you want.

   ## Section Header

   - Bullet points work
   - Just like this

   **Bold text** and *italic text* also work.
   ```
3. Add your chapter to `src/SUMMARY.md`:
   ```markdown
   # Summary

   - [Introduction](./introduction.md)
   - [Chapter 1](./chapter-1.md)
   ```

### Markdown Help

Here are some basic Markdown syntax examples:

```markdown
# Heading 1
## Heading 2
### Heading 3

**Bold text**
*Italic text*

- Bullet point
- Another point

1. Numbered list
2. Second item

> This is a quote

[Link text](https://example.com)

![Image alt text](image.png)
```

For more details, see: https://www.markdownguide.org

## Building Your Book

You have several options to build and preview your book:

### Option 1: Build and View (Recommended)
1. Press `Ctrl+Shift+P` (or `Cmd+Shift+P` on Mac)
2. Type `Tasks: Run Task`
3. Select **"Watch and Serve"**
4. This opens a preview in your browser where you can see your changes live as you edit

### Option 2: Just Build
1. Press `Ctrl+Shift+P` (or `Cmd+Shift+P` on Mac)
2. Type `Tasks: Run Task`
3. Select **"Build Book"**
4. The HTML files will be created in the `book/` folder

### Option 3: Using Keyboard Shortcut
- Press `Ctrl+Shift+B` (or `Cmd+Shift+B` on Mac) to run the default build task

## Publishing

The book is automatically built and published to GitHub Pages whenever you:
1. Make changes to files in the `src/` folder
2. Push those changes to the `main` branch on GitHub

A GitHub Action will automatically:
1. Build your book
2. Commit the built website to the `gh-pages` branch
3. GitHub Pages displays the website from the `gh-pages` branch
4. Your book will be available at: `https://artpillasylum.github.io/arts-guide-to-voice-feminization`

You never need to commit the `book/` folder yourself - it's automatically built and deployed. Just push your changes to `main` and the website updates automatically!

## Troubleshooting

### "Container failed to start"
- Make sure Docker Desktop is running
- Try closing VS Code and reopening the folder again

### "mdbook: command not found"
- Wait a few minutes for the container to finish setting up
- Restart VS Code

### Changes aren't showing up in preview
- Save your files (Ctrl+S or Cmd+S)
- Refresh your browser (F5)

### Can't see the preview in browser
- Look for the terminal output when you run "Watch and Serve"
- It will show you a URL like `http://localhost:3000` - copy this into your browser

## Need Help?

- mdBook documentation: https://rust-lang.github.io/mdBook/
- Markdown guide: https://www.markdownguide.org
- GitHub Pages setup: https://pages.github.com