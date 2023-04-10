## Welcome to the ideas-watersheds.github.io wiki!

***

## Instructions on updating research activities on https://ideas-watersheds.github.io

### Create an issue that describes the problem to solve or improvement
* Navigate to https://github.com/IDEAS-Watersheds/ideas-watersheds.github.io/issues and click "New issue"  
* For example, I've created an issue to add updates to the PNNL SFA description - Update research activities for consistency with phase 2: PNNL SFA (https://github.com/IDEAS-Watersheds/ideas-watersheds.github.io/issues/4)

### Clone the website 
> git clone git@github.com:IDEAS-Watersheds/ideas-watersheds.github.io.git

### Checkout my research activities branch substituting "..." for appropriate text
> git checkout -b "your-moniker"/update-"your-sfa" njeffery/update-research-activities
* All research updates will be merged into my branch first before updating main

### Update text files in /"your-local-directory"/ideas-watersheds.github.io/research
* For example,  the text for the PNNL SFA is in file pnnl-sfa.md
* Put new images here /"your-local-directory"/ideas-watersheds.github.io/img

### Test changes using Jekyll (see below for links to Jekyll documentation and installation instructions)
* In /"your-local-directory"/ideas-watersheds.github.io/
> bundle exec jekyll serve

### Commit changes 
> git commit -a

"Short-title"  
"Description of commit"  

> git push  git@github.com:IDEAS-Watersheds/ideas-watersheds.github.io.git "your-moniker"/update-"your-sfa"

### Submit a pull request to merge "your-moniker"/update-"your-sfa" into  njeffery/update-research-activities
* Add a short title to the pull request and reference your issue in the description 
* Assign reviewers njeffery or jd-mouton

***

## Installing Jekyll on your local machine
* Documentation is on the Jekyll site https://jekyllrb.com/docs/
* If you have a Mac, follow requirements link for OS specific instructions https://jekyllrb.com/docs/installation/macos/
* They recommend “brew”, but it can be setup under macports
* XCode can be downloaded from Apple developer resources
* Local development is then done by simply running the server
> bundle exec jekyll serve 