# Application Development Lab

Lab repository for the Department of Artificial Intelligence and Data Science, Sanjivani University, Kopargaon.

One web app, in one file, that teaches students Git, GitHub and basic web development.

## What is inside

| Tab | What it does |
| --- | --- |
| Git to GitHub | A 15-step guide from an empty folder to a project on GitHub, with a moving picture of where the files and commits are |
| Explain a command | Type any Git command to see what each part means, what happens step by step, and a warning if it can lose work |
| Build a command | Choose from all 145 commands in Git 2.43, fill in the boxes and copy the result |
| BookNook | A small reading tracker, with an explanation of its code and changes to try |

The tabs work together. Details typed in the guide fill the boxes in the builder, and every command in the guide links to its explanation.

The app explains and writes Git commands. It does not run them. Students run them in their own terminal. On Windows, use Git Bash.

## Run it

You need a web browser and Git. There is nothing to install or build.

```bash
git clone https://github.com/drssnaiml1-cell/Application-development-lab.git
cd Application-development-lab
```

Open `index.html` in your browser.

## Run the notebook

[Open the notebook in Google Colab](https://colab.research.google.com/github/drssnaiml1-cell/Application-development-lab/blob/main/notebooks/Git_to_GitHub_Notebook.ipynb), where Git is already installed. To run it on your own computer, use Jupyter with `matplotlib`.

The practice steps work in a temporary folder and do not need a GitHub account. The last step gives the commands for pushing your own notebook to GitHub.

## Link to one part

Every part has its own address. Add one of these to the end of the page address:

| Address | Opens |
| --- | --- |
| `#guide/7` | Step 7 of the guide |
| `#explain/git status` | The explanation of `git status` |
| `#build/commit` | The builder for `git commit` |
| `#booknook` | BookNook |

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app: structure, styles, content and code |
| `notebooks/Git_to_GitHub_Notebook.ipynb` | Runnable notebook: check Git, write a notebook, commit it and push it, with a picture after each step |
| `notes/Git_GitHub_Lab_Notebook.pdf` | Seven-page printable lab notebook: nine steps with commands, expected output, pictures and space for answers |
| `notes/Git_GitHub_Lab_Notebook.tex` | LaTeX source of the lab notebook. Compile it twice with XeLaTeX |
| `notes/Git_GitHub_Installation_Note.pdf` | Two-page printable note on installing Git and signing in to GitHub |
| `notes/Git_GitHub_Installation_Note.tex` | LaTeX source of the note. Compile it with XeLaTeX |
| `README.md` | This guide |

## How the code is organised

`index.html` is divided by comments, one block for each tab in the HTML, the styles and the JavaScript.

- **Guide steps** are in the `STEPS` list, inside the "Git to GitHub" part of the JavaScript.
- **Git commands, option meanings and explanations** are three plain text blocks just before the JavaScript. A comment above each one explains its pattern, so you can edit them without changing any code.
- **`route()`** reads the page address and opens the right tab.

### BookNook

| Function | What it does |
| --- | --- |
| `load()` | Reads saved books, or returns the starter books if none are saved |
| `save()` | Writes the books to local storage |
| `render()` | Draws the three shelves from the `books` array |
| `renderDetail()` | Shows the selected book and its buttons |
| `moveBook()` | Changes a book's shelf, saves, and redraws |
| `removeBook()` | Asks for confirmation, then deletes a book |

Each action follows the same order: change the data, save it, redraw the page.

## BookNook exercises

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

- Details typed in the guide stay on the page and are not saved or sent anywhere.
- Books are saved only in the browser you are using. They are not sent to a server or shared between devices.
- To bring back the starter books, delete the `booknook` entry from local storage and refresh the page.
- Page counts for the starter books are approximate and vary by edition.
