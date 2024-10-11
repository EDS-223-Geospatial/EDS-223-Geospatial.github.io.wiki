Changing the remote branch that a local branch is tracking is a great approach if you have several local files that you have edited in a different branch than you intended to be in. You don’t need to copy and paste all the files into the right branch before pushing them to the remote. Instead do the following:

- `git branch -vv` outputs all the branches you have locally and the remote branch that they are tracking. By default, of course, this is the branch in remote with the same name.
<img width="1359" alt="image" src="https://github.com/user-attachments/assets/598dee3a-5ad5-4dcf-9815-9ab09ea6fe14">

- For example, I am in branch `cohen-testing` and actually want to push my files to `cohen-testing-2`. I change the upstream tracking branch with `git branch cohen-testing --set-upstream-to origin/cohen-testing-2` . The output confirms I did what I wanted.
![set-upstream](https://github.com/user-attachments/assets/9e9bc5e6-63b1-4afa-bf2b-37e387552d73)

- you can run `git branch -vv` again to check the tracking branch:
![git_branch_-vv](https://github.com/user-attachments/assets/2edc6421-20c6-4701-ac61-94f995ed72d8)

- Push the commits to the new branch with `git push origin HEAD:cohen-testing-2`. If you just run `git push`, git detects that you are tracking a different branch, and it’s very helpful and warns you “are you actually trying to push to a branch with a different name? If so, run `git push origin HEAD:cohen-testing-2`". This is a safety step because it is uncommon to push to a differently named branch, but it does not cause conflicts. You can always switch the upstream back to the same named branch after this is done.
![push](https://github.com/user-attachments/assets/c928d284-c75d-42f6-8b7c-1fa5fdd7dbee)
