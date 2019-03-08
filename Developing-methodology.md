1.   Pick a user story from the 'Ready' column in Zube for the appropriate sprint in the Sprint board
2.   Pull the latest develop branch.
3.   Start a new feature branch for the task(s) or user story. (`feature/id-{cardId}-name-of-functionality`)
4.   Work on task. If task takes longer, regularly merge develop into your branch.
5.   Once feature is finished, create JAR file by running the maven package command in IntelliJ IDEA.
6.   Update and test Docker configuration with Travis-CI.
7.   Update feature branch with develop to ensure feature is up-to-date.
8.   Check feature branch still works.
9.   Merge feature branch into develop.
10.  Merge develop branch into release and create release.
11.  Merge release into master and develop.

