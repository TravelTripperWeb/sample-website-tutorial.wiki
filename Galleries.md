Users can create standard photo galleries within the media library. You can access the info from these galleries via `site.data._galleries`. For example:

```
{% for photo in site.data._galleries.alex_gallery.photos %}
  <div style="width: 400px; height: 300px; float: left; overflow: hidden; margin: 50px">
    <a href={{photo.url}} target="_NEW" style="display: block; width: 100%; height: 100%">
      <img src={{photo.url_medium}} style="width: 100%; height: 100%; object-fit: cover"/>
    </a>
  </div>
{% endfor %}
```

### TBD / Untested:

You can also let users specify gallery meta data to control where they show up. For example

```
{% for gallery in site.data._galleries %}
  {% if gallery.type == 'room' %}
    {% include gallery.html %}
  {% endif %}
{% endfor %}
```