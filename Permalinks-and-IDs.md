As you add new features to the site and users add content and change URL structures, its important to make sure things like URL references don't break. To achieve this, URLs should be generated with the `permalink` filter which uses the page "ID". Because the jekyll project doesn't use a database to store absolute IDs, we generally consider the file path and name in the project to be that pages ID. So once you create a file in the project and start referencing it in tags, in order to move the file you will also need to update all of the references. This is the equivalent of changing an ID for a row in a database. However, you never *have* to move a file - if you want to update where its URL in the published site, you simply change the permalink value. Here's an example with the tutorial site:

`/rooms-and-suites.html` has the permalink `rooms-suites/`. If you wanted to make different pages for rooms vs suites, instead of moving '/rooms-and-suites.html` to `/rooms-and-suites/rooms.html` and adding `/rooms-and-suites/suites.html`, it would be better to change the `/rooms-and-suites.html` permalink to `rooms-suites/rooms/` and add a new page `/suites.html` with the permalink `/rooms-suites/suites/` - that way, existing links to the main "rooms" page created with the `permalink` filter will be preserved. The following explanation of the `permalink` filter will explain why.

## Permalinks
To create a url for another page, the `permalink` liquid filter is used. The syntax for it is:
```
{{ <page|path> | permalink[: locale:<locale>] }}
```
Where:
* `page`: Liquid object: represents the current page being rendered.
* `path`: A file's path, e.g. `/rooms-and-suites` for `/rooms-and-suites.html`
* `locale: <locale-value>`: a locale value/variable, to specify a URL for a particular locale. If locale is not specified, then the current rendering context's locale is used.


There is additional syntax for Content-Model-based pages:
```
{{ <model-file-name> | permalink: model-dir:<model-directory-name>[, locale:<locale>] }}
```

Here are 3 examples of how to use permalink:

* `{{ page | permalink }}`: link to the current page (Data Page or not)
* `{{ '/rooms-and-suites' | permalink }}`: link to a page by "ID"
* `{{ 'amenity1' | permalink: model_dir: 'amenities' }}`: link to an amenities page as configured for the 'amentities' directory in `_config.yml` where amenity1 is the model ID. This can be a variable, like in the following example:

```
{% for amenity in site.data._models.amenities %}
  <a href="{{amenity.id | permalink: model_dir: 'amenities' }}">
    {{ amenity.name }}
  </a>
{% endfor %}
```

## References to a page's translations
As metioned before, to obtain a localized URL to the current page, there is a simple synatax:
```
{{ page | permalink: locale: <language> }}
```
