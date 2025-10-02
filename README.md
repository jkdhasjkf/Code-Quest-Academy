# Code-Quest-Academy
so its a website that will help people learn how to code

## Connecting Visual Studio to GitHub

This repository is now configured for Visual Studio and GitHub integration. Follow these steps to connect your Visual Studio project to this GitHub repository:

### Method 1: Clone Repository in Visual Studio (Recommended)

1. **Open Visual Studio**
2. Click on **"Clone a repository"** on the start window (or go to **Git > Clone Repository**)
3. Enter the repository URL: `https://github.com/jkdhasjkf/Code-Quest-Academy`
4. Choose a local path where you want to clone the repository
5. Click **"Clone"**
6. Once cloned, you can create a new project in this folder or add existing project files

### Method 2: Add Existing Local Project to This Repository

If you already have a Visual Studio project on your computer:

1. **Clone this repository** to your local machine:
   ```bash
   git clone https://github.com/jkdhasjkf/Code-Quest-Academy.git
   ```

2. **Copy your Visual Studio project files** (`.sln`, `.csproj`, source files, etc.) into the cloned repository folder

3. **Open the solution in Visual Studio**

4. **Stage and commit your changes**:
   - Go to **View > Git Changes** (or **Team Explorer > Changes**)
   - Review the files to be committed
   - Enter a commit message (e.g., "Add Visual Studio project files")
   - Click **"Commit All"**
   - Click **"Push"** to upload your changes to GitHub

### Method 3: Connect Existing Project to This Repository

If you have an existing Visual Studio project and want to connect it to this GitHub repository:

1. **Open your project in Visual Studio**

2. **Initialize Git** (if not already initialized):
   - Go to **Git > Create Git Repository**
   - Or go to **View > Git Changes** and click **"Create Git Repository"**

3. **Add the remote repository**:
   - Open **Git Changes** window
   - Click on the settings/gear icon or use **Git > Settings**
   - Go to **Git Repository Settings > Remotes**
   - Add remote with name `origin` and URL: `https://github.com/jkdhasjkf/Code-Quest-Academy`
   
   Or use the command line in the project directory:
   ```bash
   git remote add origin https://github.com/jkdhasjkf/Code-Quest-Academy
   git branch -M main
   git pull origin main --allow-unrelated-histories
   git push -u origin main
   ```

### What's Included

This repository now includes:

- **.gitignore**: Configured to ignore Visual Studio temporary files, build outputs, and user-specific settings
- **.gitattributes**: Configured for proper line ending handling and merge behavior for Visual Studio files

### Using GitHub Features in Visual Studio

Once connected, you can use these features directly in Visual Studio:

- **View > Git Changes**: Stage, commit, and push changes
- **View > Git Repository**: View branches, history, and manage remotes
- **Git > Manage Branches**: Create, merge, and switch branches
- **Git > Fetch/Pull/Push**: Sync with GitHub
- **View > GitHub**: Access pull requests, issues, and other GitHub features (requires GitHub extension)

### GitHub Extension for Visual Studio

For enhanced GitHub integration:

1. Install the **GitHub Extension for Visual Studio** from:
   - **Extensions > Manage Extensions**
   - Search for "GitHub Extension for Visual Studio"
   - Install and restart Visual Studio

2. **Sign in to GitHub**:
   - Go to **View > GitHub**
   - Click **"Sign in"** and authenticate with your GitHub account

### Need Help?

- [Visual Studio Git documentation](https://docs.microsoft.com/en-us/visualstudio/version-control/)
- [GitHub for Visual Studio](https://visualstudio.github.com/)
- [Git documentation](https://git-scm.com/doc)
