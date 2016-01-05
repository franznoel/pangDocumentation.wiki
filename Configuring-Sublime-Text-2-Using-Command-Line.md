Here's how to install Sublime Text 2 in Mac.

1. Install Sublime Text 2.
2. Run the command `mkdir ~/bin` to create the directory
3. Run the command 

    `ln -s "/Applications/Sublime Text 2.app/Contents/SharedSupport/bin/subl" ~/bin/subl`

4. Run `vi .bash_profile` to add configuration for the bash profile.
5. Copy and paste `export PATH=~/bin:$PATH`.
6. Open and close the terminal from the dock.

Now you can run `subl file.ext` in the Terminal.