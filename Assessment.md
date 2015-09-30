Total marks: 10

## Git - 4 marks

### Git Basics (1 mark)

* Create and clone repo on BitBucket. It should be named WDBV-[Firstname][Lastname].
* Your repo should contain your Sass work, below.
* Invite instructor (username: meriial) to be admin on your repo, create branch, commit changes and merge them into master branch

> Bonus Mark: Log in from home in the evening. Change your username to be something different like 'BillyAtHome', (but still use the same account), make a change, commit and push.

### Create and resolve a merge conflict (1 mark)

* Using branches, create a situation where merging the branches results in a conflict.
* Resolve the conflict. Say how you resolved the conflict in your commit message.

### Collaborate with a team (2 marks)

* Find a team of 3. Come up with a company name. (Imagine you are creating a startup. What is your startup name?)
* Create a single repo for the team. Name it WBDV-CompanyName.
* Make sure each team member has access to the repo
* Invite the instructor (username: meriial) to be an admin in the team.

Each team member should

* create a branch
* do work on the branch that contributes meaningfully to the overall product
* create a pull request
* comment on the other team members' pull requests

When finished, the team should accept and merge all their pull requests into the master branch.

> Do not delete your branches. I will be using them for evaluation.

## Sass - 4 marks

Compile SASS using 

Your sass files should be in a directory called 'sass' and they should compile into a single 'css/main.css' file.

### Nested rules (1 mark)

* Create two pages: index.html and whatever.html
* Set a body class of 'main' and 'whatever' respectively
* Other than these body classes, the pages should use the same classes, but should look distinct from each other.
* Nesting should not be more than 3-4 levels deep.

### Variables (1 mark)

* Create a _variables.scss file that contains properties that you want to be able to easily customize for your 'theme': colours and fonts

### Built-in function (1 mark)

* Using your colour variables from above, using a single colour hex value, generate a colour scheme using Sass's colour functions. Create $primaryColour, $primaryLight, $primaryDark and $accentColour variables, using them in your styles.

### Modularized Imports (1 mark)

* Break your styles into sensible separate files (header, tables, admin, whatever), and import them. Your primary scss file should consist only of imports.

> Bonus Mark: Import bootstrap-sass (using bower) and @import bootstrap in your scss so that you have a single css file to link to. Override some of bootstrap's variables (colours are the easiest). Use @extend to create a grid system without using any bootstrap-specific markup. (i.e. using semantic markup)

## Professionalism - 2 marks

* Commit your work regularly throughout the day. The instructor will periodically ask you to "commit your work now". The mark will be awarded if the commits are made and demonstrate work being done.
* Takes Initiative To Solve Problems (ask a question that describes your problem, what you have tried, and one option you have not yet tried)

> Bonus mark for extra care in the design of your pages.

## Summary

The final lab will produce 2 repositories. 

* One is your own.
* The other is your work with a team.

Both should demonstrate your Sass and Git skills.

## IT IS YOUR RESPONSIBILITY TO ENSURE THAT THE INSTRUCTOR HAS ACCESS TO YOUR REPOSITORIES *BEFORE* END-OF-DAY (3p.m.) WEDNESDAY.

## This is due by Friday Oct 2 at 11:30 pm.