# Application Development Lab

Lab repository for the Department of Artificial Intelligence and Data Science, Sanjivani University, Kopargaon.

It holds **BookNook**, a small reading tracker written in plain HTML, CSS and JavaScript. Students use the app, read how it works, and then build their own version. Two more pages teach Git and GitHub.

## What BookNook does

- Shows books on three shelves: To read, Reading and Finished
- Adds a book with its title, author, number of pages and shelf
- Moves a book between shelves, or removes it
- Finds books by title or author
- Keeps the books after a page refresh, using the browser's local storage
- Works on phones and computers

The page also explains the code in four short parts, each with a change to try.

## Run it

You need a web browser and Git. There is nothing to install or build.

```bash
git clone https://github.com/drssnaiml1-cell/Application-development-lab.git
cd Application-development-lab
```

Open `index.html` in your browser.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The complete BookNook application: structure, styles and code |
| `git-to-github.html` | Visual guide from an empty folder to a project on GitHub |
| `git-commands.html` | Explains any Git command you type, and helps you build one |
| `README.md` | This guide |

## Git to GitHub guide

Open `git-to-github.html` to put a first project on GitHub in 15 steps. Enter your name, email, GitHub username and project name once, and every command uses them.

Each step shows:

- the command to copy and run
- a picture of your folder, the staging area, your local repository and GitHub, with files and commits moving between them
- what the terminal should say
- how to fix common errors

## Git commands, explained

Open `git-commands.html` for two tools:

- **Explain:** type any Git command to see what each part means, what happens step by step, and a warning if it can lose work. Common spelling mistakes get a suggestion.
- **Build:** choose from all 145 commands in Git 2.43, fill in the boxes and copy the result. On Windows, use Git Bash.

The page only explains and writes commands. It does not run them. Everyday commands have full step-by-step explanations. Rare ones have a shorter description.

To add or edit content, change the plain text blocks near the end of the file. A comment above each block explains its pattern.

## How the code is organised

All the JavaScript is at the end of `index.html`. This section covers BookNook.

| Function | What it does |
| --- | --- |
| `load()` | Reads saved books, or returns the starter books if none are saved |
| `save()` | Writes the books to local storage |
| `render()` | Draws the three shelves from the `books` array |
| `renderDetail()` | Shows the selected book and its buttons |
| `moveBook()` | Changes a book's shelf, saves, and redraws |
| `removeBook()` | Asks for confirmation, then deletes a book |

Each action follows the same order: change the data, save it, redraw the page.

## Exercises

1. Add a field for the year of publication.
2. Add a fourth shelf called "Borrowed".
3. Sort each shelf by number of pages.
4. Find your saved books in the browser's developer tools, under Application, then Local Storage.

## Submit your work

1. Fork this repository and clone your fork.
2. Make one change at a time and test it in the browser.
3. Commit each working change with a clear message, then push it.

```bash
git add index.html
git commit -m "Add year of publication to books"
git push
```

## Good to know

- Books are saved only in the browser you are using. They are not sent to a server or shared between devices.
- To bring back the starter books, delete the `booknook` entry from local storage and refresh the page.
- Page counts for the starter books are approximate and vary by edition.
