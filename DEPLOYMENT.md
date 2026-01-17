# Deploying Your Portfolio to GitHub

Here is how to host your website for free using **GitHub Pages**.

## Prerequisites
1.  A [GitHub Account](https://github.com/signup).
2.  Git installed on your computer (it usually is on Mac).

## Step 1: Initialize Git (Local Setup)
Open your terminal in the project folder and run:

```bash
# Initialize a new git repository
git init

# Add all files to the staging area
git add .

# Commit the files
git commit -m "Initial commit of portfolio website"
```

## Step 2: Create a Repository on GitHub
1.  Log in to [GitHub.com](https://github.com/).
2.  Click the **+** icon in the top right and select **New repository**.
3.  Name it exactly: `your-username.github.io` (Replace `your-username` with your actual GitHub username).
    *   *Note: Using this naming convention makes your website address `https://your-username.github.io`.*
    *   *If you name it something else (e.g., `portfolio`), your site will be at `https://your-username.github.io/portfolio`.*
4.  Keep it **Public**.
5.  Do **not** initialize with a README, .gitignore, or license (we already have these).
6.  Click **Create repository**.

## Step 3: Push Your Code
Copy the commands shown on the "Quick setup" page under **"…or push an existing repository from the command line"**. They will look like this:

```bash
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git
git branch -M main
git push -u origin main
```

## Step 4: Configure GitHub Pages
1.  Go to your repository **Settings** tab.
2.  Click **Pages** in the left sidebar.
3.  Under **Build and deployment** > **Source**, select **"Deploy from a branch"**.
4.  Under **Branch**, select **main** and folder **/(root)**.
5.  Click **Save**.

## Conclusion
Wait a minute or two, refresh the Pages settings, and you will see your live site link!
