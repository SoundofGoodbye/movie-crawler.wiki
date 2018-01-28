1) Download NodeJS for your current operation system from [NodeJSDownload](https://nodejs.org/en/download/)
2) Run downloaded installer to install NodeJS. This will also install npm package manager.
3) Check if node installed properly by runing node --version in cmd.
4) Download ruby from [here](https://rubyinstaller.org/downloads/) (needed for sass) and install it.
Make sure to select "Add Ruby executables to your PATH". Skip installion of MSYS2 at the end.
5) Install SASS -> open cmd as administrator. Navigate to front end project. Run gem install sass.
If you get error message `Error installing sass:
        The last version of ffi (< 2, >= 0.5.0) to support your Ruby & RubyGems was 1.9.18. Try installing it with `gem install ffi -v 1.9.18` and then running the current command again
        ffi requires Ruby version < 2.5, >= 2.0. The current ruby version is 2.5.0.`
Try running `gem install ffi -f`
6) Once you have Node.js installed on your machine, navigate to front end project {project-root}/MovieCatalogFrontend and run **npm init**. The prompt will present you with a series of questions, most of which are pre-filled with an educated guess at what the answer might be, so feel free to just keep hitting the Enter key. It will finish off by asking if you’re happy with what it’s going to generate, just type yes.
If npm is not found either add it to system PATH variable or navigate to nodejs installer directory. (C:\Program Files\nodejs by default).
If installing fails run from administrator console.
7) Run npm install
8) Run npm install -g nodemon ( nodemon is a utility that will monitor for any changes in your source and automatically restart your server)
9) Start project by typing node server.js

