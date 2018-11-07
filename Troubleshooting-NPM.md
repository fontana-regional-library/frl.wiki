[A list of common errors and what they mean](https://docs.npmjs.com/troubleshooting/common-errors)

Troubleshooting build errors can be tricky. We first should confirm that our versions of node and npm are sufficiently up to date, by checking `node -v` and `npm -v` respectively. Node is at version 11 and npm is in the 8s (I think). I'm running version 6. 

In the directory of the application you can then run `npm install` (or if you're on Mac, run it with super user privileges (`sudo npm install`). One trick on Windows, if you think _permissions_ might be an issue, is to close Git Bash and open it again with administrator privileges. 

After the packages are installed, running one of the npm scripts (like `npm run start`) hopefully work. If not, you can try clearing the npm cache.

```
npm cache clean --force
```

If that doesn't work, you can start from a clean slate by deleting all the node_modules, clearing the cache, and reinstalling with `npm install`

NPM is known to be frustrating, and it's easy to get flustered. A build sometimes fails because a dependency of one of our dependencies might have failed to install or had a bug,  and that's hard to determine. 

If other folks are having issues with the build, then there might be a missing package. If not, then we can try to pair program with one another and try to narrow it down.