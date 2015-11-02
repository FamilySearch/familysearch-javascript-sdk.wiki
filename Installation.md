#Step 2: Set Up Your Test Environment

1. Create a local project folder with the tutorial files in it.

  * Go to the Github [FamilySearch JavaScript SDK Tutorial project.](https://github.com/FamilySearch/javascript-sdk-tutorial-app)

    * If you have the [Git versioning system](http://git-scm.com/downloads) installed, you can use clone the project as follows:
      * Get the "HTTPS Clone URL" and copy it into the follow command to run from a console prompt at the location you want your project folder to reside.

      `git clone <http-tutorial-project-url>`

      A project folder is created that contains all the files needed for you to complete the tutorial.

    * If you do not have Git installed, you can download a zip files and extract the files into a project folder you create locally.

2. For this tutorial you will access a [node-static](https://github.com/cloudhead/node-static) server to process the tutorial.html file commands. Enable the node-static server.

  * Open a console and move to the project folder you just created.
  * Run the following two commands at the console prompt:
  ```
  npm install -g node-static
  static
  ```

##(Proceed to [Step 3](https://github.com/FamilySearch/familysearch-javascript-sdk/wiki/Tutorial) of the tutorial)