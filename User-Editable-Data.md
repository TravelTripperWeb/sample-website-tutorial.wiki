Content models allow you to use structured content in multiple places throughout your site (e.g. blog posts or events that will have individual pages as well as show up in various types of lists on many pages).

To start, you'll want to create your model definition in `_data/_defintions`. A content definition is a JSON file that lists field names and properties that specify how a user will interact with that data. See [Model Definition Docs](Content-Model-Definitions) for a full list of all of the options.

CMS users will see a "Models" tab that allows them to create, update and delete content instances. These instances are each stored as JSON files in `/_data/_models/<model-type-name>/`. Unlike region content, data models have one instance that's shared across all locales. Each field in the instance can be localized if specified as a localizable field in the model definition. These JSON files have a basic structure of `"model_field": "value"`, where "value" can be a string, an Array (when multiple is true) or Hash (for complex values like images that have a URL and alt text). 

In the tutorial site, the amenities are set up as content models. See the definition `/_data/_definitions/amenities.json` and the instance files in `/_data/_models/amenities/`

The `amentities.html` page loops through the instances and renders snippets of HTML. Of particular note there is the permalink filter (see the [Permalinks and "IDs"](Permalinks-and-IDs) page for details on that filter) and the use of the data- attributes.

It is up to the developer to specify the targets on the live site for users to edit model instances. This is done by adding some particular data- attributes to the html areas that should be live-edit targets. In this example, each <section> tag is a target because it has the 2 data- attributes:
* data-live-edit-model='amenities' 
* data-live-edit-model-instance='{{amenity.id}}.json'

## Partial lists

To filter an array or hash item, the `if` liquid tag can be used in the cycle. It is also possible to sort arrays using the liquid `sort` filter. Examples of this can be seen on the home `index.html` page in the amenities section that displays a sorted list of featured amenities.


## Content Model Generated Pages
A modified version of [Jekyll Data Pages Generator](https://github.com/avillafiorita/jekyll-datapage_gen) is used to generate individual pages for every instance of a particular content model type. To use it, you specify which content model types should generate pages along with the destination directory and layout in the `_config.yml` file:

```
page_gen:
  - data: 'amenities'
    template: 'amenity'
    dir: 'amenities'
```