## General Drupal site-building philosophy

- Rather than writing a custom module, investigate if there is already a tested and maintained contrib module
    - When installing a new module, check that it is actively maintained (issues being raised but also being fixed)
- If a module doesn’t fit the site, remove all traces of it completely
- Rather than configuring field markup from Drupal itself, we will utilise the Twig templating override system because this allows for the most granular level of customisation of fields
    - Allows us to have as flat an HTML structure as possible, introducing nesting for styling purposes only when necessary
    - Allows us to improve SEO via structured data in the markup, see:
        - https://developers.google.com/search/docs/appearance/structured-data/article
        - https://developers.google.com/search/docs/appearance/structured-data/faqpage
- In production, double check the file and folder permissions: https://www.drupal.org/docs/administering-a-drupal-site/security-in-drupal/securing-file-permissions-and-ownership

## Installed contrib modules (please update this when you make changes to the site)

- admin_toolbar: because the default UX for admin toolbar is not that great
- conditional_fields: to show/hide the relevant fields for our different Hero component types
- ds: for more granular control over individual fields for content type
    - needs a patch: https://www.drupal.org/project/ds/issues/3091319
- entity_block: to allow us to use nodes and blocks in the Layout Builder
- feeds: to pull data from an external API
- feeds_ex: to provide parsers for JSON and XML
- honeypot: basic spam prevention module for the contact webform
- layout_builder_admin_theme: to force the Layout Builder to use the admin theme
- metatag: to automatically provide structured metadata, aka "meta tags", about a website, for SEO purposes
- paragraphs: to allow combining of individual fields such that each combined field can be repeated based on the cardinality specified on the wrapper (used for FAQ, social media link, hero gradient)
- pathauto: to generate pretty slugs automatically
- svg_image_field: to support SVG images
- token: to know what template variables are available to us for use in fields
- webform: to build the "Contact us" form
- weight: to allow non-chronological sorting of list items

## How the Sessionize import works

- Reference: https://drupalsun.com/2020/02/28/drupal-8-feeds-import-external-json-api
- JSON data from Sessionize is pulled in using the Feeds module (Feeds Extensible Parsers is required to handle JSON)
- Configure the module at `admin/structure/feeds`
- To set up a new feed, first create the content type that the feed will populate, e.g. if pulling from an API that provides speaker information, you might want to create a *Speaker* content type
    - Create fields to match up with the keys provided from the JSON API
    - The complicated bit is the mapping of fields (Feeds uses JSONPath, so you can use a tool like https://jsonpath.com/ to validate the query)
        - If we want to map an array to a multi-value field, the query looks like `sessions[*].id`, and this value is configured in `/admin/structure/feeds/manage/FEED_NAME/sources`
- For long fields, we are handling line breaks with the `nl2br` filter, specifically for the talk description field, this is used in the full view talk template
- For more in-depth explanation, see https://chenhuijing.com/blog/pulling-content-from-external-api-into-drupal-10