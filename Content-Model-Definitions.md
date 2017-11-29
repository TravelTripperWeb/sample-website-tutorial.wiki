# Working with Content Models

## What are Content Models?

Content Models allow you to create structured content that can be accessed through Liquid tags or used to generate sets of pages. The structure of a model is defined by a developer in JSON, and instances of a model can be managed in the TravelTripper.io user interface.

## What models can build

Models can be used to represent anything from developer documentation to blog articles. A model contains a set of named fields (such as images, text, and urls) and also references to other models. Developers can define fields, references, and validation. CRUD forms are automatically generated in the TravelTripper.io UI for use by content editors based on these model definitions.

A simple example

Before we dive into the complete set of options available for defining a model, lets look at an example. A simple news article can be created with the following JSON:

```
{
  "title": {
    "required": true
  },
  "url_friendly_name": {
    "type": "url_slug"
  },
  "contents": {
    "type": "text",
    "required": true,
    "instructions": "Write the content of your news article."
  }
}
```

This represents a model with 3 fields:

* The `title` field, which is a string that is required in each instance (and will cause a validation error if the field is left blank)
* The `url_friendly_name`, which is a string that will be used when automatically generating pages for each news article
* The `content` field, which is also required, but provides the end user with instructions if they’re confused to the purpose of the field

* Note: Do NOT use the value `content` for a field name (use `contents` instead). This is a reserved variable in jekyll and if used in models will end up nesting the page generation. *

## Defining a model

Models definitions are and placed in the `_data/_definitions/` folder. The file name should end with `.json` and will be used in the UI and by model references to specify the model type. They are defined in JSON in the the following format:

```
{
    "field_name": {
        // Field Definition
    },

    "field_name2": {
        // Field Definition
    },

    .
    .
    .
}
```

(note: `_` will be translated into a space when auto-generating CRUD form labels)

## Working with field definitions

Field Definitions take the following properties:

```
{
  "type": <field_type>,
  "label": <label_string>,
  "instructions": <instructions_string>,
  "placeholder": <placeholder_string>,
  "hint": <hint_string>,
  "required": <false | true>,
  "multiple": <false | true>,
  "default_text": <default_select_text_string>,
  "options": <options_array>,
  "fields": <model_definition>,
  "model_name": <model_name_string>,
  "display_field": <model_field_name_string>,
  "localizable": <false | true>
}
```
### type

(default: "string")

Specifies what type of data this field will contain. Type is case insensitive.

Note: Any list for each item below are synonyms, e.g. "select" and "enum" are exactly the same.

* "string": [default]
* "text": Plain text field rendered as textarea tag in the editor UI.
* "richtext": Generates a rich text editor. Note: RTE linking requires URL strings and does not support built in link selection.
* "model": A reference to another model instance. Generates a dropdown or set of checkboxes (depending on whether "multiple" is true). Requires "model_name" to be set to a valid model and "model_display_field" to be set to a valid field name in that model. "model_display_field" will be used as the text representing the instance in the dropdown or checkbox set.
* "url_slug": Used in the url path when auto-generating pages based on models. Only one field of this type can be used per model definition. When instances are created, uniqueness will be validated. If this field is not specified, auto-generated ids will be used instead.
* "integer": If data is not blank, will validate that the entry is an integer
* "float": If data is not blank, will validate that the entry is a number
* "date": If data is not blank, will validate that the entry is a date.
* "date_time", "datetime": If data is not blank, will validate that the entry is a date-time.
* "select", "enum": If data is not blank, will validate that the selections are included in the list of items in the "options" key If "multiple" is false it will generate a dropdown. The "blank" selection for the drop-down will be the value specified by the "default_text" key. If "multiple" is true it will generate a set of checkboxes.
* "bool", "boolean": Will generate a check box
* "nested", "complex": Will generate a group of form fields according to the "fields" option (described below). This field's instance data will be a hash, or, more commonly, an array of hashes (when multiple is set to true).

## label

The label that will appear in model instance management. If this field isn’t specified, the field name will be passed through the rails humanize method and used.

## instructions

Instruction text to be displayed above the UI for the field's editor.

## placeholder

