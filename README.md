# practice
7.  Create and Verify Git Tag

  
S1: Check commit history.

git log --oneline

S2. Create annotated tag.

git tag -a v1.0 -m "Version 1.0"

S3. List tags.

git tag

S4. Verify tag details.

git show v1.0

S5. Push tag to GitHub (if required).

git push origin v1.0






8. Display Five Recent Commits
   

S1.Display commit history.

git log

S2: Display five recent commits.

git log -5

S3.Display in one-line format.

git log --oneline -5

S4. Display commit graph.

git log --graph --oneline






9. Git cherry-pick
    

S1: List branches.

git branch

S2: Switch to source branch

git switch feature

S3. Find commit ID

git log --oneline

S4.Switch to target branch.

git switch main

S5.Cherry-pick the selected commit.

git cherry-pick COMMIT_ID

S6. Verify changes.

git status
git log --oneline --all --graph

If conflicts occur
git add filename
git cherry-pick --continue

To cancel
git cherry-pick --abort







10.Git show


S1.Display commit history.

git log --oneline

S2.Select commit Id 
S3.Display commit details

git show COMMIT_ID

S4.Display summary of changed files.

git show --stat COMMIT_ID

S5.Display only filenames changed.

git show --name-only COMMIT_ID







11.Git blame


S1.Display contributor summary.

git shortlog -s -n

S2.Display commits by a particular author.

git log --author="Author Name"

S3.Display who modified each line of a file.

git blame filename

S4.Display author names from commit history.

git log --format="%an"










12.Git revert


S1.Display commit history.

git log --oneline

S2.Select the commit you want to undo.
S3.Inspect that commit.

git show COMMIT_ID

S4.Revert selected commit

git revert COMMIT_ID

S5.If an editor opens, save and close it to complete the revert.
S6.Check status

git status

S6.Verify the new revert commit.

git log --oneline

S7.Inspect the revert commit if needed.

git show REVERT_COMMIT_ID

