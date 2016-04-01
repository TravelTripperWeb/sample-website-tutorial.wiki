You can use standard [jekyll front matter](http://jekyllrb.com/docs/frontmatter/) for any of the pages in the site, but the following specific keys have special meaning and can be editable by a CMS user via the Page Settings dialog:

* `title`: Usually used for the browser/SEO title
* `label`: Used to specify a label in the CMS page tree
* `layout`: Allows a user to change the layout for a page by selecting one of the files in `/_layouts/`
* `permalink`: Allows a user to specify the friendly URL for a page
* `meta_description`: SEO meta description
* `meta_keywords`: SEO keywords

Additionally, each of these values can be specified for each locale configured for the site.