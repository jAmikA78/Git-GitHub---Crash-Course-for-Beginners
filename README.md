# **Technical Training Session: Git & GitHub Fundamentals**
**Audience:** Junior Developers (No Prior Experience) 

**[Recorded Session](https://youtu.be/xf9qJys9BQo)**

Notes created by deepseek AI

---
## **Module 0: The "What" and "Why"

### 0.1 The Problem: Code Without Version Control**
*   **Scenario:** You're writing a report.
    *   You save it as `report_v1.docx`.
    *   You make changes, save as `report_v2_final.docx`.
    *   You make more changes, save as `report_v2_final_REALLYFINAL.docx`.
    *   You realize a mistake was made in `v1`. Chaos ensues.
*   **In Software:** This is multiplied by 1000. Multiple developers, changing multiple files, over months or years. How do you track changes, collaborate, and revert mistakes? **Manually? Impossible.**

### 0.2 The Solution: Git (The Time Machine for Code)**
*   **Git** is a **Distributed Version Control System (DVCS)**.
*   **Think of it as:** A super-powered "Track Changes" for your code, built into your project folder.
*   **Key Abilities:**
    *   **Snapshot History:** Takes a "photo" (commit) of all your files at a point in time.
    *   **Track Changes:** See exactly what changed, who changed it, and why.
    *   **Branch & Experiment:** Create parallel timelines to try new features without breaking the main project.
    *   **Revert:** Go back to any previous "photo" if something breaks.

### 0.3 GitHub: The Collaboration Platform**
*   **GitHub** is a **cloud-based hosting service** for Git repositories.
*   **Think of it as:** "Google Docs for Code" + a powerful collaboration toolbox.
*   **Why use it?**
    *   **Central Backup:** A single, safe place for the team's code.
    *   **Collaboration Hub:** Enables code review, discussion, and coordinated workflows.
    *   **Tooling:** Provides **Pull Requests (PRs)**, issue tracking, project boards, and CI/CD.

> **Summary:** **Git** is the engine (the tool on your computer). **GitHub** is the garage where you store and work on the car with your team.

---

## **Module 1: Setup & Getting Started (Prerequisites)**

### 1.1 System Setup Checklist**
*   **Git Installation:**
    *   **Windows:** Download from [git-scm.com](https://git-scm.com/) (includes Git Bash)
    *   **Mac:** `brew install git` or download from website
    *   **Linux:** `sudo apt-get install git` (Ubuntu/Debian) or `sudo yum install git` (RHEL/Fedora)
*   **Verify Installation:**
    ```bash
    git --version
    # Should show something like: git version 2.39.0
    ```
*   **GitHub Account:**
    *   Go to [github.com](https://github.com)
    *   Click "Sign up" and create a free account
    *   Choose the free plan (more than enough for learning)

### **1.2 First-Time Git Configuration (One-Time Setup)**
*   **Configure your identity** (Git needs to know who you are for commits):
    ```bash
    git config --global user.name "Your Name"
    git config --global user.email "your.email@example.com"
    ```
    *   Use the **same email** you used for GitHub
    *   This is stored globally on your computer
*   **Check your configuration:**
    ```bash
    git config --list
    # Or view specific settings:
    git config user.name
    git config user.email
    ```

### **1.3 GitHub Authentication: Logging In from Your Computer**
**Important:** Your computer needs to prove to GitHub that you're you. Two main methods:

#### **Method 1: HTTPS with Personal Access Token (PAT) - Recommended for Beginners**
1.  **On GitHub.com:**
    *   Click your profile picture → **Settings**
    *   Scroll down to **Developer settings** in left sidebar
    *   Click **Personal access tokens** → **Tokens (classic)**
    *   Click **Generate new token** → **Generate new token (classic)**
2.  **Token Settings:**
    *   **Note:** "My Laptop" or "Work Computer"
    *   **Expiration:** Set to 90 days (for security)
    *   **Select scopes:** Check `repo`, `write:discussion`, `read:user`
    *   Click **Generate token**
3.  **IMPORTANT:** Copy the token immediately! **You won't see it again.**
4.  **First Push from Your Computer:**
    ```bash
    git push origin main
    # Username: Your GitHub username
    # Password: PASTE THE TOKEN HERE (not your GitHub password)
    ```
    *   Git may cache this for you (varies by OS)

#### **Method 2: SSH Keys (More Advanced but Convenient)**
1.  **Generate SSH Key on Your Computer:**
    ```bash
    ssh-keygen -t ed25519 -C "your.email@example.com"
    # Press Enter to accept default location
    # Optional: Add a passphrase for extra security
    ```
2.  **Copy the Public Key:**
    ```bash
    # Mac/Linux:
    cat ~/.ssh/id_ed25519.pub
    # Windows (Git Bash):
    cat ~/.ssh/id_ed25519.pub
    # Select and copy the entire output
    ```
3.  **Add to GitHub:**
    *   GitHub → Settings → **SSH and GPG keys**
    *   Click **New SSH key**
    *   Title: "My Laptop"
    *   Key: Paste your copied key
    *   Click **Add SSH key**
4.  **Test the Connection:**
    ```bash
    ssh -T git@github.com
    # Should see: Hi username! You've successfully authenticated...
    ```

#### **Method 3: GitHub CLI (Modern Alternative)**
```bash
# Install: brew install gh (Mac) or see cli.github.com
gh auth login
# Follow the prompts - it handles authentication for you!
```

> **Trainer Tip:** For this training, we'll use **HTTPS with PAT**. It's simpler to debug. In production, many teams use **SSH** or **GitHub CLI**.

### 1.4 Verifying Your Setup**
```bash
# Run these commands to confirm everything works:
git --version
git config user.name
git config user.email

# For HTTPS:
git clone https://github.com/octocat/Hello-World.git test-clone
cd test-clone
# If prompted for credentials, use your PAT

# Clean up:
cd ..
rm -rf test-clone
```

**Common Setup Issues & Solutions:**
*   **"Authentication failed"**: Your PAT might be expired or incorrect. Generate a new one.
*   **"Permission denied (publickey)"**: You're trying SSH but haven't set it up. Use HTTPS instead.
*   **"Username not set"**: Run the `git config --global` commands from section 0.2.

---

## **Module 2: Core Git Concepts - The Essential Toolkit**

### **2.1 The Repository ("Repo")**
*   **Definition:** A project folder where Git is tracking all changes.
*   **Two ways to start:**
    1.  **`git init`**: Creates a new Git repo in your current folder. (You own it.)
    2.  **`git clone <url>`**: Downloads an existing repo (e.g., from GitHub) to your computer.
        ```bash
        git clone https://github.com/username/repository-name.git
        ```

### **2.2 The Three States & The Basic Workflow**
Your files live in one of three states in Git:
1.  **Working Directory:** Your actual files on your computer. You edit here.
2.  **Staging Area (Index):** A *preview* area. You add (`git add`) changes you want to include in the next snapshot.
3.  **Repository (History):** The permanent store of snapshots. You commit (`git commit`) the staged changes here.

**Basic Local Workflow:**
```bash
# 1. Make changes to files (e.g., edit `app.js`, create `style.css`)
# 2. Stage the specific changes you want to commit.
git add app.js             # Stage one file
git add .                  # Stage all changes in current folder

# 3. Take the snapshot with a descriptive message.
git commit -m "Add login button and basic styling"

# REPEAT
```

### **2.3 Commits (The Snapshots)**
*   A commit is a saved snapshot of your staged changes.
*   **It's permanent**, but you can always add new commits to fix things.
*   **Commit Messages are CRITICAL.** They are history for your future self and team.
    *   **Bad:** `"fixed stuff"`, `"update"`
    *   **Good:** `"Fix typo in user registration error message"`, `"Add validation for email format on signup form"`

### **2.4 Seeing Your History**
```bash
git log                  # Shows the commit history
git log --oneline        # Compact, one-line view
git status               # The MOST IMPORTANT command. Shows state of WD & Staging Area.
```

### **2.5 The `.gitignore` File: Keeping Your Repo Clean**
*   **What is it?** A special text file named `.gitignore` placed in your repository's root.
*   **Why is it critical?**
    *   **Security:** Prevents accidentally committing secrets (API keys, passwords, `.env` files).
    *   **Cleanliness:** Keeps generated files (logs, build folders, dependencies) out of version control.
    *   **Efficiency:** Reduces repository size and avoids "noise" in `git status`.
*   **How to create it:**
    ```bash
    # In your project root:
    touch .gitignore  # Creates the file
    # Then open it in your editor and add patterns.
    ```
*   **What to put in it (Common Patterns):**
    ```gitignore
    # Dependency directories (DO NOT COMMIT THESE!)
    node_modules/
    vendor/
    .venv/

    # Build outputs
    dist/
    build/
    *.exe
    *.dll

    # Environment variables (CRITICAL TO IGNORE!)
    .env
    .env.local
    .env.*.local

    # Operating system files
    .DS_Store
    Thumbs.db

    # Editor/IDE files
    .vscode/
    .idea/
    *.swp
    *.sublime-*

    # Logs
    *.log
    logs/
    ```
*   **Verifying it works:**
    ```bash
    # 1. Create a file that should be ignored
    touch secret.key
    touch api.log

    # 2. Run git status
    git status
    # The files should NOT appear as "untracked files".
    # If they do, check your .gitignore pattern syntax.
    ```

**Pro Tip:** Use online templates! GitHub maintains excellent language/framework-specific `.gitignore` templates at [github.com/github/gitignore](https://github.com/github/gitignore).

### **2.6 Common Mistakes & How to Avoid Them**
*   **Mistake:** Committing directly without `git add` or committing thousands of changes in one giant commit.
    *   **Solution:** Use `git status` **constantly**. Stage (`git add`) related changes in small batches. **Commit often, in logical chunks** (e.g., one commit for a new feature, a separate commit for bug fix).
*   **Mistake:** Committing secrets or massive binary files because `.gitignore` was missing.
    *   **Solution:** **Create a `.gitignore` file as the FIRST thing in any new project.** Use a template. If you accidentally commit a secret, it's in history forever—you must rotate the secret immediately.

---

## **Module 3: Branching & Merging - The Superpower**

### **3.1 What is a Branch?**
*   A **parallel timeline** or a **divergent path** from the main history.
*   By default, you start on the `main` branch (historically `master`).
*   **Analogy:** You're writing a book (`main` branch). You want to try re-writing chapter 3 without messing up your current draft. You **create a new branch** called `rewrite-chapter-3` and work there. The original is safe.

### **3.2 Why Branch?**
1.  **Isolation:** Work on a new feature (`feature/new-payment`) without breaking the stable `main` code.
2.  **Collaboration:** Each developer can work on their own branch.
3.  **Experimentation:** Try a wild idea. If it fails, just delete the branch.

### **3.3 Branch Commands**
```bash
git branch                       # List all local branches (* indicates current)
git branch feature/new-login     # Create a new branch named 'feature/new-login'
git checkout feature/new-login   # SWITCH to the new branch
# OR (shorter, modern way):
git switch feature/new-login     # Switch to branch (preferred)
git switch -c feature/new-login  # Create AND switch in one command

git branch -d old-branch-name    # Delete a branch (if it's merged)
```

### **3.4 Merging: Bringing Timelines Together**
*   The process of integrating changes from one branch into another.
*   **Most common:** Merging a feature branch back into `main`.

**Scenario:** You finished the `feature/new-login` branch. Time to put it into the main project.
```bash
# 1. Switch to the branch you want to merge INTO (usually main).
git switch main

# 2. Get the latest version of main from the remote (GitHub).
git pull origin main

# 3. Merge your feature branch into main.
git merge feature/new-login
```
*   **Fast-Forward Merge:** If `main` hasn't changed since you branched, Git just moves the `main` pointer forward. (Clean and simple).
*   **3-Way Merge / Merge Commit:** If `main` *has* changed, Git creates a new **"merge commit"** that ties the two histories together. You may need to resolve **merge conflicts** (see below).

### **3.5 Merge Conflicts: The Inevitable Reality**
*   **What is it?** Git cannot automatically merge because the *same lines* of the *same file* were changed differently in both branches.
*   **Example:** You changed line 10 of `config.json` in your branch. Meanwhile, a teammate changed line 10 of `config.json` in `main` and merged it.
*   **Git's Response:** It marks the file as conflicted and stops. **You must manually decide what the correct code is.**

**Resolving a Conflict:**
1.  Git will mark the file:
    ```json
    <<<<<<< HEAD (Current Change on main)
    "api_url": "https://production.server.com"
    =======
    "api_url": "https://staging.testserver.com"
    >>>>>>> feature/new-login (Incoming Change)
    ```
2.  **You must:**
    *   Edit the file to keep the correct code (or a combination).
    *   **Remove** the conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`).
    *   Stage the resolved file (`git add config.json`).
    *   Complete the merge (`git commit`). Git will provide a default message.

### **3.6 Common Mistakes & How to Avoid Them**
*   **Mistake:** Working directly on the `main` branch.
    *   **Avoid:** **Always** create a new branch for any task, no matter how small.
*   **Mistake:** Letting your branch drift far from `main`, causing a huge, scary merge.
    *   **Avoid:** Regularly **merge `main` into your feature branch** (`git switch my-feature && git merge main`) to keep it up-to-date.
*   **Mistake:** Panicking over merge conflicts.
    *   **Avoid:** They are normal. Communicate with your teammate whose code you're conflicting with. Use a good editor/IDE (VS Code) which has visual conflict tools.

---

## **Module 4: Remotes, GitHub, and The Pull Request Workflow**

### **4.1 Remotes: Your Link to the Team**
*   A **remote** is a shared Git repository, usually on a server like GitHub.
*   `origin` is the default name for the remote you cloned from.
*   **Key Commands:**
    ```bash
    git remote -v                 # View your remotes (shows URLs)
    git push origin main          # Push your local `main` branch UP to GitHub
    git pull origin main          # Pull DOWN changes from GitHub's `main` to your local `main`
    # Pushing a new branch for the first time:
    git push -u origin feature/new-login  # The `-u` sets up tracking
    ```

### **4.2 The Standard Team Workflow (GitHub Flow)**
This is the **most common workflow** you will use daily.

**Step-by-Step:**
1.  **Start Fresh:** `git switch main && git pull origin main`
2.  **Create Branch:** `git switch -c feature/add-search-bar`
3.  **Do Your Work:** Code, stage, commit. Repeat.
    ```bash
    git add .
    git commit -m "Add search input component"
    git commit -m "Implement live search API call"
    ```
4.  **Push to GitHub:** `git push origin feature/add-search-bar`
5.  **Open a Pull Request (PR) on GitHub:**
    *   Go to your repo on GitHub. It will suggest creating a PR.
    *   **PR Title/Description:** Clearly explain *what* you did and *why*.
    *   **Request Reviewers:** Tag your teammates.
6.  **Collaborate & Review:**
    *   Teammates comment on specific lines of code.
    *   You can push more commits to the same branch to address feedback.
7.  **Approve & Merge:**
    *   After approvals, use the **"Merge Pull Request"** button on GitHub.
    *   This performs the `git merge` on the remote repo.
8.  **Clean Up:** Delete the feature branch on GitHub. Update your local main (`git switch main && git pull origin main`). Delete your local branch (`git branch -d feature/add-search-bar`).

### **4.3 Anatomy of a Good Pull Request**
*   **Descriptive Title:** `"Add user profile image upload"` not `"Frontend fixes"`.
*   **Template:** Many teams use PR templates. Fill them out.
*   **Linked Issue:** "Closes #45" (This will auto-close the related GitHub Issue).
*   **Screenshots/GIFs:** For UI changes, show it working.
*   **Small & Focused:** A PR changing 10 files is better than one changing 100. Reviewable.

### **4.4 Common Mistakes & How to Avoid Them**
*   **Mistake:** Creating a PR from a giant, messy branch with unrelated fixes.
    *   **Avoid:** **One feature/bugfix = One branch = One PR.**
*   **Mistake:** Not pulling the latest `main` before starting your branch.
    *   **Avoid:** **Always start from an up-to-date `main`.**
*   **Mistake:** Being defensive in PR reviews.
    *   **Avoid:** Reviews are about code, not you. The goal is a better *product*. Ask questions, learn.

---

## **Practice Exercises**

### **Exercise 0 (Module 0): Setup Verification**
1.  Verify Git is installed: `git --version`
2.  Configure your Git identity with name and email
3.  Create a Personal Access Token on GitHub
4.  Clone a test repo: `git clone https://github.com/octocat/Spoon-Knife.git`
5.  Delete the cloned repo: `rm -rf Spoon-Knife`

### **Exercise 1 (Module 2): First Repo**
1.  Create a new folder `git-practice`.
2.  Initialize a Git repo inside it.
3.  Create a `readme.txt` file with your name.
4.  Stage and commit it with the message "Add readme".
5.  Edit the file, add another line. Stage and commit this change separately.
6.  Run `git log --oneline` to see your two commits.

### **Exercise 2 (Module 2): .gitignore in Action**
1.  In your `git-practice` repo, create a `.gitignore` file.
2.  Add `*.tmp` and `logs/` to it.
3.  Create a file `test.tmp` and a folder `logs/` with a file inside.
4.  Run `git status`. Verify these files are not shown as untracked.
5.  Now create a file `important.txt`.
6.  Run `git status` again. You should only see `.gitignore` and `important.txt` as new files.

### **Exercise 3 (Module 3): Branching & Merging**
1.  In your practice repo, ensure you're on `main`.
2.  Create and switch to a branch called `add-story`.
3.  Create a file `story.txt`. Write the first line of a story. Commit.
4.  Switch back to `main`. Create a file `notes.txt`. Commit.
5.  Switch to `add-story`. Write the second line in `story.txt`. Commit.
6.  Merge `main` into your `add-story` branch. (This should be fast-forward).
7.  Switch to `main` and merge `add-story` into it.
8.  Use `git log --oneline --graph --all` to see the branch history.

### **Exercise 4 (Module 4): Simulated GitHub Flow**
1.  Create a **public** repository on GitHub called `practice-<yourname>`.
2.  Clone it to your local machine.
3.  Immediately create a `.gitignore` file for your language of choice (use a template).
4.  Locally, create a branch `add-instructions`.
5.  In the cloned repo, create an `INSTRUCTIONS.md` file with some steps.
6.  Commit and push the branch (`git push -u origin add-instructions`).
7.  On GitHub, open a Pull Request from your branch to `main`.
8.  Write a description and open the PR.
9.  **(If paired):** Review a partner's PR. Comment on a line.
10. Merge your own PR using the GitHub interface.
11. Locally, switch to `main` and run `git pull` to sync.

---

## **Key Takeaways / Cheat Sheet**

*   `git status` is your best friend.
*   **Branch Early, Branch Often.** Never work directly on `main`.
*   **Commit Often, in Logical Chunks.** Small commits = easier history.
*   **Write Good Messages.** Your future self will thank you.
*   **`.gitignore` is non-negotiable.** Create it first to keep secrets safe and your repo clean.
*   **Pull Request = Code Review + Discussion + Safe Merge.** It's the heart of teamwork.
*   **Merge conflicts are normal.** Don't panic, communicate, resolve.
*   **Authentication Matters:** Use PATs (HTTPS) or SSH keys to securely connect to GitHub.

**Next Steps:**
*   Learn `git stash` (temporarily shelve changes).
*   Learn `git diff` (see changes before staging).
*   Explore `git rebase` (alternative to merge, for cleaner history).
*   Explore GitHub Issues, Projects, and Actions.

**Remember:** Proficiency comes with daily practice. Use Git for *everything*, even your personal notes!
