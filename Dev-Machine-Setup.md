<br>

## 1. Set Up Dotfiles and System Config

1. Now that we're on Big Sur, the very first thing you need to do is switch which shell is being used. Run `chsh -s /bin/bash`, then close all Terminal windows and reboot. Then reopen Terminal, and verify that it says `bash` and not `zsh` in the title bar of your Terminal window.

1. Next, install Homebrew: https://brew.sh

1. Next, install all our [CLI tools](cli-notes)

1. AFTER doing the above, Ivan can install the correct dotfiles, configure bashrc, and otherwise get Terminal into good shape.

<br>

## 2. Set Up Accounts

#### Sign In:
App Store, Dropbox

#### Create Accounts:
AWS, Creative Cloud, Google Apps

#### Git Contributors / Full-Stack Devs:
Create SSH key

```
ssh-keygen -t rsa
pbcopy < ~/.ssh/id_rsa.pub
open -a safari https://github.com/settings/ssh
```

<br>

## 3. Install Applications

### From the App Store

* Transmit 5 (We may need to buy a license, since we were previously using Transmit 4)

    To set it up for S3, you'll need to add a rule for CSS. Open Transmit > Preferences > Cloud, and add a rule named `css` with a header with Name `Content-Type` and Value `text/css`.

    ![Transmit S3 Config](http://lunchboxsessions.s3.amazonaws.com/static/github-lbs-wiki-dev-setup/transmit/transmit-s3-config.png)

* The Unarchiver

Also, if desired:

* ColorSnapper 2
* IA Writer (Just the normal version, not the Pro or Legacy version)
* Divvy

### From Creative Cloud

* Illustrator
* Photoshop
* Indesign (If needed)
* Animate 2018 (or current, if on Catalina or later — but you'll need someone with 2018 to export your SVGs)

Note: Animate 2018 will crash _constantly_ unless (after running it the first time) you open up System Preferences > Security > Privacy > Accessibility and allow Animate to control the computer.

### BakeLines

1. Download [this zip](https://s3.lunchboxsessions.com/static/github-lbs-wiki-dev-setup/BakeLines.jsfl.zip)
1. Go to the Finder, and type `Command-Shift-L` to open the user Library.
1. Unzip and move the BakeLines.jsfl file to `Application Support/Adobe/Flash CS5/<language>/Configuration/Commands`
1. Restart Animate if it's currently running.

### From the Web

* [ImageOptim](https://imageoptim.com) and [ImageAlpha](https://pngmini.com)
* [Chrome](https://www.google.com/chrome/) and [Firefox](https://www.mozilla.org/en-CA/firefox/new/)
* [Atom](http://atom.io) — Ivan can help with configuration
* [Slack](https://slack.com) — Or you can just use the web client

### Copy from another computer

* Hyperzine