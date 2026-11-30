# Research Project Template

This repository serves as a template for organizing and managing research projects, from data acquisition to manuscript preparation and presentation. 

## Getting Started

To begin a new project using this template, follow these steps:

1. Create a new repository from this template:

    - Click the "Use this template" button (a green button near the top right).

    - Choose "Create a new repository."

    - Select an owner (your GitHub username or an Organization's name), provide a repository name (e.g., my-awesome-research-project), and choose its visibility (public or private).

    - Click "Create repository from template."

2. Clone your new repository:

    If you followed the OSC tutorials, see [this guide](https://lmu-osc.github.io/Collaborative-RStudio-GitHub/clone.html) for cloning via SSH within RStudio.

    Alternatively, you can clone the repository from the command line. Open a terminal (for example, the "Terminal" tab in RStudio, Terminal on macOS/Linux, or Git Bash on Windows) and run **one** of the following commands:

    - **Using SSH** (recommended, as taught in the OSC tutorials):
        ```bash
        git clone git@github.com:your-username/your-new-repository-name.git
        ```

    - **Using HTTPS** (use this if SSH connections are blocked on your network):
        ```bash
        git clone https://github.com/your-username/your-new-repository-name.git
        ```

    Then move into the newly created project folder:

    ```bash
    cd your-new-repository-name
    ```

    > **Note:** `cd` ("change directory") is a command-line instruction that moves you into a folder, equivalent to double-clicking the folder in a file explorer.


3. Customize the README and adapt the directory structure to fit your project's needs:

    - Update this top-level README.md with a concise project title, description, and any initial setup instructions specific to your project.
    - Populate the `README.md` files within each subdirectory with relevant details as your project progresses. You can find a detailed guide on how to write a markdown file [here](https://www.markdownguide.org/basic-syntax/). 
    - Add your own data and scripts to the relevant folders. It helps to number your analysis scripts in the order they should be run, for example `01_data_cleaning.R`, `02_exploratory_analysis.py` and `03_modeling.R`.

## Directory Structure

Below is an overview of the repository layout:

```
.
├── 01_data/                # All project data
│   ├── raw/                # Original, immutable data (do not modify)
│   ├── external/           # Data from outside sources (e.g., public datasets)
│   ├── processed/          # Cleaned/transformed data (outputs from scripts)
│   └── README.md           # Data sources, descriptions, processing steps
├── 02_analysis/            # Analysis scripts and utilities
│   ├── utils/              # Reusable functions or modules
│   └── README.md           # Analysis workflow and script purposes
├── 03_manuscript/          # Manuscript drafts, figures, documents
│   └── README.md           # Track manuscript progress, submission plans, authors
├── 04_presentation/        # Materials for talks, posters, slides
│   └── README.md           # Summarize presentations (title, date, format)
├── 05_misc/                # Supplementary files (proposals, notes, etc.)
│   └── README.md           # Describe contents
├── _quarto.yml             # Makes this folder a Quarto project
└── README.md               # Project overview and setup instructions
```

## Quarto Project

This template is set up as a [Quarto](https://quarto.org/) project through the `_quarto.yml` file in the top-level folder. After creating your repository, open `_quarto.yml` and replace the placeholder title `"My Research Project"` with your project's name.

Being a Quarto project means:

- RStudio recognizes the folder as a Quarto project. You can render all Quarto documents (`.qmd`) in it at once with **Render Project** in the *Build* tab, or by running `quarto render` in the terminal.
- You can run `quarto use binder` in the terminal to add the files needed to recreate your computational environment, so others can run your code later. See the [code publishing tutorial](https://lmu-osc.github.io/code-publishing/) for a step-by-step guide.

If you do not use Quarto, you can delete `_quarto.yml`.

## Good Practices

- **Reproducibility**:  
    - **Immutability of Raw Data**: Never modify files in `01_data/raw/`. Perform all cleaning and transformation programmatically or on copies, saving outputs to `01_data/processed/`.
    - **Environment Documentation**: Record your computational environment (e.g., `requirements.txt` for Python, `renv.lock` for R) to enable others to replicate your setup.

- **Version Control**:  
    - Commit changes frequently with clear, descriptive messages.
    - Use branches for new features or analyses.
    - **Use `.gitignore`**: Add files and directories to `.gitignore` to prevent tracking unnecessary or auto-generated content (e.g., intermediate results, logs, or large files). For example, you may choose not to track `01_data/processed/` since processed data should be reproducible by running scripts.

- **Clear Documentation**:  
    - Keep all `README.md` files up to date.
    - Comment code to explain critical steps and assumptions.

- **Sensitive Information**:  
    - Never commit sensitive data (credentials, API keys, personal info) to repositories
    - Add sensitive files to `.gitignore` before initial commits
    - Use environment variables or secrets management tools
    - Create template files (e.g., `.env.example`) showing required variable names
    - For sensitive datasets, document access procedures rather than including the data
    - If you need version control for sensitive data during the project, work in a private repository on an institutional server (e.g., LRZ GitLab). When you are ready to publish, create a fresh repository without the sensitive data or its history, push it to GitHub, and archive it on Zenodo. Removing a file in a later commit does not remove it from the Git history.

- **Large Files**:  
    - Avoid committing very large files directly to Git. Use [Git LFS](https://git-lfs.github.com/), [git-annex](https://git-annex.branchable.com/), or research-specific tools such as [DataLad](https://www.datalad.org/) for managing large datasets or files, if appropriate for your workflow.

## README Examples

You can find README templates and examples in the following OSC tutorials:

- [Make a README](https://lmu-osc.github.io/code-publishing/make-readme.html) (Code Publishing tutorial)
- [Principles of Data Documentation](https://lmu-osc.github.io/FAIR-Data-Management/documentation.html) (FAIR Data Management tutorial), with [filled-in examples](https://github.com/lmu-osc/FAIR-Data-Management/tree/main/readme-templates)

## Further Resources

This template is one way to organize a research project. Use it as a starting point and adapt it to your needs, or have a look at these similar project templates:

- [Tonic Research Project Template](https://github.com/tonic-team/Tonic-Research-Project-Template)
- [Cookiecutter Data Science](https://cookiecutter-data-science.drivendata.org/)
- [TIER Protocol 4.0](https://www.projecttier.org/tier-protocol/protocol-4-0/)
