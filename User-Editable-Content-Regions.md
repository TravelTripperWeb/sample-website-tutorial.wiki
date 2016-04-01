The `region` liquid tag has been created to specify parts of pages that are user-editable in the CMS. To use it, just drop in the tag `{% region region_name %}` wherever you want to have a user-editable content area. When a user interacts with this region via the CMS, a data file will be created (or updated) and committed to the github repository with a note of the user who made the change, so all content edits are tracked. The datafile will look something like this:

```
[{
    "_template: "html",
    "content": "<p>My Html Content</p>"
}]
```

The page where the `region` tag appears, the name of the region, and the current locale all determine the location of the data file. If you place the above region tag on the /about/contact-us.html page, the data file for the 'en' locale will be placed at `/_data/_regions/en/about/contact-us.html/contact_intro.json`. Note that this path is based on the placement of the source file, not the published file. So if the contact-us page was set to be published to the permalink `/about/contact-us/index.html`, the location for the region data files does not change.

In the tutorial example, you can see region tags in the `/index.html` page and find some of their corresponding data files. These were manually created, but note that not every region has a corresponding file. These will be created when the CMS users enter content.


## Includes and Editable Regions

Regions can also be defined in include files, but the region data is still specific to the primary page being rendered. In the tutorial site you can see that both the rooms page `/rooms-and-suites.html` and home page `/index.html` include the file `include_region_example.html` which has a region named `include_example`. In the `_data/_regions` folder you can see that there are `include_example.json` files for *each* of the pages that reference that include. When you serve the site you can also see that the home page and rooms page each have different content where that include is pulled in.