* [CDIG Tool Upgrade Guide](#cdig-tool-upgrade-guide)
* [CDIG Tool Setup Guide](#cdig-tool-setup-guide)
* [Terminal Errors & How To Grind Them](#terminal-errors--how-to-grind-them)
* [Ivan's Special CLI Commands](#ivans-special-cli-commands)

## Catalina Note
The default shell changed from bash to zsh. For now, we're going to stick with bash. You can change this in System Prefs > Users & Groups. Install the lastest bash via brew, then set the system bash to `/usr/local/bin/bash`

<br>

# CDIG Tool Upgrade Guide

#### Step 1 — Command Line Tools

```bash
xcode-select --install
```

Normally, this will show an error message like `xcode-select: error: command line tools are already installed, use "Software Update" to install updates`. If so, all good, proceed to the next step.

But the first time you run that after upgrading to a new version of Mac OS, or switching to a new computer, you'll get a popup asking if you want to install the command line tools, or get Xcode. You want to install the tools.

#### Step 2 — Binary Dependencies

```bash
brew upgrade && brew cleanup && npm i -g npm
```

This step might take 5 to 10 minutes. If there are errors, you can send them to Ivan. Most errors are harmless and require no further action.

#### Step 3 — NPM Dependencies

```bash
npm uninstall -g cdig-cli && npm i -g cdig/cli gulp-cli coffeescript
```

<br>

# CDIG Tool Setup Guide

```bash
brew install node yarn awscli
npm i -g cdig/cli gulp-cli coffeescript
```

Then, we need to setup AWS. Ivan will log in to the AWS console on your computer, and then we'll grab some credentials to be used with:

```bash
aws configure
```

When asked, specify `us-east-1` as the region, and leave the output format blank/default.

<br>

# Terminal Errors & How To Grind Them

### Error: Node Sass does not yet support your current environment: OS X 64-bit with Unsupported runtime (88)
This error will often happen after installing a Mac OS update.

Run `xcode-select --install` and confirm that you want to install the tools.

When that finishes, a `cdig clean && cdig run` should work as expected.


### NODE_MODULE_VERSION

```
Error: The module '/usr/local/lib/node_modules/cdig-cli/node_modules/syncprompt/build/Release/sync_prompt.node'
was compiled against a different Node.js version using
NODE_MODULE_VERSION 64. This version of Node.js requires
NODE_MODULE_VERSION 67. Please try re-compiling or re-installing
the module (for instance, using `npm rebuild` or `npm install`).
```

Run `npm uninstall -g cdig-cli`

Then, when that finishes, run `npm i -g cdig/cli`


### XCRUN

```
xcrun: error: invalid active developer path (/Library/Developer/CommandLineTools), missing xcrun at: /Library/Developer/CommandLineTools/usr/bin/xcrun
info Visit https://yarnpkg.com/en/docs/cli/install for documentation about this command.
```

Run `xcode-select --install` and confirm that you want to install the tools.

### node-gyp

If node-gyp is complaining about the command line tools being missing (even though they aren't), try the following:

```
sudo rm -rf /Library/Developer/CommandLineTools
xcode-select --install
```

<br>

# Ivan's Special CLI Commands


### Download deps manually

``` bash
curl -OO https://raw.githubusercontent.com/cdig/cd-module-starter/v4-1/dist/{cdig,package}.json
```


### run gulp manually

```bash
# substitute svga:debug for whatever task you want to run
gulp --gulpfile node_modules/cd-core/gulpfile.coffee --cwd . svga:debug
```


### Bulk Updating A Folder

This structure allows you to run commands on all child folders of your `pwd`:
```bash
for DIR in ./*; do cd "$DIR" && pwd && YOUR_COMMANDS_HERE && cd ..; done;
```

Example — redeploy all v4-1 projects in the current folder:
```bash
for DIR in ./*; do cd "$DIR" && pwd && cdig deploy && cdig clean && cd ..; done;
```

Point away from face.


### Use a locally-cached node_modules

Make a folder `~/cdig/cli/` and put a node_modules folder there. Then, when you run a `cdig pull` command, it'll first copy that node_modules to your project.


### rsync dev/ to node_modules/

```bash
rsync --exclude "*/.git/" --delete -ar dev/* node_modules
```