Placeholder text for inputs of type "text" or "string" - shown inside the input.

## hint

This tooltip is displayed by the field label in the model instance management screens. 

## required

(default: false) When true, will create a validation error if the instance form is submitted with this field blank.

## multiple

(default: false) When true and the field type is "select", or "enum" this indicates that multiple selections are allowed and a set of checkboxes will be generated.
(TBD) When true and field type is "complex", it will generate a form for an instance that allows for adding and removing instances of this field. The data submitted in this field for an instance will be an array of hashes. 

## default_text

Specifies the text for the first (blank) item in a drop down. Used only for "select" types with "multiple" set to false.

## options

The options for fields of type "select" or "enum", structured as an array of strings or a hash of locale-array pairs

Example: `["option1","option2","option3"]`
or
`{ "en": ["option1","option2","option3"], "es": ["es-option1","es-option2","es-option3"]}`

## localizable

Whether or not this field has separate values for each locale. See [Localizing Content Models](https://github.com/TravelTripperWeb/sample-website-tutorial/wiki/Localization-And-Internationalization#localizing-content-models) for more details.

## fields

The field definitions used by "complex" and "nested" types. Structured identically to a model definition. Note: multi-word fields should not include spaces. For example, use: "my_field_name" rather than "my field name". See the authors example below.

A more complex example

Lets add an author field to the news model we created above. We’ll represent authors with a new model so that we can auto generate pages for their biographies and article listings.

First, lets define the author model:

`authors.json`
```
{
  "name": {
    "required": true
  },
  "signature": {
    "instructions": "Author's one line description"
  },
  "bio": {
    "type": "text",
    "required": true,
    "instructions": "Write a short description of this author."
  },
  "image": {
    "type": "image",
    "required": true,
    "instructions": "Select an photo for the author"
  },
  "awards": {
     "type": "nested",
     "multiple": true,
     "fields": {
        "name": {
           "required": true,
        },
        "date": {
           "type": "date"
        }
      }
   }
}
```

and now we can modify the news model to reference the author model we’ve just created:

`news.json`
```
{
  "title": {
    "required": true
  },
  "url_friendly_name": {
    "type": "url_slug"
  },
  "contents": {
    "type": "text",
    "required": true,
    "instructions": "Write the content of your news article."
  },
  "author": {
    "type": "model",
    "model_name": "authors",
    "display_field": "name",
    "multiple": false,
    "default_text": "Pick an Author"
  }
}
```

When a content editor creates or modifies a news article, they’ll be able to assign a single author instance to the article. It’s important that the referenced model exists before creating the model field in the definition. If the model doesn’t exist and someone attempts to create an instance, the model management form will throw an error.

## Create, Update & Delete model instances

Model instances (unlike definitions) are designed to be easily modifiable by non-technical users. Once a definition has been created, it’s instantly available for management under the Models section of the environment it is defined in.

### Auto generating pages from model instances

With the TravelTripper.io pugins, jekyll can auto generate a page for each instance of a model. There are two steps involved in setting up auto generation:

1. Create a page template in _layouts used for page generation. The values of the attributes are accessible through liquid `page` variable: {{ page.attribute_name }} for example: {{ page.title}}.

2. Set up the `page_gen` section of `_config.yml` in your jekyll project to specify a model type, template and publish location, for example:

```
page_gen:
  - data: 'news'
    template: 'news'
    dir: 'news'
  - data: 'authors'
    template: 'author_bio'
    dir: 'about/our-writers'
```

This will take each instance of the `news` model and use the `_layouts/news.html` template to render a page into `/news/` when the site is built. It will also take each instance of the `authors` model and use the `_layouts/author_bio.html` template to render a page into `/about/our-writers/`.

### Iterating through model instances

You can iterate through the list of model instances, since they are stored as standard jekyll site data.

```
{% for news_item in site.data._models.news %}
    <h3>{{ news_item.title }}</h3>
    <p>{{ news_item.author.name }}</p>
{% endfor %}
```

Tip: If you’re iterating through a list of instances which are also being auto generated as pages, you can use the permalink filter tag to return the URL for that page. For example: `{{ news_item.author.id | permalink: model-dir: 'about/our-writers'}}`