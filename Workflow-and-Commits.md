# How to work an issue:
1. Fork the repo and clone it locally.
2. Set upstream like this: git remote add upstream https://github.com/bike-md/bike_md
3. Set origin: git remote add origin <your forked repo URL> 
2. Get a local version of BikeMD running. Step by step guide [here](https://github.com/bike-md/bike_md/wiki/Build-BikeMD-Locally)
3. Create your own branch with a name that matches the issue's title. Do not make changes to master.
4. Perform work
5. Write clear comments in your code that explain what you are doing and why. Coding standards coming soon!
6. If you have more than one commit, squash them into a single commit with a clear commit message that states: What you changed, what files you changed, and the issue number it closes. 
7. Push the changes to your fork, and then fetch upstream.
8. Rebase: git rebase upstream/master.