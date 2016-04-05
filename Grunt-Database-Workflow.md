# Grunt Workflow

## Getting Grunt and Node Modules Set-Up

1. In root directory run cmd "npm install"
2. Then run cmd "sudo npm install --dev-g" (This will install grunt dependencies and nodemon globally. Not completely sure this command works. If it doesn't then take a look at the package.json and install the devDependencies manually with the -g flag.

## Grunt Commands

### "grunt startdb"
Running this command will run jshint on both the client and server js files. Then it will initialize and then start running the database. This command will probably only need to be done at the very beginning of the workflowand you can forget about it.

### "grunt seeddb"
Running this command will also run jshint again on client and server files. It then creates a database, initializes the schemas and seeds the database with dummy info so that we can test.

### "grunt dropdb"
This command is used if you have to make a change to the schema or seed the database with new dummy info. It basically removes the database. Run this command and then run "grunt seeddb" to refresh the database.