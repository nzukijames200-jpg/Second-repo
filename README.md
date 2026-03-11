# Second Repository

This is my second repository pushed to my local setup

# Steps to be taken.
Setting up a new repository is the first step to getting your code off your local machine and into the cloud. You can do this starting from GitHub or from your terminal.

# Method 1: Starting from the GitHub Website (Recommended)
This is the easiest way to ensure your repo is initialized with a README or a License.
1. **Log in** to your GitHub account.
2. Click the **+** icon in the top-right corner and select **New repository**.
3. **Name your repo:** Keep it short and use hyphens (e.g., `second-repo`).
4. **Public vs. Private:** * **Public:** Anyone can see your code.
* **Private:** Only you (and people you invite) can see it.

5. **Initialize:** Check "Add a README file" if you want a starting point.
6. Click **Create repository**.

# Method 2: Connecting a Local Folder (Terminal)
If you already have code on your computer and want to "push" it to a brand-new GitHub repo, follow these steps after creating the repo on GitHub (without initializing it with a README):

1. **Initialize Git locally:**
```bash
git init

```
2. **Add your files:**
```bash
git add .
git commit -m "Initial commit"
```
3. **Link to GitHub:**
Copy the "Remote URL" from your new GitHub repo page and run:
```bash
git remote add origin https://github.com/username/repo-name.git

```
4. **Push your code:**
```bash
git branch -M main
git push -u origin main
```

### Comparison of Connection Protocols
When you add a repo, GitHub will ask if you want to use **HTTPS** or **SSH**.

| **HTTPS** | Easy; uses your GitHub username/password (or Personal Access Token). | Good for beginners. |
| **SSH** | Requires generating a "Key Pair" on your computer. | More secure; no need to type passwords after setup. |
