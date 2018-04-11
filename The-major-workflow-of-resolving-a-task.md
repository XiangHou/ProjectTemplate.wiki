1. Creating a task with issue ticket on GitHub. (Execute person: PM)
1. Assigning the task to the assignee. (Execute person: PM)
   * Notice: Assignee could find it on backlog column in ZenHub tag of GitHub.
1. The corresponding assignee resolves it. (Execute person: Assignee)
    1. Drag the task on [In Process] tag.
    1. The question about task requirement will be discussed in the comment on issue ticket.
       * Notice: Should input @github-name in the front of the message to the person who you would like to get the answer from.
    1. The cost of the task should be commented in the task.
    1. Assignee creates a new branch in the local project, and add Behavior-Driven Unit Test code in this branch.
       * Notice: New branch should be checked out from the development branch, branch name should be the number of issue ticket on GitHub(example: issue_xxxx).
       * Notice: The Behavior-Driven Test code should be created at first, then send URL of the pull request to PM.
       * Notice: Please relates the pull request to corresponding task(issue ticket).
    1. Assignee updates the functional codes and the Unit Test Code which corresponding the function in the pull request if there is no problem in Behavior-Driven test code from PM.
    1. It should be ensured that all Test codes will be passed in the local environment before commit code.
    1. Please wait for the CircileCI test result. There is no problem with the result of CI then go ahead the next step.
    1. Set reviewer for the pull request. And drag the task in [Review/QA] column in ZenHub tag in GitHub.
    1. Assignee updates the PR if there is any problem needs to be fixed.
    1. Assignee notices PM that task is finished when the reviewer approves the pull request and there is no problem with the result of CI. And leaves the finish date and cost as a comment.

1. Merge the pull request and close the issue, drag the task in [done] column in board tag of GitHub. (Execute person: PM)