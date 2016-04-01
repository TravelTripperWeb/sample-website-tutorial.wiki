You can use standard [jekyll front matter](http://jekyllrb.com/docs/frontmatter/) for any of the pages in the site, but the following specific keys have special meaning and can be editable by a CMS user via the Page Settings dialog:

* `title`: Usually used for the browser/SEO title
* `label`: Used to specify a label in the CMS page tree
* `layout`: Allows a user to change the layout for a page by selecting one of the files in `/_layouts/`
* `permalink`: Allows a user to specify the friendly URL for a page (more details in the permalinks section below)
* `meta_description`: SEO meta description
* `meta_keywords`: SEO keywords


## Localizable properties

Additionally, each of these values can be specified for each locale configured for the site by adding `_localized` to the property name ans specifying a yaml hash of locale/value paris in the front matter. This will look like
```
---
  title_localized:
    en: English Page Title
    es: Spanish Page Title
  layout: default
---
```

## Permalinks
By default, the output file name is not changed when page is generated. You can modify the published URL using the `permalink` property in the front matter section. To rename a page's URL for different locales, see the example in `rooms-and-suites.html` which looks like:

```
---
permalink_localized: 
  en: rooms-suites/
  es: habitaciones-y-suites/
---
```

and will generate the relevant locale version of the rooms-and-suites page at the following urls:
en: /rooms-suites/
es: /es/habitaciones-y-suites/