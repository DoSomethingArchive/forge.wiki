**Note:** You must be a collaborator on the repo to deploy.

Deploying a new version of Neue to the [Bower](http://bower.io) package registry is simple. Merge your feature branch into `dev` as you normally would. When a milestone has been reached, you can use `grunt bump:minor` to increment the package version, or alternatively use `grunt bump --setversion=x.x.x` to set a version manually. If you making a small update or bug fix, you can use `grunt bump:patch` to increment the patch version.

When you are ready to deploy, rebase master against dev by running `git checkout master && git rebase dev`. This will bring the master branch up-to-date with the dev branch. You can now run `grunt deploy` from the master branch to deploy a new version. If all goes well, this should run without any errors. If you encounter any problems, the deploy process will halt and throw an error. You should be able to fix the problem and run another `grunt deploy` to restart the process.

# Troubleshooting

######"Fatal error: Only 'master' branch is allowed, and you're on 'new-deploy' branch."
You need to be on the master branch to deploy. Make sure you merge your changes into master and run `git checkout master` before deploying.


######Warning: Highest tag "2.8.3" is not lt "2.8.2". Use --force to continue.
Make sure you bump the version number before deploying. New deploys must be a higher version than any previous deploys. You can do this by running `grunt bump:minor` or `grunt bump:patch` to increment the package version, or alternatively by using `grunt bump --setversion=x.x.x` to set a version manually.


######Warning: There are unstaged changes. Use --force to continue.
Your repo must be "clean" in order to deploy. This means that all local changes must be committed or stashed.