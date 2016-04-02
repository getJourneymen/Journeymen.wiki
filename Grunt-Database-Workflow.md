# Grunt Workflow

## Getting Grunt and Node Modules Set-Up

1. In root directory run cmd "npm install"
2. Then run cmd "npm install --dev-g" (This will install grunt dependencies and nodemon globally. Not completely sure this command works. If it doesn't then take a look at the package.json and install the devDependencies manually with the -g flag.

## Grunt Commands

### "grunt"
Running this command will run jshint on both the client and and server js files. Then it will initialize the postgres database.