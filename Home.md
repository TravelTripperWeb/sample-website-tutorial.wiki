# Introduction
This README describes how to create a Jekyll-based website integrated with [TravelTripper.io CMS](https://www.traveltripper.io).

A TravelTripper.io CMS website is just a [Jekyll](http://www.jekyllrb.com) site, and can therefore be developed locally with your own dev tools. By adding a handful of custom plugins, the site can be run on the TravelTripper.io platform allowing marketers and copy editors to make content changes, preview and share unpublished changes, and allow for multiple parallel branches of the site to be worked on simultaneously. These plugins also add some extra features for data-based content generation, multiple locales, and improved site generation time for sites with large image and other static asset content.

# Give it a shot!

The simplest way to see how a TravelTripper.io-enabled site works is to start with the tutorial website here https://github.com/TravelTripperWeb/sample-website-tutorial

First, make sure you have the following installed on your system:

1. Ruby and Ruby Gems
2. Bundler: `gem install bundler`
3. Ideally you should use rvm or rbenv to manage your ruby environments

Then, check out the repo and install the gems
 
    $ git clone https://github.com/TravelTripperWeb/sample-website-tutorial.git
    $ cd sample-website-tutorial
    $ bundle install
    $ jekyll serve
    
Now you should be able to view the tutorial site in your browser at `localhost:4000/`

## Project structure

In general, any files or folders in the project will generate a file of the same name in the generated website. The main exception being files and folders that begin with an `_`. Read more about general jekyll project structure at [jekyllrb.com](http://www.jekyllrb.com). Some special `_` directories and files and special settings in the `_config.yml` file will be described in other pages of the wiki.

# Wiki TOC


1. [Github and Environments](Github-and-Environments)
2. [Static files and image library](Static-files-and-the-Media-Library)
3. [User-Editable Content Regions](User-Editable-Content-Regions)
4. [User-Editable Front Matter](User-Editable-Front-Matter)
5. [User-Editable Data (Reusable content)](User-Editable-Data)
    * [Defining User-Editable Data](Content-Model-Definitions)
6. [Permalinks and "IDs"](Permalinks-and-IDs)
7. [Localization/Internationalization](Localization-and-Internationalization)
8. [Custom Templates & Widgets](Custom-Templates-and-Widgets)
