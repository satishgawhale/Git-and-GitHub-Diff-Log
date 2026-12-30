# Git Diff and Git History(Log)
What is git diff?
git diff compares changes between different versions of files. 
git diff compares your working directory against the staging area. It doesn't show changes already staged.
Let's modify README.md.
Execute:
echo "Learning Git commands" >> README.md
Important:
•	> overwrites existing content.
•	>> appends new content.
Now display the file:
cat README.md
Expected output:
# My First Git Project
Learning Git commands
git diff
Expected output will look similar to:
diff --git a/README.md b/README.md
index ...
--- a/README.md
+++ b/README.md
@@ ...
+Learning Git commands
Understand the symbols:
Symbol	Meaning
+	Added line
-	Removed line
---	Original file
+++	Modified file
@@	Location of changes
In this example, Git identified one newly added line.
5. Understand git diff with staging
Now execute:
git add README.md
Run:
git diff
Output:
No output
Why?
Because the modification is now staged. The working directory and staging area have no differences.
Now execute:
git diff --staged
You should see:
+Learning Git commands
Difference:
Command	Comparison
git diff	Working directory vs staging area
git diff --staged	Staging area vs latest commit
git diff HEAD	Working directory vs latest commit
This distinction is very important in interviews.
Commit the changes
Now commit the staged changes:
git commit -m "Update README with Git learning notes"
Expected output:
[main abc1234] Update README with Git learning notes
 1 file changed
Your repository now has two commits.

Understand git log and git show
Command	Purpose
git log	Full commit history
git log --oneline	Compact commit history
git log --oneline --graph	visualize how branches and commits relate to each other.
git show	Show details of a commit

Understand HEAD in Git
HEAD represents your current position in Git history, usually pointing to the current branch's latest commit.
git log -1
Or:
git rev-parse HEAD
The second command displays the full commit hash.
14. Interview questions
Q1. What is git diff?
It compares changes between the working directory, staging area, and commits.
Q2. Difference between git diff and git diff --staged?
git diff shows unstaged changes; git diff --staged shows staged changes compared with the latest commit.
Q3. What is HEAD?
HEAD represents the current position in Git history, usually the latest commit on the checked-out branch.
Q4. What is the difference between git log and git show?
git log displays commit history, whereas git show displays detailed information about a specific commit.
Q5. What is a commit hash?
A unique identifier generated for a Git commit, typically represented by a SHA-1 hash in standard Git repositories.
