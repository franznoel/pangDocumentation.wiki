Working with package managers makes it easier for developers to install dependencies of the usable code. Most of the package managers have command lines, and some of them also have user-interfaces. Here are list of package managers, which explains some details about what packages are for and why use them:

# Node.js and using npm
Install Node.js first before using **npm**. Node uses custom packages built by developers for Node. Unless Node platform is installed on Apache server or Google App Engine, using Node packages in your website can become an option. Node platform wouldn't run on statically served sites.

`npm` is the root command for getting the packages from Node Package Manager server. Without using Node, but just using its packages, there are ways to reuse the Node packages and compile them (using Grunt or Gulp).

To grab the packages automatically without installing the dependencies one by one, you may configure **package.json** to list all dependencies, and run `npm install` on the command line. Otherwise, running `npm install -g package-name` will allow you to install specific packages along with its dependencies (wherein the developers who uploaded their packages to the Node Package Manager server have pre-created the package.json to install other dependencies automatically).