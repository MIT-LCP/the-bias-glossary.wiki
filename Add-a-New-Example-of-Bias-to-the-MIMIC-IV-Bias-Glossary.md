
# How to Update The Bias Glossary

This page provides guidance on how to contribute updates to the Bias Glossary by using a Pull Request (PR) workflow. This process ensures that changes are reviewed and approved in a structured manner, maintaining the quality and accuracy of the glossary.

## Contents

1. <a href="#Workflow">Pull Request Worflow</a>
1. <a href="#PullRequest">Creating a New Pull Request</a>
1. <a href="#NewIssue">Creating a New Issue</a>

<a name='Workflow'/>

## Pull Request Workflow

<p align="center">
  <img src="images/PR_workflow1.png" width="70%" height="70%">
</p>

Contributing to the Bias Glossary involves a series of steps managed through GitHub's Pull Request workflow. This ensures that all contributions are reviewed for accuracy and relevance before they are merged. Here is an overview of the process:

<a name='PullRequest'/>

## Creating a New Pull Request 👨‍💻


### Step 1: Clone the Wiki Locally
Open a terminal and run the following command:

    $ git clone https://github.com/MIT-LCP/the-bias-glossary.wiki.git

This command will create a directory called `the-bias-glossary.wiki` containing all the files for the wiki.


### Step 2: Create a Branch for Your Changes
It's good practice to make changes on a new branch. For this example, let's name the branch `input/pulse-oxymeter-bias`:

    $ git switch -c input/pulse-oxymeter-bias


### Step 3: Make Your Changes
Edit the wiki pages as needed. Make sure to test your changes locally to ensure they work as expected.


### Step 4: Commit Your Changes
After making your changes, commit them to your branch:

    $ git add .
    $ git commit -m "Add bias information for pulse oxymeters"


### Step 5: Push Your Changes to GitHub
Push the changes from your local branch to the remote repository on GitHub:

    $ git push -u origin input/pulse-oxymeter-bias


### Step 6: Create a Pull Request
Navigate to the repository on GitHub. GitHub will automatically detect the new branch and may display a prompt to create a pull request. If it doesn’t, you can manually go to the "Pull Requests" tab and hit "New pull request".

Select `input/pulse-oxymeter-bias` as the "compare" branch and ensure it's comparing against the main branch (often `master` or `main`).


### Step 7: Submit the Pull Request 🚀
Fill in the details of the pull request, explaining the changes you made. Then, submit the pull request. This notifies project maintainers to review the changes.

Once reviewed and merged, your changes will be incorporated into the main wiki repository.

<a name='NewIssue'/>

## Creating a "New issue"

The Bias Glossary should be accessible to more than just those who can create pull requests directly on the GitHub platform. To facilitate contributions from researchers who wish to suggest new additions to the bias glossary, we've established an alternative workflow. Suggestions can be submitted as "Issues." Once an issue is posted, it can be "adopted" by someone in the community who will then work on creating a corresponding pull request. Here's how you can create a new Issue:


### Step 1: Access the "New Issue" form

Navigate to the "Issues" tab at the top of the Git Repository, and click on "New Issue" located at the upper right corner. This action will open a form.

### Step 2: Add a Label

In the right sidebar, add the label: "New Bias".

### Step 2: Fill in the form

- Add a title that includes a brief description of your suggested bias.
- Add a detailed description that includes all relevant information for the new entry, following the structure outlined in the "[Bias Glossary Contribution Guide](https://github.com/MIT-LCP/the-bias-glossary/wiki/Bias-Glossary-Contribution-Guide)".
- Please include any relevant images, coding notebooks, or references that support your suggestion.

### Step 2: Submit the form

Simply click the "Submit new issue" button. It's as simple as that!



 