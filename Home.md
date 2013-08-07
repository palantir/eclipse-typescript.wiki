## Using

* I've installed the plugin and configured the TypeScript builder, but no JS output is generated when I build!
   How do I diagnose what is wrong?

## Developing

### Tools
* [Eclipse](http://www.eclipse.org/downloads/) (standard distribution)
* [Eclipse Checkstyle plug-in](http://eclipse-cs.sourceforge.net/)
* [Eclipse FindBugs plug-in](http://findbugs.sourceforge.net/)
* [Grunt](http://gruntjs.com/)
* [Maven](http://maven.apache.org/)
* [Node.js](http://nodejs.org/)

### Initial Setup
    git clone git@github.com:palantir/eclipse-typescript.git
    git submodule init
    git submodule update
    npm install

### Debugging
* Run `grunt` (the first time and each time there are TypeScript changes)
* Right-click on the TypeScript project and select Debug As -> Eclipse Application

### Building the Eclipse Update Site
    grunt
    mvn clean install
The update site will be in com.palantir.typescript.p2updatesite/target/repository.

### Contributing
* Ensure there are no warnings/errors in Eclipse (with Checkstyle and FindBugs installed)
* Ensure the Grunt and Maven builds succeed
* Submit a pull request