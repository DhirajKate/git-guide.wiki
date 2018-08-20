# A step by step guide on preparing and submitting a pull request

> Consider the main project git repository is **https://github.com/sample-user/sample-repository.git**. We will call this repository as **Upstream**

1. Fork the project. This will create fork at your workspace. in my case it would be created at below location.
   > https://github.com/DhirajKate/sample-repository.git. We will call this repository as **origin**

2. Next step is to clone origin to local machine. Below are the steps defined for cloning origin.
   ```bash
   # Clone your fork of the repo into the current directory
   git clone https://github.com/DhirajKate/sample-repository.git
   # Navigate to the newly cloned directory
   cd sample-repository
   # Assign the original repo to a remote called "upstream"
   git remote add upstream https://github.com/sample-user/sample-repository.git
   ```
   > we will call this local repository as a **local**


3. Now make sure local/master, origin/master and upstream/master is in sync. For this it is better to get code from 
   upstream and pushed to origin
   ```bash
   git pull upstream master
   git push -f origin master
   ```

4. I advise not to work directly in local master branch, because master must be always in sync with upstream/master and 
   origin/master. So create a new branch
    ```bash
   git checkout -b working-branch
   ```

5. Now do your change and commit it to working-branch.
   Commit your changes in logical chunks. For any Git project, some good rules
   for commit messages are
   * the first line is commit summary, 50 characters or less,
   * followed by an empty line
   * followed by an explanation of the commit, wrapped to 72 characters.

   See [a note about git commit messages](http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html)
   for more.

6. Push the code to origin/working-branch
   ```bash
   git push -u origin working-branch
   ```
7. Now to open a pull request to merge your code in upstream/master, Press the new pull request button.

8. It will check for any conflicts in your pull request. If there are some code with conflicts, please merge latest 
   upstream/master to local/working-branch , resolve the conflicts and then push code to origin/working-branch.

9. Please provide meaningful and brief title to your pull request as below.
   [**R+M]:Title of the pull request **

   You can follow below conventions.
     * **R+M** -> Review and Merge
     * **R** -> Review but do not merge
     * **WIP** -> Work In Progress(Reviewer can review the pull request but pull request is not ready to merge yet)
     * **H** -> Hold on pull request. Pull request is put on hold because of some reasons.
   _It is not a mandatory to follow this practice but it helps a lot for reviewer to take a action on pull request._

10.Add description to your pull request having below points
   * Add details about functional change
   * Add details about technical change(If your commit messages are in logical chunk with proper commit message then you 
     can avoid this step)
   * Add link to requirement document or user story. 
   You can add more points as per your requirement in pull request.

11.Now press the create pull request button to raise pull request in upstream/master. 


