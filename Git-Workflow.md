# Git Workflow Step By Step Conventions:

1. Fork the main repository (git-brunching) and make a local clone by doing the following:
> 
# 1. Clone your fork of the repo into the current directory
git clone https://github.com/<github-username>/git-brunching

# 2. Navigate to the your cloned directory
cd <repo-name>

# 3. Assign the original repo to remote (name it "upstream")
git remote add upstream https://github.com/SE701Group3/git-brunching

# 4. Check that you've correctly assigned 'upstream'
git remote -v  
> 
2. Update your local repository master with the most recent code from the main repository.
