
To iterate over languages, the `site.languages` variable can be used, for example:
```
{% for lang in site.languages %}
  <a href="{{ page | permalink: locale: lang }}">{{ lang | upcase }}</a>
{% endfor %}
```

To handle current language there is `site.active_lang` variable. The liquid `if` tag allows highlighing current page's language.
