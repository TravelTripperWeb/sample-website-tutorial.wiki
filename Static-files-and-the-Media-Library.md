Your website probably has images, custom fonts, custom javascript and stylesheets and lots of other static content that doesn't need to be processed by jekyll.

It's always a great idea to use a separate CDN for things like standard 3rd party javascript libraries, but its always helpful to have full git versioning for assets you create on your own - including image files. If you want to store these files in the repo but avoid slow processing via jekyll, place these files in the `_assets` directory. Any files placed there will simply be copied directly to the `/assets/` directory in the live set. For example, if you create the following structure in your jekyll project:

    _assets/
      static-report.pdf
      fonts/
        custom-font.ttf
      images/
        image1.jpg
        image2.jpg

then the following files will exist on your generated site:

    mydomain.com/assets/static-report.pdf
    mydomain.com/assets/fonts/custom-font.ttf
    mydomain.com/assets/images/image1.jpg
    mydomain.com/assets/images/image2.jpg

# The _assets/images directory

The `_assets/images` directory has a special purpose on TravelTripper.io. Any files placed there will be visible in the `Media Library` tab in the CMS. Users will also be able to add and delete images in `_assets/images` via the Media Library. Images in that directory will also be selectable by a user in the wysiwyg editor for content regions and reusable-data editors.

