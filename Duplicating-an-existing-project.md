To start with, most projects don't need to be duplicated if you want to reuse it! If it's the newest version of `lsv-interactive`, you can just replace the `dataUri` variable in the HTML with a new data link.

---

It may happen that you want to duplicate a project to use it as a starting point for a new interactive. To do so, here is the guide how to do it using [InteliJ](https://www.jetbrains.com/idea/) (or WebStorm e.g.). Normally you use the fork option in GitHub for that task, but because we want to duplicate it in the same organization, this is unfortunately not possible, yet.

### Start.
Open InteliJ and choose the option to clone a repository from GitHub. When it's done, open it.

### Install dependencies
Open the terminal inside InteliJ and run `yarn install`

### Change Git remote.
We want to save this new, duplicated, project in a new repository. While the dependencies are installing we can go to the La Silla Vacía [GitHub organization](https://github.com/La-Silla-Vacia) and create a new repository with the name of your new project. Try to prevent using names as `my_project2`.
After the repository is created you can copy the repository URL GitHub gives you.

Go back to InteliJ, and choose from the top menu `VCS -> Git -> Remotes...`. Change the URL from `origin` to the URL  you just copied from the new repository. Press OK.

### Start the project.
The dependencies should almost be done with installing right now. When it's done, type in the terminal `yarn start` to start the live reloading and compiling of the project.

### Change the datasource.
You probably want to change the datasource. If it comes from a Spreadsheet, duplicate it and change the project name or url on the settings tab. Be sure this is unique, and preferable the same name as the project or article. Don't forget to click `Export to production -> Publish` when you're done.

Now open the `index.html` file in the root of your product, and look for the `dataUri` variable. Behind that, change the url for the new one. Also to keep the project understandable, change it in the `README.md`.
In older projects build on older versions of `lsv-interactive` you may find the `dataUri` inside a `config.js` file or maybe in the `base.js`.

### Save the changes and commit.
Now hit `cmd + k` on your keyboard to commit your changes to the new repository.

### Error on deploy?
If you get an error after running `yarn deploy`check if the `dist`directory exists. If not create it in the root directory.

### Change style and JavaScript dialects
If you have not done this already, open the preferences of InteliJ (`cmd + ,`) and go to `Languages and Frameworks -> Stylesheets`. Change the project CSS dialect to `PostCSS`. If you haven't changed the JavaScript dialect yet, you can also change it here. Go to `Languages and Frameworks -> Javascript` and change the language version to `React JSX`.

Now you should be ready to go!

