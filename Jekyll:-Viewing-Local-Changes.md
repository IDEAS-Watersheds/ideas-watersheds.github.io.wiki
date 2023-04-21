## Instructions for Setting up Jekyll on a new Mac (this was done for Ventura)

### PART1. Instal homebrew (or macports) if needed, otherwise skip this section: 
* NOTE: You’ll need an admin account and you may need to avoid firewalls. 
* If needed, install xcode
> xcode-select –install
* Agree to the xcode license
> sudo xcodebuild -license
* Install homebrew
> /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
*  You should see “Installation successful!” and “Next steps”: which include instructions to add homebrew to PATH
> (echo; echo 'eval "$(/opt/homebrew/bin/brew shellenv)"') >> /Users/<my-admin-account-name>/.zprofile 
>  eval "$(/opt/homebrew/bin/brew shellenv)"
* You'll also need to do this for your standard account's .zprofile

### PART2. To install Ruby 
* See https://jekyllrb.com/docs/ and for Ventura https://livid.v2ex.com/guides/2023/01/03/jekyll-macos-ventura.html
> brew install rbenv ruby-build
* Modify .zprofile (and do the same for your standard account)
> (echo; echo 'eval "$(rbenv init -  shellenv)"') >> /Users/<my-admin-account-name>/.zprofile
* Install version 3.1.3
> rbenv install 3.1.3
> rbenv local 3.1.3
* For the changes to take effect, open a new terminal
> ruby -v
* you should see " ruby 3.1.3p185 (2022-11-24 revision 1a6b16756e) [arm64-darwin22] "

### PART3: Install Jekyll
> gem install Jekyll bundler
* cd to the directory where the gemfile is located (your local directory of ideas-watersheds.github.io)
> bundle install
* If this doesn’t work, you may need to upgrade the bundler version 
> gem install bundler:2.3.5
* Then remove Gemfile.lock.  Re-Run
> bundle install

### PART4: Viewing your local changes
* In ideas-watersheds.github.io
> bundle exec Jekyll serve
* If all is well, you should see a "Server address" to view your local version of the web site.
* Now you can edit or add content and verify your changes before submitting a Pull Request.