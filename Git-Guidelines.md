# Introduction 

  If we follow a good git semantic history, fast forward, the path to help in the project will be easily.

- [Semantic Commits](#Semantic-Commits)
- [Branches](#Branches)

- ## Semantic Commits

  When you want to push some commits to our remote repository, you will need to follow some guidelines here .... 
  For example, if you are adding a new user(the final user) feature, the commit *shall* begin with the prefix: `feat: Brief Description #issueId` 
  Basically, we have a regex that validates the commit(pre-push hook).    
  The regex is: `^((feat|fix): .*#[0-9]+\n\n.+)|^((chore|test|refactor): .+)`
 
  A feature or a fix, **shall** contain the description of the new user feature or, the fix.

- ## Branches

  The branches must be deleted as soon as they reach the default branch(main).   
  There are some rules that should be followed, if the branch contains commits of a new user feature, the same branch **shall** not have commits from other things that do not relate to this *new feature*.   
  The commits must follow a well described history. 
