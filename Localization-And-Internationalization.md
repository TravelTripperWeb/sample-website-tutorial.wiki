Localization settings are specified in `/_config.yml` file, e.g.:

```
default_lang: 'en'
languages: ['en', 'es']
```

This will copy pages for each non-default locale from the generated website to a locale sub-folder. A default language copy is stored under the project root. So a 3-page site 

```
/index.html
/about.html
/contact.html
```

would be generated as:

```
/index.html
/about.html
/contact.html
/es/index.html
/es/about.html
/es/contact.html
```

## Translation tags
To add localized content (e.g. labels, captions, etc), translation keys and files should be used. This is also the recommended approach for setting site-wide static content such as navigation labels, contact information, footer text, etc.

```
{% t <translationkey>[, locale: <locale>] %}
```

Locale files are stored in the `/_locales` folder (e.g. `/_locales/en.yml`) in [i18n format](http://guides.rubyonrails.org/i18n.html). In jekyll-processed pages, the liquid tag `t` can be used to render content from these files

For example, given `/_locales/en.yml`:
```
en:
  language: EN
  nav:
    nav1: 'EN Nav 1'
```
and `/_locales/es.yml`:
```
es:
  language: ES
  nav:
    nav1: 'ES Nav 1'
```

The html 
```
<nav>
  <a>{% t 'nav.language', locale: 'en' %}</a>
  <a>{% t 'nav.language', locale: 'es' %}</a>
  <a>{% t 'nav.nav1' %}</a>
</nav>
``` 
will render the following content for the en locale:
```
<nav>
  <a>EN</a>
  <a>ES</a>
  <a>N</a>
</nav>
```


## Localizable properties

A page's [Front Matter](http://jekyllrb.com/docs/frontmatter/) can contain different variables which might be rendered via Liquid the liquid code: `{{ page.variable_name }}`.
For example: `page.title` is used in the `default.html` layout file. It can be localized using the following syntax:

```
---
  title_localized:
    en: EN Page Title
    es: ES Page Title
---
```
The reference to title's value will use current language, so EN and ES pages will have translated titles accordingly.


## References to a page's translations
To obtain a localized URL to the current page, there is a simple synatax:
```
{{ page | permalink: locale: <language> }}
```

To iterate over languages, the `site.languages` variable can be used, for example:
```
{% for lang in site.languages %}
  <a href="{{ page | permalink: locale: lang }}">{{ lang | upcase }}</a>
{% endfor %}
```

To handle current language there is `site.active_lang` variable. The liquid `if` tag allows highlighting current page's language.

The entire example of a language drop-down is shown below:

```
<select id="language" onchange="location = this.options[this.selectedIndex].value;">
  {% for lang in site.languages %}
    <option {% if lang == site.active_lang %} selected="true" {% endif%} value="{{ page | permalink: locale: lang }}">
      {{ lang | upcase }}
    </option>
  {% endfor %}
</select>
```
