## Installation

### Git
To begin with, you should fork the repo under your own username and then create a branch called "develop" from that.
This is your own repo where you will push code you work on (unless you create additional feature branches off of this)
Once your chosen development environment is prepared, you will need to get the repo to your machine as follows:

1. `git clone git@github.com:<yourusername>/project_unify.git`
2. Add an upstream remote to the main Unify repo: `git remote add upstream https://github.com/AgileVentures/project_unify` for when you want to pull in code from there.
3. Switch to the develop branch: `git branch develop`
4. Pull the code down from the remote repo: `git pull origin develop`
5. It is always good practise to ensure you have the latest code from the main repo's develop branch incase your own is not up to date, so `git pull upstream develop`
6. Now install all the gems with `bundle install --without production`
7. Make sure all the tests are passing: `bundle exec rake`
8. Make sure all the tests are passing: `vu

### Setup on c9.io
1. Create a new workspace using the "Custom" template and let c9 create your instance.
2. postgres is already installed in all c9 instances, but you have to start it: `sudo service postgresql start`
3. You need to set up the user "postgres": `sudo sudo -u postgres psql` which takes you into a psql command prompt
3. 1. `\password postgres`
3. 2. (enter your new password twice)
3. 3. `\q` to quit back to the command prompt
bundle exec rake db:prepare:test
2. Add an upstream remote to the main Unify repo: `git remote add upstream https://github.com/AgileVentures/project_unify`
2. Switch to the develop branch: `git branch develop`
3. Pull the code down: `git pull origin develop`