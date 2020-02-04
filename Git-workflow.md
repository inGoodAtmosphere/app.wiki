Branch master is designed for stable version. Use only when you have tested and confirmed version. \
Develop is a branch which contain developer version. There are the latest features. \
Branch deploy is a branch contains deployed version of app. Temporary is a version which is deployed on gh-pages \

***

**Workflow**
1. When you have a task to do you have to make sure you're on develop branch.
2. Checkout to new branch named as your task/feature
3. Make your job
4. Don't push your branch on github (Only in special cases e.g. when you want to continue work on another device)
5. Use `git rebase develop` being on your feature branch 
6. When you solved all conflicts checkout to develop and merge with your feature branch
7. Push develop
