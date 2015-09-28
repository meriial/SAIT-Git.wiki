Total marks: 10

## Git - 4 marks

### Git Basics (1 mark)

* Create and clone repo on BitBucket. It should be named WDBV-[Firstname][Lastname].
* Invite instructor (username: meriial) to be admin on your repo, create branch, commit changes and merge them into master branch

> Bonus Mark: Log in from home in the evening. Change your username to be something different like 'BillyAtHome', (but still use the same account), make a change, commit and push.

### Create and resolve a merge conflict (1 mark)

* Using branches, create a situation where merging the branches results in a conflict.
* Resolve the conflict.

### Collaborate with a team (2 marks)

* Find a team of 2-3. Come up with a company name. (Imagine you are creating a startup. What is your startup name?)
* Create a single repo for the team. Name it WBDV-CompanyName.
* Make sure each team member has access to the repo
* Invite the instructor (username: meriial) to be an admin in the team.

Each team member should

* create a branch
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

* Using your colour variables from above, using a single colour hex value, generate a colour scheme using Sass's colour functions

### Modularized Imports (1 mark)

* Break your styles into sensible separate files (header, tables, admin, whatever), and import them. Your primary scss file should consist only of imports.

* Import bootstrap-sass (using bower) and @include bootstrap in your scss so that you have a single css file to link to. Override some of bootstrap's variables (colours are the easiest). Use @extend to create a grid system without using any bootstrap-specific markup.

## Professionalism - 2 marks

* Punctual
* Takes Initiative To Solve Problems (ask a question that describes your problem, what you have tried, and one option you have not yet tried)