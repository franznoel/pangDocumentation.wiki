This is a tutorial how to install NodeJS, Foundation, Firebase and Marionettejs.

## Install NodeJS
Make sure to install NodeJS in your computer. Then, run: 

    sudo npm install npm -g 

Set the following directory to your ownership by running `sudo chown -R owner.name <directory>`:
- /usr/local/lib/node_modules/
- /usr/local/bin/
- /usr/local/share/

Then, follow these steps:

1. Create a directory using the command mkdir `~/npm-global`
1. Configure npm to set the directory using the following command `npm config set prefix ~/npm-global/`
1. Create a file named `~/.profile` and add the path `export PATH=~/npm-global/bin:$PATH`
1. Type `reset` in the terminal

## Install Foundation

Follow these steps:

1. Install Foundation command line in npm using `npm install -g foundation-cli`
1. Go to `~/Github` directory and run `foundation new`. Then, choose "A site" as the installation
1. Enter your site name (You may choose Site next), and choose ZURB Template
1. Change directory `~/Github/your-web-app`

## Install Firebase

Follow these steps:

1. Install firebase command line using `npm install -g firebase-tools`
1. Run `firebase init` and enter `your-web-app` name.
1. Run `npm start`, and it will populate the `dist` folder with your site.
1. Choose `dist` as your main directory for Firebase.
1. Install a local server using `npm install -g serve`.
1. Run `serve dist` to indicate that you're referring to the Foundation compiled site.
1. Try to access Firebase in your localhost. For example, `localhost:3000`.

## Deployment

1. Run `firebase deploy`
2. Run `firebase open` to open your site automatically.


## Install Marionettejs
Coming soon.
