**Note:** You must be a collaborator on the repo to deploy.

Deploying a new version of Neue to the [Bower](http://bower.io) package registry is simple. Merge your feature branch into `dev` as you normally would. When a milestone has been reached, you can use `grunt deploy:patch`, `grunt deploy:minor`, or `grunt deploy:major` to deploy a new version using [semantic versioning](http://semver.org).

Our client apps (such as the main website) pull in updates to Neue using Bower when they're built, based on the version they are targeting in their `bower.json`. In most cases, they'll be set to automatically bring in "patch" updates but require a manual version bump for more significant updates. 

# Troubleshooting

######Warning: Highest tag "2.8.3" is not lt "2.8.2". Use --force to continue.
Make sure you have pulled all remote changes before deploying. New deploys must be a higher version than any previous deploys. If all else fails, you can manually adjust the package version using `grunt bump --setversion=x.x.x`.


######Warning: There are unstaged changes. Use --force to continue.
Your repo must be "clean" in order to deploy. This means that all local changes must be committed or stashed.