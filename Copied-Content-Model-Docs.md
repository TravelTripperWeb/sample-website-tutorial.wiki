# WORK-IN-PROGRESS


Working with Content Models
Last Updated: Aug 14, 2015 09:45AM EDT
If you haven’t read about Liquid tags yet, take a minute to read about them here before continuing.

What are models?

Models allow you to create structured content which can be accessed through Liquid tags or used to generate sets of pages. The structure of a model is defined by a developer in JSON and instances of a model can be managed with a graphical interface through the Models section of the CMS.

What models can build

Models can be used to represent anything from developer documentation to blog articles. A model contains a set of named fields (such as images, text, and urls) and also references to other models. Developers can define fields, references, and validation. CRUD forms are automatically generated for content editors based on model definitions.

A simple example

Before we dive into the complete set of options available for defining a model, lets look at an example. A simple news articles can be created with the following JSON:

{
  "title": {
    "required": true
  },
  "url_friendly_name": {
    "type": "url_slug"
  },
  "content": {
    "type": "text",
    "required": true,
    "hint": "Write the content of your news article."
  }
}
This represents a model with 3 fields:

The title field, which is required in each instance (and will cause a validation error if the field is left blank)

The url_friendly_name, which is a string that will be used when automatically generating pages for each news article

The content field, which is also required, but provides the end user with a hint if they’re confused to the purpose of the field

Defining a model

Models are defined in JSON with the following format:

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
(note: _ will be translated into a space when generating CRUD form labels)

Working with field definitions

Field Definitions take the following properties:

{
  "type": <field_type>,
  "label": <label_string>,
  "hint": <hint_string>,
  "required": <false | true>,
  "multiple": <false | true>,
  "default_text": <default_select_text_string>,
  "options": <options_array>,
  "fields": <model_definition>,
  "model_name": <model_name_string>,
  "model_display_field": <field_name_string>
}
type

(default: "string")

Specifies what type of data this field will contain. Type is case insensitive.

Note: The list in each item below are synonyms, e.g. "select" and "enum" are exactly the same

"string": [default]

"richtext": Generates a rich text editor. Note: RTE linking requires URL strings and does not support built in link selection.

"model": A reference to another model instance. Generates a dropdown or set of checkboxes (depending on whether "multiple" is true). Requires "model_name" to be set to a valid model and "model_display_field" to be set to a valid field name in that model. "model_display_field" will be used as the text representing the instance in the dropdown or checkbox set.

"url_slug": Used in the url path when auto-generating pages based on models. Only one field of this type can be used per model definition. When instances are created, uniqueness will be validated. If this field is not specified, auto-generated ids will be used instead.

"text"

"integer": If data is not blank, will validate that the entry is an integer

"float": If data is not blank, will validate that the entry is a number

"date": If data is not blank, will validate that the entry is a date.

"date_time", "datetime": If data is not blank, will validate that the entry is a date-time.

"select", "enum", "choice": If data is not blank, will validate that the selections are included in the list of items in the "options" key If "multiple" is false it will generate a dropdown. The "blank" selection for the drop-down will be the value specified by the "default_text" key. If "multiple" is true it will generate a set of checkboxes.

"bool", "boolean": Will generate a check box

"complex", "nested": Will generate a group of form fields according to the "fields" option (described below). This field's instance data will be an array of hashes.

label

The label that will appear in model instance management. If this field isn’t specified, the field name will be passed through the rails humanize method and used.

hint

A tooltip is displayed for this field in the model instance management screens. Note: Only single line input fields support hints.

required

(default: false) When true, will create a validation error if the instance form is submitted with this field blank.

multiple

(default: false) When true and field type is "complex", it will generate a form for an instance that allows for adding and removing instances of this field. The data submitted in this field for an instance will be an array of hashes. When true and the field type is "select", "enum" or "choice" indicates that multiple selections are allowed and a set of checkboxes will be generated.

default_text

Specifies the text for the first (blank) item in a drop down. Used only for "select" types with "multiple" set to false.

options

The options for fields with type "select", structed as an array of strings.

Example: ["option1","option2","option3"]

fields

The field definitions used by "complex" and "nested" types. Structured identically to a model definition. Note: multi-word fields should not include spaces. For example, use: "my_field_name" rather than "my field name".

A more complex example

Lets add an author field to the news model we created above. We’ll represent authors with a new model so that we can auto generate pages for their biographies and article listings.

First, lets define the author model:

{
  "name": {
    "required": true
  },
  "signature": {
    "hint": "Author's one line description"
  },
  "bio": {
    "type": "text",
    "required": true,
    "hint": "Write a short description of this author."
  },
  "image": {
    "type": "image",
    "required": true,
    "hint": "Link to the image URL"
  }
}
and now we can modify the news model to reference the author model we’ve just created:

{
  "title": {
    "required": true
  },
  "url_friendly_name": {
    "type": "url_slug"
  },
  "content": {
    "type": "text",
    "required": true,
    "hint": "Write the content of your news article."
  },
  "author": {
    "type": "model",
    "model_name": "Author",
    "model_display_field": "name",
    "multiple": false,
    "default_text": "Pick an Author"
  }
}
When a content editor creates or modifies a news article, they’ll be able to assign a single author instance to the article. It’s important that the referenced model exists before creating the model field in the definition. If the model doesn’t exist and someone attempts to create an instance, the model management form will throw an error.

Create, Read, Update, Delete (CRUD) model instances

Model instances (unlike definitions) are designed to be easily modifiable by non-technical users. Once a definition has been created, it’s instantly available for management under the Models section of the website it was defined in.

Auto generating pages from model instances

Bluetrain.io can auto generate a page for each instance of a model. There are two steps involved in setting up auto generation:

Create a page template that references model attributes. The values of the attributes are accessible through liquid: {{ ModelName.attribute_name }} (for example: {{ News.title}} ).

Create a new page and assign the template you just created to it. In the page editor, click the settings button at the bottom left hand corner of the screen. Check "Page is a Model Template" and select the correct model from the list.

Iterating through model instances

You can iterate through the list of model instances using the models tag. Attributes are exposed under the model name. For example:

{% models model:news %}
    <h3>{{ news.title }}</h3>
    <p>{{ news.author.name }}</p>
{% endmodels %}
In addition to model attributes and nested models, you can also access the following meta data: name, length, index, index0, rindex, rindex0, first, last

(tip: If you’re iterating through a list of instances which are also being auto generated as pages, you can use the link tag to return the URL for that page. For example: {% link id:id_of_the_model_page, instance:news %})